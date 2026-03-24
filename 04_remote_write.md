# Approach 4: Remote Write to External Prometheus

## Overview

Configure the in-cluster Prometheus to **remote-write** selected metrics to an external Prometheus instance. The external instance accumulates data in real-time, and you can then run recording rules against it at any time.

This is ideal for **continuous data collection** over long-running test environments where you want data streaming out as it's generated, rather than extracting it after the fact.

## Architecture

```
┌─────────────────────────────────────────────┐
│  OpenShift Cluster                           │
│                                              │
│  prometheus-k8s (in-cluster)                 │
│  ┌──────────────────────┐                    │
│  │  Remote Write Config │                    │
│  │  - url: http://ext:  │                    │
│  │      9090/api/v1/    │                    │
│  │      write           │────────────┐       │
│  │  - write_relabel:    │            │       │
│  │    (filter metrics)  │            │       │
│  └──────────────────────┘            │       │
└──────────────────────────────────────│───────┘
                                       │ remote_write
                                       │ (HTTP POST, protobuf)
                                       ▼
┌──────────────────────────────────────────────┐
│  External Machine (bastion / infra)           │
│                                               │
│  ┌────────────────┐     ┌──────────────────┐  │
│  │ Prometheus      │     │ promtool         │  │
│  │ (receiver)      │     │ recording rules  │  │
│  │ --web.enable-   │◄────│                  │  │
│  │ remote-write-   │     │ Output: data/    │  │
│  │ receiver        │     └──────────────────┘  │
│  │ :9090           │                           │
│  └────────────────┘                           │
└───────────────────────────────────────────────┘
```

## Step-by-Step

### Step 1: Set Up the External Prometheus (Receiver)

On the external machine that will receive data:

```bash
# Create config for receiving Prometheus
cat > prometheus-receiver.yml <<EOF
global:
  scrape_interval: 15s

# No scrape configs needed -- this instance only receives data
EOF

# Start Prometheus with remote-write receiver enabled
./prometheus \
  --config.file=prometheus-receiver.yml \
  --storage.tsdb.path=./received-data \
  --storage.tsdb.retention.time=1y \
  --web.enable-remote-write-receiver \
  --web.listen-address=:9090
```

> **Key flag:** `--web.enable-remote-write-receiver` enables the `/api/v1/write` endpoint.

### Step 2: Ensure Network Connectivity

The in-cluster Prometheus must be able to reach the external Prometheus. Options:

- **Bastion host accessible from the cluster:** Use its IP/hostname directly
- **VPN / direct network:** If the external machine is on the same network
- **NodePort / LoadBalancer:** Expose the external Prometheus if needed

```bash
# Test connectivity from inside the cluster
oc exec -n openshift-monitoring prometheus-k8s-0 -c prometheus -- \
  curl -s http://external-host:9090/api/v1/status/config | head -c 100
```

### Step 3: Configure Remote Write on In-Cluster Prometheus

**Option A: Using the Cluster Monitoring Config Operator (recommended for OpenShift)**

```bash
oc edit configmap cluster-monitoring-config -n openshift-monitoring
```

Add remote write configuration:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-monitoring-config
  namespace: openshift-monitoring
data:
  config.yaml: |
    prometheusK8s:
      remoteWrite:
        - url: "http://external-host:9090/api/v1/write"
          writeRelabelConfigs:
            # Only send metrics you care about (reduces traffic)
            - sourceLabels: [__name__]
              regex: '(etcd_disk_backend_commit_duration_seconds_bucket|etcd_server_leader_changes_seen_total|apiserver_request_total|node_cpu_seconds_total|container_memory_working_set_bytes|kubelet_running_pods|cluster_version|node_role_os_version_machine|...)'
              action: keep
```

**Option B: Direct Prometheus config (if you have access)**

```yaml
remote_write:
  - url: "http://external-host:9090/api/v1/write"
    write_relabel_configs:
      - source_labels: [__name__]
        regex: '(etcd_.*|apiserver_.*|node_cpu_.*|container_memory_.*)'
        action: keep
```

### Step 4: Verify Data is Flowing

```bash
# Check on the external Prometheus
curl -s 'http://external-host:9090/api/v1/query?query=up' | python3 -m json.tool

# Check for specific metrics
curl -s 'http://external-host:9090/api/v1/query?query=etcd_server_leader_changes_seen_total' | python3 -m json.tool
```

### Step 5: Wait for Data Collection

Let the remote write run for the duration of your test. Data streams in near-real-time (default batch interval is ~5s).

### Step 6: Run Recording Rules Against the External Prometheus

Once you have enough data collected:

```bash
START_EPOCH=$(date +"%s" --date="2026-02-27 19:00:00")
END_EPOCH=$(date +"%s" --date="2026-02-27 20:00:00")

for rules_file in recording-rules.*.yml; do
  echo "=== Processing: $rules_file ==="
  ./promtool tsdb create-blocks-from rules \
    --eval-interval=13s \
    --start=$START_EPOCH \
    --end=$END_EPOCH \
    --url=http://localhost:9090 \
    "$rules_file"
done
```

### Step 7: Clean Up Remote Write

Remove the remote write config when done:

```bash
oc edit configmap cluster-monitoring-config -n openshift-monitoring
# Remove the remoteWrite section
```

## Filtering Metrics with write_relabel_configs

Sending all metrics via remote write is wasteful. Use `write_relabel_configs` to filter:

```yaml
write_relabel_configs:
  # Keep only specific metric names
  - source_labels: [__name__]
    regex: '(metric1|metric2|metric3)'
    action: keep

  # Drop high-cardinality labels
  - action: labeldrop
    regex: 'pod_ip|uid'

  # Keep only metrics from specific namespaces
  - source_labels: [namespace]
    regex: '(openshift-monitoring|openshift-etcd|openshift-apiserver)'
    action: keep
```

## Pros

- Real-time data streaming (no post-hoc extraction needed)
- Data is available for querying as it arrives
- Can filter at source to reduce bandwidth
- Works well for long-running performance tests
- No need for SSH to cluster nodes

## Cons

- Requires network path from cluster to external Prometheus
- Modifying `cluster-monitoring-config` affects the production monitoring stack
- Remote write adds load to the in-cluster Prometheus
- If the connection drops, data may be lost (depending on WAL buffer size)
- More complex setup compared to other approaches
- Must remember to remove remote write config when done

## Troubleshooting

| Issue | Solution |
|-------|----------|
| No data appearing on external Prometheus | Check network connectivity, firewall rules |
| `remote_write` errors in Prometheus logs | `oc logs -n openshift-monitoring prometheus-k8s-0 -c prometheus \| grep remote` |
| High memory usage on in-cluster Prometheus | Tighten `write_relabel_configs` filters |
| Data gaps | Check WAL size: may need to increase `capacity` in remote write config |
| ConfigMap changes not applied | The monitoring operator may take a few minutes to reconcile |
