# SpeakLab.vn — Phase 0 Setup Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build Next.js 15 + Tailwind + shadcn/ui foundation for SpeakLab.vn, connect to existing Supabase self-hosted instance, deploy via PM2 + Cloudflared tunnel to `speaklab.vn`, push initial code to GitHub.

**Architecture:** Single Next.js full-stack app (App Router) at `~/Documents/speaklab/`. PM2 keeps the Node process alive at `localhost:3000` on Mac mini M4. Cloudflared tunnel routes `speaklab.vn` traffic to that port. Supabase client uses existing self-hosted instance at `api.tunganhielts.cloud`. No Vercel.

**Tech Stack:** Next.js 15 (App Router) · TypeScript · Tailwind CSS v4 · shadcn/ui · `@supabase/ssr` · `@supabase/supabase-js` · pnpm · PM2 · Cloudflared · GitHub.

**Spec:** `~/Downloads/Speaklab.vn/docs/superpowers/specs/2026-04-29-speaklab-design.md`

**Prerequisites verified on Mac mini:** Node v25.9.0 ✅ · pnpm 10.33.2 ✅ · cloudflared 2026.3.0 ✅ · gh CLI 2.90 ✅ · PM2 ❌ (installed in Task 6).

**Phase 0 Definition of Done:**
- ✅ App boots at `http://localhost:3000` showing brand-colored "SpeakLab" hero
- ✅ `/api/health` returns `{ ok: true, db: "connected", time: <ISO> }`
- ✅ PM2 keeps Next.js running, auto-restarts on crash
- ✅ `https://speaklab.vn` returns same page
- ✅ Playwright smoke test passes
- ✅ Initial commit pushed to GitHub `nttung-182/speaklab` (private)

---

### Task 1: Initialize Next.js 15 project

**Files:**
- Create: `~/Documents/speaklab/` (entire scaffold from create-next-app)

- [ ] **Step 1: Verify location available**

```bash
ls -d ~/Documents/speaklab 2>&1 || echo "ok-not-exists"
```
Expected: `ok-not-exists`

- [ ] **Step 2: Run create-next-app non-interactive**

```bash
cd ~/Documents
pnpm create next-app@latest speaklab \
  --typescript --tailwind --app --eslint --src-dir \
  --import-alias "@/*" --use-pnpm --no-turbopack
```
Expected: scaffold completes, `~/Documents/speaklab/` populated.

- [ ] **Step 3: Boot dev server in background and verify**

```bash
cd ~/Documents/speaklab
pnpm dev > /tmp/speaklab-dev.log 2>&1 &
DEV_PID=$!
sleep 5
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:3000
kill $DEV_PID
```
Expected: `200`

- [ ] **Step 4: Set git identity (project-local) — REQUIRED per user memory**

```bash
cd ~/Documents/speaklab
git config user.email "nttung.182@gmail.com"
git config user.name "Nguyễn Tùng Anh"
git config user.email   # verify
```
Expected: `nttung.182@gmail.com`

- [ ] **Step 5: Initial commit**

```bash
cd ~/Documents/speaklab
git add -A
git commit -m "chore: scaffold Next.js 15 + TS + Tailwind v4"
```

---

### Task 2: Brand color palette in Tailwind

**Files:**
- Modify: `~/Documents/speaklab/src/app/globals.css`
- Modify: `~/Documents/speaklab/src/app/page.tsx`

- [ ] **Step 1: Add brand CSS vars to globals.css**

Open `src/app/globals.css`. Replace entire file content with:

```css
@import "tailwindcss";

@theme {
  --color-brand-violet: #7C3AED;
  --color-brand-teal: #14B8A6;
  --color-brand-rose: #F43F5E;
  --color-brand-navy: #1E1B4B;
  --color-brand-bg: #F8FAFC;
  --color-brand-amber: #F59E0B;
}

body {
  background: var(--color-brand-bg);
  color: var(--color-brand-navy);
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Inter", sans-serif;
}
```

- [ ] **Step 2: Replace homepage with branded hero**

