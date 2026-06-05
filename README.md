# Hermes Agent on K3s — cutiepi cluster

**Author:** Toby Nwuba  
**Last updated:** June 2026

A self-hosted, persistent AI agent running on three Raspberry Pi 5s using K3s. Hermes (by Nous Research) connects to Claude Sonnet 4.6 via the Anthropic API, accumulates memory across sessions, and is reachable via Telegram. Observability is provided by Prometheus and Grafana.

---

## Cluster

| Node | IP | RAM | Role | Workload |
|---|---|---|---|---|
| cutiepi-1 | 192.168.0.39 | 8GB | control-plane | Hermes Agent + log exporter sidecar |
| cutiepi-2 | 192.168.0.40 | 4GB | worker | Reserved for future async workloads |
| cutiepi-3 | 192.168.0.41 | 4GB | observability | Prometheus + Grafana |

K3s version: v1.32.3+k3s1  
OS: Ubuntu 23.10 on all nodes

---

## What you get

- A persistent AI agent reachable via Telegram, backed by Claude Sonnet 4.6
- Cross-session memory -- Hermes remembers context across conversations
- Self-improving skills -- Hermes writes reusable procedures from usage patterns
- A Grafana dashboard showing agent activity, pod resource usage, and node health
- No telemetry, all data stays on the cluster

---

## Prerequisites

### On your Mac

- `kubectl` configured and pointing at your cluster
- `helm` installed (`brew install helm`)

### API key

Sign up at console.anthropic.com and create an API key. This is separate from a Claude Pro subscription -- it is pay-as-you-go. Light personal agent use costs a few dollars a month at most.

---

## Deployment

### Step 1 -- Label your nodes

```bash
kubectl label node cutiepi-1 role=gateway
kubectl label node cutiepi-2 role=worker
kubectl label node cutiepi-3 role=observability
```

Verify:

```bash
kubectl get nodes --show-labels
```

### Step 2 -- Create the namespace and secret

```bash
kubectl create namespace hermes

kubectl create secret generic hermes-secrets \
  --namespace hermes \
  --from-literal=ANTHROPIC_API_KEY=sk-ant-...
```

Never put the API key directly in a manifest file. Create it via kubectl only.

### Step 3 -- Deploy Hermes

Do not use the Helm chart (`ultraworkers/hermes-agent-helm-chart`). It is incompatible with the Docker image -- its entrypoint script does not correctly invoke the `hermes` binary. Deploy directly with the manifest instead.

```bash
kubectl apply -f manifests/hermes-deployment.yaml
kubectl get pods -n hermes -o wide -w
```

Wait for `2/2 READY`. The pod has two containers -- `hermes-agent` and `log-exporter`.

### Step 4 -- Configure the model

Once the pod is running, set the model interactively:

```bash
kubectl exec -it -n hermes deployment/hermes-agent -- hermes model
```

Select **Anthropic** as the provider, then **claude-sonnet-4-6** as the model. Without this step Hermes will error on every message with `model: String should have at least 1 character`.

### Step 5 -- Configure Telegram

Create a Telegram bot via `@BotFather` and get your chat ID from `@userinfobot`. Then run the setup wizard:

```bash
kubectl exec -it -n hermes deployment/hermes-agent -- hermes gateway setup
```

When asked how the gateway should run in the background, choose **Skip service install for now**. Kubernetes manages the process lifecycle -- you do not want systemd competing inside the container.

Restart to pick up the Telegram config:

```bash
kubectl rollout restart deployment/hermes-agent -n hermes
```

### Step 6 -- Install Prometheus and Grafana

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set nodeSelector.role=observability \
  --set grafana.nodeSelector.role=observability \
  --set prometheus.prometheusSpec.nodeSelector.role=observability \
  --set alertmanager.alertmanagerSpec.nodeSelector.role=observability \
  --set prometheusOperator.nodeSelector.role=observability \
  --set grafana.adminPassword=changeme \
  --set prometheus.prometheusSpec.retention=7d \
  --set prometheus.prometheusSpec.resources.requests.memory=256Mi \
  --set prometheus.prometheusSpec.resources.limits.memory=800Mi \
  --set grafana.resources.requests.memory=128Mi \
  --set grafana.resources.limits.memory=512Mi \
  --set grafana.service.type=NodePort \
  --set grafana.service.nodePort=32000
