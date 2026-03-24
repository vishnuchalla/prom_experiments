# Approach 6: HTTP API Query + Dump

## Overview

Use the Prometheus HTTP API to query specific metrics and save the results as JSON or CSV. This is the simplest approach and doesn't require `promtool` at all -- just `curl` and `oc`. However, it produces **query results**, not TSDB blocks, so you'll need to either import them or work with them differently.

Best for ad-hoc queries, small time ranges, or when you just need the data in a scriptable format.

## Architecture

```
┌──────────────────────────────────────────┐
│  OpenShift Cluster                        │
│                                           │
│  Prometheus :9091                         │
│  /api/v1/query_range ◄────────────────┐   │
│                                       │   │
└───────────────────────────────────────│───┘
                                        │
                      oc port-forward / route
                                        │
┌───────────────────────────────────────│───┐
│  Local Machine                        │   │
│                                       │   │
│  curl / script ──────────────────────┘   │
│    │                                      │
│    ├── results.json                       │
│    ├── results.csv                        │
│    └── (optionally import into local      │
│        Prometheus via backfill)           │
└───────────────────────────────────────────┘
```

## Step-by-Step

### Step 1: Set Up Access

**Option A: Port-forward**

```bash
# Terminal 1
oc port-forward -n openshift-monitoring pod/prometheus-k8s-0 9091:9091
```

**Option B: OpenShift Route (if exposed)**

```bash
PROM_URL=$(oc get route prometheus-k8s -n openshift-monitoring -o jsonpath='{.spec.host}' 2>/dev/null)
# If no route exists, use port-forward instead
```

### Step 2: Get Authentication Token

```bash
export TOKEN=$(oc create token -n openshift-monitoring prometheus-k8s --duration 24h)
```

### Step 3: Query Instant Values

```bash
# Single point-in-time query
curl -sk \
  -H "Authorization: Bearer ${TOKEN}" \
  "https://localhost:9091/api/v1/query?query=up" | python3 -m json.tool
```

### Step 4: Query Range Data (Time Series)

This is the primary API for extracting time-series data:

```bash
START_EPOCH=$(date +"%s" --date="2026-02-27 19:00:00")
END_EPOCH=$(date +"%s" --date="2026-02-27 20:00:00")
STEP="30s"

# Query a specific metric over a time range
curl -sk \
  -H "Authorization: Bearer ${TOKEN}" \
  --data-urlencode "query=sum(rate(apiserver_request_total[5m])) by (verb, resource)" \
  --data-urlencode "start=${START_EPOCH}" \
  --data-urlencode "end=${END_EPOCH}" \
  --data-urlencode "step=${STEP}" \
  "https://localhost:9091/api/v1/query_range" > apiserver_requests.json
```

### Step 5: Batch Query Multiple Metrics

Create a script to extract all the metrics you need:

```bash
#!/bin/bash
# extract_metrics.sh

TOKEN=$(oc create token -n openshift-monitoring prometheus-k8s --duration 24h)
BASE_URL="https://localhost:9091"
START_EPOCH=$(date +"%s" --date="2026-02-27 19:00:00")
END_EPOCH=$(date +"%s" --date="2026-02-27 20:00:00")
STEP="30s"
OUTPUT_DIR="./query_results"

mkdir -p "$OUTPUT_DIR"

# Define queries (same as your recording rules)
declare -A QUERIES=(
  ["etcd_commit_duration"]="histogram_quantile(0.99, rate(etcd_disk_backend_commit_duration_seconds_bucket[5m]))"
  ["etcd_leader_changes"]="changes(etcd_server_leader_changes_seen_total[5m])"
  ["apiserver_request_rate"]="sum(rate(apiserver_request_total[5m])) by (verb, resource, code)"
  ["node_cpu_usage"]="sum(rate(node_cpu_seconds_total[2m])) by (instance, mode) * 100"
  ["container_memory"]="sum(container_memory_working_set_bytes) by (namespace, pod)"
)

for name in "${!QUERIES[@]}"; do
  echo "Querying: $name"
  curl -sk \
    -H "Authorization: Bearer ${TOKEN}" \
    --data-urlencode "query=${QUERIES[$name]}" \
    --data-urlencode "start=${START_EPOCH}" \
    --data-urlencode "end=${END_EPOCH}" \
    --data-urlencode "step=${STEP}" \
    "${BASE_URL}/api/v1/query_range" > "${OUTPUT_DIR}/${name}.json"
  echo "  -> Saved to ${OUTPUT_DIR}/${name}.json"
done

echo "Done. Results in ${OUTPUT_DIR}/"
```

