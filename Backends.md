# Backends

Three first-class backends. Add more by writing a small adapter (60 lines).

## Ollama

```yaml
local:
  type: ollama
  endpoint: http://localhost:11434
  models: [llama3.2:3b, qwen2.5-coder:7b]
```

The endpoint is the Ollama server. `models` is optional metadata used for the `/v1/models` listing.

The actual model is picked by the request: if the client sends `model: "auto"` (recommended), the router uses `models[0]`. If the client sends a specific model name, it's passed through to Ollama.

For multi-machine Ollama, run an HAProxy or Nginx in front and point this `endpoint` at it.

## SarmaLink-AI

```yaml
sarmalink:
  type: sarmalink
  endpoint: https://api.sarmalink.ai/v1
  model: smart
```

Modes available: `smart`, `reasoner`, `live`, `fast`, `coder`, `vision`. Set `SARMALINK_API_KEY` env var.

The router talks OpenAI-compatible to SarmaLink, so streaming, function-calling, and JSON mode all flow through unchanged.

## OpenAI

```yaml
frontier:
  type: openai
  endpoint: https://api.openai.com/v1
  model: gpt-4o
```

Set `OPENAI_API_KEY`. The endpoint can be swapped for Azure OpenAI Service, OpenRouter, Together.ai, or any other OpenAI-compatible provider:

```yaml
frontier:
  type: openai
  endpoint: https://openrouter.ai/api/v1
  model: meta-llama/llama-3.3-70b-instruct
```

Yes, you can route through OpenRouter through this router. Inception.

## Adding a new backend

Create `src/backends/your-name.ts`:

```ts
export async function runYourBackend(config: any, body: any): Promise<any> {
  const res = await fetch(`${config.endpoint}/chat/completions`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', Authorization: `Bearer ${process.env.YOUR_API_KEY}` },
    body: JSON.stringify({ ...body, model: config.model }),
  })
  if (!res.ok) throw new Error(`YourBackend ${res.status}`)
  return res.json()
}
```

Register in `src/backends/registry.ts`. Add to the Zod schema in `src/config/loader.ts`. Done.

## Rough cost per million tokens (May 2026)

| Backend | Model | Per 1M input | Per 1M output |
|---|---|---|---|
| Ollama (local, electricity only) | any | £0.10 | £0.10 |
| SarmaLink-AI free tier | mixed | £0 | £0 |
| OpenAI gpt-4o | gpt-4o | $2.50 | $10.00 |
| OpenAI gpt-4o-mini | gpt-4o-mini | $0.15 | $0.60 |
| OpenRouter free | varies | $0 | $0 |

Cost-optimised policies typically save 60-80% versus going straight to gpt-4o.
