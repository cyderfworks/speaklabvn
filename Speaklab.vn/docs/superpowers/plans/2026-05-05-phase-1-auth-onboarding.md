# SpeakLab.vn — Phase 1 Auth + Onboarding Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Wire Supabase Auth (email/password) + create `profiles` table with RLS + build 5-step onboarding flow that captures user preferences and starts a 14-day trial. After Phase 1, a fresh visitor can sign up → complete onboarding → land on a protected `/home` placeholder.

**Architecture:** Next.js Server Actions (App Router) for auth mutations. Supabase migrations as SQL files committed to repo + applied to dedicated instance via Supabase Studio SQL editor or psql. Auth state propagated via `@supabase/ssr` cookies. Middleware redirects unauthenticated users on protected routes. Onboarding is single page with 5 step states (matches mockup `03-onboarding.html`), saves to `profiles` table on submit.

**Tech Stack:** Next.js 16 + React 19 + TypeScript + Tailwind v4 + shadcn/ui (existing) · `@supabase/ssr` + `@supabase/supabase-js` (existing) · Supabase Postgres (dedicated instance at `https://api.speaklab.vn`) · Server Actions · Playwright for E2E.

**Spec:** `~/Downloads/Speaklab.vn/docs/superpowers/specs/2026-04-29-speaklab-design.md` (Section 3.1 schema, Section 5.2 onboarding, Section 6 auth & pricing).

**Phase 0 outputs already in place:**
- Repo `github.com/nttung182-lang/speaklab` (private), branch `main`, 9 commits.
- Live at `https://speaklab.vn` (PM2 production), `https://api.speaklab.vn` (Supabase, 13 containers healthy).
- `.env.local` has working `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`.
- shadcn components installed: Button, Card, Tabs.

**Phase 1 Definition of Done:**
- ✅ `profiles` table exists with all spec fields, RLS enabled, trigger auto-creates profile on auth.users insert with 14-day trial defaults
- ✅ Migration SQL committed to repo at `supabase/migrations/2026-05-05-001_profiles.sql`
- ✅ User can sign up at `/signup` (email + password)
- ✅ User can sign in at `/signin`, sign out from anywhere
- ✅ Middleware redirects unauthenticated users from `/onboarding` and `/home` to `/signin`
- ✅ Onboarding flow at `/onboarding` collects 5 steps + welcome, persists to profile
- ✅ Dashboard placeholder at `/home` shows greeting "Xin chào, {full_name}!" + trial badge "Còn X ngày dùng thử"
- ✅ Playwright E2E: signup → onboarding → home full happy path passes
- ✅ All commits pushed, `nttung.182@gmail.com` author

---

### Task 1: Create profiles table migration + apply to Supabase

**Files:**
- Create: `~/Documents/speaklab/supabase/migrations/2026-05-05-001_profiles.sql`

- [ ] **Step 1: Create migrations directory**

```bash
mkdir -p ~/Documents/speaklab/supabase/migrations
```

- [ ] **Step 2: Write migration SQL**

Create `~/Documents/speaklab/supabase/migrations/2026-05-05-001_profiles.sql`:

```sql
-- Phase 1 — Profiles table + auto-create-on-signup + RLS
-- Spec: docs/superpowers/specs/2026-04-29-speaklab-design.md Section 3.1

create table if not exists public.profiles (
  id uuid references auth.users on delete cascade primary key,
  full_name text,
  avatar_url text,
  current_band_estimate decimal(3,1),
  target_band decimal(3,1),
  exam_date date,
  daily_minutes int,
  preferred_topics text[] default '{}',
  trial_started_at timestamptz not null default now(),
  trial_ends_at timestamptz not null default (now() + interval '14 days'),
  plan text not null default 'trial' check (plan in ('trial','free','paid')),
  onboarding_completed_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

alter table public.profiles enable row level security;

drop policy if exists "Users can read own profile" on public.profiles;
create policy "Users can read own profile"
  on public.profiles for select
  using (auth.uid() = id);

drop policy if exists "Users can update own profile" on public.profiles;
create policy "Users can update own profile"
  on public.profiles for update
  using (auth.uid() = id);

create or replace function public.handle_updated_at()
returns trigger as $$
begin
  new.updated_at = now();
  return new;
end;
$$ language plpgsql;

drop trigger if exists on_profile_updated on public.profiles;
create trigger on_profile_updated
  before update on public.profiles
  for each row
  execute function public.handle_updated_at();

create or replace function public.handle_new_user()
returns trigger as $$
begin
  insert into public.profiles (id, full_name)
  values (
    new.id,
    coalesce(new.raw_user_meta_data->>'full_name', split_part(new.email, '@', 1))
  );
  return new;
end;
$$ language plpgsql security definer;

drop trigger if exists on_auth_user_created on auth.users;
create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function public.handle_new_user();

create index if not exists profiles_plan_idx on public.profiles(plan);
create index if not exists profiles_trial_ends_at_idx on public.profiles(trial_ends_at) where plan = 'trial';
```

- [ ] **Step 3: Apply migration via psql**

```bash
docker exec -i supabase-db-speaklab psql -U postgres -d postgres < ~/Documents/speaklab/supabase/migrations/2026-05-05-001_profiles.sql
```

Expected: success messages, no errors.

