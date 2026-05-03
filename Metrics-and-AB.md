# Metrics and A/B

Every routing decision and backend call is recorded in SQLite at `metrics.db`.

## Schema

```sql
CREATE TABLE metrics (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  ts INTEGER DEFAULT (strftime('%s','now') * 1000),
  backend TEXT NOT NULL,
  latency_ms INTEGER NOT NULL,
  ok INTEGER NOT NULL,
  error TEXT,
  fallback_for TEXT
);
```

## Useful queries

Per-backend success rate over the last 24 hours:

```sql
SELECT
  backend,
  COUNT(*) AS calls,
  AVG(latency_ms) AS avg_latency,
  100.0 * SUM(ok) / COUNT(*) AS success_pct
FROM metrics
WHERE ts >= (strftime('%s','now') - 24*3600) * 1000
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

If `fallback_calls` is high for a primary backend, it is failing too often. Investigate.

## Rolling A/B

The starter ships a simple A/B promotion:

```ts
// src/metrics/ab.ts
// Once an hour, the router checks each "default" route. If a cheaper backend
// has been quietly tested for a small percentage of traffic and shown
// equivalent or better quality, the promotion fires: cheaper backend becomes
// the new default.
```

This is the bones. Real quality scoring requires either:

1. User feedback on responses (thumbs up/down)
2. An eval suite running periodically (see [ai-eval-runner](https://github.com/sarmakska/ai-eval-runner))
3. Latency-and-cost-only optimisation (no quality signal)

The starter implements option 3. To add eval-based promotion, integrate with `ai-eval-runner` results.

## Exporting metrics elsewhere

For Prometheus:

```ts
import { register, Counter, Histogram } from 'prom-client'
const callsTotal = new Counter({ name: 'llr_calls_total', labelNames: ['backend', 'ok'] })
const latency = new Histogram({ name: 'llr_latency_ms', labelNames: ['backend'] })

// In record(): increment + observe
callsTotal.inc({ backend: event.backend, ok: event.ok ? '1' : '0' })
latency.observe({ backend: event.backend }, event.latency)
```

Add a `/metrics` route returning `register.metrics()` and you have full Prometheus-compatible export.

## What to ignore

Single failed calls. Brief latency spikes. Restart-related cold starts. Alert on sustained patterns, not single events.
