# SpeakLab.vn — Phase 3 Mode Thi thử + Result/Scoring Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development. Steps use checkbox (`- [ ]`) syntax.

**Goal:** User ghi âm trả lời 1 câu hỏi → AI chấm 4 tiêu chí band IELTS → Result page hiển thị transcript + error tables + so sánh Sample Band 7.

**Architecture:** Client component dùng MediaRecorder API ghi audio webm/opus, POST blob multipart → `/api/practice/score`. Server-side: upload audio → Supabase Storage → Whisper STT → gpt-4o single-call scoring (structured JSON) → INSERT attempts + scoring_results → return attempt_id → client redirect `/result/[attemptId]`.

**Tech additions:** MediaRecorder API · Supabase Storage SDK · OpenAI Whisper-1 · single-prompt gpt-4o scoring (transcript-based pronunciation approximation — defer gpt-4o-audio-preview).

**Spec:** Section 3.1 (attempts/scoring_results), Section 4 (AI pipeline), Section 5.6 (Mode Thi thử), Section 5.8 (Result).

**Phase 2 outputs:** 4 question bank tables, 10 questions seeded, /api/ai/sample with cache, /practice browse + Mode Học. 22 commits on main.

**Phase 3 Definition of Done:**
- ✅ Migration 003: `attempts` + `scoring_results` + `audio` storage bucket + RLS
- ✅ `/api/practice/score` accepts multipart, runs Whisper + gpt-4o, returns attempt_id
- ✅ `/practice/q/[id]?mode=test` page: client MediaRecorder, 3 states
- ✅ `/result/[attemptId]` page: hero band + 4 criteria + transcript + error tables + B7 comparison
- ✅ Mode toggle pill in Mode Học → switch `?mode=test`
- ✅ Dashboard shows last attempt band
- ✅ Cost logged in `scoring_results.ai_cost_usd`
- ✅ E2E UI smoke: signup → toggle to test mode → mic button visible
- ✅ All commits pushed, author `nttung.182@gmail.com`

---

### Task 1: Migration 003 — attempts + scoring_results + audio bucket

**Files:**
- Create: `~/Documents/speaklab/supabase/migrations/2026-05-08-003_attempts_scoring.sql`

- [ ] **Step 1: Write migration**

Create `~/Documents/speaklab/supabase/migrations/2026-05-08-003_attempts_scoring.sql`:

```sql
-- Phase 3 — Attempts + scoring + audio storage
-- Spec: Section 3.1

create table if not exists public.attempts (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id) on delete cascade,
  question_id uuid references public.questions(id) on delete set null,
  custom_question_text text,
  mode text not null check (mode in ('learn','test')),
  audio_url text,
  duration_sec int,
  is_part_of_mock_test uuid,
  created_at timestamptz not null default now()
);

create index if not exists attempts_user_created_idx on public.attempts(user_id, created_at desc);
create index if not exists attempts_question_idx on public.attempts(question_id);

create table if not exists public.scoring_results (
  id uuid primary key default gen_random_uuid(),
  attempt_id uuid not null unique references public.attempts(id) on delete cascade,
  transcript text not null,
  word_count int not null default 0,
  speaking_rate_wpm int,
  band_fluency decimal(3,1),
  band_lexical decimal(3,1),
  band_grammar decimal(3,1),
  band_pronunciation decimal(3,1),
  band_overall decimal(3,1),
  errors_grammar jsonb default '[]'::jsonb,
  errors_lexical jsonb default '[]'::jsonb,
  errors_pronunciation jsonb default '[]'::jsonb,
  filler_words_count int default 0,
  comparison_band7 jsonb,
  ai_cost_usd decimal(8,4),
  created_at timestamptz not null default now()
);

alter table public.attempts enable row level security;
alter table public.scoring_results enable row level security;

drop policy if exists "Users see own attempts" on public.attempts;
create policy "Users see own attempts" on public.attempts for select
  using (auth.uid() = user_id);

drop policy if exists "Users insert own attempts" on public.attempts;
create policy "Users insert own attempts" on public.attempts for insert
  with check (auth.uid() = user_id);

drop policy if exists "Users see own scoring" on public.scoring_results;
create policy "Users see own scoring" on public.scoring_results for select
  using (
    exists (
      select 1 from public.attempts
      where attempts.id = scoring_results.attempt_id
      and attempts.user_id = auth.uid()
    )
  );

insert into storage.buckets (id, name, public)
values ('audio', 'audio', false)
on conflict (id) do nothing;

drop policy if exists "Users upload to own audio folder" on storage.objects;
create policy "Users upload to own audio folder" on storage.objects
  for insert with check (
    bucket_id = 'audio'
    and (storage.foldername(name))[1] = auth.uid()::text
  );

drop policy if exists "Users read own audio" on storage.objects;
create policy "Users read own audio" on storage.objects
  for select using (
    bucket_id = 'audio'
    and (storage.foldername(name))[1] = auth.uid()::text
  );
```

