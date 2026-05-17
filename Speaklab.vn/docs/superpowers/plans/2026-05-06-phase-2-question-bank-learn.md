# SpeakLab.vn — Phase 2 Question Bank + Mode Học (cơ bản) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build the question bank schema (parts/topics/questions/ai_samples), seed initial Part 1 content (Hometown + Work, 5 questions each), implement `/api/ai/sample` endpoint with permanent cache (calls OpenAI gpt-4o on miss), and ship Mode Học UI at `/practice` browse → `/practice/q/[id]?mode=learn` showing AI-generated Band 7 sample with vocab highlights.

**Architecture:** 4 new tables behind RLS (public read, admin write via service role for now). OpenAI integration server-side only (key in `.env.local`, never client-exposed). Cache layer: `ai_samples` table is the cache — INSERT once per `(question_id, band)`, return forever.

**Tech Stack additions:** OpenAI SDK (`openai` npm package).

**Spec:** `~/Downloads/Speaklab.vn/docs/superpowers/specs/2026-04-29-speaklab-design.md` (Section 3.1 schema, Section 4 AI integration, Section 5.4 Question Bank, Section 5.5 Mode Học).

**Phase 1 outputs in place:** profiles table, auth flow, middleware, /home dashboard, 16 commits on main.

**Phase 2 Definition of Done:**
- ✅ Migration 002 creates 4 tables with RLS
- ✅ Seed: Part 1 + 2 topics + 10 questions
- ✅ `OPENAI_API_KEY` populated
- ✅ `/api/ai/sample` cache hit/miss verified
- ✅ `/practice` browse pages
- ✅ `/practice/q/[id]?mode=learn` renders Band 7 sample
- ✅ E2E browse-to-sample passes
- ✅ Pushed, author `nttung.182@gmail.com`

---

### Task 1: Migration 002 — parts/topics/questions/ai_samples tables

**Files:**
- Create: `~/Documents/speaklab/supabase/migrations/2026-05-06-002_question_bank.sql`

- [ ] **Step 1: Write migration SQL**

Create `~/Documents/speaklab/supabase/migrations/2026-05-06-002_question_bank.sql`:

```sql
-- Phase 2 — Question bank: parts/topics/questions/ai_samples
-- Spec: Section 3.1

create table if not exists public.parts (
  id smallint primary key,
  name text not null,
  description text
);

insert into public.parts (id, name, description) values
  (1, 'Part 1', 'Introduction & Interview — 4-5 câu hỏi ngắn về bản thân, 30s/câu'),
  (2, 'Part 2', 'Long turn — cue card + 1 phút prep + 2 phút nói'),
  (3, 'Part 3', 'Discussion — 4-6 câu hỏi sâu liên quan Part 2, 45s/câu')
on conflict (id) do nothing;

create table if not exists public.topics (
  id uuid primary key default gen_random_uuid(),
  part_id smallint not null references public.parts(id),
  name text not null,
  slug text not null unique,
  icon_emoji text,
  tags text[] default '{}',
  month_added date,
  archived boolean not null default false,
  created_at timestamptz not null default now()
);

create index if not exists topics_part_idx on public.topics(part_id) where archived = false;
create index if not exists topics_month_idx on public.topics(month_added desc);

create table if not exists public.questions (
  id uuid primary key default gen_random_uuid(),
  topic_id uuid not null references public.topics(id) on delete cascade,
  text text not null,
  text_vi text,
  difficulty text not null default 'standard' check (difficulty in ('basic','standard','hard')),
  month_added date,
  archived boolean not null default false,
  created_at timestamptz not null default now()
);

create index if not exists questions_topic_idx on public.questions(topic_id) where archived = false;

create table if not exists public.ai_samples (
  id uuid primary key default gen_random_uuid(),
  question_id uuid not null references public.questions(id) on delete cascade,
  band smallint not null check (band in (6, 7, 8)),
  text text not null,
  text_vi text,
  vocab_highlights jsonb default '[]'::jsonb,
  structure_analysis text,
  mind_map jsonb default '[]'::jsonb,
  followup_questions text[] default '{}',
  tts_audio_url text,
  created_at timestamptz not null default now(),
  unique (question_id, band)
);

create index if not exists ai_samples_question_band_idx on public.ai_samples(question_id, band);

alter table public.parts enable row level security;
alter table public.topics enable row level security;
alter table public.questions enable row level security;
alter table public.ai_samples enable row level security;

drop policy if exists "Public read parts" on public.parts;
create policy "Public read parts" on public.parts for select using (true);

drop policy if exists "Public read topics" on public.topics;
create policy "Public read topics" on public.topics for select using (archived = false);

drop policy if exists "Public read questions" on public.questions;
create policy "Public read questions" on public.questions for select using (archived = false);

drop policy if exists "Public read ai_samples" on public.ai_samples;
create policy "Public read ai_samples" on public.ai_samples for select using (true);
```

