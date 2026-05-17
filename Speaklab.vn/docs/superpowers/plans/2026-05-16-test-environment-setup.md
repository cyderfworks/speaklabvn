# SpeakLab.vn — Test Environment Setup Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development. Steps use checkbox (`- [ ]`) syntax.

**Goal:** Dựng môi trường `test.speaklab.vn` chạy song song với `speaklab.vn` trên cùng Mac mini, hoàn toàn cô lập DB + auth + storage, để dev/test feature trước khi đẩy lên prod.

**Architecture:** 2 PM2 process (port 3000 prod + 3001 test) phục vụ 2 git worktree (`main` + `develop`); 2 Supabase docker-compose stack side-by-side với port offset +100; cùng OpenAI key nhưng test có cap thấp hơn qua `IS_TEST_ENV` flag; deploy manual qua `scripts/deploy.sh <env>` thay vì auto-hook (vì hiện tại không có bare repo hook).

**Tech additions:** none — tái dùng Next.js 16, Supabase Docker (copy stack), PM2, Cloudflared (tunnel hiện có).

**Spec:** `docs/superpowers/specs/2026-05-16-test-environment-design.md` (10 sections, approved 2026-05-16).

**Hiện trạng đã inspect:**
- Prod code: `~/Documents/speaklab/` branch `main`, PM2 app `speaklab` port 3000 (cluster mode), `ecosystem.config.cjs` configured.
- Prod Supabase: shared stack at `/Volumes/Server SSD/supabase/docker/` + DB container `supabase-db-speaklab` (port 5432). Kong on 8000.
- Cloudflared: `~/.cloudflared/cert.pem` only (no `config.yml`) → tunnel managed via Cloudflare Zero Trust dashboard.
- No bare git repo on Mac mini (no `~/git/`, no SSH key) → no auto-deploy hook exists. Phase 5 push didn't auto-deploy; manual `pnpm build && pm2 start` was done at start of this session to recover.
- PM2 startup not registered → daemon dies on Mac reboot (cause of the recent 502).

**Test Environment Definition of Done:**
- ✅ Git worktree `~/Documents/speaklab-test/` on `develop` branch
- ✅ Supabase test stack at `/Volumes/Server SSD/supabase/docker-test/` running with port offset +100
- ✅ Migration tracker `scripts/apply-migrations.sh` + `_migrations` table on both prod (backfilled) and test DBs
- ✅ Test DB has all 5 migrations applied from scratch + seed
- ✅ Code: `IS_TEST_ENV` env var lowers daily cap (free 2/paid 3) + skips Band 6/8 in warmup
- ✅ PM2 process `speaklab-test` on port 3001
- ✅ Cloudflared: `test.speaklab.vn` → port 3001, `api-test.speaklab.vn` → port 8100 (Kong test)
- ✅ `scripts/deploy.sh <prod|test>` builds + restarts the chosen env
- ✅ PM2 startup registered so both processes survive Mac reboot
- ✅ End-to-end smoke: push `develop`, run `./scripts/deploy.sh test`, see change on test.speaklab.vn within 60s

---

### Task 1: PM2 startup on reboot + deploy doc

**Files:**
- Modify: `~/Documents/speaklab/README.md` (deploy notes)

**Goal:** Đảm bảo PM2 daemon respawn sau Mac reboot để prod không 502 silently lần nữa.

- [ ] **Step 1: Register PM2 startup**

```bash
pm2 startup launchd -u server --hp /Users/server
```

Expected: PM2 prints a command starting with `sudo`. Copy & execute that exact command (it sets up `launchd` plist for PM2). After running, you should see `[PM2] [v] ... successfully launched`.

Verify:
```bash
launchctl list | grep pm2
```
Expected: a line like `12345 0 pm2.server`.

- [ ] **Step 2: Persist current PM2 process list**

```bash
pm2 save
```
Expected: `[PM2] Successfully saved in /Users/server/.pm2/dump.pm2`. This ensures `speaklab` is in the dump and auto-starts on reboot.

- [ ] **Step 3: Add deploy doc to README**