Open `src/app/page.tsx`. Replace entire file content with:

```tsx
export default function Home() {
  return (
    <main className="min-h-screen flex items-center justify-center p-6">
      <div className="bg-white rounded-2xl border border-slate-200 p-12 max-w-md text-center shadow-sm">
        <div className="inline-flex items-center gap-2 mb-4">
          <span className="w-10 h-10 rounded-lg bg-gradient-to-br from-brand-violet to-brand-teal flex items-center justify-center overflow-hidden">
            <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png" alt="SpeakLab" className="w-7 h-7 object-contain" />
          </span>
          <span className="text-2xl font-bold text-brand-navy">SpeakLab</span>
        </div>
        <h1 className="text-3xl font-bold text-brand-navy mb-2">
          Luyện IELTS Speaking với AI
        </h1>
        <p className="text-slate-500">
          Đề mới hàng tháng · Sample Band 6/7/8 · AI chấm 4 tiêu chí band IELTS
        </p>
        <div className="mt-6 flex gap-2 justify-center">
          <span className="px-3 py-1 bg-brand-violet/10 text-brand-violet rounded-full text-xs font-semibold">
            14 ngày dùng thử miễn phí
          </span>
        </div>
      </div>
    </main>
  );
}
```

- [ ] **Step 3: Verify colors render**

```bash
cd ~/Documents/speaklab
pnpm dev > /tmp/speaklab-dev.log 2>&1 &
DEV_PID=$!
sleep 5
curl -s http://localhost:3000 | grep -c "SpeakLab\|brand-violet\|microphone_3d"
kill $DEV_PID
```
Expected: `>= 3`

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab
git add -A
git commit -m "feat: add brand palette and hero homepage"
```

---

### Task 3: Setup shadcn/ui

**Files:**
- Create: `~/Documents/speaklab/components.json`
- Create: `~/Documents/speaklab/src/lib/utils.ts`
- Create: `~/Documents/speaklab/src/components/ui/button.tsx` (via CLI)
- Create: `~/Documents/speaklab/src/components/ui/card.tsx` (via CLI)
- Create: `~/Documents/speaklab/src/components/ui/tabs.tsx` (via CLI)

- [ ] **Step 1: Init shadcn/ui non-interactive**

```bash
cd ~/Documents/speaklab
pnpm dlx shadcn@latest init -y --base-color slate --src-dir
```
Expected: creates `components.json`, `src/lib/utils.ts`, updates `globals.css` with shadcn tokens.

- [ ] **Step 2: Install Button, Card, Tabs (3 components dùng nhiều nhất)**

```bash
cd ~/Documents/speaklab
pnpm dlx shadcn@latest add button card tabs
```
Expected: 3 files created under `src/components/ui/`.

- [ ] **Step 3: Verify shadcn Button renders**

Modify `src/app/page.tsx` — replace the `<span>` pill at the bottom with shadcn Button:

```tsx
import { Button } from "@/components/ui/button";
```

(Add at top of file.) Then replace the trial pill block with:

```tsx
        <div className="mt-6 flex gap-2 justify-center">
          <Button>Bắt đầu dùng thử 14 ngày</Button>
        </div>
```

- [ ] **Step 4: Smoke test**

```bash
cd ~/Documents/speaklab
pnpm dev > /tmp/speaklab-dev.log 2>&1 &
DEV_PID=$!
sleep 5
curl -s http://localhost:3000 | grep -c "Bắt đầu dùng thử"
kill $DEV_PID
```
Expected: `>= 1`

- [ ] **Step 5: Commit**

```bash
cd ~/Documents/speaklab
git add -A
git commit -m "feat: install shadcn/ui (Button, Card, Tabs)"
```

---

### Task 4: Supabase client + env

**Files:**
- Create: `~/Documents/speaklab/.env.example`
- Create: `~/Documents/speaklab/.env.local` (gitignored)
- Create: `~/Documents/speaklab/src/lib/supabase/client.ts`
- Create: `~/Documents/speaklab/src/lib/supabase/server.ts`
- Modify: `~/Documents/speaklab/.gitignore`

- [ ] **Step 1: Install Supabase packages**

```bash
cd ~/Documents/speaklab
pnpm add @supabase/ssr @supabase/supabase-js
```

- [ ] **Step 2: Create .env.example template**

Create `~/Documents/speaklab/.env.example`:

```bash
# Supabase self-hosted (api.tunganhielts.cloud)
NEXT_PUBLIC_SUPABASE_URL=https://api.tunganhielts.cloud
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=

