# A16. Parallel wave plan template

Part of [Step 6: Build](README.md). Save as `.context/wave-<n>.md` (gitignored).

````markdown
# Parallel wave <n>

Baseline checkpoint: `<sha>` on `<branch>` (<count> tests green).

| Ticket | Branch | Worktree | Database | Migration |
|---|---|---|---|---|
| #<a> <title> | parallel/issue-<a>-<slug> | .context/parallel/issue-<a> | <app>_parallel_<a> | 00NN_<a> |
| #<b> <title> | parallel/issue-<b>-<slug> | .context/parallel/issue-<b> | <app>_parallel_<b> | 00NN_<b> |

Rules: each worktree has its own `.env` with rewritten DB URLs; no shared migration DB; no
credentials in commits; sibling migrations merged by 00NN+1.

Not requested: push, PR, issue state changes, production operations.

## Results
- #<a>: `<sha>`, merged as `<sha>`.
- Integration fixes: <what broke only in combination, and the regression test that proves the fix>.
- Final: **<count> passed** (log: `.context/<log>`); lint/types/docs pass; single migration head.
````
