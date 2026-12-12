# Step 5: Plan with a spec and tracer-bullet tickets

**Why.** A spec says how the features get delivered; thin, ordered tickets let an agent build one slice at a time.

[← Step 4: Scope](../04-scope/README.md) · [Lifecycle overview](../README.md) · Next: [Step 6: Build →](../06-build/README.md)

## Steps

1. **`/to-spec`** turns the thread into **one spec issue** ([A14](a14-spec-issue.md)): Problem
   Statement, Solution, User Stories, Implementation Decisions, Testing Decisions, Out of
   Scope. It cites feature IDs and ADRs; it does not restate them.
2. **`/to-tickets`** splits the spec into tickets ([A15](a15-ticket.md)). Each one:
   - is a thin vertical slice;
   - names its parent spec and the feature IDs it covers;
   - has checkbox acceptance criteria, **always including the README criterion**;
   - has `Blocked by` edges, as native GitHub dependencies or sub-issues where available.
3. **Ticket order:**
   - **Ticket 1 is the walking skeleton.** The app boots, the real DB runs, DB roles are
     set up, health and readiness endpoints answer, the test harness drives the real app,
     and config comes from env vars.
   - **Ticket 2 is the first tracer bullet through the core mechanism.** For example, the
     dispatcher proven by one real action.
   - Then the domain slices, ordered by dependency.
   - **Human tickets** (`ready-for-human`) cover external approvals, cloud provisioning,
     runbooks and the first production deploy.
4. **Start long-lead external work now.** Third-party verification, app-store or
   messaging-template approvals and legal review take weeks.
5. Run *incoming* issues through `/triage`. Use `/wayfinder` only when the whole effort is
   too foggy to spec.
6. Optional: keep the tickets as data in a script that creates them with `gh issue create`,
   so they can be regenerated.

**Done when** every phase-1 feature is covered by a ticket and the dependency graph has no cycles.

**Context hygiene.** Grill, spec and ticket in one unbroken window. If it is getting full,
`/handoff` and continue fresh. Use `/compact` only at the break between phases, never in
the middle of one.

## Templates in this step

| File | What it is |
| --- | --- |
| [A14. Spec issue](a14-spec-issue.md) | One GitHub issue: problem, solution, user stories, implementation and testing decisions, out of scope |
| [A15. Ticket](a15-ticket.md) | One vertical slice with checkbox criteria and `Blocked by` edges; includes the walking-skeleton criteria |
