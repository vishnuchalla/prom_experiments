# Approach 5: Thanos Sidecar + Object Storage

## Overview

OpenShift's monitoring stack can be configured with a **Thanos sidecar** that uploads TSDB blocks to object storage (S3, GCS, Azure Blob, ODF/Noobaa). Once blocks are in object storage, you can download them and run recording rules locally.

This is the right approach if your cluster **already has Thanos configured** or you're using OpenShift Data Foundation (ODF).

## Architecture

```
┌─────────────────────────────────────────────────┐
│  OpenShift Cluster                               │
│                                                   │
│  prometheus-k8s-0 pod                             │
│  ┌──────────────┐  ┌────────────────┐             │
│  │ Prometheus    │  │ Thanos Sidecar │             │
│  │ (raw TSDB)   │──│ uploads blocks │──────┐      │
│  └──────────────┘  └────────────────┘      │      │
│                                             │      │
└─────────────────────────────────────────────│──────┘
                                              │
                                              ▼
                              ┌───────────────────────┐
                              │  Object Storage       │
                              │  (S3 / GCS / ODF)     │
                              │                       │
                              │  ├── 01KJGE.../       │
                              │  ├── 01KJGF.../       │
                              │  └── ...              │
                              └───────────┬───────────┘
                                          │
                                          │ Download (aws s3 cp / mc / gsutil)
                                          ▼
                              ┌───────────────────────┐
                              │  Local Machine        │
                              │                       │
                              │  raw-data/            │
                              │  ├── 01KJGE.../       │
                              │  └── 01KJGF.../       │
                              │      │                │
                              │      ▼                │
                              │  Prometheus + promtool│
                              │  → recording rules    │
                              │  → data/ (output)     │
                              └───────────────────────┘
```

## Step-by-Step

### Step 1: Check if Thanos is Already Configured

```bash
# Check if the cluster monitoring config has object storage configured
oc get configmap cluster-monitoring-config -n openshift-monitoring -o yaml

# Look for thanosQuerier or storage sections
# Check if thanos-sidecar container exists in prometheus pods
oc get pod prometheus-k8s-0 -n openshift-monitoring -o jsonpath='{.spec.containers[*].name}'
```

### Step 2: Configure Thanos Object Storage (if not already)

If Thanos is not configured, you need to create a secret with object storage credentials and update the cluster monitoring config.

**Create the object storage secret:**

```bash
# Example for S3-compatible storage
cat > thanos-storage.yml <<EOF
type: s3
config:
  bucket: prometheus-tsdb-backup
  endpoint: s3.amazonaws.com
  access_key: YOUR_ACCESS_KEY
  secret_key: YOUR_SECRET_KEY
  insecure: false
EOF

oc create secret generic thanos-objectstorage \
  -n openshift-monitoring \
  --from-file=thanos.yaml=thanos-storage.yml
```

**For ODF/Noobaa (already in-cluster):**

```bash
# Get the Noobaa S3 endpoint
oc get noobaa -n openshift-storage -o jsonpath='{.items[0].status.services.serviceS3.externalDNS[0]}'

# Create storage config pointing to Noobaa
cat > thanos-storage.yml <<EOF
type: s3
config:
  bucket: prometheus-thanos
  endpoint: s3-openshift-storage.apps.cluster.example.com
  access_key: $(oc get secret noobaa-admin -n openshift-storage -o jsonpath='{.data.AWS_ACCESS_KEY_ID}' | base64 -d)
  secret_key: $(oc get secret noobaa-admin -n openshift-storage -o jsonpath='{.data.AWS_SECRET_ACCESS_KEY}' | base64 -d)
  insecure: true
EOF
```

**Update cluster monitoring config:**

```bash
oc edit configmap cluster-monitoring-config -n openshift-monitoring
```

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-monitoring-config
  namespace: openshift-monitoring
data:
  config.yaml: |
    prometheusK8s:
      retention: 24h
      volumeClaimTemplate:
        spec:
          resources:
            requests:
              storage: 100Gi
    thanosQuerier:
      enableRequestLogging: true
```

### Step 3: Wait for Blocks to Upload

Thanos sidecar uploads compacted blocks (not WAL). This happens as Prometheus compacts blocks, typically every 2 hours.

```bash
# Check thanos-sidecar logs for upload activity
oc logs -n openshift-monitoring prometheus-k8s-0 -c thanos-sidecar --tail=50

# Look for lines like:
# msg="uploaded block" block=01KJGE...
```

### Step 4: Download Blocks from Object Storage

```bash
mkdir -p raw-data

# AWS S3
aws s3 sync s3://prometheus-tsdb-backup/ ./raw-data/ --exclude "*/wal/*"

# MinIO client (works with S3-compatible including Noobaa)
mc mirror mycluster/prometheus-tsdb-backup/ ./raw-data/

# Google Cloud Storage
gsutil -m rsync -r gs://prometheus-tsdb-backup/ ./raw-data/
```

### Step 5: Inspect Downloaded Blocks

```bash
promtool tsdb list -r raw-data/
```

### Step 6: Run Recording Rules Locally

Start local Prometheus and run recording rules (same as [Approach 3, Steps 5-6](03_export_raw_tsdb.md#step-5-start-local-prometheus-against-raw-data)).

```bash
# Start local Prometheus
./prometheus \
  --storage.tsdb.path=./raw-data \
  --storage.tsdb.retention.time=1y \
  --config.file=prometheus.yml

# Run recording rules
START_EPOCH=$(date +"%s" --date="2026-02-27 19:00:00")
END_EPOCH=$(date +"%s" --date="2026-02-27 20:00:00")

for rules_file in recording-rules.*.yml; do
  ./promtool tsdb create-blocks-from rules \
    --eval-interval=13s \
    --start=$START_EPOCH \
    --end=$END_EPOCH \
    --url=http://localhost:9090 \
    "$rules_file"
done
```

## Pros

- Clean separation: TSDB blocks are in durable object storage
- Can download blocks anytime (even after cluster is gone)
- Blocks are already compacted and deduplicated
- Works well with existing Thanos/ODF infrastructure
- No SSH to nodes needed

## Cons

- Requires object storage setup (S3, GCS, or ODF)
- Thanos sidecar uploads compacted blocks only (2h+ delay for new data)
- Object storage costs (if using cloud provider)
- Complex setup if Thanos is not already configured
- Still requires downloading the full raw blocks (large data transfer)

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Thanos sidecar not uploading | Check sidecar logs: `oc logs prometheus-k8s-0 -c thanos-sidecar -n openshift-monitoring` |
| Permission denied on object storage | Verify the secret credentials and bucket policy |
| Blocks missing for recent time range | Thanos only uploads compacted blocks. Wait for compaction (2h cycle) |
| `no such bucket` | Create the bucket first via cloud console or CLI |
| Downloaded blocks won't load | Check for `meta.json` in each block directory |
