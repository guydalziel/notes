---
icon: wrench
blurb: Changing, measuring, and recovering a running system.
tags: [index, operations]
lastUpdated: 2026-08-10
published: true
---
# Operations

Running a system that already exists. The service pages in `compute/` and `data/` diagnose a component;
these pages cover the work that surrounds that diagnosis.

| Page | Covers |
|---|---|
| [`upgrades`](upgrades.md) | The common method, then per-service playbooks for EKS, RDS, and DynamoDB |
| [`performance-analysis`](performance-analysis.md) | The 60-second triage checklist, the USE method, and the standard metrics that mislead |
| [`incident-response`](incident-response.md) | Roles, evidence, and mitigation ordered by reversibility |
| [`root-cause-analysis`](root-cause-analysis.md) | Getting from a stopped symptom to a cause worth acting on |

## How these relate

The four pages form a sequence around a running system, though only one of them is planned in advance.

`upgrades` is the deliberate change. `performance-analysis` is the measurement that tells you whether the
system is healthy. It is the same checklist whether or not anyone has declared a problem.
`incident-response` takes over when the answer is no, and covers people, time, and evidence rather than
diagnosis. `root-cause-analysis` is what happens after the symptom stops, and it is the step most often
skipped because the pressure has lifted.

The connective rule across all four: capture evidence before you mitigate. Restarts, failovers, and
rollbacks destroy the state that would have explained the failure, and the explanation is usually worth
more than the minutes saved.
