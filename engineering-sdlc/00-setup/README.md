# Step 0: Set up the repo (once)

**Why.** Agents need a map, rules and checks before they need features.

[Lifecycle overview](../README.md) · Next: [Step 1: Discover →](../01-discover/README.md)

## Steps

1. **Decide the repo layout.** If there is a separate UI, use two repos and make the
   backend repo **canonical** for every cross-cutting doc: scope, architecture, ADRs and
   the API contract. The frontend repo *links* to those docs and never restates them. It
   owns only the look, CSS conventions and frontend-only decisions (`WEB-nnnn` ADRs). Add a
   link checker in the frontend that fails when a backend link breaks.
2. **Write `CLAUDE.md`** ([A1](a01-claude-md.md)) and the root `README.md` ([A2](a02-root-readme.md)).
3. **Run `/setup-matt-pocock-skills`**, or copy [A4](a04-docs-agents.md) into `docs/agents/`.
   Create the triage labels on GitHub:
   ```sh
   for l in needs-triage needs-info ready-for-agent ready-for-human wontfix; do gh label create "$l" --force; done
   ```
4. **Apply the folder-README rule** ([A3](a03-folder-readme.md)). For an existing codebase,
   bootstrap with `/peanut` ([S3](s3-peanut-skill.md)) on each leaf folder, then `/hay`
   ([S4](s4-hay-skill.md)) on each parent, bottom-up.
5. **Add the `Makefile`** ([A20](a20-makefile.md)) and `scripts/docs_tool.py`
   ([A21](a21-docs-tool.md)). The docs tooling is **standard library only**, so
   `make docs-check` works in a fresh clone.
6. Create `.context/` and **gitignore it**. It is scratch space for logs, handoffs, wave
   plans, review notes and verification transcripts.

**Done when** `make docs-check` passes on the empty skeleton.

## Templates in this step

| File | Save as | What it is |
| --- | --- | --- |
| [A1. `CLAUDE.md`](a01-claude-md.md) | `CLAUDE.md` | Agent rules: folder READMEs, hard rules, mandatory verification, PR format, skills config |
| [A2. Root `README.md`](a02-root-readme.md) | `README.md` | Project front door: the one idea, where to start reading, repo map, local commands |
| [A3. Folder `README.md`](a03-folder-readme.md) | `<folder>/README.md` | Purpose, key files, invariants and governing decisions for one folder |
| [A4. `docs/agents/`](a04-docs-agents.md) | `docs/agents/*.md` | Issue tracker, triage labels and domain-doc conventions |
| [A20. `Makefile`](a20-makefile.md) | `Makefile` | One command per workflow: `docs`, `docs-check`, `setup`, `db`, `migrate`, `dev`, `test`, `check`, `release` |
| [A21. `docs_tool.py`](a21-docs-tool.md) | `scripts/docs_tool.py` | Generates the feature index and release docs; fails on drift |
| [S3. `peanut` skill](s3-peanut-skill.md) | `~/.claude/skills/peanut/SKILL.md` | Writes a leaf folder's README from its code |
| [S4. `hay` skill](s4-hay-skill.md) | `~/.claude/skills/hay/SKILL.md` | Writes a parent folder's README from its children, checked against the code |

## Target layout

Once every step is done, the project follows this layout:

```
<repo>/
├── CLAUDE.md
├── README.md
├── Makefile
├── .env.example                 # committed; .env is gitignored
├── .gitignore                   # .env, .venv/, .context/, node_modules/, caches
├── .github/workflows/ci.yml
├── .claude/skills/
│   ├── verify/                  # SKILL.md, smoke.sh, kit, example scenario
│   └── maintain-verification/   # SKILL.md
├── docs/
│   ├── README.md
│   ├── agents/                  # issue-tracker.md, triage-labels.md, domain.md
│   ├── adr/                     # 0000-template.md, 0001-..., README.md (index by range)
│   ├── architecture/            # overview.md, tenancy.md, actions-and-events.md, data-model.md,
│   │                            # environments.md, observability.md
│   ├── catalog/                 # actions.yaml, events.yaml
│   ├── features/                # <ID>.md (source of truth), README.md, INDEX.md (generated)
│   ├── releases/                # phase-*.md (generated)
│   ├── verification/            # feature-map.md
│   └── design/                  # DESIGN.md (frontend repo), plus PRODUCT.md at root
├── scripts/                     # docs_tool.py (stdlib), release.sh, README.md
├── services/<api>/              # app/{platform,domains,integrations}, migrations/, tests/
└── CONTEXT.md                   # glossary, created lazily by /grill-with-docs
```
