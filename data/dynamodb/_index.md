---
tags: [aws, dynamodb, nosql, cheatsheet]
lastUpdated: 2026-07-08
published: true
---
# DynamoDB

Serverless NoSQL key-value and document store. The contract is strict: access patterns are declared up
front through keys and indexes. There is no query planner to compensate for getting them wrong.

- Single-digit-millisecond reads at any scale.
- Billed per request, or per unit of provisioned throughput.

See [`capacity`](capacity.md) for the arithmetic that decides cost, and
[`troubleshooting`](troubleshooting.md) for diagnosis.

## Core concepts

| Term | Meaning |
| --- | --- |
| **Table** | Collection of items; no schema beyond the primary key |
| **Item** | A row. Up to ==400 KB== including attribute names |
| **Attribute** | A field: scalar, set, list, or map (nested up to 32 levels) |
| **Partition key (PK)** | Hashed to pick the physical partition. Mandatory |
| **Sort key (SK)** | Optional. Orders items within a partition and enables range conditions (`begins_with`, `BETWEEN`) |
| **Composite key** | PK + SK. Many items per PK; each PK+SK pair is unique |
| **LSI** | Alternate *sort* key on the same PK. Can only be created ==with the table==, shares its capacity, max 5 |
| **GSI** | Alternate PK (+SK). Can be added any time, has its own capacity, ==eventually consistent only==, default max 20 |
| **Streams** | Ordered change log with 24 h retention; can trigger Lambda. Record types: `KEYS_ONLY`, `NEW_IMAGE`, `OLD_IMAGE`, `NEW_AND_OLD_IMAGES` |
| **TTL** | Epoch-seconds attribute. Expired items are deleted for free within ~48 h |
| **DAX** | Write-through cache with microsecond reads. Eventually-consistent reads only |

## Limits to memorise

| Limit | Value |
| --- | --- |
| Item size | 400 KB |
| Per-partition throughput | 3,000 RCU / 1,000 WCU |
| Partition size | 10 GB (hard cap for each LSI item collection) |
| `Query`/`Scan` response page | 1 MB, then paginate via `LastEvaluatedKey` |
| `BatchGetItem` | 100 items / 16 MB |
| `BatchWriteItem` | 25 put/delete requests / 16 MB |
| Transactions | 100 items / 4 MB, all-or-nothing |
