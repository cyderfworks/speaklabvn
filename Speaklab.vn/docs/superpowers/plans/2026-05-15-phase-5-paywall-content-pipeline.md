# SpeakLab.vn — Phase 5 Paywall + Content Pipeline Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development. Steps use checkbox (`- [ ]`) syntax.

**Goal:** Hoàn tất gating cho free plan (5 câu/ngày, chỉ Part 1, không Mode Thi thử / Mock Test / câu tự thêm), trial 14-ngày tự động hạ về free khi hết hạn, và admin có UI upload câu hỏi monthly với warm-up sample tự động.

**Architecture:**
- Tạo helper `getEffectivePlan(userId)` chạy mỗi request — đọc `profiles`, nếu `plan='trial' AND trial_ends_at < now()` thì UPDATE plan='free' rồi trả về 'free'. Không cần cron.
- Mỗi API gating (Mode Thi thử, Mock Test, Mode Học band 6/8, Câu tự thêm) check `getEffectivePlan` trước khi xử lý → 403 với code `paywall_required` nếu free.
- Tạo bảng `daily_usage(user_id, date, attempts_count)` PK composite. RPC `increment_daily_usage(user_id)` UPSERT atomic. Check trước khi cho phép `/api/practice/score` hay `/api/mock-test/score` chạy (free=5/day hard cap, paid=20/day soft warning).
- Frontend: Một `<PaywallModal>` shared component; client component đọc plan từ server prop, disable buttons/show modal khi click vào feature gated.
- Admin: Route `/admin/questions` protected bởi `ADMIN_EMAILS` env var check ở middleware + API. UI là form đơn giản (Part / Topic / câu hỏi tiếng Anh / tiếng Việt / difficulty). Submit → INSERT + fire-and-forget POST `/api/admin/warmup?question_id=X` để sinh sẵn 3 sample (Band 6/7/8) via gọi nội bộ `/api/ai/sample` 3 lần.

**Tech additions:** none — tái sử dụng Supabase RPC, OpenAI, server actions, server components có sẵn.

**Spec:** Section 4.3 (cost guardrails), Section 6 (auth & pricing), Section 7 (content strategy + warm-up).

**Phase 4 outputs:** mock_tests + cue_card_bullets + /api/mock-test/{questions,score}, MockTestClient 6-state, Mock Test result banner. Working tree clean trên `main`.

**Phase 5 Definition of Done:**
- ✅ Migration 005: `daily_usage` table + RPC `increment_daily_usage` + `get_today_usage`
- ✅ Helper `getEffectivePlan(userId)` server-side với auto-downgrade trial→free
- ✅ Server-side guards trong `/api/practice/score`, `/api/mock-test/{questions,score}`, `/api/ai/sample` (band 6/8)
- ✅ Daily-usage hard cap 5 cho free, soft warning 20 cho paid (header `X-Usage-Warning`)
- ✅ `<PaywallModal>` component + integration trên practice/topic page, mode toggle, question bank
- ✅ Question Bank chỉ hiện Part 1 cho free; Part 2/3 hiện overlay 🔒
- ✅ `/admin/questions` UI với form tạo câu hỏi + warm-up trigger; bảo vệ qua `ADMIN_EMAILS` env
- ✅ `POST /api/admin/warmup` sinh Band 6/7/8 cho 1 question
- ✅ E2E: free user bị chặn Mode Thi thử + Mock Test + Part 2/3, non-admin bị redirect khỏi /admin
- ✅ All commits pushed, author `nttung.182@gmail.com`

---

### Task 1: Migration 005 — daily_usage + RPC

**Files:**
- Create: `~/Documents/speaklab/supabase/migrations/2026-05-15-005_daily_usage.sql`

- [ ] **Step 1: Write migration**

Create `~/Documents/speaklab/supabase/migrations/2026-05-15-005_daily_usage.sql`:

```sql
-- Phase 5 — daily_usage table + atomic increment RPC + get_today_usage helper

-- 1. daily_usage table (composite PK = user_id + date)
create table if not exists public.daily_usage (
  user_id        uuid not null references auth.users(id) on delete cascade,
  date           date not null default current_date,
  attempts_count int not null default 0,
  updated_at     timestamptz not null default now(),
  primary key (user_id, date)
);

create index if not exists daily_usage_date_idx on public.daily_usage(date);

alter table public.daily_usage enable row level security;

drop policy if exists "Users see own daily_usage" on public.daily_usage;
create policy "Users see own daily_usage" on public.daily_usage
  for select using (auth.uid() = user_id);

-- 2. RPC: increment atomically + return new count
create or replace function public.increment_daily_usage(p_user_id uuid)
returns int
language plpgsql
security definer
set search_path = public
as $$
declare
  v_count int;
begin
  insert into public.daily_usage (user_id, date, attempts_count)
  values (p_user_id, current_date, 1)
  on conflict (user_id, date) do update
    set attempts_count = public.daily_usage.attempts_count + 1,
        updated_at = now()
  returning attempts_count into v_count;
  return v_count;
end;
$$;

grant execute on function public.increment_daily_usage(uuid) to authenticated, service_role;

-- 3. Helper RPC: get today's count without incrementing
create or replace function public.get_today_usage(p_user_id uuid)
returns int
language sql
security definer
set search_path = public
as $$
  select coalesce(attempts_count, 0)
  from public.daily_usage
  where user_id = p_user_id and date = current_date;
$$;

grant execute on function public.get_today_usage(uuid) to authenticated, service_role;
```

- [ ] **Step 2: Apply migration to local Supabase**

```bash
cd ~/Documents/speaklab
docker exec -i supabase-db-speaklab psql -U postgres -d postgres < supabase/migrations/2026-05-15-005_daily_usage.sql
```

Expected: `CREATE TABLE`, `CREATE INDEX`, `ALTER TABLE`, `CREATE POLICY`, `CREATE FUNCTION`, `GRANT` lines, no errors.

