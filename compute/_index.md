---
icon: cpu
blurb: What runs the code: choosing between compute services, and debugging them.
tags: [index, compute]
lastUpdated: 2026-08-10
published: true
---
# Compute

What runs the code. Start with [`choosing`](choosing.md) to narrow the field, then the service pages for
limits and failure modes.

| Page | Covers |
|---|---|
| [`choosing`](choosing.md) | Lambda, Fargate, ECS on EC2, EKS, and EC2: when each fits and when it does not |
| [`ec2/`](ec2/_index.md) | Instance resources and concepts, lifecycle semantics, CLI reference, and diagnosis |
| [`kubernetes/`](kubernetes/_index.md) | Cluster internals, the EKS cost model, and symptom-indexed diagnosis |

## The decision that matters most

The choice is rarely about capability. Every option here can serve an HTTP request. The choice is about
which operational surface the team can carry: node patching, cluster upgrades, cold starts, or per-request
billing.

`choosing` frames each option as a pair of "choose when" and "avoid when" conditions. The failure mode is
almost always the same. A team adopts something for a property that turns out not to matter, then pays
for the properties that do.
