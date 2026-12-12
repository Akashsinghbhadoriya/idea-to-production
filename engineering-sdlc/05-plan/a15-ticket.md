# A15. Ticket template (`/to-tickets` output)

Part of [Step 5: Plan](README.md). Published as one GitHub issue per vertical slice.

````markdown
## Parent

#<spec>

## What to build

<One vertical slice, end to end, from the user's perspective. Covers <FEATURE-IDs>.>

## Acceptance criteria

- [ ] <observable criterion>
- [ ] <edge case: retries, concurrency, scope, refusal>
- [ ] Every new folder has a `README.md` linked from its parent's README (CLAUDE.md).

## Blocked by

- #<n>
````

Ticket 1 (the walking skeleton) criteria, typically:

- the service exists with its toolchain;
- docker-compose runs the DB;
- migrations run as a migration role, and the app connects as a separate unprivileged role;
- `make setup db migrate dev` work;
- `/health` makes no DB call and `/ready` makes a DB round-trip;
- config comes from env vars only, with `.env.example` committed;
- there is an injectable clock;
- the test harness drives the real app against the real DB, with a smoke test of both endpoints.
