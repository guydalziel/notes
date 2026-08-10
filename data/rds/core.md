---
tags: [rds, core]
lastUpdated: 2026-08-10
published: true
order: 1
---
# Core

Three facts that decide recovery behaviour, and that are easy to assume wrongly. See
[`_index`](_index.md) for the full resource and limit tables.

## Multi-AZ standby

A standby RDS instance sits in a **different Availability Zone** from the primary. The point is
infrastructure failure isolation, not capacity. The standby serves neither reads nor writes while the
primary is healthy, so it adds no throughput. Failover is automatic and keeps the same endpoint name.

## Backups and snapshots on deletion

The two backup kinds behave differently when a DB instance is deleted:

- **Automated backups** are deleted with the instance.
- **Manually created DB snapshots** are retained until you delete them explicitly.

This is the usual cause of "the backups were gone". Take a final manual snapshot before deleting anything
you might want back.

## RDS versus DynamoDB versus Redshift

| Service | Use case |
| --- | --- |
| RDS | Structured relational data with ad-hoc queries and transactions |
| DynamoDB | Key-addressable access at scale, with patterns known up front |
| Redshift | Data warehouse and analytical scans over large volumes |

The full argument, including when relational is the wrong tool, is in
[`../choosing-a-database`](../choosing-a-database.md).
