# SpeakLab.vn — Phase 4 Mock Test Full Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development. Steps use checkbox (`- [ ]`) syntax.

**Goal:** User hoàn thành Mock Test 9 câu (Part 1×4 + Part 2×1 cue card + Part 3×4) → AI chấm tổng hợp 1 lần → Result page hiển thị band tổng hợp.

**Architecture:** Client component 6 trạng thái lưu tất cả audio blobs trong RAM → POST 1 lần `/api/mock-test/score` khi kết thúc → Server: INSERT mock_test + 9 attempts + upload 9 audio → Whisper 9× → 1 gpt-4o call với toàn bộ transcript → INSERT scoring_results → redirect `/result/[attemptId]`.

**Tech additions:** none — tái sử dụng MediaRecorder, Whisper, gpt-4o, Storage, Result page của Phase 3.

**Spec:** Section 3.1 (mock_tests table), Section 5.7 (6 state UI), Section 4.1 (/api/mock-test/score).

**Phase 3 outputs:** attempts + scoring_results + /api/practice/score, /result/[attemptId], Mode Thi thử. 15 commits on main.

**Phase 4 Definition of Done:**
- ✅ Migration 004: `mock_tests` table, `cue_card_bullets` trên questions, mode='mock_test' trong attempts
- ✅ Seed: Part 2 (3 cue cards) + Part 3 (5 deep questions)
- ✅ `GET /api/mock-test/questions` — chọn câu, tạo mock_tests row
- ✅ `/mock-test` page với MockTestClient 6 state (Intro/Part1/P2Prep/P2Rec/Part3/Wrap)
- ✅ `POST /api/mock-test/score` — 9 audio → 9 Whisper → 1 gpt-4o → scoring_results
- ✅ Result page nhận diện mode='mock_test', hiển thị banner "Mock Test Full"
- ✅ Dashboard: "Bắt đầu Mock Test" quick-action
- ✅ E2E UI smoke: auth → /mock-test intro loads với 3 part cards
- ✅ All commits pushed, author `nttung.182@gmail.com`

---

### Task 1: Migration 004 + seed Part 2/3 questions

**Files:**
- Create: `~/Documents/speaklab/supabase/migrations/2026-05-09-004_mock_tests.sql`
- Create: `~/Documents/speaklab/supabase/seeds/2026-05-09-002_part2_part3_seed.sql`

- [ ] **Step 1: Write migration**

Create `~/Documents/speaklab/supabase/migrations/2026-05-09-004_mock_tests.sql`:

```sql
-- Phase 4 — mock_tests table + cue_card_bullets on questions + mock_test mode

-- 1. Add cue_card_bullets to questions (Part 2 only, null for Part 1/3)
alter table public.questions
  add column if not exists cue_card_bullets jsonb default null;

-- 2. Widen attempts.mode check to include 'mock_test'
alter table public.attempts
  drop constraint if exists attempts_mode_check;
alter table public.attempts
  add constraint attempts_mode_check
  check (mode in ('learn', 'test', 'mock_test'));

-- 3. mock_tests table
create table if not exists public.mock_tests (
  id             uuid primary key default gen_random_uuid(),
  user_id        uuid not null references auth.users(id) on delete cascade,
  topic_part1_id uuid references public.topics(id) on delete set null,
  cue_card_question_id uuid references public.questions(id) on delete set null,
  status         text not null default 'in_progress'
                   check (status in ('in_progress', 'completed', 'abandoned')),
  band_overall   decimal(3,1),
  total_duration_sec int,
  started_at     timestamptz not null default now(),
  completed_at   timestamptz
);

create index if not exists mock_tests_user_idx on public.mock_tests(user_id, started_at desc);

-- 4. Add FK constraint on attempts.is_part_of_mock_test
-- (column already exists as plain uuid from migration 003 — add FK now)
alter table public.attempts
  drop constraint if exists attempts_is_part_of_mock_test_fkey;
alter table public.attempts
  add constraint attempts_is_part_of_mock_test_fkey
  foreign key (is_part_of_mock_test) references public.mock_tests(id) on delete set null;

-- 5. RLS
alter table public.mock_tests enable row level security;

drop policy if exists "Users see own mock_tests" on public.mock_tests;
create policy "Users see own mock_tests" on public.mock_tests
  for select using (auth.uid() = user_id);

drop policy if exists "Users insert own mock_tests" on public.mock_tests;
create policy "Users insert own mock_tests" on public.mock_tests
  for insert with check (auth.uid() = user_id);

drop policy if exists "Users update own mock_tests" on public.mock_tests;
create policy "Users update own mock_tests" on public.mock_tests
  for update using (auth.uid() = user_id);
```

- [ ] **Step 2: Write seed**

Create `~/Documents/speaklab/supabase/seeds/2026-05-09-002_part2_part3_seed.sql`:

```sql
-- Phase 4 seed: Part 2 (cue cards) + Part 3 (deep questions)

-- Part 2 topic
insert into public.topics (id, part_id, name, slug, icon_emoji, month_added)
values (
  '00000002-0000-0000-0000-000000000001',
  2,
  'People & Admiration',
  'people-admiration',
  '👨‍👩‍👧',
  '2026-04-01'
) on conflict (id) do nothing;

-- Part 2 cue card questions (3)
insert into public.questions (id, topic_id, text, text_vi, difficulty, month_added, cue_card_bullets) values
(
  '00000002-0001-0000-0000-000000000001',
  '00000002-0000-0000-0000-000000000001',
  'Describe a person you admire in your family',
  'Mô tả một người bạn ngưỡng mộ trong gia đình',
  'standard',
  '2026-04-01',
  '["Who this person is", "What they do or have done", "How long you have known them", "Explain why you admire this person"]'
),
(
  '00000002-0001-0000-0000-000000000002',
  '00000002-0000-0000-0000-000000000001',
  'Describe a famous person you would like to meet',
  'Mô tả một người nổi tiếng bạn muốn gặp',
  'standard',
  '2026-04-01',
  '["Who this person is", "What this person is famous for", "How you first heard about them", "Explain why you would like to meet this person"]'
),
(
  '00000002-0001-0000-0000-000000000003',
  '00000002-0000-0000-0000-000000000001',
  'Describe a teacher who has had a great influence on you',
  'Mô tả một giáo viên đã có ảnh hưởng lớn đến bạn',
  'standard',
  '2026-04-01',
  '["Who this teacher is", "What subject they taught", "When you were taught by them", "Explain why they had such a big influence on you"]'
)
on conflict (id) do nothing;

-- Part 3 topic
insert into public.topics (id, part_id, name, slug, icon_emoji, month_added)
values (
  '00000003-0000-0000-0000-000000000001',
  3,
  'Relationships & Society',
  'relationships-society',
  '🌐',
  '2026-04-01'
) on conflict (id) do nothing;

-- Part 3 questions (5)
insert into public.questions (id, topic_id, text, text_vi, difficulty, month_added) values
(
  '00000003-0001-0000-0000-000000000001',
  '00000003-0000-0000-0000-000000000001',
  'Why do you think family members have such a strong influence on people?',
  'Tại sao bạn nghĩ các thành viên gia đình có ảnh hưởng mạnh mẽ đến con người?',
  'standard',
  '2026-04-01'
),
(
  '00000003-0001-0000-0000-000000000002',
  '00000003-0000-0000-0000-000000000001',
  'Do you think the influence of family is stronger or weaker than it used to be?',
  'Bạn nghĩ ảnh hưởng của gia đình hiện nay mạnh hơn hay yếu hơn so với trước?',
  'hard',
  '2026-04-01'
),
(
  '00000003-0001-0000-0000-000000000003',
  '00000003-0000-0000-0000-000000000001',
  'What qualities do you think make a good role model for young people?',
  'Bạn nghĩ những phẩm chất nào làm cho một người trở thành hình mẫu tốt cho giới trẻ?',
  'standard',
  '2026-04-01'
),
(
  '00000003-0001-0000-0000-000000000004',
  '00000003-0000-0000-0000-000000000001',
  'How can public figures use their fame to benefit society?',
  'Người nổi tiếng có thể sử dụng sự nổi tiếng của mình để mang lại lợi ích cho xã hội như thế nào?',
  'hard',
  '2026-04-01'
),
(
  '00000003-0001-0000-0000-000000000005',
  '00000003-0000-0000-0000-000000000001',
  'Do you think children today are more influenced by celebrities than by their families?',
  'Bạn có nghĩ trẻ em ngày nay bị ảnh hưởng bởi người nổi tiếng nhiều hơn gia đình không?',
  'hard',
  '2026-04-01'
)
on conflict (id) do nothing;
```

