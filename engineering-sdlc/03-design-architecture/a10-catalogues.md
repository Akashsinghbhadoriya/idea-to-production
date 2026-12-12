# A10. Action and event catalogues

Part of [Step 3: Design the architecture](README.md). Save as `docs/catalog/actions.yaml` and `docs/catalog/events.yaml`.

Keep the format flat; `docs_tool.py` parses only `- name:` entries and `key: value` lines.

```yaml
# docs/catalog/actions.yaml — every mutation. Names are API surface (and future agent tool names): keep them stable.
- name: orders.create
  domain: orders
  permission: orders.write
  scope: centre            # org | centre | self
  idempotent: true
  phase: 1
  emits: [order.created]
```

```yaml
# docs/catalog/events.yaml — every domain event, entity.past_participle. Never reuse a name for a new meaning.
- name: order.created
  aggregate: order
  phase: 1
  description: An order was placed.
```

Once the code has an action registry, generate these files from it and add a test that
fails when registry and catalogue disagree.
