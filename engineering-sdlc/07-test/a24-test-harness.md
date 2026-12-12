# A24. Test harness essentials: the architecture guard and fixtures

Part of [Step 7: Test](README.md).

Here is a sketch for Python with SQLAlchemy and pytest; the same idea works in any stack.
The dispatcher sets a context flag, and a DB hook refuses any write to a business table
while the flag is unset.

```python
# app/platform/actions/dispatch.py
import contextvars
IN_DISPATCH = contextvars.ContextVar("in_dispatch", default=False)

async def dispatch(name, payload, principal, idempotency_key):
    token = IN_DISPATCH.set(True)
    try:
        ...  # validate → permission → scope → idempotency → handler → events → audit, one transaction
    finally:
        IN_DISPATCH.reset(token)
```

```python
# tests/architecture.py: installed by conftest for the whole test run
import re
from sqlalchemy import event
from app.platform.actions.dispatch import IN_DISPATCH

WRITE = re.compile(r"^\s*(INSERT|UPDATE|DELETE)\s", re.I)

def install(engine, tenant_tables: set[str]) -> None:
    @event.listens_for(engine.sync_engine, "before_cursor_execute")
    def guard(conn, cursor, statement, params, context, executemany):
        if WRITE.match(statement) and not IN_DISPATCH.get():
            if any(t in statement for t in tenant_tables):
                raise AssertionError(f"write outside dispatch(): {statement[:80]}")
```

```python
# tests/conftest.py: the shape of the fixtures
@pytest.fixture(scope="session", autouse=True)
def migrated():            # run migrations to head once per run, then install the guard
    ...

@pytest.fixture
async def app(clock):      # real create_app(), real registry + test-only fixture actions, frozen clock
    ...

@pytest.fixture
async def org(app):        # a fresh tenant per test, provisioned THROUGH an action
    ...
```

Fixture-action modules (`tests/fixture_*.py`) register actions that exist only in tests.
For example, a deliberately unchecked cross-tenant write that the database's row
security must refuse.
