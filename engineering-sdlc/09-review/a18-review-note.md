# A18. Review note template

Part of [Step 9: Review](README.md). Save as `.context/review-<n>.md` (gitignored).

````markdown
# Review — <ticket(s)>

Fixed point: `<sha>`. Reviewed head: `<sha>`. Diff: `git diff <sha>...HEAD`.

## Standards
<Findings, hard violations vs judgment calls; how each was resolved, with commit.>
Totals: <n> resolved; <n> hard violations and <n> judgment findings remaining.

## Spec
<Missing requirements / scope creep / incorrect implementations; resolution and the regression
test that went red before and green after.>
Totals: <n> resolved; <n> open. Worst remaining issue: <none | ...>.
````
