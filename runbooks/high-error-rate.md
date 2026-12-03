# Runbook: HighErrorRate

**Alert:** `HighErrorRate` · **Severity:** page

## What it means
More than 2 % of all HTTP requests to `lab14-app` returned a 5xx status over the last minute
(`job:http_errors:ratio_rate1m > 0.02`) while the app received more than 0.5 req/s, sustained for 1 minute.

## Impact
Users get errors (in practice: `503 database timeout` on `/api/orders`). Orders cannot be listed.

## What to check, in this order
1. **How bad, and since when?** Grafana → "lab14 — RED" → panel *Errors — 5xx ratio*. Or in Prometheus:
   ```promql
   job:http_errors:ratio_rate1m{job="lab14-app"}
   sum by (route, status) (rate(http_requests_total{job="lab14-app", status=~"5.."}[1m]))
   ```
2. **Was there a recent change?** A rollout or a changed env var is the most common cause:
   ```bash
   kubectl -n lab14 rollout history deploy/lab14-app
   kubectl -n lab14 get deploy lab14-app -o jsonpath='{.spec.template.spec.containers[0].env}'; echo
   ```
3. **What do the failing requests say?** Grafana → Explore → Loki:
   ```logql
   {namespace="lab14", service="lab14-app"} | json | status >= 500
   sum by (pod) (count_over_time({namespace="lab14", service="lab14-app"} | json | level="ERROR" [5m]))
   ```
   Copy one `request_id` and search for it (`|= "<request_id>"`) to see the whole story of that request.
4. **One pod or all pods?** If only one pod errors, delete it: `kubectl -n lab14 delete pod <pod>`.
5. **Dependencies.** `database timeout` means the database (or the network to it) is slow or down.

## How to fix
- Bad config / release → roll back:
  `kubectl -n lab14 rollout undo deploy/lab14-app` (or `kubectl apply -k .` to restore the manifest from git).
- In the lab, the fault is injected: `kubectl -n lab14 set env deploy/lab14-app ERROR_RATE=0`.
- Wait for `[RESOLVED] HighErrorRate` in the webhook output (1–2 min).

## Escalation
On-call owner of `lab14-app` (repository owner) → if the database is the cause, the database/platform owner.
