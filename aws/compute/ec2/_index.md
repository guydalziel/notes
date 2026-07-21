---
tags: [ec2]
lastUpdated: 2026-07-08
published: true
---
# EC2 (Elastic Compute Cloud)

Cloud-based virtual machines with resizable compute capacity.

## Resources

Resource           | Description
-------------------|---------------------------------------------------------------------------------------------------------------
**AMI**            | Preconfigured OS image, software packages, and launch permissions
**Elastic IP**     | A public IP that stays associated to a resource and survives stop/start
**Instance**       | Virtual machine launched with an **AMI** and accessed via a **key pair**
**Key pair**       | Public/private keys used for secure login; AWS stores only the public key;<br/>must exist in the target region
**Security group** | Virtual firewall controlling instance traffic | stateful; default denies all inbound, allows all outbound

## Concepts

Term               | Description                                                                | Notes
-------------------|----------------------------------------------------------------------------|-----------------------------------------------------------------
**User data**      | Script injected at launch for initial configuration                        | runs once; 16 KB limit; **not encrypted** (do not pass secrets!)
**Metadata**       | Instance data at `http://169.254.169.254/latest/meta-data/`                | link-local; only reachable from the instance
**Private IP**     | Local network address assigned for the lifetime of the instance            | cannot be changed
**Auto Scaling**   | Dynamically adjusts instance count to match demand                         | - **scale-out**: create<br/>- **scale-in**: destroy
**Lifecycle hook** | Pauses scale transitions for custom processing (draining, bootstrap monitoring, etc.)            | each Auto Scaling group can have multiple hooks
**Hypervisor**     | Abstracts physical hardware into a virtual platform for one or more guests | current instance types use Nitro; older generations Xen



## Reference documents

- [EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/)
