# local-llm-router

Route every prompt to the cheapest model that can do the job. Local first, cloud when needed.

Built by [Sarma Linux](https://sarmalinux.com). MIT licence.

---

## What this is

A drop-in OpenAI-compatible proxy. Any client points at `local-llm-router` instead of OpenAI. The router classifies the request, applies a declarative YAML policy, and decides whether to send it to a local Ollama model, hosted SarmaLink-AI, or a frontier provider.

The economics of LLM apps reward routing. A small local model handles the bulk of trivial traffic for free. A mid-tier hosted model handles common cases. Frontier models handle the hard slice. The trick is deciding which is which without a human in the loop. This is that.

## Who this is for

- Teams running Ollama locally who want automatic cloud fallback.
- Engineers reducing LLM spend by routing cheap tasks to cheap models.
- Operators who need privacy-pinned prompts to stay on the local network.

## Key features

- **OpenAI-compatible** — any OpenAI SDK client works against it unchanged, `model: "auto"`.
- **YAML policy DSL** — route by task type, sensitivity, complexity. Human-readable, Zod-validated on startup.
- **Privacy pinning** — sensitive requests never leave the local machine.
- **Three backends** — Ollama (local), SarmaLink-AI (cloud), OpenAI (frontier). Add more in ~60 lines.
- **SQLite metrics** — per-route latency, success rate, token cost.
- **Rolling A/B** — automatically promotes cheaper routes, rolls back on quality drop.

## Stack

Node 22, TypeScript 5.6, Hono 4, SQLite.

---

## Wiki pages

- [Architecture](Architecture) — routing diagram, request flow sequence, component table
- [Quick-Start](Quick-Start) — install, policy file, first routed request
- [Policy-DSL](Policy-DSL) — backends, routes, match keys, fallback, default
- [Backends](Backends) — Ollama, SarmaLink-AI, OpenAI, cost table, adding a new backend
- [Privacy-Pinning](Privacy-Pinning) — per-request, per-tenant, content-based pinning
- [Metrics-and-AB](Metrics-and-AB) — schema, useful queries, rolling A/B, Prometheus export
- [Deployment](Deployment) — Docker, docker-compose with Ollama, Fly.io, sidecar pattern
- [Roadmap](Roadmap) — what is shipped and what is next

## Repository

[github.com/sarmakska/local-llm-router](https://github.com/sarmakska/local-llm-router)
