---
icon: box
blurb: Object storage: concepts, limits, and the constraints that shape a design.
tags: [s3, storage]
lastUpdated: 2026-08-10
published: true
---
# S3

Object storage with 11 nines of durability and no capacity to provision. The trade is semantic: objects
are replaced whole, not opened and seeked. Where the access pattern is "open, seek, append", this is the
wrong tier. See [`../choosing-storage`](../choosing-storage.md) for that decision.

## Core concepts

| Term | Meaning |
| --- | --- |
| **Bucket** | Naming and policy boundary. Globally unique name, region-scoped storage |
| **Object** | Immutable blob plus metadata. Replaced, never edited in place |
| **Key** | Full path within the bucket. There are no real directories, only prefixes |
| **Prefix** | The leading portion of a key. The unit that request-rate limits apply to |
| **Storage class** | Price and retrieval-latency tier, set per object |
| **Versioning** | Retains superseded objects and delete markers. Once enabled, it can only be suspended, never disabled |
| **Object Lock** | Write-once retention, requires versioning. Compliance mode resists even the root user |

## Limits to memorise

| Limit | Value |
| --- | --- |
| Maximum object size | 5 TB |
| Maximum single `PUT` | 5 GB, so use multipart above roughly 100 MB |
| Request rate per prefix | 3,500 write and 5,500 read per second |
| Bucket name length | 3-63 characters, DNS-compatible |
| Minimum billable duration | 30 days for infrequent-access classes, 90 for Glacier Flexible, 180 for Deep Archive |
| Consistency | Strong read-after-write for all operations |

## Constraints

- **Prefix rate limits are per prefix, not per bucket.** Throughput scales by spreading keys across
  prefixes, so a sequential key scheme concentrates load on one.
- **Small objects are billed on requests and overhead, not bytes.** The economics invert below roughly
  128 KB. See [`../../foundations/cost-cliffs`](../../foundations/cost-cliffs.md).
- **Storage class transitions cost per object.** Archiving many small objects can cost more than leaving
  them in Standard.
- **Versioning has no off switch.** Suspending it stops new versions but retains existing ones, and those
  keep billing until a lifecycle rule expires them.
- **A bucket policy is one of six permission layers.** Most of them can only deny. See
  [`troubleshooting`](troubleshooting.md).

## Related pages

- [`troubleshooting`](troubleshooting.md) covers access denials, missing objects, and presigned URLs.
- [`../choosing-storage`](../choosing-storage.md) covers S3 against EBS, EFS, and instance store.

## CLI reference

```bash
aws s3 ls s3://my-bucket --recursive --human-readable
aws s3 cp ./dist s3://my-bucket/ --recursive
aws s3 presign s3://my-bucket/key --expires-in 3600
```
