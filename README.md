# system-design

Worked system designs for four areas I write about: **system design, cloud infrastructure, AI infrastructure and the AI development lifecycle (AIDLC)**. A place to come back to for the method, the numbers and the trade-offs.

Everything here is original practice work. All numbers are **design targets from stated assumptions, not measurements**, and every account, name and value in the examples is a placeholder. Nothing describes any employer's systems.

Designs link to each other where one builds on another.

## Method (every design follows [the template](template.md))

1. Requirements and non-goals (what would make this a failure even if it works)
2. Estimate: traffic, storage, bandwidth, cost order of magnitude
3. Design: the smallest thing that meets the requirements
4. Trade-offs: options considered, why this one
5. Failure modes: what breaks first, how we notice, how we recover
6. What I would revisit and what I deliberately left out

## Designs

| # | Design | Core question | Ties to | State |
|---|---|---|---|---|
| 01 | [Multi-region failover for a tiered platform](01-multi-region-failover.md) | When is a second region worth its cost, and how do you prove it works? | none | ✅ written |
| 02 | [Rate limiter for a shared platform](02-rate-limiter.md) | How do you protect a service fairly without a single point of failure? | none | ✅ written |
| 03 | [LLM inference gateway for many teams](03-llm-inference-gateway.md) | How do you serve many teams from shared GPUs and bill per token? | Design 02 | ✅ written |
| 04 | [URL shortener](04-url-shortener.md) | ID generation, caching and read-heavy storage | n/a | ✅ written |
| 05 | [News feed](05-news-feed.md) | Fan-out on write vs read | n/a | ✅ written |
| 06 | [Distributed cache](06-distributed-cache.md) | Eviction, consistency, hot keys | Designs 02, 04, 05 | ✅ written |
| 07 | [Notification service](07-notification-service.md) | How do you deliver once, on the right channel, when every provider is slow or down? | Designs 02, 06 | ✅ written |
| 08 | Payments ledger | Exactly-once effects and audit | n/a | 🎯 queued |
| 09 | Chat | Ordering, presence, delivery guarantees | n/a | 🎯 queued |
| 10 | Search | Indexing, ranking, freshness | n/a | 🎯 queued |

## Related

- [platform-architecture](https://github.com/guhasourav1990-art/platform-architecture): the reference architectures these designs support.
- [ai-infra-projects](https://github.com/guhasourav1990-art/ai-infra-projects): the build-it-yourself version of design 03.

- [learn-by-building](https://github.com/guhasourav1990-art/learn-by-building): plain-language project guides, including an AIDLC explainer.

## Sources

Kleppmann, *Designing Data-Intensive Applications*; Alex Xu, *System Design Interview* vols 1 and 2; the open `system-design-primer`; cloud Well-Architected guidance for the pillar review.