- [ ] **Step 3: Apply migration and seed**

```bash
docker exec -i supabase-db-speaklab psql -U postgres -d postgres < ~/Documents/speaklab/supabase/migrations/2026-05-09-004_mock_tests.sql
docker exec -i supabase-db-speaklab psql -U postgres -d postgres < ~/Documents/speaklab/supabase/seeds/2026-05-09-002_part2_part3_seed.sql
```

- [ ] **Step 4: Verify**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "\dt public.*"
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "select count(*) from public.topics; select count(*) from public.questions;"
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "select id, part_id, name from public.topics order by part_id;"
```

Expected: 8 tables (added mock_tests). topics: 4 rows. questions: 18 rows (10 Part1 + 3 Part2 + 5 Part3).

- [ ] **Step 5: Commit**

```bash
cd ~/Documents/speaklab
git add supabase/migrations/2026-05-09-004_mock_tests.sql supabase/seeds/2026-05-09-002_part2_part3_seed.sql
git commit -m "feat(db): mock_tests table + cue_card_bullets + Part2/3 seed (migration 004)"
```

---

### Task 2: /api/mock-test/questions endpoint

**Files:**
- Create: `~/Documents/speaklab/src/app/api/mock-test/questions/route.ts`

- [ ] **Step 1: Create endpoint**

Create `~/Documents/speaklab/src/app/api/mock-test/questions/route.ts`:

```typescript
import { NextResponse } from "next/server";
import { createClient } from "@/lib/supabase/server";
import { createClient as createServiceClient } from "@supabase/supabase-js";

function getAdminSupabase() {
  return createServiceClient(
    (process.env.SUPABASE_URL || process.env.NEXT_PUBLIC_SUPABASE_URL)!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!,
    { auth: { persistSession: false } }
  );
}

function shuffle<T>(arr: T[]): T[] {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
}

export async function GET() {
  const userClient = await createClient();
  const { data: { user } } = await userClient.auth.getUser();
  if (!user) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

  const supabase = getAdminSupabase();

  // Fetch user's preferred topics for Part 1
  const { data: profile } = await supabase
    .from("profiles")
    .select("preferred_topics")
    .eq("id", user.id)
    .maybeSingle();

  const preferred: string[] = profile?.preferred_topics ?? [];

  // Fetch all Part 1 topics
  const { data: part1Topics } = await supabase
    .from("topics")
    .select("id, slug, name")
    .eq("part_id", 1)
    .eq("archived", false);

  if (!part1Topics?.length) {
    return NextResponse.json({ error: "No Part 1 topics available" }, { status: 404 });
  }

  // Pick Part 1 topic: prefer user's preferred_topics, else random
  let chosenPart1Topic = part1Topics.find(t => preferred.includes(t.slug));
  if (!chosenPart1Topic) chosenPart1Topic = part1Topics[Math.floor(Math.random() * part1Topics.length)];

  // Pick 4 Part 1 questions from chosen topic
  const { data: part1Qs } = await supabase
    .from("questions")
    .select("id, text, text_vi, difficulty, cue_card_bullets")
    .eq("topic_id", chosenPart1Topic.id)
    .eq("archived", false);

  const part1Questions = shuffle(part1Qs ?? []).slice(0, 4);
  if (part1Questions.length < 4) {
    return NextResponse.json({ error: "Not enough Part 1 questions" }, { status: 404 });
  }

  // Pick 1 Part 2 cue card question
  const { data: part2Topics } = await supabase
    .from("topics")
    .select("id")
    .eq("part_id", 2)
    .eq("archived", false);

  if (!part2Topics?.length) {
    return NextResponse.json({ error: "No Part 2 topics available" }, { status: 404 });
  }

  const p2Topic = part2Topics[Math.floor(Math.random() * part2Topics.length)];
  const { data: part2Qs } = await supabase
    .from("questions")
    .select("id, text, text_vi, cue_card_bullets")
    .eq("topic_id", p2Topic.id)
    .eq("archived", false);

  if (!part2Qs?.length) {
    return NextResponse.json({ error: "No Part 2 questions available" }, { status: 404 });
  }

  const part2Question = part2Qs[Math.floor(Math.random() * part2Qs.length)];

  // Pick 4 Part 3 questions
  const { data: part3Topics } = await supabase
    .from("topics")
    .select("id")
    .eq("part_id", 3)
    .eq("archived", false);

  if (!part3Topics?.length) {
    return NextResponse.json({ error: "No Part 3 topics available" }, { status: 404 });
  }

  const p3Topic = part3Topics[Math.floor(Math.random() * part3Topics.length)];
  const { data: part3Qs } = await supabase
    .from("questions")
    .select("id, text, text_vi, difficulty")
    .eq("topic_id", p3Topic.id)
    .eq("archived", false);

  const part3Questions = shuffle(part3Qs ?? []).slice(0, 4);
  if (part3Questions.length < 4) {
    return NextResponse.json({ error: "Not enough Part 3 questions" }, { status: 404 });
  }

  // Create mock_tests row
  const { data: mockTest, error: mtError } = await supabase
    .from("mock_tests")
    .insert({
      user_id: user.id,
      topic_part1_id: chosenPart1Topic.id,
      cue_card_question_id: part2Question.id,
      status: "in_progress",
    })
    .select("id")
    .single();

  if (mtError || !mockTest) {
    console.error("mock_test insert failed:", mtError);
    return NextResponse.json({ error: "Failed to create mock test" }, { status: 500 });
  }

  return NextResponse.json({
    mock_test_id: mockTest.id,
    part1_topic: { id: chosenPart1Topic.id, name: chosenPart1Topic.name, slug: chosenPart1Topic.slug },
    part1_questions: part1Questions,
    part2_question: part2Question,
    part3_questions: part3Questions,
  });
}
```

- [ ] **Step 2: Build + restart**

```bash
cd ~/Documents/speaklab
pnpm build 2>&1 | tail -10
pm2 restart speaklab --update-env
sleep 4
```

- [ ] **Step 3: Smoke test (verify 401 for unauth)**

```bash
curl -s -o /dev/null -w "mock-test/questions unauth: %{http_code}\n" https://speaklab.vn/api/mock-test/questions
```

Expected: 401.

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab
git add src/app/api/mock-test/questions/route.ts
git commit -m "feat(api): GET /api/mock-test/questions (question selection + mock_tests row creation)"
```

