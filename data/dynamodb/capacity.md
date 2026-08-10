---
tags: [dynamodb, capacity, costs]
lastUpdated: 2026-08-10
published: true
order: 2
---
# Capacity

DynamoDB has no query planner to tune, so capacity arithmetic replaces it. Item size and request rate
decide both throughput and cost, and both are rounded up before billing. Getting the rounding wrong is the
most common reason a table costs several times its estimate.

## Capacity units

Reads and writes are billed in different unit sizes, and the read unit depends on the consistency model.

### Read capacity units

| Operation | Cost |
| --- | --- |
| Strongly consistent | 1 RCU per 4 KB |
| Eventually consistent (default) | ½ RCU per 4 KB |
| Transactional | 2 RCU per 4 KB |

### Write capacity units

| Operation | Cost |
| --- | --- |
| Standard write | 1 WCU per 1 KB |
| Transactional write | 2 WCU per 1 KB |

### Worked examples

Every calculation rounds the item size up to the next whole unit before applying the multiplier.

- A 9 KB strongly consistent read costs `ceil(9/4)` = **3 RCU**, or **1.5 RCU** eventually consistent.
- A 3.2 KB write costs `ceil(3.2/1)` = **4 WCU**.
- Ten strongly consistent reads per second of 6 KB items cost `10 × ceil(6/4)` = **20 RCU**.

The rounding is why a 1.1 KB item costs twice a 1.0 KB item to write. Item size audits pay for themselves
on any table with a large row count.

## Capacity modes

| Dimension | Provisioned | On-demand |
| :--- | :--- | :--- |
| **Capacity declaration** | Fixed RCU and WCU ceiling per table and GSI | None |
| **Billing basis** | Per RCU-hour and WCU-hour of the *ceiling*, independent of consumption | Per request consumed (RRU and WRU) |
| **Unit definition** | 1 RCU = 1 strong 4 KB read/s, or 2 eventual. 1 WCU = 1 × 1 KB write/s | Same 4 KB read and 1 KB write unit sizing |
| **Scaling** | Static, or Application Auto Scaling: target-tracking, default 70%, CloudWatch-driven. Scale-up takes 1-2 min; scale-down is rate-limited | Internal, with no control loop. Absorbs bursts to roughly 2 × prior peak instantly |
| **Throttling** | `ProvisionedThroughputExceededException` past the ceiling, after the burst bucket drains | None under normal patterns |
| **Per-request cost** | Lower, and the baseline for comparison | Roughly 3-4 × provisioned at realistic utilization, after the November 2024 50% cut |
| **Risk owner** | Customer. Under-provision throttles; over-provision bills for idle ceiling | AWS, priced in as the premium |
| **Discounts** | Reserved capacity, Database Savings Plans | Database Savings Plans |

Decide the mode on traffic *shape*, not absolute volume.

> [!NOTE] AWS guidance (post-November 2024)
> Use on-demand for most workloads. Provisioned wins on cost **only** where traffic is genuinely
> forecastable and utilization stays high.

Two cases cover almost everything:

- **New, spiky, or unpredictable traffic, with peak-to-average above roughly 4:1.** Use on-demand.
- **Low-variance, predictable traffic at high sustained utilization.** Use provisioned. Add auto scaling
  for slow drift, and reserved capacity or a Database Savings Plan for a steady baseline.

## Failure modes

Your request rate multiplied by per-request cost can exceed the provisioned RCU or WCU per second. Once
burst credit and adaptive capacity are also exhausted, DynamoDB rejects the excess with
`ProvisionedThroughputExceededException`. The AWS SDKs retry these with exponential backoff by default.

The observable symptom is therefore elevated latency first, then surfaced throttling errors once retries
are exhausted too. This is why capacity planning uses average item size and peak request rate, not just
average request rate.

## Notes

- Capacity mode is switchable up to twice per 24 hours.
- Table class and GSIs bill independently of the base table.
- Every GSI multiplies write cost, because a write to the base table writes to each projecting index.