- [ ] **Step 4: Verify table exists**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "\d public.profiles" 2>&1 | head -30
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "select count(*) from public.profiles;" 2>&1
```

Expected: 14 columns shown. count = 0.

- [ ] **Step 5: Test trigger via Supabase Auth API**

```bash
ANON=$(grep "^NEXT_PUBLIC_SUPABASE_ANON_KEY=" ~/Documents/speaklab/.env.local | cut -d= -f2)
curl -s -X POST "https://api.speaklab.vn/auth/v1/signup" \
  -H "apikey: $ANON" \
  -H "Content-Type: application/json" \
  -d '{"email":"smoketest@speaklab.vn","password":"SmokeTest123!"}' | head -c 300
```

Then verify profile row created:
```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "select id, full_name, plan, trial_ends_at from public.profiles where full_name='smoketest';"
```

Expected: 1 row with plan='trial', trial_ends_at ~14 days from now.

- [ ] **Step 6: Cleanup test user**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "delete from auth.users where email='smoketest@speaklab.vn';"
```

- [ ] **Step 7: Commit migration**

```bash
cd ~/Documents/speaklab
git add supabase/migrations/2026-05-05-001_profiles.sql
git commit -m "feat(db): profiles table + auto-create trigger + RLS (migration 001)"
```

---

### Task 2: Auth Server Actions (signup, signin, signout)

**Files:**
- Create: `~/Documents/speaklab/src/app/auth/actions.ts`

- [ ] **Step 1: Create auth Server Actions**

Create `~/Documents/speaklab/src/app/auth/actions.ts`:

```typescript
"use server";

import { createClient } from "@/lib/supabase/server";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

export async function signup(formData: FormData) {
  const supabase = await createClient();

  const email = String(formData.get("email") ?? "").trim().toLowerCase();
  const password = String(formData.get("password") ?? "");
  const fullName = String(formData.get("full_name") ?? "").trim();

  if (!email || !password || password.length < 8) {
    return { error: "Email và mật khẩu (≥ 8 ký tự) bắt buộc." };
  }

  const { data, error } = await supabase.auth.signUp({
    email,
    password,
    options: {
      data: { full_name: fullName || email.split("@")[0] },
      emailRedirectTo: `${process.env.NEXT_PUBLIC_APP_URL}/auth/callback`,
    },
  });

  if (error) return { error: error.message };

  revalidatePath("/", "layout");

  if (data.session) {
    redirect("/onboarding");
  }
  redirect("/auth/check-email");
}

export async function signin(formData: FormData) {
  const supabase = await createClient();

  const email = String(formData.get("email") ?? "").trim().toLowerCase();
  const password = String(formData.get("password") ?? "");

  if (!email || !password) {
    return { error: "Email và mật khẩu bắt buộc." };
  }

  const { error } = await supabase.auth.signInWithPassword({ email, password });
  if (error) return { error: error.message };

  revalidatePath("/", "layout");

  const { data: profile } = await supabase
    .from("profiles")
    .select("onboarding_completed_at")
    .single();

  if (!profile?.onboarding_completed_at) {
    redirect("/onboarding");
  }
  redirect("/home");
}

export async function signout() {
  const supabase = await createClient();
  await supabase.auth.signOut();
  revalidatePath("/", "layout");
  redirect("/");
}
```

- [ ] **Step 2: Typecheck**

```bash
cd ~/Documents/speaklab
pnpm tsc --noEmit
```

Expected: 0 errors.

- [ ] **Step 3: Commit**

```bash
cd ~/Documents/speaklab
git add src/app/auth/actions.ts
git commit -m "feat(auth): Server Actions for signup/signin/signout"
```

---

### Task 3: /signup page + check-email page

**Files:**
- Create: `~/Documents/speaklab/src/app/signup/page.tsx`
- Create: `~/Documents/speaklab/src/app/auth/check-email/page.tsx`

- [ ] **Step 1: Create signup page**

Create `~/Documents/speaklab/src/app/signup/page.tsx`:

```tsx
import Link from "next/link";
import { signup } from "@/app/auth/actions";
import { Button } from "@/components/ui/button";

export default function SignupPage() {
  return (
    <main className="min-h-screen flex items-center justify-center p-6">
      <div className="bg-white rounded-2xl border border-slate-200 p-10 max-w-md w-full shadow-sm">
        <div className="text-center mb-6">
          <div className="inline-flex items-center gap-2 mb-4">
            <span className="w-10 h-10 rounded-lg bg-gradient-to-br from-brand-violet to-brand-teal flex items-center justify-center overflow-hidden">
              <img
                src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png"
                alt="SpeakLab"
                className="w-7 h-7 object-contain"
              />
            </span>
            <span className="text-2xl font-bold text-brand-navy">SpeakLab</span>
          </div>
          <h1 className="text-2xl font-bold text-brand-navy mb-1">Tạo tài khoản miễn phí</h1>
          <p className="text-slate-500 text-sm">14 ngày dùng thử full · không cần thẻ tín dụng</p>
        </div>

        <form action={signup} className="space-y-4">
          <div>
            <label htmlFor="full_name" className="block text-sm font-semibold text-brand-navy mb-1">
              Tên của bạn
            </label>
            <input
              id="full_name"
              name="full_name"
              type="text"
              autoComplete="name"
              placeholder="Nguyễn Văn A"
              className="w-full px-4 py-2.5 border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-brand-violet"
            />
          </div>
          <div>
            <label htmlFor="email" className="block text-sm font-semibold text-brand-navy mb-1">
              Email
            </label>
            <input
              id="email"
              name="email"
              type="email"
              required
              autoComplete="email"
              placeholder="ban@email.com"
              className="w-full px-4 py-2.5 border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-brand-violet"
            />
          </div>
          <div>
            <label htmlFor="password" className="block text-sm font-semibold text-brand-navy mb-1">
              Mật khẩu
            </label>
            <input
              id="password"
              name="password"
              type="password"
              required
              minLength={8}
              autoComplete="new-password"
              placeholder="≥ 8 ký tự"
              className="w-full px-4 py-2.5 border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-brand-violet"
            />
          </div>
          <Button type="submit" className="w-full">
            Đăng ký
          </Button>
        </form>

        <p className="text-center text-sm text-slate-500 mt-5">
          Đã có tài khoản?{" "}
          <Link href="/signin" className="text-brand-violet font-semibold hover:underline">
            Đăng nhập
          </Link>
        </p>
      </div>
    </main>
  );
}
```