- [ ] **Step 3: Smoke-test RPC**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "select public.increment_daily_usage('00000000-0000-0000-0000-000000000000'::uuid);"
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "select public.increment_daily_usage('00000000-0000-0000-0000-000000000000'::uuid);"
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "select public.get_today_usage('00000000-0000-0000-0000-000000000000'::uuid);"
```

Expected: first call returns 1, second returns 2, get_today_usage returns 2.

- [ ] **Step 4: Cleanup dummy row**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "delete from public.daily_usage where user_id = '00000000-0000-0000-0000-000000000000';"
```

- [ ] **Step 5: Commit**

```bash
cd ~/Documents/speaklab
git add supabase/migrations/2026-05-15-005_daily_usage.sql
git commit -m "feat(db): daily_usage table + increment/get RPCs (migration 005)"
```

---

### Task 2: Plan helper — `getEffectivePlan` with auto-downgrade

**Files:**
- Create: `~/Documents/speaklab/src/lib/plan.ts`

- [ ] **Step 1: Write helper**

Create `~/Documents/speaklab/src/lib/plan.ts`:

```typescript
import { createClient as createServiceClient, type SupabaseClient } from "@supabase/supabase-js";

export type Plan = "trial" | "free" | "paid";

export type EffectivePlan = {
  plan: Plan;
  trialDaysLeft: number; // 0 if not on trial
  trialEndsAt: string | null;
};

function getAdminSupabase(): SupabaseClient {
  return createServiceClient(
    (process.env.SUPABASE_URL || process.env.NEXT_PUBLIC_SUPABASE_URL)!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!,
    { auth: { persistSession: false } }
  );
}

/**
 * Returns the user's *current* plan, auto-downgrading trial→free when expired.
 * Writes through to DB on downgrade so future reads are consistent.
 */
export async function getEffectivePlan(userId: string): Promise<EffectivePlan> {
  const supabase = getAdminSupabase();
  const { data: profile } = await supabase
    .from("profiles")
    .select("plan, trial_ends_at")
    .eq("id", userId)
    .single();

  if (!profile) return { plan: "free", trialDaysLeft: 0, trialEndsAt: null };

  const now = Date.now();
  const trialEnd = profile.trial_ends_at ? new Date(profile.trial_ends_at).getTime() : 0;
  const trialDaysLeft = trialEnd > now ? Math.ceil((trialEnd - now) / 86400000) : 0;

  if (profile.plan === "trial" && trialEnd > 0 && trialEnd < now) {
    await supabase.from("profiles").update({ plan: "free" }).eq("id", userId);
    return { plan: "free", trialDaysLeft: 0, trialEndsAt: profile.trial_ends_at };
  }

  return {
    plan: profile.plan as Plan,
    trialDaysLeft,
    trialEndsAt: profile.trial_ends_at,
  };
}

export type FeatureGate =
  | "mode_test"
  | "mock_test"
  | "custom_question"
  | "part_2_3"
  | "sample_band_6_or_8";

export function hasAccess(plan: Plan, _feature: FeatureGate): boolean {
  if (plan === "trial" || plan === "paid") return true;
  // free plan: blocked from all gated features
  return false;
}
```

- [ ] **Step 2: Type-check**

```bash
cd ~/Documents/speaklab
pnpm exec tsc --noEmit
```

Expected: no errors.

- [ ] **Step 3: Commit**

```bash
cd ~/Documents/speaklab
git add src/lib/plan.ts
git commit -m "feat(plan): getEffectivePlan helper + hasAccess gate (trial auto-downgrade)"
```

---

### Task 3: Server-side guards on Mode Thi thử + daily limit

**Files:**
- Modify: `~/Documents/speaklab/src/app/api/practice/score/route.ts:41-43` (after auth check)
- Modify: `~/Documents/speaklab/src/app/api/practice/score/route.ts:191` (response with header)

- [ ] **Step 1: Add plan + usage check after auth block**

Open `~/Documents/speaklab/src/app/api/practice/score/route.ts`. After the line `if (!user) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });` (currently line 41), insert this block (it must come BEFORE `const supabase = getAdminSupabase();`):

```typescript
    const { getEffectivePlan, hasAccess } = await import("@/lib/plan");
    const { plan } = await getEffectivePlan(user.id);
    if (!hasAccess(plan, "mode_test")) {
      return NextResponse.json(
        { error: "Mode Thi thử cần gói trả phí. Hãy nâng cấp.", code: "paywall_required", feature: "mode_test" },
        { status: 403 }
      );
    }
    if (customText && !hasAccess(plan, "custom_question")) {
      return NextResponse.json(
        { error: "Câu tự thêm cần gói trả phí.", code: "paywall_required", feature: "custom_question" },
        { status: 403 }
      );
    }
```

Then after the existing `const supabase = getAdminSupabase();` line, add:

```typescript
    const { data: usageCountData } = await supabase.rpc("get_today_usage", { p_user_id: user.id });
    const usageCount: number = (usageCountData as number | null) ?? 0;
    const dailyLimit = plan === "paid" ? 20 : 5;
    if (usageCount >= dailyLimit) {
      return NextResponse.json(
        { error: `Bạn đã hết ${dailyLimit} lượt luyện hôm nay.`, code: "daily_limit", count: usageCount, limit: dailyLimit },
        { status: 429 }
      );
    }
```

- [ ] **Step 2: Increment usage + add warning header on success**

In the same file, find the existing final `return NextResponse.json({ ok: true, attempt_id: attemptId });` (around line 191). Replace it with:

```typescript
    const { data: newCount } = await supabase.rpc("increment_daily_usage", { p_user_id: user.id });
    const responseHeaders: Record<string, string> = {};
    if (plan === "paid" && typeof newCount === "number" && newCount >= 20) {
      responseHeaders["X-Usage-Warning"] = `daily_soft_cap:${newCount}`;
    }
    return NextResponse.json({ ok: true, attempt_id: attemptId }, { headers: responseHeaders });
```

- [ ] **Step 3: Type-check + lint**

```bash
cd ~/Documents/speaklab
pnpm exec tsc --noEmit && pnpm lint
```

Expected: pass.

- [ ] **Step 4: Manual smoke (server-side gate fires)**

