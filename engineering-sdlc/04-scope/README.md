# Step 4: Scope with feature documents

**Why.** Scope written by hand drifts. Scope with structured frontmatter can be generated and checked.

[← Step 3: Design the architecture](../03-design-architecture/README.md) · [Lifecycle overview](../README.md) · Next: [Step 5: Plan →](../05-plan/README.md)

## Steps

1. **Write one file per feature** in `docs/features/<PREFIX-NN>.md` ([A11](a11-feature-document.md)).
   Use one prefix per area (`AUTH`, `ORG`, `PAY` and so on). The frontmatter is the source of
   truth: `id, title, status, phase, priority, domain, actions, events, adrs, depends_on`.
   The body holds **Context** and **Acceptance criteria**.
2. **Assign every feature a phase.** Example phases: `1` (first release), a hardening gate
   before real users, and `future`. Write the exit criterion of each phase as an ADR. For
   example: "phase 1 is demoable on seeded fixtures; no real user data before the gate".
3. Run **`make docs`**. It generates `docs/features/INDEX.md` and `docs/releases/phase-*.md`.
   Never hand-edit a file with the generated banner.
4. Run **`make docs-check`**. Its most valuable check is that **nothing depends on
   something that ships later**. Doing scope selection by hand gets this wrong.
5. To change scope later, edit the frontmatter, then run `make docs` and `make docs-check`.

**Done when** `make docs-check` passes and the phase-1 release document reads correctly.

## Templates in this step

| File | Save as | What it is |
| --- | --- | --- |
| [A11. Feature document](a11-feature-document.md) | `docs/features/<ID>.md` | Frontmatter (the source of truth) plus Context and Acceptance criteria |
| [A21. `docs_tool.py`](../00-setup/a21-docs-tool.md) | `scripts/docs_tool.py` | Set up in Step 0; `make docs` and `make docs-check` run it |
