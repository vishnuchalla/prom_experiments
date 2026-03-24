# Recording Rules Reference

## What Are Recording Rules?

Recording rules let you **pre-compute frequently used or expensive PromQL expressions** and save them as new time series. When used with `promtool tsdb create-blocks-from rules`, they retroactively create TSDB blocks from historical data.

## Recording Rules File Format

```yaml
groups:
  - name: etcd-dashboard-rules
    rules:
      - record: recording_rule:etcd_disk_backend_commit_duration:p99
        expr: histogram_quantile(0.99, rate(etcd_disk_backend_commit_duration_seconds_bucket[5m]))

      - record: recording_rule:etcd_leader_changes:rate5m
        expr: changes(etcd_server_leader_changes_seen_total[5m])

  - name: api-performance-rules
    rules:
      - record: recording_rule:apiserver_request:rate5m
        expr: sum(rate(apiserver_request_total[5m])) by (verb, resource, code)
```

### Key Fields

| Field | Description |
|-------|-------------|
| `groups[].name` | Logical grouping name (for organization) |
| `rules[].record` | Name of the new metric to create |
| `rules[].expr` | PromQL expression to evaluate |
| `rules[].labels` | (Optional) Extra labels to add to the result |

### Naming Convention

The Prometheus community recommends: `level:metric:operations`

```yaml
# Examples:
- record: cluster:apiserver_request_total:rate5m
  expr: sum(rate(apiserver_request_total[5m])) by (cluster, verb)

- record: node:node_cpu_seconds_total:rate2m
  expr: sum(rate(node_cpu_seconds_total[2m])) by (instance, mode) * 100
```

## Using Recording Rules with promtool

### Basic Syntax

```bash
promtool tsdb create-blocks-from rules \
  --eval-interval=<interval> \
  --start=<epoch_seconds> \
  --end=<epoch_seconds> \
  [--url=<prometheus_url>] \
  [--http.config.file=<auth_config>] \
  <rules_file.yml>
```

### Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `--eval-interval` | How often to evaluate the rules | Required |
| `--start` | Start time (unix epoch seconds) | Required |
| `--end` | End time (unix epoch seconds) | Required |
| `--url` | Prometheus URL to query | `http://localhost:9090` |
| `--http.config.file` | Auth config for HTTPS/token | None (no auth) |

### eval-interval Guidance

| Scenario | Recommended | Why |
|----------|-------------|-----|
| Standard dashboards | `13s` or `15s` | Matches typical scrape interval, high resolution |
| Large clusters (500+ nodes) | `30s` | Reduces memory pressure |
| Very expensive queries | `60s` | Prevents OOM on high-cardinality metrics |
| Quick overview | `5m` | Fast processing, lower resolution |

Lower eval-interval = more data points = more memory and processing time.

## Example Recording Rules Files

### etcd Dashboard

```yaml
# recording-rules.etcd-dashboard.yml
groups:
  - name: etcd-recording-rules
    rules:
      - record: recording_rule:etcd_disk_backend_commit_duration:p99
        expr: histogram_quantile(0.99, rate(etcd_disk_backend_commit_duration_seconds_bucket[5m]))

      - record: recording_rule:etcd_disk_wal_fsync_duration:p99
        expr: histogram_quantile(0.99, rate(etcd_disk_wal_fsync_duration_seconds_bucket[5m]))

      - record: recording_rule:etcd_network_peer_round_trip:p99
        expr: histogram_quantile(0.99, rate(etcd_network_peer_round_trip_time_seconds_bucket[5m]))

      - record: recording_rule:etcd_server_leader_changes:changes
        expr: changes(etcd_server_leader_changes_seen_total[5m])

      - record: recording_rule:etcd_mvcc_db_total_size
        expr: etcd_mvcc_db_total_size_in_bytes

      - record: recording_rule:etcd_server_proposals_failed:rate
        expr: rate(etcd_server_proposals_failed_total[5m])
```

### OCP Performance Dashboard

```yaml
# recording-rules.ocp-performance-dashboard.yml
groups:
  - name: ocp-performance-rules
    rules:
      - record: recording_rule:container_memory_working_set:sum_by_namespace
        expr: sum(container_memory_working_set_bytes{container!=""}) by (namespace)

      - record: recording_rule:kubelet_running_pods:count
        expr: kubelet_running_pods

      - record: recording_rule:cluster_version
        expr: cluster_version{type="completed"}

      - record: recording_rule:node_role_os_version
        expr: node_role_os_version_machine
```

### Problematic High-Cardinality Rule (separate file)

```yaml
# recording-rules.ocp-performance-dashboard.node_cpu_workers.yml
# Run this with --eval-interval=30s or higher
groups:
  - name: node-cpu-workers
    rules:
      - record: recording_rule:node_cpu_seconds:rate_by_instance_mode
        expr: sum(rate(node_cpu_seconds_total[2m:30s])) by (instance, mode) * 100
```

### API Performance Dashboard

```yaml
# recording-rules.api-performance.yml
groups:
  - name: api-performance-rules
    rules:
      - record: recording_rule:apiserver_request:rate5m_by_verb_resource_code
        expr: sum(rate(apiserver_request_total[5m])) by (verb, resource, code)

      - record: recording_rule:apiserver_request_duration:p99_by_verb_resource
        expr: histogram_quantile(0.99, sum(rate(apiserver_request_duration_seconds_bucket[5m])) by (le, verb, resource))

      - record: recording_rule:apiserver_current_inflight_requests
        expr: apiserver_current_inflight_requests
```

## Validating Recording Rules

```bash
# Check syntax before running
promtool check rules recording-rules.etcd-dashboard.yml
```

Expected output:
```
Checking recording-rules.etcd-dashboard.yml
  SUCCESS: 6 rules found
```

## Output: What Gets Created

Running `promtool tsdb create-blocks-from rules` creates a `data/` directory with TSDB blocks:

```
data/
├── 01JK3F7A...  (block 1)
│   ├── chunks/
│   │   └── 000001
│   ├── index
│   ├── meta.json
│   └── tombstones
├── 01JK3F7B...  (block 2)
│   └── ...
└── ...
```

Each block covers a maximum time duration. Long time ranges produce many blocks, but they get compacted when loaded into Prometheus.

## Tips

- **One rules file per dashboard** keeps things organized
- **Split expensive rules** into separate files so you can use different eval-intervals
- **Test expressions** in the Prometheus UI before putting them in rules files
- **Validate** with `promtool check rules` before running
- Block output goes to `./data/` relative to where you run promtool -- plan your directory structure accordingly