---

### Task 3: MockTestClient component (6 states)

**Files:**
- Create: `~/Documents/speaklab/src/app/mock-test/mock-test-client.tsx`

- [ ] **Step 1: Create client component**

Create `~/Documents/speaklab/src/app/mock-test/mock-test-client.tsx`:

```tsx
"use client";

import { useState, useRef, useEffect, useCallback } from "react";
import { useRouter } from "next/navigation";

// ── Types ──────────────────────────────────────────────────────────────────
type Question = {
  id: string;
  text: string;
  text_vi: string;
  difficulty?: string;
  cue_card_bullets?: string[];
};

type MockTestData = {
  mock_test_id: string;
  part1_topic: { id: string; name: string; slug: string };
  part1_questions: Question[];
  part2_question: Question;
  part3_questions: Question[];
};

type AppState =
  | "loading"
  | "intro"
  | "part1"
  | "part2_prep"
  | "part2_rec"
  | "part3"
  | "wrap"
  | "scoring"
  | "error";

const PART1_DURATION = 30;
const PART2_PREP_DURATION = 60;
const PART2_REC_DURATION = 120;
const PART3_DURATION = 45;

// ── Component ──────────────────────────────────────────────────────────────
export default function MockTestClient() {
  const [appState, setAppState] = useState<AppState>("loading");
  const [testData, setTestData] = useState<MockTestData | null>(null);
  const [currentQIndex, setCurrentQIndex] = useState(0);
  const [isRecording, setIsRecording] = useState(false);
  const [secondsLeft, setSecondsLeft] = useState(0);
  const [prepNotes, setPrepNotes] = useState("");
  const [errorMsg, setErrorMsg] = useState<string | null>(null);

  // Recorded blobs: indices 0-3=Part1, 4=Part2, 5-8=Part3
  const blobsRef = useRef<Blob[]>([]);
  const durationsRef = useRef<number[]>([]);
  const mediaRecorderRef = useRef<MediaRecorder | null>(null);
  const chunksRef = useRef<Blob[]>([]);
  const startTimeRef = useRef<number>(0);
  const timerRef = useRef<ReturnType<typeof setInterval> | null>(null);
  const streamRef = useRef<MediaStream | null>(null);
  const router = useRouter();

  // ── Init: fetch questions on mount ────────────────────────────────────
  useEffect(() => {
    fetch("/api/mock-test/questions")
      .then(async (res) => {
        if (!res.ok) {
          const body = await res.json().catch(() => ({ error: "Unknown" }));
          throw new Error(body.error || `HTTP ${res.status}`);
        }
        return res.json();
      })
      .then((data: MockTestData) => {
        setTestData(data);
        setAppState("intro");
      })
      .catch((err) => {
        setErrorMsg(err.message);
        setAppState("error");
      });
  }, []);

  // ── Timer helpers ─────────────────────────────────────────────────────
  function startCountdown(duration: number, onEnd: () => void) {
    setSecondsLeft(duration);
    timerRef.current = setInterval(() => {
      setSecondsLeft((prev) => {
        if (prev <= 1) {
          clearInterval(timerRef.current!);
          onEnd();
          return 0;
        }
        return prev - 1;
      });
    }, 1000);
  }

  function clearTimer() {
    if (timerRef.current) {
      clearInterval(timerRef.current);
      timerRef.current = null;
    }
  }

  // ── Recording helpers ──────────────────────────────────────────────────
  const stopRecording = useCallback(() => {
    mediaRecorderRef.current?.stop();
  }, []);
  void stopRecording; // used in cleanup if needed

  async function startRecording(): Promise<void> {
    if (!streamRef.current || streamRef.current.getTracks().some(t => t.readyState === "ended")) {
      streamRef.current = await navigator.mediaDevices.getUserMedia({ audio: true });
    }
    chunksRef.current = [];
    const mr = new MediaRecorder(streamRef.current, { mimeType: "audio/webm" });
    mr.ondataavailable = (e) => { if (e.data.size > 0) chunksRef.current.push(e.data); };
    mediaRecorderRef.current = mr;
    mr.start();
    startTimeRef.current = Date.now();
    setIsRecording(true);
  }

  function finalizeRecording(): Promise<{ blob: Blob; duration: number }> {
    return new Promise((resolve) => {
      const mr = mediaRecorderRef.current!;
      mr.onstop = () => {
        const blob = new Blob(chunksRef.current, { type: "audio/webm" });
        const duration = Math.floor((Date.now() - startTimeRef.current) / 1000);
        resolve({ blob, duration });
      };
      mr.stop();
      setIsRecording(false);
    });
  }

  // ── State transitions ──────────────────────────────────────────────────

  async function handleStart() {
    setAppState("part1");
    setCurrentQIndex(0);
    try {
      await startRecording();
      startCountdown(PART1_DURATION, () => handlePart1QuestionDone(0));
    } catch {
      setErrorMsg("Không truy cập được mic. Kiểm tra quyền browser.");
      setAppState("error");
    }
  }

  async function handlePart1QuestionDone(index: number) {
    clearTimer();
    const { blob, duration } = await finalizeRecording();
    blobsRef.current[index] = blob;
    durationsRef.current[index] = duration;

    const nextIndex = index + 1;
    if (nextIndex < 4) {
      setCurrentQIndex(nextIndex);
      await startRecording();
      startCountdown(PART1_DURATION, () => handlePart1QuestionDone(nextIndex));
    } else {
      setAppState("part2_prep");
      startCountdown(PART2_PREP_DURATION, () => handleStartPart2Rec());
    }
  }

  async function handleStartPart2Rec() {
    clearTimer();
    setAppState("part2_rec");
    try {
      await startRecording();
      startCountdown(PART2_REC_DURATION, () => handlePart2RecDone());
    } catch {
      setErrorMsg("Không truy cập được mic. Kiểm tra quyền browser.");
      setAppState("error");
    }
  }

  async function handlePart2RecDone() {
    clearTimer();
    const { blob, duration } = await finalizeRecording();
    blobsRef.current[4] = blob;
    durationsRef.current[4] = duration;

    setAppState("part3");
    setCurrentQIndex(0);
    try {
      await startRecording();
      startCountdown(PART3_DURATION, () => handlePart3QuestionDone(0));
    } catch {
      setErrorMsg("Không truy cập được mic. Kiểm tra quyền browser.");
      setAppState("error");
    }
  }

  async function handlePart3QuestionDone(index: number) {
    clearTimer();
    const { blob, duration } = await finalizeRecording();
    blobsRef.current[5 + index] = blob;
    durationsRef.current[5 + index] = duration;

    const nextIndex = index + 1;
    if (nextIndex < 4) {
      setCurrentQIndex(nextIndex);
      await startRecording();
      startCountdown(PART3_DURATION, () => handlePart3QuestionDone(nextIndex));
    } else {
      streamRef.current?.getTracks().forEach(t => t.stop());
      setAppState("wrap");
    }
  }

  async function handleScoring() {
    if (!testData) return;
    setAppState("scoring");

    const fd = new FormData();
    fd.append("mock_test_id", testData.mock_test_id);

    const allQuestions = [
      ...testData.part1_questions,
      testData.part2_question,
      ...testData.part3_questions,
    ];

    blobsRef.current.forEach((blob, i) => {
      fd.append(`audio_${i}`, blob, `recording_${i}.webm`);
      fd.append(`duration_${i}`, String(durationsRef.current[i] ?? 0));
      fd.append(`question_id_${i}`, allQuestions[i]?.id ?? "");
    });

    try {
      const res = await fetch("/api/mock-test/score", { method: "POST", body: fd });
      if (!res.ok) {
        const body = await res.json().catch(() => ({ error: "Unknown" }));
        throw new Error(body.error || `HTTP ${res.status}`);
      }
      const data = await res.json();
      router.push(`/result/${data.attempt_id}`);
    } catch (err) {
      setErrorMsg(err instanceof Error ? err.message : "Chấm bài thất bại");
      setAppState("error");
    }
  }

  // ── Timer display ──────────────────────────────────────────────────────
  const mm = String(Math.floor(secondsLeft / 60)).padStart(2, "0");
  const ss = String(secondsLeft % 60).padStart(2, "0");

  const progressPct: Record<AppState, number> = {
    loading: 0, intro: 5, part1: 25, part2_prep: 45, part2_rec: 65, part3: 85, wrap: 100, scoring: 100, error: 0,
  };

  const partLabels = [
    { label: "Part 1", done: ["part2_prep","part2_rec","part3","wrap","scoring"].includes(appState), cur: appState === "part1" },
    { label: "Part 2", done: ["part3","wrap","scoring"].includes(appState), cur: ["part2_prep","part2_rec"].includes(appState) },
    { label: "Part 3", done: ["wrap","scoring"].includes(appState), cur: appState === "part3" },
  ];

  const totalDurationSec = durationsRef.current.reduce((a, b) => a + (b || 0), 0);
  const totalMin = Math.floor(totalDurationSec / 60);
  const totalSec = totalDurationSec % 60;

  // ── Render ─────────────────────────────────────────────────────────────
  if (appState === "loading") {
    return (
      <div className="flex flex-col items-center justify-center min-h-[60vh] gap-4">
        <div className="w-12 h-12 rounded-full border-4 border-brand-violet border-t-transparent animate-spin" />
        <p className="text-sm text-slate-500">Đang chuẩn bị câu hỏi...</p>
      </div>
    );
  }

  if (appState === "error") {
    return (
      <div className="max-w-md mx-auto mt-16 bg-white border border-rose-200 rounded-2xl p-8 text-center">
        <div className="text-4xl mb-3">⚠️</div>
        <h2 className="text-lg font-bold text-rose-900 mb-2">Có lỗi xảy ra</h2>
        <p className="text-sm text-rose-700 mb-4">{errorMsg}</p>
        <a href="/mock-test" className="inline-block bg-brand-violet text-white px-5 py-2.5 rounded-lg text-sm font-semibold">
          Thử lại
        </a>
      </div>
    );
  }

  return (
    <div>
      {/* Progress strip */}
      <div className="bg-white border-b border-slate-200 px-6 py-3 flex items-center gap-4 mb-6">
        <span className="text-xs font-semibold text-slate-500 shrink-0">Mock Test</span>
        <div className="flex-1 h-1.5 bg-slate-100 rounded-full overflow-hidden">
          <div
            className="h-full bg-gradient-to-r from-brand-violet to-brand-teal rounded-full transition-all duration-500"
            style={{ width: `${progressPct[appState]}%` }}
          />
        </div>
        <div className="flex gap-1.5 shrink-0">
          {partLabels.map((p) => (
            <span key={p.label} className={`text-xs font-bold px-2 py-0.5 rounded-md ${
              p.done ? "bg-emerald-100 text-emerald-700" : p.cur ? "bg-violet-100 text-brand-violet" : "bg-slate-100 text-slate-400"
            }`}>
              {p.done ? `${p.label} ✓` : `${p.label}${p.cur ? " ●" : ""}`}
            </span>
          ))}
        </div>
      </div>

      <div className="max-w-2xl mx-auto px-4">

        {/* ── Intro ─────────────────────────────────────────────────────── */}
        {appState === "intro" && testData && (
          <div className="bg-white rounded-2xl border border-slate-200 p-8 text-center">
            <div className="w-28 h-28 rounded-full mx-auto mb-5 relative"
              style={{ background: "conic-gradient(#7C3AED 0deg 120deg, #14B8A6 120deg 240deg, #F59E0B 240deg 360deg)" }}>
              <div className="absolute inset-3 bg-white rounded-full flex items-center justify-center text-5xl">🎙</div>
            </div>
            <h1 className="text-2xl font-bold text-brand-navy mb-2">Sẵn sàng cho Mock Test full?</h1>
            <p className="text-sm text-slate-500 max-w-md mx-auto mb-6">
              Mô phỏng đúng kỳ thi IELTS Speaking thật. Sau khi xong, AI chấm 4 tiêu chí band tổng hợp.
            </p>
            <div className="grid grid-cols-3 gap-3 mb-6 text-left">
              {[
                { label: "PART 1", color: "text-blue-700", title: "Câu hỏi quen thuộc", desc: `4 câu · ~30s · ${testData.part1_topic.name}` },
                { label: "PART 2", color: "text-amber-700", title: "Cue card long turn", desc: "1 phút chuẩn bị · 2 phút nói" },
                { label: "PART 3", color: "text-violet-700", title: "Câu hỏi sâu", desc: "4 câu · ~45s · liên quan Part 2" },
              ].map((card) => (
                <div key={card.label} className="bg-slate-50 border border-slate-200 rounded-xl p-3">
                  <div className={`text-xs font-bold uppercase tracking-wide mb-1 ${card.color}`}>{card.label}</div>
                  <div className="text-sm font-bold text-brand-navy mb-0.5">{card.title}</div>
                  <div className="text-xs text-slate-500">{card.desc}</div>
                </div>
              ))}
            </div>
            <button
              onClick={handleStart}
              className="bg-gradient-to-r from-brand-violet to-brand-teal text-white px-8 py-4 rounded-xl text-base font-bold shadow-lg hover:opacity-90 transition"
            >
              ▶ Bắt đầu Mock Test
            </button>
            <div className="mt-4 bg-amber-50 border border-amber-200 rounded-xl p-3 text-xs text-amber-800 text-left">
              ⚠️ <b>Lưu ý:</b> Một khi bắt đầu, bạn không thể tạm dừng. Hãy đảm bảo bạn ở nơi yên tĩnh và mic hoạt động ổn định.
            </div>
          </div>
        )}

        {/* ── Part 1 ────────────────────────────────────────────────────── */}
        {appState === "part1" && testData && (
          <div className="bg-white rounded-2xl border border-slate-200 p-8">
            <div className="flex items-center gap-2 mb-3">
              <span className="bg-violet-100 text-brand-violet text-xs font-bold px-3 py-1 rounded-full">PART 1</span>
              <span className="text-xs text-slate-500 font-semibold">Câu {currentQIndex + 1}/4</span>
            </div>
            <span className="inline-block bg-blue-100 text-blue-700 text-xs font-bold px-2 py-0.5 rounded mb-3">
              🏠 {testData.part1_topic.name}
            </span>
            <h2 className="text-xl font-bold text-brand-navy mb-6 leading-snug">
              {testData.part1_questions[currentQIndex]?.text}
            </h2>
            <div className="flex flex-col items-center py-4">
              <button
                className={`w-28 h-28 rounded-full text-white text-5xl border-0 transition-all ${
                  isRecording
                    ? "bg-gradient-to-br from-rose-500 to-red-600 shadow-2xl animate-pulse"
                    : "bg-gradient-to-br from-brand-violet to-indigo-500 shadow-2xl"
                }`}
                onClick={() => { if (isRecording) handlePart1QuestionDone(currentQIndex); }}
                aria-label={isRecording ? "Dừng ghi âm" : "Đang chuẩn bị"}
              >
                🎤
              </button>
              <div className={`text-5xl font-bold font-mono mt-4 tabular-nums ${isRecording ? "text-rose-500" : "text-brand-navy"}`}>
                {mm}:{ss}
              </div>
            </div>
            <div className="flex items-center justify-between mt-4 pt-4 border-t border-slate-100 text-xs text-slate-500">
              <span>{isRecording ? "Ghi âm tự dừng khi hết giờ" : "Đang khởi động..."}</span>
              {isRecording && (
                <button
                  onClick={() => handlePart1QuestionDone(currentQIndex)}
                  className="bg-brand-navy text-white px-4 py-2 rounded-lg font-semibold text-xs"
                >
                  Câu tiếp →
                </button>
              )}
            </div>
          </div>
        )}

        {/* ── Part 2 Prep ───────────────────────────────────────────────── */}
        {appState === "part2_prep" && testData && (
          <div className="bg-white rounded-2xl border border-slate-200 p-8">
            <div className="flex items-center gap-2 mb-4">
              <span className="bg-amber-100 text-amber-700 text-xs font-bold px-3 py-1 rounded-full">PART 2</span>
              <span className="text-xs text-slate-500 font-semibold">1 phút để chuẩn bị</span>
            </div>
            <div className="bg-gradient-to-br from-amber-50 to-yellow-100 border border-amber-200 rounded-2xl p-6 mb-4">
              <div className="text-xs font-bold uppercase tracking-wide text-amber-800 mb-1">Topic</div>
              <h3 className="text-xl font-bold text-amber-900 mb-3 leading-snug">
                {testData.part2_question.text}
              </h3>
              <div className="text-xs font-bold text-amber-800 mb-2">You should say:</div>
              <ul className="space-y-1">
                {(testData.part2_question.cue_card_bullets ?? []).map((b, i) => (
                  <li key={i} className="flex gap-2 text-sm text-amber-900">
                    <span className="text-amber-600 font-bold">▸</span> {b}
                  </li>
                ))}
              </ul>
            </div>
            <div className="bg-slate-50 border border-dashed border-indigo-200 rounded-xl p-4 text-center mb-3">
              <div className="text-xs text-slate-500 mb-1">⏱ Còn lại để ghi chú nháp</div>
              <div className="text-4xl font-bold font-mono text-brand-violet">{mm}:{ss}</div>
              <textarea
                className="mt-3 w-full min-h-20 border border-slate-200 bg-white rounded-lg p-2 text-sm text-brand-navy resize-none focus:outline-none focus:ring-2 focus:ring-indigo-200"
                placeholder="Note nhanh: ý chính, từ vựng hay..."
                value={prepNotes}
                onChange={(e) => setPrepNotes(e.target.value)}
              />
            </div>
            <button
              onClick={handleStartPart2Rec}
              className="text-xs border border-slate-200 text-slate-500 px-4 py-2 rounded-lg font-semibold hover:bg-slate-50"
            >
              ⏭ Bỏ qua → bắt đầu nói ngay
            </button>
          </div>
        )}

        {/* ── Part 2 Recording ──────────────────────────────────────────── */}
        {appState === "part2_rec" && testData && (
          <div className="bg-white rounded-2xl border border-slate-200 p-8">
            <div className="flex items-center gap-2 mb-3">
              <span className="bg-amber-100 text-amber-700 text-xs font-bold px-3 py-1 rounded-full">PART 2</span>
              <span className="text-xs text-slate-500 font-semibold">Long turn · 2 phút</span>
            </div>
            <h2 className="text-xl font-bold text-brand-navy mb-2 leading-snug">{testData.part2_question.text}</h2>
            <span className="inline-block bg-amber-100 text-amber-800 text-xs font-bold px-2 py-0.5 rounded mb-4">
              Cue card đã hiện · nói liên tục
            </span>
            <div className="flex flex-col items-center py-4">
              <button
                className="w-28 h-28 rounded-full text-white text-5xl border-0 bg-gradient-to-br from-rose-500 to-red-600 shadow-2xl animate-pulse"
                onClick={handlePart2RecDone}
                aria-label="Dừng ghi âm"
              >
                🎤
              </button>
              <div className="text-5xl font-bold font-mono mt-4 tabular-nums text-rose-500">{mm}:{ss}</div>
            </div>
            {prepNotes && (
              <div className="bg-amber-50 border border-dashed border-amber-300 rounded-xl p-3 text-xs text-amber-800 mt-2">
                📝 <b>Note nháp:</b> {prepNotes}
              </div>
            )}
            <div className="flex justify-end mt-4 pt-4 border-t border-slate-100">
              <button onClick={handlePart2RecDone} className="bg-brand-navy text-white px-4 py-2 rounded-lg font-semibold text-xs">
                Sang Part 3 →
              </button>
            </div>
          </div>
        )}

        {/* ── Part 3 ────────────────────────────────────────────────────── */}
        {appState === "part3" && testData && (
          <div className="bg-white rounded-2xl border border-slate-200 p-8">
            <div className="flex items-center gap-2 mb-3">
              <span className="bg-pink-100 text-pink-700 text-xs font-bold px-3 py-1 rounded-full">PART 3</span>
              <span className="text-xs text-slate-500 font-semibold">Câu {currentQIndex + 1}/4</span>
            </div>
            <span className="inline-block bg-pink-50 text-pink-700 text-xs font-bold px-2 py-0.5 rounded mb-3">
              📚 Câu hỏi sâu
            </span>
            <h2 className="text-xl font-bold text-brand-navy mb-6 leading-snug">
              {testData.part3_questions[currentQIndex]?.text}
            </h2>
            <div className="flex flex-col items-center py-4">
              <button
                className={`w-28 h-28 rounded-full text-white text-5xl border-0 transition-all ${
                  isRecording
                    ? "bg-gradient-to-br from-rose-500 to-red-600 shadow-2xl animate-pulse"
                    : "bg-gradient-to-br from-brand-violet to-indigo-500 shadow-2xl"
                }`}
                onClick={() => { if (isRecording) handlePart3QuestionDone(currentQIndex); }}
                aria-label={isRecording ? "Dừng ghi âm" : "Đang khởi động"}
              >
                🎤
              </button>
              <div className={`text-5xl font-bold font-mono mt-4 tabular-nums ${isRecording ? "text-rose-500" : "text-brand-navy"}`}>
                {mm}:{ss}
              </div>
            </div>
            <div className="flex items-center justify-between mt-4 pt-4 border-t border-slate-100 text-xs text-slate-500">
              <span>{isRecording ? "Ghi âm tự dừng khi hết giờ" : "Đang khởi động..."}</span>
              {isRecording && (
                <button
                  onClick={() => handlePart3QuestionDone(currentQIndex)}
                  className="bg-brand-navy text-white px-4 py-2 rounded-lg font-semibold text-xs"
                >
                  {currentQIndex < 3 ? "Câu tiếp →" : "Hoàn tất →"}
                </button>
              )}
            </div>
          </div>
        )}

        {/* ── Wrap ──────────────────────────────────────────────────────── */}
        {appState === "wrap" && (
          <div className="bg-white rounded-2xl border border-slate-200 p-8 text-center">
            <div className="w-24 h-24 rounded-full bg-gradient-to-br from-brand-teal to-emerald-500 text-white text-5xl flex items-center justify-center mx-auto mb-5 shadow-2xl">
              ✓
            </div>
            <h1 className="text-2xl font-bold text-brand-navy mb-2">Hoàn thành Mock Test!</h1>
            <p className="text-sm text-slate-500 mb-5">
              Đã ghi <b>{totalMin}:{String(totalSec).padStart(2,"0")}</b> audio. Nhấn nút dưới để AI chấm bài.
            </p>
            <div className="bg-slate-50 border border-slate-200 rounded-xl p-4 text-left mb-5">
              <table className="w-full text-sm border-collapse">
                <thead>
                  <tr className="text-xs text-slate-500 uppercase">
                    <th className="text-left pb-2 font-semibold">Phần</th>
                    <th className="text-left pb-2 font-semibold">Câu hỏi</th>
                    <th className="text-left pb-2 font-semibold">Thời gian</th>
                  </tr>
                </thead>
                <tbody>
                  <tr className="border-t border-slate-200">
                    <td className="py-2.5 font-medium">Part 1</td>
                    <td className="py-2.5">4/4 đã trả lời</td>
                    <td className="py-2.5 font-bold">{durationsRef.current.slice(0,4).reduce((a,b)=>a+(b||0),0)}s</td>
                  </tr>
                  <tr className="border-t border-slate-200">
                    <td className="py-2.5 font-medium">Part 2</td>
                    <td className="py-2.5">1 cue card long turn</td>
                    <td className="py-2.5 font-bold">{durationsRef.current[4] ?? 0}s</td>
                  </tr>
                  <tr className="border-t border-slate-200">
                    <td className="py-2.5 font-medium">Part 3</td>
                    <td className="py-2.5">4/4 đã trả lời</td>
                    <td className="py-2.5 font-bold">{durationsRef.current.slice(5,9).reduce((a,b)=>a+(b||0),0)}s</td>
                  </tr>
                  <tr className="border-t border-slate-200">
                    <td colSpan={2} className="py-2.5 font-bold">Tổng cộng</td>
                    <td className="py-2.5 font-bold text-brand-violet">{totalMin}:{String(totalSec).padStart(2,"0")}</td>
                  </tr>
                </tbody>
              </table>
            </div>
            <button
              onClick={handleScoring}
              className="bg-gradient-to-r from-brand-violet to-brand-teal text-white px-8 py-4 rounded-xl text-base font-bold shadow-lg hover:opacity-90 transition"
            >
              📊 Xem kết quả &amp; chấm bài
            </button>
          </div>
        )}

        {/* ── Scoring ───────────────────────────────────────────────────── */}
        {appState === "scoring" && (
          <div className="bg-white rounded-2xl border border-slate-200 p-12 text-center">
            <div className="w-16 h-16 mx-auto mb-5 rounded-full border-4 border-brand-violet border-t-brand-teal animate-spin" />
            <h2 className="text-xl font-bold text-brand-navy mb-2">AI đang chấm Mock Test...</h2>
            <p className="text-sm text-slate-500">Đang xử lý 9 câu trả lời. Quá trình mất 20–40 giây. Đừng đóng tab.</p>
          </div>
        )}

      </div>
    </div>
  );
}
```

