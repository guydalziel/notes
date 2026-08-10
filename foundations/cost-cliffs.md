---
published: true
tags: [costs, design]
lastUpdated: 2026-07-09
verifyBy: 2027-01-09
---
# Cost cliffs

Where AWS bills surprise people: each entry is a mechanism that charges for something you did not think you were buying, plus the defence. Rates are order-of-magnitude; see [[numbers]].

## NAT gateway

**Mechanism.** ~$0.05 per GB *processed*, both directions, on top of ~$0.05/hour per AZ. Private subnets pulling container images, OS updates, or S3 data through a NAT pay per byte for traffic that could be free.

**Defence.** Gateway endpoints for S3 and DynamoDB are free and bypass the NAT entirely. Interface endpoints for ECR and friends cost hourly, but beat per-GB at volume. Check `BytesOutToDestination` before assuming the NAT bill is irreducible.

## Cross-AZ chatter

**Mechanism.** $0.01/GB each direction between AZs. Two chatty services in different AZs, a Kafka cluster replicating, or a database replica pair all pay it continuously. It hides inside "EC2-Other" in Cost Explorer.

**Defence.** Zone-aware routing (topology hints in Kubernetes, AZ affinity in clients), and accept that Multi-AZ redundancy has a bandwidth bill. Do not "fix" it by going single-AZ; fix the chatter.

## CloudWatch Logs ingestion

**Mechanism.** ~$0.50-0.60 per GB *ingested*, before storage. A debug-level logger on a busy service ships money. One misbehaving pod logging stack traces in a loop can out-cost the node it runs on.

**Defence.** Log levels enforced in production, sampling on high-volume paths, and direct-to-S3 (Firehose) for firehose-shaped data at ~1/10 the ingest price. Alert on `IncomingBytes` per log group.

## S3 at small-object scale

**Mechanism.** Requests and lifecycle transitions bill per object. A million tiny files cost ~$5 to PUT and ~$10 per million lifecycle transitions to Glacier. Glacier then bills a 90-day or 180-day minimum per object, plus 32-40 KB of index overhead each. Archiving millions of 1 KB objects can cost more than leaving them in Standard.

**Defence.** Aggregate before storing, as tar or Parquet. Use lifecycle policies with size filters, so tiny objects never transition. Reserve Intelligent-Tiering for objects over 128 KB; smaller ones pay the monitoring fee for nothing.

## DynamoDB rounding

**Mechanism.** Writes bill per 1 KB, reads per 4 KB, rounded up; every GSI multiplies writes. Covered in depth in [[capacity]].

**Defence.** Item size audits, GSI restraint, and honest math before choosing it for event-shaped data.

## Unattached and forgotten

**Mechanism.** Elastic IPs not attached to a running instance, unattached EBS volumes, aged snapshots, and idle load balancers all bill hourly forever. Individually small, collectively the classic "why is our bill growing 3% a month".

**Defence.** A weekly query for unattached resources; tag-and-terminate policies. This is the one category where automation pays for itself immediately.

## Managed per-item pricing

**Mechanism.** Config charges per recorded change, GuardDuty per analysed event, CloudTrail per delivered event beyond the free copy, custom metrics per metric-month. Enabling "all the security services" on a busy account has a real price tag that scales with activity, not with value.

**Defence.** Scope recorders and trails deliberately; watch metric cardinality (a label with 1,000 values is 1,000 metrics).

## Data transfer out, in aggregate

**Mechanism.** Egress is ~$0.09/GB and every architecture diagram arrow that crosses the AWS boundary pays it: API responses, S3 downloads, video, backups to another cloud.

**Defence.** Put CloudFront in front of anything bulky, for cheaper egress and caching. Treat compression as a first-class requirement. For genuinely large egress, run the calculator before the architecture is fixed.

> [!tip] The senior habit
> Cost Explorer grouped by usage type, monthly, with "EC2-Other" expanded. The cliffs above hide in exactly the line items nobody reads.
