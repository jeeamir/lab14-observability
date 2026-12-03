# Runbook: AppDown

**Alert:** `AppDown` · **Severity:** page

## What it means
Prometheus cannot scrape `lab14-app`: either a target reports `up == 0`, or there are **no targets at all**
(`absent(up{job="lab14-app"})` — e.g. the Deployment was scaled to 0 or every pod crashed),
for at least 30 seconds. While it fires, `HighErrorRate` and `HighLatencyP95` are inhibited by Alertmanager.

## Impact
The service is fully or partly unavailable. Metrics are missing, so other alerts are blind.

## What to check, in this order
1. **Targets:** Prometheus → Status → Target health → `serviceMonitor/lab14/lab14-app/0`. Or:
   ```promql
   up{job="lab14-app"}
   ```
2. **Pods and replicas:**
   ```bash
   kubectl -n lab14 get deploy,pods -o wide
   kubectl -n lab14 describe deploy lab14-app
   kubectl -n lab14 get events --sort-by=.lastTimestamp | tail -20
   ```
   Look for `replicas: 0`, `CrashLoopBackOff`, `ImagePullBackOff`, `Pending`, `Evicted`, OOMKilled.
3. **Logs of the crashing pod:**
   ```bash
   kubectl -n lab14 logs deploy/lab14-app --previous --tail=50
   ```
4. **Is it reachable from outside?** `curl -s http://lab14.localhost:8080/healthz`
5. **Scrape wiring** (target missing but pods Running): the Service still has label `app: lab14-app`,
   its port is named `http`, and the ServiceMonitor has `release: monitoring`.

## How to fix
- Scaled to 0: `kubectl -n lab14 scale deploy/lab14-app --replicas=2`
- Bad release / crash loop: `kubectl -n lab14 rollout undo deploy/lab14-app`
- Node disk pressure / evictions: free disk (`docker system prune`), then check `kubectl get nodes`.
- Confirm: targets UP again and `[RESOLVED] AppDown` in the webhook output.

## Escalation
On-call owner of `lab14-app` → platform / cluster owner if nodes are NotReady or under pressure.
