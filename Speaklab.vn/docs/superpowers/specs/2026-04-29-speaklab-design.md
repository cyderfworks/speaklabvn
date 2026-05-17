# SpeakLab.vn — Design Spec

**Version:** 1.0
**Date:** 2026-04-29
**Status:** Approved for implementation planning
**Author:** Tùng Anh (PM/Founder) + Claude (engineering brainstorm)
**Mockups:** `~/Downloads/Speaklab.vn/mockups/01..08-*.html` (8 màn hình)
**Decisions log:** `~/Downloads/Speaklab.vn/README.md`

---

## 1. Vision & Scope

### 1.1 One-liner
SpeakLab.vn là web app luyện IELTS Speaking cho người Việt với AI giáo viên ảo: đề mới hàng tháng, sample Band 6/7/8 + vocab phân tích, ghi âm chấm 4 tiêu chí band IELTS, mô phỏng Mock Test full format.

### 1.2 Target users
- **Primary:** Người Việt Nam đang luyện IELTS Speaking, đã quen format thi (Band 5–7), chuẩn bị thi trong 1–6 tháng.
- **Secondary:** Học viên trung tâm IELTS muốn luyện thêm ở nhà.
- **Out of scope MVP:** Người luyện giao tiếp thuần (sẽ có module riêng phase 2).

### 1.3 USP
1. **Đề mới hàng tháng** (forecast theo kỳ thi) — không cần chọn quý.
2. **Sample Band 6/7/8** cho cùng câu hỏi — học viên thấy rõ sự khác biệt level.
3. **AI chấm 4 tiêu chí band IELTS** + pronunciation feedback từng từ + so sánh với Sample Band 7.
4. **Mock Test full format** mô phỏng đúng kỳ thi (cue card Part 2 + 1ph prep + 2ph nói).

### 1.4 MVP scope
- IELTS Speaking only.
- Kiến trúc mở để thêm module "Giao tiếp" phase 2 (không build phase 1).
- Không phải iOS/Android app — web responsive.

---

## 2. Architecture

### 2.1 Stack
| Layer | Choice | Reason |
|---|---|---|
| Frontend + Backend | Next.js 15 (App Router) full-stack | 1 codebase, SSR/RSC tốt cho SEO landing |
| UI lib | Tailwind CSS + shadcn/ui | Mockup đã dùng utility-style, dễ migrate |
| DB / Auth / Storage | Supabase self-hosted | Đã có instance trên Mac mini M4, share với project khác |
| Hosting | Mac mini M4 + PM2 | 24/7, không phụ thuộc Vercel cost |
| Tunnel | Cloudflared → `speaklab.vn` | Đã quen vận hành |
| AI | OpenAI API only | Đồng nhất 1 provider, đủ tốt cho MVP |
| TTS | OpenAI `tts-1-hd` | Giọng tự nhiên cho sample answer + shadowing |
| STT | OpenAI `whisper-1` | Transcribe audio user trả lời |
| LLM scoring | OpenAI `gpt-4o` (chấm bài, sample, mind map) | Cost-perf tốt hơn `gpt-4o-mini` cho task chấm |
| Pronunciation | OpenAI `gpt-4o-audio-preview` | Nghe audio trực tiếp → feedback chính xác hơn LLM đọc transcript |

### 2.2 Deployment topology
```
[User browser]
     ↓ HTTPS
[Cloudflare DNS] → [Cloudflared tunnel]
     ↓
[Mac mini M4 home server]
  ├── Next.js (PM2, port 3000)
  ├── Supabase self-hosted (Postgres + Auth + Storage)
  └── pg_dump cron daily → SSD external
     ↓ outbound
[OpenAI API] (whisper / gpt-4o / gpt-4o-audio / tts-1-hd)
```

### 2.3 Data flow — Mode Thi thử (1 câu)
```
1. User click 🎙 → Browser MediaRecorder API ghi audio (webm/opus)
2. Stop → upload blob → Next.js API /api/practice/score
3. API:
   a. Save audio blob → Supabase Storage (path: audio/{user_id}/{session_id}.webm)
   b. Whisper STT → transcript
   c. Cache check: hash(question_id, transcript) → nếu hit, return cached scoring
   d. Parallel:
      - GPT-4o: phân tích Grammar + Lexical + so với Sample B7
      - GPT-4o-audio: pronunciation feedback từ audio file
   e. Aggregate → band 4 tiêu chí + tổng
   f. Lưu vào table `attempts` + `scoring_results`
4. Return JSON → Next.js render Result page (file 08)
```

