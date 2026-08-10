---
icon: layers
blurb: Isolation boundaries, cost mechanisms, and the magnitudes to design against.
tags: [index, design]
lastUpdated: 2026-08-10
published: true
---
# Foundations

The decisions and magnitudes that apply before any service is chosen. Everything in `compute/` and `data/`
assumes the vocabulary set here.

| Page | Covers |
|---|---|
| [`failure-domains`](failure-domains.md) | What an AZ, a region, and an account each bound, and why static stability follows |
| [`multi-account`](multi-account.md) | The account as the only real isolation boundary, and the organization shape that exploits it |
| [`numbers`](numbers.md) | Latencies, limits, and costs worth holding in memory |
| [`cost-cliffs`](cost-cliffs.md) | Charges that scale with something you did not think you were buying |

## How these fit together

`failure-domains` establishes that infrastructure failure is bounded by AZ and region, while everything
humans and credentials do is bounded by the account. `multi-account` is the practical application of that
second half.

`numbers` and `cost-cliffs` are the quantitative pair. The first gives magnitudes for sizing, the second
gives the mechanisms that turn a reasonable design into an unreasonable bill. Both are order-of-magnitude
and both need re-checking against current pricing before anyone quotes them.
