---
published: true
tags: [operations, design]
lastUpdated: 2026-07-09
---
# Upgrade playbooks

Steady state is easy; seniors get judged on changes. The common method, then the per-service playbooks.

## Method

- **Rollback is designed before the upgrade starts.** If the answer to "how do we go back" is "restore a backup", the plan is not finished. Know which steps are irreversible (control-plane upgrades, engine major versions) and gate them hardest.
- **Order by blast radius.** Upgrade the thing whose failure is most contained first. Leave the shared, stateful, or irreversible pieces until the reversible ones have proven the change.
- **Read the deprecations before the release notes.** What stops working matters more than what is new. Every playbook below has a "what breaks" checklist for this reason.
- **Staging parity is a real thing or it is nothing.** A staging cluster without the same addons, extensions, and traffic shape validates only your luck.

## EKS

Kubernetes upgrades are an ordering problem: control plane, then nodes, then addons, one minor version at a time, and the control plane ==cannot be downgraded==.

1. **Pre-flight**: scan for removed APIs before touching anything, with `kubent` or `pluto`. A manifest using a removed API fails after the upgrade, not before. Check the addon compatibility matrix (VPC CNI, CoreDNS, kube-proxy) against the target version.
2. **Control plane** to N+1. Existing nodes keep working (kubelet supports skew of two minors behind).
3. **Nodes**: new node group on the new version, cordon and drain the old one, delete it. Surge settings on managed groups do this in place; blue/green node groups make rollback a relabel.
4. **Addons** last, to the versions the matrix names.
5. PodDisruptionBudgets decide whether draining is graceful or a fight; audit them before step 3, not during.

**What breaks**: removed APIs in manifests and Helm charts, webhook certificates pinned to old CAs, and operators pinned to old CRD versions. Anything assuming node names or IPs survive breaks too.

## RDS

Minor versions are a maintenance-window failover: with Multi-AZ the standby upgrades first and the window is one failover's downtime. The client-side DNS caching caveat from the troubleshooting page applies.

Major versions get a **Blue/Green deployment**:

1. Create the green environment (managed replica on the target version, kept in sync).
2. Test against green directly: extensions, parameter groups, and plan regressions on the top queries. Major versions get NEW parameter group families, so your tuned values do not follow automatically.
3. Switchover: sub-minute, connections cut and DNS flips. Guardrails block switchover if replication is lagging.
4. The blue environment lingers as the rollback until you delete it: keep it through one business cycle.

**What breaks**: deprecated extensions and their versions, changed defaults in the new parameter family, and plan changes on the optimizer boundary. Drivers too old for the new engine's auth or TLS defaults break too.

## DynamoDB

No versions to upgrade; change management is **schema evolution on a live table**:

- **Additive attributes** are free: writers add them, readers tolerate their absence. This covers most change.
- **New access pattern**: add a GSI. The backfill consumes write capacity and can throttle the base table while it runs, which is the backpressure mechanism from the troubleshooting page. On provisioned tables, raise GSI capacity for the backfill window.
- **Re-keying**, meaning a change to the partition or sort key, is a new table. Dual-write from the application while backfilling history (export to S3, transform, import), then cut reads over, then stop the old writes. The export/import path avoids consuming table capacity.
- **TTL, streams, and table class changes** are online toggles; capacity mode switches are limited to once per 24 hours.

**What breaks**: consumers assuming attribute presence, scans that now see both old- and new-shape items mid-migration, and any window where dual-writes are not idempotent.

> [!tip] The senior tell
> Every playbook above ends with a rollback that is a routing change (relabel node groups, keep blue, cut reads back), not a restore. If your upgrade plan's rollback involves a backup, the plan is a gamble with a receipt.