---

## 3. Data Model

### 3.1 Tables
```sql
-- Users (Supabase auth.users wrapper)
profiles:
  id (uuid, FK auth.users)
  full_name, avatar_url
  current_band_estimate (decimal 3.1)  -- 4.0–9.0
  target_band (decimal 3.1)
  exam_date (date, nullable)
  daily_minutes (int)                   -- 15/30/60/90
  preferred_topics (text[])             -- ['hometown','music',...]
  trial_started_at (timestamptz)
  trial_ends_at (timestamptz)
  plan ('trial' | 'free' | 'paid')
  created_at, updated_at

-- Question bank
parts:
  id (1, 2, 3 — fixed)
  name, description

topics:
  id (uuid)
  part_id (FK parts)
  name (e.g., "Hometown")
  slug (e.g., "hometown")
  icon_emoji
  tags (text[])                         -- ['forecast','top-hot']
  month_added (date)                    -- "2026-04-01" — for "MỚI" badge
  archived (boolean default false)

questions:
  id (uuid)
  topic_id (FK topics)
  text (en)
  text_vi (translation)
  difficulty ('basic' | 'standard' | 'hard')
  month_added (date)
  archived (boolean)
  created_at

-- Cached AI content (key feature: avoid re-paying for same question)
ai_samples:
  id (uuid)
  question_id (FK questions)
  band (6 | 7 | 8)
  text (sample answer)
  text_vi (translation)
  vocab_highlights (jsonb)              -- [{word, type:'vocab|col|id', ipa, vi, ex}]
  structure_analysis (text)
  mind_map (jsonb)                      -- [{branch_name, content}]
  followup_questions (text[])
  tts_audio_url (Supabase Storage)
  created_at
  -- UNIQUE (question_id, band)

-- User attempts
attempts:
  id (uuid)
  user_id (FK profiles)
  question_id (FK questions, nullable -- null khi câu tự thêm)
  custom_question_text (nullable)       -- nếu là câu tự thêm
  mode ('learn' | 'test')
  audio_url (Supabase Storage)
  duration_sec (int)
  is_part_of_mock_test (uuid, FK mock_tests, nullable)
  created_at

scoring_results:
  id (uuid)
  attempt_id (FK attempts UNIQUE)
  transcript (text)
  word_count (int)
  speaking_rate_wpm (int)
  band_fluency (decimal 3.1)
  band_lexical (decimal 3.1)
  band_grammar (decimal 3.1)
  band_pronunciation (decimal 3.1)
  band_overall (decimal 3.1)
  errors_grammar (jsonb)                -- [{phrase, fix, why}]
  errors_lexical (jsonb)                -- [{phrase, suggest, why}]
  errors_pronunciation (jsonb)          -- [{word, ipa, your_attempt, advice, ai_audio_url}]
  filler_words_count (int)
  comparison_band7 (jsonb)              -- {your_para, b7_para, upgrades:[...]}
  ai_cost_usd (decimal 8.4)             -- track cost per attempt
  created_at

mock_tests:
  id (uuid)
  user_id (FK profiles)
  topic_part1 (FK topics)
  cue_card_question_id (FK questions, part 2)
  status ('in_progress' | 'completed' | 'abandoned')
  total_audio_url, total_duration_sec
  band_overall (computed sau khi xong)
  started_at, completed_at

-- Câu tự thêm (My Questions)
custom_questions:
  id (uuid)
  user_id (FK profiles)
  text (en)
  created_at

-- Daily usage tracking (free plan limit)
daily_usage:
  user_id (FK profiles)
  date (date)
  attempts_count (int)
  PRIMARY KEY (user_id, date)
```