- [ ] **Step 2: Apply**

```bash
docker exec -i supabase-db-speaklab psql -U postgres -d postgres < ~/Documents/speaklab/supabase/migrations/2026-05-08-003_attempts_scoring.sql
```

- [ ] **Step 3: Verify**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "\dt public.*" | head -10
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "select id, public from storage.buckets where id='audio';"
```

Expected: 7 public tables. 1 audio bucket public=false.

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab
git add supabase/migrations/2026-05-08-003_attempts_scoring.sql
git commit -m "feat(db): attempts + scoring_results + audio bucket (migration 003)"
```

---

### Task 2: /api/practice/score endpoint

**Files:**
- Create: `~/Documents/speaklab/src/app/api/practice/score/route.ts`

- [ ] **Step 1: Create endpoint**

Create `~/Documents/speaklab/src/app/api/practice/score/route.ts`:

```typescript
import { createClient as createServiceClient } from "@supabase/supabase-js";
import { NextRequest, NextResponse } from "next/server";
import { getOpenAI } from "@/lib/openai";
import { createClient } from "@/lib/supabase/server";

function getAdminSupabase() {
  return createServiceClient(
    (process.env.SUPABASE_URL || process.env.NEXT_PUBLIC_SUPABASE_URL)!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!,
    { auth: { persistSession: false } }
  );
}

type GradingResponse = {
  band_fluency: number;
  band_lexical: number;
  band_grammar: number;
  band_pronunciation: number;
  band_overall: number;
  errors_grammar: Array<{ phrase: string; fix: string; why: string }>;
  errors_lexical: Array<{ phrase: string; suggest: string; why: string }>;
  errors_pronunciation: Array<{ word: string; ipa: string; advice: string }>;
  filler_words_count: number;
  comparison_band7: { upgrades: string[] };
};

export async function POST(request: NextRequest) {
  try {
    const formData = await request.formData();
    const audio = formData.get("audio") as File | null;
    const questionId = formData.get("question_id") as string | null;
    const customText = formData.get("custom_question_text") as string | null;
    const durationSecStr = formData.get("duration_sec") as string | null;

    if (!audio || (!questionId && !customText)) {
      return NextResponse.json({ error: "Missing audio or question reference" }, { status: 400 });
    }

    const userClient = await createClient();
    const { data: { user } } = await userClient.auth.getUser();
    if (!user) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

    const supabase = getAdminSupabase();

    const { data: attempt, error: attemptError } = await supabase
      .from("attempts")
      .insert({
        user_id: user.id,
        question_id: questionId,
        custom_question_text: customText,
        mode: "test",
        duration_sec: durationSecStr ? parseInt(durationSecStr, 10) : null,
      })
      .select("id")
      .single();

    if (attemptError || !attempt) {
      console.error("attempt insert failed:", attemptError);
      return NextResponse.json({ error: "Failed to create attempt" }, { status: 500 });
    }

    const attemptId = attempt.id;

    const audioPath = `${user.id}/${attemptId}.webm`;
    const audioBuffer = Buffer.from(await audio.arrayBuffer());
    const { error: uploadError } = await supabase.storage
      .from("audio")
      .upload(audioPath, audioBuffer, { contentType: "audio/webm", upsert: false });

    if (uploadError) {
      console.error("audio upload failed:", uploadError);
      return NextResponse.json({ error: "Audio upload failed" }, { status: 500 });
    }

    await supabase
      .from("attempts")
      .update({ audio_url: audioPath })
      .eq("id", attemptId);

    const openai = getOpenAI();
    const audioFile = new File([audioBuffer], `${attemptId}.webm`, { type: "audio/webm" });
    const transcription = await openai.audio.transcriptions.create({
      file: audioFile,
      model: "whisper-1",
      language: "en",
    });
    const transcript = transcription.text;
    const wordCount = transcript.split(/\s+/).filter(Boolean).length;
    const speakingRate = durationSecStr
      ? Math.round((wordCount / parseInt(durationSecStr, 10)) * 60)
      : null;

    let questionText = customText ?? "";
    let sampleB7Text = "";
    if (questionId) {
      const { data: q } = await supabase
        .from("questions")
        .select("text")
        .eq("id", questionId)
        .single();
      if (q) questionText = q.text;

      const { data: sample } = await supabase
        .from("ai_samples")
        .select("text")
        .eq("question_id", questionId)
        .eq("band", 7)
        .maybeSingle();
      if (sample) sampleB7Text = sample.text;
    }

    const completion = await openai.chat.completions.create({
      model: "gpt-4o",
      response_format: { type: "json_object" },
      messages: [
        {
          role: "system",
          content: `You are an IELTS Speaking examiner scoring a Vietnamese student's answer. Return JSON ONLY in this exact shape:

