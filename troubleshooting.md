# Troubleshooting

Real issues encountered during the initial setup of Hermes on the cutiepi cluster, June 2026.

---

## ImagePullBackOff on Hermes or sidecar containers

**Cause:** The image path does not exist in the registry, or the image has no ARM64 manifest.

**Lesson:** Always verify a Docker image exists and has confirmed ARM64 support before putting it in a manifest. Check Docker Hub or the relevant registry first.

**What failed:**
- `openagi/gateway:latest` -- does not exist
- `openagi/worker:latest` -- does not exist
- `gcr.io/google-containers/mtail:v3.0.0-rc48` -- does not exist at that path
- `sscaling/mtail:latest` -- 9 years old, AMD64 only

**What works:**
- `ghcr.io/xmbshwll/hermes-agent-docker:v2026.3.30` -- verified ARM64
- `python:3.12-slim` -- verified ARM64, used for log exporter sidecar
- `prom/prometheus:latest` -- verified ARM64
- `grafana/grafana:latest` -- verified ARM64

---

## Helm chart incompatibility

**Symptom:** `/usr/local/bin/hermes-entrypoint: 15: exec: gateway: not found`

**Cause:** The `ultraworkers/hermes-agent-helm-chart` passes `gateway` as the entrypoint command. The Hermes image entrypoint script tries to exec this directly, but the correct binary invocation is `hermes gateway run`. The chart was built for a different runtime.

**Fix:** Do not use the Helm chart. Deploy with a direct manifest setting `command: ["hermes"]` and `args: ["gateway", "run"]`.

---

## PVC stuck in Terminating, blocking new pod scheduling

**Symptom:**
```
0/3 nodes are available: persistentvolumeclaim "hermes-hermes-agent-data" is being deleted
```

**Cause:** The old pod held a reference to the PVC. Deleting the Helm release does not immediately release the PVC if the pod is still terminating.

**Fix:**
```bash
kubectl delete pvc hermes-hermes-agent-data -n hermes --force --grace-period=0
kubectl delete pod -n hermes <stuck-pod-name> --force --grace-period=0
```

---

## Pod stuck in Terminating after force-deleting PVC

**Cause:** cutiepi-1 (the control-plane node) crashed, likely due to memory pressure during image pulls. When it came back up K3s restarted cleanly.

**Fix:** Physically power-cycle the Pi. K3s restarts automatically on boot.

---

## Hermes errors on every Telegram message: `model: String should have at least 1 character`

**Cause:** No model was configured. Hermes needs an explicit model selection after first install.

**Fix:**
```bash
kubectl exec -it -n hermes deployment/hermes-agent -- hermes model
```

Select Anthropic as provider and `claude-sonnet-4-6` as model.

---

## No logs visible via `kubectl logs`

**Cause:** Hermes writes logs to file (`/data/hermes/logs/gateway.log`) rather than stdout. `kubectl logs` shows nothing because nothing is written to stdout.

**Fix:**
```bash
kubectl exec -n hermes deployment/hermes-agent -- cat /data/hermes/logs/gateway.log
kubectl exec -n hermes deployment/hermes-agent -- tail -f /data/hermes/logs/gateway.log
```

---

## Grafana deployed as ClusterIP, not accessible from browser

**Cause:** The kube-prometheus-stack chart defaults to ClusterIP for Grafana.

**Fix:** Port-forward instead of patching the service type:
```bash
kubectl port-forward -n monitoring svc/prometheus-grafana 3000:80
```

---

## Node exporter using IP addresses, not node names

**Cause:** The kube-prometheus-stack node exporter uses `instance` with IP:port as the label, not `node` or hostname.

**IP to node mapping for this cluster:**
- cutiepi-1: `192.168.0.39:9100`
- cutiepi-2: `192.168.0.40:9100`
- cutiepi-3: `192.168.0.41:9100`

Use these in Prometheus queries, e.g.:
```
node_memory_MemTotal_bytes{instance="192.168.0.39:9100"}
```

---

## wget and curl not available in many container images

Several images in this stack have neither `wget` nor `curl`. Use Python's standard library instead:

```bash
kubectl exec -n hermes deployment/hermes-agent -c log-exporter -- \
  python3 -c "import urllib.request; print(urllib.request.urlopen('http://localhost:3903/metrics').read().decode())"
```

For Prometheus queries from your Mac, port-forward first:
```bash
kubectl port-forward -n monitoring svc/prometheus-operated 9090:9090
curl -s "http://localhost:9090/api/v1/query?query=node_memory_MemTotal_bytes"
```

---

## Grafana stat panels showing decimal rates instead of whole numbers

**Cause:** Using `increase(metric[24h])` returns a rate estimate that Grafana displays as a float.

**Fix:** Query the raw counter value directly and use `lastNotNull` as the reduction:
```
hermes_messages_received_total
```
With `reduceOptions.calcs: ["lastNotNull"]` in the panel config.

---

## Telegram gateway setup -- background service prompt

When running `hermes gateway setup` inside the container, it asks how the gateway should run in the background. Always choose **Skip service install for now**. Kubernetes manages the process lifecycle. Choosing systemd or launchd installs a service manager inside the container that competes with K3s.