- [ ] **Step 2: Apply migration**

```bash
docker exec -i supabase-db-speaklab psql -U postgres -d postgres < ~/Documents/speaklab/supabase/migrations/2026-05-06-002_question_bank.sql
```

Expected: 4 CREATE TABLE, INSERT 0 3 (parts), CREATE INDEX x4, ALTER TABLE x4, CREATE POLICY x4. No errors.

- [ ] **Step 3: Verify**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "\dt public.*" 2>&1 | head -10
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "select id, name from public.parts order by id;"
```

Expected: 5 tables (profiles + parts + topics + questions + ai_samples). 3 parts rows.

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab
git add supabase/migrations/2026-05-06-002_question_bank.sql
git commit -m "feat(db): question bank tables — parts/topics/questions/ai_samples (migration 002)"
```

---

### Task 2: Seed Part 1 content

**Files:**
- Create: `~/Documents/speaklab/supabase/seeds/2026-05-06-001_part1_seed.sql`

- [ ] **Step 1: Write seed SQL**

Create `~/Documents/speaklab/supabase/seeds/2026-05-06-001_part1_seed.sql`:

```sql
-- Phase 2 seed — Part 1 with 2 topics × 5 questions

insert into public.topics (part_id, name, slug, icon_emoji, tags, month_added)
values
  (1, 'Hometown', 'hometown', '🏠', array['forecast','top-hot'], '2026-04-01'),
  (1, 'Work', 'work', '💼', array['forecast'], '2026-04-01')
on conflict (slug) do nothing;

with t as (select id from public.topics where slug = 'hometown')
insert into public.questions (topic_id, text, text_vi, difficulty, month_added)
select t.id, q.text, q.text_vi, q.difficulty, '2026-04-01'::date
from t, (values
  ('Where is your hometown?', 'Quê bạn ở đâu?', 'basic'),
  ('Do you like your hometown?', 'Bạn có thích quê mình không?', 'basic'),
  ('What do you like most about your hometown?', 'Bạn thích nhất điều gì ở quê mình?', 'standard'),
  ('Has your hometown changed much in recent years?', 'Quê bạn có thay đổi nhiều không?', 'standard'),
  ('Would you like to live in your hometown in the future?', 'Bạn có muốn sống ở quê trong tương lai không?', 'hard')
) as q(text, text_vi, difficulty);

with t as (select id from public.topics where slug = 'work')
insert into public.questions (topic_id, text, text_vi, difficulty, month_added)
select t.id, q.text, q.text_vi, q.difficulty, '2026-04-01'::date
from t, (values
  ('What do you do for a living?', 'Bạn làm nghề gì?', 'basic'),
  ('Do you enjoy your job?', 'Bạn có thích công việc của mình không?', 'basic'),
  ('What is the most challenging part of your job?', 'Phần khó nhất là gì?', 'standard'),
  ('Would you like to change jobs in the future?', 'Bạn có muốn đổi công việc không?', 'standard'),
  ('How has technology changed the way people work?', 'Công nghệ đã thay đổi cách làm việc thế nào?', 'hard')
) as q(text, text_vi, difficulty);
```

- [ ] **Step 2: Apply seed**

```bash
docker exec -i supabase-db-speaklab psql -U postgres -d postgres < ~/Documents/speaklab/supabase/seeds/2026-05-06-001_part1_seed.sql
```

- [ ] **Step 3: Verify**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "select t.name, count(q.id) from public.topics t left join public.questions q on q.topic_id = t.id group by t.name order by t.name;"
```

Expected: Hometown=5, Work=5.

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab
git add supabase/seeds/2026-05-06-001_part1_seed.sql
git commit -m "feat(db): seed Part 1 — Hometown + Work topics with 5 questions each"
```

---

### Task 3: OpenAI client + /api/ai/sample with cache

**Files:**
- Modify: `~/Documents/speaklab/.env.local` (controller will set `OPENAI_API_KEY`)
- Modify: `~/Documents/speaklab/.env.example`
- Create: `~/Documents/speaklab/src/lib/openai.ts`
- Create: `~/Documents/speaklab/src/app/api/ai/sample/route.ts`

**Prerequisite:** controller obtains OPENAI_API_KEY from user before this task starts.

- [ ] **Step 1: Install OpenAI SDK**

```bash
cd ~/Documents/speaklab
pnpm add openai
```

- [ ] **Step 2: Create OpenAI client wrapper**

Create `~/Documents/speaklab/src/lib/openai.ts`:

