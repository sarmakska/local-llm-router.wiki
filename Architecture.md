# Architecture

```mermaid
graph TD
  C[OpenAI SDK / curl / any client]
  C -->|"POST /v1/chat/completions"| R[local-llm-router]
  R --> CL[Classifier]
  CL -->|task, sensitivity, complexity| D[Decision Engine]
  D -->|read| P[policy.yaml]
  D --> O[Ollama local]
  D --> SL[SarmaLink-AI cloud]
  D --> OAI[OpenAI frontier]
  D --> M[Metrics SQLite]
```

## Components

| File | Responsibility |
|---|---|
| `src/index.ts` | Hono server entry, OpenAI-compatible routes |
| `src/routing/classifier.ts` | Heuristic classification of incoming requests |
| `src/routing/decision.ts` | Picks backend based on classification + policy |
| `src/config/loader.ts` | YAML policy parsing and validation (Zod) |
| `src/backends/ollama.ts` | Local Ollama backend |
| `src/backends/sarmalink.ts` | SarmaLink-AI backend |
| `src/backends/openai.ts` | OpenAI frontier backend |
| `src/metrics/collector.ts` | SQLite-backed per-call metrics |

## Request flow

```mermaid
sequenceDiagram
  participant C as Client
  participant R as Router
  participant CL as Classifier
  participant D as Decision
  participant B as Backend
  participant M as Metrics

  C->>R: POST /v1/chat/completions
  R->>CL: classify(body, headers)
  CL-->>R: { task, complexity, sensitivity }
  R->>D: decide(classification, policy)
  D-->>R: { backend: "local", fallback: "sarmalink" }
  R->>B: forward request
  B-->>R: response
  R->>M: record(backend, latency, ok)
  R-->>C: response
```

## Why each piece

**Heuristic classifier, not a model.** A regex-based classifier is fast (sub-ms), deterministic, and good enough for the rough buckets we need: code vs general, low vs high complexity, normal vs sensitive. Replace with a tiny on-device model later if you outgrow it.

**Hono, not Express.** Smaller, faster, same OpenAI-compatible surface. Edge-deployable too.

**SQLite for metrics.** Zero-infra, fast enough for a million calls a day, perfectly portable. Promote to Postgres if you need cross-instance metrics.

**YAML policy.** Engineers without TypeScript can edit it. Operations can review it as a single file.
