# Quick Start

```bash
git clone https://github.com/sarmakska/local-llm-router.git
cd local-llm-router
pnpm install
cp policy.example.yaml policy.yaml
pnpm dev
```

The router listens on port 3030 by default. It runs on Node 24 and uses Node's
built-in SQLite, so there is no native module to compile.

## Use it from any OpenAI client

```python
from openai import OpenAI
client = OpenAI(base_url="http://localhost:3030/v1", api_key="not-used")
response = client.chat.completions.create(
    model="auto",
    messages=[{"role": "user", "content": "What is the capital of Wales?"}],
)
print(response.choices[0].message.content)
```

The client thinks it is talking to OpenAI. The router decides which backend, and
which concrete model, actually handles it.

## Curl

```bash
curl http://localhost:3030/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{ "model": "auto", "messages": [{"role": "user", "content": "Hello"}] }'
```

## Streaming

```bash
curl http://localhost:3030/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{ "model": "auto", "stream": true, "messages": [{"role": "user", "content": "Tell me a story"}] }'
```

The router passes the backend's native server-sent events straight through, so
token latency is the backend's latency plus a sub-millisecond hop.

## Responses API

```bash
curl http://localhost:3030/v1/responses \
  -H "Content-Type: application/json" \
  -d '{ "model": "auto", "instructions": "be terse", "input": "Summarise the water cycle" }'
```

The response is a Responses envelope with `output`, `output_text`, and `usage`.

## Mark a request as sensitive

```bash
curl http://localhost:3030/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "X-LLR-Sensitivity: high" \
  -d '{ "model": "auto", "messages": [{"role": "user", "content": "..."}] }'
```

The router pins this to the local backend regardless of the policy default.
Useful for processing PII, internal data, or anything regulated.

## Run with the example policy

`policy.example.yaml` keeps general traffic local on a tight latency budget,
sends code to local Qwen 2.5 Coder with a cloud fallback, sends image prompts to
local Gemma 3, sends live-data questions to the cloud, and pins sensitive
requests local. Edit it, restart, done. See [Policy-DSL](Policy-DSL) for every
key.

## Inspect routing

```bash
curl http://localhost:3030/v1/metrics       # JSON per-backend summary
curl http://localhost:3030/metrics          # Prometheus text exposition
curl http://localhost:3030/v1/ab            # rolling A/B recommendations
```
