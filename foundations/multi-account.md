---
published: true
tags: [design, governance, security]
lastUpdated: 2026-07-09
---
# Multi-account design

The account is AWS's only real isolation boundary. It is a ==unit of failure isolation== the same way an AZ is. AZs and regions bound infrastructure failure ([[failure-domains]]); the account bounds everything else. IAM, service quotas, billing, and blast radius all stop at the account edge. Everything inside one account shares fate; a compromised role, a runaway Lambda, or an exhausted quota is an account-wide event, in every region at once. Multi-account design is deciding where those walls go before you need them.

## Why accounts, not VPCs or IAM

| Boundary | Isolates | Does not isolate |
| --- | --- | --- |
| **VPC** | Network reachability | IAM, quotas, billing, KMS, S3, anything with a global endpoint |
| **IAM policies** | API actions, in theory | Misconfiguration; one `*` in one policy and the wall is gone |
| **Account** | Everything by default | Only what you explicitly share (RAM, resource policies, assumed roles) |

IAM inside an account is deny-by-configuration: every policy has to be right. Cross-account is deny-by-default: access exists only where someone built a bridge. Auditing bridges beats auditing every wall.

## The organization skeleton

Organizations gives you the tree; the shape below is the one Control Tower builds and the one worth defending. Hexagons are SCP attach points: a policy attached to an OU caps every account beneath it, which is the entire trick.

```mermaid
flowchart TD
    ROOT(["Org root"]) --> MGMT["Management account<br/>Control Tower lives here<br/>SCPs do not apply here"]
    ROOT --> SEC[["Security OU"]]
    ROOT --> WL[["Workloads OU"]]
    ROOT --> SBX[["Sandbox OU"]]
    ROOT --> SUS[["Suspended OU"]]
    SEC --> LOG(["log-archive"])
    SEC --> AUD(["audit"])
    WL --> PROD[["Prod OU"]]
    WL --> NP[["Non-prod OU"]]
    PROD --> P1(["payments-prod"])
    NP --> N1(["payments-dev"])
    SBX --> S1(["alice-sandbox"])
    SCP1{{"deny org-leave, root use,<br/>trail tampering"}} -. attached .- ROOT
    SCP2{{"deny unused regions"}} -. attached .- WL
    SCP3{{"deny everything"}} -. attached .- SUS
```

The shape, account by account:

- **Management account**: owns the org, consolidated billing, and SCPs. ==Nothing runs here==. No workloads, no IAM users, no S3 buckets someone "just needed". SCPs do not apply to the management account, so anything in it is ungoverned by definition. Root user secured with hardware MFA, root email on a group alias you control, and both tested: the recovery path is part of the design.
- **Security OU**: the log archive and audit accounts (below). Created first, changed never.
- **Workloads OU**, split **prod / non-prod**: SCPs differ by environment (non-prod can be region-restricted and instance-type-capped harder than prod), so they need separate OUs, not tags.
- **Sandbox OU**: developer experiment accounts with a budget cap and an aggressive SCP. Cheap accounts you can delete beat pet accounts you must clean.
- **Suspended OU**: an SCP denying everything; the holding pen for accounts being decommissioned or contained during an incident. Moving an account here is your fastest org-level kill switch.

SCPs are guardrails, not grants: they never give access, they cap the maximum any identity in the subtree can have. The load-bearing ones:

- Deny leaving the organization.
- Deny root user actions.
- Deny CloudTrail, Config, and GuardDuty tampering.
- Deny regions you do not operate in.
- Deny disabling EBS default encryption.

Everything else is refinement.

A request must clear every SCP on the path from root to its account, *and* be granted by IAM. The OU tree is why one policy can cap a hundred accounts:

```mermaid
flowchart LR
    REQ(["API call by an identity<br/>in payments-prod"]) --> G1{"Inside every SCP on the path?<br/>root, Workloads OU, Prod OU"}
    G1 -->|"no"| D1(["Deny: no IAM policy<br/>can override an SCP"])
    G1 -->|"yes"| G2{"Granted by the<br/>identity's IAM policy?"}
    G2 -->|"no"| D2(["Deny"])
    G2 -->|"yes"| OK(["Allow"])
```

## Control Tower

Control Tower is opinionated assembly of the parts you would otherwise wire yourself. That's Organizations, the security accounts, org-wide CloudTrail and Config, IAM Identity Center, and a paved road for new accounts. It is configured once, in the management account, in your home region; from there it acts on the whole tree:

```mermaid
flowchart LR
    subgraph MGMT["Management account"]
        CT["Control Tower"]
        IDC["IAM Identity Center"]
    end
    subgraph GOV["Every governed account"]
        BASE["baseline roles, Config,<br/>org trail wiring"]
    end
    subgraph SECOU["Security OU"]
        LOGA["log-archive:<br/>org trail bucket, Object Lock"]
        AUDA["audit: GuardDuty and<br/>Security Hub delegated admin"]
    end
    CT -->|"Account Factory vends"| GOV
    IDC -->|"permission-set roles"| GOV
    GOV -->|"CloudTrail, Config, flow logs"| LOGA
    GOV -->|"findings"| AUDA
    AUDA -.->|"read-only and IR roles"| GOV
```

