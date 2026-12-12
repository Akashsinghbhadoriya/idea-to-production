# Engineering Playbook: An Agent-Driven SDLC

A complete method for taking a product from an idea to production with AI coding agents.
It covers the skills to install, the lifecycle step by step, the rules that keep agents
honest, and every template, script and project-local skill you need, written out in full.

Each step has its own folder. Its `README.md` is the guide for that step, and the other
files in the folder are the templates and skills that step uses. Work through the folders in
order; copy a template into your project and fill in the `<placeholders>`. Delete sections
that don't apply.

## The Lifecycle at a Glance

```
 0 SETUP          1 DISCOVER          2 DESIGN (UI)        3 DESIGN (ARCH)       4 SCOPE
 CLAUDE.md        brief / PRD         PRODUCT.md           overview.md           one doc per feature
 folder READMEs   /research           /impeccable          ADRs                  frontmatter = truth
 docs/agents/     /grill-with-docs    DESIGN.md + tokens   action/event catalog  make docs / docs-check
 Makefile         /prototype          direction contract   /design-doc           release docs generated
                  frozen feature list
      │
      ▼
 5 PLAN                    6 BUILD                    7 TEST                    8 VERIFY
 /to-spec  → 1 spec issue  fresh session per ticket   real DB, no DB mocks      verify skill:
 /to-tickets → tracer      /implement → /tdd          observable behaviour      gates → full suite →
   bullets + blocked-by    walking skeleton first     metadata-driven tests     boot real server →
 labels: ready-for-agent   parallel waves in          Playwright e2e (UI)       drive feature over its
 /triage, /wayfinder       git worktrees              CI runs the same gates    real surface → map
      │
      ▼
 9 REVIEW                  10 RELEASE                   11 OPERATE / MAINTAIN
 /code-review              PR: summary + test plan      telemetry rules
 (Standards + Spec)        one release script           /diagnosing-bugs
 fix with a regression     expand/contract migrations   /improve-codebase-architecture
 test; write review note   deploy no-traffic → promote  keep READMEs + docs true
```

## The Steps

