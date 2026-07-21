---
published: true
tags: [reference, design]
lastUpdated: 2026-07-09
verifyBy: 2027-01-09
pinned: true
---
# Numbers to engineer by

Order-of-magnitude figures for back-of-envelope design. Every number here is approximate by intent: the point is knowing that cross-AZ is ~1 ms and cross-region is ~70, not the third significant digit.

## Latency

| Path | Typical |
| --- | --- |
| Same-AZ RTT | 0.1-0.5 ms |
| Cross-AZ RTT | 0.5-2 ms |
| Cross-region RTT (intra-Europe, e.g. London-Frankfurt) | ~15 ms |
| Cross-region RTT (transatlantic) | 70-90 ms |
| Instance store NVMe read | ~100 µs |
| EBS gp3 read | ~1 ms (io2: sub-ms) |
| DynamoDB point read | 2-10 ms (DAX hit: ~500 µs) |
| RDS indexed query | ~1 ms engine time + connection RTT |
| ElastiCache Redis GET | ~300-500 µs |
| S3 GET first byte | 50-100 ms |
| Lambda warm invoke overhead | ~1-10 ms |
| Lambda cold start (small Node/Python) | 100-400 ms (Java/containers: 1-10 s) |
| API Gateway overhead | HTTP API ~5-10 ms, REST ~20-30 ms |
| CloudFront edge hit | 10-30 ms TTFB |
| DNS lookup, uncached | 20-100 ms |
| SQS send or receive | 10-30 ms |
| Kinesis put; consumer lag | 10-30 ms; ~200 ms-1 s polling (enhanced fan-out ~70 ms) |

## Rates and ceilings

| Ceiling | Value |
| --- | --- |
| S3 per prefix | 3,500 writes / 5,500 reads per second |
| DynamoDB per partition | 3,000 RCU / 1,000 WCU |
| Lambda default account concurrency | 1,000 (soft) |
| Lambda payload / duration / memory | 6 MB sync / 15 min / 10 GB |
| Single EBS gp3 volume | up to 16,000 IOPS, 1,000 MB/s |
| Network per vCPU (rough) | ~1-2 Gbit baseline on modern families |
| ENI/IP density | caps pods per node on EKS with the AWS CNI |
| One HTTPS connection to S3 | ~80-100 MB/s; parallelise for more |

## The money numbers

| Thing | Order of magnitude |
| --- | --- |
| Internet egress | ~$0.09/GB (first tiers) |
| Cross-AZ transfer | $0.01/GB each direction, so $0.02 per round trip |
| Cross-region transfer | ~$0.02/GB |
| NAT gateway | ~$0.05/GB processed, plus ~$0.05/hour per AZ |
| CloudWatch Logs ingestion | ~$0.50-0.60/GB, the most expensive byte you will ship |
| CloudWatch custom metric | ~$0.30/metric/month; cardinality multiplies it |
| S3 storage / PUT / GET | ~$0.023/GB-month / ~$5 per million / ~$0.40 per million |
| EBS gp3 | ~$0.08/GB-month |
| EFS standard | ~$0.30/GB-month, ~10x S3 |
| DynamoDB on-demand | ~$0.625/M writes, ~$0.125/M reads (post-2024 cut) |
| Lambda | ~$0.20 per million requests + GB-seconds |
| A vCPU-hour, on-demand rough centre | ~$0.04-0.06 (Graviton at the low end) |

> [!tip] The ratios matter more than the values
> EFS is ~10x S3 per byte stored. A CloudWatch-logged byte costs ~5x more to ingest than an S3 byte costs to store for a year. Cross-AZ chatter between two services costs 2 cents per GB forever. Prices drift; these ratios have been stable for years.
