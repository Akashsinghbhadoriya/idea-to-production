# Step 9: Review

**Why.** Two independent reviewers catch different failures: one checks the code against the repo's rules, the other against what was asked for.

[← Step 8: Verify](../08-verify/README.md) · [Lifecycle overview](../README.md) · Next: [Step 10: Release →](../10-release/README.md)

## Steps

1. Choose a **fixed point**: the commit before the ticket or wave began.
2. Run `/code-review <fixed-point>`. Two independent read-only sub-agents review the diff:
   - **Standards**: CLAUDE.md, READMEs, ADRs and conventions, reported as hard violations
     versus judgment calls;
   - **Spec**: against the ticket and the feature acceptance criteria, reporting missing
     requirements, scope creep and wrong implementations.
3. Fix each finding **with a regression test**. Capture it red before the fix and green after.
4. Re-review the fix commits. Write a review note ([A18](a18-review-note.md)) recording: fixed
   point, reviewed head, findings resolved and open, and the worst remaining issue.
5. Run `/security-review` for anything touching auth, PII, payments or the network.
   `/simplify` is an optional quality pass.

## Templates in this step

| File | Save as | What it is |
| --- | --- | --- |
| [A18. Review note](a18-review-note.md) | `.context/review-<n>.md` | Fixed point, reviewed head, Standards and Spec findings, worst remaining issue |
