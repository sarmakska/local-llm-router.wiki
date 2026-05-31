# Architecture

```mermaid
graph TD
  C[OpenAI SDK / curl / any client]
  C -->|"POST /v1/chat/completions or /v1/responses"| R[local-llm-router]
  R --> CL[Classifier]
  CL -->|task, complexity, sensitivity, modality, family, tokens| D[Decision engine]
  D -->|read on startup| P[policy.yaml]
  D -->|latency probe| M[(metrics SQLite)]
  D --> O[Ollama local]
  D --> SL[SarmaLink-AI cloud]
  D --> OAI[OpenAI frontier]
```

## Components

| File | Responsibility |
|---|---|
| `src/index.ts` | Hono server, OpenAI-compatible routes, streaming, Responses API, metrics endpoints |
| `src/routing/classifier.ts` | Heuristic classification: task, complexity, sensitivity, modality, model family |
| `src/routing/decision.ts` | Walks the policy, applies the latency budget, resolves the concrete model |
| `src/routing/responses.ts` | Translation between the Responses API shape and chat completions |
| `src/config/loader.ts` | YAML policy parsing and validation (Zod) |
| `src/backends/registry.ts` | Dispatches to a backend, returns buffered JSON or a stream |
| `src/backends/ollama.ts` | Local Ollama backend, OpenAI-compatible, streaming |
| `src/backends/sarmalink.ts` | SarmaLink-AI hosted backend |
| `src/backends/openai.ts` | OpenAI frontier backend, also any OpenAI-compatible provider |
| `src/metrics/collector.ts` | `node:sqlite` metrics, p50 probe, Prometheus export |
| `src/metrics/ab.ts` | Rolling A/B: shadow sampling and promotion recommendations |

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
  CL-->>R: { task, complexity, sensitivity, modality, family, tokens }
  R->>M: p50 latency for candidate backends
  R->>D: decide(classification, policy, probe)
  D-->>R: { backend, fallback, model, latencyShifted }
  R->>B: forward request (stream or buffered)
  B-->>R: response or SSE stream
  R->>M: record(backend, latency, ok)
  R-->>C: response or streamed SSE
```

## Family resolution

The classifier never names a concrete model. It picks a family (`qwen-coder`,
`gemma`, `llama`, or `any`), and the decision engine maps that family to a model
from the chosen backend's `families` block. A code request becomes
`qwen2.5-coder:7b` on the local backend, an image prompt becomes `gemma3:12b`,
and general traffic becomes `llama4:16x17b`. If the family is not in the map the
engine falls back to the backend's own default model, so a request is always
answerable. When the client sends an explicit model name instead of `auto`, that
name is passed through unchanged.

## Latency budget

A route may set `latencyBudgetMs`. The engine compares the primary backend's
expected latency, taken from the live metrics median first and the backend's
declared `p50Ms` hint second, against the budget. If the primary is expected to
miss the budget and the fallback is expected to be faster, the request shifts to
the fallback and the decision is flagged `latencyShifted`. Privacy-pinned routes
that set no fallback are never shifted.

## Why each piece

**Heuristic classifier, not a model.** A regex-based classifier is sub-millisecond, deterministic, and good enough for the rough buckets the policy needs. Replace with a tiny on-device model later if you outgrow it.

**Hono, not Express.** Smaller, faster, the same OpenAI-compatible surface, edge-deployable.

**`node:sqlite`, not a native module.** The metrics store uses Node's built-in SQLite, so there is no native module to compile or ship a prebuilt for. Zero-infra, fast enough for a million calls a day, and portable. Promote to Postgres if you need cross-instance metrics.

**YAML policy.** Engineers without TypeScript can edit it. Operations can review it as a single file.
