---
published: true
tags: [design]
lastUpdated: 2026-07-09
order: 1
---
# Choosing a database

Match the store to the workload's access pattern. The detailed arguments live in the RDS design page, under "when relational is the wrong tool", and in the DynamoDB pages. Branch names link to sections.

```mermaid
flowchart TD
    A([Data workload]) --> B{Access pattern}
    B -->|Ad-hoc queries, joins, transactions| R[Relational]
    B -->|Known key-based patterns at scale| D[Key-value]
    B -->|Sub-millisecond hot reads| C[Cache]
    B -->|Relevance-ranked text search| O[Search]
    B -->|Append-only, time-windowed| S[Streams and lake]
    B -->|Relationship traversals| G[Graph]
```

## Relational

RDS or Aurora when queries are not fully known at design time, integrity constraints matter, and transactions span entities. Aurora when replica count, failover speed, or storage elasticity outgrow classic RDS. The ceiling is the single writer, so plan the exit before you need it. Sharding a live relational database is a rewrite wearing a migration's clothes.

## Key-value

DynamoDB when every access pattern is known, key-addressable, and the scale or ops budget rules out node management. The contract is strict: no ad-hoc queries, capacity math instead of query tuning ([[capacity]]), and consistency semantics you must design for rather than assume.

## Cache

ElastiCache (Redis) is a latency tier, not a database: sub-millisecond reads for data owned elsewhere. The design work is invalidation and cold-start behaviour; the failure mode is treating cache contents as durable.

## Search

OpenSearch for relevance ranking, fuzzy matching, aggregations over text. It is an index, not a source of truth: feed it from the system of record and rebuild it without fear.

## Streams and lake

Kinesis or MSK into S3 (Parquet) for event-shaped data: unbounded appends, time-window reads, analytical replay. The DynamoDB system-design note carries the full cost argument against putting this in a database. The same argument applies to relational engines, with different arithmetic.

## Graph

Neptune only when the workload is genuinely traversal-shaped (friend-of-friend, dependency closure at depth). Most "graph" requirements are two joins in disguise; the real ones cannot be faked with a relational schema at depth.

> [!tip] The polyglot default
> Mature systems converge on relational for the core, key-value for hot paths with fixed patterns, a cache in front, search as a projection, and a lake for events. The mistake is not choosing wrong once; it is forcing the second workload into the first workload's store.