{
  "band_fluency": <0.5-step number 4.0-9.0>,
  "band_lexical": <number>,
  "band_grammar": <number>,
  "band_pronunciation": <number>,
  "band_overall": <average rounded to nearest 0.5>,
  "errors_grammar": [{"phrase": "<from transcript>", "fix": "<corrected>", "why": "<short Vietnamese explanation>"}],
  "errors_lexical": [{"phrase": "<basic word/phrase>", "suggest": "<band-7+ alternative>", "why": "<Vietnamese reason>"}],
  "errors_pronunciation": [{"word": "<word>", "ipa": "<IPA>", "advice": "<Vietnamese advice>"}],
  "filler_words_count": <count of "uhm" "you know" "like" filler usages>,
  "comparison_band7": {"upgrades": ["<Vietnamese suggestion 1>", "<Vietnamese suggestion 2>"]}
}

Pronunciation: approximate from transcript patterns. Common Vietnamese learner errors:
- /θ/ /ð/ → /t/ /d/ (e.g. "tink" instead of "think")
- final consonants dropped
- /v/ /f/ confused
Pick 2-4 likely pronunciation issues. Don't list more than 4.

Lexical: only flag clearly basic/repetitive choices. Grammar: max 5 errors.`,
        },
        {
          role: "user",
          content: `Question: ${questionText}\n\nStudent's transcript: "${transcript}"${
            sampleB7Text ? `\n\nReference Sample Band 7 (for comparison_band7.upgrades):\n${sampleB7Text}` : ""
          }`,
        },
      ],
      temperature: 0.4,
    });

    const raw = completion.choices[0]?.message?.content;
    if (!raw) {
      return NextResponse.json({ error: "Scoring failed (empty)" }, { status: 502 });
    }

    let grading: GradingResponse;
    try {
      grading = JSON.parse(raw);
    } catch {
      return NextResponse.json({ error: "Scoring JSON parse failed" }, { status: 502 });
    }

    const audioMinutes = durationSecStr ? parseInt(durationSecStr, 10) / 60 : 0.5;
    const aiCostUsd = audioMinutes * 0.006 + 0.05;

    const { error: scoringError } = await supabase
      .from("scoring_results")
      .insert({
        attempt_id: attemptId,
        transcript,
        word_count: wordCount,
        speaking_rate_wpm: speakingRate,
        band_fluency: grading.band_fluency,
        band_lexical: grading.band_lexical,
        band_grammar: grading.band_grammar,
        band_pronunciation: grading.band_pronunciation,
        band_overall: grading.band_overall,
        errors_grammar: grading.errors_grammar,
        errors_lexical: grading.errors_lexical,
        errors_pronunciation: grading.errors_pronunciation,
        filler_words_count: grading.filler_words_count,
        comparison_band7: grading.comparison_band7,
        ai_cost_usd: parseFloat(aiCostUsd.toFixed(4)),
      });

    if (scoringError) {
      console.error("scoring insert failed:", scoringError);
      return NextResponse.json({ error: "Failed to save scoring" }, { status: 500 });
    }

    return NextResponse.json({ ok: true, attempt_id: attemptId });
  } catch (err) {
    console.error("score endpoint error:", err);
    const msg = err instanceof Error ? err.message : "Unknown error";
    return NextResponse.json({ error: msg }, { status: 500 });
  }
}
```

- [ ] **Step 2: Build + restart**

```bash
cd ~/Documents/speaklab
pnpm build 2>&1 | tail -10
pm2 restart speaklab --update-env
sleep 4
```

- [ ] **Step 3: Commit**

```bash
cd ~/Documents/speaklab
git add src/app/api/practice/score/route.ts
git commit -m "feat(ai): /api/practice/score (Whisper STT + gpt-4o scoring + Storage upload)"
```

---

### Task 3: Mode Thi thử client component

**Files:**
- Create: `~/Documents/speaklab/src/app/practice/q/[id]/test-mode-client.tsx`
- Modify: `~/Documents/speaklab/src/app/practice/q/[id]/page.tsx`

- [ ] **Step 1: Create client component**

Create `~/Documents/speaklab/src/app/practice/q/[id]/test-mode-client.tsx`:

