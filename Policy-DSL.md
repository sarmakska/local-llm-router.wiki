# Policy DSL

The router is configured by a YAML file (default `./policy.yaml`). Three
top-level keys: `backends`, `routes`, and an optional `ab` block.

## Backends

```yaml
backends:
  local:
    type: ollama
    endpoint: http://localhost:11434
    families:
      qwen-coder: qwen2.5-coder:7b
      gemma: gemma3:12b
      llama: llama4:16x17b
    models: [llama4:16x17b, qwen2.5-coder:7b, gemma3:12b]
    p50Ms: 1800

  sarmalink:
    type: sarmalink
    endpoint: https://api.sarmalink.ai/v1
    model: smart
    p50Ms: 600

  frontier:
    type: openai
    endpoint: https://api.openai.com/v1
    model: gpt-4o
    p50Ms: 900
```

Each backend has a `type` and type-specific fields. See [Backends](Backends).

- **`families`** maps the classifier's family (`qwen-coder`, `gemma`, `llama`) to
  a concrete model on that backend. The decision engine uses it to resolve the
  model so the client never names one. Absent a match it falls back to the
  backend's default model.
- **`p50Ms`** is an optional median-latency hint used by the latency budget
  before live metrics exist.

## Routes

A list of rules. The router walks them in order. First match wins. The last
entry should be a default.

```yaml
routes:
  - match: { sensitivity: high }
    backend: local
    reason: "Privacy: never leave the machine"

  - match: { task: code, complexity: low }
    backend: local
    fallback: sarmalink
    latencyBudgetMs: 2500

  - match: { task: vision }
    backend: local
    fallback: frontier
    latencyBudgetMs: 3000

  - match: { task: web_search }
    backend: sarmalink

  - default: local
    fallback: sarmalink
    latencyBudgetMs: 1200
```

## Match keys

The classifier emits these for every request:

| Key | Values |
|---|---|
| `task` | `code`, `web_search`, `summarisation`, `classification`, `vision`, `general` |
| `complexity` | `low`, `medium`, `high` |
| `sensitivity` | `normal`, `high` |
| `modality` | `text`, `image` |
| `family` | `qwen-coder`, `gemma`, `llama`, `any` |
| `tokens` | integer (estimated input tokens) |

`match` is a conjunction (AND). All keys in the match block must equal the
classification's value.

## Latency budget

```yaml
- default: local
  fallback: sarmalink
  latencyBudgetMs: 1200
```

When `latencyBudgetMs` is set and the primary backend's expected latency exceeds
it (live metrics median first, then the backend's `p50Ms` hint), the request is
shifted to the fallback, provided the fallback is expected to be faster. A route
with no fallback is never shifted, so a privacy pin stays local even when slow.

## Fallback

Optional. If the primary backend fails (5xx, timeout, network), the router tries
the fallback. Recorded in metrics as `fallback_for`.

## Reason field

Optional free-text label for the route. Surfaces in the decision reason and is
useful for explaining "why did this go local".

## Default

The last entry must be a default:

```yaml
- default: sarmalink
  fallback: frontier
```

If no default is present and no rule matches, the request errors with
`No route matched`.

## Rolling A/B

```yaml
ab:
  enabled: true
  sampleRate: 0.05
  candidates:
    local: sarmalink
```

When enabled, a `sampleRate` fraction of non-streaming traffic served by a
primary backend is mirrored to its candidate in the background. See
[Metrics-and-AB](Metrics-and-AB).

## Validation

Policy is validated by Zod on startup. An invalid policy crashes the server with
a clear error. Better to fail at startup than silently misroute.