- [ ] **Step 2: Create check-email page**

Create `~/Documents/speaklab/src/app/auth/check-email/page.tsx`:

```tsx
export default function CheckEmailPage() {
  return (
    <main className="min-h-screen flex items-center justify-center p-6">
      <div className="bg-white rounded-2xl border border-slate-200 p-10 max-w-md w-full text-center shadow-sm">
        <div className="text-5xl mb-4">📩</div>
        <h1 className="text-2xl font-bold text-brand-navy mb-2">Kiểm tra email</h1>
        <p className="text-slate-500">
          Mình đã gửi link xác nhận tới email của bạn. Click vào link để hoàn tất đăng ký.
        </p>
      </div>
    </main>
  );
}
```

- [ ] **Step 3: Build + restart + verify**

```bash
cd ~/Documents/speaklab
pnpm build 2>&1 | tail -10
pm2 restart speaklab
sleep 3
curl -s -o /dev/null -w "%{http_code}\n" https://speaklab.vn/signup
curl -s -o /dev/null -w "%{http_code}\n" https://speaklab.vn/auth/check-email
```

Expected: 200, 200.

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab
git add -A
git commit -m "feat(auth): /signup page + /auth/check-email page"
```

---

### Task 4: /signin page

**Files:**
- Create: `~/Documents/speaklab/src/app/signin/page.tsx`

- [ ] **Step 1: Create signin page**

Create `~/Documents/speaklab/src/app/signin/page.tsx`:

```tsx
import Link from "next/link";
import { signin } from "@/app/auth/actions";
import { Button } from "@/components/ui/button";

export default function SigninPage() {
  return (
    <main className="min-h-screen flex items-center justify-center p-6">
      <div className="bg-white rounded-2xl border border-slate-200 p-10 max-w-md w-full shadow-sm">
        <div className="text-center mb-6">
          <div className="inline-flex items-center gap-2 mb-4">
            <span className="w-10 h-10 rounded-lg bg-gradient-to-br from-brand-violet to-brand-teal flex items-center justify-center overflow-hidden">
              <img
                src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png"
                alt="SpeakLab"
                className="w-7 h-7 object-contain"
              />
            </span>
            <span className="text-2xl font-bold text-brand-navy">SpeakLab</span>
          </div>
          <h1 className="text-2xl font-bold text-brand-navy mb-1">Đăng nhập</h1>
          <p className="text-slate-500 text-sm">Tiếp tục luyện IELTS Speaking</p>
        </div>

        <form action={signin} className="space-y-4">
          <div>
            <label htmlFor="email" className="block text-sm font-semibold text-brand-navy mb-1">
              Email
            </label>
            <input
              id="email"
              name="email"
              type="email"
              required
              autoComplete="email"
              className="w-full px-4 py-2.5 border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-brand-violet"
            />
          </div>
          <div>
            <label htmlFor="password" className="block text-sm font-semibold text-brand-navy mb-1">
              Mật khẩu
            </label>
            <input
              id="password"
              name="password"
              type="password"
              required
              autoComplete="current-password"
              className="w-full px-4 py-2.5 border border-slate-200 rounded-lg focus:outline-none focus:ring-2 focus:ring-brand-violet"
            />
          </div>
          <Button type="submit" className="w-full">
            Đăng nhập
          </Button>
        </form>

        <p className="text-center text-sm text-slate-500 mt-5">
          Chưa có tài khoản?{" "}
          <Link href="/signup" className="text-brand-violet font-semibold hover:underline">
            Đăng ký miễn phí
          </Link>
        </p>
      </div>
    </main>
  );
}
```

- [ ] **Step 2: Build + verify**

```bash
cd ~/Documents/speaklab
pnpm build 2>&1 | tail -10
pm2 restart speaklab
sleep 3
curl -s -o /dev/null -w "%{http_code}\n" https://speaklab.vn/signin
```

Expected: 200.

- [ ] **Step 3: Commit**

```bash
cd ~/Documents/speaklab
git add src/app/signin/page.tsx
git commit -m "feat(auth): /signin page"
```

---

### Task 5: Auth middleware for protected routes

**Files:**
- Create: `~/Documents/speaklab/src/middleware.ts`
- Create: `~/Documents/speaklab/src/lib/supabase/middleware.ts`

- [ ] **Step 1: Create middleware helper**

Create `~/Documents/speaklab/src/lib/supabase/middleware.ts`:

```typescript
import { createServerClient } from "@supabase/ssr";
import { NextResponse, type NextRequest } from "next/server";

