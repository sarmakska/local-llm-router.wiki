# Roadmap

## Shipped (1.0.0)

- [x] OpenAI-compatible `/v1/chat/completions` endpoint
- [x] Ollama, SarmaLink-AI, OpenAI backends
- [x] YAML policy with task / complexity / sensitivity matching
- [x] SQLite metrics
- [x] Privacy pinning via header
- [x] Fallback per route
- [x] Health endpoint

## Planned

- [ ] `/v1/embeddings` endpoint
- [ ] Hugging Face Inference API backend
- [ ] vLLM backend for self-hosted GPU
- [ ] Together.ai backend
- [ ] Replicate backend
- [ ] Prometheus metrics export
- [ ] Web dashboard for route stats
- [ ] Eval-based A/B promotion (integrate with ai-eval-runner)

## Wishlist

- [ ] Multi-tenant policy: per-tenant policy override
- [ ] Per-route rate limits
- [ ] Cost budget enforcement (cap monthly spend per route)
- [ ] OpenTelemetry traces

## Won't ship

- Visual policy editor (YAML is fine)
- Built-in inference (use a separate model service)
- Plugin marketplace (use git)

## Contributing

PRs welcome. Pick from "Planned", open an issue, fork, branch, push, PR. Keep changes small and focused.

I won't merge:

- Framework swaps (Hono stays)
- ORM dependencies (no DB migrations needed for metrics)
- Provider-specific deep features that can't be expressed through the OpenAI-compatible surface

Releases: see [GitHub Releases](https://github.com/sarmakska/local-llm-router/releases).
