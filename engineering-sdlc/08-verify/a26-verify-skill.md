# A26. Project `verify` skill

Part of [Step 8: Verify](README.md). Save as `.claude/skills/verify/SKILL.md` in the project.

````markdown
---
name: verify
description: Verify a code change in <Project> end to end — static gates, the full test suite, booting the real server, and driving the changed feature through its public surface against the real database. Use after implementing or changing any code in <src path>, after tests pass, before saying the work is done or opening a PR. Also use when asked to "verify", "prove it works" or "check it end to end".
---

# Verify

Tests passing is not verification. Tests prove what their author thought to assert.
Verification proves the change works the way a client experiences it: the real server
boots, the feature is served, and it behaves as its document promises when driven through
its public surface against the real database, as the real app role.

This is a **hard requirement** (CLAUDE.md). Do not report a change as done until every step
passes, and report each step's outcome honestly.

## Inputs

1. The feature ids the change touches: from the ticket, the commit, or by matching changed
   paths against the **Code** column of `docs/verification/feature-map.md`.
2. Each feature's acceptance criteria in `docs/features/<ID>.md`.
3. The map's **Verify** column: the minimum claim to drive.

## Steps

Run from the repository root. Stop at the first failure, fix it, and restart from step 1.

### 1. Environment
```sh
docker compose ps <db>     # healthy? else: make db
make migrate
```

### 2. Static gates
```sh
make check
make docs-check
```

### 3. The full suite
```sh
make test
```
The whole suite, not the changed file: metadata-driven tests cover every table and action,
so a change in one domain routinely fails a test in another.

### 4. Boot the real server
```sh
.claude/skills/verify/smoke.sh
```
Catches import-time failures and unmounted routes that in-process tests cannot.

### 5. Drive the feature end to end
Write a scenario per touched feature in `.context/verify/<ID>.<ext>` (gitignored), starting
from `example_scenario` and the kit. Run it and keep the transcript in `.context/verify/<ID>.log`.

Every scenario covers, for the feature's own actions and tables:

| Claim | How |
|---|---|
| Happy path per acceptance criterion | call the action, then read the result back as a user would |
| Events and audit | exactly the catalogued events; the audit row exists |
| Idempotency | same key twice → same body; same key, different body → 409 |
| Role permission | each role the matrix refuses gets 403 |
| Scope | a user outside the scope gets 403/404 and reads nothing |
| Tenant isolation | another tenant reads none of the rows |
| Privacy | no PII in logs or event payloads |
| Edge cases from the feature doc | dates (frozen clock), concurrency, retries, refusals |

Set up state only through actions; the kit fails the run on a direct write.

### 6. Reconcile the feature map
Invoke `maintain-verification`. The change is not verified until the map says what the code now does.

## Report
A table: step, command, PASS/FAIL. Then the claims each scenario checked and its transcript
path. If a step could not run, say so and say the change is unverified. Never describe an
unrun step as passing.

## When the kit or smoke script is wrong
If the app's shape changes (new fixture module, renamed harness helper, new app-factory
collaborator), fix the kit or `smoke.sh` in the same change.
````

The **kit** is a small module that reuses the test harness: the real app factory, the real
registry plus the test-only fixture actions, the real DB as the app role, fake sign-in
until real auth exists, and the architecture guard installed. It exposes:

- `live(frozen_at=None)`: a context manager giving a fresh tenant with an owner;
- `act(name, payload, key=None, as_=principal)`;
- `get(path, as_=principal)`;
- `sql(query, as_=principal)`: runs under row security with the principal's scope;
- `events(aggregate_id)` and `audit(action_name)`;
- `member(role)` and `other_org()`;
- `check(condition, "claim in plain words")`.

Every call is echoed, so the transcript is the evidence. The kit exits non-zero on any
failed check or unexpected status.
