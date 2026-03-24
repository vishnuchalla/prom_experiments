# Extracting Prometheus Chunks from In-Cluster Prometheus Using Recording Rules

## Problem Statement

You have an OpenShift cluster with Prometheus running in-cluster (typically in `openshift-monitoring` namespace). You want to extract specific metrics as **reprocessed chunks** using **Prometheus recording rules**, so that the resulting data is smaller, pre-aggregated, and ready for visualization in Grafana dashboards (e.g., dittybopper).

## Why Recording Rules?

Raw Prometheus TSDB data from large clusters (100+ nodes) can be **hundreds of GBs**. Recording rules let you:

- Pre-compute expensive queries (e.g., `rate()`, `sum() by ()`)
- Reduce data volume by orders of magnitude (GBs -> MBs)
- Create chunks that map directly to dashboard panels
- Avoid "query would load too many samples" errors during visualization

## Approaches Compared

| # | Approach | Data Copied Off Cluster | Where promtool Runs | Complexity | Best For |
|---|----------|------------------------|---------------------|------------|----------|
| 1 | [Direct on infra node](01_direct_on_infra_node.md) | Only reprocessed chunks | Infra node (co-located with Prometheus) | Medium | Large clusters, minimal data transfer |
| 2 | [Port-forward + local promtool](02_port_forward_local.md) | Only reprocessed chunks | Your local machine / bastion | Low | Small-medium clusters, quick experiments |
| 3 | [Export raw TSDB, reprocess locally](03_export_raw_tsdb.md) | Full raw TSDB blocks | Local machine | High | When you need raw data + reprocessed, offline work |
| 4 | [Remote write to external Prometheus](04_remote_write.md) | Streamed via remote-write | External Prometheus | Medium-High | Continuous collection, long-running environments |
| 5 | [Thanos sidecar + object storage](05_thanos_sidecar.md) | Via object storage (S3/GCS) | Local machine | High | Environments already using Thanos/ODF |
| 6 | [HTTP API query + dump](06_api_query_dump.md) | Query results as JSON/CSV | Local machine | Low | Ad-hoc queries, small time ranges, scripting |
| 7 | [oc debug node](09_oc_debug_node.md) | Only reprocessed chunks | Infra node (via debug pod) | Medium | No SSH access, cluster-admin only environments |

## Quick Decision Guide

```
Do you have SSH access to the infra node where Prometheus runs?
  |
  +-- YES --> Is the raw TSDB very large (>50GB)?
  |             |
  |             +-- YES --> Approach 1 (Direct on infra node)
  |             +-- NO  --> Approach 3 (Export raw TSDB) or Approach 1
  |
  +-- NO  --> Do you have cluster-admin / oc debug access?
                |
                +-- YES --> Approach 7 (oc debug node) -- same benefits as
                |           Approach 1, no SSH needed
                |
                +-- NO  --> Can you oc port-forward to Prometheus?
                              |
                              +-- YES --> Is the cluster small-medium (<100 nodes)?
                              |             |
                              |             +-- YES --> Approach 2 (Port-forward + local promtool)
                              |             +-- NO  --> Approach 2 (but watch for query timeouts)
                              |
                              +-- NO  --> Is Thanos/remote-write already configured?
                                            |
                                            +-- YES --> Approach 4 or 5
                                            +-- NO  --> Approach 6 (API query as fallback)
```

## Prerequisites (Common to All Approaches)

1. **promtool binary** - Bundled with Prometheus. Download from [prometheus.io/download](https://prometheus.io/download/)
2. **Recording rules YAML files** - Define what metrics to pre-compute
3. **oc CLI** - For OpenShift cluster access
4. **Time range** - Know the start/end epoch seconds for the data window you care about

### Getting promtool

```bash
# Download Prometheus (promtool is included)
PROM_VERSION="3.9.1"
curl -LO https://github.com/prometheus/prometheus/releases/download/v${PROM_VERSION}/prometheus-${PROM_VERSION}.linux-amd64.tar.gz
tar -xzf prometheus-${PROM_VERSION}.linux-amd64.tar.gz
export PATH=$PWD/prometheus-${PROM_VERSION}.linux-amd64:$PATH

# Verify
promtool --version
```

### Determining Time Range

```bash
# If you have local TSDB blocks, list them:
promtool tsdb list -r /path/to/tsdb-data/

# Convert human-readable to epoch seconds:
START="2026-02-27 19:00:00"
END="2026-02-27 20:00:00"
START_EPOCH=$(date +"%s" --date="$START")
END_EPOCH=$(date +"%s" --date="$END")
echo "Start: $START_EPOCH  End: $END_EPOCH"
```

## File Index

- [00_overview.md](00_overview.md) - This file (start here)
- [01_direct_on_infra_node.md](01_direct_on_infra_node.md) - Run promtool directly on the infra node
- [02_port_forward_local.md](02_port_forward_local.md) - Port-forward and run promtool locally
- [03_export_raw_tsdb.md](03_export_raw_tsdb.md) - Export raw TSDB blocks, reprocess locally
- [04_remote_write.md](04_remote_write.md) - Use remote-write to stream data out
- [05_thanos_sidecar.md](05_thanos_sidecar.md) - Use Thanos sidecar and object storage
- [06_api_query_dump.md](06_api_query_dump.md) - HTTP API-based query and dump
- [07_recording_rules_reference.md](07_recording_rules_reference.md) - How to write and structure recording rules
- [08_visualization.md](08_visualization.md) - Loading reprocessed chunks into Prometheus + Grafana
- [09_oc_debug_node.md](09_oc_debug_node.md) - Use `oc debug node/` instead of SSH (no SSH needed)