export async function updateSession(request: NextRequest) {
  let supabaseResponse = NextResponse.next({ request });

  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll();
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value }) =>
            request.cookies.set(name, value)
          );
          supabaseResponse = NextResponse.next({ request });
          cookiesToSet.forEach(({ name, value, options }) =>
            supabaseResponse.cookies.set(name, value, options)
          );
        },
      },
    }
  );

  const {
    data: { user },
  } = await supabase.auth.getUser();

  const path = request.nextUrl.pathname;
  const isProtected = path.startsWith("/onboarding") || path.startsWith("/home");
  const isAuthPage = path === "/signin" || path === "/signup";

  if (isProtected && !user) {
    const url = request.nextUrl.clone();
    url.pathname = "/signin";
    return NextResponse.redirect(url);
  }

  if (isAuthPage && user) {
    const url = request.nextUrl.clone();
    url.pathname = "/home";
    return NextResponse.redirect(url);
  }

  return supabaseResponse;
}
```

- [ ] **Step 2: Create root middleware**

Create `~/Documents/speaklab/src/middleware.ts`:

```typescript
import { type NextRequest } from "next/server";
import { updateSession } from "@/lib/supabase/middleware";

export async function middleware(request: NextRequest) {
  return await updateSession(request);
}

export const config = {
  matcher: [
    "/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp|ico)$).*)",
  ],
};
```

- [ ] **Step 3: Build + restart + verify redirects**

```bash
cd ~/Documents/speaklab
pnpm build 2>&1 | tail -10
pm2 restart speaklab
sleep 3
curl -s -o /dev/null -w "/home unauth: %{http_code} → %{redirect_url}\n" https://speaklab.vn/home
curl -s -o /dev/null -w "/onboarding unauth: %{http_code} → %{redirect_url}\n" https://speaklab.vn/onboarding
curl -s -o /dev/null -w "/ public: %{http_code}\n" https://speaklab.vn/
curl -s -o /dev/null -w "/signin public: %{http_code}\n" https://speaklab.vn/signin
```

Expected:
- `/home unauth: 307 → https://speaklab.vn/signin`
- `/onboarding unauth: 307 → https://speaklab.vn/signin`
- `/ public: 200`
- `/signin public: 200`

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab
git add -A
git commit -m "feat(auth): middleware redirects for protected routes"
```

---

### Task 6: /onboarding flow with 5 steps + welcome + save

**Files:**
- Create: `~/Documents/speaklab/src/app/onboarding/page.tsx`
- Create: `~/Documents/speaklab/src/app/onboarding/actions.ts`

- [ ] **Step 1: Create onboarding Server Action**

Create `~/Documents/speaklab/src/app/onboarding/actions.ts`:

```typescript
"use server";

import { createClient } from "@/lib/supabase/server";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

export type OnboardingPayload = {
  goal: "ielts" | "communication";
  level: "beginner" | "intermediate" | "advanced";
  current_band_estimate: number;
  target_band: number;
  exam_date: string | null;
  daily_minutes: number;
  preferred_topics: string[];
};

export async function saveOnboarding(payload: OnboardingPayload) {
  const supabase = await createClient();

  const { data: { user } } = await supabase.auth.getUser();
  if (!user) return { error: "Not authenticated" };

  const { error } = await supabase
    .from("profiles")
    .update({
      current_band_estimate: payload.current_band_estimate,
      target_band: payload.target_band,
      exam_date: payload.exam_date,
      daily_minutes: payload.daily_minutes,
      preferred_topics: payload.preferred_topics,
      onboarding_completed_at: new Date().toISOString(),
    })
    .eq("id", user.id);

  if (error) return { error: error.message };

  revalidatePath("/", "layout");
  redirect("/home");
}
```

- [ ] **Step 2: Create onboarding page (client component, 5 steps)**

Create `~/Documents/speaklab/src/app/onboarding/page.tsx`:

```tsx
"use client";

import { useState } from "react";
import { Button } from "@/components/ui/button";
import { saveOnboarding } from "./actions";

const TOPICS = [
  { id: "hometown", emoji: "🏠", label: "Hometown" },
  { id: "work", emoji: "💼", label: "Work" },
  { id: "music", emoji: "🎵", label: "Music" },
  { id: "movies", emoji: "🎬", label: "Movies" },
  { id: "travel", emoji: "🌍", label: "Travel" },
  { id: "technology", emoji: "📱", label: "Technology" },
  { id: "food", emoji: "🍜", label: "Food" },
  { id: "studies", emoji: "📚", label: "Studies" },
  { id: "sports", emoji: "🏃", label: "Sports" },
  { id: "family", emoji: "👨‍👩‍👧", label: "Family" },
  { id: "shopping", emoji: "🛍", label: "Shopping" },
  { id: "holidays", emoji: "🎉", label: "Holidays" },
];