### 3.2 Indexes
- `questions(topic_id, archived)` — filter by topic + skip archived
- `topics(part_id, month_added DESC)` — newest first per Part
- `ai_samples(question_id, band)` — UNIQUE composite, primary lookup for cache
- `attempts(user_id, created_at DESC)` — user's history
- `daily_usage` — composite PK already covers lookup

### 3.3 Row Level Security (Supabase)
- `profiles` — user can read/update own row
- `attempts`, `scoring_results`, `mock_tests`, `custom_questions`, `daily_usage` — user sees own only
- `questions`, `topics`, `parts`, `ai_samples` — public read; only admin can write

---

## 4. AI Integration Plan

### 4.1 Pipeline endpoints
| Endpoint | Method | What it does | Models |
|---|---|---|---|
| `/api/ai/sample` | POST | Sinh sample Band 6/7/8 + vocab + mind map cho 1 câu hỏi | `gpt-4o` |
| `/api/ai/tts` | POST | Sinh audio đọc sample (cache aggressively) | `tts-1-hd` |
| `/api/practice/score` | POST | Toàn bộ pipeline chấm: Whisper → GPT-4o + GPT-4o-audio → aggregate | All 3 |
| `/api/mock-test/score` | POST | Chấm full Mock Test (3 part) | All 3 |
| `/api/ai/followup` | POST | Sinh follow-up examiner cho câu hỏi | `gpt-4o-mini` |

### 4.2 Caching strategy (CRITICAL for cost)
- **Sample answers (Band 6/7/8)**: cache **PERMANENT** trong `ai_samples` table — 1 câu hỏi sinh 1 lần, dùng cho mọi user.
- **TTS audio**: cache **PERMANENT** — store Supabase Storage, dùng URL.
- **Scoring results**: KHÔNG cache theo user (mỗi attempt unique vì audio + transcript khác nhau). Tuy nhiên phần "comparison_band7" trong scoring CÓ thể tận dụng `ai_samples` đã cache (lookup `ai_samples WHERE question_id=X AND band=7` → KHÔNG gọi GPT-4o tạo lại sample) — chỉ AI gọi để **so sánh** transcript user với sample đã có sẵn.
- **Follow-up questions**: cache theo `question_id`, level 'standard'.

**Expected cost reduction:** từ ~$0.30/session (mọi gọi tươi) → ~$0.10–0.15/session (chỉ phần dynamic là scoring).

### 4.3 Cost guardrails
- **Per-user daily limit**: paid plan unlimited but soft-cap 20 attempts/day with warning. Free plan 5/day hard cap.
- **AI cost tracking**: ghi `ai_cost_usd` vào mỗi `scoring_results` row → dashboard admin xem cost top users.
- **Batch warm-up**: khi admin upload câu hỏi mới hàng tháng, chạy script sinh sample Band 6/7/8 + TTS sẵn → user không phải chờ lần đầu.

---

## 5. Feature Breakdown (8 màn hình)

### 5.1 Landing public — `/`
- Hero + USP "Đề mới hàng tháng"
- Demo 1 câu hỏi mẫu (live AI) — không cần đăng ký
- Pricing: 14 ngày trial → free plan / paid plan
- CTA Đăng ký

### 5.2 Onboarding — `/onboarding`
**5 bước step-by-step (mockup `03-onboarding.html`):**
1. Mục tiêu (IELTS / Giao tiếp Coming Soon)
2. Trình độ + slider band ước lượng (skip OK)
3. Mục tiêu band + ngày thi (skip OK)
4. Thời gian luyện/ngày
5. Topic ưu tiên (chọn 3–5)
→ Welcome screen recap + ribbon "14 ngày dùng thử full"

**Persistence**: ghi tất cả vào `profiles` row, set `trial_started_at = now()`, `trial_ends_at = now() + 14 days`, `plan = 'trial'`.

### 5.3 Dashboard — `/home`
**Mockup `02-dashboard.html`. Components:**
- Trial banner (hiện khi `plan='trial'`, ẩn khi `plan='free'/'paid'`)
- Greeting với streak (calculated từ `attempts.created_at` consecutive days)
- 3 stat card: Streak / Band ring (latest `band_overall` từ scoring_results) / Đếm ngược ngày thi
- AI Insights — 4 bài luyện đề xuất dựa trên lỗi lặp lại 7 ngày qua (analyze `errors_pronunciation`, `errors_grammar` aggregate)
- Topic đang luyện (table topics user đã có ≥1 attempt, sort by progress %)
- Sidebar phải: Bài tập hôm nay (5 task auto-generated dựa trên `daily_minutes` + topic ưu tiên + lỗi lặp)

