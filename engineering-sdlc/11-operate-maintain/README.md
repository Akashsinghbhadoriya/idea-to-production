# Step 11: Operate and maintain

**Why.** Shipping is the start of the code's life, not the end. Every fix gets a regression test, and the docs stay as true as the code.

[← Step 10: Release](../10-release/README.md) · [Lifecycle overview](../README.md) · Back to: [Step 0: Set up](../00-setup/README.md)

## What to do

| Situation | What to do |
|---|---|
| Hard bug, flaky test, regression | `/diagnosing-bugs`: a command that goes red first, then a fix plus a regression test |
| Incident | Triage, communicate, write a blameless postmortem, add a regression test |
| Spare time | `/improve-codebase-architecture`, then take one candidate into `/grill-with-docs` |
| Docs drift | `make docs-check`; update READMEs in the same change; refresh parents with `/hay` ([S4](../00-setup/s4-hay-skill.md)) |
| Scope change | Edit feature frontmatter, then `make docs`; write an ADR if a decision changed |

New work re-enters the lifecycle at [Step 1: Discover](../01-discover/README.md) for a new
product question, or at [Step 4: Scope](../04-scope/README.md) for a new feature.
