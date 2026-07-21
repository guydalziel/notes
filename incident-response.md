---
published: true
tags: [operations, methodology]
lastUpdated: 2026-07-09
pinned: true
---
# Incident response

The per-service troubleshooting guides cover *diagnosis*: which component, from which symptom. This page is the *response* layer around them: what to do with people, time, and evidence while the diagnosis happens.

## The first fifteen minutes

1. **Declare early.** The cost of declaring an incident that fizzles is a message; the cost of a late declaration is chaos plus lost evidence. Severity can be downgraded; time cannot be recovered.
2. **Assign two roles minimum**: one person drives the technical work, one owns communication and the clock. The same person doing both does neither.
3. **Capture evidence before mitigating, when safe.** The same rule as the troubleshooting pages, at incident scale: screenshots, log snapshots, `describe` outputs, a copy of the failing state. Most mitigations (restarts, failovers, rollbacks) destroy it.
4. **Write the timeline as it happens.** One line per observation and action, timestamped, in the incident channel. Memory is a casualty of adrenaline; the post-incident review is only as good as this log.

## Mitigation, ordered by reversibility

Reach for the most reversible lever that plausibly works:

| Lever | Reversibility | Note |
| --- | --- | --- |
| Rollback the last change | High | The prior version already proved itself in production; the diff is the prime suspect anyway |
| Feature flag off | High | Cheapest when it exists; an argument for flags on risky paths |
| Scale out / shed load | High | Buys time without changing behaviour; rate-limit before you fall over |
| Restart / recycle | Medium | Clears state and destroys evidence; capture first |
| Failover | Medium | Exercises a path that may not have been exercised lately; watch the DNS caveats |
| Fix forward | Low | A new change, written under pressure, reviewed by adrenaline. Last resort, not first instinct |

**Rollback beats diagnosis during impact.** Understanding why can wait; users cannot. The diagnosis continues on the preserved evidence after service is restored.

## Two hypotheses, always

Single-hypothesis debugging under pressure is how teams spend an hour on the wrong layer. Keep two live candidate causes and spend probes on whichever discriminates between them fastest, exactly as the troubleshooting pages' decision trees do. When someone says "it must be X", the useful reply is "what would we see if it were instead Y?"

## Communication

- A cadence beats brilliance: an update every 20-30 minutes even if it is "no change, still investigating X". Silence generates escalations that consume the driver.
- State impact in user terms, not component terms ("checkout failing for ~10% of sessions", not "pod restarts in payments-v2").
- Handoffs are explicit: incoming driver reads the timeline, outgoing driver states the two live hypotheses and the next planned probe.

## Afterwards

- **Blameless is a method, not a mood**: the question is what made the mistake easy, survivable, or invisible, never who made it.
- The review reconstructs from the timeline and the captured evidence; if either is thin, that is finding number one.
- Every action item is either "makes this failure impossible", "makes it visible sooner", or "makes response faster". Anything else is scope creep wearing safety's clothes.

> [!tip] The senior tell
> Mature responders are boring: declare, roles, evidence, rollback, communicate on cadence. The heroics happen in the post-incident work, where the failure gets designed out rather than remembered.
