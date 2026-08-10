---
icon: database
blurb: Managed relational engines. Resources, limits, constraints, and when not to use one.
tags: [rds]
lastUpdated: 2026-07-09
published: true
---
# RDS (Relational Database Service)

Managed relational database service. Supports MySQL, PostgreSQL, MariaDB, Oracle, SQL Server, and Aurora. AWS owns the hardware, OS, patching, backups, and failover machinery; you own the schema, the queries, and the capacity choices. That split is the whole value proposition, and every constraint below follows from it.

## Resources

| Resource | What it is | The detail that matters |
| --- | --- | --- |
| **DB instance** | One engine on one box | Single writer. Vertical scaling only, and a resize is a restart |
| **Multi-AZ instance** | Synchronous standby in another AZ | Failure isolation, not capacity: the standby serves ==no reads==. Failover is automatic, ~60-120 s, same endpoint name |
| **Multi-AZ DB cluster** | One writer + ==two readable standbys== | The newer topology; don't confuse with Multi-AZ |
| **Read replica** | Asynchronous copy, up to ==5 per source== | Eventually consistent; promotable (breaks replication). Cross-region allowed |
| **Aurora** | Reimplemented storage layer | 6 copies across 3 AZs, up to ==15 replicas== with ms lag, ==128 TiB==, storage grows and shrinks itself |
| **RDS Proxy** | Managed connection pool | The answer to Lambda connection storms and faster failover |
| **Parameter / option group** | Engine configuration | Some parameters are static: applied only at reboot, and they queue silently until one |
| **Snapshots + PITR** | Backups | Automated: 1-35 day retention, 5-minute-granularity restore. Manual: never expire. Either restores to a ==new instance== with a new endpoint |
| **Blue/Green deployments** | Managed staging copy + switchover | The sane path for major version upgrades |

## Limits to memorise

| Limit | Value |
| --- | --- |
| Max storage (MySQL/PostgreSQL/MariaDB) | 64 TiB |
| Max storage (SQL Server) | 16 TiB |
| Aurora storage | 128 TiB, auto-grown |
| Read replicas per source | 5 (Aurora: 15) |
| Automated backup retention | 0-35 days |
| PITR granularity | ~5 minutes behind live |
| IAM auth token lifetime | 15 minutes |
| `max_connections` | Derived from instance memory; not a free dial |
| gp3 baseline | 3,000 IOPS regardless of size |
| Storage growth | Autoscaling grows; ==nothing shrinks== except Aurora |

## Constraints

- **Single-writer topology.** Write throughput scales vertically until it does not. Sharding is on you, and by the time you need it you are fighting the tool.
- **Storage never shrinks.** Overprovision once and you pay for it until you migrate to a new instance.
- **Encryption is a property of creation.** Enabling it on an existing instance means snapshot, copy-encrypted, restore, re-point.
- **You are not superuser.** `rds_superuser` withholds OS access and some extensions; anything needing filesystem or kernel access is out.
- **Maintenance happens.** Minor version patching in the window you chose; deprecated engine versions force upgrades on AWS's schedule, not yours.
- **A restore is a new database.** New endpoint, cold caches, parameter groups to re-attach. Rehearse it before believing the RTO.

## Trade-offs

| | For | Against |
| --- | --- | --- |
| **Operations** | Backups, patching, failover, and replicas are declarative | You cannot touch the OS when something is genuinely weird |
| **Cost** | Pay for what you provision; RIs cut 30-60% | Provisioned means paid-for headroom; idle databases bill fully |
| **Scale** | Vertical to very large instances; read scaling via replicas | Writes cap at one node; connection counts cap at memory |
| **Portability** | Engines are stock; the data model moves anywhere | Aurora is a soft lock-in: standard wire protocol, proprietary internals |

## When relational is the wrong tool

The database is wrong when the workload's shape contradicts the relational contract: normalized data, ad-hoc queries, transactions across entities, one writer.

- **Append-heavy event streams.** Unbounded inserts, queried by time window, never updated. The single writer becomes the ceiling and the indexes become the cost. Stream + object store, with the relational engine holding only derived state.
- **Key-value at scale.** If every access is "fetch by ID" and the dataset outgrows one node, you are paying for joins you never run. DynamoDB's contract fits; see [[capacity]] for its own cliff edges.
- **Multi-region active-active writes.** Classic RDS cannot; even Aurora Global Database has one write region. Genuine write-anywhere needs a database built for it, and the conflict semantics that come with it.
- **Sparse, per-record schemas.** When most columns are null and every tenant's shape differs, the schema is fighting you. Document stores make the shape the record's own business.
- **Specialist access patterns.** Graph traversals, relevance ranking, sub-millisecond cache reads, and high-cardinality time series each have a purpose-built engine. Each beats a B-tree at its own game.
- **Blobs.** Large binary columns turn backups, replication, and memory into casualties. Store the pointer, put the bytes in S3.

The inverse also holds. Transactions spanning entities, referential integrity, unpredicted reporting queries, and datasets that fit a node are exactly the relational sweet spot. Choosing DynamoDB for a workload that needs ad-hoc joins is the same mistake in the other direction.

## Related pages

- [`core`](core.md) covers Multi-AZ standby behaviour and what a deletion keeps.
- [`troubleshooting`](troubleshooting.md) covers connections, storage, replication, and failover by symptom.
- [`../choosing-a-database`](../choosing-a-database.md) covers when a relational engine is the wrong answer.

## References

- [Aurora User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide) is the authoritative
  source for Aurora's storage and replica behaviour.
- [ElastiCache Developer Guide](https://docs.aws.amazon.com/AmazonElastiCache/latest/dg/) covers the cache
  tier referenced from the database decision page.
