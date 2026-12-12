# Step 6: Build

**Why.** A fresh session per ticket keeps the agent in its smart zone; worktrees let unblocked tickets run in parallel without stepping on each other.

[← Step 5: Plan](../05-plan/README.md) · [Lifecycle overview](../README.md) · Next: [Step 7: Test →](../07-test/README.md)

## One ticket

1. Open a **fresh session**. Run `gh issue view <N> --comments`. Read the feature docs, the
   ADRs it cites and the README of every folder you will touch.
2. Run `/implement #<N>`. It drives `/tdd`: one failing test, then minimal code, then
   refactor, repeated per slice. It runs the typecheck and single test files as it goes,
   and the **full suite** once at the end.
3. Create or update the README of every folder you touched. If a decision changed, write
   a superseding ADR. If an action or event changed, update the catalogue.
4. Run **`verify`** ([Step 8](../08-verify/README.md)), then **`/code-review`**
   ([Step 9](../09-review/README.md)). Commit with an imperative subject ending `(#<N>)`.

## A parallel wave

Several unblocked tickets at once; plan it with [A16](a16-wave-plan.md).

1. **Checkpoint**: commit everything and record the green test count.
2. For each ticket, create a **git worktree** and branch (`parallel/issue-<N>-<slug>`), a
   **separate database** and its own `.env`. No shared migration DB, and no credentials
   in commits.
3. **Migrations** in a wave are *sibling* revisions from the same parent (for example
   `0012_a`, `0012_b`). After merging, add a **merge migration** so there is a single head.
4. Run one agent per worktree, each following the one-ticket steps.
5. Merge each branch back (`Merge #<N>: <title>`). Most conflicts are additive: READMEs,
   registries, shared fixtures. Keep every side, using `/resolving-merge-conflicts`.
6. Run an **integration review across the merged result**. Some bugs only exist in
   combination. Fix each with a regression test.
7. Run the **full suite** on the merged head and record the count and log path. Write the
   wave summary, including what was **not** done (push, PR, issue updates).
8. If the session runs long, `/handoff` ([A17](a17-handoff.md)) and resume in a fresh session.

## Templates in this step

| File | Save as | What it is |
| --- | --- | --- |
| [A16. Parallel wave plan](a16-wave-plan.md) | `.context/wave-<n>.md` | Baseline, one row per ticket (branch, worktree, DB, migration), results |
| [A17. Handoff](a17-handoff.md) | `.context/` | Done, verification, next step and traps, so a fresh session can continue |

## Skills used

`/implement`, `/tdd`, `/resolving-merge-conflicts`, `/handoff`. See the
[skill reference](../README.md#skill-reference).
