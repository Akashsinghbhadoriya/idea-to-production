# A14. Spec issue template (`/to-spec` output)

Part of [Step 5: Plan](README.md). Published as one GitHub issue.

````markdown
> **Spec: <title>.** Covers the <N> phase-<X> features in `docs/releases/phase-<X>.md`.
> Read the feature documents and ADRs for full acceptance criteria. This spec records how
> we deliver them and how they will be tested.

## Problem Statement
<Who cannot do what today, per persona.>

## Solution
<What we build, from the user's perspective. Bold the glossary terms.>

## User Stories
1. As a <persona>, I want <capability>, so that <outcome>.

## Implementation Decisions
<Modules, seams, data model choices, with ADR references.>

## Testing Decisions
<The test seam (for example in-process client against the real DB as the app role), what is
faked (external boundaries only), the architecture guard, metadata-driven tests.>

## Out of Scope
<Gate and future features; anything deferred.>
````