- [ ] **Step 2: Commit**

```bash
cd ~/Documents/speaklab
git add src/app/mock-test/mock-test-client.tsx
git commit -m "feat(mock-test): MockTestClient 6-state component (Intro/P1/P2Prep/P2Rec/P3/Wrap/Scoring)"
```

---

### Task 4: /api/mock-test/score endpoint

**Files:**
- Create: `~/Documents/speaklab/src/app/api/mock-test/score/route.ts`

- [ ] **Step 1: Create endpoint**

Create `~/Documents/speaklab/src/app/api/mock-test/score/route.ts`:

```typescript
import { NextRequest, NextResponse } from "next/server";
import { createClient } from "@/lib/supabase/server";
import { createClient as createServiceClient } from "@supabase/supabase-js";
import { getOpenAI } from "@/lib/openai";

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
    const mockTestId = formData.get("mock_test_id") as string | null;
    if (!mockTestId) {
      return NextResponse.json({ error: "Missing mock_test_id" }, { status: 400 });
    }

    const userClient = await createClient();
    const { data: { user } } = await userClient.auth.getUser();
    if (!user) return NextResponse.json({ error: "Unauthorized" }, { status: 401 });

    const supabase = getAdminSupabase();

    // Verify mock_test belongs to user
    const { data: mockTest } = await supabase
      .from("mock_tests")
      .select("id, user_id")
      .eq("id", mockTestId)
      .eq("user_id", user.id)
      .maybeSingle();

    if (!mockTest) {
      return NextResponse.json({ error: "Mock test not found" }, { status: 404 });
    }

    const openai = getOpenAI();
    const transcripts: string[] = [];
    const questionTexts: string[] = [];

    for (let i = 0; i < 9; i++) {
      const audioFile = formData.get(`audio_${i}`) as File | null;
      const questionId = formData.get(`question_id_${i}`) as string | null;
      const durationSec = parseInt(formData.get(`duration_${i}`) as string || "0", 10);

      if (!audioFile) {
        transcripts.push("[không có ghi âm]");
        questionTexts.push("");
        continue;
      }

      const audioBuffer = Buffer.from(await audioFile.arrayBuffer());
      const audioPath = `${user.id}/mock_${mockTestId}_${i}.webm`;

      await supabase.storage
        .from("audio")
        .upload(audioPath, audioBuffer, { contentType: "audio/webm", upsert: true });

      await supabase.from("attempts").insert({
        user_id: user.id,
        question_id: questionId || null,
        mode: "mock_test",
        audio_url: audioPath,
        duration_sec: durationSec,
        is_part_of_mock_test: mockTestId,
      });

      const fileForWhisper = new File([audioBuffer], `recording_${i}.webm`, { type: "audio/webm" });
      let transcript = "[không nghe được]";
      try {
        const result = await openai.audio.transcriptions.create({
          file: fileForWhisper,
          model: "whisper-1",
          language: "en",
        });
        transcript = result.text;
      } catch (e) {
        console.warn(`Whisper failed for audio_${i}:`, e);
      }
      transcripts.push(transcript);

      if (questionId) {
        const { data: q } = await supabase.from("questions").select("text").eq("id", questionId).maybeSingle();
        questionTexts.push(q?.text ?? "");
      } else {
        questionTexts.push("");
      }
    }

    // Build combined context for gpt-4o
    const part1Lines = transcripts.slice(0, 4)
      .map((t, i) => `Part 1 Q${i+1}: "${questionTexts[i]}"\nAnswer: "${t}"`)
      .join("\n\n");
    const part2Line = `Part 2 Cue card: "${questionTexts[4]}"\nAnswer: "${transcripts[4]}"`;
    const part3Lines = transcripts.slice(5, 9)
      .map((t, i) => `Part 3 Q${i+1}: "${questionTexts[5+i]}"\nAnswer: "${t}"`)
      .join("\n\n");

    const combinedContext = `=== PART 1 ===\n${part1Lines}\n\n=== PART 2 ===\n${part2Line}\n\n=== PART 3 ===\n${part3Lines}`;

    const completion = await openai.chat.completions.create({
      model: "gpt-4o",
      response_format: { type: "json_object" },
      messages: [
        {
          role: "system",
          content: `You are an IELTS Speaking examiner scoring a Vietnamese student's full Mock Test (Part 1 + 2 + 3). Score the OVERALL performance across all 3 parts. Return JSON ONLY:

