---
published: true
tags: [operations, design]
lastUpdated: 2026-07-09
---
# Upgrade playbooks

Keeping things stable is easy; changing things is the hard part.

## Method

- **Rollback is designed before the upgrade starts**
If the answer to "how do we go back" is "restore a backup", the plan is not finished. ==Know which steps are irreversible== (control-plane upgrades, engine major versions) and gate them hardest.
- **Order by blast radius**
Upgrade the thing whose failure is most contained first; leave the shared, stateful, or irreversible pieces until the reversible ones have proven the change.
- **Read the deprecations before the release notes**
What stops working matters more than what is new. Every playbook below has a "what breaks" checklist for this reason.
- **Staging parity is a real thing or it is nothing**
A staging cluster without the same addons, extensions, and traffic shape validates only your luck.

## EKS

Kubernetes upgrades are an ordering problem:

1. control plane
2. nodes
3. addons

One minor version at a time, and the control plane **cannot be downgraded**.

1. **Pre-flight**
Scan for removed APIs before touching anything (`kubent` or `pluto`); a manifest using a removed API fails after the upgrade, not before.
Check the addon compatibility matrix (VPC CNI, CoreDNS, kube-proxy) against the target version.
2. **Control plane**
Update to N+1. Existing nodes keep working (kubelet supports skew of two minors behind).
3. **Nodes**
new node group on the new version, cordon and drain the old one, delete it. Surge settings on managed groups do this in place; blue/green node groups make rollback a relabel.
4. **Addons**
Update last, to the versions the matrix names.
5. PodDisruptionBudgets
decide whether draining is graceful or a fight; audit them before step 3, not during.

**What breaks**: removed APIs in manifests and Helm charts, webhook certificates pinned to old CAs, operators pinned to old CRD versions, and anything that assumed node names or IPs survive.

## RDS

Minor versions are a maintenance-window failover: with Multi-AZ the standby upgrades first and the window is one failover's downtime. The client-side DNS caching caveat from the troubleshooting page applies.

Major versions get a **Blue/Green deployment**:

1. Create the green environment (managed replica on the target version, kept in sync).
2. Test against green directly: extensions, parameter groups (major versions get NEW parameter group families; your tuned values do not follow automatically), plan regressions on the top queries.
3. Switchover: sub-minute, connections cut and DNS flips. Guardrails block switchover if replication is lagging.
4. The blue environment lingers as the rollback until you delete it: keep it through one business cycle.

**What breaks**: deprecated extensions and their versions, changed defaults in the new parameter family, plan changes on the optimizer boundary, and drivers too old for the new engine's auth or TLS defaults.

## DynamoDB

No versions to upgrade; change management is **schema evolution on a live table**:

- **Additive attributes** are free: writers add them, readers tolerate their absence. This covers most change.
- **New access pattern**: add a GSI. The backfill consumes write capacity and can throttle the base table while it runs (the backpressure mechanism from the troubleshooting page); on provisioned tables, raise GSI capacity for the backfill window.
- **Re-keying** (changing the partition/sort key) is a new table: dual-write from the application while backfilling history (export to S3, transform, import), then cut reads over, then stop the old writes. The export/import path avoids consuming table capacity.
- **TTL, streams, and table class changes** are online toggles; capacity mode switches are limited to once per 24 hours.

**What breaks**: consumers assuming attribute presence, scans that now see both old- and new-shape items mid-migration, and any window where dual-writes are not idempotent.

> [!tip] The senior tell
> Every playbook above ends with a rollback that is a routing change (relabel node groups, keep blue, cut reads back), not a restore. If your upgrade plan's rollback involves a backup, the plan is a gamble with a receipt.












anthoedunst ahoesnuthaosenutidh ,slcrg.pylr'c,.0p98gc '3[0485[0299349[]30]9r9213[43.80990000000099c019283495897287354f82776f4539987g120338c9`[102 [l`1'[
  =-SA
  |S_oa;-tan\,O.ESUJHBANSCTOEUHDBIKNVTW MKOIXFVHNL;IOSDHJXCV;OIKZJHXC;OIVJH;LIOZSHYDFVGLIKASUHWEOIRFUYHES,K IORDUFHLIKOQAWUHEDOI9UJQWP09EDRIQPEWIKDP-QOIWESPAJKSDFCOLJHNZXDCLKJMNNXC,.VN,MCVNN,MXCNV,KMXN CV,MXN CVNV,MB CMVNB ZNXBVCXM,\N ,.M ><|zM/>z
  ]  ]]]

  SANTOHEUSNTHAOSETUHTSNOHUEDIKLRC,GH.PRCYGRC.,4PGYRG.PRYG.RCPGYIRC.PY 89YRIGFD.PY CGYI FD .CGPFDYIR9C,.GHPLRC',L.ECRTL'0RC,T.EL'RCT,L.ERCLT'2,L.PECRC.PFGYUCRG.PFDYIU.PI