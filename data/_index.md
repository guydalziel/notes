---
icon: database
blurb: Where state lives: choosing a store, its limits, and how each one fails.
tags: [index, data]
lastUpdated: 2026-08-10
published: true
---
# Data

Where state lives. Databases and storage sit together here because the decision is the same one: which
persistence contract does the workload actually need.

| Page | Covers |
|---|---|
| [`choosing-a-database`](choosing-a-database.md) | Relational, key-value, cache, search, streams, and graph: matching store to access pattern |
| [`choosing-storage`](choosing-storage.md) | S3, EBS, EFS and FSx, and instance store: matching medium to semantics |
| [`rds/`](rds/_index.md) | Managed relational engines, their limits and constraints, and when relational is the wrong tool |
| [`dynamodb/`](dynamodb/_index.md) | Key-value at scale, the capacity model, and the arithmetic that decides cost |
| [`s3/`](s3/_index.md) | Object storage and its permission stack |

## The shape of the decision

Both `choosing` pages ask the same question in different vocabulary: what does the workload require that
the cheaper option cannot provide? For storage that is a semantic, such as block latency or shared POSIX.
For databases it is an access pattern, such as ad-hoc joins or sub-millisecond key reads.

The failure mode is also the same in both. Choosing wrong once is survivable. What becomes expensive is
forcing a second workload into the first workload's store. The migration then arrives when the system is
least able to absorb it.

Every store here has a cliff edge. `rds/` has the single writer, `dynamodb/` has capacity rounding and hot
keys, `s3/` has small-object economics. Read the relevant page before committing to a design that assumes
linear scaling.
