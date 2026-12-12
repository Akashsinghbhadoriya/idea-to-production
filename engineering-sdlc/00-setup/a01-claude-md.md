# A1. `CLAUDE.md` template

Part of [Step 0: Set up the repo](README.md). Save as `CLAUDE.md` at the repo root.

````markdown
# <Project> — <backend|frontend>

Start with [README.md](README.md). Decisions live in [docs/adr](docs/adr); scope lives in
[docs/features](docs/features) and the generated release documents.

## Folder READMEs (required)

Every folder has a `README.md` saying what it holds and why, so agents can orient without
reading every file.

- **Read before you work.** Before working in a folder, read its `README.md` and its parent's.
- **New folder, new README.** Creating a folder means adding a `README.md` in the same change:
  purpose and what does/doesn't belong; key files, one line each; governing ADRs and feature
  ids; invariants (for example "the only place state changes").
- **Link from the parent** in a table of subfolders. The root README links top-level folders.
- **Keep it true.** A change that alters a folder's contents or rules updates its README in
  the same change. A stale README is worse than none.
- **Exempt:** `.git`, `.venv`, `node_modules`, `__pycache__`, `.context`, build output, caches.

## Hard rules

- Every mutation is a named action through the single dispatcher. No other write path.
- <The client never computes business figures; the server is the source of truth.>
- <No PII in logs, events or telemetry.>
- Migrations are expand/contract and never run on startup.
- An accepted ADR is immutable. If your change contradicts one, say so and propose a
  superseding ADR.

## Verification (required)

After implementing any change and after tests pass, run the `verify` skill, then
`maintain-verification`. Do not report work as done until every verify step passes; report
each step's outcome honestly.

## Pull requests

Do not add a "Generated with ..." footer or any AI-attribution line to a PR description.
End the description with its last real section (the test plan).

## Agent skills

- **Issue tracker:** GitHub Issues on `<owner>/<repo>`, managed with `gh`. See `docs/agents/issue-tracker.md`.
- **Triage labels:** `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.
- **Domain docs:** single-context `CONTEXT.md` (created lazily) plus `docs/adr/`. See `docs/agents/domain.md`.
````
