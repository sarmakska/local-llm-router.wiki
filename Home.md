# local-llm-router

Route every prompt to the cheapest model that can do the job. Local first, cloud when needed.

Built by [Sarma Linux](https://sarmalinux.com). MIT licence.

---

## What this is

A drop-in OpenAI-compatible proxy. Any client points at `local-llm-router` instead of OpenAI. The router classifies the request, applies a declarative YAML policy, and decides whether to send it to a local Ollama model, hosted SarmaLink-AI, or a frontier provider. It speaks both Chat Completions and the Responses API, streams natively, and resolves model families so one policy drives your whole fleet.

The economics of LLM apps reward routing. A small local model handles the bulk of trivial traffic for free. A mid-tier hosted model handles common cases. Frontier models handle the hard slice. The trick is deciding which is which without a human in the loop. This is that.

## Who this is for

- Teams running Ollama locally who want automatic cloud fallback.
- Engineers reducing LLM spend by routing cheap tasks to cheap models.
- Operators who need privacy-pinned prompts to stay on the local network.

## Key features

- **OpenAI-compatible** with both surfaces: `/v1/chat/completions` and `/v1/responses`. Any OpenAI SDK client works unchanged with `model: "auto"`.
- **Model-family routing** resolves the classifier's family to a concrete model: Qwen 2.5 Coder for code, Gemma 3 for vision, Llama 4 for general work.
- **Latency budgets** shift a request from a slow local model to the cloud when a route's budget would be missed.
- **Streaming** passes the backend's native server-sent events straight through, including Ollama 0.5.
- **YAML policy DSL** routes by task, sensitivity, complexity, and modality. Human-readable, Zod-validated on startup.
- **Privacy pinning** keeps sensitive requests on the local machine.
- **Three backends** with a registry that makes a fourth roughly sixty lines.
- **Metrics** on Node's built-in `node:sqlite`, exposed as JSON and Prometheus text.
- **Rolling A/B** mirrors a sample of traffic to a candidate backend and recommends promotions from real production latency.

## Stack

Node 24, TypeScript 5, Hono 4, `node:sqlite`.

---

## Architecture

```mermaid
graph TD
  C[OpenAI SDK / curl / any client]
  C -->|"POST /v1/chat/completions or /v1/responses"| R[local-llm-router]
  R --> CL[Classifier]
  CL -->|task, complexity, sensitivity, modality, family, tokens| D[Decision engine]
  D -->|read on startup| P[policy.yaml]
  D -->|latency probe| M[(metrics SQLite)]
  D --> O[Ollama local]
  D --> SL[SarmaLink-AI cloud]
  D --> OAI[OpenAI frontier]
```

A request flows through four stages:

1. **Classify.** A cheap, deterministic heuristic inspects the last user message and emits a tag set: task type (code, web search, summarisation, classification, vision, general), complexity (low, medium, high from token count), sensitivity (from the `X-LLR-Sensitivity` header), modality (text or image, detected from multimodal content parts), an open-weight model family, and an estimated token count. No model call, no network hop.
2. **Decide.** The decision engine walks the policy routes top to bottom and returns the first match. The route names a primary backend and an optional fallback, and the engine resolves the classifier's family to a concrete model from the backend's `families` map. If the route sets `latencyBudgetMs` and the primary is expected to miss it, the request shifts to the faster fallback.
3. **Dispatch.** The backend registry calls the chosen provider. Buffered requests return parsed JSON; streaming requests pass the backend's native SSE straight through. On error the router transparently retries the fallback.
4. **Record.** Every attempt writes backend, latency, success, and any fallback to SQLite for per-route reporting, the latency-budget probe, and the rolling A/B loop.

The router is stateless apart from the metrics database, so it scales horizontally behind a load balancer. The policy is validated with Zod at startup, so a malformed file fails fast rather than at request time.

## Real-world use cases

**Cut LLM spend without touching application code.** Point an existing OpenAI client at the router with `model: "auto"`. Short, low-complexity prompts route to a free local Ollama model, common cases route to a mid-tier hosted model, and only the hard slice reaches a frontier provider. The application never learns which backend served it.

**Keep regulated data on-premise.** A clinic or law firm tags sensitive requests with `X-LLR-Sensitivity: high`, or pins by tenant in the policy. Those prompts route to the local backend and never leave the machine, while general traffic still benefits from cloud models.

**Protect an interactive latency budget.** Set `latencyBudgetMs` on the default route. When the local model is warm and fast it serves the request; when it is cold or saturated and would miss the budget, the router spills to the faster hosted backend and records the shift so you know when to add GPU.

---

## Troubleshooting

**The server exits immediately on startup with a policy error.** The policy file is validated with Zod before the server binds a port, so a malformed file fails fast. Read the error: it names the failing path in the YAML. Confirm every route has either a `match` plus `backend` or is the `default` route, and that each named backend exists in the `backends` block. Copy `policy.example.yaml` to `policy.yaml` as a known-good baseline and reintroduce your changes from there.

**Every request lands on the wrong backend.** Routes are evaluated top to bottom and the first match wins, so order matters. A broad route placed above a specific one will shadow it. Put the most specific matches (high sensitivity, vision, high complexity) first and the `default` route last. Call `GET /v1/metrics` to see which backend actually served recent traffic.

**Requests always shift to the cloud.** A route's `latencyBudgetMs` shifts to the fallback when the local backend's expected latency exceeds the budget. Before live metrics exist the engine uses the backend's declared `p50Ms` hint, so an over-pessimistic hint will shift everything. Lower the hint, raise the budget, or drop the budget on routes that should always stay local.

**Requests to Ollama time out or return connection refused.** The router reaches Ollama at the `endpoint` in your policy, default `http://localhost:11434`. Confirm Ollama is running with `ollama list` and that the model named in your `families` map has been pulled with `ollama pull <model>`. When the router runs inside Docker, `localhost` points at the container, not the host: use `http://host.docker.internal:11434` or join both to the same Docker network.

**Cloud backends return 401 or 403.** The SarmaLink-AI and OpenAI backends read `SARMALINK_API_KEY` and `OPENAI_API_KEY` from the environment. An unset key is the usual cause. If a route names a cloud backend but no key is present, pin that traffic to the local backend or set the key before starting the server.

**Streaming returns the whole response at once.** Streaming only engages when the request body sets `stream: true`. Confirm your client requests streaming and that no upstream proxy buffers `text/event-stream` responses.

## Wiki pages

- [Architecture](Architecture): routing diagram, request flow sequence, component table
- [Quick-Start](Quick-Start): install, policy file, first routed request, Responses API, streaming
- [Policy-DSL](Policy-DSL): backends, families, routes, match keys, latency budgets, fallback, default
- [Backends](Backends): Ollama, SarmaLink-AI, OpenAI, family maps, adding a new backend
- [Privacy-Pinning](Privacy-Pinning): per-request, per-tenant, content-based pinning
- [Metrics-and-AB](Metrics-and-AB): schema, queries, rolling A/B, Prometheus export
- [Deployment](Deployment): Docker, docker-compose with Ollama, Fly.io, sidecar pattern
- [Roadmap](Roadmap): what is shipped and what is next

## Repository

[github.com/sarmakska/local-llm-router](https://github.com/sarmakska/local-llm-router)