Start dev server if not running. Flip a known user to free plan + expired trial:

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "update public.profiles set plan='free' where id = (select id from auth.users where email='<your-test-user>');"
```

Open browser as that user, navigate to a Part 1 question with `?mode=test`, click record/stop → expect Network tab to show 403 from `/api/practice/score`. Restore plan after testing:

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "update public.profiles set plan='trial' where id = (select id from auth.users where email='<your-test-user>');"
```

- [ ] **Step 5: Commit**

```bash
cd ~/Documents/speaklab
git add src/app/api/practice/score/route.ts
git commit -m "feat(api): gate /api/practice/score by plan + daily usage limit"
```

---

### Task 4: Gate Mock Test + Mode Học (Band 6/8)

**Files:**
- Modify: `~/Documents/speaklab/src/app/api/mock-test/questions/route.ts` (after auth check at top)
- Modify: `~/Documents/speaklab/src/app/api/mock-test/score/route.ts` (after auth check at top + before final return)
- Modify: `~/Documents/speaklab/src/app/api/ai/sample/route.ts:28-37` (auth + gate for band ≠ 7)

- [ ] **Step 1: Gate /api/mock-test/questions**

Open `~/Documents/speaklab/src/app/api/mock-test/questions/route.ts`. Right after the line `if (!user) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });`, insert:

```typescript
  const { getEffectivePlan, hasAccess } = await import("@/lib/plan");
  const { plan } = await getEffectivePlan(user.id);
  if (!hasAccess(plan, "mock_test")) {
    return NextResponse.json(
      { error: "Mock Test Full cần gói trả phí.", code: "paywall_required", feature: "mock_test" },
      { status: 403 }
    );
  }
```

- [ ] **Step 2: Gate /api/mock-test/score + count attempts**

Open `~/Documents/speaklab/src/app/api/mock-test/score/route.ts`. Apply the same gate snippet above immediately after the auth check.

