# A9. ADR template

Part of [Step 3: Design the architecture](README.md). Save as `docs/adr/0000-template.md`.

````markdown
# ADR-NNNN — <short decision in the imperative>

- **Status**: Proposed | Accepted | Superseded
- **Date**: YYYY-MM-DD
- **Deciders**: <roles>
- **Supersedes**: —
- **Superseded by**: —

## Context

What forced a decision. The constraints that were real, not the ones we imagined.

## Decision

What we are doing, in the present tense and specific enough to verify.

## Consequences

**Positive** — what this buys us.

**Negative** — what it costs us, stated plainly. An ADR with no negatives is marketing.

**Neutral** — follow-on work this creates.

## Alternatives considered

**<Option>** — rejected because …

## Notes

How this decision could be revisited, and what would have to change first.

---

An accepted ADR is immutable. To change a decision, write a new ADR and set this one's
status to `Superseded` with a link. Never edit the decision text in place — the record of
what we believed, and when, is the point.
````

Starter ADR list for a typical product: runtime and framework; repo split and doc
ownership; frontend shape; identity provider; who authenticates; tenancy model; permission
model; action-first mutations through one dispatcher; domain events now and an outbox
later; audit from day one; feature flags and kill switches; local environment; database
hosting; connection pooling; release script; hosting and scaling; rate limiting; error
reporting and scrubbing; analytics scope; consent and privacy; generated feature docs; the
phase-1 definition and gate; region.
