---
published: true
tags: [design]
lastUpdated: 2026-07-09
order: 1
---
# Choosing storage

Storage choices follow three questions: who mounts it, what latency it needs, and whether the bytes are precious or scratch. Branch names link to sections.

```mermaid
flowchart TD
    A([Bytes to store]) --> B{Accessed how?}
    B -->|HTTP objects, whole-file| S[S3]
    B -->|Block device, one instance| E[EBS]
    B -->|POSIX, many instances| F[EFS and FSx]
    B -->|Scratch, dies with the box| I[Instance store]
```

## S3

The default for anything that tolerates object semantics: durability (11 nines) and throughput that scale without administration, at the lowest per-byte price (~$0.023/GB). Design around per-prefix rates and small-object economics (see [[cost-cliffs]]); parallelise for throughput. If the access pattern is "open, seek, append", it is not an object workload.

## EBS

Block storage for one instance at a time, AZ-locked. gp3 decouples IOPS from size (3,000 baseline; pay for more), io2 for sub-millisecond with an SLA. The senior details: volumes survive instance termination only if you tell them to, snapshots are the cross-AZ/region escape hatch, and multi-attach exists but requires a cluster filesystem, which you do not want.

## EFS and FSx

Shared POSIX at ~10x the S3 price. EFS for many-readers convenience (config, shared assets, home directories); its latency and price make it wrong as a database volume or a hot data path. FSx variants when the workload names them: Lustre for HPC scratch over S3, Windows File Server for SMB and AD.

## Instance store

NVMe at ~100 µs, bundled with the instance, gone at stop or failure. Correct for scratch, spill, and caches whose loss costs a rebuild; a durability decision has been made for you, so never let state you cannot regenerate touch it.

> [!tip] The tiebreak
> Price per GB is S3 ($0.02) → EBS ($0.08) → EFS ($0.30). Each 4x buys a semantic: block latency, then shared POSIX. Pay for the semantic the workload actually uses, not the one that feels familiar.
