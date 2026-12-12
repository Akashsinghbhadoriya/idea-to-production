# A20. `Makefile` template

Part of [Step 0: Set up the repo](README.md). Save as `Makefile` at the repo root.

```makefile
.DEFAULT_GOAL := help
PY := python3
API := services/api
# Export .env into the recipe's shell, then run from the service directory.
IN_API = @test -f .env || { echo ".env is missing: run 'make setup'"; exit 1; }; \
	set -a && . ./.env && set +a && cd $(API) &&
# Targets whose ticket has not landed fail loudly rather than doing nothing.
GUARD = @echo "Not available yet: see docs/releases/phase-1.md" && exit 1

.PHONY: help docs docs-check setup db migrate dev test check seed reset release rollback warm

help: ## Show the available targets
	@grep -hE '^[a-zA-Z_-]+:.*?## ' $(MAKEFILE_LIST) | awk 'BEGIN {FS = ":.*?## "}; {printf "  \033[1m%-12s\033[0m %s\n", $$1, $$2}'

docs: ## Regenerate INDEX.md and the release documents from the feature files
	@$(PY) scripts/docs_tool.py gen

docs-check: ## Validate the documentation set and fail on drift
	@$(PY) scripts/docs_tool.py check

setup: ## Install dependencies; create .env if missing
	@test -f .env || { cp .env.example .env && echo "Created .env from .env.example"; }
	cd $(API) && uv sync

db: ## Start the local database and wait until healthy
	docker compose up -d --wait postgres

migrate: ## Apply migrations as the migration role
	$(IN_API) uv run alembic upgrade head

dev: ## Run the API locally with reload
	$(IN_API) uv run uvicorn app.main:create_app --factory --reload

test: ## Run the full suite against the local database
	$(IN_API) uv run pytest

check: ## Lint, format-check and typecheck
	cd $(API) && uv run ruff check . && uv run ruff format --check . && uv run mypy

seed: ## Load demo fixtures
	$(GUARD)

reset: ## Drop and rebuild the local database
	$(GUARD)

release: ## Build, push, migrate, deploy with no traffic, promote
	scripts/release.sh

rollback: ## Shift all traffic to an earlier revision: make rollback REVISION=<name>
	scripts/release.sh rollback "$(REVISION)"

warm: ## Wake a scale-to-zero service before a demo: make warm API_URL=https://...
	@test -n "$(API_URL)" || { echo "Set API_URL"; exit 1; }
	@for i in 1 2 3; do curl -fsS --max-time 30 "$(API_URL)/health" || exit 1; echo; done
```

The commands assume Python, uv, Alembic and Postgres. Swap in your stack's equivalents;
keep the target names.
