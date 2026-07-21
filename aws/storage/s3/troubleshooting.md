---
tags: [troubleshooting]
lastUpdated: 2026-07-09
published: true
---
# Troubleshooting

S3 error codes are precise; the diagnosis is usually reading the code correctly instead of assuming what it means. The one that lies deliberately is the 403.

## Method

| Probe | Cost | What it buys you |
| --- | --- | --- |
| The error code itself | free | `AccessDenied`, `NoSuchKey`, `SlowDown`, `SignatureDoesNotMatch` each point at a different layer. Read it before anything else |
| `aws s3api head-object` | one call | Whether the object exists, plus storage class, encryption key, and version in one response |
| `list-object-versions` on the key prefix | one call | Delete markers and older versions: the answer to most "the object vanished" reports |
| `aws iam simulate-principal-policy` | free | Whether IAM would allow the call, without making the call |
| CloudTrail data events / server access logs | if enabled | Who actually got denied, on what, with which key. Enable before the incident, not after |
| Request ID pair from the error | free | What AWS support needs; capture it at error time |

One habit: **walk the permission stack in order, and remember most layers can only deny.** IAM policy, bucket policy, Block Public Access, VPC endpoint policy, SCP, object ownership. An allow in one layer does not survive a deny in any other; investigations that fixate on the bucket policy miss the other five.

## Where does the symptom point?

```mermaid
flowchart TD
    A([S3 misbehaving]) --> B{Error code}
    B -->|AccessDenied| AD[Access denied]
    B -->|NoSuchKey| M[Missing objects]
    B -->|SlowDown 503| T[Throughput]
    B -->|Signature or expiry errors| P[Presigned URLs]
    B -->|KMS errors| K[Encryption]
    B -->|No error, wrong behaviour| L[Lifecycle and replication]
```

## Access denied

The famous behaviour first: **S3 returns 403 for a missing object when the caller lacks `s3:ListBucket`**, because revealing that the key does not exist would leak listing information. Chasing a permissions problem that is actually a typo in the key is the classic hour lost. `head-object` with admin credentials splits it in one call.

Then the stack, in deny-precedence order:

1. **SCP** (org level): invisible in the account; check with an org admin if everything else passes.
2. **IAM policy** of the caller: `simulate-principal-policy` answers without side effects.
3. **Bucket policy**: explicit denies with conditions (`aws:SourceVpce`, TLS version, IP) bite callers who match the condition without realising.
4. **Block Public Access**: silently overrides any policy that would grant public or cross-account-via-ACL access.
5. **VPC endpoint policy**: requests through a VPCe are also evaluated against the endpoint's policy; the same call works from a laptop and fails from the VPC.
6. **Object ownership** (legacy cross-account): objects written by another account with ACLs disabled behave; with ACLs enabled the bucket owner may not read their own bucket's contents.

## Missing objects

S3 has been strongly consistent since 2020: a successful write is immediately readable, and stale reads are not a real cause. What actually happens:

- **Versioned bucket with a delete marker**: the object "disappears" but every version is intact. `list-object-versions` shows the marker; deleting the marker restores the object.
- **Lifecycle transition or expiry** fired: check the rules and the object's storage class via `head-object`.
- **Wrong key**: prefix and key are one string; a missing or doubled `/` is invisible in most log output.

## Throughput

`503 SlowDown` means a **per-prefix** request-rate limit: roughly 3,500 writes and 5,500 reads per second per prefix. Keys sharing a prefix share the budget.

- Sustained load on a new prefix throttles until S3 partitions it; back off and the limit rises on its own.
- Spread hot workloads across prefixes (hash prefix, tenant sharding); key design is the fix, exactly as with DynamoDB partitions.
- Single-stream slowness is not SlowDown: one connection is bandwidth-bound. Parallelise with ranged GETs or multipart; the CLI and SDKs do this when configured (`max_concurrent_requests`).

## Presigned URLs

A presigned URL is the *signer's* credentials frozen at signing time. Every failure mode follows:

- **Expires early**: the URL cannot outlive the signing credentials. STS/role credentials cap the real lifetime regardless of the requested expiry; only long-lived IAM user keys honour the 7-day maximum.
- **Works for you, 403 for them**: the signer lacked permission for that key, or a deny-layer (VPCe condition, IP condition) matches the *requester's* network, evaluated at use time.
- **`SignatureDoesNotMatch`**: the URL was modified (proxies re-encoding query strings) or the client's clock skews beyond tolerance.

## Encryption

KMS failures arrive dressed as S3 403s. If the object is SSE-KMS encrypted, `GetObject` needs `kms:Decrypt` on the key alongside `s3:GetObject` on the object, and the key policy must allow the caller too. `head-object` shows which key encrypted the object; the deny is in CloudTrail under KMS, not S3. Cross-account access fails on the key policy more often than the bucket policy.

## Lifecycle and replication

No errors, just expectations:

- **Lifecycle rules run once a day**, and expiry is rounded to midnight UTC of the *next* day; a rule created now shows effects tomorrow.
- **Replication is forward-only**: objects existing before the rule need Batch Replication. Delete markers replicate only if enabled; deletes of versions never replicate.
- **Replication needs versioning** on both sides and skips objects the role cannot decrypt.

> [!tip] The senior tell
> A 403 on an object you are sure exists, for a caller you are sure has `GetObject`, is one of three things: missing `ListBucket` on a missing key, a KMS deny, or a conditioned deny in a layer you have not read yet. All three are resolved by reading, none by retrying.
