# Step 10: Release

**Why.** One release path, used by humans and CI alike, means the deploy you rehearse is the deploy you run, and rollback never touches the database.

[← Step 9: Review](../09-review/README.md) · [Lifecycle overview](../README.md) · Next: [Step 11: Operate and maintain →](../11-operate-maintain/README.md)

## Steps

1. **PR** ([A19](a19-pr-description.md)): run `gh pr create --base main`. The description is a
   summary plus a **test plan with checkboxes**. Don't add an AI-attribution footer.
2. **Migrations are expand/contract**, especially with no staging environment:
   1. **Expand**: add nullable columns or new tables; readers tolerate both shapes.
   2. Deploy a **compatible reader checkpoint**.
   3. Enable the new writes.
   4. **Contract** in a later release.

   Never run migrations on container startup.
3. **One release script** ([A25](a25-release-script.md)), called by `make release` and by CI. It runs:
   1. build;
   2. push;
   3. migrate over the direct DB connection;
   4. deploy a **tagged revision with no traffic**;
   5. promote.

   It stops at the first failed step, reads config from env vars only, validates them
   before doing anything and never logs a secret.
4. If the service scales to zero, warm it before a demo (`make warm`).
5. **Rollback** shifts traffic to an earlier revision (`make rollback REVISION=...`). It
   never touches the database.

## Templates in this step

| File | Save as | What it is |
| --- | --- | --- |
| [A19. PR description](a19-pr-description.md) | PR body | Summary plus a checkbox test plan |
| [A25. `release.sh`](a25-release-script.md) | `scripts/release.sh` | build → push → migrate → deploy with no traffic → promote; plus rollback |