```typescript
import OpenAI from "openai";

let _client: OpenAI | null = null;

export function getOpenAI(): OpenAI {
  if (!_client) {
    const apiKey = process.env.OPENAI_API_KEY;
    if (!apiKey) {
      throw new Error("OPENAI_API_KEY not set in environment");
    }
    _client = new OpenAI({ apiKey });
  }
  return _client;
}
```

- [ ] **Step 3: Create /api/ai/sample Route Handler**

Create `~/Documents/speaklab/src/app/api/ai/sample/route.ts`:

```typescript
import { createClient } from "@supabase/supabase-js";
import { NextRequest, NextResponse } from "next/server";
import { getOpenAI } from "@/lib/openai";

function getAdminSupabase() {
  return createClient(
    (process.env.SUPABASE_URL || process.env.NEXT_PUBLIC_SUPABASE_URL)!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!,
    { auth: { persistSession: false } }
  );
}

type VocabHighlight = {
  word: string;
  type: "vocab" | "collocation" | "idiom";
  ipa: string;
  vi: string;
  example: string;
};

type GeneratedSample = {
  text: string;
  text_vi: string;
  vocab_highlights: VocabHighlight[];
  structure_analysis: string;
};

export async function GET(request: NextRequest) {
  const params = request.nextUrl.searchParams;
  const questionId = params.get("question_id");
  const bandStr = params.get("band") ?? "7";
  const band = parseInt(bandStr, 10);

  if (!questionId || ![6, 7, 8].includes(band)) {
    return NextResponse.json({ error: "Invalid question_id or band" }, { status: 400 });
  }

  const supabase = getAdminSupabase();

  const { data: cached } = await supabase
    .from("ai_samples")
    .select("*")
    .eq("question_id", questionId)
    .eq("band", band)
    .maybeSingle();

  if (cached) {
    return NextResponse.json({ source: "cache", sample: cached });
  }

  const { data: question } = await supabase
    .from("questions")
    .select("id, text, text_vi, topic_id, topics(name)")
    .eq("id", questionId)
    .single();

  if (!question) {
    return NextResponse.json({ error: "Question not found" }, { status: 404 });
  }

  const topicName = (question.topics as { name: string } | null)?.name ?? "general";

  const openai = getOpenAI();
  const completion = await openai.chat.completions.create({
    model: "gpt-4o",
    response_format: { type: "json_object" },
    messages: [
      {
        role: "system",
        content: `You are an IELTS Speaking examiner generating a Band ${band} sample answer. Natural, ~70-90 words, with band-${band}-appropriate vocabulary and structure.

Return JSON:
{
  "text": "<sample answer in English>",
  "text_vi": "<Vietnamese translation>",
  "vocab_highlights": [
    {"word": "<word/phrase from text>", "type": "vocab|collocation|idiom", "ipa": "<IPA>", "vi": "<Vietnamese meaning>", "example": "<usage example>"}
  ],
  "structure_analysis": "<short Vietnamese description, e.g. 'Intro → 2 ý chính → ví dụ cá nhân'>"
}

Pick 3-4 vocab highlights from the actual answer text. Don't invent words not in the text.`,
      },
      {
        role: "user",
        content: `IELTS Speaking — Topic: ${topicName}\n\nQuestion: ${question.text}\n\nGenerate Band ${band} sample answer.`,
      },
    ],
    temperature: 0.7,
  });

  const raw = completion.choices[0]?.message?.content;
  if (!raw) {
    return NextResponse.json({ error: "OpenAI returned empty response" }, { status: 502 });
  }

  let generated: GeneratedSample;
  try {
    generated = JSON.parse(raw);
  } catch {
    return NextResponse.json({ error: "Failed to parse OpenAI response" }, { status: 502 });
  }

  const { data: inserted, error: insertError } = await supabase
    .from("ai_samples")
    .insert({
      question_id: questionId,
      band,
      text: generated.text,
      text_vi: generated.text_vi,
      vocab_highlights: generated.vocab_highlights,
      structure_analysis: generated.structure_analysis,
    })
    .select("*")
    .single();

  if (insertError) {
    console.error("Failed to cache sample:", insertError);
    return NextResponse.json({
      source: "fresh-uncached",
      sample: { question_id: questionId, band, ...generated },
    });
  }

  return NextResponse.json({ source: "fresh", sample: inserted });
}
```

- [ ] **Step 4: Update .env.example**

Edit `~/Documents/speaklab/.env.example`. Find `OPENAI_API_KEY=` line, replace with:

```
# OpenAI — Required for /api/ai/sample. Get from https://platform.openai.com/api-keys
OPENAI_API_KEY=
```

- [ ] **Step 5: Build + restart**

```bash
cd ~/Documents/speaklab
pnpm build 2>&1 | tail -10
pm2 restart speaklab
sleep 4
```

- [ ] **Step 6: Smoke test cache miss → fresh → cache hit**

```bash
QID=$(docker exec supabase-db-speaklab psql -U postgres -d postgres -tA -c "select q.id from public.questions q join public.topics t on q.topic_id = t.id where t.slug='hometown' and q.text like 'What do you like most%' limit 1;")
echo "QID: $QID"