{
  "band_fluency": <0.5-step 4.0-9.0>,
  "band_lexical": <number>,
  "band_grammar": <number>,
  "band_pronunciation": <number>,
  "band_overall": <average rounded to nearest 0.5>,
  "errors_grammar": [{"phrase": "<worst grammar error from any part>", "fix": "<corrected>", "why": "<Vietnamese explanation>"}],
  "errors_lexical": [{"phrase": "<basic word/phrase>", "suggest": "<better alternative>", "why": "<Vietnamese reason>"}],
  "errors_pronunciation": [{"word": "<word>", "ipa": "<IPA>", "advice": "<Vietnamese advice>"}],
  "filler_words_count": <total filler count across all 9 answers>,
  "comparison_band7": {"upgrades": ["<Vietnamese suggestion 1>", "<Vietnamese suggestion 2>", "<suggestion 3>"]}
}

Focus on OVERALL test performance. Max 5 grammar errors, max 4 pronunciation issues.`,
        },
        { role: "user", content: combinedContext },
      ],
      temperature: 0.3,
    });

    const rawResponse = completion.choices[0]?.message?.content;
    if (!rawResponse) {
      return NextResponse.json({ error: "Scoring failed (empty response)" }, { status: 502 });
    }

    let grading: GradingResponse;
    try {
      grading = JSON.parse(rawResponse);
    } catch {
      return NextResponse.json({ error: "Scoring parse failed" }, { status: 502 });
    }

    const totalDuration = Array.from({ length: 9 }, (_, i) =>
      parseInt(formData.get(`duration_${i}`) as string || "0", 10)
    ).reduce((a, b) => a + b, 0);

    // Create summary attempt row (mode='mock_test', no question_id)
    const { data: summaryAttempt } = await supabase
      .from("attempts")
      .insert({
        user_id: user.id,
        question_id: null,
        mode: "mock_test",
        duration_sec: totalDuration,
        is_part_of_mock_test: mockTestId,
      })
      .select("id")
      .single();

    if (!summaryAttempt) {
      return NextResponse.json({ error: "Failed to create summary attempt" }, { status: 500 });
    }

    const combinedTranscript = [
      "=== PART 1 ===",
      ...transcripts.slice(0, 4).map((t, i) => `Q${i+1}: ${t}`),
      "\n=== PART 2 ===",
      transcripts[4],
      "\n=== PART 3 ===",
      ...transcripts.slice(5, 9).map((t, i) => `Q${i+1}: ${t}`),
    ].join("\n");

    const wordCount = combinedTranscript.split(/\s+/).filter(Boolean).length;
    const aiCostUsd = (9 * 0.003) + 0.12;

    await supabase.from("scoring_results").insert({
      attempt_id: summaryAttempt.id,
      transcript: combinedTranscript,
      word_count: wordCount,
      speaking_rate_wpm: totalDuration > 0 ? Math.round((wordCount / totalDuration) * 60) : null,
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

    await supabase
      .from("mock_tests")
      .update({
        status: "completed",
        band_overall: grading.band_overall,
        total_duration_sec: totalDuration,
        completed_at: new Date().toISOString(),
      })
      .eq("id", mockTestId);

    return NextResponse.json({ ok: true, attempt_id: summaryAttempt.id });
  } catch (err) {
    console.error("mock-test/score error:", err);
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
git add src/app/api/mock-test/score/route.ts
git commit -m "feat(api): POST /api/mock-test/score (9-audio Whisper + 1 gpt-4o aggregate scoring)"
```

