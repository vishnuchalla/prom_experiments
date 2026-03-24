# Loading Reprocessed Chunks into Prometheus + Grafana

## Overview

After extracting and reprocessing chunks (from any of the approaches), this guide covers how to visualize them locally using Prometheus and Grafana.

## Prerequisites

- Reprocessed TSDB blocks in a directory (e.g., `./data/` or `./reprocessed-chunks/`)
- Prometheus binary (same version used for reprocessing, or newer)
- Grafana (for dashboards)

## Step 1: Download Prometheus and Grafana

```bash
# Prometheus
PROM_VERSION="3.9.1"
curl -LO https://github.com/prometheus/prometheus/releases/download/v${PROM_VERSION}/prometheus-${PROM_VERSION}.linux-amd64.tar.gz
tar -xzf prometheus-${PROM_VERSION}.linux-amd64.tar.gz

# Grafana
GRAFANA_VERSION="12.3.1"
curl -LO https://dl.grafana.com/oss/release/grafana-${GRAFANA_VERSION}.linux-amd64.tar.gz
tar -xzf grafana-${GRAFANA_VERSION}.linux-amd64.tar.gz
```

## Step 2: Prepare the Data Directory

If your reprocessed blocks are in `./data/`:

```bash
# List blocks to verify
./prometheus-${PROM_VERSION}.linux-amd64/promtool tsdb list -r ./data/
```

You should see your blocks with time ranges and sizes.

## Step 3: Start Prometheus

```bash
# Create minimal config (no scraping needed)
cat > prometheus.yml <<EOF
global:
  scrape_interval: 15s
EOF

# Start Prometheus
./prometheus-${PROM_VERSION}.linux-amd64/prometheus \
  --storage.tsdb.path=./data \
  --storage.tsdb.max-block-duration=18h \
  --storage.tsdb.retention.time=1y \
  --config.file=./prometheus.yml \
  --web.listen-address=:9090
```

### Why these flags?

| Flag | Purpose |
|------|---------|
| `--storage.tsdb.path` | Points to the directory containing your blocks |
| `--storage.tsdb.max-block-duration=18h` | Prevents over-compaction of imported blocks |
| `--storage.tsdb.retention.time=1y` | Ensures old data isn't garbage-collected |

On first startup, Prometheus may compact many small blocks into larger ones. This is normal and reduces the block count.

## Step 4: Verify Data in Prometheus

Open http://localhost:9090 and run a test query:

```promql
# List all available metrics
{__name__=~"recording_rule:.*"}
```

Or via curl:

```bash
curl -s 'http://localhost:9090/api/v1/label/__name__/values' | python3 -m json.tool
```

## Step 5: Start Grafana

In a separate terminal:

```bash
cd grafana-${GRAFANA_VERSION}
./bin/grafana server
```

Grafana starts on http://localhost:3000 (default credentials: `admin` / `admin`).

## Step 6: Add Prometheus as a Data Source

1. Open http://localhost:3000
2. Go to **Connections** > **Data sources** > **Add data source**
3. Select **Prometheus**
4. Set URL: `http://localhost:9090`
5. Click **Save & Test**

You should see "Successfully queried the Prometheus API."

## Step 7: Import Dashboards

If you have dashboard JSON files that use the recording rule metrics:

1. Go to **Dashboards** > **New** > **Import**
2. Upload the JSON file or paste its contents
3. Select the Prometheus data source you just created
4. Click **Import**

### Dashboard JSON files

These are typically tailored dashboards where panel queries reference the recording rule metric names (e.g., `recording_rule:etcd_disk_backend_commit_duration:p99`) instead of raw metrics.

## Step 8: Set the Time Range

In Grafana, set the time picker to match the time range of your data. If you don't see data, the time range is likely wrong.

```
Example: If your blocks cover 2026-02-27 19:00 to 20:00 UTC,
set Grafana to: From: 2026-02-27 19:00:00 To: 2026-02-27 20:00:00
```

## Quick Start Script

```bash
#!/bin/bash
# start_visualization.sh
# Usage: ./start_visualization.sh /path/to/data

DATA_DIR="${1:-./data}"
PROM_DIR="./prometheus-3.9.1.linux-amd64"
GRAFANA_DIR="./grafana-12.3.1"

# Verify data exists
if [ ! -d "$DATA_DIR" ]; then
  echo "Error: Data directory $DATA_DIR does not exist"
  exit 1
fi

echo "Starting Prometheus on :9090 with data from $DATA_DIR"
$PROM_DIR/prometheus \
  --storage.tsdb.path="$DATA_DIR" \
  --storage.tsdb.max-block-duration=18h \
  --storage.tsdb.retention.time=1y \
  --config.file=prometheus.yml \
  --web.listen-address=:9090 &
PROM_PID=$!

sleep 2

echo "Starting Grafana on :3000"
cd $GRAFANA_DIR && ./bin/grafana server &
GRAFANA_PID=$!
cd - > /dev/null

echo ""
echo "==================================="
echo "Prometheus: http://localhost:9090"
echo "Grafana:    http://localhost:3000"
echo "==================================="
echo ""
echo "Press Ctrl+C to stop both"

trap "kill $PROM_PID $GRAFANA_PID 2>/dev/null; exit" INT
wait
```

```bash
chmod +x start_visualization.sh
./start_visualization.sh ./data
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| No data in Grafana | Check the time range matches your block timestamps |
| "No data points" | Verify metric names in Prometheus UI first |
| Prometheus won't start | Remove stale `lock` file: `rm data/lock` |
| Blocks not showing up | Run `promtool tsdb list -r data/` to verify blocks exist |
| Compaction taking too long | Normal for many small blocks on first startup. Wait for it to complete. |
| Port already in use | Change `--web.listen-address` to another port |
