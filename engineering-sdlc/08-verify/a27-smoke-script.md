# A27. `smoke.sh` (boot the real server)

Part of [Step 8: Verify](README.md). Save as `.claude/skills/verify/smoke.sh` and make it executable.

```bash
#!/usr/bin/env bash
# Boot the real server the way `make dev` does and prove it serves.
# Run from the repo root: .claude/skills/verify/smoke.sh [port]
set -euo pipefail
PORT="${1:-8765}"
ROOT="$(cd "$(dirname "$0")/../../.." && pwd)"
LOG="$ROOT/.context/verify/smoke-server.log"; mkdir -p "$ROOT/.context/verify"

test -f "$ROOT/.env" || { echo "FAIL: .env missing; run make setup"; exit 1; }
set -a && . "$ROOT/.env" && set +a
cd "$ROOT/services/api"

uv run uvicorn app.main:create_app --factory --port "$PORT" >"$LOG" 2>&1 &
SERVER=$!; trap 'kill $SERVER 2>/dev/null || true' EXIT     # kill what we started, never by name

for _ in $(seq 1 60); do
  curl -fsS "http://127.0.0.1:$PORT/health" >/dev/null 2>&1 && break
  kill -0 $SERVER 2>/dev/null || { echo "FAIL: server exited"; cat "$LOG"; exit 1; }
  sleep 0.5
done

fail=0
check() { if eval "$2"; then echo "[PASS] $1"; else echo "[FAIL] $1"; fail=1; fi; }
check "/health returns 200" "curl -fsS http://127.0.0.1:$PORT/health >/dev/null"
check "/ready returns 200 (database reachable)" "curl -fsS http://127.0.0.1:$PORT/ready >/dev/null"
check "anonymous action call is refused with 401" \
  "test \"\$(curl -s -o /dev/null -w '%{http_code}' -X POST -H 'Content-Type: application/json' -d '{}' http://127.0.0.1:$PORT/v1/actions/<any.action>)\" = 401"

curl -fsS "http://127.0.0.1:$PORT/openapi.json" >"$ROOT/.context/verify/openapi.json"
missing="$(uv run python - "$ROOT/.context/verify/openapi.json" <<'EOF'
import json, sys
from app.registry import build_registry
paths = json.load(open(sys.argv[1]))["paths"]
for spec in build_registry():
    if f"/v1/actions/{spec.name}" not in paths:
        print(spec.name)
EOF
)"
check "every registered action is served" "test -z \"$missing\""
[ -n "$missing" ] && echo "  missing: $missing"
grep -q '"level": *"ERROR"\|Traceback' "$LOG" && { echo "[FAIL] server log has errors: $LOG"; fail=1; }

echo "server log: $LOG"
[ $fail -eq 0 ] && echo "SMOKE PASSED" || { echo "SMOKE FAILED"; exit 1; }
```
