---
tags: [ec2, core]
lastUpdated: 2026-08-10
published: true
order: 1
---
# Core

Lifecycle semantics that decide what survives an instance transition. The stop-versus-terminate
distinction is the one most often got wrong, because the two look similar in the console and differ in
what they destroy.

## Stopping versus terminating

| Action | EBS volume | Can restart? | Private IP | Public IP | Elastic IP |
| --- | --- | --- | --- | --- | --- |
| Stop | Remains attached | Yes | Retained | Released | Retained |
| Terminate | Deleted if `DeleteOnTermination=true` | No | Released | Released | Retained |

- EBS-backed instances can be stopped. Instance store-backed instances cannot, and can only be terminated.
- Stopping preserves the private IP, but the public IP is released unless an Elastic IP is attached.
- An Elastic IP survives both transitions, and bills while it is allocated but unattached.