export default function OnboardingPage() {
  const [step, setStep] = useState(0);
  const [goal, setGoal] = useState<"ielts" | "communication">("ielts");
  const [level, setLevel] = useState<"beginner" | "intermediate" | "advanced">("intermediate");
  const [currentBand, setCurrentBand] = useState(6.0);
  const [targetBand, setTargetBand] = useState(7.0);
  const [examDate, setExamDate] = useState("");
  const [dailyMinutes, setDailyMinutes] = useState(30);
  const [topics, setTopics] = useState<string[]>([]);
  const [submitting, setSubmitting] = useState(false);

  const next = () => setStep((s) => Math.min(s + 1, 5));
  const back = () => setStep((s) => Math.max(s - 1, 0));

  const toggleTopic = (id: string) => {
    setTopics((t) => (t.includes(id) ? t.filter((x) => x !== id) : [...t, id]));
  };

  const submit = async () => {
    setSubmitting(true);
    await saveOnboarding({
      goal, level,
      current_band_estimate: currentBand,
      target_band: targetBand,
      exam_date: examDate || null,
      daily_minutes: dailyMinutes,
      preferred_topics: topics,
    });
  };

  return (
    <main className="min-h-screen flex items-center justify-center p-6">
      <div className="bg-white rounded-2xl border border-slate-200 p-10 max-w-2xl w-full shadow-sm">
        <div className="flex gap-1.5 mb-8">
          {[0, 1, 2, 3, 4].map((i) => (
            <div
              key={i}
              className={`flex-1 h-1.5 rounded-full ${i <= step ? "bg-brand-violet" : "bg-slate-200"}`}
            />
          ))}
        </div>

        {step === 0 && (
          <div>
            <h1 className="text-2xl font-bold text-brand-navy mb-2">Bạn muốn luyện gì?</h1>
            <p className="text-slate-500 text-sm mb-6">Chọn mục tiêu chính. Có thể đổi sau.</p>
            <div className="grid grid-cols-2 gap-4">
              <button
                onClick={() => setGoal("ielts")}
                className={`p-6 rounded-xl border-2 text-left ${goal === "ielts" ? "border-brand-violet bg-brand-violet/5" : "border-slate-200"}`}
              >
                <div className="text-3xl mb-2">🎓</div>
                <div className="font-bold text-brand-navy">IELTS Speaking</div>
                <div className="text-xs text-slate-500 mt-1">Part 1/2/3, AI chấm 4 tiêu chí band</div>
              </button>
              <button
                disabled
                className="p-6 rounded-xl border-2 border-slate-200 text-left opacity-50 cursor-not-allowed"
              >
                <div className="text-3xl mb-2">💬</div>
                <div className="font-bold text-brand-navy">Giao tiếp</div>
                <div className="text-xs text-slate-500 mt-1">Sắp ra mắt</div>
              </button>
            </div>
          </div>
        )}

        {step === 1 && (
          <div>
            <h1 className="text-2xl font-bold text-brand-navy mb-2">Trình độ hiện tại?</h1>
            <p className="text-slate-500 text-sm mb-6">Để AI điều chỉnh độ khó phù hợp.</p>
            <div className="grid grid-cols-3 gap-3 mb-6">
              {[
                { id: "beginner", emoji: "🌱", label: "Mới bắt đầu" },
                { id: "intermediate", emoji: "🌿", label: "Trung cấp" },
                { id: "advanced", emoji: "🌳", label: "Nâng cao" },
              ].map((l) => (
                <button
                  key={l.id}
                  onClick={() => setLevel(l.id as "beginner" | "intermediate" | "advanced")}
                  className={`p-4 rounded-xl border-2 text-center ${level === l.id ? "border-brand-violet bg-brand-violet/5" : "border-slate-200"}`}
                >
                  <div className="text-2xl mb-1">{l.emoji}</div>
                  <div className="font-semibold text-sm text-brand-navy">{l.label}</div>
                </button>
              ))}
            </div>
            <div className="bg-slate-50 rounded-xl p-4">
              <div className="text-xs text-slate-500 mb-2 uppercase tracking-wide">
                Band ước lượng: {currentBand.toFixed(1)}
              </div>
              <input
                type="range"
                min={4}
                max={9}
                step={0.5}
                value={currentBand}
                onChange={(e) => setCurrentBand(parseFloat(e.target.value))}
                className="w-full"
              />
              <div className="flex justify-between text-xs text-slate-400 mt-1">
                <span>4.0</span>
                <span>9.0</span>
              </div>
            </div>
          </div>
        )}

        {step === 2 && (
          <div>
            <h1 className="text-2xl font-bold text-brand-navy mb-2">Mục tiêu band &amp; ngày thi?</h1>
            <p className="text-slate-500 text-sm mb-6">App sẽ gợi ý lộ trình.</p>
            <div className="grid grid-cols-4 gap-2 mb-6">
              {[6.0, 6.5, 7.0, 7.5].map((b) => (
                <button
                  key={b}
                  onClick={() => setTargetBand(b)}
                  className={`p-3 rounded-xl border-2 text-center ${targetBand === b ? "border-brand-violet bg-brand-violet/5" : "border-slate-200"}`}
                >
                  <div className="text-xl font-bold text-brand-navy">{b.toFixed(1)}</div>
                </button>
              ))}
            </div>
            <div>
              <label className="text-xs text-slate-500 mb-2 block uppercase tracking-wide">
                Ngày thi (optional)
              </label>
              <input
                type="date"
                value={examDate}
                onChange={(e) => setExamDate(e.target.value)}
                className="w-full px-4 py-2.5 border border-slate-200 rounded-lg"
              />
            </div>
          </div>
        )}

        {step === 3 && (
          <div>
            <h1 className="text-2xl font-bold text-brand-navy mb-2">Thời gian luyện mỗi ngày?</h1>
            <p className="text-slate-500 text-sm mb-6">Định kích thước "Bài tập hôm nay".</p>
            <div className="grid grid-cols-4 gap-3">
              {[15, 30, 60, 90].map((m) => (
                <button
                  key={m}
                  onClick={() => setDailyMinutes(m)}
                  className={`p-4 rounded-xl border-2 text-center ${dailyMinutes === m ? "border-brand-violet bg-brand-violet/5" : "border-slate-200"}`}
                >
                  <div className="text-xl mb-1">⏱</div>
                  <div className="font-bold text-sm text-brand-navy">{m} phút</div>
                </button>
              ))}
            </div>
          </div>
        )}

        {step === 4 && (
          <div>
            <h1 className="text-2xl font-bold text-brand-navy mb-2">Topic ưu tiên?</h1>
            <p className="text-slate-500 text-sm mb-6">Chọn 3-5 topic. Đã chọn: {topics.length}</p>
            <div className="grid grid-cols-3 gap-2">
              {TOPICS.map((t) => (
                <button
                  key={t.id}
                  onClick={() => toggleTopic(t.id)}
                  className={`p-3 rounded-xl border-2 flex items-center gap-2 ${topics.includes(t.id) ? "border-brand-violet bg-brand-violet/5" : "border-slate-200"}`}
                >
                  <span className="text-lg">{t.emoji}</span>
                  <span className="text-sm text-brand-navy font-medium">{t.label}</span>
                </button>
              ))}
            </div>
          </div>
        )}

        {step === 5 && (
          <div className="text-center py-8">
            <div className="w-20 h-20 rounded-full bg-gradient-to-br from-brand-violet to-brand-teal flex items-center justify-center text-4xl mx-auto mb-4">
              🎉
            </div>
            <h1 className="text-2xl font-bold text-brand-navy mb-2">Sẵn sàng rồi!</h1>
            <p className="text-slate-500 mb-6">Bạn được tặng <b>14 ngày dùng thử full</b>.</p>
            <div className="bg-slate-50 rounded-xl p-4 text-left max-w-md mx-auto mb-6 text-sm">
              <div className="flex justify-between py-1"><span className="text-slate-500">Mục tiêu</span><span className="font-semibold">{goal === "ielts" ? "IELTS Speaking" : "Giao tiếp"}</span></div>
              <div className="flex justify-between py-1"><span className="text-slate-500">Trình độ</span><span className="font-semibold">{level} · Band {currentBand.toFixed(1)}</span></div>
              <div className="flex justify-between py-1"><span className="text-slate-500">Mục tiêu band</span><span className="font-semibold">{targetBand.toFixed(1)}</span></div>
              {examDate && <div className="flex justify-between py-1"><span className="text-slate-500">Ngày thi</span><span className="font-semibold">{examDate}</span></div>}
              <div className="flex justify-between py-1"><span className="text-slate-500">Thời gian/ngày</span><span className="font-semibold">{dailyMinutes} phút</span></div>
              <div className="flex justify-between py-1"><span className="text-slate-500">Topic ưu tiên</span><span className="font-semibold">{topics.length} topics</span></div>
            </div>
          </div>
        )}

        <div className="flex justify-between items-center mt-8">
          {step > 0 ? (
            <button onClick={back} className="text-slate-500 text-sm">‹ Quay lại</button>
          ) : <span />}
          {step < 5 ? (
            <Button onClick={next}>Tiếp theo →</Button>
          ) : (
            <Button onClick={submit} disabled={submitting}>
              {submitting ? "Đang lưu..." : "Vào Dashboard →"}
            </Button>
          )}
        </div>
      </div>
    </main>
  );
}
```

- [ ] **Step 3: Build + restart**

```bash
cd ~/Documents/speaklab
pnpm build 2>&1 | tail -10
pm2 restart speaklab
```

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab
git add -A
git commit -m "feat(onboarding): 5-step flow + welcome + save action"
```