In `~/Documents/speaklab/README.md`, append a new section after the existing "Tests" section:

```markdown

## Deploy

### Production
After `git push origin main`, run on Mac mini: `./scripts/deploy.sh prod`

### Test (staging)
After `git push origin develop`, run on Mac mini: `./scripts/deploy.sh test`

Manual rebuild after pulling: `pnpm install --frozen-lockfile && pnpm build && pm2 restart speaklab` (prod) or `pm2 restart speaklab-test` (test).
```

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab
git checkout main
git add README.md
git commit -m "docs(deploy): document prod + test deploy workflow"
```

---

### Task 2: `develop` branch + git worktree at `~/Documents/speaklab-test`

**Files:**
- New worktree: `~/Documents/speaklab-test/` (on `develop` branch).

- [ ] **Step 1: Create `develop` branch from `main` and push**

```bash
cd ~/Documents/speaklab
git checkout main
git pull origin main
git checkout -b develop
git push -u origin develop
```

Expected: new `develop` branch on origin, tracking set.

- [ ] **Step 2: Create worktree**

```bash
cd ~/Documents/speaklab
git worktree add ~/Documents/speaklab-test develop
```

Expected: `Preparing worktree (checking out 'develop')` + `HEAD is now at <sha>...`.

Verify:
```bash
git worktree list
```
Expected: 2 entries — the main repo + `~/Documents/speaklab-test` on `develop`.

- [ ] **Step 3: Install deps in the new worktree**

```bash
cd ~/Documents/speaklab-test
pnpm install --frozen-lockfile
```

Expected: success in <1 min (most deps cached from main worktree's pnpm store).

- [ ] **Step 4: Smoke build (verify the worktree is buildable)**

```bash
cd ~/Documents/speaklab-test
pnpm build 2>&1 | tail -10
```

Expected: build succeeds with the same route list as prod. Do NOT `pm2 start` yet — that happens in Task 8.

- [ ] **Step 5: Return to main worktree**

```bash
cd ~/Documents/speaklab
git checkout main
```

All code edits in tasks below happen on `main` first, merged to `develop` once test env is up. Avoids drift.

---

### Task 3: Write `scripts/apply-migrations.sh` + bootstrap prod `_migrations` table

**Files:**
- Create: `~/Documents/speaklab/scripts/apply-migrations.sh`
- DB side-effect: insert 5 rows into `public._migrations` on prod (backfill).

- [ ] **Step 1: Write the script**

Create `~/Documents/speaklab/scripts/apply-migrations.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

ENV="${1:?Usage: apply-migrations.sh <prod|test>}"
case "$ENV" in
  prod) CONTAINER=supabase-db-speaklab ;;
  test) CONTAINER=supabase-db-speaklab-test ;;
  *)    echo "Unknown env: $ENV"; exit 1 ;;
esac

SCRIPT_DIR=$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)
MIGRATIONS_DIR="${SCRIPT_DIR}/../supabase/migrations"

# Verify container is running
if ! docker ps --format '{{.Names}}' | grep -q "^${CONTAINER}$"; then
  echo "Container '$CONTAINER' is not running."
  exit 1
fi

# Ensure tracking table exists
docker exec -i "$CONTAINER" psql -U postgres -d postgres -v ON_ERROR_STOP=1 <<'EOF' >/dev/null
create table if not exists public._migrations(
  filename text primary key,
  applied_at timestamptz default now()
);
EOF

