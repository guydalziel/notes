---
tags: [troubleshooting]
lastUpdated: 2026-07-09
published: true
---
# Troubleshooting

DynamoDB has no slow queries and no locks to hunt: nearly every problem is throttling, a hot key, or a consistency-model surprise wearing an application-bug costume. The metrics distinguish them; the SDK's silent retries hide them.

## Method

| Probe | Cost | What it buys you |
| --- | --- | --- |
| CloudWatch per table AND per GSI | free | `ThrottledRequests`, read/write `ThrottleEvents`, consumed vs provisioned capacity. The table/GSI split is the diagnosis half the time |
| `aws dynamodb describe-table` | one call | GSI status (a backfilling index consumes capacity), billing mode, and whether limits changed |
| CloudWatch Contributor Insights | per-rule cost | The actual hot keys, by name. The only probe that sees inside a partition |
| SDK retry metrics and client logs | app-side | Whether "latency" is really invisible retries on throttles |
| Console capacity graphs | free | Provisioned vs consumed over time; the shape (flat ceiling vs spikes) names the fix |

Two habits:

**Check the GSI before the table.** A write to the table costs capacity on every index. A throttled GSI throttles base-table writes while the table's own metrics look healthy. This misdirects more investigations than any other DynamoDB behaviour.

**Distrust averages.** Adaptive capacity and SDK retries smooth everything at p50. Throttles and hot partitions live at p99; look at maximums and per-minute sums, not averages.

## Where does the symptom point?

```mermaid
flowchart TD
    A([DynamoDB misbehaving]) --> B{Symptom}
    B -->|Throttled requests| T{Consumed vs provisioned}
    T -->|At the ceiling| C[Capacity]
    T -->|Well below it| H[Hot keys]
    B -->|Table fine, writes throttled| G[GSI backpressure]
    B -->|Slow, no throttles| L[Latency]
    B -->|Reads return wrong data| CO[Consistency]
    B -->|Writes rejected| R[Rejected writes]
```

## Capacity

Consumed capacity pinned at provisioned is honest throttling: raise provisioned, enable auto-scaling, or move to on-demand. On-demand is not unlimited: it throttles above roughly twice the previous 30-minute peak, so a sudden 10x spike throttles even with no ceiling configured. Pre-warm by ramping load, or provision for the known spike.

## Hot keys

Throttling while consumed capacity sits well below provisioned means one partition is eating its 3,000 RCU / 1,000 WCU share. Contributor Insights names the key; the access pattern almost always names it first (a tenant ID, a date, a celebrity item).

Adaptive capacity moves headroom toward hot partitions but is neither instant nor unbounded. The durable fix is key design: write sharding, composite keys, or caching the hot item. See [[capacity]].

## GSI backpressure

The signature: base-table writes throttle while base-table metrics look clean. Every GSI must absorb the table's write rate for the attributes it projects; an under-provisioned GSI applies backpressure to the table itself.

Check `WriteThrottleEvents` per index, not per table. A backfilling GSI (just created) is the transient version of the same problem.

## Latency

Single-digit-millisecond claims meet reality in four ways:

- **SDK retries**: a throttle retried three times reports as one slow request. Client metrics or `ThrottledRequests` reveal it.
- **Scans**: a "slow query" that is actually a Scan bills and waits for every item examined. `ReturnedItemCount` vs `ScannedCount` tells you.
- **Large items**: a 300 KB item costs 75 RCU strongly-consistent and travels the wire; latency scales with item size.
- **DAX misses**: a cold or thrashing cache serves DynamoDB latency with DAX expectations.

## Consistency

Not bugs, contracts:

- Default reads are eventually consistent; read-after-write needs `--consistent-read`, which GSIs never offer at any setting.
- A `Query` on a GSI immediately after a write can legitimately miss the item.
- TTL deletes lag up to 48 hours; filter expired items in queries if the deadline matters.
- Transactions are consistent but not isolated from non-transactional readers between their writes.

## Rejected writes

| Error | Meaning | It is telling you |
| --- | --- | --- |
| `ConditionalCheckFailedException` | The condition evaluated false | Working as designed; log the condition, not an error |
| `ItemCollectionSizeLimitExceededException` | An LSI item collection hit 10 GB | A partition key has unbounded growth and an LSI; redesign or drop the LSI |
| `ValidationException` item size | Item above 400 KB | Move the payload to S3, keep the pointer |
| `TransactionCanceledException` | One element failed, all rolled back | Read the cancellation reasons array; only one entry is the culprit |

> [!tip] The senior tell
> "DynamoDB is throttling below our provisioned capacity" is a hot partition, and "the table has spare capacity but writes are throttled" is a GSI.
> Neither is fixed by raising table capacity, which is the first thing everyone does.
