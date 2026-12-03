# lab14-observability

Practice 14 — Observability (Track A: k3d + kube-prometheus-stack, Loki, Alloy).

| Path | What |
|---|---|
| `app/` | Flask app: RED metrics (`http_requests_total`, `http_request_duration_seconds`), JSON logs with `request_id`, fault switch (`ERROR_RATE`, `SLOW_MS`) |
| `monitoring/*-values.yaml` | Helm values: kube-prometheus-stack 93.9.0, Loki 7.7.0, Alloy 1.16.0 |
| `monitoring/receiver.py` | Webhook that prints Alertmanager notifications |
| `k8s/` | Namespace, Deployment/Service/Ingress, ServiceMonitor, PrometheusRule (recording rules + AppDown, HighErrorRate, HighLatencyP95), alert sink |
| `kustomization.yaml` | `kubectl apply -k .`; turns the dashboard JSON into a ConfigMap labelled `grafana_dashboard: "1"` |
| `dashboards/lab14.json` | RED dashboard as code (incl. "p95 by route") |
| `runbooks/` | `app-down.md`, `high-error-rate.md`, `high-latency.md` |

```bash
k3d cluster create lab14 --agents 1 -p "8080:80@loadbalancer"
helm install monitoring prometheus-community/kube-prometheus-stack --version 93.9.0 -n monitoring --create-namespace -f monitoring/kps-values.yaml --wait
helm install loki grafana/loki --version 7.7.0 -n monitoring -f monitoring/loki-values.yaml --wait
helm install alloy grafana/alloy --version 1.16.0 -n monitoring -f monitoring/alloy-values.yaml --wait
docker build -t lab14-app:1.0.0 app && k3d image import lab14-app:1.0.0 -c lab14
kubectl apply -k .
```