```tsx
"use client";

import { useState, useRef } from "react";
import { useRouter } from "next/navigation";
import { Button } from "@/components/ui/button";

const PART_DURATIONS: Record<number, number> = {
  1: 30,
  2: 120,
  3: 45,
};

type Props = {
  questionId: string;
  partId: number;
};

export default function TestModeClient({ questionId, partId }: Props) {
  const [state, setState] = useState<"ready" | "recording" | "analyzing">("ready");
  const [error, setError] = useState<string | null>(null);
  const maxDuration = PART_DURATIONS[partId] ?? 60;
  const [secondsLeft, setSecondsLeft] = useState(maxDuration);
  const mediaRecorderRef = useRef<MediaRecorder | null>(null);
  const chunksRef = useRef<Blob[]>([]);
  const startTimeRef = useRef<number>(0);
  const timerRef = useRef<ReturnType<typeof setInterval> | null>(null);
  const router = useRouter();

  async function startRecording() {
    setError(null);
    try {
      const stream = await navigator.mediaDevices.getUserMedia({ audio: true });
      const mr = new MediaRecorder(stream, { mimeType: "audio/webm" });
      chunksRef.current = [];
      mr.ondataavailable = (e) => {
        if (e.data.size > 0) chunksRef.current.push(e.data);
      };
      mr.onstop = async () => {
        stream.getTracks().forEach((t) => t.stop());
        if (timerRef.current) clearInterval(timerRef.current);
        await uploadAndScore();
      };
      mediaRecorderRef.current = mr;
      mr.start();
      startTimeRef.current = Date.now();
      setState("recording");
      setSecondsLeft(maxDuration);

      timerRef.current = setInterval(() => {
        const elapsed = Math.floor((Date.now() - startTimeRef.current) / 1000);
        const remaining = Math.max(0, maxDuration - elapsed);
        setSecondsLeft(remaining);
        if (remaining <= 0) {
          mr.stop();
        }
      }, 250);
    } catch (err) {
      console.error(err);
      setError("Không truy cập được mic. Kiểm tra quyền browser.");
    }
  }

  function stopRecording() {
    mediaRecorderRef.current?.stop();
  }

  async function uploadAndScore() {
    setState("analyzing");
    const blob = new Blob(chunksRef.current, { type: "audio/webm" });
    const durationSec = Math.floor((Date.now() - startTimeRef.current) / 1000);
    const fd = new FormData();
    fd.append("audio", blob, "recording.webm");
    fd.append("question_id", questionId);
    fd.append("duration_sec", String(durationSec));

    try {
      const res = await fetch("/api/practice/score", { method: "POST", body: fd });
      if (!res.ok) {
        const errBody = await res.json().catch(() => ({ error: "Unknown" }));
        throw new Error(errBody.error || `HTTP ${res.status}`);
      }
      const data = await res.json();
      router.push(`/result/${data.attempt_id}`);
    } catch (err) {
      console.error(err);
      setError(err instanceof Error ? err.message : "Chấm bài thất bại");
      setState("ready");
    }
  }

  const mm = String(Math.floor(secondsLeft / 60)).padStart(2, "0");
  const ss = String(secondsLeft % 60).padStart(2, "0");

  return (
    <div className="bg-white rounded-2xl p-8 border border-slate-200 mb-6 text-center">
      {state === "ready" && (
        <>
          <div className="text-sm text-brand-violet font-semibold mb-2">
            ⏱ Bạn sẽ có <b>{maxDuration} giây</b> để trả lời
          </div>
          <button
            onClick={startRecording}
            className="w-32 h-32 rounded-full bg-gradient-to-br from-brand-violet to-indigo-400 text-white text-5xl mx-auto my-6 shadow-2xl hover:scale-105 transition cursor-pointer"
            aria-label="Bắt đầu ghi âm"
          >
            🎙
          </button>
          <h2 className="text-xl font-bold text-brand-navy mb-2">Sẵn sàng ghi âm?</h2>
          <p className="text-sm text-slate-500 max-w-md mx-auto">
            Click vào mic. AI sẽ chấm 4 tiêu chí band IELTS sau khi bạn dừng.
          </p>
          {error && (
            <div className="mt-4 text-sm text-rose-600">⚠️ {error}</div>
          )}
        </>
      )}

      {state === "recording" && (
        <>
          <div className="inline-flex items-center gap-2 bg-rose-50 text-rose-900 px-3 py-1 rounded-full text-xs font-bold mb-3">
            <span className="w-2 h-2 bg-rose-500 rounded-full animate-pulse" />
            ĐANG GHI ÂM
          </div>
          <div className="text-6xl font-bold text-rose-500 mb-1 tabular-nums">
            {mm}:{ss}
          </div>
          <div className="text-xs uppercase tracking-wide text-slate-400 mb-6">còn lại</div>
          <Button
            onClick={stopRecording}
            className="bg-rose-500 hover:bg-rose-600 text-white px-8 py-4 text-lg"
          >
            ⏹ Dừng &amp; Phân tích
          </Button>
        </>
      )}

      {state === "analyzing" && (
        <>
          <div className="w-20 h-20 mx-auto mb-4 rounded-full border-4 border-brand-violet border-t-brand-teal animate-spin" />
          <h2 className="text-xl font-bold text-brand-navy mb-2">AI đang chấm bài...</h2>
          <p className="text-sm text-slate-500">Quá trình mất 8-15 giây. Đừng đóng tab.</p>
        </>
      )}
    </div>
  );
}
```

- [ ] **Step 2: Update Mode Học page to branch + add toggle**

Edit `~/Documents/speaklab/src/app/practice/q/[id]/page.tsx`:

Add import at top:
```typescript
import TestModeClient from "./test-mode-client";
```

