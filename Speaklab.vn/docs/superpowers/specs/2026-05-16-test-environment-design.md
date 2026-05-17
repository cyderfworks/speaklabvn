# SpeakLab.vn — Two-Environment (Prod + Test) Design Spec

**Version:** 1.0
**Date:** 2026-05-16
**Status:** Approved for implementation planning
**Author:** Tùng Anh (PM/Founder) + Claude (engineering brainstorm)
**Related:** `2026-04-29-speaklab-design.md` (main product spec), Phase 5 commit `81dae78`

---

## 1. Mục tiêu

Tách hoàn toàn 2 môi trường để dev/test feature mới + fix bug an toàn:

- **Production**: `speaklab.vn` + `api.speaklab.vn` (hiện tại, không đổi)
- **Test**: `test.speaklab.vn` + `api-test.speaklab.vn` (mới)

Quy trình: feature branch → merge `develop` → auto-deploy test → verify → merge `main` → auto-deploy prod.

**Định nghĩa "Done":**
- Push `develop` → trong 60s `test.speaklab.vn` reflect change.
- Push `main` → trong 60s `speaklab.vn` reflect change.
- Test DB hoàn toàn tách biệt với prod DB (users, attempts, audio storage).
- Migration apply lên test trước, verify, mới apply lên prod.
- OpenAI cost trong test bị cap thấp hơn prod để tránh feedback loop tốn budget.

---

## 2. Architecture

### 2.1 Topology

```
                       ┌──── Cloudflared tunnel ───┐
                       │                            │
   speaklab.vn ────────┼─── localhost:3000  ────── speaklab (PM2)
   api.speaklab.vn ────┼─── localhost:8000  ────── supabase-kong (prod stack)
                       │                            ↑
                       │                       ┌────┴─────────────────────────┐
                       │                       │ Supabase PROD docker-compose │
                       │                       │ db:5432 / kong:8000 / auth   │
                       │                       │ Container suffix: (none)     │
                       │                       │ Volume: prod-data            │
                       │                       └──────────────────────────────┘
                       │
   test.speaklab.vn ───┼─── localhost:3001  ────── speaklab-test (PM2)
   api-test.speaklab.vn┼─── localhost:8100  ────── supabase-kong-test
                       │                            ↑
                       │                       ┌────┴─────────────────────────┐
                       │                       │ Supabase TEST docker-compose │
                       │                       │ db:5532 / kong:8100 / auth   │
                       │                       │ Container suffix: -test       │
                       │                       │ Volume: test-data             │
                       └───────────────────────└──────────────────────────────┘

   Mac mini M4 (single host, two stacks side-by-side)
```

### 2.2 Locations on disk

| Component | Production | Test |
|---|---|---|
| Code worktree | `~/Documents/speaklab/` (branch `main`) | `~/Documents/speaklab-test/` (branch `develop`, git worktree) |
| Supabase compose | `/Volumes/Server SSD/supabase/docker/` | `/Volumes/Server SSD/supabase/docker-test/` (copy of prod, ports +100) |
| Env file | `~/Documents/speaklab/.env.local` | `~/Documents/speaklab-test/.env.local` |
| PM2 process name | `speaklab` | `speaklab-test` |
| Next.js port | 3000 | 3001 |

### 2.3 Port offset (+100 for test)

| Service | Prod port | Test port |
|---|---|---|
| Next.js | 3000 | 3001 |
| Supabase Postgres | 5432 | 5532 |
| Supabase Kong (REST/Auth gateway) | 8000 | 8100 |
| Supabase Auth (gotrue) | 9999 | 9099 |
| Supabase Studio | 3000 (internal) | 3100 |
| Supabase Storage | 5000 | 5100 |
| Supabase Realtime | 4000 | 4100 |

### 2.4 Shared resources