---

### Task 7: /home protected dashboard placeholder

**Files:**
- Create: `~/Documents/speaklab/src/app/home/page.tsx`

- [ ] **Step 1: Create dashboard placeholder**

Create `~/Documents/speaklab/src/app/home/page.tsx`:

```tsx
import { createClient } from "@/lib/supabase/server";
import { signout } from "@/app/auth/actions";
import { Button } from "@/components/ui/button";

export default async function HomePage() {
  const supabase = await createClient();
  const { data: { user } } = await supabase.auth.getUser();

  const { data: profile } = await supabase
    .from("profiles")
    .select("full_name, plan, trial_ends_at, target_band, daily_minutes, preferred_topics")
    .single();

  const trialDaysLeft = profile?.trial_ends_at
    ? Math.max(0, Math.ceil((new Date(profile.trial_ends_at).getTime() - Date.now()) / 86400000))
    : 0;

  return (
    <main className="min-h-screen p-8">
      <header className="flex justify-between items-center mb-8 max-w-4xl mx-auto">
        <div className="inline-flex items-center gap-2">
          <span className="w-10 h-10 rounded-lg bg-gradient-to-br from-brand-violet to-brand-teal flex items-center justify-center overflow-hidden">
            <img
              src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png"
              alt="SpeakLab"
              className="w-7 h-7 object-contain"
            />
          </span>
          <span className="text-xl font-bold text-brand-navy">SpeakLab</span>
        </div>
        <form action={signout}>
          <Button type="submit" variant="outline">Đăng xuất</Button>
        </form>
      </header>

      <div className="max-w-4xl mx-auto">
        {profile?.plan === "trial" && (
          <div className="bg-gradient-to-r from-amber-100 to-yellow-100 border border-amber-200 rounded-xl px-5 py-3 mb-6 flex justify-between items-center">
            <div className="text-sm text-amber-900">
              🎁 Còn <b>{trialDaysLeft} ngày</b> dùng thử full
            </div>
            <Button size="sm">Nâng cấp gói →</Button>
          </div>
        )}

        <h1 className="text-3xl font-bold text-brand-navy mb-2">
          Xin chào, {profile?.full_name ?? user?.email ?? "bạn"}! 👋
        </h1>
        <p className="text-slate-500 mb-8">Phase 1 placeholder — Phase 2 sẽ build dashboard đầy đủ.</p>

        <div className="bg-white border border-slate-200 rounded-2xl p-6">
          <h2 className="font-bold text-brand-navy mb-4">Hồ sơ của bạn</h2>
          <dl className="grid grid-cols-2 gap-4 text-sm">
            <div>
              <dt className="text-slate-500">Mục tiêu band</dt>
              <dd className="font-semibold">{profile?.target_band?.toFixed(1) ?? "—"}</dd>
            </div>
            <div>
              <dt className="text-slate-500">Thời gian/ngày</dt>
              <dd className="font-semibold">{profile?.daily_minutes ?? "—"} phút</dd>
            </div>
            <div className="col-span-2">
              <dt className="text-slate-500">Topic ưu tiên</dt>
              <dd className="font-semibold">{profile?.preferred_topics?.join(", ") || "—"}</dd>
            </div>
          </dl>
        </div>
      </div>
    </main>
  );
}
```

