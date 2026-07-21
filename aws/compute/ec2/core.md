---
tags: [core]
lastUpdated: 2026-07-08
order: 1
published: true
---
# Core

## Stopping vs Terminating

Action    | EBS volume                            | Can restart? | Private IP | Public IP | Elastic IP
----------|---------------------------------------|--------------|------------|-----------|------------
Stop      | Remains attached                      | Yes          | Retained   | Released  | Retained
Terminate | Deleted (if DeleteOnTermination=true) | No           | Released   | Released  | Retained

- EBS-backed instances can be stopped; instance store-backed instances cannot be stopped, only terminated.
- Stopping preserves the private IP, but the public IP is released unless an Elastic IP is attached.