### 5.4 Question Bank — `/practice`
**Mockup `04-question-bank.html` (state A/B step nav).**

**State A (default)**: 4 part tab + grid topic. Click topic → State B.
**State B**: breadcrumb + question grid 2 cột + Mode toggle (Học / Thi thử) + nút "Full Mock Topic". Click question card → routes:
- `/practice/[questionId]?mode=learn` → file 05
- `/practice/[questionId]?mode=test` → file 06

**Tab "Câu tự thêm"**: input + nút "Thêm Câu hỏi" → INSERT `custom_questions`. List flat các câu user đã thêm.

### 5.5 Practice Mode Học — `/practice/[questionId]?mode=learn`
**Mockup `05-practice-learn.html`. Lazy-load:**
1. SSR câu hỏi + meta
2. Client fetch `/api/ai/sample?question_id=X&band=7` (default Band 7) — hit cache `ai_samples` (sub-50ms nếu cached)
3. User toggle Band 6 / 8 → fetch khác band, cache miss thì sinh tươi (8–15s)
4. TTS button → fetch `/api/ai/tts?sample_id=X` — cache check
5. Shadowing — split sample by sentences, mỗi sentence riêng audio (cũng cache)

### 5.6 Practice Mode Thi thử — `/practice/[questionId]?mode=test`
**Mockup `06-practice-test.html` (3 state).**

**Flow**:
1. **Ready**: Hiện câu hỏi + tips. Click mic → request mic permission → State Recording.
2. **Recording**: MediaRecorder ghi với duration theo Part:
   - Part 1: max **30s/câu**
   - Part 2: max **120s** (long turn, sau 60s prep)
   - Part 3: max **45s/câu**
   - Câu tự thêm: max **60s** (default Part 1-style)
   Timer countdown trên UI. Auto-stop khi hết giờ. Click "Dừng" sớm cũng OK → upload + State Analyzing.
3. **Analyzing**: Hiển thị 6 step pipeline progress (Upload → Whisper → Grammar → Pronunciation → Band → Feedback). Server-Sent Events stream từng bước.
→ Khi xong, redirect `/result/[attemptId]` (file 08).

### 5.7 Mock Test Full — `/mock-test`
**Mockup `07-mock-test.html` (6 state).**

**Algorithm chọn câu**:
- Part 1: random 4 câu từ topic được pick (default ưu tiên topic user đã chọn ở onboarding, hoặc topic forecast tháng này).
- Part 2: random 1 cue card từ `topics WHERE part_id=2`.
- Part 3: lấy 4 câu sâu liên quan topic Part 2.

**State persistence**: tạo `mock_tests` row khi click "Bắt đầu", update sau mỗi state. Nếu user đóng tab giữa chừng → status='abandoned'.

**Single AI scoring call** sau khi hoàn tất → 1 row `scoring_results` (reference `mock_tests.id`).

### 5.8 Result/Scoring — `/result/[attemptId]`
**Mockup `08-result.html`. Single scrollable. Components:**
- Hero indigo: band ring + delta band (so với attempt cùng `question_id` lần trước nếu có)
- 4 card tiêu chí (data từ `scoring_results.band_*`)
- Transcript với highlight inline (render từ `errors_grammar/lexical/pronunciation` arrays + filler positions)
- Pronunciation table với 2 audio button (your: extract clip từ audio gốc, ai: lookup `ai_samples.tts_audio_url` cho từ đó)
- So sánh Sample Band 7 (lookup `ai_samples WHERE question_id=X AND band=7`)
- Actions: Xuất PDF, Lưu collection, Thêm chart, Luyện lại

---

## 6. Auth & Pricing

### 6.1 Trial → Free → Paid lifecycle
```
[Đăng ký] → trial_started_at = now(), plan='trial', trial_ends_at = now()+14d
            ↓ (full access 14 days)
[Cron daily] check: if trial_ends_at < now() AND plan='trial' → set plan='free'
            ↓ (free plan limits kick in)
[User upgrade] → plan='paid' (Stripe / VNPay webhook — phase 2)
```

