---
tags: [troubleshooting]
lastUpdated: 2026-07-09
published: true
---
# Troubleshooting

RDS failures announce themselves in metrics before they announce themselves in errors.

The expensive mistake is connecting to the database to investigate a problem that three CloudWatch numbers already explain.

## Method

| Probe | Cost | What it buys you |
| --- | --- | --- |
| `aws rds describe-db-instances` | one call | Status, storage, pending modifications, pending maintenance. A "storage-full" or "modifying" state ends the investigation |
| `aws rds describe-events --duration 1440` | one call | Failovers, restarts, parameter changes, snapshots in the last 24 h. The "what changed" answer, from the service itself |
| CloudWatch core five | free | `CPUUtilization`, `DatabaseConnections`, `FreeStorageSpace`, `FreeableMemory`, and the balance metrics (`BurstBalance`, `CPUCreditBalance`, `EBSIOBalance%`) |
| Performance Insights | free for 7-day retention | Top SQL by wait event: splits CPU-bound from IO-bound from lock-bound in one screen |
| Engine logs | one call | Slow query log, error log, deadlock reports |
| Connecting to the engine, reboots, failovers | interactive or disruptive | Last. A reboot resets the evidence and the caches |

**The balance metrics are the senior habit.** Instance-class credits, gp2 volume burst, and EBS throughput balance all sit at zero right before the unexplained slowdown. Nothing in the error log mentions them.

## Where does the symptom point?

```mermaid
flowchart TD
    A([RDS misbehaving]) --> B{Symptom}
    B -->|Cannot connect| C[Connectivity]
    B -->|Everything slow| P[Performance]
    B -->|Slow in episodes| S[Cliffs and stalls]
    B -->|Writes fail, reads work| ST[Storage]
    B -->|Stale data on replicas| R[Replication]
    B -->|Broke after an outage or maintenance| F[Failover and DNS]
```

## Connectivity

The error type names the layer, same as any network diagnosis:

- **Timeout**: security group or routing; the instance may also be in a private subnet you cannot reach. Test from an instance in the same VPC to bisect.
- **Connection refused**: reached the host, engine not listening; check instance status and recent events (rebooting, modifying).
- **Too many connections**: `DatabaseConnections` against `max_connections` (derived from instance memory). The classic cause is Lambda opening one connection per invocation; the fix is RDS Proxy, not a bigger instance.
- **Auth failures after "nothing changed"**: password rotation via Secrets Manager, or IAM auth token expiry (15 minutes).

## Performance

Performance Insights first: the dominant wait event classifies the problem before you read a single query.

| Dominant wait | Bound on | Move |
| --- | --- | --- |
| CPU | Compute | Find the top SQL; missing index or plan regression before instance resize |
| IO waits | Storage throughput or IOPS | Check volume type and balance metrics; gp2 at scale is usually the confession |
| Lock waits | Application contention | The blocking query is in PI; no instance size fixes a lock queue |
| `FreeableMemory` falling with swap climbing | Working set exceeds RAM | Right-size before the OOM restart does it for you |

## Cliffs and stalls

Episodic slowness with clean averages is almost always an exhausted balance:

- **`BurstBalance` at zero** (gp2): the volume drops to baseline IOPS. Fix is gp3, where baseline is provisioned, not earned.
- **`CPUCreditBalance` at zero** (t-class): the instance crawls at baseline. Unlimited mode or a fixed class.
- **`EBSIOBalance%` / `EBSByteBalance%` at zero**: the *instance's* EBS channel is exhausted even if the volume is fine.

All three recover on their own, which is why the incident "resolved itself" and will return on schedule.

## Storage

`FreeStorageSpace` at zero puts the engine into a read-only or storage-full state: reads work, writes and sometimes logins fail. Storage autoscaling prevents this but has cooldowns; a runaway log table outruns it. Check what ate the space (temp tables, binlogs, orphaned WAL) before growing the volume, or the growth just buys time.

## Replication

`ReplicaLag` interpretation: sustained lag is a write-throughput mismatch, meaning the replica needs the same or better instance and storage class as the primary. Sawtooth lag is long transactions or DDL on the primary. Aurora replicas lag in milliseconds via shared storage; classic RDS read replicas replay logs and inherit every slow query the primary runs.

## Failover and DNS

Multi-AZ failover keeps the endpoint name and changes the address behind it. Clients that cache DNS resolve the dead primary forever:

- JVMs cache DNS indefinitely by default (`networkaddress.cache.ttl`).
- Connection pools hold dead sockets until a validation query fails them.

> [!tip] The senior tell
> "The failover worked but the app never recovered" is a client-side DNS or pool problem, not an RDS problem.
> Verify with `dig` against the endpoint from the app host: if it resolves to the new AZ while the app still errors, the evidence is in.