- **OpenAI API key**: same key cho cả 2 env. Layer 1 (app-level cap) + Layer 2 (OpenAI monthly hard cap) bảo vệ. Xem §5.
- **Mac mini M4**: same host. Resource cost của test stack: ~800MB RAM + 1 PM2 process. M4 dư sức.
- **Cloudflared tunnel**: same tunnel ID, thêm 2 ingress hostname.

---

## 3. Git workflow

### 3.1 Branches

- `main` → production. Luôn xanh. Chỉ nhận merge từ `develop` sau khi test pass.
- `develop` → test environment. Work-in-progress branch. Có thể fail E2E.
- `feat/*`, `fix/*` → feature branches. PR vào `develop`. Optional cho solo dev — có thể commit thẳng `develop` cũng được.

### 3.2 Quy trình hàng ngày

```
1. git checkout develop && git pull origin develop
2. (option A: feature branch) git checkout -b feat/phase-6-landing
   (option B: thẳng develop) ... code ...
3. git commit -am "feat(...)"
4. git push origin develop        ← trigger TEST deploy
5. Browser: mở test.speaklab.vn, verify thủ công + chạy `pnpm e2e`
6. Test OK → git checkout main && git merge develop --no-ff
7. git push origin main           ← trigger PROD deploy
```

### 3.3 Deploy automation

**Sẽ standardize bằng `post-receive` hook trên bare git remote (Mac mini).** Implementation phải kiểm tra setup hiện tại trước khi viết hook mới — nếu đang manual `pm2 restart` sau push, thay bằng hook.

Skeleton:

```bash
#!/usr/bin/env bash
# ~/git/speaklab.git/hooks/post-receive
while read oldrev newrev refname; do
  branch=${refname#refs/heads/}
  case "$branch" in
    main)
      WORKTREE=~/Documents/speaklab
      PM2_NAME=speaklab
      ENV_TAG=prod
      ;;
    develop)
      WORKTREE=~/Documents/speaklab-test
      PM2_NAME=speaklab-test
      ENV_TAG=test
      ;;
    *)
      continue ;;
  esac
  cd "$WORKTREE"
  git fetch origin
  git reset --hard "origin/$branch"
  pnpm install --frozen-lockfile
  pnpm build || { echo "BUILD FAILED ($ENV_TAG)"; continue; }
  bash scripts/apply-migrations.sh "$ENV_TAG"
  pm2 restart "$PM2_NAME"
done
```

**Build failures**: nếu `pnpm build` fail, hook bỏ qua restart → PM2 vẫn serve build cũ. An toàn cho prod.

---

## 4. Migrations strategy

### 4.1 Single source of truth

Migration files luôn nằm trong git tại `~/Documents/speaklab/supabase/migrations/*.sql` (đã có 005 hiện tại). Không phân biệt prod/test trong file.

### 4.2 Apply script

Viết `scripts/apply-migrations.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
ENV="${1:?Usage: apply-migrations.sh <prod|test>}"
case "$ENV" in
  prod) CONTAINER=supabase-db-speaklab ;;
  test) CONTAINER=supabase-db-speaklab-test ;;
  *)    echo "Unknown env: $ENV"; exit 1 ;;
esac

# Tracking table
docker exec -i "$CONTAINER" psql -U postgres -d postgres -c "
  create table if not exists public._migrations(
    filename text primary key,
    applied_at timestamptz default now()
  );
" >/dev/null

# Apply in alphabetical order
for f in supabase/migrations/*.sql; do
  name=$(basename "$f")
  exists=$(docker exec -i "$CONTAINER" psql -U postgres -d postgres -tA \
    -c "select 1 from public._migrations where filename='$name';" || true)
  if [ -z "$exists" ]; then
    echo "[$ENV] Applying $name..."
    docker exec -i "$CONTAINER" psql -U postgres -d postgres < "$f"
    docker exec -i "$CONTAINER" psql -U postgres -d postgres \
      -c "insert into public._migrations(filename) values ('$name');"
  fi
done
echo "[$ENV] Migrations up to date."
```

### 4.3 Bootstrap mới của test DB