Then, locate the existing final `return NextResponse.json({ ok: true, ...})` near the bottom (the success exit path that returns after scoring is saved). Just before that final return, insert this block (use whatever the file's admin Supabase variable is named — read the file first; the existing convention in repo is `const supabase = getAdminSupabase();`):

```typescript
  // Phase 5 — count Mock Test as 1 attempt toward daily usage
  await supabase.rpc("increment_daily_usage", { p_user_id: user.id });
```

(Mock Test counts as 1 daily attempt total, not 9, to avoid blowing the free cap on a single mock — though Mock Test is paid-only so this matters only for paid soft-cap tracking.)

- [ ] **Step 3: Gate Band 6/8 in /api/ai/sample**

Open `~/Documents/speaklab/src/app/api/ai/sample/route.ts`. Locate the block (around line 34-36):

```typescript
  if (!questionId || ![6, 7, 8].includes(band)) {
    return NextResponse.json({ error: "Invalid question_id or band" }, { status: 400 });
  }
```

Immediately after that block, insert:

```typescript
  // Phase 5 — gate Band 6/8 to paid/trial. Band 7 stays free.
  if (band !== 7) {
    const { createClient: createUserClient } = await import("@/lib/supabase/server");
    const userClient = await createUserClient();
    const { data: { user } } = await userClient.auth.getUser();
    if (!user) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });
    const { getEffectivePlan, hasAccess } = await import("@/lib/plan");
    const { plan } = await getEffectivePlan(user.id);
    if (!hasAccess(plan, "sample_band_6_or_8")) {
      return NextResponse.json(
        { error: "Sample Band 6/8 cần gói trả phí.", code: "paywall_required", feature: "sample_band_6_or_8" },
        { status: 403 }
      );
    }
  }
```

- [ ] **Step 4: Type-check + lint**

```bash
cd ~/Documents/speaklab
pnpm exec tsc --noEmit && pnpm lint
```

Expected: pass.

- [ ] **Step 5: Commit**

```bash
cd ~/Documents/speaklab
git add src/app/api/mock-test/questions/route.ts src/app/api/mock-test/score/route.ts src/app/api/ai/sample/route.ts
git commit -m "feat(api): gate Mock Test + Mode Học Band 6/8 by plan"
```

---

### Task 5: PaywallModal component + Mode Thi thử banner

**Files:**
- Create: `~/Documents/speaklab/src/components/paywall-modal.tsx`
- Modify: `~/Documents/speaklab/src/app/practice/q/[id]/test-mode-client.tsx` (catch 403/429 + render modal)
- Modify: `~/Documents/speaklab/src/app/practice/q/[id]/page.tsx` (gate `mode=test` server-side)

- [ ] **Step 1: Build PaywallModal**

Create `~/Documents/speaklab/src/components/paywall-modal.tsx`:

```typescript
"use client";

import { Button } from "@/components/ui/button";

type Feature = "mode_test" | "mock_test" | "custom_question" | "part_2_3" | "sample_band_6_or_8" | "daily_limit";

type Props = {
  open: boolean;
  onClose: () => void;
  feature: Feature;
  detail?: string;
};

const FEATURE_COPY: Record<Feature, { title: string; body: string }> = {
  mode_test: {
    title: "Mode Thi thử dành cho gói trả phí",
    body: "Ghi âm + AI chấm 4 tiêu chí band IELTS chỉ có trong gói trả phí. Hãy nâng cấp để dùng.",
  },
  mock_test: {
    title: "Mock Test Full dành cho gói trả phí",
    body: "Mô phỏng đầy đủ Part 1+2+3 với 9 câu liên tiếp. Nâng cấp để mở khóa.",
  },
  custom_question: {
    title: "Câu tự thêm dành cho gói trả phí",
    body: "Tự paste đề bài bạn muốn luyện. Nâng cấp gói để dùng.",
  },
  part_2_3: {
    title: "Part 2 + Part 3 dành cho gói trả phí",
    body: "Free plan chỉ luyện Part 1. Nâng cấp để mở toàn bộ bộ đề.",
  },
  sample_band_6_or_8: {
    title: "Sample Band 6 / 8 dành cho gói trả phí",
    body: "Bạn đang xem Sample Band 7 free. Nâng cấp để so sánh Band 6 và Band 8.",
  },
  daily_limit: {
    title: "Bạn đã hết lượt hôm nay",
    body: "Free plan có 5 lượt/ngày. Nâng cấp để luyện không giới hạn.",
  },
};

export function PaywallModal({ open, onClose, feature, detail }: Props) {
  if (!open) return null;
  const copy = FEATURE_COPY[feature];
  return (
    <div
      className="fixed inset-0 bg-black/50 z-50 flex items-center justify-center p-4"
      role="dialog"
      aria-modal="true"
      onClick={onClose}
    >
      <div
        className="bg-white rounded-2xl max-w-md w-full p-6 shadow-2xl"
        onClick={(e) => e.stopPropagation()}
      >
        <div className="text-3xl mb-3">🔒</div>
        <h2 className="text-xl font-bold text-brand-navy mb-2">{copy.title}</h2>
        <p className="text-slate-600 mb-4 text-sm">{copy.body}</p>
        {detail && <p className="text-xs text-slate-500 mb-4 italic">{detail}</p>}
        <div className="flex gap-2 justify-end">
          <Button variant="outline" onClick={onClose}>Để sau</Button>
          <Button onClick={() => (window.location.href = "/pricing")}>
            Xem gói trả phí →
          </Button>
        </div>
      </div>
    </div>
  );
}
```

- [ ] **Step 2: Hook PaywallModal into TestModeClient**

Open `~/Documents/speaklab/src/app/practice/q/[id]/test-mode-client.tsx`. At the top of the component, add a state hook (alongside existing state):

```typescript
import { PaywallModal } from "@/components/paywall-modal";
// ...
const [paywall, setPaywall] = useState<{ feature: "mode_test" | "custom_question" | "daily_limit"; detail?: string } | null>(null);
```

Find the existing `fetch("/api/practice/score", ...)` call (it's the one that uploads audio + question_id). Right after `const res = await fetch(...)`, add:

```typescript
if (res.status === 403 || res.status === 429) {
  const body = await res.json().catch(() => ({}));
  const feature = body.code === "daily_limit" ? "daily_limit" : (body.feature ?? "mode_test");
  setPaywall({ feature, detail: body.error });
  setState("ready");
  return;
}
```

(Replace `setState("ready")` with whatever the component uses to reset to the initial UI state — read the file to confirm.)

In the JSX, at the bottom of the returned tree, render:

```tsx
<PaywallModal
  open={!!paywall}
  onClose={() => setPaywall(null)}
  feature={paywall?.feature ?? "mode_test"}
  detail={paywall?.detail}
/>
```

- [ ] **Step 3: Server-side gate the test mode rendering**

Open `~/Documents/speaklab/src/app/practice/q/[id]/page.tsx`. Currently it does:

```typescript
const supabase = await createClient();
const { data: question } = await supabase.from("questions").select(...).eq("id", id).maybeSingle();
```

Add right after the `createClient` call:

```typescript
import { getEffectivePlan } from "@/lib/plan";
// ...
const { data: { user } } = await supabase.auth.getUser();
const effectivePlan = user
  ? await getEffectivePlan(user.id)
  : { plan: "free" as const, trialDaysLeft: 0, trialEndsAt: null };
const isFree = effectivePlan.plan === "free";
```

Find the section that renders TestModeClient (currently `{mode === "test" ? (<TestModeClient .../>) : sample ? (...) : (...)}`). Wrap the `mode === "test"` branch:

```tsx
{mode === "test" ? (
  isFree ? (
    <div className="bg-rose-50 border border-rose-200 rounded-xl p-6 text-rose-900">
      <div className="text-2xl mb-2">🔒</div>
      <h2 className="font-bold mb-1">Mode Thi thử dành cho gói trả phí</h2>
      <p className="text-sm mb-3">Ghi âm + AI chấm bài chỉ có trong gói trả phí. Free plan chỉ xem được Mode Học (Sample Band 7).</p>
      <Link href="/pricing" className="inline-block bg-rose-600 text-white font-semibold px-4 py-2 rounded-lg text-sm">
        Xem gói trả phí →
      </Link>
    </div>
  ) : (
    <TestModeClient questionId={id} partId={topic?.part_id ?? 1} />
  )
) : sample ? (
  /* existing learn mode markup unchanged */
)}
```

(Also update the "🎙 Thi thử" anchor near line 161 to add a 🔒 emoji when `isFree`, but keep it clickable — the server-side gate above shows the rose banner.)

- [ ] **Step 4: Type-check + lint**

```bash
cd ~/Documents/speaklab
pnpm exec tsc --noEmit && pnpm lint
```

Expected: pass.

- [ ] **Step 5: Commit**

```bash
cd ~/Documents/speaklab
git add src/components/paywall-modal.tsx src/app/practice/q/[id]/test-mode-client.tsx src/app/practice/q/[id]/page.tsx
git commit -m "feat(ui): PaywallModal + gate Mode Thi thử (server banner + client modal on 403/429)"
```

---

### Task 6: Question Bank — hide Part 2/3 for free; lock Mock Test on dashboard

**Files:**
- Modify: `~/Documents/speaklab/src/app/practice/page.tsx`
- Modify: `~/Documents/speaklab/src/app/home/page.tsx`

- [ ] **Step 1: Filter Part tabs by plan**

Open `~/Documents/speaklab/src/app/practice/page.tsx`. After `const supabase = await createClient();`, add:

```typescript
import { getEffectivePlan } from "@/lib/plan";
// ...
const { data: { user } } = await supabase.auth.getUser();
const effectivePlan = user
  ? await getEffectivePlan(user.id)
  : { plan: "free" as const, trialDaysLeft: 0, trialEndsAt: null };
const isFree = effectivePlan.plan === "free";
const allowedPart = isFree ? 1 : activePart;
```

Replace `eq("part_id", activePart)` with `eq("part_id", allowedPart)` in the topics query.

Above the Part tab `<div className="flex gap-2 mb-8 flex-wrap">` block, add a free-plan banner:

```tsx
{isFree && (
  <div className="bg-rose-50 border border-rose-200 rounded-xl px-4 py-3 mb-4 text-sm text-rose-900">
    🔒 Free plan chỉ luyện Part 1.{" "}
    <Link href="/pricing" className="underline font-semibold">Nâng cấp</Link>{" "}
    để mở Part 2+3 và Mode Thi thử.
  </div>
)}
```

Replace the Part tab loop body so non-Part-1 tabs are visibly locked for free:

```tsx
{parts?.map((p) => {
  const locked = isFree && p.id !== 1;
  return (
    <Link
      key={p.id}
      href={locked ? "/pricing" : `/practice?part=${p.id}`}
      className={`px-5 py-2.5 rounded-full font-semibold text-sm border-2 ${
        p.id === allowedPart
          ? "border-brand-violet bg-brand-violet/10 text-brand-violet"
          : locked
          ? "border-slate-200 bg-slate-100 text-slate-400"
          : "border-slate-200 bg-white text-slate-600 hover:border-brand-violet/50"
      }`}
      aria-disabled={locked}
    >
      Luyện {p.name} {locked && "🔒"}
    </Link>
  );
})}
```

- [ ] **Step 2: Gate Mock Test button on dashboard + use effective plan for trial banner**

Open `~/Documents/speaklab/src/app/home/page.tsx`. Replace the existing `const { data: profile } = ...` query area by fetching effective plan and using it:

```typescript
import { getEffectivePlan } from "@/lib/plan";
// ...
const effectivePlan = user
  ? await getEffectivePlan(user.id)
  : { plan: "free" as const, trialDaysLeft: 0, trialEndsAt: null };
const isFree = effectivePlan.plan === "free";
const isTrial = effectivePlan.plan === "trial";
```

Change the trial banner condition from `profile?.plan === "trial"` to `isTrial`. Change `trialDaysLeft` calc to use `effectivePlan.trialDaysLeft`.

Replace the existing Mock Test `<Link>` (the `🏆 Mock Test Full` anchor) with:

```tsx
{isFree ? (
  <Link
    href="/pricing"
    className="inline-flex items-center gap-2 bg-slate-100 text-slate-400 px-5 py-2.5 rounded-xl text-sm font-bold"
    aria-disabled="true"
  >
    🔒 Mock Test Full
  </Link>
) : (
  <Link
    href="/mock-test"
    className="inline-flex items-center gap-2 bg-gradient-to-r from-brand-violet to-brand-teal text-white px-5 py-2.5 rounded-xl text-sm font-bold shadow-lg hover:opacity-90 transition"
  >
    🏆 Mock Test Full
  </Link>
)}
```

- [ ] **Step 3: Type-check + lint**

```bash
cd ~/Documents/speaklab
pnpm exec tsc --noEmit && pnpm lint
```

Expected: pass.

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab
git add src/app/practice/page.tsx src/app/home/page.tsx
git commit -m "feat(ui): hide Part 2/3 + Mock Test for free plan in Question Bank & Dashboard"
```

---

### Task 7: Admin auth helper + middleware gate + /admin/questions UI

**Files:**
- Modify: `~/Documents/speaklab/.env.example`
- Modify: `~/Documents/speaklab/.env.local`
- Create: `~/Documents/speaklab/src/lib/admin.ts`
- Modify: `~/Documents/speaklab/src/lib/supabase/middleware.ts`
- Create: `~/Documents/speaklab/src/app/admin/layout.tsx`
- Create: `~/Documents/speaklab/src/app/admin/questions/page.tsx`
- Create: `~/Documents/speaklab/src/app/admin/questions/admin-question-form.tsx`
- Create: `~/Documents/speaklab/src/app/api/admin/questions/route.ts`

- [ ] **Step 1: Env**

Edit `~/Documents/speaklab/.env.example`, append at end:

```
# Phase 5 — admin gate (comma-separated emails)
ADMIN_EMAILS=
INTERNAL_BASE_URL=http://localhost:3000
```

Edit `~/Documents/speaklab/.env.local`, append:

```
ADMIN_EMAILS=nttung.182@gmail.com
INTERNAL_BASE_URL=http://localhost:3000
```

- [ ] **Step 2: Admin helper**

Create `~/Documents/speaklab/src/lib/admin.ts`:

```typescript
export function isAdminEmail(email: string | null | undefined): boolean {
  if (!email) return false;
  const list = (process.env.ADMIN_EMAILS ?? "")
    .split(",")
    .map((e) => e.trim().toLowerCase())
    .filter(Boolean);
  return list.includes(email.toLowerCase());
}
```

- [ ] **Step 3: Gate /admin in middleware**

Open `~/Documents/speaklab/src/lib/supabase/middleware.ts`. After the existing `if (isAuthPage && user)` block (around line 47-51), and BEFORE the final `return supabaseResponse;`, add:

```typescript
  if (path.startsWith("/admin") || path.startsWith("/api/admin")) {
    const { isAdminEmail } = await import("@/lib/admin");
    if (!user || !isAdminEmail(user.email)) {
      const url = request.nextUrl.clone();
      url.pathname = user ? "/home" : "/signin";
      return NextResponse.redirect(url);
    }
  }
```

- [ ] **Step 4: Admin layout**

Create `~/Documents/speaklab/src/app/admin/layout.tsx`:

```tsx
import Link from "next/link";

export default function AdminLayout({ children }: { children: React.ReactNode }) {
  return (
    <div className="min-h-screen bg-slate-50">
      <header className="bg-brand-navy text-white px-6 py-4 flex items-center justify-between">
        <div className="font-bold">SpeakLab · Admin</div>
        <nav className="flex gap-4 text-sm">
          <Link href="/admin/questions" className="hover:underline">Câu hỏi</Link>
          <Link href="/home" className="hover:underline opacity-70">← App</Link>
        </nav>
      </header>
      <main className="p-6 max-w-5xl mx-auto">{children}</main>
    </div>
  );
}
```

- [ ] **Step 5: Admin questions page**

Create `~/Documents/speaklab/src/app/admin/questions/page.tsx`:

```tsx
import { createClient } from "@/lib/supabase/server";
import { AdminQuestionForm } from "./admin-question-form";

export default async function AdminQuestionsPage() {
  const supabase = await createClient();
  const { data: topics } = await supabase
    .from("topics")
    .select("id, name, part_id")
    .eq("archived", false)
    .order("part_id")
    .order("name");

  const { data: recent } = await supabase
    .from("questions")
    .select("id, text, difficulty, month_added, topics(name, part_id)")
    .order("created_at", { ascending: false })
    .limit(20);

  return (
    <div className="space-y-8">
      <h1 className="text-2xl font-bold text-brand-navy">Câu hỏi · Upload monthly</h1>
      <AdminQuestionForm topics={topics ?? []} />

      <section className="bg-white rounded-xl border border-slate-200 p-4">
        <h2 className="font-semibold mb-3">20 câu mới nhất</h2>
        <ul className="space-y-2 text-sm">
          {recent?.map((q) => {
            const t = Array.isArray(q.topics) ? q.topics[0] : q.topics;
            return (
              <li key={q.id} className="border-b border-slate-100 last:border-0 py-1.5">
                <span className="text-xs font-bold text-slate-400 mr-2">P{t?.part_id}</span>
                <span className="font-medium">{q.text}</span>
                <span className="text-xs text-slate-500 ml-2">{t?.name} · {q.difficulty} · {q.month_added}</span>
              </li>
            );
          })}
        </ul>
      </section>
    </div>
  );
}
```

- [ ] **Step 6: Admin question form (client)**

Create `~/Documents/speaklab/src/app/admin/questions/admin-question-form.tsx`:

```tsx
"use client";

import { useState } from "react";
import { Button } from "@/components/ui/button";

type Topic = { id: string; name: string; part_id: number };

export function AdminQuestionForm({ topics }: { topics: Topic[] }) {
  const [topicId, setTopicId] = useState(topics[0]?.id ?? "");
  const [text, setText] = useState("");
  const [textVi, setTextVi] = useState("");
  const [difficulty, setDifficulty] = useState("standard");
  const today = new Date();
  const defaultMonth = `${today.getFullYear()}-${String(today.getMonth() + 1).padStart(2, "0")}-01`;
  const [monthAdded, setMonthAdded] = useState(defaultMonth);
  const [submitting, setSubmitting] = useState(false);
  const [status, setStatus] = useState<string | null>(null);

  async function onSubmit(e: React.FormEvent) {
    e.preventDefault();
    setSubmitting(true);
    setStatus(null);
    const res = await fetch("/api/admin/questions", {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ topic_id: topicId, text, text_vi: textVi, difficulty, month_added: monthAdded }),
    });
    if (res.ok) {
      const body = await res.json();
      setStatus(`✅ Đã tạo câu hỏi ${body.id}. Đang sinh sample Band 6/7/8...`);
      void fetch(`/api/admin/warmup?question_id=${body.id}`, { method: "POST" });
      setText("");
      setTextVi("");
    } else {
      const err = await res.json().catch(() => ({}));
      setStatus(`❌ ${err.error ?? "Failed"}`);
    }
    setSubmitting(false);
  }

  return (
    <form onSubmit={onSubmit} className="bg-white rounded-xl border border-slate-200 p-4 space-y-3">
      <div>
        <label className="text-xs font-semibold text-slate-600 block mb-1">Topic</label>
        <select
          value={topicId}
          onChange={(e) => setTopicId(e.target.value)}
          className="w-full border rounded px-3 py-2"
          required
        >
          {topics.map((t) => (
            <option key={t.id} value={t.id}>
              Part {t.part_id} · {t.name}
            </option>
          ))}
        </select>
      </div>
      <div>
        <label className="text-xs font-semibold text-slate-600 block mb-1">Câu hỏi (English)</label>
        <textarea
          value={text}
          onChange={(e) => setText(e.target.value)}
          required
          rows={2}
          className="w-full border rounded px-3 py-2"
        />
      </div>
      <div>
        <label className="text-xs font-semibold text-slate-600 block mb-1">Dịch tiếng Việt</label>
        <textarea
          value={textVi}
          onChange={(e) => setTextVi(e.target.value)}
          rows={2}
          className="w-full border rounded px-3 py-2"
        />
      </div>
      <div className="flex gap-3">
        <div className="flex-1">
          <label className="text-xs font-semibold text-slate-600 block mb-1">Difficulty</label>
          <select
            value={difficulty}
            onChange={(e) => setDifficulty(e.target.value)}
            className="w-full border rounded px-3 py-2"
          >
            <option value="basic">basic</option>
            <option value="standard">standard</option>
            <option value="hard">hard</option>
          </select>
        </div>
        <div className="flex-1">
          <label className="text-xs font-semibold text-slate-600 block mb-1">Month added</label>
          <input
            type="date"
            value={monthAdded}
            onChange={(e) => setMonthAdded(e.target.value)}
            className="w-full border rounded px-3 py-2"
          />
        </div>
      </div>
      <Button type="submit" disabled={submitting || !topicId}>
        {submitting ? "Đang tạo..." : "Tạo câu hỏi + sinh sample"}
      </Button>
      {status && <p className="text-sm">{status}</p>}
    </form>
  );
}
```

- [ ] **Step 7: Admin questions API**

Create `~/Documents/speaklab/src/app/api/admin/questions/route.ts`:

```typescript
import { NextRequest, NextResponse } from "next/server";
import { createClient as createServiceClient } from "@supabase/supabase-js";
import { createClient } from "@/lib/supabase/server";
import { isAdminEmail } from "@/lib/admin";

