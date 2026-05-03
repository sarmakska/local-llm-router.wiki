# Quick Start

```bash
git clone https://github.com/sarmakska/local-llm-router.git
cd local-llm-router
pnpm install
cp .env.example .env
cp policy.example.yaml policy.yaml
pnpm dev
```

The router listens on port 3030 by default.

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

The client thinks it is talking to OpenAI. The router decides which backend actually handles it.

## Curl

```bash
curl http://localhost:3030/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "auto",
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

## Mark a request as sensitive

```bash
curl http://localhost:3030/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "X-LLR-Sensitivity: high" \
  -d '{ "model": "auto", "messages": [{"role": "user", "content": "..."}] }'
```

The router pins this to a local backend regardless of policy default. Useful for processing PII, internal data, or anything regulated.

## Run with a real policy

The default `policy.example.yaml` routes most traffic to Ollama, code-heavy traffic to OpenAI for complex queries, and live-data queries to SarmaLink-AI.

```yaml
backends:
  local: { type: ollama, endpoint: http://localhost:11434 }
  sarmalink: { type: sarmalink, endpoint: https://api.sarmalink.ai/v1, model: smart }
  frontier: { type: openai, model: gpt-4o }

routes:
  - match: { sensitivity: high }
    backend: local
  - match: { task: code, complexity: high }
    backend: frontier
  - default: sarmalink
    fallback: local
```

Edit, restart, done.
