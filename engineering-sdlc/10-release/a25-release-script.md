# A25. `scripts/release.sh` skeleton

Part of [Step 10: Release](README.md). Save as `scripts/release.sh` and make it executable.

```bash
#!/usr/bin/env bash
# The ONE release path: humans call `make release`, CI calls this same script.
# build → push → migrate (direct connection) → deploy tagged revision with NO traffic → promote.
# Stops at the first failure: a failed migration deploys nothing. Never reads .env; never logs secrets.
set -euo pipefail

# ---- settings (one block) ----
REGION="${REGION:-<region>}"
SERVICE="${SERVICE:-<service>}"
: "${PROJECT:?set PROJECT}"
: "${IMAGE_REPO:?set IMAGE_REPO}"

if [ "${1:-}" = "rollback" ]; then
  REV="${2:?usage: release.sh rollback <revision>}"
  gcloud run services update-traffic "$SERVICE" --region "$REGION" --to-revisions "$REV=100"
  exit 0
fi

test -z "$(git status --porcelain)" || { echo "tree is dirty"; exit 1; }
TAG="${TAG:-$(git rev-parse --short HEAD)}"
IMAGE="$IMAGE_REPO/$SERVICE:$TAG"

echo "rollback target if needed: $(gcloud run services describe "$SERVICE" --region "$REGION" \
  --format='value(status.traffic[0].revisionName)' 2>/dev/null || echo '<first release>')"

echo "1/5 build";   docker build -t "$IMAGE" services/api
echo "2/5 push";    docker push "$IMAGE"
echo "3/5 migrate"
MIGRATION_DATABASE_URL="$(gcloud secrets versions access latest --secret=migration-database-url)" \
  uv run --directory services/api alembic upgrade head
echo "4/5 deploy (no traffic)"
gcloud run deploy "$SERVICE" --image "$IMAGE" --region "$REGION" --no-traffic --tag "r-$TAG"
echo "5/5 promote"
gcloud run services update-traffic "$SERVICE" --region "$REGION" --to-tags "r-$TAG=100"
```

Test it with fake `docker`, `gcloud` and `uv` executables placed first on `PATH` that
record their arguments. Assert:

- the steps run in order;
- a failure at any step stops everything after it;
- no secret appears in the output.