function getAdminSupabase() {
  return createServiceClient(
    (process.env.SUPABASE_URL || process.env.NEXT_PUBLIC_SUPABASE_URL)!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!,
    { auth: { persistSession: false } }
  );
}

export async function POST(request: NextRequest) {
  const userClient = await createClient();
  const { data: { user } } = await userClient.auth.getUser();
  if (!user || !isAdminEmail(user.email)) {
    return NextResponse.json({ error: "Forbidden" }, { status: 403 });
  }

  const body = await request.json();
  const { topic_id, text, text_vi, difficulty, month_added } = body;
  if (!topic_id || !text || !difficulty || !month_added) {
    return NextResponse.json({ error: "Missing fields" }, { status: 400 });
  }

  const supabase = getAdminSupabase();
  const { data, error } = await supabase
    .from("questions")
    .insert({ topic_id, text, text_vi, difficulty, month_added })
    .select("id")
    .single();

  if (error || !data) {
    return NextResponse.json({ error: error?.message ?? "Insert failed" }, { status: 500 });
  }

  return NextResponse.json({ ok: true, id: data.id });
}
```

- [ ] **Step 8: Type-check + lint + smoke**

```bash
cd ~/Documents/speaklab
pnpm exec tsc --noEmit && pnpm lint
```

Restart `pnpm dev`. As admin (email in `ADMIN_EMAILS`), navigate to `https://speaklab.vn/admin/questions` — page loads. As non-admin, expect redirect to `/home`. Don't submit a real question yet (Task 8 wires up warmup).