| Step | Guide | Done when | Templates and skills |
| --- | --- | --- | --- |
| 0 | [Set up the repo](00-setup/README.md) | `make docs-check` passes on the empty skeleton | A1 `CLAUDE.md`, A2 root README, A3 folder README, A4 `docs/agents/`, A20 `Makefile`, A21 `docs_tool.py`, S3 `peanut`, S4 `hay` |
| 1 | [Discover](01-discover/README.md) | Every open question has an answer or an ADR; the feature list is dated and approved | A13 product brief, A12 frozen feature list |
| 2 | [Design the UI](02-design-ui/README.md) | `DESIGN.md` tokens match the global theme; the comp is approved | A5 `PRODUCT.md`, A7 direction contract, A6 `DESIGN.md` |
| 3 | [Design the architecture](03-design-architecture/README.md) | `overview.md` exists, ADRs are accepted, catalogues list every phase-1 action and event | A8 overview, A9 ADR, A10 catalogues, S2 `design-doc` |
| 4 | [Scope with feature documents](04-scope/README.md) | `make docs-check` passes; the phase-1 release doc reads correctly | A11 feature document |
| 5 | [Plan with a spec and tickets](05-plan/README.md) | Every phase-1 feature has a ticket; the dependency graph has no cycles | A14 spec issue, A15 ticket |
| 6 | [Build](06-build/README.md) | Each ticket meets the [definition of done](#definition-of-done-per-ticket) | A16 wave plan, A17 handoff |
| 7 | [Test](07-test/README.md) | The full suite is green against the real database; CI runs the same gates | A24 test harness, A23 Playwright, A22 CI |
| 8 | [Verify](08-verify/README.md) | Every `verify` step reports PASS; the feature map is reconciled | S1 `create-verification-skill`, A26 `verify`, A27 `smoke.sh`, A28 `maintain-verification`, A29 feature map |
| 9 | [Review](09-review/README.md) | No open Standards or Spec findings, or each one explained | A18 review note |
| 10 | [Release](10-release/README.md) | Deployed through the one release script; rollback target known | A19 PR description, A25 `release.sh` |
| 11 | [Operate and maintain](11-operate-maintain/README.md) | Ongoing | — |

Template numbers (A1–A29, S1–S4) are stable IDs, so the guides can refer to them across steps.

## The Ten Rules

1. **Docs before code.** Settle architecture, scope and the key decisions before the
   first line of code. Agents build what the documents say, so the documents must be right.
2. **One source of truth per concern.**

   | Concern | Owner |
   |---|---|
   | Scope | Feature documents |
   | Reasons | ADRs |
   | How the system works | Architecture docs |
   | API surface | Catalogues |
   | Look and feel | `DESIGN.md` |
   | What the code does today | The feature map |

   Everything derived from these is generated, and a check fails on drift.
3. **Every folder has a README** saying what it holds, what it doesn't, its key files, the
   decisions that govern it and its invariants. That is how an agent orients itself
   without reading every file.
4. **Accepted ADRs are immutable.** To change a decision, write a new ADR that supersedes the old one.
5. **Tracer bullets.** Ticket 1 is a walking skeleton. Every ticket after it is a thin
   vertical slice that runs end to end.
6. **Fresh context per ticket.** Grill, spec and ticket in one unbroken window. Then
   implement each ticket in a new session.
7. **Test-first, against real infrastructure.** Never mock your own database. Use fakes
   only at external boundaries.
8. **Tests passing does not mean done.** A change is done only when it is *verified*: the
   real app boots, and the feature behaves as its document promises when driven through
   its real surface.
9. **Two-axis review.** Does the code follow the repo's standards? Does it match the spec?
   Fix every finding with a regression test.
10. **One release path.** A single script, called by humans and CI alike. Migrations are
    expand/contract, so rollback never touches the database.

## The Toolkit

### Install

```sh
# Matt Pocock's engineering skills: the core flow
npx skills add mattpocock/skills          # https://github.com/mattpocock/skills

# UI design
#   https://github.com/pbakaus/impeccable   (Claude Code plugin marketplace)
#   https://github.com/heydamir/unslop      (optional: strips "AI-looking" UI tells)

# Optional helpers
#   https://github.com/obra/superpowers                       (brainstorming)
#   https://github.com/forrestchang/andrej-karpathy-skills    (surgical-change guidelines)
#   https://github.com/google/elephant-goldfish-model         (parallel doc reviewers)
#   https://github.com/vercel-labs/skills                     (find-skills)
```

Then copy the four custom skills into `~/.claude/skills/<name>/SKILL.md`, or into
`.claude/skills/` in the project:
[`create-verification-skill`](08-verify/s1-create-verification-skill.md),
[`design-doc`](03-design-architecture/s2-design-doc-skill.md),
[`peanut`](00-setup/s3-peanut-skill.md) and [`hay`](00-setup/s4-hay-skill.md).
Once the project exists, generate its own [`verify`](08-verify/a26-verify-skill.md) and
[`maintain-verification`](08-verify/a28-maintain-verification-skill.md) skills.

### Skill Reference

| Skill | Phase | What it does |
|---|---|---|
| `/setup-matt-pocock-skills` | Setup | Writes `docs/agents/`: issue tracker, triage labels, domain-doc layout. Run once per repo |
| `/ask-matt` | Any | A router: tells you which skill or flow fits your situation |
| [`/peanut <dir>`](00-setup/s3-peanut-skill.md) | Setup / Docs | Writes a leaf folder's README from its actual code |
| [`/hay <dir>`](00-setup/s4-hay-skill.md) | Setup / Docs | Writes a parent folder's README by combining its children's READMEs, checked against the code |
| `/research` | Discover | A background agent reads primary sources and leaves a cited `.md` file |
| `/grill-with-docs` | Discover | A relentless interview that writes `CONTEXT.md` (glossary) and ADRs as it goes |
| `/grill-me`, `/grilling` | Discover | The same interview with no repo state |
| `/prototype` | Discover | A throwaway program that answers one design question. Keep the answer, delete the code |
| `/impeccable` | UI design | Direction, comps, critique and polish. Writes `PRODUCT.md` and `DESIGN.md` plus a machine sidecar |
| `/domain-modeling` | Design | Ubiquitous language, `CONTEXT.md`, ADRs |
| `/codebase-design` | Design | Deep-module vocabulary: module, interface, depth, seam, adapter |
| [`/design-doc`](03-design-architecture/s2-design-doc-skill.md) | Design | A full RFC: goals, alternatives, cross-cutting concerns, rollout |
| `/to-spec` | Plan | Turns the conversation into one spec issue |
| `/to-tickets` | Plan | Splits a spec into tracer-bullet tickets with blocking edges |
| `/triage` | Plan | Moves *incoming* issues through the triage labels. Not for `/to-tickets` output |
| `/wayfinder` | Plan | Maps a huge, foggy effort as decision tickets. Hands off to `/to-spec` once the fog clears |
| `/implement` | Build | `/tdd` at agreed seams, typecheck, full suite, `/code-review`, commit |
| `/tdd` | Build | Red, green, refactor; one vertical slice at a time |
| `/resolving-merge-conflicts` | Build | For merging parallel branches |
| `/handoff` | Any | Compacts a thread into a file so a fresh session can continue it |
| [`/create-verification-skill`](08-verify/s1-create-verification-skill.md) | Verify | Generates the project's `verify` skill and feature map |
| [`verify`](08-verify/a26-verify-skill.md) *(project)* | Verify | Gates, full suite, boot real server, drive feature end to end |
| [`maintain-verification`](08-verify/a28-maintain-verification-skill.md) *(project)* | Verify | Keeps the feature map and the verify kit true to the code |
| `/code-review` | Review | Two parallel sub-agents review the diff since a fixed point: one for Standards, one for Spec |
| `/security-review`, `/simplify` | Review | Built into Claude Code |
| `/diagnosing-bugs` | Operate | Builds a red feedback loop first, then fixes with a regression test |
| `/improve-codebase-architecture` | Maintain | Finds deepening opportunities; pick one and take it into `/grill-with-docs` |

**Context hygiene.** A model reasons best well inside its context window (the
["smart zone"](https://www.aihero.dev/ai-coding-dictionary/smart-zone)). Keep grill, spec
and tickets in one window. If it is getting full, `/handoff` and continue fresh. Use
`/compact` only at the break between phases, never in the middle of one.

## Definition of Done (per Ticket)

- [ ] Every acceptance criterion has code **and** a test that asserts it.
- [ ] Built test-first. The full suite is green, with the count recorded.
- [ ] `make check` (lint, format, strict types) and `make docs-check` pass.
- [ ] `verify` passed: the smoke test plus a scenario per touched feature, with transcript kept.
- [ ] Feature map reconciled.
- [ ] `/code-review` Standards and Spec: no open findings, or each one explained.
- [ ] Every new folder has a README linked from its parent; touched READMEs are still true.
- [ ] ADR written or superseded if a decision changed; catalogue updated if an action or event changed.
- [ ] Migrations are expand/contract, with a single head and no schema drift.
- [ ] PR has a summary and test plan, and no AI-attribution footer.

## First Moves for a New Project

1. Create the repo or repos.
2. Write `CLAUDE.md`, `README.md`, the `Makefile`, `scripts/docs_tool.py` and `.gitignore`
   (include `.context/`, `.env` and `.venv/`). → [Step 0](00-setup/README.md)
3. Run `/setup-matt-pocock-skills` and create the labels. → [Step 0](00-setup/README.md)
4. Write the brief, run `/research`, then `/grill-with-docs` to get `CONTEXT.md` and the
   ADRs. → [Step 1](01-discover/README.md)
5. Build a `/prototype`, then freeze the feature list. → [Step 1](01-discover/README.md)
6. Run `/impeccable` to get `PRODUCT.md`, the direction contract and `DESIGN.md`. → [Step 2](02-design-ui/README.md)
7. Write `overview.md`, the ADRs and the catalogues. → [Step 3](03-design-architecture/README.md)
8. Write the feature docs, then `make docs` and `make docs-check`. → [Step 4](04-scope/README.md)
9. Run `/to-spec`, then `/to-tickets`, and start the long-lead human tickets. → [Step 5](05-plan/README.md)
10. Run `/implement` on the walking skeleton. → [Step 6](06-build/README.md)
11. Run `/create-verification-skill` and make `verify` mandatory in `CLAUDE.md`. → [Step 8](08-verify/README.md)
12. Work through the tickets one per session, or in parallel waves, following
    [Steps 6–10](06-build/README.md).
13. Add CI ([A22](07-test/a22-ci-workflow.md)) as soon as the skeleton exists.