Update component signature to accept searchParams:
```typescript
export default async function ModeLearnPage({
  params,
  searchParams,
}: {
  params: Promise<{ id: string }>;
  searchParams: Promise<{ mode?: string }>;
}) {
  const { id } = await params;
  const { mode } = await searchParams;
```

Find the existing badge block:
```tsx
            <span className="bg-white border border-slate-200 px-2.5 py-1 rounded-full text-slate-600">
              📚 MODE HỌC
            </span>
```

Replace with:
```tsx
            <span className="bg-white border border-slate-200 px-2.5 py-1 rounded-full text-slate-600">
              {mode === "test" ? "🎙 MODE THI THỬ" : "📚 MODE HỌC"}
            </span>
          </div>
          <div className="flex gap-1 bg-slate-100 rounded-full p-1 w-fit mb-3 text-xs">
            <a
              href="?mode=learn"
              className={`px-3 py-1 rounded-full font-semibold ${
                mode !== "test" ? "bg-white text-brand-violet shadow-sm" : "text-slate-500"
              }`}
            >
              📚 Học
            </a>
            <a
              href="?mode=test"
              className={`px-3 py-1 rounded-full font-semibold ${
                mode === "test" ? "bg-white text-brand-violet shadow-sm" : "text-slate-500"
              }`}
            >
              🎙 Thi thử
            </a>
```

(Note: be careful to preserve the surrounding `<div>` structure — the Mode toggle goes in a NEW `<div>` immediately after the badges container closes.)

Find the existing sample render block:
```tsx
        {sample ? (
          <div className="bg-white rounded-2xl p-6 border border-slate-200 mb-6">
            ...
          </div>
        ) : (
          <div className="bg-rose-50 border border-rose-200 rounded-xl p-6 text-rose-900">
            ⚠️ Không tải được sample. ...
          </div>
        )}
```

Wrap with mode check:
```tsx
        {mode === "test" ? (
          <TestModeClient questionId={id} partId={topic?.part_id ?? 1} />
        ) : sample ? (
          <div className="bg-white rounded-2xl p-6 border border-slate-200 mb-6">
            ...existing content...
          </div>
        ) : (
          <div className="bg-rose-50 border border-rose-200 rounded-xl p-6 text-rose-900">
            ⚠️ Không tải được sample. Có thể OPENAI_API_KEY chưa đúng. Thử lại sau.
          </div>
        )}
```

- [ ] **Step 3: Build + restart**

```bash
cd ~/Documents/speaklab
pnpm build 2>&1 | tail -10
pm2 restart speaklab --update-env
sleep 4
```

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab
git add src/app/practice/q/[id]/
git commit -m "feat(practice): Mode Thi thử client component (MediaRecorder + 3 states + toggle)"
```

---

### Task 4: Result page

**Files:**
- Modify: `~/Documents/speaklab/src/lib/supabase/middleware.ts`
- Create: `~/Documents/speaklab/src/app/result/[attemptId]/page.tsx`

- [ ] **Step 1: Update middleware**

Edit `~/Documents/speaklab/src/lib/supabase/middleware.ts`. Find:
```typescript
const isProtected =
  path.startsWith("/onboarding") ||
  path.startsWith("/home") ||
  path.startsWith("/practice");
```

Replace with:
```typescript
const isProtected =
  path.startsWith("/onboarding") ||
  path.startsWith("/home") ||
  path.startsWith("/practice") ||
  path.startsWith("/result");
```

- [ ] **Step 2: Create result page**

Create `~/Documents/speaklab/src/app/result/[attemptId]/page.tsx`:

```tsx
import { createClient } from "@/lib/supabase/server";
import { notFound } from "next/navigation";
import Link from "next/link";

type GrammarErr = { phrase: string; fix: string; why: string };
type LexicalErr = { phrase: string; suggest: string; why: string };
type PronErr = { word: string; ipa: string; advice: string };
type Comparison = { upgrades: string[] };

