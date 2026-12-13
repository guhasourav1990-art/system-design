# Design 03: LLM inference gateway for many teams

- **Status:** written
- **Last reviewed:** 2026-11-15
- **Ties to:** [AI operates only through the pull request path](https://github.com/guhasourav1990-art/platform-architecture/blob/main/docs/03-multi-account-ai-platform-aws/layers/08-ai-orchestrator/adr/0001-ai-operates-only-through-the-pull-request-path.md), [Design 02: rate limiter](02-rate-limiter.md)

## The question
How do you serve many teams from shared model capacity, keep one team from starving the others, and say what each team spent?

## Requirements
- One endpoint and one credential model for every team.
- Budgets and rate limits counted in **tokens**, not requests.
- Route by model, and fall back to a second provider or pool when the first is unhealthy.
- Record usage per team, per model, per request.
- Time to first token under 1 second at the 95th percentile for the default model (design target).
- **Anti-goals:** each team holding its own provider keys; a bill nobody can split; a gateway that logs prompt text by default; a fallback that silently switches to a weaker model for a workload that cannot accept it.

## Estimate (design targets, not measurements)
| Quantity | Assumption | Result |
|---|---|---|
| Peak traffic | 20 teams, 50 requests per second in total | 50 requests per second |
| Tokens per request | 1,500 input, 400 output on average | 75,000 input and 20,000 output tokens per second |
| Self-hosted capacity | one GPU replica with continuous batching gives about 2,000 output tokens per second | 10 replicas at peak, 13 with 30% headroom |
| Usage records | 50 per second, about 0.5 KB each | about 4.3 million records and 2.2 GB per day |
| Gateway overhead | auth, budget check, routing | budget of 20 ms, small against model time |

Conclusion of the arithmetic: output tokens per second sets the GPU count, so the gateway must meter and limit in tokens. Request counts hide a 100x difference between a short and a long call.

## Design

```mermaid
flowchart LR
  T["Team service"] --> A["Auth: team identity"]
  A --> B["Token budget and rate limit"]
  B --> R["Router: model, prefix affinity, health"]
  R --> P1["Self-hosted GPU pool"]
  R --> P2["Managed provider A"]
  R -.->|"fallback"| P3["Managed provider B"]
  P1 --> M["Usage meter"]
  P2 --> M
  P3 --> M
  M -->|"async"| Q["Usage stream"]
  Q --> D[("Cost and usage store")]
  B -->|"over budget: 429"| T
```

- **Auth:** teams call with a workload identity. Provider keys live only in the gateway.
- **Budget:** a token bucket per team (see Design 02), spent with an estimate before the call and corrected with the real count after it.
- **Router:** picks the pool by requested model and health. Requests that share a long prefix go to the same replica so its cache is reused, with a spill-over rule when that replica is busy.
- **Fallback:** declared per workload. Some accept a different model, some would rather fail.
- **Metering:** the real token counts go to a stream after the response, so metering never slows a request.
- **Privacy default:** metadata is logged, prompt and response text is not, unless a team opts in for evaluation.

## Options considered
| Option | Pros | Cons | Verdict |
|---|---|---|---|
| Every team calls providers directly | No shared service to run | Keys everywhere, no shared limits, no cost split | Rejected |
| A shared client library only | No extra hop | Every language needs it; limits are not enforced centrally | Rejected |
| Central gateway (chosen) | One place for identity, budgets, routing and metering | A critical shared service to run well | Chosen |
| Gateway as a sidecar per service | No central hop | Shared budgets still need a central store; harder upgrades | Revisit at larger scale |

## Failure modes
| What fails | How we notice | Blast radius | Recovery |
|---|---|---|---|
| Gateway instances down | Health checks, error rate | All model calls | Several instances across zones, stateless, so they scale out |
| One provider degraded | Time to first token and error rate per pool | Workloads on that model | Circuit breaker opens; declared fallback is used |
| Budget store unreachable | Budget check errors | Limits become approximate | Local ceiling per instance, as in Design 02 |
| One team floods the shared GPU pool | Queue depth and per-team token rate | Latency for every team on that pool | Per-team token bucket plus fair queueing ahead of the pool |
| Popular prefix overloads one replica | Per-replica queue depth | Requests with that prefix | Spill over to the next replica past a queue threshold |
| Usage stream backs up | Consumer lag | Cost reports are late, requests are not affected | Buffer and replay; budgets use the gateway's own counters |

## What I would revisit
- Response caching for repeated prompts, and where it is safe.
- Priority classes (interactive ahead of batch) on the shared pool.
- Guardrails (input and output checks) as an optional stage in the gateway.
- 🎯 **Target-state label:** this is a design. The throughput per replica is an assumption that changes a lot with model size and hardware, and must be measured before sizing anything real.

## Left out
Fine-tuning, model evaluation, and the training platform. The build-it-yourself version of this design is in [ai-infra-projects](https://github.com/guhasourav1990-art/ai-infra-projects).
