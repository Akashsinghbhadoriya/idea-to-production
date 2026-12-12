# Step 7: Test

**Why.** Tests that run against real infrastructure catch what mocks hide: row security, grants and constraints are part of the behaviour.

[← Step 6: Build](../06-build/README.md) · [Lifecycle overview](../README.md) · Next: [Step 8: Verify →](../08-verify/README.md)

## Backend integration tests: the rules

| Rule | Why |
|---|---|
| Drive the real app in process (for example an ASGI or HTTP client), against the **real database** from docker-compose, connected as the **real, unprivileged app role** | Row security, grants and constraints are part of the behaviour |
| **Never mock your own database.** Fakes only at external boundaries: clock, error-reporting transport, payment, messaging and identity providers, deploy CLIs | Everything you own runs for real |
| Assert on **observable behaviour**: responses, later reads, error codes, emitted events, audit rows | Not internal calls or ORM objects |
| Set up state by **calling actions**, never by inserting rows | An **architecture guard** fails any test that writes outside the dispatcher ([A24](a24-test-harness.md)) |
| Each test creates its own tenant or account | Isolation without truncation; tests can run in parallel |
| **Metadata-driven tests** for cross-cutting rules: iterate every table or every registered action | New tables and actions are covered automatically |
| Test-only fixture actions, registered only in tests | Prove the database itself refuses what the handler would refuse |
| An injectable, frozen clock | Date rules are deterministic |
| Test the release script with fake binaries on `PATH` and no network | Prove the order of steps, the stop on failure and that no secret is logged |

Typical metadata-driven tests:

- **tenancy**: every tenant table has a tenant id, row security and a policy; tenant A
  reads none of tenant B's rows;
- **catalogue**: the registry matches `docs/catalog/actions.yaml`;
- **permissions**: every role against every permission, compared with an independent table;
- **health**: `/health` never touches the DB; `/ready` does;
- **database role**: the app role is not a superuser, cannot bypass row security and owns nothing;
- **logging**: structured, with no PII values;
- **error reporting**: scrubbed, errors only.

## Frontend tests

Unit tests (`node --test` or Vitest), then build, then **Playwright e2e** against the built
app ([A23](a23-playwright-config.md)). Run a desktop Chromium project and a mobile WebKit
project, and keep screenshots on failure.

## CI

CI ([A22](a22-ci-workflow.md)) runs exactly the local gates: `make docs-check`,
`make check`, `make migrate && make test`, the verify smoke script, and the frontend
`docs:check` plus `npm test`. Add it as soon as the walking skeleton exists.

## Templates in this step

| File | Save as | What it is |
| --- | --- | --- |
| [A24. Test harness essentials](a24-test-harness.md) | `tests/architecture.py`, `tests/conftest.py` | The architecture guard and fixture shape |
| [A23. Playwright config](a23-playwright-config.md) | `playwright.config.js` | Desktop Chromium plus mobile WebKit e2e against the built app |
| [A22. CI workflow](a22-ci-workflow.md) | `.github/workflows/ci.yml` | Docs, backend and web jobs running the same gates as local |
