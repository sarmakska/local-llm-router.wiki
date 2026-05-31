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

## Architecture

```mermaid
graph TD
  C[OpenAI SDK / curl / any client]
  C -->|"POST /v1/chat/completions"| R[local-llm-router]
  R --> CL[Classifier]
  CL -->|task, sensitivity, complexity, tokens| D[Decision engine]
  D -->|read on startup| P[policy.yaml]
  D --> O[Ollama local]
  D --> SL[SarmaLink-AI cloud]
  D --> OAI[OpenAI frontier]
  D --> M[Metrics / A/B store]
```

A request flows through four stages:

1. **Classify.** A cheap, deterministic heuristic inspects the last user message and emits a tag set: task type (code, web search, summarisation, classification, general), complexity (low, medium, high derived from token count), sensitivity (from the `X-LLR-Sensitivity` header), and an estimated token count. No model call, no network hop. Swap in a tiny model classifier later if heuristics stop scaling.
2. **Decide.** The decision engine walks the policy routes top to bottom and returns the first match. The route names a primary backend and an optional fallback. A `default` route guarantees every request resolves to a backend.
3. **Dispatch.** The backend registry calls the chosen provider (Ollama, SarmaLink-AI, or OpenAI). On error, the router transparently retries against the fallback backend if one is configured.
4. **Record.** Every attempt writes backend, latency, success, and any fallback to SQLite for per-route reporting and the rolling A/B loop.

The router is stateless apart from the metrics database, so it scales horizontally behind a load balancer. The policy is validated with Zod at startup, so a malformed file fails fast rather than at request time.

## Real-world use cases

**Cut LLM spend without touching application code.** Point an existing OpenAI client at the router with `model: "auto"`. Short, low-complexity prompts route to a free local Ollama model, common cases route to a mid-tier hosted model, and only the hard slice reaches a frontier provider. The application never learns which backend served it.

**Keep regulated data on-premise.** A clinic or law firm tags sensitive requests with `X-LLR-Sensitivity: high`, or pins by tenant in the policy. Those prompts are routed to the local backend and never leave the machine, while general traffic still benefits from cloud models.

**Add capacity overflow for a self-hosted GPU.** Run Ollama as the primary backend for everyday load and configure a hosted backend as the fallback. When the local model errors or is saturated, the router spills over to the cloud automatically and records the fallback rate so you know when to add GPU.

---

## Troubleshooting

**The server exits immediately on startup with a policy error.** The policy file is validated with Zod before the server binds a port, so a malformed file fails fast. Read the error: it names the failing path in the YAML. Confirm every route has either a `match` plus `backend` or is the `default` route, and that each named backend exists in the `backends` block. Copy `policy.example.yaml` to `policy.yaml` as a known-good baseline and reintroduce your changes from there.

**Every request lands on the wrong backend.** Routes are evaluated top to bottom and the first match wins, so order matters. A broad route placed above a specific one will shadow it. Put the most specific matches (high sensitivity, high complexity) first and the `default` route last. Check the metrics database to see which route actually fired for a given request.

**Requests to Ollama time out or return connection refused.** The router reaches Ollama at `OLLAMA_URL`, default `http://localhost:11434`. Confirm Ollama is running with `ollama list` and that the model named in your policy has been pulled with `ollama pull <model>`. When the router runs inside Docker, `localhost` points at the container, not the host: use `http://host.docker.internal:11434` or join both to the same Docker network.

**Cloud backends return 401 or 403.** The SarmaLink-AI and OpenAI backends read `SARMALINK_API_KEY` and `OPENAI_API_KEY` from the environment. An unset key is the usual cause. If a route names a cloud backend but no key is present, pin that traffic to the local backend or set the key before starting the server.

**Sensitive prompts are leaving the machine.** Privacy pinning depends on the request carrying `X-LLR-Sensitivity: high`, or on a tenant rule in the policy. Confirm the header reaches the router rather than being stripped by an upstream proxy, and that the high-sensitivity route sits above any general route so it is matched first.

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