# OpenAI
OPENAI_API_KEY=

# App
NEXT_PUBLIC_APP_URL=https://speaklab.vn
```

- [ ] **Step 3: Create .env.local with real values**

User must obtain anon key from existing Supabase Studio (`https://api.tunganhielts.cloud`) → Settings → API. Copy `.env.example` → `.env.local`, fill in actual values.

```bash
cp ~/Documents/speaklab/.env.example ~/Documents/speaklab/.env.local
# Then edit .env.local with real ANON_KEY, SERVICE_ROLE_KEY, OPENAI_API_KEY
```

(For OPENAI_API_KEY: use any test key for now, or leave blank — Phase 0 doesn't call OpenAI yet.)

- [ ] **Step 4: Verify .env.local is gitignored**

```bash
cd ~/Documents/speaklab
grep -q "^.env.local$\|^.env\*\.local$" .gitignore && echo "OK" || echo "ADD"
```
Expected: `OK` (Next.js scaffold already adds it). If `ADD`, append `.env*.local` to `.gitignore`.

- [ ] **Step 5: Create browser client**

Create `~/Documents/speaklab/src/lib/supabase/client.ts`:

```typescript
import { createBrowserClient } from "@supabase/ssr";

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  );
}
```

- [ ] **Step 6: Create server client (cookies-aware)**

Create `~/Documents/speaklab/src/lib/supabase/server.ts`:

```typescript
import { createServerClient } from "@supabase/ssr";
import { cookies } from "next/headers";

export async function createClient() {
  const cookieStore = await cookies();
  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll();
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            );
          } catch {
            // Server Component — write happens later in middleware
          }
        },
      },
    }
  );
}
```

- [ ] **Step 7: Commit**

```bash
cd ~/Documents/speaklab
git add -A
git commit -m "feat: Supabase client (browser + server) + env template"
```

---

### Task 5: Health check API + smoke test (TDD)

**Files:**
- Create: `~/Documents/speaklab/src/app/api/health/route.ts`
- Create: `~/Documents/speaklab/e2e/smoke.spec.ts`
- Create: `~/Documents/speaklab/playwright.config.ts`
- Modify: `~/Documents/speaklab/package.json` (add e2e script)

- [ ] **Step 1: Install Playwright**

```bash
cd ~/Documents/speaklab
pnpm add -D @playwright/test
pnpm exec playwright install chromium
```

- [ ] **Step 2: Write failing E2E smoke test FIRST (TDD)**

Create `~/Documents/speaklab/e2e/smoke.spec.ts`:

```typescript
import { test, expect } from "@playwright/test";

test("homepage shows SpeakLab brand", async ({ page }) => {
  await page.goto("http://localhost:3000");
  await expect(page.getByText("SpeakLab")).toBeVisible();
  await expect(page.getByText("Luyện IELTS Speaking với AI")).toBeVisible();
  await expect(page.getByRole("button", { name: /Bắt đầu dùng thử/ })).toBeVisible();
});

test("/api/health returns ok with db connected", async ({ request }) => {
  const res = await request.get("http://localhost:3000/api/health");
  expect(res.status()).toBe(200);
  const json = await res.json();
  expect(json.ok).toBe(true);
  expect(json.db).toBe("connected");
  expect(typeof json.time).toBe("string");
});
```

- [ ] **Step 3: Create Playwright config**

Create `~/Documents/speaklab/playwright.config.ts`:

```typescript
import { defineConfig } from "@playwright/test";

export default defineConfig({
  testDir: "./e2e",
  fullyParallel: false,
  retries: 0,
  use: { baseURL: "http://localhost:3000" },
  webServer: {
    command: "pnpm dev",
    url: "http://localhost:3000",
    timeout: 30_000,
    reuseExistingServer: false,
  },
});
```

- [ ] **Step 4: Add e2e script to package.json**

Open `package.json`, add to `"scripts"`:

```json
"e2e": "playwright test"
```

- [ ] **Step 5: Run test — should FAIL on /api/health (route not exists)**

```bash
cd ~/Documents/speaklab
pnpm e2e
```
Expected: 1 pass (homepage), 1 fail (health endpoint 404).

- [ ] **Step 6: Implement /api/health route**

Create `~/Documents/speaklab/src/app/api/health/route.ts`:

```typescript
import { createClient } from "@/lib/supabase/server";
import { NextResponse } from "next/server";

export async function GET() {
  try {
    const supabase = await createClient();
    // Smoke check — call auth.getSession to verify Supabase reachable
    const { error } = await supabase.auth.getSession();
    if (error) throw error;

    return NextResponse.json({
      ok: true,
      db: "connected",
      time: new Date().toISOString(),
    });
  } catch (err) {
    return NextResponse.json(
      {
        ok: false,
        db: "error",
        error: err instanceof Error ? err.message : String(err),
      },
      { status: 500 }
    );
  }
}
```

- [ ] **Step 7: Re-run test — should PASS both**

```bash
cd ~/Documents/speaklab
pnpm e2e
```
Expected: 2 passed, 0 failed.

- [ ] **Step 8: Commit**

```bash
cd ~/Documents/speaklab
git add -A
git commit -m "feat: /api/health endpoint + Playwright smoke tests"
```

---

### Task 6: Install + configure PM2

**Files:**
- Create: `~/Documents/speaklab/ecosystem.config.cjs`
- Modify: `~/Documents/speaklab/.gitignore` (add `.pm2/`)
- (System-level: pm2 installed globally, pm2 startup configured)

- [ ] **Step 1: Install PM2 globally**

```bash
pnpm add -g pm2
pm2 -v
```
Expected: version string (e.g. `5.4.x`).

- [ ] **Step 2: Build production bundle first (PM2 runs build, not dev)**

```bash
cd ~/Documents/speaklab
pnpm build
```
Expected: `.next/` directory created, no errors.

- [ ] **Step 3: Create ecosystem.config.cjs**

Create `~/Documents/speaklab/ecosystem.config.cjs`:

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
  ],
};
```

- [ ] **Step 4: Start under PM2**

```bash
cd ~/Documents/speaklab
pm2 start ecosystem.config.cjs
pm2 list
```
Expected: `speaklab` process status `online`.

- [ ] **Step 5: Verify HTTP works under PM2**

```bash
sleep 3
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:3000
curl -s http://localhost:3000/api/health | head -c 200
```
Expected: `200` and JSON `{"ok":true,...}`.

- [ ] **Step 6: Test auto-restart**

```bash
pm2 stop speaklab
pm2 start speaklab
sleep 3
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:3000
```
Expected: `200` again after restart.

- [ ] **Step 7: Save PM2 process list + enable startup**

```bash
pm2 save
pm2 startup
```
PM2 prints a `sudo` command — copy it and run it (one-time, gives PM2 permission to start at boot).

- [ ] **Step 8: Append .pm2 to gitignore**

Edit `~/Documents/speaklab/.gitignore`, add at end:

```
# PM2 logs
.pm2/
```

- [ ] **Step 9: Commit**

```bash
cd ~/Documents/speaklab
git add ecosystem.config.cjs .gitignore
git commit -m "ops: PM2 ecosystem config + startup hook"
```

---

### Task 7: Cloudflared tunnel route for speaklab.vn

**Files:**
- Modify: `~/.cloudflared/config.yml` (system-level — NOT in repo)
- Create: `~/Documents/speaklab/docs/ops/cloudflared-routes.md`
- (Cloudflare Dashboard: DNS CNAME for speaklab.vn → tunnel UUID)

- [ ] **Step 1: Locate existing Cloudflared config**

```bash
ls -la ~/.cloudflared/
cat ~/.cloudflared/config.yml 2>&1 | head -30
```
Expected: see existing tunnel UUID + ingress rules for `api.tunganhielts.cloud` etc.

- [ ] **Step 2: Add ingress rule for speaklab.vn**

Edit `~/.cloudflared/config.yml`. Find the `ingress:` block. Add **at the top** of the ingress list (must come before any catch-all 404):

```yaml
  - hostname: speaklab.vn
    service: http://localhost:3000
  - hostname: www.speaklab.vn
    service: http://localhost:3000