### 6.2 Free plan enforcement (middleware)
| Feature | Free | Paid |
|---|---|---|
| Câu/ngày | 5 hard cap (check `daily_usage`) | Unlimited (soft 20/day warning) |
| Mode Học | Cơ bản (chỉ 1 sample, không Band 6/8 / mind map / follow-up) | Full |
| Mode Thi thử | ❌ blocked | ✅ |
| Mock Test | ❌ blocked | ✅ |
| Câu tự thêm | ❌ blocked | ✅ |
| Part | Chỉ Part 1 | Full Part 1+2+3 |
| Ghi âm | ❌ disabled | ✅ |

**Implementation**: middleware check `profiles.plan` + `daily_usage` mỗi API call. Frontend hide/disable + show paywall modal.

---

## 7. Question Bank — Content Strategy

### 7.1 Source (⚠️ rủi ro bản quyền user đã chấp nhận)
- Crawl từ IELTS Liz, IELTS Simon, Forecast Ngọc Bách, Mat Clark, IELTS Speaking Forecast.
- Pipeline crawl chạy thủ công monthly (Apify hoặc Playwright self-hosted).
- Admin review trước khi publish — không auto-publish.

⚠️ **Mitigation cảnh báo bản quyền**:
- Dán đầy đủ source link cho từng câu (ToS một số site cho phép share with attribution).
- Câu hỏi thì OK (Cambridge gen ra, không độc quyền site nào). **Sample answers KHÔNG được copy** — sinh hoàn toàn bằng AI.
- Tránh wholesale copy. Có disclaimer "Đề tham khảo từ cộng đồng" trên footer.
- Có takedown form nếu site nguồn yêu cầu.

### 7.2 Update flow
- Đầu mỗi tháng: admin push 30–50 câu hỏi mới (Forecast cho kỳ thi tháng đó).
- `month_added = '2026-04-01'` → tự động badge "MỚI THÁNG 4" trong UI.
- Câu cũ archive (`archived=true`) sau 6 tháng — user đã luyện vẫn xem được lịch sử nhưng không hiện trong Question Bank.

### 7.3 Warm-up cron (tiết kiệm cost user)
Khi admin publish câu hỏi mới → background job sinh sẵn:
- 3 sample (Band 6, 7, 8) → ghi vào `ai_samples`
- 3 TTS audio → upload Supabase Storage
- 3 follow-up questions → cache

Cost ước lượng warm-up 50 câu/tháng × 3 band: ~$15–25/tháng.

---

## 8. UI / Branding

### 8.1 Brand palette (revised 2026-05-03 — eLearning premium direction)
| Vai trò | Color | Hex | Note |
|---|---|---|---|
| Primary | Violet | `#7C3AED` | Tailwind `violet-600` — eLearning premium feel (Coursera/Skillshare-ish) |
| AI Accent | Teal | `#14B8A6` | Tailwind `teal-500` — softer than lime, "professional accent" |
| Alert / Due | Rose | `#F43F5E` | unchanged |
| Navbar / Text dark | Indigo Navy | `#1E1B4B` | Tailwind `indigo-950` — warmer than slate, harmonizes with violet |
| Background | Slate-50 | `#F8FAFC` | brighter than before |
| Warm accent (cue card, vocab) | Amber | `#F59E0B` | unchanged |

**Illustration style**: Microsoft 3D Fluent Emoji (MIT license, free). Self-host the icons we use under `public/icons/` in production. The signature mark is the 3D microphone:
`https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png`

Other 3D icons used as needed: 📚 Books, 🎯 Target, 📊 Chart, 👨‍🎓 Student, 💬 Speech Balloon. Repo: `microsoft/fluentui-emoji` on GitHub.

### 8.2 Component conventions (Tailwind)
- Border radius: `rounded-xl` (12px) cho card, `rounded-2xl` (16px) cho section, `rounded-full` cho pills/buttons.
- Shadow: chỉ shadow on hover hoặc primary CTA, không shadow flat.
- Typography: `font-sans` Inter / system. Sizes: `text-xl/2xl` heading, `text-sm` body, `text-xs` meta.
- shadcn/ui components: Dialog, Toast, Tabs, Button, Card, Form, Input, Select.

