# Approach 3: Export Raw TSDB Blocks, Reprocess Locally

## Overview

Copy the raw Prometheus TSDB data out of the cluster, then run recording rules locally against a local Prometheus instance loaded with that data. This gives you full access to the raw data for exploration **and** the ability to reprocess with recording rules offline.

## Architecture

```
┌─────────────────────────────────────────────┐
│  OpenShift Cluster                           │
│                                              │
│  prometheus-k8s-0 pod                        │
│  ┌──────────────────────────────────┐        │
│  │  /prometheus/                    │        │
│  │  ├── 01KJGE.../ (TSDB block)    │        │
│  │  ├── 01KJGF.../ (TSDB block)    │        │
│  │  ├── wal/                       │        │
│  │  └── ...                        │        │
│  └──────────────────────────────────┘        │
└──────────────┬───────────────────────────────┘
               │  oc rsync / oc cp
               ▼
┌──────────────────────────────────────────────┐
│  Local Machine                                │
│                                               │
│  raw-data/                                    │
│  ├── 01KJGE.../     (raw blocks)              │
│  └── 01KJGF.../                               │
│          │                                    │
│          ▼                                    │
│  ┌───────────────┐     ┌────────────────┐     │
│  │ Local         │     │  promtool      │     │
│  │ Prometheus    │◄────│  recording     │     │
│  │ (serves raw)  │     │  rules         │     │
│  │ :9090         │     │  Output: data/ │     │
│  └───────────────┘     └────────────────┘     │
└───────────────────────────────────────────────┘
```

## Step-by-Step

### Step 1: Identify TSDB Data Location in the Pod

```bash
# Check the Prometheus pod's TSDB path
oc exec -n openshift-monitoring prometheus-k8s-0 -c prometheus -- df -h /prometheus
oc exec -n openshift-monitoring prometheus-k8s-0 -c prometheus -- ls /prometheus/
```

Typical output:
```
chunks_head  lock  queries.active  wal
01KJGENJ88DKB56D2E88P4J8QB
01KJGFAB12CDE...
```

### Step 2: List Blocks to Identify What to Copy

```bash
# See block time ranges (requires promtool in the container or locally)
oc exec -n openshift-monitoring prometheus-k8s-0 -c prometheus -- \
  /bin/promtool tsdb list -r /prometheus/
```

If `promtool` is not available in the container, copy the data first and inspect locally.

### Step 3: Copy Raw TSDB Data Out of the Cluster

**Option A: oc rsync (preferred for large data)**

```bash
mkdir -p raw-data

# Sync the entire TSDB directory
oc rsync -n openshift-monitoring \
  prometheus-k8s-0:/prometheus/ \
  ./raw-data/ \
  -c prometheus \
  --exclude='wal' \
  --exclude='chunks_head' \
  --exclude='lock' \
  --exclude='queries.active'
```

> **Why exclude `wal/` and `chunks_head/`?** These are in-flight data that may be incomplete. The compacted blocks (directories named with ULIDs) contain the finalized data.

**Option B: oc cp (simpler, but slower for large data)**

```bash
# Copy specific blocks
oc cp -n openshift-monitoring -c prometheus \
  prometheus-k8s-0:/prometheus/01KJGENJ88DKB56D2E88P4J8QB \
  ./raw-data/01KJGENJ88DKB56D2E88P4J8QB
```

**Option C: tar + oc exec (best compression)**

```bash
# Create tarball inside the pod, stream it out
oc exec -n openshift-monitoring prometheus-k8s-0 -c prometheus -- \
  tar cf - -C /prometheus --exclude='wal' --exclude='chunks_head' --exclude='lock' . \
  > raw-data.tar

tar -xf raw-data.tar -C raw-data/
```

### Step 4: Inspect the Data Locally

```bash
promtool tsdb list -r raw-data/
```

Example:
```
BLOCK ULID                  MIN TIME                       MAX TIME                       DURATION     NUM SAMPLES  NUM CHUNKS  NUM SERIES  SIZE
01KJGENJ88DKB56D2E88P4J8QB  2026-02-27 18:02:04 +0000 UTC  2026-02-27 20:00:00 +0000 UTC  1h57m55s     653853046    9330055     8651540     2GiB
```

### Step 5: Start Local Prometheus Against Raw Data

```bash
# Create a minimal prometheus.yml
cat > prometheus.yml <<EOF
global:
  scrape_interval: 15s
EOF

# Start Prometheus pointing to the raw data
./prometheus \
  --storage.tsdb.path=./raw-data \
  --storage.tsdb.max-block-duration=18h \
  --storage.tsdb.retention.time=1y \
  --config.file=./prometheus.yml \
  --web.listen-address=:9090
```

Verify it's serving data: `curl -s http://localhost:9090/api/v1/query?query=up`

### Step 6: Run Recording Rules Against Local Prometheus

```bash
START_EPOCH=1772218800  # your start time
END_EPOCH=1772222400    # your end time

for rules_file in recording-rules.etcd-dashboard.yml \
                   recording-rules.ocp-performance-dashboard.yml \
                   recording-rules.api-performance.yml; do

  echo "=== Processing: $rules_file ==="
  ./promtool tsdb create-blocks-from rules \
    --eval-interval=13s \
    --start=$START_EPOCH \
    --end=$END_EPOCH \
    --url=http://localhost:9090 \
    "$rules_file"
done
```

> **Note:** No `--http.config.file` needed since local Prometheus has no auth.

### Step 7: Merge Reprocessed Blocks with Raw (Optional)

If you want both raw and reprocessed data available:

```bash
# Move reprocessed blocks into the raw data directory
mv data/01* raw-data/

# Restart Prometheus -- it will compact overlapping blocks on startup
```

Or keep them separate and point a second Prometheus instance at `data/`.

## Selective Block Export

If the full TSDB is too large, export only specific blocks:

```bash
# List blocks with time ranges
oc exec -n openshift-monitoring prometheus-k8s-0 -c prometheus -- \
  /bin/promtool tsdb list -r /prometheus/ 2>/dev/null

# Copy only the blocks that cover your time range
oc cp -n openshift-monitoring -c prometheus \
  prometheus-k8s-0:/prometheus/01KJGENJ88DKB56D2E88P4J8QB \
  ./raw-data/01KJGENJ88DKB56D2E88P4J8QB
```

## Pros

- Full offline access to raw data (can run any query, not just recording rules)
- No dependency on cluster once data is copied
- Can re-run recording rules with different parameters without re-downloading
- Local Prometheus is fast with no network overhead

## Cons

- **Large data transfer** -- raw TSDB can be hundreds of GBs for large clusters
- Requires significant local disk space
- The copy process can take a long time
- Data is a point-in-time snapshot (no live updates)
- WAL data (most recent, uncommitted) is not included

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `oc rsync` fails mid-transfer | Re-run -- rsync is resumable by nature |
| `oc cp` timeout | Use the tar + oc exec streaming approach instead |
| Prometheus won't start on copied data | Remove `lock` file if present: `rm raw-data/lock` |
| "block time out of bounds" | Check `--storage.tsdb.retention.time` is long enough |
| Disk space issues | Use selective block export, or increase eval-interval |