```

- [ ] **Step 3: Validate config syntax**

```bash
cloudflared tunnel ingress validate
```
Expected: `Validating rules from /Users/server/.cloudflared/config.yml ... OK`

- [ ] **Step 4: Add CNAME records on Cloudflare Dashboard**

Manually (browser):
1. Login Cloudflare → Domain `speaklab.vn` → DNS → Records
2. Add **CNAME** record:
   - Type: CNAME
   - Name: `@` (root)
   - Target: `<TUNNEL_UUID>.cfargotunnel.com` (UUID from `cat ~/.cloudflared/config.yml`)
   - Proxy: enabled (orange cloud)
3. Repeat for `www`

- [ ] **Step 5: Restart cloudflared service**

```bash
brew services restart cloudflared 2>&1 || true
launchctl kickstart -k gui/$(id -u)/com.cloudflare.cloudflared 2>&1 || true
sleep 3
ps aux | grep -v grep | grep cloudflared | head -1
```
Expected: see `cloudflared tunnel run` process.

- [ ] **Step 6: Verify https://speaklab.vn returns 200**

```bash
sleep 5
curl -s -o /dev/null -w "HTTP %{http_code} — %{url_effective}\n" -L https://speaklab.vn
curl -s https://speaklab.vn | grep -c "SpeakLab\|🎙"
```
Expected: `HTTP 200` and `>= 2` matches.

- [ ] **Step 7: Verify /api/health via public URL**

```bash
curl -s https://speaklab.vn/api/health
```
Expected: `{"ok":true,"db":"connected","time":"..."}`

- [ ] **Step 8: Document ops note**

Create `~/Documents/speaklab/docs/ops/cloudflared-routes.md`:

```markdown
# Cloudflared Routes for SpeakLab

