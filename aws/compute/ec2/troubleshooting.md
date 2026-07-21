---
tags: [troubleshooting]
lastUpdated: 2026-07-08
order: 3
published: true
---
# Troubleshooting


## Method

Rank probes by information per unit of cost, and spend the cheap ones first. One read-only API call usually eliminates half the search space before you touch anything.

| Probe | Cost | What it buys you |
| --- | --- | --- |
| `aws ec2 describe-instances` | one read-only call | State, state transition reason, status checks, attached IPs. Bisects most launch failures on its own |
| Console screenshot + `get-console-output` | free, needs no network path to the instance | Whether the OS booted and what it printed on the way |
| CloudWatch metrics | free tier | Is the box alive and working: CPU, network in/out, `CPUCreditBalance` |
| VPC Reachability Analyzer | one analysis run | The entire network path verdict (SG, NACL, route table) in one shot, instead of auditing each by hand |
| SSM Session Manager / serial console | interactive, no SSH required | Inspection from inside when SSH is the thing that is broken |
| Stop/start, rescue volume, rebuild | disruptive | Fixes, not diagnosis. Last, never first |

Three habits that separate diagnosis from thrashing:

**For anything that used to work, ask what changed before checking anything**
A deploy, a reboot, a scale event, an expired credential. The diff is almost always shorter than the checklist.

**Observe before you touch**
A reboot destroys the failure state. Capture the console screenshot and system log first; they are free and you cannot get them back afterwards.

**Bisect with a baseline**
Can you reach any other instance in the same subnet? One probe splits instance-level from environment-level causes.
