# Metrics and A/B

Every backend call is recorded in SQLite via Node's built-in `node:sqlite`, at
`metrics.db` by default (`LLR_DB` to change).

## Schema

```sql
CREATE TABLE metrics (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  ts INTEGER DEFAULT (strftime('%s','now') * 1000),
  backend TEXT NOT NULL,
  latency_ms INTEGER NOT NULL,
  ok INTEGER NOT NULL,
  error TEXT,
  fallback_for TEXT,
  shadow INTEGER NOT NULL DEFAULT 0
);
```

`fallback_for` names the primary backend when this row is a fallback attempt.
`shadow` is 1 when the row is an A/B candidate served in the background rather
than returned to a client.

## Endpoints

- `GET /v1/metrics?hours=24` returns a JSON per-backend summary.
- `GET /metrics?hours=24` returns Prometheus text exposition.
- `GET /v1/ab?hours=24` returns the rolling A/B recommendations.

## Useful queries

Per-backend success rate over the last 24 hours:

```sql
SELECT
  backend,
  COUNT(*) AS calls,
  AVG(latency_ms) AS avg_latency,
  100.0 * SUM(ok) / COUNT(*) AS success_pct
FROM metrics
WHERE ts >= (strftime('%s','now') - 24*3600) * 1000 AND shadow = 0
GROUP BY backend
ORDER BY calls DESC;
```

Fallback frequency:

```sql
SELECT fallback_for AS primary_backend, COUNT(*) AS fallback_calls
FROM metrics
WHERE fallback_for IS NOT NULL
GROUP BY fallback_for;
```

If `fallback_calls` is high for a primary backend, it is failing too often.
Investigate.

## Rolling A/B

Enable it in policy:

```yaml
ab:
  enabled: true
  sampleRate: 0.05
  candidates:
    local: sarmalink
```

When enabled, a `sampleRate` fraction of non-streaming requests served by a
primary backend is mirrored to its candidate in the background. The candidate's
result is never returned to the client; only its latency and success are
recorded, flagged `shadow`. This gives a real production signal on whether a
cheaper or different backend keeps up before you promote it in the policy file.

`GET /v1/ab` compares each pair over a recent window and emits a recommendation:

- **promote** when the candidate has enough samples, a success rate at least as
  good as the primary, and lower average latency.
- **hold** when it has data but does not beat the primary.
- **insufficient-data** when it has not been sampled enough yet.

This is latency-and-cost optimisation with a real traffic signal. Quality
scoring is deliberately out of scope here. To add quality-gated promotion, wire
response feedback (thumbs up/down) or an eval suite such as
[ai-eval-runner](https://github.com/sarmakska/ai-eval-runner) into the report
step.

## Prometheus

`GET /metrics` exposes counters and a latency gauge per backend:

```
llr_backend_calls_total{backend="local"} 128
llr_backend_success_total{backend="local"} 126
llr_backend_latency_avg_ms{backend="local"} 940
```

Scrape it with a standard Prometheus job and graph it in Grafana.

## What to ignore

Single failed calls. Brief latency spikes. Restart-related cold starts. Alert on
sustained patterns, not single events.
