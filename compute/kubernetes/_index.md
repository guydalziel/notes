---
icon: boxes
blurb: Cluster internals, symptom-indexed diagnosis, and the EKS cost model.
tags: [index, kubernetes, eks]
lastUpdated: 2026-08-10
published: true
---
# Kubernetes

Cluster internals and the EKS cost model. See [`../choosing`](../choosing.md) for whether Kubernetes is the
right answer at all, and [`../../operations/upgrades`](../../operations/upgrades.md) for the version
upgrade playbook.

| Page | Covers |
|---|---|
| [`troubleshooting`](troubleshooting.md) | Which component to suspect from the pattern of failing pods |
| [`eks-costs`](eks-costs.md) | What a cluster actually costs, and the Fargate premium against bin-packed nodes |

## The diagnostic principle

Pod status is written by a specific component. Every phase, condition, and waiting reason has an author, so
the *pattern* of failure names the suspect before any second command is run.

One pod failing is a workload problem. Every pod on one node failing is a kubelet or runtime problem.
Every pod everywhere failing at once is the control plane. Kubelets on every node cannot fail
simultaneously, but the component they all report to can.
