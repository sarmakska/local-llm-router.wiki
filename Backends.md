# Backends

Three first-class backends. Add more by writing a small adapter (around sixty
lines). Every backend speaks the OpenAI-compatible surface, returns buffered
JSON for a normal request, and passes the upstream's native server-sent events
straight through when the request sets `stream: true`.

## Ollama

```yaml
local:
  type: ollama
  endpoint: http://localhost:11434
  families:
    qwen-coder: qwen2.5-coder:7b
    gemma: gemma3:12b
    llama: llama4:16x17b
  models: [llama4:16x17b, qwen2.5-coder:7b, gemma3:12b]
  p50Ms: 1800
```

The router talks to Ollama 0.5 at `endpoint` over its OpenAI-compatible
`/v1/chat/completions`, including native streaming. The concrete model is
resolved from `families` for the classifier's family: code to Qwen 2.5 Coder,
images to Gemma 3, the rest to Llama 4. When the client sends an explicit model
name instead of `auto`, that name is passed through. `models[0]` is the fallback
when nothing else resolves, and `models` also feeds the `/v1/models` listing.

For multi-machine Ollama, run an HAProxy or Nginx in front and point `endpoint`
at it.

## SarmaLink-AI

```yaml
sarmalink:
  type: sarmalink
  endpoint: https://api.sarmalink.ai/v1
  model: smart
  p50Ms: 600
```

Modes available: `smart`, `reasoner`, `live`, `fast`, `coder`, `vision`. Set the
`SARMALINK_API_KEY` environment variable. The router talks OpenAI-compatible to
SarmaLink, so streaming, tool calls, and JSON mode flow through unchanged.

## OpenAI

```yaml
frontier:
  type: openai
  endpoint: https://api.openai.com/v1
  model: gpt-4o
  p50Ms: 900
```

Set `OPENAI_API_KEY`. The endpoint can be swapped for Azure OpenAI Service,
OpenRouter, Together.ai, or any other OpenAI-compatible provider:

```yaml
frontier:
  type: openai
  endpoint: https://openrouter.ai/api/v1
  model: meta-llama/llama-3.3-70b-instruct
```

Yes, you can route through OpenRouter through this router. Inception.

## Adding a new backend

Create `src/backends/your-name.ts`. Return a `BackendResult`: buffered `json`
for a normal request, or a `stream` when `body.stream` is set.

```ts
import type { BackendResult } from './registry.js'

export async function runYourBackend(config: any, body: any, model?: string): Promise<BackendResult> {
  const chosen = model || config.model
  const res = await fetch(`${config.endpoint}/chat/completions`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${process.env.YOUR_API_KEY}` },
    body: JSON.stringify({ ...body, model: chosen }),
  })
  if (!res.ok) throw new Error(`YourBackend ${res.status}: ${await res.text()}`)
  if (body.stream) return { stream: res.body as ReadableStream, model: chosen }
  return { json: await res.json(), model: chosen }
}
```

Register it in `src/backends/registry.ts` and add the type to the Zod schema in
`src/config/loader.ts`. Done.

## Rough cost per million tokens (May 2026)

| Backend | Model | Per 1M input | Per 1M output |
|---|---|---|---|
| Ollama (local, electricity only) | any | £0.10 | £0.10 |
| SarmaLink-AI free tier | mixed | £0 | £0 |
| OpenAI gpt-4o | gpt-4o | $2.50 | $10.00 |
| OpenAI gpt-4o-mini | gpt-4o-mini | $0.15 | $0.60 |
| OpenRouter free | varies | $0 | $0 |

Cost-optimised policies typically save 60 to 80 percent versus going straight to
gpt-4o.