---

### Task 5: /mock-test page + result banner + dashboard + E2E + spec done

**Files:**
- Create: `~/Documents/speaklab/src/app/mock-test/page.tsx`
- Modify: `~/Documents/speaklab/src/app/result/[attemptId]/page.tsx`
- Modify: `~/Documents/speaklab/src/app/home/page.tsx`
- Modify: `~/Documents/speaklab/src/lib/supabase/middleware.ts`
- Create: `~/Documents/speaklab/e2e/mock-test-smoke.spec.ts`

- [ ] **Step 1: Create /mock-test page**

Create `~/Documents/speaklab/src/app/mock-test/page.tsx`:

```tsx
import { createClient } from "@/lib/supabase/server";
import { redirect } from "next/navigation";
import Link from "next/link";
import MockTestClient from "./mock-test-client";

export default async function MockTestPage() {
  const supabase = await createClient();
  const { data: { user } } = await supabase.auth.getUser();
  if (!user) redirect("/signin");

  return (
    <main className="min-h-screen bg-slate-50 pb-12">
      <header className="bg-brand-navy text-white px-6 py-3 flex items-center gap-4">
        <Link href="/home" className="flex items-center gap-2">
          <span className="w-7 h-7 rounded-lg bg-gradient-to-br from-brand-violet to-brand-teal flex items-center justify-center overflow-hidden">
            <img
              src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png"
              alt="SpeakLab"
              className="w-5 h-5 object-contain"
            />
          </span>
          <span className="text-base font-bold">SpeakLab</span>
        </Link>
        <div className="flex gap-1 bg-white/10 rounded-full p-1 text-xs">
          <Link href="/home" className="px-3 py-1 rounded-full text-indigo-200 hover:text-white">Trang chủ</Link>
          <Link href="/practice" className="px-3 py-1 rounded-full text-indigo-200 hover:text-white">Luyện tập</Link>
          <span className="px-3 py-1 rounded-full bg-white text-brand-navy font-semibold">Mock Test</span>
        </div>
      </header>
      <MockTestClient />
    </main>
  );
}
```