- **Landing zone**: the initial build of the OU skeleton and security accounts. Take the defaults unless you can defend the deviation in writing.
- **Controls**: *preventive* (SCPs: violations cannot happen), *detective* (Config rules: violations are flagged), *proactive* (CloudFormation hooks: violations fail at deploy). Preventive for the non-negotiables, detective for the things teams need room to fix.
- **Account Factory**: new accounts arrive with baseline networking, logging, and Identity Center wiring already done. Account Factory for Terraform (AFT) makes account creation a pull request, which is what you actually want: accounts as reviewable, diffable infrastructure.
- **Drift detection**: Control Tower notices when someone edits its managed resources out-of-band. Treat drift alerts as incidents, not noise; the first ignored one sets the norm.

The alternative is rolling your own with Organizations + Terraform. Legitimate at large scale with a platform team; at small scale it is undifferentiated heavy lifting that drifts.

## IAM Identity Center

One place humans authenticate; zero IAM users anywhere.

- Federate to your existing IdP (Entra ID, Okta) via SAML/SCIM. Identity Center is then the AWS-side projection of groups you already govern: joiners, movers, and leavers propagate from HR, not from a ticket queue.
- **Permission sets** are the unit of access: a named bundle (ViewOnly, PowerUser, NetworkAdmin) assigned as *group × account*. Under the hood each becomes an IAM role stamped into every assigned account. Credentials are short-lived via `aws sso login`: nothing to rotate, nothing to leak from a laptop.
- Design permission sets around **job function, not team**: a dozen well-named sets beat a hundred bespoke ones. The break-glass set (admin, all accounts, alarmed on use) is designed up front, because it will be created during an incident otherwise, badly.
- Workloads never use Identity Center: machines get IAM roles (instance profiles, IRSA / Pod Identity, execution roles) and cross-account trust policies. Humans federate; machines assume.

## The foundational accounts

| Account | Owns | The rule |
| --- | --- | --- |
| **Log archive** | Org CloudTrail bucket, Config history, centralized flow logs | Write-many, read-almost-none. S3 Object Lock in compliance mode; not even admins rewrite history. Access to this account is itself a logged, alarming event |
| **Audit / security tooling** | Delegated admin for GuardDuty, Security Hub, Detective, Config aggregator; cross-account read-only + response roles into every account | Security sees everything, hosts nothing. The IR team operates *from* here *into* compromised accounts, so containment tooling lives outside the blast radius it manages |
| **Network** | Transit Gateway, centralized egress (NAT + inspection), Route 53 Resolver rules, Direct Connect / VPN, IPAM | Owns connectivity, shares it via RAM. Workload teams get subnets, not the ability to peer ad hoc |

The pattern in all three: ==separate the thing from the ability to tamper with the thing==. Logs an attacker cannot delete, detection an attacker cannot disable, network policy a workload team cannot bypass, because they live behind a different account's IAM.

The network account earns its keep at the second VPC. Hub-and-spoke through TGW, with shared subnets via RAM, solves three things once: IP allocation (IPAM, no overlapping CIDRs), egress inspection, and hybrid connectivity. A workload account also cannot open a path the network team never sees.

## Blast radius arithmetic

What the account bounds, failure by failure. None of these respect AZs or regions; the account is the only wall they stop at.

- **Credential compromise**: stops at the account edge plus whatever roles that account can assume. Trust policies are the map of lateral movement; audit them like the attack paths they are.
- **Quota exhaustion**: per account per region. One team's load test cannot starve another team's scale-out if they do not share an account.
- **Cost**: an account is a natural budget with a hard identity. Tags decorate; accounts attribute.
- **Deletion / corruption**: `rm -rf` on prod requires prod credentials, which non-prod pipelines simply do not hold. The wall does what code review hopes to.

## Design moves

- **Accounts are cattle**: creation automated (Account Factory / AFT), baseline applied by pipeline, decommissioning rehearsed. If a new account takes a week of tickets, teams will pile into old ones and the boundaries rot.
- **One workload, one environment, one account** as the default grain. Merge only with a reason (tightly coupled services sharing a lifecycle), split only along ownership lines.
- **Break the glass on purpose**. Rehearse root recovery on the management account, the incident role into a workload account, and an account move into the Suspended OU. Cold paths fail when hot.
- **CloudTrail is org-managed or it is optional**: an account-local trail is disabled by whoever compromises the account. The org trail into the log archive, protected by SCP, is not.

> [!tip] The senior tell
> Ask "what happens when a prod account's admin credentials leak?" A mature answer is bounded: one workload's blast radius, org trail intact in the log account, GuardDuty findings in the audit account the attacker cannot reach, containment by SCP or OU move from the management account. If the answer starts with "well, everything is in one account, but the IAM policies are pretty tight", the design is one policy typo from total.
