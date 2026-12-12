# S4. `hay` skill (parent-folder README)

Part of [Step 0: Set up the repo](README.md). Save as `~/.claude/skills/hay/SKILL.md` or `.claude/skills/hay/SKILL.md`.

````markdown
---
name: hay
description: Peanuts and Hay methodology, parent layer. Generate or update a subsystem README.md for a parent directory by synthesizing its child READMEs and verifying them against source. Use when the user says "hay", invokes /hay <dir>, or wants a parent-directory README built from child READMEs.
argument-hint: <path/to/parent-directory>
---

Target directory: $ARGUMENTS
If no directory was given, ask which parent directory to document before doing anything.

Read:
- All child README.md files relevant to this directory.
- The actual first-party source files directly owned by this directory.
- Relevant configuration, tests, and existing documentation needed to verify the relationships.

Create or carefully update $ARGUMENTS/README.md. It must explain:
- The responsibility and boundaries of this subsystem.
- Each direct child directory and what it owns (with links to the child READMEs).
- Each relevant first-party file directly in this directory and its function.
- How the child subsystems interact.
- Important request, data, and control flows.
- Dependencies, integration points, and architectural constraints.
- Tests and important gaps.

Do not simply concatenate the child READMEs. Produce a coherent subsystem-level explanation.
Treat child documentation as a useful index, not unquestionable truth. Verify architectural
claims against the source code. Flag contradictions and unresolved questions.
Do not modify application code or unrelated files. After creating the README, list the claims
that require human verification.
````