This project relies on the existing Cloudflared tunnel on the Mac mini M4. Routes added 2026-04-29:

- `speaklab.vn` → `http://localhost:3000`
- `www.speaklab.vn` → `http://localhost:3000`

Config file: `~/.cloudflared/config.yml` (system-level, not in repo).
DNS: CNAME records on Cloudflare Dashboard for `speaklab.vn` zone.

To restart routing: `brew services restart cloudflared`.
```

```bash
cd ~/Documents/speaklab
mkdir -p docs/ops
git add docs/ops/cloudflared-routes.md
git commit -m "docs: cloudflared route ops note for speaklab.vn"
```

---

### Task 8: GitHub repo + push

**Files:**
- Create: `~/Documents/speaklab/README.md`
- (External: GitHub repo `nttung-182/speaklab` — private)

- [ ] **Step 1: Verify gh CLI auth**

```bash
gh auth status
```
Expected: logged in. If not: `gh auth login`.

- [ ] **Step 2: Create private repo on GitHub**

```bash
cd ~/Documents/speaklab
gh repo create speaklab --private --source=. --remote=origin --description "SpeakLab.vn — IELTS Speaking practice with AI"
```
Expected: repo created, remote `origin` configured.

- [ ] **Step 3: Verify remote**

```bash
cd ~/Documents/speaklab
git remote -v
```
Expected: `origin  ...nttung-182/speaklab.git (fetch/push)`.

- [ ] **Step 4: Push initial code**

```bash
cd ~/Documents/speaklab
git push -u origin main
```
Expected: all commits pushed, branch tracked.

- [ ] **Step 5: Add minimal README**

Create `~/Documents/speaklab/README.md` with the following content (note: outer fence uses 4 backticks to nest 3-backtick code blocks):

````markdown
# SpeakLab.vn

Web app luyện IELTS Speaking với AI — đề mới hàng tháng, AI chấm 4 tiêu chí band IELTS.

**Live:** https://speaklab.vn
**Spec:** `~/Downloads/Speaklab.vn/docs/superpowers/specs/2026-04-29-speaklab-design.md`
**Mockups:** `~/Downloads/Speaklab.vn/index.html`

## Stack

Next.js 15 · TypeScript · Tailwind v4 · shadcn/ui · Supabase self-hosted · OpenAI · PM2 · Cloudflared.

## Local dev

```bash
pnpm install
cp .env.example .env.local   # fill in keys
pnpm dev
```

## Production (on Mac mini)

```bash
pnpm build
pm2 start ecosystem.config.cjs
pm2 save
```

Tunnel to `speaklab.vn` configured via Cloudflared (see `docs/ops/cloudflared-routes.md`).

## Tests

```bash
pnpm e2e   # Playwright smoke tests
```
````

- [ ] **Step 6: Commit + push README**

```bash
cd ~/Documents/speaklab
git add README.md
git commit -m "docs: README with stack overview and dev/prod instructions"
git push
```

- [ ] **Step 7: Verify on GitHub**

```bash
gh repo view nttung-182/speaklab --json url --jq .url
```
Expected: prints repo URL — visit to confirm.

---

### Task 9: Phase 0 final verification

**Files:** (no new files — verification commands only)

- [ ] **Step 1: PM2 status check**

```bash
pm2 list
```
Expected: `speaklab` `online` for ≥ 30 minutes uptime (since Task 6).

- [ ] **Step 2: Public URL responds 200 + has brand**

```bash
curl -s -o /dev/null -w "HTTP %{http_code}\n" https://speaklab.vn
curl -s https://speaklab.vn | grep -c "SpeakLab"
```
Expected: `HTTP 200`, `>= 2`.

- [ ] **Step 3: API health via public URL**

```bash
curl -s https://speaklab.vn/api/health | python3 -c "import sys, json; d = json.load(sys.stdin); print('OK' if d.get('ok') and d.get('db')=='connected' else 'FAIL')"
```
Expected: `OK`

- [ ] **Step 4: Run full Playwright suite locally**

```bash
cd ~/Documents/speaklab
pnpm e2e
```
Expected: 2 passed, 0 failed.

- [ ] **Step 5: GitHub repo has all commits**

```bash
cd ~/Documents/speaklab
git log --oneline | head -10
gh repo view nttung-182/speaklab --json defaultBranchRef --jq .defaultBranchRef.name
```
Expected: ≥ 6 commits, branch `main`.

- [ ] **Step 6: Mark Phase 0 done in spec doc**

Edit `~/Downloads/Speaklab.vn/docs/superpowers/specs/2026-04-29-speaklab-design.md`. Find Section 11 line `1. **Phase 0 — Setup** (1–2 ngày)`. Replace with:

```markdown
1. **Phase 0 — Setup** ✅ DONE 2026-04-29 — repo at github.com/nttung-182/speaklab, live at speaklab.vn
```

- [ ] **Step 7: Commit final**

```bash
cd ~/Documents/speaklab
git push   # if any local commits remain
echo ""
echo "🎉 Phase 0 complete. Live: https://speaklab.vn"
```

---

## Phase 0 Done — what's next

After this plan executes successfully:
- Codebase exists at `~/Documents/speaklab/` with brand-styled hero
- PM2 keeps app alive 24/7
- `https://speaklab.vn` resolves and returns the page
- Supabase connection verified via `/api/health`
- GitHub remote tracking
- Smoke test green

**Next plan to write:** `2026-XX-XX-phase-1-auth-onboarding.md` — Supabase Auth, profiles table, 5-step onboarding flow, trial flag. (Write this AFTER Phase 0 is executed and verified.)