---

## 9. Out of Scope (MVP)

- Module "Giao tiếp" (chỉ button "Sắp ra mắt" ở onboarding step 1).
- Mobile native apps (web responsive đủ).
- Listening / Reading / Writing — đây là speaking-only.
- Tính năng cộng đồng (chia sẻ "Câu tự thêm" public, like/comment) — phase 2.
- Leaderboard / so sánh user — phase 3.
- Stripe/VNPay integration — chỉ mock paywall ở MVP, đóng tiền thủ công 1-1 đầu tiên.
- Coaching cá nhân hoá AI memory dài hạn — phase 2.
- Báo cáo tuần email — phase 2.

---

## 10. Risks & Mitigations

| Risk | Severity | Mitigation |
|---|---|---|
| Bản quyền câu hỏi crawl bị takedown | High | User accepted. Có form takedown, có disclaimer. Sample tự sinh không copy. |
| OpenAI cost vượt budget khi user grow | High | Caching aggressive (đã design). Monitor `ai_cost_usd` hằng ngày. Hard cap 5 attempt/ngày free plan. |
| Mac mini M4 home server downtime | Medium | PM2 auto-restart. pg_dump cron daily. Có thể migrate Supabase Cloud nếu cần. |
| Whisper transcribe sai → AI chấm sai | Medium | Hiện transcript cho user xem, có nút "Báo lỗi transcript" → admin review. |
| Pronunciation feedback OpenAI không chính xác bằng Azure | Low–Medium | Note rõ trong UI "đánh giá tham khảo". Nếu user complain nhiều → migrate Azure phase 2. |
| User abuse "Câu tự thêm" để gen content khác (jailbreak) | Medium | Prompt template chặt + filter từ khoá + rate limit 10 câu tự thêm/ngày. |
| Mic permission UX (user chặn mic = app gãy) | Medium | Detect permission state, show modal hướng dẫn enable mic + fallback "gõ trả lời" cho Mode Học. |

---

## 11. Implementation Phases (high-level)

Chi tiết bước nào trước, bước nào sau sẽ ở document `2026-04-29-speaklab-plan.md` (tạo ở bước writing-plans). Sketch:

