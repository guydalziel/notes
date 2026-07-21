# Capacity

## Capacity calculation

### Units

- **Read Capacity Unit**

| Operation | Cost |
| --- | --- |
| Strongly consistent | 1 RCU per 4 KB |
| Eventually consistent (default) | ½ RCU per 4 KB |
| Transactional | 2 RCU per 4 KB |

- **Write Capacity Unit**

| Operation | Cost |
| --- | --- |
| Standard write | 1 WCU per 1 KB |
| Transactional write | 2 WCU per 1 KB |

### Examples

- Read a 9 KB item strongly consistent: `ceil(9/4)` = **3 RCU** (eventual: 1.5)
- Write a 3.2 KB item: `ceil(3.2/1)` = **4 WCU**
- 10 strongly-consistent reads/s of 6 KB items: `10 × ceil(6/4)` = **20 RCU**


## Capacity modes

| Dimension                | Provisioned                                                                                                                          | On-Demand                                                             |
| :----------------------- | ------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- |
| **Capacity declaration** | Fixed RCU / WCU ceiling per table / GSI                                                                                                  | None                                                                  |
| **Billing basis**        | Per RCU-hour / WCU-hour of the *ceiling*, independent of consumption                                                                 | Per request consumed (RRU / WRU)                                      |
| **Unit definition**      | 1 RCU = 1 strong 4 KB read/s (or 2 eventual)<br/>1 WCU = 1× 1 KB write/s                                                                | Same 4 KB read / 1 KB write unit sizing                               |
| **Scaling**              | Static, or Application Auto Scaling (target-tracking, default 70%, CloudWatch-driven)<br/>- **scale-up**: 1–2 min<br/>- **scale-down**: rate-limited | Internal, no control loop<br/>absorbs bursts to ~2× prior peak instantly |
| **Throttling**           | `ProvisionedThroughputExceededException` past ceiling (+ short burst bucket)                                                      | None under normal patterns                                            |
| **Per-request cost**     | Lower (baseline)                                                                                                                     | ~3–4× provisioned at realistic utilization (post Nov-2024 50% cut)    |
| **Risk owner**           | Customer: under-provision → throttling, over-provision → idle spend                                                                       | AWS: priced in as the premium                                         |
| **Discounts**      | Reserved capacity, Database Savings Plans                                                                                            | Database Savings Plans |

Decide mode based on **traffic shape**, not absolute volume:

> [!NOTE] AWS guidance (post-Nov 2024)
> Use on-demand for most workloads. Provisioned wins on cost **only** when traffic is genuinely forecastable and utilization stays high.

- **New · spiky · unpredicable · peak-to-average > ~4x**: on-demand
- **Low-variance · predictable · high sustained utilization**: provisioned (add auto scaling for slow drift; reserved capacity / DSP for a steady baseline)

## Failure modes

 If your request rate multiplied by per-request cost exceeds the provisioned RCU or WCU per second (and you have exhausted burst credit and any adaptive capacity), DynamoDB rejects the excess requests with ProvisionedThroughputExceededException. The AWS SDKs retry these with exponential backoff by default, so the observable symptom is elevated latency first, then surfaced throttling errors if retries are also exhausted. This is why capacity planning uses average item size and peak request rate, not just average request rate.

## Notes

- Capacity mode is switchable up to twice per 24 h
- Table class and GSIs bill independently
