# Policy DSL

The router is configured by a YAML file (default `./policy.yaml`). Two top-level keys: `backends` and `routes`.

## Backends

```yaml
backends:
  local:
    type: ollama
    endpoint: http://localhost:11434
    models: [llama3.2:3b, qwen2.5-coder:7b]

  sarmalink:
    type: sarmalink
    endpoint: https://api.sarmalink.ai/v1
    model: smart

  frontier:
    type: openai
    endpoint: https://api.openai.com/v1
    model: gpt-4o
```

Each backend has a `type` and type-specific fields. See [Backends](Backends).

## Routes

A list of rules. The router walks them in order. First match wins. The last entry should be a default.

```yaml
routes:
  - match: { sensitivity: high }
    backend: local
    reason: "Privacy: never leave the machine"

  - match: { task: code, complexity: low }
    backend: local
    fallback: sarmalink

  - match: { task: code, complexity: high }
    backend: frontier
    fallback: sarmalink

  - match: { task: web_search }
    backend: sarmalink

  - default: sarmalink
    fallback: frontier
```

## Match keys

The classifier emits these for every request:

| Key | Values |
|---|---|
| `task` | `code`, `web_search`, `summarisation`, `classification`, `general` |
| `complexity` | `low`, `medium`, `high` |
| `sensitivity` | `normal`, `high` |
| `tokens` | integer (estimated input tokens) |

`match` is conjunction (AND). All keys in the match block must equal the classification's value.

## Fallback

Optional. If the primary backend fails (5xx, timeout, network), the router tries the fallback. Recorded in metrics as `fallback_for`.

## Reason field

Optional. Free-text label for the route. Shows up in logs and metrics. Useful for explaining "why did this go local".

## Default

The last entry must be a default:

```yaml
- default: sarmalink
  fallback: frontier
```

If no default and no rules match, the request errors with `No route matched`.

## Validation

Policy is validated by Zod on startup. Invalid policy crashes the server with a clear error. Better to fail at startup than silently misroute.
