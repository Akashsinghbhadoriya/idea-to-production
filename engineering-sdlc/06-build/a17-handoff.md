# A17. Handoff template (`/handoff` output)

Part of [Step 6: Build](README.md). Save in `.context/` so a fresh session can continue the work.

````markdown
# Handoff — <date>

Branch `<branch>`, HEAD `<sha>`. Nothing pushed / PR #<n> open.

## Done
- <what was built, with commit shas>

## Verification
- `make test`: <count> passed · `make check`: pass · `make docs-check`: pass · migrations: single head

## In progress / next
- <exact next step, file paths, commands>

## Watch out for
- <traps, decisions not to revisit, files not to reapply>
````
