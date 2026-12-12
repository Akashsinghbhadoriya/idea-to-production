# Step 8: Verify

**Why.** Tests prove what their author thought to assert. Verification proves the change
works *the way a client experiences it*. Make it a **hard requirement** in `CLAUDE.md`.

[← Step 7: Test](../07-test/README.md) · [Lifecycle overview](../README.md) · Next: [Step 9: Review →](../09-review/README.md)

## Once per project

Run `/create-verification-skill` ([S1](s1-create-verification-skill.md)). It interviews the
repo about surface, run, drive, observe and isolate. It generates `.claude/skills/verify/`
and a seeded feature map, and **proves itself once end to end**. Adapt
[A26](a26-verify-skill.md)–[A29](a29-feature-map.md).

## On every change, run `verify`

1. **Environment**: DB up and migrated.
2. **Static gates**: `make check`, `make docs-check`.
3. **The full suite**: `make test`, the whole thing, because metadata-driven tests cross domains.
4. **Boot the real server**: `smoke.sh` ([A27](a27-smoke-script.md)) checks health and
   readiness, that anonymous calls get 401, that every registered action is served, and
   that the log has no errors.
5. **Drive each touched feature** through its public surface with a scenario script.
   Cover the happy path per acceptance criterion, events and audit, idempotency, a 403
   per refused role, scope and tenant isolation, privacy and the documented edge cases.
   Keep the transcript.
6. **Reconcile the feature map** with `maintain-verification` ([A28](a28-maintain-verification-skill.md)).
7. **Report** a table of step, command and PASS/FAIL. Never describe an unrun step as passing.

The **feature map** (`docs/verification/feature-map.md`, [A29](a29-feature-map.md)) differs
from the feature docs on purpose. Feature docs say what a feature *must* do. The map says
what the code *does* today: state, code paths, surface, tests and the one claim to drive.

## Templates in this step

| File | Save as | What it is |
| --- | --- | --- |
| [S1. `create-verification-skill`](s1-create-verification-skill.md) | `~/.claude/skills/create-verification-skill/SKILL.md` | Generates the project's `verify` skill and feature map |
| [A26. `verify` skill](a26-verify-skill.md) | `.claude/skills/verify/SKILL.md` | Gates, full suite, boot the real server, drive the feature end to end; plus the kit |
| [A27. `smoke.sh`](a27-smoke-script.md) | `.claude/skills/verify/smoke.sh` | Boots the real server and proves it serves |
| [A28. `maintain-verification` skill](a28-maintain-verification-skill.md) | `.claude/skills/maintain-verification/SKILL.md` | Keeps the feature map and verify kit true to the code |
| [A29. Feature map](a29-feature-map.md) | `docs/verification/feature-map.md` | What the code does today, per feature |