- [ ] **Step 2: Build + restart**

```bash
cd ~/Documents/speaklab
pnpm build 2>&1 | tail -10
pm2 restart speaklab
```

- [ ] **Step 3: Commit**

```bash
cd ~/Documents/speaklab
git add -A
git commit -m "feat(home): protected dashboard placeholder with profile + signout"
```

---

### Task 8: E2E test full happy path

**Files:**
- Modify: `/Volumes/Server SSD/speaklab-supabase/docker/.env` (set `ENABLE_EMAIL_AUTOCONFIRM=true`)
- Create: `~/Documents/speaklab/e2e/auth-onboarding.spec.ts`
- Modify: `~/Documents/speaklab/playwright.config.ts`

- [ ] **Step 1: Enable email auto-confirm in Supabase (dev convenience)**

Edit `/Volumes/Server SSD/speaklab-supabase/docker/.env` — find line `ENABLE_EMAIL_AUTOCONFIRM=` (or add if missing) → set to `true`.

```bash
grep -q "^ENABLE_EMAIL_AUTOCONFIRM=" "/Volumes/Server SSD/speaklab-supabase/docker/.env" \
  && sed -i '' 's/^ENABLE_EMAIL_AUTOCONFIRM=.*/ENABLE_EMAIL_AUTOCONFIRM=true/' "/Volumes/Server SSD/speaklab-supabase/docker/.env" \
  || echo 'ENABLE_EMAIL_AUTOCONFIRM=true' >> "/Volumes/Server SSD/speaklab-supabase/docker/.env"

cd "/Volumes/Server SSD/speaklab-supabase/docker"
docker compose -p speaklab restart auth
sleep 5
docker logs supabase-auth-speaklab 2>&1 | tail -3
```

Expected: auth restarted, `GOTRUE_MAILER_AUTOCONFIRM=true` should appear in startup logs.

- [ ] **Step 2: Update Playwright config to target production URL**

Edit `~/Documents/speaklab/playwright.config.ts`. Replace contents with:

```typescript
import { defineConfig } from "@playwright/test";

export default defineConfig({
  testDir: "./e2e",
  fullyParallel: false,
  retries: 0,
  use: { baseURL: "https://speaklab.vn" },
});
```

(Removed the `webServer` block — PM2 already serves at speaklab.vn.)

- [ ] **Step 3: Update existing smoke.spec.ts URLs to use production**

Edit `~/Documents/speaklab/e2e/smoke.spec.ts`. Replace `http://localhost:3000` with `https://speaklab.vn` in both tests:

```typescript
import { test, expect } from "@playwright/test";

test("homepage shows SpeakLab brand", async ({ page }) => {
  await page.goto("https://speaklab.vn/");
  await expect(page.getByText("SpeakLab")).toBeVisible();
  await expect(page.getByText("Luyện IELTS Speaking với AI")).toBeVisible();
  await expect(page.getByRole("button", { name: /Bắt đầu dùng thử/ })).toBeVisible();
});

test("/api/health returns ok with db connected", async ({ request }) => {
  const res = await request.get("https://speaklab.vn/api/health");
  expect(res.status()).toBe(200);
  const json = await res.json();
  expect(json.ok).toBe(true);
  expect(json.db).toBe("connected");
  expect(typeof json.time).toBe("string");
});
```

- [ ] **Step 4: Write happy-path E2E test**

