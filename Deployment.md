# Deployment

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

Bring up:

```bash
docker compose up -d
docker compose exec ollama ollama pull llama3.2:3b
```

## Fly.io

```bash
fly launch
fly secrets set SARMALINK_API_KEY=... OPENAI_API_KEY=...
fly deploy
```

Note: Ollama backend won't work from Fly unless you point it at an external Ollama instance. Set `OLLAMA_URL` to your home GPU rig's tailscale IP for example.

## Behind a reverse proxy

Caddyfile:

```
llr.your-domain.com {
  reverse_proxy localhost:3030
}
```

HTTPS auto-provisioned. The router has no built-in TLS.

## Persistent metrics

`metrics.db` should survive restarts. Mount it as a volume in Docker, or store on a non-ephemeral filesystem on Fly (mount a Fly Volume).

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

Your API thinks it's talking to OpenAI. It is actually talking to the router on the same Docker network. Latency overhead: under 1ms.
