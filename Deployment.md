# Deployment

The router is a stateless Node 24 service. The only persistent state is the
metrics database, which uses Node's built-in SQLite, so there is no native
module to compile in the image.

## Docker

```bash
docker build -t local-llm-router .
docker run -d \
  --name llr \
  -p 3030:3030 \
  -v $(pwd)/policy.yaml:/app/policy.yaml \
  -v $(pwd)/metrics.db:/app/metrics.db \
  --env-file .env \
  local-llm-router
```

## Docker Compose with Ollama

```yaml
services:
  llr:
    build: .
    ports: ["3030:3030"]
    volumes:
      - ./policy.yaml:/app/policy.yaml
      - ./metrics.db:/app/metrics.db
    env_file: .env
    depends_on: [ollama]

  ollama:
    image: ollama/ollama:latest
    ports: ["11434:11434"]
    volumes:
      - ollama:/root/.ollama
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]

volumes:
  ollama:
```

Bring it up and pull the models named in your policy:

```bash
docker compose up -d
docker compose exec ollama ollama pull llama4:16x17b
docker compose exec ollama ollama pull qwen2.5-coder:7b
docker compose exec ollama ollama pull gemma3:12b
```

Inside compose the router reaches Ollama at `http://ollama:11434`, so set that
as the `endpoint` of the local backend in `policy.yaml`.

## Fly.io

```bash
fly launch
fly secrets set SARMALINK_API_KEY=... OPENAI_API_KEY=...
fly deploy
```

The Ollama backend will not work from Fly unless you point it at an external
Ollama instance. Set the local backend `endpoint` to your home GPU rig's
Tailscale IP, for example.

## Behind a reverse proxy

Caddyfile:

```
llr.your-domain.com {
  reverse_proxy localhost:3030
}
```

HTTPS is auto-provisioned. The router has no built-in TLS. Make sure the proxy
does not buffer `text/event-stream` responses, or streaming will be batched.

## Persistent metrics

`metrics.db` should survive restarts. Mount it as a volume in Docker, or store
it on a non-ephemeral filesystem on Fly (mount a Fly Volume).

## Sidecar pattern

For deploying near your existing API:

```yaml
services:
  api:
    image: your-api:latest
    environment:
      OPENAI_API_BASE: http://llr:3030/v1
  llr:
    build: ./local-llm-router
```

Your API thinks it is talking to OpenAI. It is actually talking to the router on
the same Docker network. Latency overhead is under a millisecond.
