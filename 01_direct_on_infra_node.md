# Approach 1: Run promtool Directly on the Infra Node

## Overview

Run `promtool` on the same node where Prometheus is running (typically an infra node in OpenShift). Query Prometheus locally via its ClusterIP service, and only copy the **reprocessed chunks** off the node.

This is the most efficient approach for large clusters because:
- promtool queries Prometheus over localhost/cluster network (fast)
- Only the small, reprocessed output blocks need to be transferred off-cluster
- No raw TSDB data ever leaves the node

## Architecture

```
┌─────────────────────────────────────────────────┐
│  Infra Node                                      │
│                                                   │
│  ┌──────────────┐    ClusterIP     ┌────────────┐│
│  │  promtool    │───────────────-->│ Prometheus  ││
│  │  (binary)    │  https://svc:9091│ (pod)       ││
│  │              │                  │             ││
│  │  recording-  │                  │  Raw TSDB   ││
│  │  rules/*.yml │                  │  (huge)     ││
│  │              │                  └────────────┘│
│  │  Output:     │                                 │
│  │  data/       │  <-- reprocessed blocks (small) │
│  └──────────────┘                                 │
└─────────────────────────────────────────────────┘
         │
         │  scp / oc rsync (only reprocessed data/)
         ▼
┌─────────────────┐
│  Local Machine  │
│  Prometheus +   │
│  Grafana        │
└─────────────────┘
```

## Step-by-Step

### Step 1: Get the Prometheus Service IP

From any machine with `oc` access to the cluster:

```bash
# Get the ClusterIP of the prometheus-k8s service
oc get svc prometheus-k8s -n openshift-monitoring
```

Example output:
```
NAME             TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)    AGE
prometheus-k8s   ClusterIP   172.30.233.237   <none>        9091/TCP   45d
```

Note down the `CLUSTER-IP` and `PORT` (typically `9091`).

### Step 2: Generate an Authentication Token

```bash
# Create a long-lived token for the prometheus-k8s service account
export TOKEN=$(oc create token -n openshift-monitoring prometheus-k8s --duration 240h)
echo "$TOKEN"
```

> **Note:** You may not be able to run `oc` from the infra node itself. Generate the token from your workstation and copy it over.

### Step 3: Copy promtool and Rules to the Infra Node

```bash
# SSH into the infra node (or use oc debug node/)
ssh user@infra-node

# On the infra node, download promtool
PROM_VERSION="3.9.1"
curl -LO https://github.com/prometheus/prometheus/releases/download/v${PROM_VERSION}/prometheus-${PROM_VERSION}.linux-amd64.tar.gz
tar -xzf prometheus-${PROM_VERSION}.linux-amd64.tar.gz
export PROMTOOL=$PWD/prometheus-${PROM_VERSION}.linux-amd64/promtool
```

Copy your recording rules YAML files to the infra node as well.

### Step 4: Create the HTTP Config File

On the infra node, create `http_settings.yml`:

```yaml
tls_config:
  # Bypasses "missing IP SAN" and "untrusted CA" errors
  insecure_skip_verify: true
authorization:
  type: Bearer
  credentials: <PASTE_YOUR_TOKEN_HERE>
```

> **Important:** Replace `<PASTE_YOUR_TOKEN_HERE>` with the actual token value (not the variable `$TOKEN`). Environment variables are **not** expanded inside YAML files.

### Step 5: Determine the Time Range

```bash
# Pick the time window you care about
START="2026-02-27 19:00:00"
END="2026-02-27 20:00:00"
START_EPOCH=$(date +"%s" --date="$START")
END_EPOCH=$(date +"%s" --date="$END")
echo "Start: $START_EPOCH  End: $END_EPOCH"
```

### Step 6: Run promtool to Create Blocks from Recording Rules

```bash
PROM_SVC_IP="172.30.233.237"  # From Step 1
PROM_PORT="9091"

# Run each recording rules file
for rules_file in recording-rules.etcd-dashboard.yml \
                   recording-rules.ocp-performance-dashboard.yml \
                   recording-rules.api-performance.yml; do

  echo "Processing: $rules_file"
  $PROMTOOL tsdb create-blocks-from rules \
    --eval-interval=13s \
    --start=$START_EPOCH \
    --end=$END_EPOCH \
    --url=https://${PROM_SVC_IP}:${PROM_PORT} \
    --http.config.file http_settings.yml \
    "$rules_file"
done
```

Output blocks are written to `./data/` directory.

### Step 7: Handle Problematic Queries

For high-cardinality queries that may OOM (e.g., `node_cpu_seconds_total` in 500-node clusters):

```bash
# Run with a larger eval-interval to reduce memory pressure
$PROMTOOL tsdb create-blocks-from rules \
  --eval-interval=30s \
  --start=$START_EPOCH \
  --end=$END_EPOCH \
  --url=https://${PROM_SVC_IP}:${PROM_PORT} \
  --http.config.file http_settings.yml \
  recording-rules.ocp-performance-dashboard.node_cpu_workers.yml
```

### Step 8: Copy Reprocessed Blocks Off the Node

```bash
# From your local machine
scp -r user@infra-node:/path/to/data/ ./reprocessed-chunks/

# Or tar it first on the infra node to speed up transfer
ssh user@infra-node "tar -cf /tmp/reprocessed.tar -C /path/to data/"
scp user@infra-node:/tmp/reprocessed.tar .
tar -xf reprocessed.tar
```

### Step 9: Visualize Locally

See [08_visualization.md](08_visualization.md) for loading the chunks into a local Prometheus + Grafana setup.

## Pros

- Minimal data transfer (only reprocessed chunks leave the node)
- Fast query execution (local network to Prometheus)
- Works with very large clusters
- No need to export raw TSDB data

## Cons

- Requires SSH access to the infra node (or `oc debug node/`)
- Token must be manually copied to the infra node
- promtool binary needs to be transferred to the node
- If the infra node is resource-constrained, promtool may compete for resources

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `connection refused` on service IP | Verify the service IP: `oc get svc prometheus-k8s -n openshift-monitoring` |
| `401 Unauthorized` | Token expired or wrong. Regenerate: `oc create token -n openshift-monitoring prometheus-k8s --duration 240h` |
| `missing IP SAN` | Ensure `insecure_skip_verify: true` is set in `http_settings.yml` |
| `query would load too many samples` | Split the problematic rule to a separate file, increase `--eval-interval` |
| Blocks not appearing in `data/` | Check promtool output for errors. Ensure time range is valid and has data |