- [ ] **Step 9: Commit**

```bash
cd ~/Documents/speaklab
git add .env.example src/lib/admin.ts src/lib/supabase/middleware.ts src/app/admin/ src/app/api/admin/
git commit -m "feat(admin): /admin/questions page + ADMIN_EMAILS-gated middleware + create-question API"
```

---

### Task 8: Warm-up API — generate Band 6/7/8 samples

**Files:**
- Create: `~/Documents/speaklab/src/app/api/admin/warmup/route.ts`

- [ ] **Step 1: Write warmup route**

Create `~/Documents/speaklab/src/app/api/admin/warmup/route.ts`:

```typescript
import { NextRequest, NextResponse } from "next/server";
import { createClient } from "@/lib/supabase/server";
import { isAdminEmail } from "@/lib/admin";

const BASE_URL = process.env.INTERNAL_BASE_URL || "http://localhost:3000";

export async function POST(request: NextRequest) {
  const userClient = await createClient();
  const { data: { user } } = await userClient.auth.getUser();
  if (!user || !isAdminEmail(user.email)) {
    return NextResponse.json({ error: "Forbidden" }, { status: 403 });
  }

  const questionId = request.nextUrl.searchParams.get("question_id");
  if (!questionId) {
    return NextResponse.json({ error: "Missing question_id" }, { status: 400 });
  }

  const cookie = request.headers.get("cookie") ?? "";
  const results = await Promise.allSettled(
    [6, 7, 8].map(async (band) => {
      const res = await fetch(`${BASE_URL}/api/ai/sample?question_id=${questionId}&band=${band}`, {
        headers: { cookie },
        cache: "no-store",
      });
      const data = await res.json().catch(() => ({}));
      return { band, status: res.status, source: data.source ?? "error" };
    })
  );

  return NextResponse.json({
    ok: true,
    question_id: questionId,
    results: results.map((r) => (r.status === "fulfilled" ? r.value : { error: String(r.reason) })),
  });
}
```

