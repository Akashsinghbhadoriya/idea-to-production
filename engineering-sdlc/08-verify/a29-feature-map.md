# A29. Feature map template

Part of [Step 8: Verify](README.md). Save as `docs/verification/feature-map.md`.

````markdown
# Feature map

Where every feature lives in the code, what state it is in, which tests prove it, and the
one claim to drive end to end when verifying it. Maintained by the `maintain-verification`
skill; checked by `make docs-check`.

Feature documents say what a feature *must* do. This map says what the code *does* today.

Last reconciled against `<sha>` (<YYYY-MM-DD>).

| Column | Meaning |
|---|---|
| State | `built`: every criterion has code and a test. `partial`: some do (note says what is missing). `not started` |
| Code | Repo-relative paths |
| Surface | Actions (`POST /v1/actions/{name}`) and reads (`GET /v1/...`) |
| Tests | Test files that prove the criteria |
| Verify | The end-to-end claim the verify skill drives |

## <Area>

| ID | Feature | Phase | State | Code | Surface | Tests | Verify |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [ORD-01](../features/ORD-01.md) | Create an order | 1 | built | `services/api/app/domains/orders/` | `orders.create`, `GET /v1/orders` | `services/api/tests/test_orders.py` | Two concurrent creates with one key yield one order, one event, one audit row |
| [ORD-02](../features/ORD-02.md) | Refunds | future | not started | — | — | — | — |
````
