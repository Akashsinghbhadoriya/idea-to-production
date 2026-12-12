# A2. Root `README.md` template

Part of [Step 0: Set up the repo](README.md). Save as `README.md` at the repo root.

````markdown
# <Project>

<One paragraph: what it is, who it is for, the deployment shape.>

## The one idea worth knowing

<The single architectural constraint everything follows from, with its ADR link.>

## Where to start reading

| If you want | Read |
|---|---|
| The system in one page | [architecture/overview.md](docs/architecture/overview.md) |
| What ships first | [releases/phase-1.md](docs/releases/phase-1.md) |
| Every feature | [features/INDEX.md](docs/features/INDEX.md) |
| Why anything is the way it is | [adr/](docs/adr) |
| What the code does today | [verification/feature-map.md](docs/verification/feature-map.md) |

## Repository map

| Folder | What is in it |
|---|---|
| [docs/](docs/README.md) | Decisions, architecture, catalogues, features, releases, agent config |
| [services/](services/README.md) | Deployable services |
| [scripts/](scripts/README.md) | Stdlib docs tooling (`make docs`, `make docs-check`) and `release.sh` |

## Running locally

```sh
make setup     # install deps; create .env from .env.example
make db        # database in docker-compose
make migrate   # apply migrations as the migration role
make dev       # run the app
make test      # full suite against the real database
make check     # lint, format-check, typecheck
```

## Documentation workflow

Feature documents are the source of truth; INDEX and release docs are generated.

```sh
make docs         # regenerate
make docs-check   # validate; fails on drift and on phase-ordering mistakes
```

- Change scope by editing a feature's frontmatter, then `make docs`.
- Never hand-edit a generated file.
- An accepted ADR is immutable; supersede it with a new one.

## Stack

| Layer | Choice | Decision |
|---|---|---|
| Language / framework | <...> | [ADR-0001](docs/adr/0001-...) |
| Database | <...> | [ADR-000N](docs/adr/...) |
| Hosting | <...> | [ADR-000N](docs/adr/...) |

## Longest lead-time item

<The external approval that gates launch; start it before writing code.>
````
