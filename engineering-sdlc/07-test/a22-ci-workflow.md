# A22. CI workflow template

Part of [Step 7: Test](README.md). Save as `.github/workflows/ci.yml`.

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]

jobs:
  docs:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: python3 scripts/docs_tool.py check        # stdlib only, no install

  backend:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: postgres
        ports: ["5432:5432"]
        options: >-
          --health-cmd pg_isready --health-interval 5s --health-timeout 5s --health-retries 10
    env:
      # Same variable names as .env.example; CI values only, never production secrets.
      DATABASE_URL: postgresql+asyncpg://app:app@localhost:5432/app
      MIGRATION_DATABASE_URL: postgresql+asyncpg://migrator:migrator@localhost:5432/app
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v6
      - run: psql postgresql://postgres:postgres@localhost:5432/postgres -f docker/init/roles.sql
      - run: cp .env.example .env && make setup
      - run: make check
      - run: make migrate
      - run: make test
      - run: .claude/skills/verify/smoke.sh

  web:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npx playwright install --with-deps chromium webkit
      - run: npm run docs:check      # fails if a link to the canonical backend docs breaks
      - run: npm test                # unit → build → playwright
      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: playwright-results
          path: .context/test-results
```
