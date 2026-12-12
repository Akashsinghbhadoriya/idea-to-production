# A8. `docs/architecture/overview.md` template

Part of [Step 3: Design the architecture](README.md). Save as `docs/architecture/overview.md`.

````markdown
# System overview

<What the system is, in two sentences. The guiding constraint, with its ADR.>

## Containers

```
  browser ──► <edge/CDN + SPA>  ──same-origin proxy──►  <API service>  ──pool──►  <database>
                                                        · dispatcher            · business tables
                                                        · action registry       · domain_events
                                                                                · action_executions / audit
  External: <identity provider> · <messaging> · <error reporting> · <analytics>
```

## Request lifecycle

1. Edge: rate limit, proxy to API.
2. Authenticate → principal (user, tenant, roles, scope).
3. Write: `POST /v1/actions/{name}` → dispatcher: validate → permission → tenancy scope →
   idempotency key → handler in one transaction → domain events → audit row → response.
4. Read: `GET /v1/...` in a read-only transaction with the principal's scope applied.

## Code layout

| Path | Holds |
|---|---|
| `app/platform/` | Dispatcher, registry, auth, tenancy, permissions, clock, logging |
| `app/domains/<domain>/` | `actions.py` (writes), `queries.py`/`routes.py` (reads), `schemas.py`, `README.md` |
| `app/integrations/` | Adapters for external services (the only place they are called) |
| `migrations/` | Expand/contract migrations, single head |
| `tests/` | Integration suite against the real database |

## Related

[tenancy](tenancy.md) · [actions and events](actions-and-events.md) · [data model](data-model.md) ·
[environments](environments.md) · [observability](observability.md)
````
