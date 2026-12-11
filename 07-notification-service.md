# Design 07: Notification service

- **Status:** written
- **Last reviewed:** 2026-12-11
- **Ties to:** [Design 02: rate limiter](02-rate-limiter.md) (per-provider and per-user send limits), [Design 06: distributed cache](06-distributed-cache.md) (preference and dedupe lookups)

## The question
How do you deliver a notification to the right person, on the right channel, **once**, when every downstream provider is slow, rate-limited or occasionally down?

## Requirements
- Producers (any service) send one event; the service fans it out to email, SMS, push and in-app, based on user preferences.
- At-least-once delivery from the service, with **effectively-once** effects for the user: a retry must not send the same SMS twice.
- Transactional messages (password reset, trade confirmation) deliver within 10 seconds at the 99th percentile; bulk messages (digests, marketing) can take hours.
- One slow or failing provider must not delay the other channels.
- Users can opt out per channel and per category, and quiet hours are respected for non-urgent messages.
- **Anti-goals:** a marketing blast delaying a password reset; a provider outage turning into a retry storm that gets the account throttled; a notification sent to someone who opted out.

## Estimate (design targets, not measurements)
| Quantity | Assumption | Result |
|---|---|---|
| Users | 20 million, 5 million daily active | Preference table about 20M rows, small enough to cache hot users |
| Events | 50 million per day, peaks at 10× the average | about 600 per second average, 6,000 per second at peak |
| Fan-out | 1.5 channels per event on average | about 9,000 sends per second at peak |
| Payload | about 2 KB per message including template variables | about 150 GB per day of message records before compaction |
| Dedupe window | keep idempotency keys for 7 days | about 525 million keys at about 100 bytes, about 50 GB in a key-value store with TTL |
| Provider limits | SMS provider allows 500 sends per second per account | SMS needs its own queue and a send-rate limit, or it becomes the bottleneck |

Conclusion of the arithmetic: throughput is modest. The design problem is **isolation, retries and dedupe**, not scale.

## Design

```mermaid
flowchart LR
  P["Producer services"] -->|"event + idempotency key"| API["Notify API"]
  API --> DD{"Seen this key?"}
  DD -->|"yes"| ACK["Return original result"]
  DD -->|"no"| PREF["Resolve preferences<br/>opt-outs · quiet hours · locale"]
  PREF --> RT["Router"]
  RT --> QT[["Transactional queues<br/>per channel"]]
  RT --> QB[["Bulk queues<br/>per channel"]]
  QT --> W["Channel workers<br/>template · rate limit · send"]
  QB --> W
  W --> PROV["Providers<br/>email · SMS · push"]
  W -->|"retryable failure"| RQ[["Retry queue<br/>exponential backoff + jitter"]]
  RQ --> W
  W -->|"exhausted"| DLQ[["Dead-letter queue"]]
  PROV -.->|"delivery receipts"| RCPT["Receipt handler"] --> LOG[("Message log")]
  W --> LOG
```

- **Idempotency at the edge:** producers send an idempotency key (for example `password-reset:{user}:{request}`). The API stores the key with a 7-day TTL using a conditional write; a duplicate returns the original result instead of creating a second message.
- **Preferences before queueing:** opt-outs and quiet hours are resolved once, at the API, so workers never send to someone who opted out. Non-urgent messages that hit quiet hours are scheduled, not dropped.
- **Queues split by priority and by channel:** transactional and bulk never share a queue, and each channel has its own. A blocked SMS provider fills only the SMS queues; email and push keep flowing. Bulk workers have a concurrency cap so they cannot starve transactional workers.
- **Per-message idempotency at the provider:** each send carries a message id. Providers that accept an idempotency key get it; for the rest, the worker records "sent" in the message log **before** acknowledging the queue message, and checks it on redelivery. That narrows the double-send window to a crash between the provider call and the log write, which is accepted and measured.
- **Backpressure:** workers take send rates from the shared limiter (design 02), set slightly below each provider's published limit. When a provider returns 429 or 5xx, the message goes to the retry queue with exponential backoff and jitter, up to a maximum age (minutes for transactional, hours for bulk). After that it is dead-lettered with the reason attached.
- **Fallback channel:** a transactional message whose primary channel fails (for example push to an uninstalled app) can fall back to the next channel the user allows, once.
- **Receipts close the loop:** provider callbacks update the message log, so "sent", "delivered", "bounced" and "opened" are queryable per message and per producer.

## Options considered
| Option | Pros | Cons | Verdict |
|---|---|---|---|
| Producers call providers directly | No new service | Every team rebuilds retries, preferences and dedupe; no global view | Rejected |
| One shared queue for everything | Simplest to run | A marketing blast or one slow provider delays password resets | Rejected |
| Queues per priority and channel (chosen) | Isolation where it matters, simple consumers | More queues to operate and alert on | Chosen |
| Exactly-once via distributed transactions | Clean guarantee on paper | Providers are outside the transaction; it cannot actually be exactly-once | Rejected; idempotency keys instead |
| Workflow engine per message | Rich retries and timers | Heavy for simple sends; useful later for multi-step campaigns | Kept for campaigns, not single sends |

## Failure modes
| What fails | How we notice | Blast radius | Recovery |
|---|---|---|---|
| SMS provider outage | Error rate per provider; SMS queue age climbs | SMS only | Retries with backoff; transactional falls back to email or push where allowed; switch to secondary provider |
| Retry storm after recovery | Send rate spikes to the provider limit | That provider account | Limiter caps the send rate; jitter spreads retries |
| Worker crash after send, before log write | Duplicate-send rate from receipt reconciliation | One duplicate message | Accepted and measured; provider idempotency keys where supported |
| Bulk campaign floods the system | Bulk queue depth; transactional latency stays flat | Bulk only, by design | Concurrency caps on bulk workers |
| Preference cache stale | Opt-out complaints; cache age metric | Users who changed preferences recently | Short TTL; invalidate on preference change events |
| Dead-letter queue grows silently | DLQ depth alert | Messages never delivered | Daily review; replay tool after the cause is fixed |

## What I would revisit
- A per-user delivery budget, so no one gets 30 notifications in an hour even when every one is valid.
- Digesting: collapse several low-priority events into one message.
- Provider failover based on live delivery rates instead of a static primary and secondary.
- 🎯 **Target-state label:** every number above is a sizing assumption. Nothing here has been load-tested.

## Left out
Campaign authoring and segmentation, A/B testing of content, and in-app message rendering on the client.
