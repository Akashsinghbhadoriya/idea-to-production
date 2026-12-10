# Scarcity

A real limit can affect a decision. Unlike a deadline, scarcity is about quantity, such as stock or workshop seats. Show the limit only when it affects what the user can do.

## How to Add It

1. Tie quantities to a reliable source and scope. For example, show “3 seats available for Tuesday at 2 p.m.” near that specific session, not as a global warning.
2. Handle unknown, replenished, and sold-out states. If the count goes stale, hide it; if a slot sells out before confirmation, show what's changed and offer the next available option.

## Copy-Ready Prompt

```text
Design an availability indicator for [item or session] using [inventory or capacity source]. Specify when to show an exact count and when to omit it. Draft copy for available, low, sold-out, stale, and replenished states. Include the case where availability changes during checkout. Do not show artificial stock limits or vague urgency.
```

## Check Before Shipping

- Is each count scoped to the relevant item, variant, date, or location?
- Does the interface recover honestly when stock changes between viewing and confirming?
