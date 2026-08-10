---
published: true
tags: [design]
lastUpdated: 2026-07-09
order: 1
---
# Choosing a compute service

The decision is about workload shape and team shape, not features. Branch names link to their sections.

```mermaid
flowchart TD
    A([Workload]) --> B{Runs on request or event, under 15 min?}
    B -->|Yes, spiky or low volume| L[Lambda]
    B -->|No, long-running| C{Containerised?}
    C -->|No: OS control, licensing, GPUs| E[EC2]
    C -->|Yes| D{Need the Kubernetes API?}
    D -->|Yes: ecosystem, portability, team knows it| K[EKS]
    D -->|No| F{Who runs the nodes?}
    F -->|Nobody: pay the premium| FG[Fargate]
    F -->|We do: cheaper at steady scale| EC[ECS on EC2]
```

## Lambda

**Choose when** invocations are event-shaped, spiky, or low-volume; execution fits 15 minutes, 10 GB, and statelessness; scale-to-zero matters.

**Avoid when** traffic is steady and high, since per-ms billing crosses container cost around sustained utilization. Also avoid it where latency budgets cannot absorb cold starts, or execution needs daemons, GPUs, or shared state.

**The trap**: a monolith invoked per-request is not event-shaped; it is a container bill paid at Lambda prices.

## Fargate

**Choose when** the workload is containers, nobody should own AMIs and node patching, and the pod count swings. Per-pod microVM isolation is a bonus for multi-tenant suspicion.

**Avoid when** the workload is steady and bin-packable, or needs DaemonSets, privileged pods, or GPUs. The EKS costs note works the comparison through: roughly a 25-70% premium.

## ECS on EC2

**Choose when** you want containers with node-level control and price, without the Kubernetes operational surface. Deep AWS integration (ALB, IAM per task) with a fraction of EKS's concepts. The right default for AWS-only teams.

**Avoid when** you need the Kubernetes ecosystem (operators, Helm charts, portability) or already run k8s elsewhere; a second orchestrator is a tax.

## EKS

**Choose when** the Kubernetes API is the requirement: existing charts and operators, multi-cloud posture, platform teams building on k8s primitives, or hiring that assumes it.

**Avoid when** the team cannot staff node and cluster operations. $73/month is the smallest cost of a cluster; the real price is the upgrade treadmill and the CNI/addon matrix. Fargate profiles soften but do not remove it.

## EC2

**Choose when** the workload is the machine: custom kernels and AMIs, GPU fleets, licensed software, or stateful legacy. It also wins where you extract the last percent of cost via Spot and Savings Plans at scale.

**Avoid when** you are hand-rolling what a scheduler does. Given a fleet of similar instances behind a load balancer running one app each, an orchestrator will run it denser and redeploy it faster.

> [!tip] The tiebreak
> When two options both fit, choose the one whose failure modes your team can debug at 3am. Capability gaps show up in planning; operability gaps show up in incidents.