```bash
chmod +x extract_metrics.sh
./extract_metrics.sh
```

### Step 6: Convert JSON to CSV (Optional)

```python
#!/usr/bin/env python3
# json_to_csv.py
import json
import csv
import sys

with open(sys.argv[1]) as f:
    data = json.load(f)

output_file = sys.argv[1].replace('.json', '.csv')

with open(output_file, 'w', newline='') as csvfile:
    writer = None
    for result in data.get('data', {}).get('result', []):
        labels = result['metric']
        for timestamp, value in result['values']:
            row = {**labels, 'timestamp': timestamp, 'value': value}
            if writer is None:
                writer = csv.DictWriter(csvfile, fieldnames=row.keys())
                writer.writeheader()
            writer.writerow(row)

print(f"Written to {output_file}")
```

```bash
python3 json_to_csv.py query_results/apiserver_request_rate.json
```

### Step 7: Import into Local Prometheus via Backfill (Optional)

If you want the queried data as TSDB blocks (for Grafana visualization), use `promtool tsdb create-blocks-from openmetrics`:

```bash
# First convert JSON to OpenMetrics format
python3 -c "
import json, sys
with open(sys.argv[1]) as f:
    data = json.load(f)
for result in data.get('data', {}).get('result', []):
    name = result['metric'].get('__name__', 'custom_metric')
    labels = ','.join(f'{k}=\"{v}\"' for k, v in result['metric'].items() if k != '__name__')
    for ts, val in result['values']:
        ts_ms = int(float(ts) * 1000)
        if labels:
            print(f'{name}{{{labels}}} {val} {ts_ms}')
        else:
            print(f'{name} {val} {ts_ms}')
print('# EOF')
" query_results/metric.json > metric.openmetrics

# Import into TSDB blocks
promtool tsdb create-blocks-from openmetrics metric.openmetrics
```

## API Reference

| Endpoint | Purpose | Method |
|----------|---------|--------|
| `/api/v1/query` | Instant query (single point in time) | GET/POST |
| `/api/v1/query_range` | Range query (time series) | GET/POST |
| `/api/v1/series` | Find series matching label selectors | GET/POST |
| `/api/v1/labels` | List all label names | GET |
| `/api/v1/label/<name>/values` | List values for a label | GET |
| `/api/v1/metadata` | Metric metadata | GET |

## Pros

- Simplest setup -- just `curl` and `oc`
- No need for promtool or SSH access
- Precise control over what data you extract
- Results are immediately usable (JSON/CSV)
- Works with any Prometheus (not just OpenShift)
- Good for scripting and automation

## Cons

- Not TSDB blocks -- extra steps needed for Grafana visualization
- Limited by Prometheus query timeout (default 2 minutes)
- High-cardinality queries may fail with "too many samples"
- Must manually define each query (can't just point at recording rules files)
- Step size affects data resolution vs. response size
- Large time ranges with small steps produce huge JSON responses

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `422 Unprocessable Entity` | Query syntax error. Test in Prometheus UI first |
| `503 Service Unavailable` | Prometheus is overloaded. Increase step or narrow time range |
| Response truncated | Increase curl timeout: `curl --max-time 300 ...` |
| "exceeded maximum resolution" | Increase the `step` parameter |
| "query processing would load too many samples" | Narrow time range or simplify the query |