1. **Phase 0 — Setup** ✅ **DONE 2026-05-04** — repo `github.com/nttung182-lang/speaklab` (private, 9 commits), live `https://speaklab.vn` (PM2 production), Supabase dedicated `https://api.speaklab.vn` (13 containers healthy), Playwright e2e 2/2 passed.
2. **Phase 1 — Auth + Onboarding** ✅ **DONE 2026-05-05** — profiles table + RLS, signup/signin/signout, 5-step onboarding with trial flag, /home protected placeholder, E2E happy path passes (after fixes for CF tunnel loopback + JWT secret/JWKS mismatch).
3. **Phase 2 — Question Bank + Mode Học cơ bản** ✅ **DONE 2026-05-08** — 4 tables (parts/topics/questions/ai_samples) + RLS, seed Part 1 with Hometown+Work (10 questions), /api/ai/sample with permanent cache via gpt-4o, /practice browse + /practice/q/[id]?mode=learn pages, E2E browse-to-sample passes.
4. **Phase 3 — Mode Thi thử + Result** ✅ **DONE 2026-05-08** — attempts + scoring_results + audio Storage bucket, /api/practice/score (Whisper + gpt-4o single-call scoring), Mode Thi thử client (MediaRecorder, 3 states), Result page (hero band + 4 criteria + transcript + errors + B7 comparison), Dashboard last-attempt banner. E2E UI smoke passes. Note: gpt-4o-audio-preview deferred — pronunciation approximated from transcript.
5. **Phase 4 — Mock Test Full** ✅ **DONE 2026-05-09** — mock_tests table (state machine), Part 2/3 seed (3 cue cards + 5 deep questions), /api/mock-test/questions (random selection + mock_tests row), MockTestClient 6-state UI (Intro/P1/P2Prep/P2Rec/P3/Wrap/Scoring), /api/mock-test/score (9 Whisper + 1 gpt-4o aggregate), /mock-test page, result banner for mock test mode, dashboard quick-action. 6/6 E2E passing.
6. **Phase 5 — Free plan paywall + monthly content pipeline** ✅ **DONE 2026-05-15** — migration 005 (daily_usage + RPCs), getEffectivePlan with auto-trial-downgrade, API guards on /api/practice/score + /api/mock-test/* + /api/ai/sample (band 6/8) + custom_question, PaywallModal + Part 2/3 lock + Mock Test lock in UI, /admin/questions UI + /api/admin/{questions,warmup} routes guarded by ADMIN_EMAILS, /pricing stub, 11 commits.
7. **Phase 6 — Polish + Landing public + Launch** (3–5 ngày).
8. **Phase 7 — SMTP + Signup Flow** ✅ **DONE 2026-05-16** — resurrected speaklab dedicated Supabase stack (11 containers, skip debug profile; HTTPS port moved 8543→8643 to avoid test stack conflict), Gmail SMTP via speaklab.vietnam@gmail.com (App Password), 4 SpeakLab-branded email templates (confirmation/recovery/email-change/invite) host trên speaklab.vn/auth-templates/, sender SpeakLab.vn (prod) / SpeakLab.vn (Test) (test env), subjects prefixed `[TEST]` cho test stack, isolation từ tunganhielts maintained.

**Total ước lượng:** 27–41 ngày làm việc full-time = ~6–8 tuần solo dev.

---

## 12. Open Questions

(Nếu có question mới, paste vào đây và brainstorm tiếp trước writing-plans.)

- ❓ Stripe vs VNPay vs Bank transfer manual cho payment phase 2? (Defer — MVP không cần)
- ❓ Server-Sent Events vs WebSocket cho streaming Analyzing progress? **Đề xuất: SSE** (đơn giản hơn, đủ cho 6 step pipeline, hỗ trợ tốt trong Next.js Edge runtime).
- ❓ Phase 2 có nên relax giới hạn "Câu tự thêm" cho Free plan không (vd 3/ngày)? Defer — MVP giữ nguyên Section 6.2 (Free = blocked).
- ❓ Migrate sang Azure Pronunciation Assessment khi nào? Defer — chờ feedback user thật về độ chính xác `gpt-4o-audio-preview`.

---

## 13. Approval

- ✅ User approved decisions log (README.md, all 15 brainstorm questions)
- ✅ User approved 8 mockup HTML
- ⏳ User reviews this spec doc → confirm để tiếp tục writing-plans

---

## Appendix A — Sitemap Quick Reference

| # | Screen | Path | Mockup file |
|---|---|---|---|
| 1 | Landing public | `/` | (no mockup yet, optional) |
| 2 | Onboarding 5 bước | `/onboarding` | `03-onboarding.html` |
| 3 | Dashboard | `/home` | `02-dashboard.html` |
| 4 | Question Bank | `/practice` | `04-question-bank.html` |
| 5 | Practice Mode Học | `/practice/[id]?mode=learn` | `05-practice-learn.html` |
| 6 | Practice Mode Thi thử | `/practice/[id]?mode=test` | `06-practice-test.html` |
| 7 | Mock Test Full | `/mock-test` | `07-mock-test.html` |
| 8 | Result / Scoring | `/result/[attemptId]` | `08-result.html` |

## Appendix B — Glossary

- **Forecast**: Bộ đề dự đoán cho kỳ thi IELTS sắp tới (tháng/quý), dựa trên đề thi gần nhất student kể lại.
- **Cue card**: Format Part 2 — đề bài + 4 bullet "You should say".
- **Long turn**: 2 phút nói liên tục Part 2.
- **Band**: Điểm IELTS thang 4.0–9.0, bước 0.5.
- **4 tiêu chí band Speaking**: Fluency & Coherence, Lexical Resource, Grammar Range & Accuracy, Pronunciation.
- **Shadowing**: Kỹ thuật luyện nói bằng cách nhại theo audio mẫu gần real-time.
- **Filler word**: "uhm", "you know", "like", "I mean" — đếm trong scoring vì giảm Fluency band.
