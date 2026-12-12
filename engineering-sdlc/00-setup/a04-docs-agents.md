# A4. `docs/agents/` templates

Part of [Step 0: Set up the repo](README.md). Written by `/setup-matt-pocock-skills`, or copy these three files into `docs/agents/`.

**`docs/agents/issue-tracker.md`**

````markdown
# Issue tracker: GitHub

Issues and specs live as GitHub issues on `<owner>/<repo>`. Use the `gh` CLI.

- Create: `gh issue create --title "..." --body "..."` (heredoc for multi-line bodies)
- Read: `gh issue view <n> --comments`
- List: `gh issue list --state open --json number,title,body,labels,comments`
- Comment: `gh issue comment <n> --body "..."`
- Labels: `gh issue edit <n> --add-label "..."` / `--remove-label "..."`
- Close: `gh issue close <n> --comment "..."`

PRs as a triage surface: **no**.

"Publish to the issue tracker" = create a GitHub issue. "Fetch the ticket" = `gh issue view <n> --comments`.

## Blocking and hierarchy

- Child tickets are GitHub **sub-issues** of their spec or map issue. Fallback: a task list in
  the parent and `Part of #<parent>` at the top of the child.
- Blocking uses native issue dependencies:
  `gh api --method POST repos/<owner>/<repo>/issues/<child>/dependencies/blocked_by -F issue_id=<blocker-db-id>`
  where `<blocker-db-id>` = `gh api repos/<owner>/<repo>/issues/<n> --jq .id`.
  Fallback: a `Blocked by: #a, #b` line at the top of the child body.
- A ticket is unblocked when every blocker is closed. Claim it with `gh issue edit <n> --add-assignee @me`.
- Wayfinder maps carry the `wayfinder:map` label; children carry `wayfinder:<research|prototype|grilling|task>`.
````

**`docs/agents/triage-labels.md`**

````markdown
# Triage labels

| Role | Label | Meaning |
|---|---|---|
| needs-triage | `needs-triage` | Maintainer needs to evaluate |
| needs-info | `needs-info` | Waiting on reporter |
| ready-for-agent | `ready-for-agent` | Fully specified, ready for an AFK agent |
| ready-for-human | `ready-for-human` | Requires a human (external accounts, approvals, judgment) |
| wontfix | `wontfix` | Will not be actioned |
````

**`docs/agents/domain.md`**

````markdown
# Domain docs

Before exploring, read `CONTEXT.md` at the root (or `CONTEXT-MAP.md`, then each relevant
`CONTEXT.md`), and the ADRs in `docs/adr/` that touch your area. If they don't exist, proceed
silently; `/domain-modeling` creates them lazily.

Use the glossary's vocabulary in issue titles, test names and proposals. If a concept you
need isn't in the glossary, you are either inventing language (reconsider) or found a real
gap (note it for `/domain-modeling`).

If your output contradicts an ADR, say so explicitly:
> _Contradicts ADR-00NN (<title>) — but worth reopening because…_
````