- [ ] **Step 2: Protect /mock-test in middleware**

Edit `~/Documents/speaklab/src/lib/supabase/middleware.ts`. Find:
```typescript
const isProtected =
  path.startsWith("/onboarding") ||
  path.startsWith("/home") ||
  path.startsWith("/practice") ||
  path.startsWith("/result");
```

Replace with:
```typescript
const isProtected =
  path.startsWith("/onboarding") ||
  path.startsWith("/home") ||
  path.startsWith("/practice") ||
  path.startsWith("/result") ||
  path.startsWith("/mock-test");
```

- [ ] **Step 3: Add Mock Test banner to result page**

Edit `~/Documents/speaklab/src/app/result/[attemptId]/page.tsx`.

First, extend the select query — find:
```typescript
    .select("id, question_id, custom_question_text, mode, duration_sec, created_at, questions(text, text_vi, topics(name, slug, part_id))")
```
Replace with:
```typescript
    .select("id, question_id, custom_question_text, mode, duration_sec, is_part_of_mock_test, created_at, questions(text, text_vi, topics(name, slug, part_id))")
```

Then, right after `if (!attempt) notFound();`, add:
```typescript
  const isMockTest = attempt.mode === "mock_test";
```

In the JSX, find the opening `<div className="max-w-4xl mx-auto">` and add a mock test banner as the first child:
```tsx
        {isMockTest && (
          <div className="bg-indigo-950 text-indigo-200 rounded-xl px-5 py-3 mb-4 flex items-center gap-3 text-sm">
            <span className="text-2xl">🏆</span>
            <div>
              <span className="font-bold text-white">Mock Test Full</span>
              <span className="ml-2 text-indigo-300 text-xs">· Band tổng hợp 3 phần (Part 1 + 2 + 3)</span>
            </div>
            <Link href="/mock-test" className="ml-auto text-xs text-indigo-300 hover:text-white font-semibold">
              Làm lại →
            </Link>
          </div>
        )}
```

