# Design 02: Rate limiter for a shared platform

- **Status:** written
- **Last reviewed:** 2026-11-15
- **Ties to:** platform defaults (every service behind the shared gateway gets a limit without writing code)

## The question
How do you protect a service fairly, per tenant, without the limiter itself becoming the single point of failure?

## Requirements
- Limit requests per tenant and per route, with a burst allowance.
- Add less than 2 ms at the 99th percentile to each request.
- Limits change without a deploy.
- A rejected caller is told when to retry.
- **Anti-goals:** a limiter outage that takes every service down; one noisy tenant using the whole quota of a shared key; limits that are exact but slow.

## Estimate (design targets, not measurements)
| Quantity | Assumption | Result |
|---|---|---|
| Peak traffic | 50,000 requests per second across all services | 50,000 limiter checks per second |
| Active keys | 100,000 tenant and route pairs | 100,000 counters |
| Memory | about 100 bytes per counter | about 10 MB, so memory is not the constraint |
| Store throughput | one in-memory store shard handles about 100,000 simple operations per second | one shard fits; use three for headroom and failure isolation |
| Accuracy budget | local allowance of 10% of the limit per gateway instance | worst-case overshoot about 10% during a store outage |

Conclusion of the arithmetic: the data is tiny and the work is latency and availability, not storage.

## Design

```mermaid
flowchart LR
  C["Client"] --> G["Gateway instance"]
  G --> L["Limiter library (token bucket)"]
  L -->|"atomic check and decrement"| S[("Counter store, 3 shards")]
  L -.->|"store unreachable"| F["Local fallback bucket"]
  L -->|"allowed"| U["Upstream service"]
  L -->|"rejected: 429 and Retry-After"| C
  P["Limits config"] -->|"watched, no deploy"| L
```

- **Algorithm:** token bucket. Each key has a refill rate and a bucket size, so short bursts pass and sustained overload does not.
- **Atomicity:** read, refill and decrement run as one script inside the store, so two gateway instances cannot both spend the last token.
- **Clock:** the store's clock is used, not each gateway's, which removes clock skew between instances.
- **Sharding:** the key is hashed to one of three shards. Losing a shard affects one third of keys, not all.
- **Failure policy:** if the store is unreachable, each gateway falls back to a small local bucket (fail open with a ceiling). Traffic keeps flowing and the upstream is still protected.
- **Response:** HTTP 429 with a `Retry-After` header, and clients add jitter so they do not all return at once.

## Options considered
| Option | Pros | Cons | Verdict |
|---|---|---|---|
| Fixed window counter | Simplest, one counter | Allows double the limit at a window edge | Rejected |
| Sliding window log | Exact | Stores every request timestamp, costly at high rates | Rejected |
| Sliding window counter | Good accuracy, two counters | No natural burst allowance | Good second choice |
| Token bucket (chosen) | Bursts are explicit, two numbers per key, cheap | Needs an atomic refill-and-spend step | Chosen |
| Local limits only, no shared store | No dependency, fastest | Limit multiplies with the number of instances | Kept only as the fallback |

## Failure modes
| What fails | How we notice | Blast radius | Recovery |
|---|---|---|---|
| Counter store shard down | Error rate and latency of limiter calls | One third of keys lose exact limits | Local fallback bucket; replica promoted |
| Whole store unreachable | All limiter calls time out | Limits become approximate everywhere | Fallback buckets hold a ceiling; alert; no request is blocked by the limiter itself |
| Hot key (one huge tenant) | Per-key operation rate | One shard runs hot | Give that tenant a local pre-allocated share that syncs every second |
| Retry storm after a 429 | Rejected count climbs while allowed count is flat | The limited service and its neighbours | `Retry-After` plus client jitter; cap retries in the shared client library |
| Wrong limit pushed in config | Sudden rise in 429s after a config change | Every caller of that route | Config is versioned and validated; roll back in one step |

## What I would revisit
- Limits based on cost (tokens, bytes, query time) instead of request count. Design 03 needs this.
- Global limits across regions, where the choice is between exactness and latency.
- 🎯 **Target-state label:** every number above is an assumption for sizing. Nothing here has been load-tested.

## Left out
Billing-grade quotas (those need a durable ledger, not a cache), abuse detection, and per-user limits inside a tenant.
