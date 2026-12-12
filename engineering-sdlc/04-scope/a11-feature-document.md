# A11. Feature document template

Part of [Step 4: Scope with feature documents](README.md). Save as `docs/features/<ID>.md`.

````markdown
---
id: ORD-01
title: Create an order
status: planned          # planned | building | shipped | deprecated
phase: 1                 # one of PHASES in docs_tool.py
priority: P0             # P0..P3
domain: orders
actions: [orders.create]
events: [order.created]
adrs: [10, 12]
depends_on: [ORG-01]
---

# ORD-01 — Create an order

## Context

Why this exists, who needs it, what is deliberately left out of this phase.

## Acceptance criteria

- <Observable, testable statement.>
- <Edge case the implementation must handle: retries, concurrency, dates, scope.>
````

`docs/features/README.md` should explain the frontmatter, the prefixes, and that
`INDEX.md` is generated. `docs_tool.py` skips `README.md` and `INDEX.md`; keep it that way.
