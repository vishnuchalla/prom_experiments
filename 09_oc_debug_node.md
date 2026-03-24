# Approach 7: Using `oc debug node/` to Run promtool on the Node

## Overview

Use `oc debug node/<node-name>` to get a privileged shell on the infra node where Prometheus is running -- **without needing SSH access**. From inside the debug pod, you can access the host filesystem (including Prometheus TSDB data), run `promtool` against the in-cluster Prometheus, and copy the reprocessed chunks out.

This is a variant of [Approach 1 (Direct on infra node)](01_direct_on_infra_node.md) but uses OpenShift's built-in debug mechanism instead of SSH. It's the go-to method when you have `cluster-admin` privileges but no SSH keys for the nodes.

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│  OpenShift Cluster                                       │
│                                                           │
│  Infra Node (e.g., infra-1.example.com)                   │
│  ┌──────────────────────────────────────────────────────┐ │
│  │  oc debug node/ (privileged debug pod)               │ │
│  │  ┌────────────────────────────────────┐              │ │
│  │  │  /host/  (host filesystem via      │              │ │
│  │  │          chroot)                   │              │ │
│  │  │                                    │              │ │
│  │  │  /tmp/promtool    (uploaded)       │              │ │
│  │  │  /tmp/rules/*.yml (uploaded)       │              │ │
│  │  │  /tmp/http_settings.yml            │              │ │
│  │  │                                    │              │ │
│  │  │  promtool ──────────────────┐      │              │ │
│  │  │    --url=https://svc:9091   │      │              │ │
│  │  │                             ▼      │              │ │
│  │  │                    prometheus-k8s  │              │ │
│  │  │                    (ClusterIP svc) │              │ │
│  │  │                                    │              │ │
│  │  │  Output: /tmp/data/ (reprocessed)  │              │ │
│  │  └────────────────────────────────────┘              │ │
│  └──────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────┘
         │
         │  oc cp (only reprocessed /tmp/data/)
         ▼
┌──────────────────┐
│  Local Machine   │
│  Prometheus +    │
│  Grafana         │
└──────────────────┘
```

## Step-by-Step

### Step 1: Identify the Infra Node Running Prometheus

```bash
# Find which node the prometheus-k8s pod is scheduled on
oc get pods -n openshift-monitoring -o wide | grep prometheus-k8s
```

Example output:
```
prometheus-k8s-0   6/6   Running   0   3d   10.128.2.15   infra-1.example.com   <none>
prometheus-k8s-1   6/6   Running   0   3d   10.129.2.12   infra-2.example.com   <none>
```

Pick the node for the Prometheus replica you want to query (e.g., `infra-1.example.com`).

### Step 2: Get the Prometheus Service IP and Generate Token

```bash
# Get ClusterIP
PROM_SVC_IP=$(oc get svc prometheus-k8s -n openshift-monitoring -o jsonpath='{.spec.clusterIP}')
PROM_PORT=$(oc get svc prometheus-k8s -n openshift-monitoring -o jsonpath='{.spec.ports[0].port}')
echo "Prometheus: ${PROM_SVC_IP}:${PROM_PORT}"

# Generate auth token
export TOKEN=$(oc create token -n openshift-monitoring prometheus-k8s --duration 240h)
```

### Step 3: Prepare Files Locally Before Debugging

Gather everything you'll need inside the debug session. It's easier to prepare these files first and copy them in.

**Create http_settings.yml:**

```bash
cat > /tmp/http_settings.yml <<EOF
tls_config:
  insecure_skip_verify: true
authorization:
  type: Bearer
  credentials: ${TOKEN}
EOF
```

**Download promtool:**

```bash
PROM_VERSION="3.9.1"
curl -LO https://github.com/prometheus/prometheus/releases/download/v${PROM_VERSION}/prometheus-${PROM_VERSION}.linux-amd64.tar.gz
tar -xzf prometheus-${PROM_VERSION}.linux-amd64.tar.gz
cp prometheus-${PROM_VERSION}.linux-amd64/promtool /tmp/promtool
```

**Ensure your recording rules files are ready:**

```bash
ls /tmp/recording-rules.*.yml
```

### Step 4: Start the Debug Session

```bash
# Start a debug pod on the target infra node
# --image uses a RHEL tools image that has basic utilities
oc debug node/infra-1.example.com
```

You'll get a shell prompt like:
```
Starting pod/infra-1examplecom-debug ...
To use host binaries, run `chroot /host`
Pod IP: 10.128.2.50
If you don't see a command prompt, try pressing enter.
sh-4.4#
```

> **Important:** Do NOT run `chroot /host` yet -- we need to work within the debug pod's filesystem to receive files via `oc cp`.

### Step 5: Copy Files into the Debug Pod

From a **second terminal** on your local machine, copy the files into the running debug pod:

```bash
# Find the debug pod name
DEBUG_POD=$(oc get pods --field-selector=status.phase=Running -o name | grep debug)
echo "Debug pod: $DEBUG_POD"

# Copy promtool binary
oc cp /tmp/promtool ${DEBUG_POD#pod/}:/tmp/promtool

# Copy http_settings.yml
oc cp /tmp/http_settings.yml ${DEBUG_POD#pod/}:/tmp/http_settings.yml

# Copy recording rules
oc cp /tmp/recording-rules.etcd-dashboard.yml ${DEBUG_POD#pod/}:/tmp/recording-rules.etcd-dashboard.yml
oc cp /tmp/recording-rules.ocp-performance-dashboard.yml ${DEBUG_POD#pod/}:/tmp/recording-rules.ocp-performance-dashboard.yml
oc cp /tmp/recording-rules.api-performance.yml ${DEBUG_POD#pod/}:/tmp/recording-rules.api-performance.yml
```

### Step 6: Run promtool Inside the Debug Pod

Back in the **debug pod terminal (Terminal 1)**:

```bash
# Make promtool executable
chmod +x /tmp/promtool

# Verify it works
/tmp/promtool --version

# Set variables
PROM_SVC_IP="172.30.233.237"   # from Step 2
PROM_PORT="9091"               # from Step 2

# Set time range
START_EPOCH=1772218800   # adjust to your range
END_EPOCH=1772222400     # adjust to your range

# Create output directory
mkdir -p /tmp/data

# Run recording rules
cd /tmp
for rules_file in recording-rules.*.yml; do
  echo "=== Processing: $rules_file ==="
  /tmp/promtool tsdb create-blocks-from rules \
    --eval-interval=13s \
    --start=$START_EPOCH \
    --end=$END_EPOCH \
    --url=https://${PROM_SVC_IP}:${PROM_PORT} \
    --http.config.file /tmp/http_settings.yml \
    "$rules_file"
done

# Verify output
ls -la /tmp/data/
```

### Step 7: Copy Reprocessed Chunks Out

From your **local machine (Terminal 2)**:

```bash
# Copy the reprocessed data out of the debug pod
DEBUG_POD=$(oc get pods --field-selector=status.phase=Running -o name | grep debug)
oc cp ${DEBUG_POD#pod/}:/tmp/data/ ./reprocessed-chunks/

# Verify
ls -la ./reprocessed-chunks/
```

### Step 8: Exit the Debug Pod

Back in the **debug pod terminal**:

```bash
exit
```

The debug pod is automatically cleaned up.

### Step 9: Visualize Locally

See [08_visualization.md](08_visualization.md).

## Alternative: Access Raw TSDB via Host Filesystem

The debug pod can also access the host filesystem. If you want to inspect or copy raw Prometheus TSDB data:

```bash
# Inside the debug pod
chroot /host

# Find where Prometheus data lives on the host
# It's usually a PV mounted via container storage
crictl ps | grep prometheus

# Find the mount point
crictl inspect <container-id> | grep -A5 "tsdb"

# Or look for it directly
find /var/lib/kubelet/pods -name "prometheus-k8s-db" -type d 2>/dev/null
```

> **Caution:** Accessing the raw TSDB while Prometheus is running can cause issues. Prefer querying via the API (the promtool approach above) over direct filesystem access.

## Alternative: Using `oc debug` with a Custom Image

If you need additional tools (e.g., Python, jq), you can specify a custom image:

```bash
# Use a tools image with more utilities
oc debug node/infra-1.example.com --image=registry.redhat.io/rhel9/toolbox
```

## Alternative: Persistent Debug Pod (for Long-Running Operations)

The default `oc debug` session has an idle timeout. For long-running recording rule processing, create a persistent pod instead:

```bash
cat <<EOF | oc apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: prom-debug
  namespace: openshift-monitoring
spec:
  nodeName: infra-1.example.com
  containers:
  - name: debug
    image: registry.access.redhat.com/ubi9/ubi:latest
    command: ["sleep", "infinity"]
    securityContext:
      privileged: true
  hostNetwork: true
  restartPolicy: Never
  tolerations:
  - operator: Exists
EOF

# Wait for it to start
oc wait --for=condition=Ready pod/prom-debug -n openshift-monitoring

# Exec into it
oc exec -it prom-debug -n openshift-monitoring -- bash

# Copy files in/out same as before using oc cp
# ...

# Clean up when done
oc delete pod prom-debug -n openshift-monitoring
```

> **Advantage of hostNetwork: true:** The pod can directly reach the Prometheus ClusterIP service without extra routing.

## Handling Large Time Ranges

Debug pod sessions can be interrupted. For large time ranges, process in windows:

```bash
#!/bin/bash
# run_in_windows.sh -- run inside the debug pod

PROM_SVC_IP="172.30.233.237"
PROM_PORT="9091"
START_EPOCH=1772218800
END_EPOCH=1772222400
WINDOW=1800  # 30-minute windows

for rules_file in /tmp/recording-rules.*.yml; do
  echo "=== Processing: $rules_file ==="
  for ((t=START_EPOCH; t<END_EPOCH; t+=WINDOW)); do
    WINDOW_END=$((t + WINDOW))
    if [ $WINDOW_END -gt $END_EPOCH ]; then
      WINDOW_END=$END_EPOCH
    fi
    echo "  Window: $t to $WINDOW_END"
    /tmp/promtool tsdb create-blocks-from rules \
      --eval-interval=13s \
      --start=$t \
      --end=$WINDOW_END \
      --url=https://${PROM_SVC_IP}:${PROM_PORT} \
      --http.config.file /tmp/http_settings.yml \
      "$rules_file"
  done
done
```

## Pros

- No SSH keys or SSH access required -- only `cluster-admin` (or node debug) RBAC
- Runs on the same node as Prometheus (fast ClusterIP queries)
- Only reprocessed chunks need to be copied off (minimal data transfer)
- Works in locked-down environments where SSH is disabled
- Debug pod has access to host network (can reach ClusterIP services)

## Cons

- Debug pod sessions can timeout or be interrupted
- Must copy promtool and rules files into the debug pod (extra steps)
- Requires two terminals (one for debug session, one for `oc cp`)
- Debug pod has limited tools by default (no editor, no Python, etc.)
- Disk space inside the debug pod is limited (uses ephemeral storage)
- If the debug pod is OOM-killed, you lose uncopied output

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `oc debug` hangs on "Starting pod" | Node may be unhealthy. Try a different node: `oc debug node/<other-node>` |
| `oc cp` fails with "tar not found" | Use a different image: `oc debug node/... --image=registry.redhat.io/rhel9/toolbox` |
| Debug pod terminated mid-run | Use the persistent pod approach (see above) or process in smaller time windows |
| `connection refused` to ClusterIP | Debug pod may not have hostNetwork. Use the persistent pod with `hostNetwork: true` |
| "permission denied" running promtool | Run `chmod +x /tmp/promtool` inside the debug pod |
| `/tmp` out of space | Blocks output can be large. Use `/host/tmp/` instead (writes to host filesystem) |
| `promtool` segfaults | Architecture mismatch. Ensure you downloaded the `linux-amd64` binary matching the node arch |
| Token expired during long run | Generate a longer-lived token: `--duration 720h` |