- [ ] **Step 2: Type-check + lint**

```bash
cd ~/Documents/speaklab
pnpm exec tsc --noEmit && pnpm lint
```

Expected: pass.

- [ ] **Step 3: Manual smoke**

As admin in browser, navigate to `/admin/questions`, fill form (pick an existing topic, type any English question + Vietnamese translation, leave difficulty=standard), submit. Wait ~30s. Then:

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "select question_id, band, length(text) from ai_samples where question_id = (select id from questions order by created_at desc limit 1);"
```

Expected: 3 rows (band 6, 7, 8) with non-zero `text` length.

- [ ] **Step 4: Cleanup smoke-test question**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "delete from ai_samples where question_id = (select id from questions order by created_at desc limit 1); delete from questions where id = (select id from questions order by created_at desc limit 1);"
```

(Adjust if you want to keep the test question.)

- [ ] **Step 5: Commit**

```bash
cd ~/Documents/speaklab
git add src/app/api/admin/warmup/route.ts
git commit -m "feat(admin): /api/admin/warmup — sinh sẵn Band 6/7/8 sample cho 1 question"
```

---

### Task 9: E2E tests — free plan blocking + admin route gating

**Files:**
- Create: `~/Documents/speaklab/e2e/free-plan-paywall.spec.ts`
- Create: `~/Documents/speaklab/e2e/admin-gate.spec.ts`

- [ ] **Step 1: Free plan paywall E2E**

Create `~/Documents/speaklab/e2e/free-plan-paywall.spec.ts`:

```typescript
import { test, expect } from "@playwright/test";
import { execSync } from "node:child_process";

test("free user (post-trial) is blocked from Mode Thi thử + Mock Test + Part 2/3", async ({ page }) => {
  test.setTimeout(120_000);
  const email = `fp-${Date.now()}@speaklab.test`;
  const password = "TestPass123!";

  await page.goto("https://speaklab.vn/signup");
  await page.getByLabel("Tên của bạn").fill("Free Plan");
  await page.getByLabel("Email").fill(email);
  await page.getByLabel("Mật khẩu").fill(password);
  await page.getByRole("button", { name: /Đăng ký/ }).click();
  await expect(page).toHaveURL(/\/onboarding/, { timeout: 15000 });
  for (let i = 0; i < 4; i++) {
    await page.getByRole("button", { name: /Tiếp theo/ }).click();
  }
  await page.getByRole("button", { name: /Hometown/ }).first().click();
  await page.getByRole("button", { name: /Tiếp theo/ }).click();
  await page.getByRole("button", { name: /Vào Dashboard/ }).click();
  await expect(page).toHaveURL(/\/home/, { timeout: 15000 });

  // Force user to free + expired trial
  execSync(
    `docker exec supabase-db-speaklab psql -U postgres -d postgres -c "update public.profiles set plan='free', trial_ends_at = now() - interval '1 day' where id = (select id from auth.users where email='${email}');"`
  );

  // Dashboard: Mock Test locked
  await page.goto("https://speaklab.vn/home");
  await expect(page.getByText(/🔒 Mock Test Full/)).toBeVisible({ timeout: 10000 });

  // Practice: Part 2/3 locked
  await page.goto("https://speaklab.vn/practice");
  await expect(page.getByText(/Free plan chỉ luyện Part 1/)).toBeVisible();
  await expect(page.getByText(/Part 2/)).toBeVisible();

  // /api/mock-test/questions → 403
  const apiRes = await page.request.get("https://speaklab.vn/api/mock-test/questions");
  expect(apiRes.status()).toBe(403);

  // /mode=test on a question → server banner shown
  await page.getByRole("link", { name: /Hometown/ }).first().click();
  const firstQ = page.locator("a[href*='/practice/q/']").first();
  await firstQ.click();
  await page.goto(page.url() + "?mode=test");
  await expect(page.getByText(/Mode Thi thử dành cho gói trả phí/)).toBeVisible({ timeout: 10000 });
});
```

