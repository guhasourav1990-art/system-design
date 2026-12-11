# Design 04: URL shortener

- **Status:** written
- **Last reviewed:** 2026-11-15
- **Ties to:** n/a (a classic, kept here because it teaches ID generation and read-heavy storage in the smallest possible system)

## The question
How do you hand out short, unique IDs at scale and serve a read-heavy lookup quickly and cheaply?

## Requirements
- Create a short link for a long URL; redirect a short link to its long URL.
- Short codes are unique and never reused.
- Redirect in under 50 ms at the 99th percentile (design target).
- Links last five years by default.
- **Anti-goals:** codes that can be guessed in order (lets anyone walk the whole table); a redirect that needs the primary database for every hit; two long URLs ever sharing a code.

## Estimate (design targets, not measurements)
| Quantity | Assumption | Result |
|---|---|---|
| Writes | 100 million new links per month | about 40 per second |
| Reads | 10 reads for every write, peak 5 times the average | about 400 per second average, 2,000 at peak |
| Records | 100 million per month for five years | 6 billion |
| Storage | about 500 bytes per record | about 3 TB |
| Code space | 7 characters of base 62 | 62^7, about 3.5 trillion codes, far above 6 billion |
| Cache | the 10 million most-read links at 500 bytes | about 5 GB of memory |

Conclusion of the arithmetic: writes are trivial, storage is modest, and reads dominate. So the design is about the cache and the ID scheme.

## Design

```mermaid
flowchart LR
  U["User"] --> E["Edge and load balancer"]
  E -->|"POST create"| W["Write service"]
  E -->|"GET code"| R["Redirect service"]
  W --> I["ID range allocator"]
  W --> D[("Key-value store, partitioned by code")]
  R --> K[("Cache")]
  K -.->|"miss"| D
  R -->|"302 redirect"| U
  R -->|"async"| A["Click events stream"]
```

- **ID generation:** each write service instance takes a range of numbers (say one million) from a small allocator. It numbers links from its range, scrambles the number with a fixed reversible mapping so codes do not look sequential, and writes it in base 62.
- **Storage:** a key-value store partitioned by code. The lookup is always by exact key, so no secondary index is needed.
- **Read path:** cache first, store on a miss, then fill the cache. A link that does not exist is cached briefly too, so repeated bad lookups do not reach the store.
- **Redirect code:** 302 (temporary), so every click reaches the service and can be counted. 301 would be cached by browsers and hide the clicks.
- **Analytics:** clicks go to a stream after the redirect is sent.

## Options considered
| Option | Pros | Cons | Verdict |
|---|---|---|---|
| Hash of the long URL, cut to 7 characters | No coordination; same URL gives same code | Collisions need a check and retry on every write | Rejected |
| Random code, check for collision | Unguessable | A read before every write; slower as the table fills | Acceptable at small scale |
| One global counter | Simple, no collisions | A single point of failure and a bottleneck | Rejected |
| Counter ranges per instance, scrambled (chosen) | No collisions, no per-write coordination | A crashed instance wastes the rest of its range | Chosen; wasted codes are cheap |

## Failure modes
| What fails | How we notice | Blast radius | Recovery |
|---|---|---|---|
| Cache down | Hit rate drops, store latency rises | Redirects slow, still correct | Store absorbs reads; cache warms again on its own |
| Range allocator down | Range request errors | New links only once instances use up their range | Instances hold a spare range; allocator is replicated |
| One store partition down | Error rate for a slice of codes | That slice of links | Replica promoted; cached links keep working |
| A viral link (hot key) | One key dominates reads | One cache node | Serve it from the edge; short local cache in the redirect service |
| Abuse (links to harmful sites) | Reports and a scanning job | Reputation of the whole domain | Block list checked at create and at redirect |

## What I would revisit
- Custom aliases, which bring back the uniqueness check on write.
- Expiry and clean-up of dead links.
- 🎯 **Target-state label:** arithmetic on stated assumptions. Not built or measured.

## Left out
User accounts, link editing, and detailed analytics dashboards.
