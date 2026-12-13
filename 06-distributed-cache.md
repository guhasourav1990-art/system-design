# Design 06: Distributed cache

- **Status:** written
- **Last reviewed:** 2026-11-15
- **Ties to:** Designs [02](02-rate-limiter.md), [04](04-url-shortener.md) and [05](05-news-feed.md) all lean on a cache; this is how that cache behaves

## The question
How do you spread a cache over many nodes so that losing one is a small event, and what do you do about stale data, hot keys and a stampede after a miss?

## Requirements
- Get and set by key in under 1 ms at the 99th percentile inside one zone (design target).
- Losing a node loses only that node's share of keys.
- Adding a node moves only a small share of keys.
- The cache is never the source of truth.
- **Anti-goals:** a restart that sends all traffic to the database at once; a cache whose loss causes data loss; serving stale data with no upper limit on how stale.

## Estimate (design targets, not measurements)
| Quantity | Assumption | Result |
|---|---|---|
| Peak traffic | 100,000 operations per second | fits a handful of nodes |
| Data | 200 million keys of about 1 KB | about 200 GB |
| Node size | 64 GB of memory, about 50 GB usable | 4 shards minimum, 6 for headroom |
| Replicas | one replica per shard | 12 nodes |
| Loss of one shard | 6 shards | about one sixth of keys go cold, about 17% |
| Database headroom needed | a cold shard sends its reads to the database | the database must absorb about 17% of cache reads for a short time |

Conclusion of the arithmetic: the shard count sets how much one failure hurts. The database must be sized for one cold shard, not for zero cache.

## Design

```mermaid
flowchart LR
  A["Application"] --> CL["Cache client: hash ring and local near-cache"]
  CL --> S1[("Shard 1 and replica")]
  CL --> S2[("Shard 2 and replica")]
  CL --> S3[("Shards 3 to 6")]
  CL -.->|"miss, one caller per key"| DB[("Database: source of truth")]
  DB -.->|"fill with TTL and jitter"| CL
  W["Write path"] --> DB
  W -->|"delete key after commit"| CL
```

- **Placement:** consistent hashing with many virtual points per node. Adding or removing a node moves about one share of the keys, not all of them.
- **Pattern:** cache-aside. Read the cache, on a miss read the database and fill the cache. On a write, commit to the database and then delete the key.
- **Staleness limit:** every key has a time to live, so the worst case is bounded even if a delete is missed.
- **Jitter on expiry:** a random spread of about 10% on each time to live, so keys written together do not all expire together.
- **Stampede control:** on a miss only one caller per key rebuilds the value. The others wait briefly or get the old value.
- **Hot keys:** a small in-process near-cache with a time to live of a second or two takes the top keys off the network.
- **Eviction:** least recently used by default. Least frequently used suits workloads with a stable popular set.

## Options considered
| Option | Pros | Cons | Verdict |
|---|---|---|---|
| Hash modulo node count | Trivial | Changing the node count moves almost every key | Rejected |
| Consistent hashing in the client (chosen) | Small movement on change; no proxy hop | Every client must share the same ring view | Chosen |
| Proxy tier in front of the shards | Clients stay simple | An extra hop and another service to run | Use when many languages share the cache |
| Write-through (update the cache on every write) | Fresh reads | Two writes that can disagree on failure | Rejected in favour of delete on write |
| Local cache only | Fastest, no network | Each instance has a different view; memory repeats per instance | Kept as the near-cache layer |

## Failure modes
| What fails | How we notice | Blast radius | Recovery |
|---|---|---|---|
| One shard primary lost | Node health and miss rate | Brief errors for one sixth of keys | Replica promoted; data stays warm |
| Shard and replica both lost | Miss rate jumps for one sixth of keys | Extra database load of about 17% of reads | Stampede control limits rebuild load; shard refills on its own |
| A popular key expires | Burst of misses for one key | Database gets many identical queries | One rebuild per key; refresh a little before expiry |
| Delete after write fails | Stale reads reported, or caught by version checks | One key, until its time to live | Time to live bounds it; retry the delete from a queue |
| Whole cache restarted empty | Hit rate near zero | The database, at full read load | Warm in stages; shed load at the edge; never restart all shards together |

## What I would revisit
- Versioned values, so a late cache fill cannot overwrite a newer one.
- Cross-region caches, where a delete has to travel and can arrive late.
- 🎯 **Target-state label:** arithmetic on stated assumptions. Not built or measured.

## Left out
Persistence to disk, cache as a queue or lock service, and managed-service pricing.