```

Replace `changeme` with a real password.

### Step 7 -- Access Grafana

Grafana is exposed on NodePort 32000 on cutiepi-3. Open directly in your browser:

```
http://192.168.0.41:32000
```

Login: `admin` / your password.

If you need to change the service type after install without redeploying everything:

```bash
helm upgrade prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --reuse-values \
  --set grafana.service.type=NodePort \
  --set grafana.service.nodePort=32000
```

### Step 8 -- Import the Hermes dashboard

Go to **Dashboards → Import**, upload `dashboards/hermes-grafana-dashboard.json`, and click Import. The dashboard includes:

- Message and response counters
- Activity timeseries
- Hermes pod CPU and memory
- All-node memory comparison
- cutiepi-1 disk usage gauge
- Error tracking

---

## Useful commands

```bash
# Check pod status
kubectl get pods -n hermes -o wide
kubectl get pods -n monitoring -o wide

# Watch Hermes logs live
kubectl exec -n hermes deployment/hermes-agent -- tail -f /data/hermes/logs/gateway.log

# Check metrics from log exporter
kubectl exec -n hermes deployment/hermes-agent -c log-exporter -- \
  python3 -c "import urllib.request; print(urllib.request.urlopen('http://localhost:3903/metrics').read().decode())"

# Check resource usage per node
kubectl top nodes

# Restart Hermes
kubectl rollout restart deployment/hermes-agent -n hermes

# Describe a pod that won't start
kubectl describe pod -n hermes <pod-name>

# Port-forward Prometheus for direct queries
kubectl port-forward -n monitoring svc/prometheus-operated 9090:9090
```

---

## Teardown

```bash
kubectl delete namespace hermes
kubectl delete namespace monitoring
helm uninstall prometheus --namespace monitoring

kubectl label node cutiepi-1 role-
kubectl label node cutiepi-2 role-
kubectl label node cutiepi-3 role-
```

---

## Storage

Hermes persists state to `/data/hermes` via a PersistentVolumeClaim using the K3s `local-path` provisioner. This is stored directly on cutiepi-1's SD card (58GB total, ~18GB free as of June 2026). If you delete the PVC, Hermes loses all memory and session history.

Log retention is not configured -- logs are written to `/data/hermes/logs/gateway.log`. With 18GB free this is not urgent but worth revisiting if the agent runs for many months.

---

## Architecture notes

### Why not the Helm chart

The `ultraworkers/hermes-agent-helm-chart` passes `gateway` as the entrypoint command. The Hermes Docker image entrypoint script (`/usr/local/bin/hermes-entrypoint`) tries to exec this directly, but the correct invocation is `hermes gateway run`. The chart and image are incompatible. The direct manifest avoids this entirely by setting `command: ["hermes"]` and `args: ["gateway", "run"]` explicitly.

### Why a Python sidecar instead of mtail

Hermes exposes no Prometheus metrics endpoint. To get agent-level metrics into Grafana we need to scrape the log file. The obvious choice is mtail, but no verified ARM64 image exists for it. The Python sidecar uses `python:3.12-slim` which has confirmed ARM64 support, has no external dependencies, and implements the same log-tailing and counter logic in ~60 lines.

### Model choice

Claude Sonnet 4.6 is the recommended model for personal agent workloads. Fast, capable, and cost-efficient. Hermes also uses `claude-haiku-4-5-20251001` automatically for auxiliary compression tasks (session context summarisation). Do not run local LLMs on the Pis -- even small models are too slow on ARM hardware.

### Node exporter labels

The kube-prometheus-stack node exporter uses `instance` with IP addresses as labels, not node names. The mapping for this cluster:

| Node | instance |
|---|---|
| cutiepi-1 | 192.168.0.39:9100 |
| cutiepi-2 | 192.168.0.40:9100 |
| cutiepi-3 | 192.168.0.41:9100 |

---

## Next steps

- Set up a morning briefing cron job via `hermes cron`
- Install the k8s debugging skill: `hermes skills install openai/skills/k8s`
- Install Claude Code directly on cutiepi-1 and configure Hermes to use it as the inference backend over ZeroTier, falling back to the Anthropic API
- Deploy async workloads on cutiepi-2
- Add log rotation once Hermes has been running for several months