---
icon: server
blurb: Instance resources, lifecycle concepts, and the details that catch people out.
tags: [ec2, compute]
lastUpdated: 2026-08-10
published: true
---
# EC2 (Elastic Compute Cloud)

Cloud-based virtual machines with resizable compute capacity. See
[`../choosing`](../choosing.md) for whether raw instances are the right unit of compute at all.

## Resources

| Resource | Description | Notes |
| --- | --- | --- |
| **AMI** | Preconfigured OS image, software packages, and launch permissions | Region-scoped; copy it to launch the same image elsewhere |
| **Elastic IP** | A public IP that stays associated to a resource and survives stop/start | Billed while allocated and unattached |
| **Instance** | Virtual machine launched with an **AMI** and accessed via a **key pair** | Instance type decides CPU, memory, and network ceiling |
| **Key pair** | Public/private keys used for secure login; AWS stores only the public key | Must exist in the target region |
| **Security group** | Virtual firewall controlling instance traffic | Stateful; default denies all inbound and allows all outbound |

## Concepts

| Term | Description | Notes |
| --- | --- | --- |
| **User data** | Script injected at launch for initial configuration | Runs once; 16 KB limit; **not encrypted**, so never pass secrets |
| **Metadata** | Instance data at `http://169.254.169.254/latest/meta-data/` | Link-local; reachable only from the instance |
| **Private IP** | Local network address assigned for the lifetime of the instance | Cannot be changed |
| **Auto Scaling** | Dynamically adjusts instance count to match demand | Scale-out creates instances; scale-in destroys them |
| **Lifecycle hook** | Pauses scale transitions for custom processing, such as draining or bootstrap monitoring | Each Auto Scaling group can hold multiple hooks |
| **Hypervisor** | Abstracts physical hardware into a virtual platform for one or more guests | Current instance types use Nitro; older generations use Xen |

## Related pages

- [`core`](core.md) covers stop-versus-terminate semantics and what survives each.
- [`cli-reference`](cli-reference.md) covers the commands used most often in diagnosis.
- [`troubleshooting`](troubleshooting.md) covers connectivity and launch failures by symptom.

## Reference documents

- [EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/) is the authoritative source for
  instance types, limits, and lifecycle behaviour.
