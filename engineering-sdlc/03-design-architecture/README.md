# Step 3: Design the architecture

**Why.** Agents copy patterns. Decide the patterns once, write down why, and make them checkable.

[← Step 2: Design the UI](../02-design-ui/README.md) · [Lifecycle overview](../README.md) · Next: [Step 4: Scope →](../04-scope/README.md)

## Steps

1. **Write `docs/architecture/overview.md`** ([A8](a08-architecture-overview.md)) first. It
   needs a container diagram, the request lifecycle and the code layout. Add focused docs as
   needed: tenancy, actions and events, data model, environments, observability.
2. **Write an ADR for every decision** you would hate to reverse ([A9](a09-adr-template.md)):
   runtime, repo split, auth, tenancy, mutation model, events and audit, hosting, region,
   telemetry, release, the phase-1 definition. **An ADR with no negatives is marketing.**
3. **If AI agents may one day operate the product, make every mutation a named action**
   (`domain.verb`) through **one dispatcher**. The dispatcher enforces permission, tenancy,
   idempotency, domain events and audit. Record actions and events in the catalogues
   ([A10](a10-catalogues.md)). The catalogue becomes the API surface now and the agent tool
   list later.
4. **Decide telemetry by what leaves the system.** For example: errors only, strict
   scrubbing, no PII in logs or events. Write that down as an ADR.
5. For a large subsystem, write a full RFC with `/design-doc` ([S2](s2-design-doc-skill.md)).

**Done when** `overview.md` exists, the ADRs are accepted, and the catalogues list every
phase-1 action and event.

## Templates in this step

| File | Save as | What it is |
| --- | --- | --- |
| [A8. Architecture overview](a08-architecture-overview.md) | `docs/architecture/overview.md` | Containers, request lifecycle, code layout |
| [A9. ADR template](a09-adr-template.md) | `docs/adr/0000-template.md` | Context, decision, consequences (with negatives), alternatives; plus a starter ADR list |
| [A10. Catalogues](a10-catalogues.md) | `docs/catalog/actions.yaml`, `events.yaml` | Every mutation and every domain event, by stable name |
| [S2. `design-doc` skill](s2-design-doc-skill.md) | `~/.claude/skills/design-doc/SKILL.md` | Writes a full RFC: goals, alternatives, cross-cutting concerns, rollout |

## Skills used

`/domain-modeling`, `/codebase-design`, `/design-doc`. See the
[skill reference](../README.md#skill-reference).
