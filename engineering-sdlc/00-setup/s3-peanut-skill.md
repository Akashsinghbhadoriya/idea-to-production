# S3. `peanut` skill (leaf-folder README)

Part of [Step 0: Set up the repo](README.md). Save as `~/.claude/skills/peanut/SKILL.md` or `.claude/skills/peanut/SKILL.md`.

````markdown
---
name: peanut
description: Peanuts and Hay methodology, leaf layer. Generate a README.md for one leaf directory by reading its actual code. Use when the user says "peanut", invokes /peanut <dir>, or wants a leaf-directory README bootstrapped from source.
argument-hint: <path/to/leaf-directory>
---

Task: Generate a README.md for the leaf directory $ARGUMENTS.
If no directory was given, ask which leaf directory to document before doing anything.

Rules:
- Do not modify application code, tests, configuration, or existing documentation.
- Inspect all relevant first-party files in this directory. Read the actual code instead of inferring behavior from filenames.
- Exclude dependencies, generated artifacts, build outputs, secrets, and irrelevant files.

Explain:
- The purpose and responsibility of this directory.
- The responsibilities of each file, with a short description.
- Important functions, classes, and entry points.
- Dependencies on other modules and external services.
- Important inputs, outputs, and data flow.
- Error handling, side effects, and security-sensitive behavior where applicable.
- Tests that cover this directory and any important gaps.

Distinguish verified facts from inferences and unknowns. Reference exact file paths and symbols.
Do not invent APIs, business rules, or dependencies. Flag anything that cannot be verified.
Keep the README concise, useful for a future AI coding agent, and specific to the actual code.
If a README already exists, preserve it and propose changes rather than replacing it blindly.

Before writing, report which files you inspected and any you could not understand. Then create or
update only the README.md in the target directory. Finally, summarize uncertain claims that need
human verification.
````
