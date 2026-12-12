# Idea to Production

A shared library for designing and building products: UI/UX guides, patterns, prompts and links, plus an agent-driven software development lifecycle (SDLC) that takes a product from idea to production. Anyone on the team can use it. This is a Markdown-only reference repo: browse it on GitHub, share a guide in a design review, or copy a checklist or template into a project. Nothing to install or run.

## Resource Index

| Topic | Resource | What you'll find |
| --- | --- | --- |
| Engineering SDLC | [Engineering Playbook: An Agent-Driven SDLC](engineering-sdlc/README.md) | 12 step-by-step folders from setup to operations, each with its guide, copy-ready templates (A1–A29) and custom agent skills (S1–S4). |
| Behavioral design | [Behavioral Design Effects](behavioral-design/README.md) | 20 guides with design examples, implementation steps, copy-ready prompts, and checks for deceptive patterns. |
| Frontend design | [Frontend Design Agent Skills](frontend-design/agent-skills.md) | Impeccable and Unslop for designing, auditing, and refining interfaces with a coding assistant. |
| UI components | [UI Component Libraries](frontend-design/ui-component-libraries.md) | Watermelon UI for React blocks and layouts, and Motion Primitives for animated components. |
| Motion and animation | [Motion & Animation Tools](motion-animation/tools.md) | 10 resources for web UI motion, numeric tweening, 2D graphics, and video production. |
| Video production | [Claude Code Video Skills](motion-animation/claude-code-video-skills.md) | 11 video workflows with upstream links and copy-ready briefs for demos, explainers, shorts, edits, and shot-by-shot breakdowns of reference videos. |
| Navigation | [Mobile Navigation Patterns](navigation/mobile-navigation.md) | 15 patterns, a copy-ready audit prompt, and a testing checklist. |
| Visual assets | [Visual Asset Generators](visual-assets/generators.md) | Haikei for generating SVG and PNG backgrounds, shapes, and patterns. |

## The SDLC at a Glance

| Step | Folder | Outcome |
| --- | --- | --- |
| 0 | [Set up the repo](engineering-sdlc/00-setup/README.md) | `CLAUDE.md`, folder READMEs, `Makefile`, docs tooling |
| 1 | [Discover](engineering-sdlc/01-discover/README.md) | Product brief, research, grilled decisions, frozen feature list |
| 2 | [Design the UI](engineering-sdlc/02-design-ui/README.md) | `PRODUCT.md`, direction contract, `DESIGN.md` tokens in global CSS |
| 3 | [Design the architecture](engineering-sdlc/03-design-architecture/README.md) | Architecture overview, ADRs, action and event catalogues |
| 4 | [Scope](engineering-sdlc/04-scope/README.md) | One feature document per feature; generated release docs |
| 5 | [Plan](engineering-sdlc/05-plan/README.md) | One spec issue and tracer-bullet tickets |
| 6 | [Build](engineering-sdlc/06-build/README.md) | Test-first tickets, one session each or in parallel waves |
| 7 | [Test](engineering-sdlc/07-test/README.md) | Integration tests on the real database, Playwright e2e, CI |
| 8 | [Verify](engineering-sdlc/08-verify/README.md) | The real app booted and each feature driven end to end |
| 9 | [Review](engineering-sdlc/09-review/README.md) | Standards and Spec review, fixes with regression tests |
| 10 | [Release](engineering-sdlc/10-release/README.md) | PR, expand/contract migrations, one release script |
| 11 | [Operate and maintain](engineering-sdlc/11-operate-maintain/README.md) | Bug diagnosis, incidents, architecture upkeep, docs kept true |

## Add a Resource

1. Find the best topic folder at the repo root. If an existing guide or list fits, add the resource there rather than starting a duplicate.
2. For a new guide, use a descriptive, lowercase filename with hyphens. Create a new topic folder only when none of the existing ones fit.
3. Link to the original source and add a line about when the resource is useful. Add new guides to their topic index where one exists; otherwise, link them from the index above.
4. For the SDLC, put a new template in the folder of the step that uses it, give it the next free ID (`a30-...`, `s5-...`), and link it from that step's `README.md`.
