# Step 2: Design the UI

**Why.** One design system, implemented in one place, stops every screen inventing its own look.

[← Step 1: Discover](../01-discover/README.md) · [Lifecycle overview](../README.md) · Next: [Step 3: Design the architecture →](../03-design-architecture/README.md)

## Steps

1. Write `PRODUCT.md` ([A5](a05-product-md.md)): platform, stack, users, the product's facts.
2. Run `/impeccable`. It produces a **direction contract** ([A7](a07-direction-contract.md)):
   thesis, visual world, story, first viewport, signature, finish. Approve a comp. **Pin the
   brand palette explicitly** so nobody changes it later without asking.
3. Build against the contract. Then run the finish review and let Impeccable's documenter
   write `docs/design/DESIGN.md` ([A6](a06-design-md.md)) **from what actually shipped**. Its
   YAML frontmatter holds the tokens.
4. Implement tokens **in global CSS only**, for example one Tailwind `@theme`. No
   per-component or per-page styles. Document this in `docs/global-css.md`.
5. Polish with `unslop` if the UI looks generic. Use `/impeccable` critique or audit
   before a release.

**Done when** `DESIGN.md` tokens match the global theme, and the comp is approved.

## Templates in this step

| File | Save as | What it is |
| --- | --- | --- |
| [A5. `PRODUCT.md`](a05-product-md.md) | `PRODUCT.md` | Platform, stack, users, product facts and non-goals for the designer |
| [A7. Direction contract](a07-direction-contract.md) | `.impeccable/surfaces/<surface>.md` | Thesis, visual world, story, first viewport, signature, finish |
| [A6. `DESIGN.md`](a06-design-md.md) | `docs/design/DESIGN.md` | The design system, with tokens in YAML frontmatter |

## Related in this repo

- [Frontend Design Agent Skills](../../frontend-design/agent-skills.md): Impeccable and Unslop.
- [UI Component Libraries](../../frontend-design/ui-component-libraries.md) and
  [Motion & Animation Tools](../../motion-animation/tools.md) for building against the contract.
- [Behavioral Design Effects](../../behavioral-design/README.md) and
  [Mobile Navigation Patterns](../../navigation/mobile-navigation.md) for pattern decisions.
