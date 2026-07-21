---
published: true
tags: [design, resilience]
lastUpdated: 2026-07-09
---
# Failure domains

Designing for failure starts with knowing what fails together. Three questions per dependency: what is its unit of isolation, which plane does my request path touch, and what does it silently drag in.

## Units of isolation

| Scope | Lives there | Fails together |
| --- | --- | --- |
| **AZ** | EC2 instances, EBS volumes, subnets, NAT gateways, single-AZ RDS | An AZ event takes the volume WITH the instance; EBS cannot follow you across AZs, snapshots can |
| **Region** | S3 buckets, DynamoDB tables, EKS clusters, IAM's data plane replicas | Regional services survive AZ loss by construction; region loss needs a second region and a plan you have rehearsed |
| **Global** | IAM, Route 53, CloudFront, Organizations | One namespace worldwide; their *control planes* are concentrated (largely us-east-1), their data planes are distributed |
| **Account** | IAM principals and policies, service quotas, API throttles, KMS key policies, billing | The administrative domain, orthogonal to geography: a leaked credential, exhausted quota, or runaway automation is account-wide in every region at once. The wall between workloads is an account, not a VPC ([[multi-account]]) |

The first three rows bound infrastructure failure; the account row bounds everything humans and credentials do. Multi-AZ buys you nothing against a deleted table or a compromised role.

The AZ row is the one that bites: an ASG spreads instances across AZs, but a NAT gateway is per-AZ (an AZ event severs egress for survivors routed through it), and an EBS-backed stateful service in one AZ is a single point of failure wearing a redundancy costume.

## Control plane vs data plane

The distinction that predicts behaviour during incidents: the **data plane** keeps doing what it was doing; the **control plane** changes what is configured.

- Running instances run, S3 serves, DynamoDB answers, existing IAM credentials validate: data planes are engineered for **static stability**.
- What fails during a control-plane event: launching instances, IAM *changes*, Route 53 *record updates*, ASG scale-out, Lambda creating new execution environments.

Design consequence: a system that must survive a control-plane event cannot depend on reacting (scaling out, failing over via API calls, rotating credentials). It must already be big enough, already be multi-AZ, and already hold valid credentials. That is static stability: ==survival must not require the API==.

## Hidden couplings

The dependencies that turn one failure into a different service's outage:

- **KMS is in the data path** of everything encrypted with it: an encrypted EBS volume cannot mount, an encrypted S3 object cannot be read, and RDS with encrypted storage cannot start without a KMS decrypt. KMS scoping decisions are availability decisions.
- **STS and identity**: workloads that assume roles depend on STS to *renew*; long incidents outlast tokens. Use regional STS endpoints, not the global one.
- **Image registries at scale-out**: node replacement pulls from ECR; an ECR or NAT problem converts "one node died" into "the fleet cannot heal". Cache images or pre-bake AMIs for the critical path.
- **DNS TTLs**: every failover story routes through DNS eventually, and every client that caches (JVMs, connection pools, sidecars) extends your RTO past the infrastructure's.
- **The deployment pipeline** is a dependency of recovery: if fixing production requires CI that runs in the broken region, the region owns your MTTR.

## Design moves

- **Static stability** for tier-1 paths: pre-scaled, pre-authorised, multi-AZ by default, no API calls required to survive.
- **Cell-based isolation** where scale allows: many small independent stacks with customers pinned to cells, so blast radius is a fraction, not a percentage.
- **Dependency audits by walking the request path**: every arrow crosses a domain boundary or it does not; the ones that do are the design.
- **Game days against the couplings above**, not against "an instance dies": kill KMS access in staging and watch what actually falls over.

> [!tip] The senior tell
> Ask "what happens if we cannot call any AWS API for four hours?" A design that answers "nothing, we coast" is statically stable. A design that answers with a runbook full of API calls has mistaken automation for resilience.