export default async function ResultPage({
  params,
}: {
  params: Promise<{ attemptId: string }>;
}) {
  const { attemptId } = await params;
  const supabase = await createClient();

  const { data: attempt } = await supabase
    .from("attempts")
    .select("id, question_id, custom_question_text, mode, duration_sec, created_at, questions(text, text_vi, topics(name, slug, part_id))")
    .eq("id", attemptId)
    .maybeSingle();

  if (!attempt) notFound();

  const { data: scoring } = await supabase
    .from("scoring_results")
    .select("*")
    .eq("attempt_id", attemptId)
    .maybeSingle();

  if (!scoring) {
    return (
      <main className="min-h-screen flex items-center justify-center p-6">
        <div className="bg-white rounded-xl p-8 max-w-md text-center">
          <h1 className="text-xl font-bold text-brand-navy mb-2">Đang chấm bài...</h1>
          <p className="text-sm text-slate-500">Tải lại trang sau vài giây.</p>
        </div>
      </main>
    );
  }

  const qRaw = attempt.questions as unknown;
  const q = (Array.isArray(qRaw) ? qRaw[0] : qRaw) as
    | { text: string; text_vi: string; topics: { name: string; slug: string; part_id: number } | { name: string; slug: string; part_id: number }[] }
    | null;
  const topicRaw = q?.topics as unknown;
  const topic = (Array.isArray(topicRaw) ? topicRaw[0] : topicRaw) as
    | { name: string; slug: string; part_id: number }
    | null;

  const grammarErrs = (scoring.errors_grammar ?? []) as GrammarErr[];
  const lexicalErrs = (scoring.errors_lexical ?? []) as LexicalErr[];
  const pronErrs = (scoring.errors_pronunciation ?? []) as PronErr[];
  const comparison = scoring.comparison_band7 as Comparison | null;

  return (
    <main className="min-h-screen bg-slate-50 p-8">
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
        <div className="bg-gradient-to-br from-brand-violet to-indigo-500 text-white rounded-2xl p-8 mb-6 grid grid-cols-[180px_1fr] gap-6 items-center">
          <div className="w-44 h-44 rounded-full bg-white/10 border-4 border-white/30 flex flex-col items-center justify-center">
            <div className="text-5xl font-extrabold">{scoring.band_overall?.toFixed(1)}</div>
            <div className="text-xs uppercase tracking-wide opacity-80 mt-1">Band tổng</div>
          </div>
          <div>
            <div className="text-xs uppercase tracking-wide opacity-80 mb-1">
              {topic ? `Part ${topic.part_id} · ${topic.name}` : "Câu tự thêm"} · {new Date(attempt.created_at).toLocaleString("vi-VN")}
            </div>
            <h1 className="text-2xl font-bold mb-3">
              {q?.text ?? attempt.custom_question_text}
            </h1>
            <Link
              href={topic ? `/practice/q/${attempt.question_id}?mode=test` : `/practice`}
              className="inline-block bg-white text-brand-violet px-4 py-2 rounded-lg text-sm font-bold hover:bg-slate-50"
            >
              🔁 Luyện lại
            </Link>
          </div>
        </div>

        <div className="grid grid-cols-4 gap-3 mb-6">
          {[
            { label: "Fluency", value: scoring.band_fluency, color: "from-violet-400 to-violet-600" },
            { label: "Lexical", value: scoring.band_lexical, color: "from-teal-400 to-teal-600" },
            { label: "Grammar", value: scoring.band_grammar, color: "from-amber-400 to-amber-600" },
            { label: "Pronunciation", value: scoring.band_pronunciation, color: "from-pink-400 to-pink-600" },
          ].map((c) => (
            <div key={c.label} className="bg-white rounded-xl border border-slate-200 p-4">
              <div className="text-xs text-slate-500 mb-1">{c.label}</div>
              <div className="text-2xl font-extrabold text-brand-navy">{c.value?.toFixed(1) ?? "—"}</div>
              <div className={`h-1 bg-gradient-to-r ${c.color} rounded-full mt-2`}
                style={{ width: `${(parseFloat(String(c.value ?? 0)) / 9) * 100}%` }} />
            </div>
          ))}
        </div>

        <section className="bg-white rounded-2xl p-6 border border-slate-200 mb-6">
          <h2 className="font-bold text-brand-navy mb-2">📝 Transcript</h2>
          <div className="text-xs text-slate-500 mb-3 flex gap-4 flex-wrap">
            <span><b>{scoring.word_count}</b> từ</span>
            <span><b>{attempt.duration_sec}s</b></span>
            {scoring.speaking_rate_wpm && <span>Tốc độ <b>{scoring.speaking_rate_wpm} wpm</b></span>}
            <span><b>{scoring.filler_words_count}</b> filler</span>
            <span><b>{grammarErrs.length}</b> lỗi grammar · <b>{lexicalErrs.length}</b> lỗi lexical · <b>{pronErrs.length}</b> phát âm</span>
          </div>
          <div className="bg-amber-50 border border-amber-200 rounded-xl p-4 text-brand-navy leading-loose">
            {scoring.transcript}
          </div>
        </section>

        {(grammarErrs.length > 0 || lexicalErrs.length > 0) && (
          <section className="grid grid-cols-2 gap-4 mb-6">
            {grammarErrs.length > 0 && (
              <div className="bg-white rounded-2xl p-5 border border-slate-200">
                <h3 className="font-bold text-rose-700 mb-3 text-sm">📚 Lỗi Grammar ({grammarErrs.length})</h3>
                <div className="space-y-2">
                  {grammarErrs.map((e, i) => (
                    <div key={i} className="text-sm border-b border-slate-100 last:border-0 pb-2 last:pb-0">
                      <div className="text-rose-700">&ldquo;{e.phrase}&rdquo; → <b className="text-emerald-700">{e.fix}</b></div>
                      <div className="text-xs text-slate-500 mt-0.5">{e.why}</div>
                    </div>
                  ))}
                </div>
              </div>
            )}
            {lexicalErrs.length > 0 && (
              <div className="bg-white rounded-2xl p-5 border border-slate-200">
                <h3 className="font-bold text-amber-700 mb-3 text-sm">🔤 Lexical ({lexicalErrs.length})</h3>
                <div className="space-y-2">
                  {lexicalErrs.map((e, i) => (
                    <div key={i} className="text-sm border-b border-slate-100 last:border-0 pb-2 last:pb-0">
                      <div className="text-amber-700">&ldquo;{e.phrase}&rdquo; → thử <b className="text-emerald-700">{e.suggest}</b></div>
                      <div className="text-xs text-slate-500 mt-0.5">{e.why}</div>
                    </div>
                  ))}
                </div>
              </div>
            )}
          </section>
        )}

        {pronErrs.length > 0 && (
          <section className="bg-white rounded-2xl p-5 border border-slate-200 mb-6">
            <h3 className="font-bold text-pink-700 mb-3 text-sm">🔊 Phát âm cần luyện ({pronErrs.length})</h3>
            <div className="space-y-2">
              {pronErrs.map((e, i) => (
                <div key={i} className="text-sm border-b border-slate-100 last:border-0 pb-2 last:pb-0">
                  <div className="flex items-baseline gap-2">
                    <code className="bg-slate-50 border border-slate-200 px-2 py-0.5 rounded text-xs text-slate-700 font-mono">
                      {e.ipa}
                    </code>
                    <b className="text-pink-900">{e.word}</b>
                  </div>
                  <div className="text-xs text-slate-600 mt-0.5">{e.advice}</div>
                </div>
              ))}
            </div>
          </section>
        )}

        {comparison && comparison.upgrades?.length > 0 && (
          <section className="bg-emerald-50 border border-emerald-200 rounded-2xl p-5 mb-6">
            <h3 className="font-bold text-emerald-900 mb-3 text-sm">📊 Đề xuất nâng band</h3>
            <ul className="text-sm text-emerald-900 list-disc list-inside space-y-1">
              {comparison.upgrades.map((u, i) => (
                <li key={i}>{u}</li>
              ))}
            </ul>
          </section>
        )}

        <div className="flex gap-3 justify-center">
          <Link href="/home" className="bg-white border border-slate-200 px-5 py-2.5 rounded-lg text-sm font-semibold text-brand-navy">
            Về Dashboard
          </Link>
          <Link
            href={topic ? `/practice/q/${attempt.question_id}?mode=test` : `/practice`}
            className="bg-gradient-to-r from-brand-violet to-brand-teal text-white px-5 py-2.5 rounded-lg text-sm font-semibold"
          >
            🔁 Luyện lại câu này
          </Link>
        </div>
      </div>
    </main>
  );
}
```

- [ ] **Step 3: Build + verify**

```bash
cd ~/Documents/speaklab
pnpm build 2>&1 | tail -10
pm2 restart speaklab --update-env
sleep 4
curl -s -o /dev/null -w "/result/x unauth: %{http_code}\n" https://speaklab.vn/result/dummy
```

Expected: 307.

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab
git add src/app/result/ src/lib/supabase/middleware.ts
git commit -m "feat(result): /result/[attemptId] page (hero band + 4 criteria + transcript + errors + comparison)"
```

