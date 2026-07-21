---
tags: [core]
lastUpdated: 2026-07-08
order: 1
---
# Core

## Multi-AZ (Standby Instance)

A standby RDS instance should be in a **different Availability Zone** from the primary. The point is infrastructure failure isolation. The standby is not available for reads or writes while the primary is healthy. Failover is automatic.

## Backups and Snapshots on Deletion

When a DB instance is deleted:
- **Automated backups** are deleted.
- **Manually created DB snapshots** are retained.

## RDS vs DynamoDB vs Redshift

| Service | Use case |
|---|---|
| RDS | Structured (relational) data |
| DynamoDB | Unstructured / NoSQL |
| Redshift | Data warehouse, analytics |

