# Approach 2: Port-Forward + Local promtool

## Overview

Use `oc port-forward` to tunnel the in-cluster Prometheus to your local machine, then run `promtool` locally. No SSH to infra nodes needed -- just `oc` access.

This is the **simplest** approach and works well for small-medium clusters or shorter time ranges.

## Architecture

```
┌──────────────────────────────────────────────┐
│  OpenShift Cluster                            │
│                                               │
│  ┌────────────────────────────────────┐       │
│  │  openshift-monitoring namespace    │       │
│  │                                    │       │
│  │  prometheus-k8s-0 (pod)            │       │
│  │  ┌──────────┐                      │       │
│  │  │Prometheus│ :9091                │       │
│  │  │Raw TSDB  │◄──────┐             │       │
│  │  └──────────┘       │             │       │
│  └─────────────────────│─────────────┘       │
│                        │                      │
└────────────────────────│──────────────────────┘
                         │  oc port-forward
                         │  localhost:9091 -> pod:9091
┌────────────────────────│──────────────────────┐
│  Local Machine         │                      │
│                        ▼                      │
│  ┌──────────────────────────┐                 │
│  │ promtool                 │                 │
│  │ --url=https://localhost:  │                 │
│  │         9091              │                 │
│  │ --http.config.file ...   │                 │
│  │                          │                 │
│  │ Output: ./data/          │                 │
│  └──────────────────────────┘                 │
└───────────────────────────────────────────────┘
```

## Step-by-Step

### Step 1: Set Up Port-Forward

Open a dedicated terminal for the port-forward (it runs in the foreground):

```bash
# Terminal 1: Keep this running
oc port-forward -n openshift-monitoring pod/prometheus-k8s-0 9091:9091
```

You should see:
```
Forwarding from 127.0.0.1:9091 -> 9091
Forwarding from [::1]:9091 -> 9091
```

> **Tip:** If port 9091 is taken locally, use a different local port: `oc port-forward ... 19091:9091` and adjust the URL accordingly.

### Step 2: Generate an Authentication Token

In a second terminal:

```bash
export TOKEN=$(oc create token -n openshift-monitoring prometheus-k8s --duration 240h)
```

### Step 3: Create HTTP Config File

```bash
cat > http_settings.yml <<EOF
tls_config:
  insecure_skip_verify: true
authorization:
  type: Bearer
  credentials: ${TOKEN}
EOF
```

> **Note:** Here we use shell variable expansion in the heredoc (no quotes around `EOF`), so `${TOKEN}` is substituted with the actual value.

### Step 4: Verify Connectivity

```bash
# Quick test -- query Prometheus through the tunnel
curl -sk -H "Authorization: Bearer ${TOKEN}" \
  https://localhost:9091/api/v1/query?query=up | head -c 200
```

You should see JSON output with `"status":"success"`.

### Step 5: Determine Time Range

```bash
START="2026-02-27 19:00:00"
END="2026-02-27 20:00:00"
START_EPOCH=$(date +"%s" --date="$START")
END_EPOCH=$(date +"%s" --date="$END")
```

### Step 6: Run promtool

```bash
# Ensure promtool is in PATH
export PROMTOOL=./prometheus-3.9.1.linux-amd64/promtool

for rules_file in recording-rules.etcd-dashboard.yml \
                   recording-rules.ocp-performance-dashboard.yml \
                   recording-rules.api-performance.yml; do

  echo "=== Processing: $rules_file ==="
  $PROMTOOL tsdb create-blocks-from rules \
    --eval-interval=13s \
    --start=$START_EPOCH \
    --end=$END_EPOCH \
    --url=https://localhost:9091 \
    --http.config.file http_settings.yml \
    "$rules_file"
done
```

### Step 7: Verify Output

```bash
# List created blocks
ls -la data/

# Inspect blocks
$PROMTOOL tsdb list -r data/
```

### Step 8: Visualize

See [08_visualization.md](08_visualization.md).

## Performance Considerations

The port-forward approach sends all query traffic through the `oc port-forward` tunnel, which is:
- Single-threaded and uses the Kubernetes API server as a proxy
- Slower than direct network access (Approach 1)
- Subject to timeouts on very large queries

### Mitigations

| Issue | Mitigation |
|-------|------------|
| Slow queries | Increase `--eval-interval` (e.g., `30s` or `60s`) |
| Port-forward drops | Restart it; promtool will retry if connection returns |
| Query timeouts | Reduce time range, split into smaller windows |
| OOM on large queries | Split problematic rules into separate files with larger eval-interval |

### Splitting Time Ranges

For large time ranges, you can process in chunks:

```bash
# Process 1-hour windows
WINDOW=3600  # 1 hour in seconds
for ((t=START_EPOCH; t<END_EPOCH; t+=WINDOW)); do
  WINDOW_END=$((t + WINDOW))
  if [ $WINDOW_END -gt $END_EPOCH ]; then
    WINDOW_END=$END_EPOCH
  fi
  echo "Processing window: $t to $WINDOW_END"
  $PROMTOOL tsdb create-blocks-from rules \
    --eval-interval=13s \
    --start=$t \
    --end=$WINDOW_END \
    --url=https://localhost:9091 \
    --http.config.file http_settings.yml \
    recording-rules.ocp-performance-dashboard.yml
done
```

## Pros

- No SSH access to cluster nodes required
- Everything runs locally -- easy to iterate
- Simple setup (just `oc` access needed)
- Output is already on your local machine

## Cons

- Port-forward is slow for large data volumes
- Tunnel can drop on long-running operations
- All query data traverses the API server
- May hit query timeouts on large clusters with wide time ranges

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `port-forward` keeps disconnecting | Use a wrapper script to auto-restart: `while true; do oc port-forward ...; sleep 2; done` |
| `context deadline exceeded` | Prometheus query is too heavy. Increase eval-interval or narrow time range |
| `connection refused` on localhost:9091 | Port-forward not running. Check Terminal 1 |
| `x509: certificate signed by unknown authority` | Ensure `insecure_skip_verify: true` in http_settings.yml |
