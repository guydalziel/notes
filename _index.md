---
icon: book
blurb: Working notes on designing, running, and debugging systems on AWS and Kubernetes.
tags: [index]
lastUpdated: 2026-08-10
published: true
pinned: true
---
# Notes

Working notes on designing, running, and debugging systems. Arranged by where a subject sits in a system
rather than by which vendor sells it. A question about state lands in `data/`, whether the answer turns
out to be DynamoDB, RDS, or S3.

## Layout

| Area | Question it answers |
|---|---|
| [`foundations/`](foundations/_index.md) | What bounds a failure, what a thing costs, and what magnitudes to design against. Applies regardless of which service you pick |
| [`compute/`](compute/_index.md) | What runs the code, and how to choose and debug it |
| [`data/`](data/_index.md) | Where state lives, which store fits which access pattern, and how each one fails |
| [`operations/`](operations/_index.md) | Changing, measuring, and recovering a running system |
| [`testing/`](testing/_index.md) | A sandbox for diagram syntax. Not reference material |

## Reading order

Foundations first. `failure-domains` and `numbers` set the vocabulary the rest of the notes assume, and
`cost-cliffs` explains bills that otherwise look like mistakes.

The `choosing` pages in `compute/` and `data/` are decision notes: they narrow a field to one option and
say what the option costs. The service pages behind them carry limits, constraints, and trade-offs. The
`troubleshooting` pages are symptom-indexed and assume you already know which component you are looking at.

## Conventions

- Every page states its own scope in the first paragraph.
- Numbers are order-of-magnitude unless a source is named. Treat them as sizing aids, not quotes.
- `==Highlighted==` text marks the detail that is most often got wrong.
- A `> [!tip]` block at the end of a page is the judgement that separates knowing the material from using it.
