# Design 05: News feed

- **Status:** written
- **Last reviewed:** 2026-11-15
- **Ties to:** n/a (the clearest example of choosing between work at write time and work at read time)

## The question
Do you build each user's feed when someone posts, or when someone opens the app, and what do you do about accounts with millions of followers?

## Requirements
- A user sees recent posts from the accounts they follow, newest first.
- Opening the feed takes under 200 ms at the 99th percentile (design target).
- A new post appears in followers' feeds within 5 seconds for normal accounts.
- **Anti-goals:** one post from a huge account causing millions of writes that delay everyone else; a feed that is rebuilt from scratch on every open; losing posts when a cache node restarts.

## Estimate (design targets, not measurements)
| Quantity | Assumption | Result |
|---|---|---|
| Daily active users | 10 million | 10 million feeds to keep warm |
| Posts | 2 per user per day | 20 million per day, about 230 per second |
| Fan-out | 200 followers on average | 4 billion feed inserts per day, about 46,000 per second |
| Feed reads | 10 opens per user per day | 100 million per day, about 1,160 per second |
| Feed cache | 500 post IDs of 8 bytes per user | about 40 GB |
| Largest accounts | 5 million followers | one post would mean 5 million inserts |

Conclusion of the arithmetic: fan-out work is about 40 times the read rate, but it is cheap, small and can run in the background. Reads must be fast. So do the work at write time, except where one post would cause millions of writes.

## Design

```mermaid
flowchart LR
  A["Author"] --> PS["Post service"]
  PS --> PD[("Post store")]
  PS --> Q["Fan-out queue"]
  Q --> FW["Fan-out workers"]
  FW --> FG[("Follower graph")]
  FW --> FC[("Feed cache: post IDs per user")]
  R["Reader"] --> FS["Feed service"]
  FS --> FC
  FS -->|"large accounts the reader follows"| PD
  FS -->|"fetch post bodies"| PC[("Post cache")]
  FS --> R
```

- **Normal accounts, fan-out on write:** a post goes to a queue. Workers read the author's followers and add the post ID to each follower's feed list in the cache.
- **Large accounts, fan-out on read:** above a follower threshold (say 100,000), nothing is fanned out. When a reader opens the feed, the service fetches recent posts from the few large accounts they follow and merges them in.
- **The feed holds IDs only.** Post bodies come from a separate post cache, so an edited or deleted post is correct everywhere at once.
- **The cache can be rebuilt.** The post store and follower graph are the source of truth. A lost feed list is rebuilt on the next open.
- **Inactive users are skipped.** Feeds are kept only for users seen in the last 30 days, which removes much of the fan-out.

## Options considered
| Option | Pros | Cons | Verdict |
|---|---|---|---|
| Fan-out on read for everyone | Posting is instant and cheap | Every open queries many accounts; slow for people who follow many | Rejected |
| Fan-out on write for everyone | Reads are one lookup | A large account's post causes millions of writes | Rejected |
| Hybrid by follower count (chosen) | Fast reads, bounded write cost | Two code paths, and a merge step on read | Chosen |
| Ranked feed from a model | Better engagement | Needs a feature store and a ranking service | Left out; a ranking stage can be added after the merge |

## Failure modes
| What fails | How we notice | Blast radius | Recovery |
|---|---|---|---|
| Fan-out workers fall behind | Queue age against the 5-second target | New posts appear late | Scale workers on queue age; drop fan-out for inactive users first |
| Feed cache node lost | Miss rate for a slice of users | Those users get a slower first open | Rebuild from follower graph and post store |
| Follower graph store slow | Fan-out latency | New posts late; reads unaffected | Cache follower lists for busy authors |
| An account crosses the threshold | Follower count check on post | Mixed state for that account | Switch at post time; old fanned-out IDs stay valid |
| Duplicate delivery from the queue | Same post ID added twice | A repeated post in one feed | Inserts are idempotent by post ID |

## What I would revisit
- Where the threshold sits; it should come from measured fan-out cost, not a guess.
- Ranking, and what it does to cache design.
- 🎯 **Target-state label:** arithmetic on stated assumptions. Not built or measured.

## Left out
Media storage, notifications, search, and privacy rules such as blocked accounts.
