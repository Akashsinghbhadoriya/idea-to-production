# S1. `create-verification-skill` skill

Part of [Step 8: Verify](README.md). Save as `~/.claude/skills/create-verification-skill/SKILL.md`. Run it once per project.

````markdown
---
name: create-verification-skill
description: "Generate a project-local verification skill that drives your app the way a user does — any language, framework, or platform. Use for /create-verification-skill, \"make a control skill for this repo\", or when a project has no scripted way to prove UI/CLI/service behavior."
disable-model-invocation: true
---

# Create a verification skill

Every serious project needs a scripted way to drive the real app and prove behavior: launch it, exercise a feature the way a user would, and capture evidence. This skill generates that as a project-local skill (`.claude/skills/verify/`) tailored to the repo. You write the generator's output for the next agent, not for a human: it will be read cold, mid-task, by an agent that has never seen the app.

## 1. Interview the repo, not the user

Answer these from the codebase and only ask the user what you cannot observe:

- **Surface:** what does a user actually touch? A web UI, a CLI/TUI, a desktop app, an API, a mobile app, a library? A repo can have several; pick the primary one and note the rest.
- **Run:** how does the app start locally? Prefer the repo's own documented dev command (package scripts, Makefile, README quickstart). Note ports, env vars, seed data, auth.
- **Drive:** how can an agent interact with it programmatically? Existing harnesses first — Playwright/Cypress specs, expect scripts, PTY helpers, curl-able endpoints, a debug port. Only then pick a generic recipe: browser/CDP for web and Electron, a tmux/PTY harness for CLI/TUI, plain HTTP for services.
- **Observe:** what evidence can be captured? Screenshots, terminal transcripts, response bodies, logs, exit codes, DB state.
- **Isolate:** can two instances run side by side (ports, data dirs, profiles)? If not, say so in the generated skill: refusing to double-drive a shared instance beats corrupting the user's session.

If the checkout doesn't build or start as-is, fix that first (or report it precisely) before generating; a skill written against a broken base teaches wrong steps. When an irrelevant missing asset blocks startup, the generated skill may create it, clearly marked as verification scaffolding, and remove it in cleanup.

## 2. Generate the skill

Write `.claude/skills/verify/SKILL.md` with YAML frontmatter (`name` and a `description` that names the app, the surface, and when to reach for it — without frontmatter the skill never registers) and these sections, each grounded in what the interview actually found (no placeholders left):

- **Launch:** the exact command that starts the app for verification, and how to tell it's ready. Launch must reach a usable state from an empty data dir, including migrations and seed data. Ready means usable, not just that a process answers. Include teardown. For a short-lived CLI or TUI, launch means build once, then start each drive in its own isolated PTY or tmux session.
- **Doctor:** one read-only check that answers "is this instance worth driving?" — process up, right version/build, port owned by us, auth valid. Run it first whenever anything looks off.
- **Drive:** the harness recipe with real selectors/commands from this repo, not examples. Prefer stable handles (ARIA labels, data attributes, prompt strings, route paths) over coordinates and tab order.
- **Evidence:** what to capture for a proof and where it goes. Proof standards: exercise the real user path, not internal setters or test-only endpoints; capture the action and the resulting state, not just the final screen; verify side effects (files written, rows inserted, messages sent) alongside what's visible; mocks only where a production boundary already isolates the external system. When the safe path is a dry-run or test mode, verify what it actually skips by observing rather than trusting its name.
- **Cleanup:** how to tear down instances the run created. Never kill by process name; kill what you started. Cleanup removes instances and scratch state, never the evidence: proof artifacts survive teardown, in a location the skill names.
- **Helpers:** any script the skill ships is executable and its invocation is shown in the skill body.

## 3. Seed the feature map

Create a feature map (`docs/verification/feature-map.md`, or `.claude/skills/verify/features/README.md` plus one file per feature) covering the top 3–5 user-facing features you can identify from routes, commands, menus, or docs. For per-feature files, use exactly four H2s: `Sub-features`, `How to get to it (user POV)`, `Driving it with <harness>` (starting with `Preconditions:` and labeled bullets pairing each user action with an exact command and observable result), and `Gotchas`. If seed data lacks a precondition a journey needs, the journey reports a failure and the reason goes in `Gotchas`. Never weaken the journey to make it pass. A proof that drives one convenient entry point is incomplete when the map lists others.

## 4. Prove the generated skill before handing it over

Run its own instructions end to end once: launch, doctor, drive ONE mapped feature, capture evidence, clean up. After cleanup, confirm the evidence still exists. Fix what fails, running cleanup after every failed iteration. A generated skill that was never executed is a draft, not a deliverable. If you proved it in a stand-in for the real target, list every setup step the stand-in did that the target will not.

## 5. Offer the maintenance loop

Generate the companion `maintain-verification` skill that keeps the map honest as the app changes, and add "run verify, then maintain-verification" as a hard requirement in CLAUDE.md.
````
