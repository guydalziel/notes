---
tags: [costs]
lastUpdated: 2026-07-08
verifyBy: 2026-10-09
order: 2
published: true
---
# Costs

## Management

AWS charges **$0.10 per hour per EKS cluster** (<mark style="background: #FFF3A3A6;">$72 per month per cluster</mark>) to manage the control plane.

This is charged regardless of whether the cluster is actively running workloads or not.

## Compute resources

Costs vary based on the chosen compute model:

1. **EC2-based worked nodes**
  - EC2 hourly cost based on the instance type, region, and pricing model (On-Demand, Reserved, or Spot).
  - **Amazon EBS** volumes are charged per volume.

2. **Fargate (Serverless)**
  - No EC2 instances required. Pricing based on requested vCPU and memory for the running pods.
  - **$0.04048 per vCPU per hour** and **$0.004445 per GB per hour** (us-east-1; varies by region).
  - Suitable for workloads with unpredictable scaling needs.

## Storage

- **Amazon EFS** (optional for persistent shared storage) follows EFS pricing.
- **Amazon S3** (for object storage) is charged per GB stored.

## Networking

- **Same AZ**: Data transfer between worker nodes in the same Availability Zone is free.
- **Inter-AZ**: Data transfer between Availability Zones (cross-zone) incurs a charge of $0.01 per GB.
- Internet egress traffic is billed based on AWS standard data transfer pricing.

## Add-ons and Features

- **AWS Outposts for EKS**: (if running on-prem) incurs additional hardware costs.
- **EKS Anywhere**: (self-managed Kubernetes on-prem) has a separate licensing fee.
- **EKS Add-ons**: e.g., AWS App Mesh, AWS CloudWatch Logs, AWS PrivateLink, Karpenter, etc., may have associated charges.
