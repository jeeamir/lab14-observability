# Runbook: HighLatencyP95

**Alert:** `HighLatencyP95` · **Severity:** ticket (not urgent, fix during working hours)

## What it means
The 95th percentile of request duration of `lab14-app` is above 0.5 s for 1 minute
(`job:http_request_duration_seconds:p95_1m > 0.5`).

## What to check
1. Which route is slow: Grafana → "lab14 — RED" → panel *p95 by route*, or
   ```promql
   histogram_quantile(0.95, sum by (route, le) (rate(http_request_duration_seconds_bucket{job="lab14-app"}[1m])))
   ```
2. The slow requests in the logs:
   ```logql
   {namespace="lab14", service="lab14-app"} | json | duration_ms > 500
   ```
3. CPU throttling / memory: Grafana → Kubernetes / Compute Resources / Namespace (Pods), namespace `lab14`.
4. Recent changes: `kubectl -n lab14 rollout history deploy/lab14-app`.

## How to fix
Roll back a bad release (`kubectl -n lab14 rollout undo deploy/lab14-app`), scale out
(`kubectl -n lab14 scale deploy/lab14-app --replicas=3`), or in the lab: `kubectl -n lab14 set env deploy/lab14-app SLOW_MS=0`.

## Escalation
Open a ticket for the owner of `lab14-app`; page only if it turns into errors (HighErrorRate) or AppDown.
