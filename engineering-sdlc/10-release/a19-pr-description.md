# A19. PR description template

Part of [Step 10: Release](README.md). Paste into `gh pr create --base main`.

````markdown
## Summary

- **<Change>.** <What and why, one or two sentences.>
- **<Change>.** <...>

Closes #<n>. Covers <FEATURE-IDs>.

## Test plan

- [x] `make check` passes
- [x] `make test`: <count> passed
- [x] `make docs-check` passes
- [x] `verify`: smoke PASSED; scenarios <IDs> PASSED (transcripts in `.context/verify/`)
- [ ] <manual step for the reviewer, if any>
````
