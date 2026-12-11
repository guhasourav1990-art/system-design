# Design 01: Multi-region failover for a tiered platform

- **Status:** written
- **Last reviewed:** 2026-11-10
- **Ties to:** [Recovery tiers and a multi-AZ baseline](https://github.com/guhasourav1990-art/platform-architecture/blob/main/docs/03-multi-account-ai-platform-aws/layers/06-disaster-recovery/adr/0001-recovery-tiers-and-multi-az-baseline.md), [Rebuild from code, replicate the hard parts](https://github.com/guhasourav1990-art/platform-architecture/blob/main/docs/03-multi-account-ai-platform-aws/layers/06-disaster-recovery/adr/0002-rebuild-from-code-and-replicate-the-hard-parts.md)

## The question
When is a second region worth its cost, and how do you prove the failover works before you need it?

## Requirements
- Three recovery tiers, set per product (design targets): **Tier 1** RTO under 1 hour, RPO under 5 minutes; **Tier 2** RTO under 4 hours, RPO under 1 hour; **Tier 3** RTO under 24 hours, RPO up to 24 hours.
- Failover must be rehearsable on a schedule, not only in a disaster.
- Cost must scale with the tier: most products should not pay for a second region.
- **Anti-goals:** a design that fails over automatically on a false alarm; a standby nobody has ever promoted; paying active-active prices for products that can wait a day.

## Estimate (design targets)
Assume 40 products: 4 in Tier 1, 12 in Tier 2, 24 in Tier 3.

| Quantity | Assumption | Result |
|---|---|---|
| Tier 1 standby cost | Warm standby at about 40% of primary compute, data replicated | about 0.4x primary per product, 4 products |
| Tier 2 standby cost | Infrastructure as code only, data in cross-region backup | storage only, near 0.05x primary |
| Tier 3 | Backup restore in a new region | backup storage only |
| Fleet standby cost | (4 x 0.4) + (12 x 0.05) + (24 x ~0) = 2.2 primary-equivalents on 40 products | about 5.5% over running one region |
| Active-active for all | 40 x ~1.0 | about 100% over running one region |

Conclusion of the arithmetic: tiering cuts the cost of resilience from roughly doubling the estate to adding a few percent. That is the whole argument for tiers.

## Design

```mermaid
flowchart LR
  U[Users] --> DNS[Health-checked DNS routing]
  DNS -->|primary| A[Region A: full stack]
  DNS -.->|failover| B[Region B: warm for Tier 1]
  A -- async replication --> B
  A -- backups --> C[(Cross-region backup)]
  C -.->|restore| B
```

- **Baseline for every product:** multi-AZ inside one region. Most outages are zonal, and this is cheap.
- **Tier 1:** warm standby in a second region, data replicated asynchronously, traffic switched by a **manual, rehearsed** promotion step (not automatic).
- **Tier 2:** the second region is rebuilt from code on demand; data restored from cross-region backup.
- **Tier 3:** restore from backup into a new region if the primary is lost.
- **Rebuild, don't replicate, the platform:** clusters, networks and pipelines come back from code. Replication effort goes to data and the few dependencies that cannot be recreated (secrets, identity, registry).

## Options considered
| Option | Pros | Cons | Verdict |
|---|---|---|---|
| Active-active everywhere | Lowest RTO | About double cost; hard data consistency; most products do not need it | Rejected |
| Active-passive for all, same design | Simple story | Pays warm-standby cost for Tier 3 products | Rejected |
| Tiered recovery (chosen) | Cost follows need; clear conversation per product | Needs honest tier assignment and regular exercises | Chosen |
| Automatic failover on health checks | Fastest | A false positive causes an outage and a data split risk | Rejected for Tier 1; revisit with strong signal quality |

## Failure modes
| What fails | How we notice | Blast radius | Recovery |
|---|---|---|---|
| One zone | Health checks and node alerts | Capacity only, multi-AZ absorbs it | Automatic rescheduling |
| Whole primary region | Provider status plus synthetic checks from outside | All tiers in that region | Promote Tier 1 standby; rebuild Tier 2 from code; restore Tier 3 |
| Replication lag higher than RPO | Lag metric against the tier's RPO | Tier 1 data loss on failover | Alert at 50% of RPO; stop risky deploys; decide to fail over with eyes open |
| Standby has drifted from primary | Scheduled promotion exercise fails | Tier 1 RTO is a lie | Treat a failed exercise as an incident; fix the drift |
| Dependency exists in one region only (identity, secrets, registry) | Dependency review and exercise | Standby cannot start | Replicate it first; it is the real RTO |

## What I would revisit
- Automatic failover once signal quality justifies the risk of acting on a false alarm.
- Data stores that cannot do cross-region replication at the needed RPO; they set the real tier.
- 🎯 **Target-state label:** quarterly rehearsals are the design intent; the estimate above is arithmetic on assumptions, not a measured result.

## Left out
Multi-cloud failover, partial-region degradation, and per-service runbooks (each deserves its own design).