- [ ] **Step 2: Admin gate E2E**

Create `~/Documents/speaklab/e2e/admin-gate.spec.ts`:

```typescript
import { test, expect } from "@playwright/test";

test("non-admin user is redirected away from /admin/questions", async ({ page }) => {
  test.setTimeout(60_000);
  const email = `stranger-${Date.now()}@speaklab.test`;
  const password = "TestPass123!";

  await page.goto("https://speaklab.vn/signup");
  await page.getByLabel("Tên của bạn").fill("Stranger");
  await page.getByLabel("Email").fill(email);
  await page.getByLabel("Mật khẩu").fill(password);
  await page.getByRole("button", { name: /Đăng ký/ }).click();
  await expect(page).toHaveURL(/\/onboarding/, { timeout: 15000 });
  for (let i = 0; i < 4; i++) {
    await page.getByRole("button", { name: /Tiếp theo/ }).click();
  }
  await page.getByRole("button", { name: /Hometown/ }).first().click();
  await page.getByRole("button", { name: /Tiếp theo/ }).click();
  await page.getByRole("button", { name: /Vào Dashboard/ }).click();
  await expect(page).toHaveURL(/\/home/, { timeout: 15000 });

  await page.goto("https://speaklab.vn/admin/questions");
  await expect(page).toHaveURL(/\/home/, { timeout: 10000 });

  const apiRes = await page.request.get("https://speaklab.vn/api/admin/questions");
  expect([403, 405]).toContain(apiRes.status()); // 405 if Next routing rejects GET, 403 from handler
});
```

- [ ] **Step 3: Run all E2E**

```bash
cd ~/Documents/speaklab
pnpm e2e 2>&1 | tail -30
```

Expected: 8 passed (6 existing + 2 new).

- [ ] **Step 4: Cleanup test users**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "delete from auth.users where email like 'fp-%@speaklab.test' or email like 'stranger-%@speaklab.test';"
```

- [ ] **Step 5: Commit**

```bash
cd ~/Documents/speaklab
git add e2e/free-plan-paywall.spec.ts e2e/admin-gate.spec.ts
git commit -m "test(e2e): free-plan paywall enforcement + admin route gating"
```

---

### Task 10: Mark Phase 5 done + push

**Files:**
- Modify: `/Users/server/Downloads/Speaklab.vn/docs/superpowers/specs/2026-04-29-speaklab-design.md` (Section 11 bullet 6)

- [ ] **Step 1: Update spec**

Edit `/Users/server/Downloads/Speaklab.vn/docs/superpowers/specs/2026-04-29-speaklab-design.md`. Find:

```
6. **Phase 5 — Free plan paywall + monthly content pipeline** (3–5 ngày): middleware, daily_usage tracking, admin upload UI.
```

Replace with:

```
6. **Phase 5 — Free plan paywall + monthly content pipeline** ✅ **DONE 2026-05-15** — migration 005 (daily_usage + RPCs), getEffectivePlan with auto-trial-downgrade, API guards on /api/practice/score + /api/mock-test/* + /api/ai/sample (band 6/8) + custom_question, PaywallModal + Part 2/3 lock + Mock Test lock in UI, /admin/questions UI + /api/admin/{questions,warmup} routes guarded by ADMIN_EMAILS, 8/8 E2E passing.
```

- [ ] **Step 2: Push all commits**

```bash
cd ~/Documents/speaklab
git push
git log --oneline | head -12
```

Expected: 10 new commits on top of `7fcba1b feat(mock-test)...`.

- [ ] **Step 3: Final summary**

```bash
echo "════════════════════════════════"
echo "🎉 PHASE 5 COMPLETE"
echo "════════════════════════════════"
echo "Live: https://speaklab.vn"
echo "Admin: https://speaklab.vn/admin/questions"
echo "Total commits: $(git -C ~/Documents/speaklab log --oneline | wc -l | tr -d ' ')"
git -C ~/Documents/speaklab log --oneline | head -12
```

---

## Phase 5 Done — what's next

**Next: Phase 6** — Polish + Landing public + Launch:
- Mockup `00-landing.html` → `/` route public (SEO + hero + demo card)
- `/pricing` page (gói trả phí copy + manual contact để upgrade)
- Final polish UI, mobile responsive audit
- Production checklist (logs, backups, monitoring)

## Out of scope for Phase 5

- Stripe / VNPay automated billing (manual upgrade — admin flips `plan='paid'` via psql)
- Reset trial flow (no UI để admin reset trial cho user)
- Free-plan upgrade prompts based on attempt frequency (no telemetry-driven nudges)
- Warm-up via Postgres pg_cron (synchronous fire-and-forget từ admin button thay vào)
- Bulk-upload câu hỏi CSV (1 form 1 câu only)
- Admin dashboard cost analytics (xem `ai_cost_usd` aggregation — defer to Phase 6+)
- Per-user soft warning banner UI khi `>=20/day` paid plan (chỉ trả header `X-Usage-Warning`, không hiện UI banner)
- `/pricing` page (created as stub link `/pricing` — full pricing UI là Phase 6)
- Reset daily_usage giờ Việt Nam (dùng UTC `current_date` của Postgres — chấp nhận edge case quanh 7am VN)