Create `~/Documents/speaklab/e2e/auth-onboarding.spec.ts`:

```typescript
import { test, expect } from "@playwright/test";

test("full happy path: signup → onboarding → home", async ({ page }) => {
  const email = `test-${Date.now()}@speaklab.test`;
  const password = "TestPass123!";

  await page.goto("https://speaklab.vn/signup");
  await page.getByLabel("Tên của bạn").fill("Test User");
  await page.getByLabel("Email").fill(email);
  await page.getByLabel("Mật khẩu").fill(password);
  await page.getByRole("button", { name: /Đăng ký/ }).click();

  await expect(page).toHaveURL(/\/onboarding/, { timeout: 15000 });
  await expect(page.getByText("Bạn muốn luyện gì?")).toBeVisible();
  await page.getByRole("button", { name: /Tiếp theo/ }).click();

  await expect(page.getByText("Trình độ hiện tại?")).toBeVisible();
  await page.getByRole("button", { name: /Tiếp theo/ }).click();

  await expect(page.getByText("Mục tiêu band")).toBeVisible();
  await page.getByRole("button", { name: /Tiếp theo/ }).click();

  await expect(page.getByText("Thời gian luyện mỗi ngày?")).toBeVisible();
  await page.getByRole("button", { name: /Tiếp theo/ }).click();

  await expect(page.getByText("Topic ưu tiên?")).toBeVisible();
  await page.getByRole("button", { name: /Hometown/ }).click();
  await page.getByRole("button", { name: /Music/ }).click();
  await page.getByRole("button", { name: /Travel/ }).click();
  await page.getByRole("button", { name: /Tiếp theo/ }).click();

  await expect(page.getByText("Sẵn sàng rồi!")).toBeVisible();
  await page.getByRole("button", { name: /Vào Dashboard/ }).click();

  await expect(page).toHaveURL(/\/home/, { timeout: 15000 });
  await expect(page.getByText(/Xin chào, Test User/)).toBeVisible();
  await expect(page.getByText(/dùng thử full/)).toBeVisible();
});
```

- [ ] **Step 5: Run E2E**

```bash
cd ~/Documents/speaklab
pnpm e2e
```

Expected: 3 passed.

- [ ] **Step 6: Cleanup test users from DB**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "delete from auth.users where email like 'test-%@speaklab.test';"
```

- [ ] **Step 7: Commit**

```bash
cd ~/Documents/speaklab
git add e2e/auth-onboarding.spec.ts e2e/smoke.spec.ts playwright.config.ts
git commit -m "test(e2e): full signup → onboarding → home happy path + use prod URL"
```

---

### Task 9: Phase 1 final verification + push

- [ ] **Step 1: Verify all routes**

```bash
docker run --rm curlimages/curl:latest -s -o /dev/null -w "/ HTTP %{http_code}\n" https://speaklab.vn/
docker run --rm curlimages/curl:latest -s -o /dev/null -w "/signup HTTP %{http_code}\n" https://speaklab.vn/signup
docker run --rm curlimages/curl:latest -s -o /dev/null -w "/signin HTTP %{http_code}\n" https://speaklab.vn/signin
docker run --rm curlimages/curl:latest -s -o /dev/null -w "/api/health HTTP %{http_code}\n" https://speaklab.vn/api/health
docker run --rm curlimages/curl:latest -s -o /dev/null -w "/home (unauth) HTTP %{http_code}\n" https://speaklab.vn/home
docker run --rm curlimages/curl:latest -s -o /dev/null -w "/onboarding (unauth) HTTP %{http_code}\n" https://speaklab.vn/onboarding
```

Expected: 200 for `/`, `/signup`, `/signin`, `/api/health`. 307 for `/home` and `/onboarding`.

- [ ] **Step 2: Run full E2E suite**

```bash
cd ~/Documents/speaklab
pnpm e2e
```

Expected: 3 passed.

- [ ] **Step 3: Push all commits**

```bash
cd ~/Documents/speaklab
git push
git log --oneline | head -15
```

Expected: pushed to `nttung182-lang/speaklab`.

- [ ] **Step 4: Mark Phase 1 done in spec doc**

Edit `/Users/server/Downloads/Speaklab.vn/docs/superpowers/specs/2026-04-29-speaklab-design.md`. Find Section 11 line `2. **Phase 1 — Auth + Onboarding** (3–5 ngày)`. Replace with:

```markdown
2. **Phase 1 — Auth + Onboarding** ✅ **DONE 2026-05-05** — profiles table + RLS, signup/signin/signout, 5-step onboarding with trial flag, /home protected placeholder, E2E happy path passes.
```

- [ ] **Step 5: Final summary**

```bash
echo "🎉 Phase 1 complete. Live signup: https://speaklab.vn/signup"
```

---

## Phase 1 Done — what's next

After this plan executes successfully:
- Users sign up → auto-create profile with 14-day trial → onboarding → protected dashboard
- All preferences persisted to `profiles` table
- Full happy path tested via Playwright

**Next plan to write (Phase 2):** Question Bank + Mode Học cơ bản.

## Out of scope for Phase 1

- OAuth providers (Google, Apple) — defer
- Password reset flow — defer
- Real email confirmation in production (we set `ENABLE_EMAIL_AUTOCONFIRM=true` for dev) — defer to before launch
- Account settings page — defer
- Admin role / admin UI — defer to Phase 5