- [ ] **Step 4: Add "Mock Test Full" button to dashboard**

Edit `~/Documents/speaklab/src/app/home/page.tsx`. Find the existing `href="/practice"` CTA button. After it (or alongside it), add:

```tsx
            <Link
              href="/mock-test"
              className="inline-flex items-center gap-2 bg-gradient-to-r from-brand-violet to-brand-teal text-white px-5 py-2.5 rounded-xl text-sm font-bold shadow-lg hover:opacity-90 transition"
            >
              🏆 Mock Test Full
            </Link>
```

- [ ] **Step 5: Build + restart + verify protection**

```bash
cd ~/Documents/speaklab
pnpm build 2>&1 | tail -10
pm2 restart speaklab --update-env
sleep 4
curl -s -o /dev/null -w "/mock-test unauth: %{http_code}\n" https://speaklab.vn/mock-test
curl -s -o /dev/null -w "/api/mock-test/questions unauth: %{http_code}\n" https://speaklab.vn/api/mock-test/questions
```

Expected: 307, 401.

- [ ] **Step 6: Write E2E smoke test**

Create `~/Documents/speaklab/e2e/mock-test-smoke.spec.ts`:

```typescript
import { test, expect } from "@playwright/test";

test("Mock Test intro loads with 3 part cards", async ({ page }) => {
  test.setTimeout(90_000);
  const email = `mt-${Date.now()}@speaklab.test`;
  const password = "TestPass123!";

  await page.goto("https://speaklab.vn/signup");
  await page.getByLabel("Tên của bạn").fill("MT Smoke");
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

  await page.getByRole("link", { name: /Mock Test Full/ }).first().click();
  await expect(page).toHaveURL(/\/mock-test/, { timeout: 10000 });

  // Wait for question fetch + intro render
  await expect(page.getByText(/Sẵn sàng cho Mock Test full/)).toBeVisible({ timeout: 20000 });
  await expect(page.getByText(/PART 1/)).toBeVisible();
  await expect(page.getByText(/PART 2/)).toBeVisible();
  await expect(page.getByText(/PART 3/)).toBeVisible();
  await expect(page.getByText(/Cue card long turn/)).toBeVisible();
  await expect(page.getByRole("button", { name: /Bắt đầu Mock Test/ })).toBeVisible();
});
```

- [ ] **Step 7: Run all E2E tests**

```bash
cd ~/Documents/speaklab
pnpm e2e 2>&1 | tail -20
```

Expected: 6 passed (5 existing + 1 new).

- [ ] **Step 8: Cleanup test users**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "delete from auth.users where email like 'mt-%@speaklab.test' or email like 'tm-%@speaklab.test';"
```

- [ ] **Step 9: Push + mark Phase 4 done in spec**

```bash
cd ~/Documents/speaklab
git add src/app/mock-test/ src/app/result/ src/app/home/page.tsx src/lib/supabase/middleware.ts e2e/mock-test-smoke.spec.ts
git commit -m "feat(mock-test)+test(e2e): /mock-test page + result banner + dashboard link + E2E smoke"
git push
git log --oneline | head -10
```

Edit `/Users/server/Downloads/Speaklab.vn/docs/superpowers/specs/2026-04-29-speaklab-design.md`. Find:
```
5. **Phase 4 — Mock Test Full** (5–7 ngày): mock_tests state machine, cue card flow, aggregate scoring.
```

Replace with:
```
5. **Phase 4 — Mock Test Full** ✅ **DONE 2026-05-09** — mock_tests table (state machine), Part 2/3 seed (3 cue cards + 5 deep questions), /api/mock-test/questions (random selection + mock_tests row), MockTestClient 6-state UI (Intro/P1/P2Prep/P2Rec/P3/Wrap/Scoring), /api/mock-test/score (9 Whisper + 1 gpt-4o aggregate), /mock-test page, result banner for mock test mode, dashboard quick-action. 6/6 E2E passing.
```

- [ ] **Step 10: Final summary**

```bash
echo "════════════════════════════════"
echo "🎉 PHASE 4 COMPLETE"
echo "════════════════════════════════"
echo "Mock Test: https://speaklab.vn/mock-test"
echo "Total commits: $(git -C ~/Documents/speaklab log --oneline | wc -l | tr -d ' ')"
git -C ~/Documents/speaklab log --oneline | head -8
```

---

## Phase 4 Done — what's next

**Next: Phase 5** — Free plan paywall + monthly content pipeline (`daily_usage` table, middleware plan-check, admin question upload UI).

## Out of scope for Phase 4

- Part 3 "related to Part 2 topic" dynamic matching (using fixed seeded Part 3 topic instead)
- Per-question breakdown in result (single aggregate result only)
- Real-time SSE progress during scoring (spinner only)
- Abandoned mock test recovery on tab close (beacon API — defer)
- Audio concatenation into 1 file (9 separate uploads)
- Safari/iOS webm fallback (Phase 5+)
