---
icon: search
blurb: Getting from a stopped symptom to a cause worth acting on.
tags: [operations, incident, rca]
lastUpdated: 2026-08-10
published: true
---
# Root cause analysis

What happens after the symptom stops. [`incident-response`](incident-response.md) covers the live event:
people, time, and evidence. This page covers the analysis that turns that event into a change. It is the
step most often skipped, because the pressure has lifted by the time it is due.

The output is a single structured record per investigation, not a discussion.

## Problem definition

Answer four questions before proposing any cause. Vagueness here produces an analysis that cannot be
checked, because there is nothing precise enough to be wrong about.

1. **What deviation occurred?** State the departure from expected behaviour precisely. "The API was slow"
   is not a deviation; "p99 on `GET /users` rose from 40 ms to 9 s" is.
2. **What impact, to which goals?** List each affected goal separately, with the impact to that goal.
   Availability, cost, data integrity, and safety are different goals and rarely move together.
3. **What timeframe and location?** Give the onset time, or a range where onset is uncertain, and name the
   specific component, region, and account.
4. **What frequency?** First occurrence or recurrence. Where it recurs, state the interval or the count.

## Causal analysis

Trace each contributing cause to a mechanism. A cause you cannot describe as a sequence of events is a
label, not a finding.

Two rules do most of the work:

- **Stop at a mechanism, not at a person.** "An engineer skipped the pre-flight check" is where analysis
  begins, not where it ends. Ask why the check was skippable, why nothing failed the change without it,
  and why the omission was invisible until production.
- **Distinguish the trigger from the condition.** The trigger is what happened that day. The condition is
  what made the system vulnerable to it, and it was usually present for months. Remediating only the
  trigger leaves the condition in place for the next trigger to find.

Every remediation item carries an owner and a date. An item with neither is a wish.

## Worked example

> **1. Deviation**
> Between 09:14 and 11:02, all pods in the `payments` namespace failed readiness after an EKS upgrade from
> 1.29 to 1.30. `kubectl` remained responsive throughout.
>
> **2. Impact**
> - **Availability**: payments API returned 503 for 108 minutes. No requests were served.
> - **Data integrity**: none. Writes failed closed, and no partial state was persisted.
> - **Cost**: negligible directly. Roughly 40 engineer-hours across the incident and this analysis.
>
> **3. Timeframe and location**
> Onset 09:14 UTC on the `prod-eu-west-2` cluster, immediately following the control plane upgrade.
> Confined to one cluster and one namespace.
>
> **4. Frequency**
> First occurrence. Two prior minor upgrades on this cluster completed without incident.
>
> **Causal chain**
> The admission webhook for the service mesh declared `admissionregistration.k8s.io/v1beta1`, removed in
> 1.30. The control plane upgrade stopped serving that version, so every pod admission failed, so no pod
> reached readiness.
>
> **Trigger**: the control plane upgrade to 1.30.
> **Condition**: the manifest had used a deprecated API version since 2024, and nothing in the pipeline
> read it. The pre-flight API scan in [`upgrades`](upgrades.md) exists to catch exactly this, and was
> documented but not wired into CI, so running it depended on the operator remembering.
>
> **Remediation**
> - Add `pluto detect-files` to the deployment pipeline and fail the build on any removed API. Owner: A.
>   Patel. Due: 2026-08-24.
> - Upgrade the mesh chart to a version declaring `v1`. Owner: J. Okafor. Due: 2026-08-17.
> - Add a staging cluster upgrade to the release checklist, one minor version ahead of production. Owner:
>   A. Patel. Due: 2026-09-07.

Note what the remediation does not say. It does not say "be more careful during upgrades", because that
leaves the condition untouched and depends on the same memory that failed.

## Where this connects

The pre-flight step in [`upgrades`](upgrades.md) is a control that exists because of an analysis like this
one. The evidence-capture rule in [`incident-response`](incident-response.md) is what makes the causal
chain reconstructable afterwards. Without the logs captured before the rollback, the webhook version would
have been a guess.