---

### Task 5: Dashboard last attempt + E2E test + final

**Files:**
- Modify: `~/Documents/speaklab/src/app/home/page.tsx`
- Create: `~/Documents/speaklab/e2e/practice-test-mode.spec.ts`

- [ ] **Step 1: Add last attempt to dashboard**

Edit `~/Documents/speaklab/src/app/home/page.tsx`. After `const { data: profile } = ...`, add:

```typescript
  const { data: lastAttempt } = await supabase
    .from("attempts")
    .select("id, mode, created_at, questions(text), scoring_results(band_overall)")
    .order("created_at", { ascending: false })
    .limit(1)
    .maybeSingle();

  const lastQRaw = lastAttempt?.questions as unknown;
  const lastQ = (Array.isArray(lastQRaw) ? lastQRaw[0] : lastQRaw) as { text: string } | null;
  const lastScoringRaw = lastAttempt?.scoring_results as unknown;
  const lastScoring = (Array.isArray(lastScoringRaw) ? lastScoringRaw[0] : lastScoringRaw) as { band_overall: number } | null;
```

In JSX, after the trial banner closing, BEFORE the `<h1>Xin chào...`, insert:

```tsx
        {lastAttempt && lastScoring && (
          <Link
            href={`/result/${lastAttempt.id}`}
            className="block bg-white border border-slate-200 rounded-xl p-4 mb-6 hover:border-brand-violet hover:shadow-lg transition-all"
          >
            <div className="text-xs text-slate-500 uppercase tracking-wide mb-1">
              Lần luyện gần nhất · Band {lastScoring.band_overall?.toFixed(1)}
            </div>
            <div className="text-sm font-semibold text-brand-navy line-clamp-2">
              {lastQ?.text ?? "Câu tự thêm"}
            </div>
            <div className="text-xs text-brand-violet mt-1">Xem chi tiết →</div>
          </Link>
        )}
```