# Apply in alphabetical order
applied_count=0
for f in "$MIGRATIONS_DIR"/*.sql; do
  [ -f "$f" ] || continue
  name=$(basename "$f")
  exists=$(docker exec -i "$CONTAINER" psql -U postgres -d postgres -tA \
    -c "select 1 from public._migrations where filename='${name}';" 2>/dev/null || echo "")
  if [ -z "$exists" ]; then
    echo "[$ENV] Applying $name..."
    if ! docker exec -i "$CONTAINER" psql -U postgres -d postgres -v ON_ERROR_STOP=1 < "$f"; then
      echo "Failed applying $name"
      exit 1
    fi
    docker exec -i "$CONTAINER" psql -U postgres -d postgres -c \
      "insert into public._migrations(filename) values ('$name');" >/dev/null
    applied_count=$((applied_count+1))
  fi
done

echo "[$ENV] Migrations up to date. ($applied_count new applied)"
```

Make executable:
```bash
chmod +x ~/Documents/speaklab/scripts/apply-migrations.sh
```

- [ ] **Step 2: Bootstrap prod `_migrations` table (one-shot backfill)**

Run this ONCE on prod DB to mark all 5 existing migrations as already-applied:

```bash
docker exec -i supabase-db-speaklab psql -U postgres -d postgres -v ON_ERROR_STOP=1 <<'EOF'
create table if not exists public._migrations(
  filename text primary key,
  applied_at timestamptz default now()
);

insert into public._migrations(filename) values
  ('2026-05-05-001_profiles.sql'),
  ('2026-05-06-002_question_bank.sql'),
  ('2026-05-08-003_attempts_scoring.sql'),
  ('2026-05-09-004_mock_tests.sql'),
  ('2026-05-15-005_daily_usage.sql')
on conflict do nothing;

select count(*) as tracked from public._migrations;
EOF
```

Expected: `tracked` = 5.

- [ ] **Step 3: Verify by running the script on prod (should apply 0 new)**

```bash
cd ~/Documents/speaklab
./scripts/apply-migrations.sh prod
```

Expected: `[prod] Migrations up to date. (0 new applied)`.

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab
git checkout main
git add scripts/apply-migrations.sh
git commit -m "feat(scripts): apply-migrations.sh with _migrations tracker"
```

---

### Task 4: Create Supabase TEST docker-compose stack

**Files:**
- New directory: `/Volumes/Server SSD/supabase/docker-test/`
- Generated: fresh JWT secret + signed anon/service-role JWTs.

**Note:** This task is OS-level (no git commits). Output is a running docker stack.

- [ ] **Step 1: Copy prod compose folder**

```bash
cp -r "/Volumes/Server SSD/supabase/docker" "/Volumes/Server SSD/supabase/docker-test"
cd "/Volumes/Server SSD/supabase/docker-test"
ls -la
```

Expected: see `docker-compose.yml`, `.env`, `volumes/` mirrored.

- [ ] **Step 2: Generate fresh JWT secret + signed anon/service-role JWTs**

```bash
NEW_JWT_SECRET=$(openssl rand -hex 32)
echo "$NEW_JWT_SECRET" > /tmp/test_jwt_secret.txt

node -e "
const crypto = require('crypto');
const secret = require('fs').readFileSync('/tmp/test_jwt_secret.txt', 'utf8').trim();
function jwt(payload) {
  const header = Buffer.from(JSON.stringify({alg:'HS256',typ:'JWT'})).toString('base64url');
  const body = Buffer.from(JSON.stringify(payload)).toString('base64url');
  const sig = crypto.createHmac('sha256', secret).update(\`\${header}.\${body}\`).digest('base64url');
  return \`\${header}.\${body}.\${sig}\`;
}
const iat = Math.floor(Date.now()/1000);
const exp = iat + 10*365*24*60*60;
console.log('JWT_SECRET=' + secret);
console.log('ANON_KEY=' + jwt({iss:'supabase',role:'anon',iat,exp}));
console.log('SERVICE_ROLE_KEY=' + jwt({iss:'supabase',role:'service_role',iat,exp}));
console.log('POSTGRES_PASSWORD=' + crypto.randomBytes(16).toString('hex'));
"

rm /tmp/test_jwt_secret.txt
```

Expected: 4 lines (JWT_SECRET, ANON_KEY, SERVICE_ROLE_KEY, POSTGRES_PASSWORD). Save these values for Step 3 + Task 6 (paste somewhere temporarily — do not commit).

- [ ] **Step 3: Edit test `.env` — ports + JWT secret + project ref + URLs**

Open `/Volumes/Server SSD/supabase/docker-test/.env` and SET (replace if exists, add if missing):

```env
POSTGRES_PORT=5532
KONG_HTTP_PORT=8100
KONG_HTTPS_PORT=8543
STUDIO_PORT=3100
ANALYTICS_PORT=4100

JWT_SECRET=<JWT_SECRET from Step 2>
ANON_KEY=<ANON_KEY from Step 2>
SERVICE_ROLE_KEY=<SERVICE_ROLE_KEY from Step 2>

POSTGRES_PASSWORD=<POSTGRES_PASSWORD from Step 2>

STUDIO_DEFAULT_ORGANIZATION=speaklab-test
STUDIO_DEFAULT_PROJECT=speaklab-test

SUPABASE_PUBLIC_URL=https://api-test.speaklab.vn
SITE_URL=https://test.speaklab.vn
API_EXTERNAL_URL=https://api-test.speaklab.vn
ADDITIONAL_REDIRECT_URLS=https://test.speaklab.vn/auth/callback
```

Keep any other `.env` keys (DASHBOARD_USERNAME/PASSWORD, SMTP_*, etc.) at their existing values from the copied prod `.env`. Document any sensitive paste so you can clean it up later.

- [ ] **Step 4: Edit `docker-compose.yml` — namespace containers and volumes**

In `/Volumes/Server SSD/supabase/docker-test/docker-compose.yml`:

1. At the very top, add or set:
   ```yaml
   name: supabase-test
   ```

2. Find each `container_name:` directive and append `-test`. Apply this rename for:
   - `supabase-db` → `supabase-db-speaklab-test`
   - `supabase-kong` → `supabase-kong-test`
   - `supabase-auth` → `supabase-auth-test`
   - `supabase-rest` → `supabase-rest-test`
   - `supabase-realtime` → `supabase-realtime-test` (the value may be `realtime-dev.supabase-realtime` — append `-test` to the end)
   - `supabase-storage` → `supabase-storage-test`
   - `supabase-studio` → `supabase-studio-test`
   - `supabase-meta` → `supabase-meta-test`
   - `supabase-imgproxy` → `supabase-imgproxy-test`
   - `supabase-edge-functions` → `supabase-edge-functions-test`
   - `supabase-pooler` → `supabase-pooler-test`
   - `supabase-analytics` → `supabase-analytics-test` (if present)
   - `supabase-vector` → `supabase-vector-test` (if present)

3. In the bottom `volumes:` block, add `-test` suffix to every volume name. Update references in `services` to use the new names.

   Example: if you had
   ```yaml
   volumes:
     db-config:
   ```
   change to
   ```yaml
   volumes:
     db-config-test:
   ```
   And in the service:
   ```yaml
   services:
     db:
       volumes:
         - db-config-test:/etc/postgresql-custom
   ```

- [ ] **Step 5: Start the test stack**

```bash
cd "/Volumes/Server SSD/supabase/docker-test"
docker compose up -d
```

Wait 30–60s for healthchecks. Then:
```bash
docker ps --filter "name=-test$" --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
```
Expected: ~11–13 containers up + healthy with `-test` suffix.

If any container fails: `docker compose logs <service>` and resolve before proceeding.

- [ ] **Step 6: Verify Kong + Postgres reachable on new ports**

```bash
curl -sS -o /dev/null -w "Kong test: %{http_code}\n" http://localhost:8100/
docker exec supabase-db-speaklab-test psql -U postgres -d postgres -c "select version();"
```

Expected: Kong returns 404 or 200; psql shows Postgres version.

---

### Task 5: Apply migrations 001–005 to test DB + seed

**Files:** None (DB-only operation).

- [ ] **Step 1: Run migration script for test**

```bash
cd ~/Documents/speaklab
./scripts/apply-migrations.sh test
```

Expected output: `[test] Applying 2026-05-05-001_profiles.sql...` through `2026-05-15-005_daily_usage.sql`, ending with `[test] Migrations up to date. (5 new applied)`.

- [ ] **Step 2: Verify schema present**

```bash
docker exec supabase-db-speaklab-test psql -U postgres -d postgres -c "\dt public.*"
```
Expected tables: `_migrations`, `profiles`, `parts`, `topics`, `questions`, `ai_samples`, `attempts`, `scoring_results`, `mock_tests`, `daily_usage`.

- [ ] **Step 3: Seed Part 1 minimal data (Hometown + Work)**

```bash
for f in ~/Documents/speaklab/supabase/seeds/*.sql; do
  echo "Seeding $(basename $f)..."
  docker exec -i supabase-db-speaklab-test psql -U postgres -d postgres -v ON_ERROR_STOP=1 < "$f"
done
```

Expected: seeds run idempotently. Verify:

```bash
docker exec supabase-db-speaklab-test psql -U postgres -d postgres -c "select count(*) as topics from public.topics; select count(*) as questions from public.questions;"
```

Expected: topics ≥3 (Part1 Hometown, Work + maybe Part2/Part3), questions ≥10.

---

### Task 6: Test env vars file `~/Documents/speaklab-test/.env.local`

**Files:**
- Create: `~/Documents/speaklab-test/.env.local` (gitignored).
- Modify: `~/Documents/speaklab/.env.example` (add `IS_TEST_ENV` doc).

- [ ] **Step 1: Build `.env.local` for test worktree**

Create `~/Documents/speaklab-test/.env.local`:

```
NEXT_PUBLIC_SUPABASE_URL=https://api-test.speaklab.vn
SUPABASE_URL=http://localhost:8100
NEXT_PUBLIC_SUPABASE_ANON_KEY=<ANON_KEY from Task 4 Step 2>
SUPABASE_SERVICE_ROLE_KEY=<SERVICE_ROLE_KEY from Task 4 Step 2>

OPENAI_API_KEY=<copy from ~/Documents/speaklab/.env.local OPENAI_API_KEY line>

ADMIN_EMAILS=nttung.182@gmail.com
INTERNAL_BASE_URL=http://localhost:3001
IS_TEST_ENV=true
```

Replace each `<...>` with the actual value. This file is in `.gitignore` (verify with `git -C ~/Documents/speaklab check-ignore .env.local` showing `.env.local`).

- [ ] **Step 2: Add `IS_TEST_ENV` to `.env.example`**

Edit `~/Documents/speaklab/.env.example`, append (after existing keys):

```
# Test env flag — set to 'true' only on test stack (~/Documents/speaklab-test)
IS_TEST_ENV=
```

- [ ] **Step 3: Commit `.env.example` change**

```bash
cd ~/Documents/speaklab
git checkout main
git add .env.example
git commit -m "docs(env): IS_TEST_ENV flag for test env stack"
```

---

### Task 7: Code change — `IS_TEST_ENV` flag → lower daily caps + skip Band 6/8 warmup

**Files:**
- Modify: `~/Documents/speaklab/src/lib/plan.ts` (add daily-limit + warmup-bands constants)
- Modify: `~/Documents/speaklab/src/app/api/practice/score/route.ts` (use constants)
- Modify: `~/Documents/speaklab/src/app/api/admin/warmup/route.ts` (use constants)

- [ ] **Step 1: Export constants from `plan.ts`**

In `~/Documents/speaklab/src/lib/plan.ts`, near the top (after the existing import line, before the `Plan` type), add:

```typescript
const IS_TEST_ENV = process.env.IS_TEST_ENV === "true";

export const DAILY_LIMITS = {
  free: IS_TEST_ENV ? 2 : 5,
  paid: IS_TEST_ENV ? 3 : 20,
} as const;

export const WARMUP_BANDS: ReadonlyArray<6 | 7 | 8> = IS_TEST_ENV ? [7] : [6, 7, 8];
```

- [ ] **Step 2: Update `practice/score/route.ts`**

Read `~/Documents/speaklab/src/app/api/practice/score/route.ts`. Find the line:

```typescript
    const dailyLimit = plan === "paid" ? 20 : 5;
```

Replace with:

```typescript
    const { DAILY_LIMITS } = await import("@/lib/plan");
    const dailyLimit = plan === "paid" ? DAILY_LIMITS.paid : DAILY_LIMITS.free;
```

(`getEffectivePlan, hasAccess` are already dynamically imported earlier — add `DAILY_LIMITS` to the same import or do it separately as shown. The separate dynamic import is fine because Node caches the module.)

Then find:

```typescript
    if (plan === "paid" && typeof newCount === "number" && newCount >= 20) {
```

Replace `20` with `DAILY_LIMITS.paid`:

```typescript
    if (plan === "paid" && typeof newCount === "number" && newCount >= DAILY_LIMITS.paid) {
```

(`DAILY_LIMITS` is in scope from the earlier import.)

- [ ] **Step 3: Update `admin/warmup/route.ts`**

Read `~/Documents/speaklab/src/app/api/admin/warmup/route.ts`. Find:

```typescript
  const results = await Promise.allSettled(
    [6, 7, 8].map(async (band) => {
```

Replace `[6, 7, 8]` with `WARMUP_BANDS`:

```typescript
  const { WARMUP_BANDS } = await import("@/lib/plan");
  const results = await Promise.allSettled(
    WARMUP_BANDS.map(async (band) => {
```

- [ ] **Step 4: Type-check**

```bash
cd ~/Documents/speaklab
pnpm exec tsc --noEmit
```

Expected: clean. If `WARMUP_BANDS.map(async (band) => ...)` causes a type narrowing complaint, cast `band` inside the callback to a tagged number: `const b: 6 | 7 | 8 = band;` — should not be needed because `ReadonlyArray<6 | 7 | 8>.map` infers correctly.

- [ ] **Step 5: Commit**

```bash
cd ~/Documents/speaklab
git checkout main
git add src/lib/plan.ts src/app/api/practice/score/route.ts src/app/api/admin/warmup/route.ts
git commit -m "feat(plan): IS_TEST_ENV → lower daily caps + Band-7-only warmup in test env"
```

---

### Task 8: PM2 process `speaklab-test` on port 3001

**Files:**
- Modify: `~/Documents/speaklab/ecosystem.config.cjs` (add second app)

- [ ] **Step 1: Replace `ecosystem.config.cjs` with two-app version**

Open `~/Documents/speaklab/ecosystem.config.cjs` and replace its entire contents with:

```javascript
module.exports = {
  apps: [
    {
      name: "speaklab",
      script: "node_modules/next/dist/bin/next",
      args: "start --port 3000",
      cwd: "/Users/server/Documents/speaklab",
      instances: 1,
      autorestart: true,
      watch: false,
      max_memory_restart: "1G",
      env: {
        NODE_ENV: "production",
        PORT: "3000",
      },
      error_file: "/Users/server/Documents/speaklab/.pm2/error.log",
      out_file: "/Users/server/Documents/speaklab/.pm2/out.log",
      time: true,
    },
    {
      name: "speaklab-test",
      script: "node_modules/next/dist/bin/next",
      args: "start --port 3001",
      cwd: "/Users/server/Documents/speaklab-test",
      instances: 1,
      autorestart: true,
      watch: false,
      max_memory_restart: "1G",
      env: {
        NODE_ENV: "production",
        PORT: "3001",
      },
      error_file: "/Users/server/Documents/speaklab-test/.pm2/error.log",
      out_file: "/Users/server/Documents/speaklab-test/.pm2/out.log",
      time: true,
    },
  ],
};
```

- [ ] **Step 2: Prepare test worktree's `.pm2` dir**

```bash
mkdir -p ~/Documents/speaklab-test/.pm2
```

- [ ] **Step 3: Merge `main` → `develop` so test worktree has all Phase 5 + Task 7 code**

```bash
cd ~/Documents/speaklab
git checkout main
git push origin main
git checkout develop
git merge main --no-ff -m "merge: main into develop for test env bootstrap"
git push origin develop
```

After this, `~/Documents/speaklab-test/` automatically reflects develop (same working tree). Verify:

```bash
cd ~/Documents/speaklab-test
git log -1 --oneline
```
Expected: the merge commit just made.

- [ ] **Step 4: Build test worktree with the new code**

```bash
cd ~/Documents/speaklab-test
pnpm install --frozen-lockfile
pnpm build 2>&1 | tail -10
```

Expected: build succeeds.

- [ ] **Step 5: Start test PM2 process**

```bash
cd ~/Documents/speaklab
pm2 start ecosystem.config.cjs --only speaklab-test
pm2 list
```

Expected: both `speaklab` and `speaklab-test` show `online`.

Test localhost:
```bash
sleep 5
curl -sS -o /dev/null -w "Test port 3001: %{http_code}\n" http://localhost:3001/
```
Expected: 200 or 307 (Next.js serves homepage/redirect to /signin).

- [ ] **Step 6: Persist PM2 state**

```bash
pm2 save
```

- [ ] **Step 7: Commit ecosystem config (on main, then propagate to develop)**

```bash
cd ~/Documents/speaklab
git checkout main
git add ecosystem.config.cjs
git commit -m "feat(pm2): add speaklab-test app on port 3001"
git push origin main

git checkout develop
git merge main --no-ff -m "merge: ecosystem config into develop"
git push origin develop
```

---

### Task 9: Cloudflared tunnel — add `test.speaklab.vn` + `api-test.speaklab.vn`

**Files:** None (Cloudflare dashboard config + DNS).

Per inspection, `~/.cloudflared/config.yml` does not exist → tunnel is managed via Cloudflare Zero Trust dashboard. Implementation adds 2 ingress rules + 2 DNS records via dashboard.

- [ ] **Step 1: Identify tunnel ID**

```bash
cloudflared tunnel list 2>&1 | head -10
```

Expected: a tunnel entry (probably named for speaklab). Note its ID (uuid format) and name.

- [ ] **Step 2: Add public hostname ingress in Zero Trust dashboard**

Go to https://one.dash.cloudflare.com/ → Networks → Tunnels → click your tunnel name → "Public Hostname" tab → "Add a public hostname".

Add **two new entries**:

1. **Test app:**
   - Subdomain: `test`
   - Domain: `speaklab.vn`
   - Service type: `HTTP`
   - URL: `localhost:3001`

2. **Test Supabase API:**
   - Subdomain: `api-test`
   - Domain: `speaklab.vn`
   - Service type: `HTTP`
   - URL: `localhost:8100`

Save each. Cloudflare auto-creates DNS CNAME records for both subdomains.

- [ ] **Step 3: Verify DNS resolves**

Wait ~30s. Then:

```bash
dig +short test.speaklab.vn
dig +short api-test.speaklab.vn
```

Expected: CNAME chain ending at a `<uuid>.cfargotunnel.com` entry.

- [ ] **Step 4: Smoke test public URLs**

```bash
curl -sS -o /dev/null -w "test.speaklab.vn: %{http_code}\n" https://test.speaklab.vn/
curl -sS -o /dev/null -w "api-test.speaklab.vn: %{http_code}\n" https://api-test.speaklab.vn/
```

Expected: 200/307 for the first (Next.js test serving), 404 for the second (Kong root returns 404, indicating it's reachable). If 502: wait 1–2 min for DNS propagation and retry.

---

### Task 10: Deploy script + full workflow validation

**Files:**
- Create: `~/Documents/speaklab/scripts/deploy.sh`

- [ ] **Step 1: Write `deploy.sh`**

Create `~/Documents/speaklab/scripts/deploy.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

ENV="${1:?Usage: deploy.sh <prod|test>}"
case "$ENV" in
  prod)
    WORKTREE=~/Documents/speaklab
    BRANCH=main
    PM2_NAME=speaklab
    ;;
  test)
    WORKTREE=~/Documents/speaklab-test
    BRANCH=develop
    PM2_NAME=speaklab-test
    ;;
  *)
    echo "Unknown env: $ENV"
    exit 1
    ;;
esac

SCRIPT_DIR=$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)

echo "[$ENV] Deploying $BRANCH → $WORKTREE"

cd "$WORKTREE"
git fetch origin
git checkout "$BRANCH"
git reset --hard "origin/$BRANCH"

pnpm install --frozen-lockfile

if ! pnpm build; then
  echo "Build failed — keeping old PM2 process running."
  exit 1
fi

bash "$SCRIPT_DIR/apply-migrations.sh" "$ENV"

if pm2 list 2>/dev/null | grep -q "$PM2_NAME"; then
  pm2 restart "$PM2_NAME"
else
  pm2 start "$SCRIPT_DIR/../ecosystem.config.cjs" --only "$PM2_NAME"
fi

pm2 save

echo "[$ENV] deployed."
```

```bash
chmod +x ~/Documents/speaklab/scripts/deploy.sh
```

- [ ] **Step 2: Smoke test on TEST first**

Trigger a trivial change on `develop`:

```bash
cd ~/Documents/speaklab
git checkout develop
echo "" >> README.md
git commit -am "test(deploy): trigger test deploy smoke"
git push origin develop
```

Then deploy:

```bash
./scripts/deploy.sh test
```

Expected: pulls develop, builds, applies 0 new migrations, restarts speaklab-test. Output ends with `[test] deployed.`

Verify:

```bash
sleep 5
curl -sS -o /dev/null -w "test.speaklab.vn: %{http_code}\n" https://test.speaklab.vn/
```
Expected: 200 or 307.

- [ ] **Step 3: Smoke test on PROD**

```bash
cd ~/Documents/speaklab
git checkout main
git merge develop --no-ff -m "merge: deploy smoke into main"
git push origin main

./scripts/deploy.sh prod
```

Expected: `[prod] deployed.`. Verify:

```bash
sleep 5
curl -sS -o /dev/null -w "speaklab.vn: %{http_code}\n" https://speaklab.vn/
curl -sS -o /dev/null -w "speaklab.vn/pricing: %{http_code}\n" https://speaklab.vn/pricing
```
Expected: 200 for both.

- [ ] **Step 4: Commit deploy script (on main → propagate to develop)**

```bash
cd ~/Documents/speaklab
git checkout main
git add scripts/deploy.sh
git commit -m "feat(scripts): deploy.sh <prod|test> with migration + PM2 restart"
git push origin main

git checkout develop
git merge main --no-ff -m "merge: deploy.sh into develop"
git push origin develop
```

- [ ] **Step 5: Final summary**

```bash
echo "============================="
echo "TEST ENV READY"
echo "============================="
echo "Prod    : https://speaklab.vn"
echo "Test    : https://test.speaklab.vn"
echo "ProdAPI : https://api.speaklab.vn"
echo "TestAPI : https://api-test.speaklab.vn"
echo ""
echo "Daily workflow:"
echo "  git checkout develop && ... && git push origin develop"
echo "  on Mac mini: ./scripts/deploy.sh test"
echo "  verify test.speaklab.vn"
echo "  git checkout main && git merge develop && git push origin main"
echo "  on Mac mini: ./scripts/deploy.sh prod"
echo ""
pm2 list
docker ps --format "table {{.Names}}\t{{.Status}}" | grep -E "(speaklab|supabase)" | head
```

Expected: both PM2 apps `online`; ~26 containers up (13 prod + 13 test) with `supabase-db-speaklab` and `supabase-db-speaklab-test` both healthy.

---

## Test Env Done — what's next

**Operational notes** (reminders, not new tasks):
- After Mac reboot, `pm2 startup` + `pm2 save` from Task 1 ensures both processes auto-restart. Supabase containers auto-restart via Docker daemon (verify `restart: unless-stopped` in compose files).
- For each new migration: write file in `supabase/migrations/`, push develop, run `./scripts/deploy.sh test` on Mac mini, verify, merge to main, run `./scripts/deploy.sh prod`.

## Out of scope

- Auto-deploy via webhook / post-receive hook (defer; manual `./scripts/deploy.sh` is fine for solo dev).
- GitHub webhook → Mac mini auto-deploy.
- Anonymized nightly data dump prod → test.
- Per-env logging/observability (Sentry, Datadog).
- Cron monitoring of `ai_cost_usd` daily.
- Local `~/.cloudflared/config.yml` migration (Zero Trust dashboard works).
- Multi-developer / PR review workflow.
- Reset trial flow / admin tool to flip user plan.
- `pm2-logrotate` for growing logs.
- Backup script for test DB.