echo "--- Call 1 (expected: source=fresh, ~5-12s) ---"
time curl -s "https://speaklab.vn/api/ai/sample?question_id=$QID&band=7" | python3 -c "import sys, json; d=json.load(sys.stdin); print('source:', d.get('source')); print('text:', d.get('sample',{}).get('text','')[:120])"

echo ""
echo "--- Call 2 (expected: source=cache, <500ms) ---"
time curl -s "https://speaklab.vn/api/ai/sample?question_id=$QID&band=7" | python3 -c "import sys, json; d=json.load(sys.stdin); print('source:', d.get('source')); print('text:', d.get('sample',{}).get('text','')[:120])"
```

Expected: Call 1 fresh ~5-12s, Call 2 cache <500ms, both same text content.

- [ ] **Step 7: Verify ai_samples row**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "select question_id, band, length(text) as text_len, jsonb_array_length(vocab_highlights) as vocab_count from public.ai_samples;"
```

Expected: 1 row, band=7, text_len 200-500, vocab_count 3-4.

- [ ] **Step 8: Commit**

```bash
cd ~/Documents/speaklab
git add src/lib/openai.ts src/app/api/ai/sample/route.ts .env.example package.json pnpm-lock.yaml
git commit -m "feat(ai): /api/ai/sample with permanent cache (gpt-4o, ai_samples table)"
```

---

### Task 4: /practice page (Part tabs + topic grid)

**Files:**
- Create: `~/Documents/speaklab/src/app/practice/page.tsx`
- Modify: `~/Documents/speaklab/src/lib/supabase/middleware.ts`

- [ ] **Step 1: Add /practice to protected routes**

Edit `~/Documents/speaklab/src/lib/supabase/middleware.ts`. Find `isProtected` line:

```typescript
const isProtected = path.startsWith("/onboarding") || path.startsWith("/home");
```

Replace with:
```typescript
const isProtected =
  path.startsWith("/onboarding") ||
  path.startsWith("/home") ||
  path.startsWith("/practice");
```

- [ ] **Step 2: Create practice page**

Create `~/Documents/speaklab/src/app/practice/page.tsx`:

```tsx
import { createClient } from "@/lib/supabase/server";
import Link from "next/link";

export default async function PracticePage({
  searchParams,
}: {
  searchParams: Promise<{ part?: string }>;
}) {
  const params = await searchParams;
  const activePart = parseInt(params.part ?? "1", 10);
  const supabase = await createClient();

  const { data: parts } = await supabase
    .from("parts")
    .select("id, name")
    .order("id");

  const { data: topics } = await supabase
    .from("topics")
    .select("id, name, slug, icon_emoji, tags, month_added")
    .eq("part_id", activePart)
    .eq("archived", false)
    .order("month_added", { ascending: false });

  return (
    <main className="min-h-screen p-8">
      <header className="flex justify-between items-center mb-8 max-w-5xl mx-auto">
        <Link href="/home" className="inline-flex items-center gap-2">
          <span className="w-10 h-10 rounded-lg bg-gradient-to-br from-brand-violet to-brand-teal flex items-center justify-center overflow-hidden">
            <img
              src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png"
              alt="SpeakLab"
              className="w-7 h-7 object-contain"
            />
          </span>
          <span className="text-xl font-bold text-brand-navy">SpeakLab</span>
        </Link>
      </header>

      <div className="max-w-5xl mx-auto">
        <h1 className="text-3xl font-bold text-brand-navy mb-2">Luyện tập</h1>
        <p className="text-slate-500 mb-6">Chọn Part và Topic để bắt đầu.</p>

        <div className="flex gap-2 mb-8 flex-wrap">
          {parts?.map((p) => (
            <Link
              key={p.id}
              href={`/practice?part=${p.id}`}
              className={`px-5 py-2.5 rounded-full font-semibold text-sm border-2 ${
                p.id === activePart
                  ? "border-brand-violet bg-brand-violet/10 text-brand-violet"
                  : "border-slate-200 bg-white text-slate-600 hover:border-brand-violet/50"
              }`}
            >
              Luyện {p.name}
            </Link>
          ))}
        </div>

        {topics && topics.length > 0 ? (
          <div className="grid grid-cols-3 gap-4">
            {topics.map((t) => (
              <Link
                key={t.id}
                href={`/practice/topic/${t.slug}`}
                className="bg-white rounded-xl border border-slate-200 p-4 hover:border-brand-violet hover:shadow-lg transition-all"
              >
                <div className="flex items-center justify-between mb-2">
                  <div className="w-10 h-10 rounded-lg bg-brand-violet/10 flex items-center justify-center text-2xl">
                    {t.icon_emoji}
                  </div>
                  {t.month_added && (
                    <span className="bg-lime-200 text-lime-900 text-[10px] font-bold px-2 py-0.5 rounded-full uppercase tracking-wide">
                      MỚI
                    </span>
                  )}
                </div>
                <div className="font-bold text-brand-navy">{t.name}</div>
                <div className="text-xs text-slate-500 mt-1 flex gap-1 flex-wrap">
                  {t.tags?.map((tag) => (
                    <span key={tag} className="bg-slate-100 px-2 py-0.5 rounded">
                      {tag}
                    </span>
                  ))}
                </div>
              </Link>
            ))}
          </div>
        ) : (
          <div className="bg-slate-50 rounded-xl p-8 text-center text-slate-500">
            {activePart === 1
              ? "Chưa có topic nào trong Part này."
              : "Part này sắp ra mắt. Hiện chỉ có Part 1."}
          </div>
        )}
      </div>
    </main>
  );
}
```