- [ ] **Step 2: Write E2E (UI smoke for Mode Thi thử toggle)**

Create `~/Documents/speaklab/e2e/practice-test-mode.spec.ts`:

```typescript
import { test, expect } from "@playwright/test";

test("Mode Thi thử UI loads with mic button", async ({ page }) => {
  test.setTimeout(60_000);
  const email = `tm-${Date.now()}@speaklab.test`;
  const password = "TestPass123!";

  await page.goto("https://speaklab.vn/signup");
  await page.getByLabel("Tên của bạn").fill("TM User");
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
  await page.getByRole("link", { name: /Hometown/ }).first().click();
  await page.getByText(/What do you like most about your hometown\?/).click();

  await page.getByText(/🎙 Thi thử/).click();
  await expect(page).toHaveURL(/mode=test/, { timeout: 5000 });
  await expect(page.getByText(/Sẵn sàng ghi âm/)).toBeVisible();
  await expect(page.getByText(/30 giây/)).toBeVisible();
});
```

- [ ] **Step 3: Build + restart + run E2E**

```bash
cd ~/Documents/speaklab
pnpm build 2>&1 | tail -10
pm2 restart speaklab --update-env
sleep 4
pnpm e2e 2>&1 | tail -15
```

Expected: 5 passed.

- [ ] **Step 4: Cleanup**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "delete from auth.users where email like 'tm-%@speaklab.test' or email like 'practice-%@speaklab.test' or email like 'test-%@speaklab.test';"
```

- [ ] **Step 5: Commit**

```bash
cd ~/Documents/speaklab
git add src/app/home/page.tsx e2e/practice-test-mode.spec.ts
git commit -m "feat(home)+test(e2e): last-attempt banner on dashboard + Mode Thi thử UI smoke"
```

---

### Task 6: Phase 3 final verification + push + spec done

- [ ] **Step 1: Final E2E**

```bash
cd ~/Documents/speaklab
pnpm e2e 2>&1 | tail -10
```

Expected: 5 passed.

- [ ] **Step 2: Verify all routes**

```bash
docker run --rm curlimages/curl:latest -s -o /dev/null -w "/ HTTP %{http_code}\n" https://speaklab.vn/
docker run --rm curlimages/curl:latest -s -o /dev/null -w "/api/health HTTP %{http_code}\n" https://speaklab.vn/api/health
docker run --rm curlimages/curl:latest -s -o /dev/null -w "/result/x unauth HTTP %{http_code}\n" https://speaklab.vn/result/dummy
```

Expected: 200/200/307.

- [ ] **Step 3: Push**

```bash
cd ~/Documents/speaklab
git push
git log --oneline | head -10
```

- [ ] **Step 4: Mark Phase 3 done in spec doc**

Edit `/Users/server/Downloads/Speaklab.vn/docs/superpowers/specs/2026-04-29-speaklab-design.md`. Find:
```
4. **Phase 3 — Mode Thi thử + Result** (7–10 ngày): MediaRecorder, scoring pipeline (Whisper + GPT-4o + GPT-4o-audio), Result page.
```

Replace with:
```
4. **Phase 3 — Mode Thi thử + Result** ✅ **DONE 2026-05-08** — attempts + scoring_results + audio Storage bucket, /api/practice/score (Whisper + gpt-4o single-call scoring), Mode Thi thử client (MediaRecorder, 3 states), Result page (hero band + 4 criteria + transcript + errors + B7 comparison), Dashboard last-attempt banner. E2E UI smoke passes. Note: gpt-4o-audio-preview deferred — pronunciation approximated from transcript.
```

- [ ] **Step 5: Final summary**

```bash
echo ""
echo "════════════════════════════════"
echo "🎉 PHASE 3 COMPLETE"
echo "════════════════════════════════"
echo "Test mode: https://speaklab.vn/practice/q/<id>?mode=test"
echo "Total commits: $(git -C ~/Documents/speaklab log --oneline | wc -l | tr -d ' ')"
git -C ~/Documents/speaklab log --oneline | head -10
```

---

## Phase 3 Done — what's next

**Next plan (Phase 4):** Mock Test Full — `mock_tests` table, /mock-test page (intro/Part 1/Part 2 cue card/Part 3/wrap), aggregate scoring across 3 parts.

## Out of scope for Phase 3

- gpt-4o-audio-preview real audio analysis (using transcript-based approximation)
- Per-word audio playback ("Bạn nói" / "AI mẫu") in Result page
- 6-step pipeline progress UI (single spinner only)
- Rate limiting / free plan enforcement on /api/practice/score (defer Phase 5)
- Real audio E2E test with fake media stream (UI smoke only)
- Audio playback ("Nghe lại bài của bạn") — defer
- PDF export — defer
- Per-criterion expandables — defer