Khi setup test stack lần đầu, test DB rỗng → script sẽ apply tất cả 5 migrations từ đầu. Đây là cách verify rằng migrations 001–005 thực sự reproducible (không phụ thuộc data hiện có).

### 4.4 Bootstrap track-only cho prod

Prod DB đã có schema (migrations 001–005 đã apply manual). Khi triển khai script lần đầu cho prod, cần "backfill" `_migrations` table — mark tất cả 5 file là already applied. Script wrapper one-shot:

```bash
docker exec -i supabase-db-speaklab psql -U postgres -d postgres <<EOF
create table if not exists public._migrations(filename text primary key, applied_at timestamptz default now());
insert into public._migrations(filename) values
  ('2026-05-05-001_profiles.sql'),
  ('2026-05-06-002_question_bank.sql'),
  ('2026-05-08-003_attempts_scoring.sql'),
  ('2026-05-09-004_mock_tests.sql'),
  ('2026-05-15-005_daily_usage.sql')
on conflict do nothing;
EOF
```

### 4.5 Edge cases

- **Migration sai trên test**: fix file, push `develop` lại → script chạy lại (idempotent SQL nhờ `create ... if not exists` v.v. — current migrations đã theo style này). Nếu cần wipe test DB: `docker compose -f docker-test/docker-compose.yml down -v && docker compose ... up -d && ./scripts/apply-migrations.sh test`.
- **Migration phá schema**: nếu một migration làm hỏng test → KHÔNG được merge `develop` vào `main`. Đây là điểm gate quan trọng nhất của test env.
- **Out of order**: nếu hai dev viết 2 migration song song với cùng số thứ tự — solo dev không gặp. Defer.

---

## 5. OpenAI cost guardrails

### 5.1 Layer 1 — app-level cap

Env var `IS_TEST_ENV=true` chỉ set ở test env. Trong `src/lib/plan.ts` (hoặc constants file), define:

```typescript
const IS_TEST = process.env.IS_TEST_ENV === "true";
export const FREE_DAILY = IS_TEST ? 2 : 5;
export const PAID_DAILY = IS_TEST ? 3 : 20;
```

Sửa `src/app/api/practice/score/route.ts` để dùng `FREE_DAILY` / `PAID_DAILY` thay vì hard-code 5/20.

Sửa `src/app/api/admin/warmup/route.ts` để skip band 6+8 khi `IS_TEST=true` (chỉ generate band 7 — giảm 67% OpenAI cost cho warmup).

### 5.2 Layer 2 — OpenAI dashboard hard cap

Set monthly hard cap trên https://platform.openai.com/account/limits. Ví dụ $50/month combined cho cả 2 env. Khi vượt, OpenAI ngắt key — failsafe cuối cùng.

### 5.3 Out of scope

- Tách 2 OpenAI key riêng (đã loại khỏi scope ở Q&A).
- Cron monitoring `ai_cost_usd` daily → email alert. Defer phase sau.

---

## 6. Test env env vars

`~/Documents/speaklab-test/.env.local`:

```
# Supabase (test stack)
NEXT_PUBLIC_SUPABASE_URL=https://api-test.speaklab.vn
SUPABASE_URL=http://localhost:8100
NEXT_PUBLIC_SUPABASE_ANON_KEY=<test JWT anon>
SUPABASE_SERVICE_ROLE_KEY=<test JWT service-role>

# OpenAI (same key as prod, cap by Layer 1+2)
OPENAI_API_KEY=<same as prod>

# Admin gate
ADMIN_EMAILS=nttung.182@gmail.com

# Internal fetch base
INTERNAL_BASE_URL=http://localhost:3001

# Test-env flag (drives cost cap behavior)
IS_TEST_ENV=true
```

JWT secrets cho test phải khác prod (generate fresh) — không tái dùng prod JWT secret kẻo test sessions valid trên prod.

---

## 7. Implementation chunks (high-level)

Plan chi tiết viết bằng `superpowers:writing-plans` ở bước tiếp. Đây là phác thảo:

| # | Chunk | Output |
|---|---|---|
| 1 | Inspect & document hiện trạng | Liệt kê `docker ps`, `pm2 list`, `~/.cloudflared/config.yml`, git hooks hiện có. Backup. |
| 2 | Tạo `develop` branch + git worktree | `git branch develop && git worktree add ~/Documents/speaklab-test develop` |
| 3 | Tạo `docker-test` Supabase stack | Copy folder, sửa ports/container names/volume names, generate fresh JWT, `docker compose up -d` |
| 4 | Viết `scripts/apply-migrations.sh` + bootstrap | Backfill `_migrations` cho prod, apply từ đầu cho test |
| 5 | Setup PM2 test process | Sửa `ecosystem.config.cjs` thêm app `speaklab-test` port 3001 |
| 6 | Cloudflared tunnel ingress | Thêm `test.speaklab.vn` + `api-test.speaklab.vn` vào tunnel config + DNS CNAME |
| 7 | Code thay đổi: `IS_TEST_ENV` flag + cost caps | Sửa `plan.ts`, `practice/score/route.ts`, `admin/warmup/route.ts`. Thêm vào `.env.example`. |
| 8 | Deploy automation: `post-receive` hook | Standardize cách push triggers deploy |
| 9 | Verify + doc README | Smoke `test.speaklab.vn` + `speaklab.vn`. Cập nhật README workflow develop→main. |

---

## 8. Risks & Mitigations

| Risk | Severity | Mitigation |
|---|---|---|
| Test JWT secret leak ảnh hưởng prod | High | Generate JWT secrets độc lập, không tái dùng prod values. |
| Mac mini chạy 2 Supabase stack cùng lúc OOM | Medium | M4 16GB+ dư sức cho ~26 container. Monitor `docker stats` ban đầu. |
| Test env không cô lập network → audio Storage gọi prod Supabase | Medium | `.env.test` set `SUPABASE_URL=http://localhost:8100`. Test riêng path mỗi env vars trước khi go live. |
| Migration breaking — admin merge `develop` → `main` mà chưa test | Medium | Discipline: bắt buộc verify test.speaklab.vn trước merge. Document trong README. |
| Cloudflared single point of failure cho cả 2 env | Low | Same tunnel, same risk profile như prod đang chạy. Acceptable. |
| `pm2 restart` mid-request crashes user attempts | Low | Hiếm, user retry. Defer zero-downtime deploy. |
| Test DB grows large vì E2E spam users | Low | Periodic cleanup: `delete from auth.users where email like '%@speaklab.test'`. |
| OpenAI feedback loop trong test đốt budget | Medium | Layer 1 (app cap) + Layer 2 (OpenAI hard cap) đã handle. |
| Migration đã apply trên prod manual, script không biết → re-apply gây error | Medium | Bootstrap step 4.4 backfill `_migrations` cho prod trước khi run script lần đầu. |

---

## 9. Out of Scope

- Sync data prod → test (anonymized snapshot). Defer.
- 3-tier (dev / staging / prod) — chỉ 2-tier.
- Multi-developer workflow / GitHub PR-based deploy.
- Zero-downtime deploy (blue-green).
- Tách 2 OpenAI key.
- Per-env logging/observability tools (datadog, sentry).
- Auto-rollback on E2E failure.
- Migrations using Prisma migrate / drizzle-kit / Supabase CLI — keep raw SQL.

---

## 10. Approval

- ✅ User approved Section 1 architecture overview (port offset +100, test.speaklab.vn domain)
- ✅ User approved Section 2 git workflow (develop→test, main→prod)
- ✅ User approved Section 3 migrations strategy (`_migrations` table + apply-migrations.sh)
- ✅ User approved Section 4 OpenAI cost cap (Layer 1 app cap + Layer 2 dashboard)
- ✅ User approved Section 5 setup overview (9 chunks)
- ⏳ User reviews this spec doc → confirm để tiếp tục writing-plans