- [ ] **Step 3: Build + verify**

```bash
cd ~/Documents/speaklab
pnpm build 2>&1 | tail -10
pm2 restart speaklab
sleep 4
curl -s -o /dev/null -w "/practice unauth: %{http_code}\n" https://speaklab.vn/practice
```

Expected: 307.

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab
git add src/app/practice/page.tsx src/lib/supabase/middleware.ts
git commit -m "feat(practice): /practice page with Part tabs + topic grid"
```

---

### Task 5: /practice/topic/[slug] (question grid)

**Files:**
- Create: `~/Documents/speaklab/src/app/practice/topic/[slug]/page.tsx`

- [ ] **Step 1: Create topic detail page**

Create `~/Documents/speaklab/src/app/practice/topic/[slug]/page.tsx`:

```tsx
import { createClient } from "@/lib/supabase/server";
import { notFound } from "next/navigation";
import Link from "next/link";

export default async function TopicPage({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const supabase = await createClient();

  const { data: topic } = await supabase
    .from("topics")
    .select("id, name, slug, icon_emoji, part_id, parts(name)")
    .eq("slug", slug)
    .eq("archived", false)
    .maybeSingle();

  if (!topic) notFound();

  const { data: questions } = await supabase
    .from("questions")
    .select("id, text, text_vi, difficulty")
    .eq("topic_id", topic.id)
    .eq("archived", false)
    .order("created_at");

  const partName = (topic.parts as { name: string } | null)?.name ?? "";

  return (
    <main className="min-h-screen p-8">
      <header className="flex justify-between items-center mb-8 max-w-5xl mx-auto">
        <Link href="/home" className="inline-flex items-center gap-2">
          <span className="w-10 h-10 rounded-lg bg-gradient-to-br from-brand-violet to-brand-teal flex items-center justify-center overflow-hidden">
            <img
              src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png"
              alt="SpeakLab"
              className="w-7 h-7 object-contain"
            />
          </span>
          <span className="text-xl font-bold text-brand-navy">SpeakLab</span>
        </Link>
      </header>

      <div className="max-w-5xl mx-auto">
        <nav className="text-sm text-slate-500 mb-4">
          <Link href="/practice" className="text-brand-violet hover:underline">
            ← Luyện tập
          </Link>
          {" › "}
          <Link href={`/practice?part=${topic.part_id}`} className="text-brand-violet hover:underline">
            {partName}
          </Link>
          {" › "}
          <span className="text-brand-navy font-semibold">
            {topic.icon_emoji} {topic.name}
          </span>
        </nav>

        <div className="flex items-center gap-4 mb-8">
          <div className="w-14 h-14 rounded-xl bg-brand-violet/10 flex items-center justify-center text-3xl">
            {topic.icon_emoji}
          </div>
          <div>
            <h1 className="text-2xl font-bold text-brand-navy">{topic.name}</h1>
            <p className="text-sm text-slate-500">
              {partName} · {questions?.length ?? 0} câu hỏi
            </p>
          </div>
        </div>

        <div className="grid grid-cols-2 gap-3">
          {questions?.map((q, i) => (
            <Link
              key={q.id}
              href={`/practice/q/${q.id}?mode=learn`}
              className="bg-white rounded-xl border border-slate-200 p-4 hover:border-brand-violet hover:shadow-lg transition-all"
            >
              <div className="text-xs text-slate-500 font-bold mb-2">
                CÂU {String(i + 1).padStart(2, "0")}
                <span className="ml-2 inline-block bg-slate-100 text-slate-600 text-[10px] px-2 py-0.5 rounded">
                  {q.difficulty}
                </span>
              </div>
              <div className="text-brand-navy font-medium">{q.text}</div>
            </Link>
          ))}
        </div>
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
```

- [ ] **Step 3: Commit**

```bash
cd ~/Documents/speaklab
git add src/app/practice/topic/
git commit -m "feat(practice): /practice/topic/[slug] question grid page"
```

---

### Task 6: /practice/q/[id]?mode=learn (Mode Học showing AI sample)

**Files:**
- Create: `~/Documents/speaklab/src/app/practice/q/[id]/page.tsx`

- [ ] **Step 1: Create Mode Học page**

Create `~/Documents/speaklab/src/app/practice/q/[id]/page.tsx`:

```tsx
import { createClient } from "@/lib/supabase/server";
import { notFound } from "next/navigation";
import Link from "next/link";
import type { ReactNode } from "react";

type VocabHighlight = {
  word: string;
  type: "vocab" | "collocation" | "idiom";
  ipa: string;
  vi: string;
  example: string;
};

type Sample = {
  band: number;
  text: string;
  text_vi: string;
  vocab_highlights: VocabHighlight[];
  structure_analysis: string;
};

async function fetchSample(questionId: string, band: number): Promise<Sample | null> {
  // Use localhost to avoid CF tunnel loopback (same fix as Phase 1 Supabase URL)
  const url = `http://localhost:3000/api/ai/sample?question_id=${questionId}&band=${band}`;
  try {
    const res = await fetch(url, { cache: "no-store" });
    if (!res.ok) {
      console.error("Failed to fetch sample:", await res.text());
      return null;
    }
    const json = await res.json();
    return json.sample;
  } catch (err) {
    console.error("fetchSample error:", err);
    return null;
  }
}

function highlightedText(text: string, highlights: VocabHighlight[]): ReactNode {
  if (!highlights?.length) return <>{text}</>;
  const sorted = [...highlights].sort((a, b) => b.word.length - a.word.length);
  const parts: ReactNode[] = [];
  let remaining = text;
  let key = 0;

  while (remaining.length > 0) {
    let matchedAt = -1;
    let matchedHighlight: VocabHighlight | null = null;
    for (const h of sorted) {
      const idx = remaining.toLowerCase().indexOf(h.word.toLowerCase());
      if (idx !== -1 && (matchedAt === -1 || idx < matchedAt)) {
        matchedAt = idx;
        matchedHighlight = h;
      }
    }
    if (matchedAt === -1 || !matchedHighlight) {
      parts.push(remaining);
      break;
    }
    if (matchedAt > 0) parts.push(remaining.slice(0, matchedAt));
    const matched = remaining.slice(matchedAt, matchedAt + matchedHighlight.word.length);
    const className =
      matchedHighlight.type === "vocab"
        ? "bg-amber-100 text-amber-900 border-b-2 border-amber-500"
        : matchedHighlight.type === "collocation"
        ? "bg-blue-100 text-blue-900 border-b-2 border-blue-500"
        : "bg-pink-100 text-pink-900 border-b-2 border-pink-500";
    parts.push(
      <span
        key={key++}
        className={`px-0.5 rounded font-semibold ${className}`}
        title={`${matchedHighlight.vi} — ${matchedHighlight.ipa}`}
      >
        {matched}
      </span>
    );
    remaining = remaining.slice(matchedAt + matchedHighlight.word.length);
  }

  return <>{parts}</>;
}

export default async function ModeLearnPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  const supabase = await createClient();

  const { data: question } = await supabase
    .from("questions")
    .select("id, text, text_vi, difficulty, topics(name, slug, icon_emoji, part_id)")
    .eq("id", id)
    .maybeSingle();

  if (!question) notFound();

  const sample = await fetchSample(id, 7);
  const topic = question.topics as { name: string; slug: string; icon_emoji: string; part_id: number } | null;

  return (
    <main className="min-h-screen p-8 bg-slate-50">
      <header className="flex justify-between items-center mb-8 max-w-4xl mx-auto">
        <Link href="/home" className="inline-flex items-center gap-2">
          <span className="w-10 h-10 rounded-lg bg-gradient-to-br from-brand-violet to-brand-teal flex items-center justify-center overflow-hidden">
            <img
              src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png"
              alt="SpeakLab"
              className="w-7 h-7 object-contain"
            />
          </span>
          <span className="text-xl font-bold text-brand-navy">SpeakLab</span>
        </Link>
      </header>

      <div className="max-w-4xl mx-auto">
        <nav className="text-sm text-slate-500 mb-4">
          <Link href="/practice" className="text-brand-violet hover:underline">
            ← Luyện tập
          </Link>
          {topic && (
            <>
              {" › "}
              <Link href={`/practice/topic/${topic.slug}`} className="text-brand-violet hover:underline">
                {topic.icon_emoji} {topic.name}
              </Link>
            </>
          )}
        </nav>

        <div className="bg-gradient-to-br from-brand-violet/5 to-brand-teal/5 rounded-2xl p-6 mb-6 border border-slate-200">
          <div className="flex gap-2 mb-3 text-xs">
            {topic && (
              <span className="bg-brand-violet text-white px-2.5 py-1 rounded-full font-semibold">
                PART {topic.part_id}
              </span>
            )}
            <span className="bg-white border border-slate-200 px-2.5 py-1 rounded-full text-slate-600">
              📚 MODE HỌC
            </span>
          </div>
          <h1 className="text-2xl font-bold text-brand-navy mb-1">{question.text}</h1>
          {question.text_vi && (
            <p className="text-slate-500 italic">{question.text_vi}</p>
          )}
        </div>

        {sample ? (
          <div className="bg-white rounded-2xl p-6 border border-slate-200 mb-6">
            <div className="flex items-center justify-between mb-4">
              <div className="text-xs font-bold uppercase tracking-wide text-blue-700 bg-blue-50 px-3 py-1.5 rounded-lg">
                Sample Band {sample.band}
              </div>
            </div>

            <div className="text-lg leading-relaxed text-brand-navy mb-6">
              {highlightedText(sample.text, sample.vocab_highlights ?? [])}
            </div>

            {sample.text_vi && (
              <div className="bg-amber-50 border-l-4 border-amber-400 px-4 py-3 mb-6 rounded">
                <div className="text-xs uppercase tracking-wide text-amber-900 font-semibold mb-1">
                  Bản dịch tiếng Việt
                </div>
                <p className="text-sm text-amber-900 italic">{sample.text_vi}</p>
              </div>
            )}

            {sample.structure_analysis && (
              <div className="bg-slate-50 rounded-lg px-4 py-3 mb-6 text-sm">
                <div className="text-xs uppercase tracking-wide text-slate-500 font-semibold mb-1">
                  Cấu trúc
                </div>
                <p className="text-slate-700">{sample.structure_analysis}</p>
              </div>
            )}

            {sample.vocab_highlights?.length > 0 && (
              <div className="bg-amber-50 rounded-xl p-4 border border-amber-200">
                <h3 className="font-bold text-amber-900 mb-3 text-sm">
                  📒 Từ vựng &amp; cấu trúc nổi bật
                </h3>
                <div className="space-y-3">
                  {sample.vocab_highlights.map((h, i) => (
                    <div key={i} className="text-sm border-b border-amber-200 last:border-0 pb-2 last:pb-0">
                      <div className="flex items-baseline gap-2">
                        <code className="bg-white border border-amber-200 px-2 py-0.5 rounded text-xs text-amber-900 font-mono">
                          {h.ipa}
                        </code>
                        <b className="text-amber-900">{h.word}</b>
                        <span className="text-xs text-slate-500">({h.type})</span>
                        <span className="text-amber-700 italic">— {h.vi}</span>
                      </div>
                      <div className="text-xs text-slate-600 mt-0.5">e.g. {h.example}</div>
                    </div>
                  ))}
                </div>
              </div>
            )}
          </div>
        ) : (
          <div className="bg-rose-50 border border-rose-200 rounded-xl p-6 text-rose-900">
            ⚠️ Không tải được sample. Có thể OPENAI_API_KEY chưa đúng. Thử lại sau.
          </div>
        )}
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
```

- [ ] **Step 3: Commit**

```bash
cd ~/Documents/speaklab
git add src/app/practice/q/
git commit -m "feat(practice): /practice/q/[id] Mode Học with AI sample + vocab highlights"
```

---

### Task 7: Update Dashboard with practice CTA

**Files:**
- Modify: `~/Documents/speaklab/src/app/home/page.tsx`

- [ ] **Step 1: Add CTA card**

Edit `~/Documents/speaklab/src/app/home/page.tsx`. After the existing "Hồ sơ của bạn" card, before the closing `</div>` of the `max-w-4xl mx-auto` container, insert:

```tsx
        <div className="bg-white border border-slate-200 rounded-2xl p-6 mt-6">
          <h2 className="font-bold text-brand-navy mb-2">Sẵn sàng luyện tập?</h2>
          <p className="text-sm text-slate-500 mb-4">
            Phase 2 ra mắt — duyệt Part 1 với 2 topic Hometown + Work, AI sample Band 7 cho mỗi câu.
          </p>
          <Link
            href="/practice"
            className="inline-block bg-brand-violet text-white font-semibold px-5 py-2.5 rounded-lg hover:bg-brand-violet/90"
          >
            Bắt đầu luyện tập →
          </Link>
        </div>
```

Add `import Link from "next/link";` to top imports if not already present.

- [ ] **Step 2: Build + commit**

```bash
cd ~/Documents/speaklab
pnpm build 2>&1 | tail -10
pm2 restart speaklab
git add src/app/home/page.tsx
git commit -m "feat(home): add 'Bắt đầu luyện tập' CTA linking to /practice"
```

---

### Task 8: E2E test browse → topic → question → see sample

**Files:**
- Create: `~/Documents/speaklab/e2e/practice-browse.spec.ts`

- [ ] **Step 1: Write E2E**

Create `~/Documents/speaklab/e2e/practice-browse.spec.ts`:

```typescript
import { test, expect } from "@playwright/test";

test("authenticated user browses Part 1 → Hometown → question → sees AI sample", async ({ page }) => {
  const email = `practice-${Date.now()}@speaklab.test`;
  const password = "TestPass123!";

  await page.goto("https://speaklab.vn/signup");
  await page.getByLabel("Tên của bạn").fill("Practice User");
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

  await page.getByRole("link", { name: /Bắt đầu luyện tập/ }).click();
  await expect(page).toHaveURL(/\/practice/);
  await expect(page.getByText("Hometown")).toBeVisible();

  await page.getByRole("link", { name: /Hometown/ }).first().click();
  await expect(page).toHaveURL(/\/practice\/topic\/hometown/);
  await expect(page.getByText(/Where is your hometown\?/)).toBeVisible();

  await page.getByText(/What do you like most about your hometown\?/).click();
  await expect(page).toHaveURL(/\/practice\/q\//);

  await expect(page.getByText(/Sample Band 7/)).toBeVisible({ timeout: 30000 });
  await expect(page.getByText(/Cấu trúc/)).toBeVisible();
});
```

- [ ] **Step 2: Run E2E**

```bash
cd ~/Documents/speaklab
pnpm e2e 2>&1 | tail -20
```

Expected: 4 passed (homepage + /api/health + auth happy path + practice browse).

- [ ] **Step 3: Cleanup test users**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "delete from auth.users where email like 'practice-%@speaklab.test' or email like 'test-%@speaklab.test';"
```

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab
git add e2e/practice-browse.spec.ts
git commit -m "test(e2e): browse Part 1 → topic → question → see AI sample"
```

---

### Task 9: Phase 2 final verification + push

- [ ] **Step 1: Final E2E + push**

```bash
cd ~/Documents/speaklab
pnpm e2e 2>&1 | tail -10
git push
git log --oneline | head -15
```

- [ ] **Step 2: Mark Phase 2 done in spec doc**

Edit `/Users/server/Downloads/Speaklab.vn/docs/superpowers/specs/2026-04-29-speaklab-design.md`. Find:
```
3. **Phase 2 — Question Bank + Mode Học cơ bản** (5–7 ngày): tables questions/topics/ai_samples, admin import, sample API + cache.
```

Replace with:
```
3. **Phase 2 — Question Bank + Mode Học cơ bản** ✅ **DONE 2026-05-06** — 4 tables (parts/topics/questions/ai_samples) + RLS, seed Part 1 with Hometown+Work (10 questions), /api/ai/sample with permanent cache via gpt-4o, /practice browse + /practice/q/[id]?mode=learn pages, E2E browse-to-sample passes.
```

- [ ] **Step 3: Final summary**

```bash
echo ""
echo "════════════════════════════════"
echo "🎉 PHASE 2 COMPLETE"
echo "════════════════════════════════"
echo "Practice: https://speaklab.vn/practice"
echo "Total commits: $(git -C ~/Documents/speaklab log --oneline | wc -l | tr -d ' ')"
git -C ~/Documents/speaklab log --oneline | head -10
```

---

## Phase 2 Done — what's next

**Next plan (Phase 3):** Mode Thi thử + Result/Scoring. Adds MediaRecorder browser API, Whisper STT, GPT-4o-audio pronunciation, attempts/scoring_results tables.

## Out of scope for Phase 2

- Multi-band tabs (Band 6, Band 8) — defer
- TTS audio — defer
- Mind map render — schema supports but UI defers
- Follow-up questions render — defer
- Shadowing UI — defer
- "Câu tự thêm" tab — defer to Phase 4
- Admin upload UI — defer to Phase 5 (raw SQL seed for now)
- Real content monthly pipeline — defer (manual seed)
