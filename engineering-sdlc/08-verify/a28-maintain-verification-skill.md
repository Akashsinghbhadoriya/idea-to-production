# A28. Project `maintain-verification` skill

Part of [Step 8: Verify](README.md). Save as `.claude/skills/maintain-verification/SKILL.md` in the project.

````markdown
---
name: maintain-verification
description: Keep the <Project> feature map (docs/verification/feature-map.md) and the verify skill true to the code. Use after any change that adds, removes or changes an action, read route, domain package, migration or test; after a feature's scope or phase changes; and as the last step of the verify skill.
---

# Maintain verification

A stale map sends verification to the wrong place, which is worse than no map. Every change
that alters what a feature's code does updates the map in the same change.

## Steps

1. **Find what changed:** `git diff --name-only origin/main...HEAD` plus `git diff --name-only`.
   Map each changed path to the features whose **Code** or **Tests** cell names it. New paths
   belong to the features in the ticket or commit.
2. **Read the code's actual surface**, not READMEs or memory: list the registered actions
   from the registry and the read routes from the app's OpenAPI.
3. **Update each affected row:**

   | Column | Rule |
   |---|---|
   | State | `built` only when **every** acceptance criterion has code and a test that asserts it; else `partial` (say what is missing in Verify); `not started` = no code |
   | Phase | Copy from the feature doc; never change scope here |
   | Code | Paths that exist, in backticks |
   | Surface | Action names and GET paths exactly as served |
   | Tests | Test files that assert the criteria; built/partial rows must name one |
   | Verify | One sentence: the claim a scenario must drive, including the hardest guarantee (concurrency, scope, immutability) |

   Update the `Last reconciled against <sha> (<date>)` line. If scope itself is wrong, edit
   the feature doc and run `make docs`, not the map.
4. **Keep the verify skill working:** if fixtures, harness helpers or boot changed, update the
   kit, `smoke.sh` and `SKILL.md`, then run `smoke.sh` and the example scenario.
5. **Keep neighbours true:** domain READMEs, the tests README, the root README summary, the catalogues.
6. **Check:** `make docs-check`. It cannot tell whether a state is *honest*; step 3 is your job.

## Report
Rows changed (id, old state → new state) and confirmation that `make docs-check` passed.
````
