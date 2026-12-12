# Step 1: Discover

**Why.** Questions settled here are cheap; the same questions settled in code are expensive.

[← Step 0: Set up](../00-setup/README.md) · [Lifecycle overview](../README.md) · Next: [Step 2: Design the UI →](../02-design-ui/README.md)

## Steps

1. **Write the product brief** ([A13](a13-product-brief.md)): audience, platform, stage, the
   demo or run of show, and non-goals.
2. **Research with `/research`.** Ask for UX evidence, API facts or competitor behaviour.
   The output keeps *published evidence* separate from *design inference*, and cites sources.
3. **Grill with `/grill-with-docs`.** Use `/grill-me` if no repo exists yet. Answer every
   question. It records the glossary in `CONTEXT.md` and each hard-to-reverse decision
   as an ADR.
4. **Prototype with `/prototype`** when a question needs a runnable answer: a state model,
   a business rule, or a UI you have to see. A browser-only working demo on `localStorage`
   is a strong option. Show it to users, then **freeze it as the visual contract**, not
   the behaviour spec. Never extend it into the product.
5. **Freeze the feature list** ([A12](a12-frozen-feature-list.md)). Date it, list the decisions
   confirmed in grilling, and map each demo feature to the canonical feature IDs from
   [Step 4](../04-scope/README.md).

**Done when** every open question has an answer or an ADR, and the feature list is
dated and approved.

## Templates in this step

| File | What it is |
| --- | --- |
| [A13. Product brief (PRD)](a13-product-brief.md) | Problem, audience, run of show, must-haves, non-goals, open questions |
| [A12. Frozen feature list](a12-frozen-feature-list.md) | The dated, approved demo or MVP scope, mapped to canonical feature IDs |

## Skills used

`/research`, `/grill-with-docs`, `/grill-me` or `/grilling`, `/prototype`. See the
[skill reference](../README.md#skill-reference).
