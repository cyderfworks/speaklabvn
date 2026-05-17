# SpeakLab.vn — Decisions Log

Ghi chép toàn bộ quyết định sản phẩm trong phiên brainstorm 28/04/2026. File này là single source of truth trước khi viết spec chi tiết và implementation plan.

---

## 1. Định vị sản phẩm

| Mục | Quyết định |
|---|---|
| **Loại dự án** | Sản phẩm thương mại, public, có gói trả phí (chọn A ở câu 1) |
| **Quy mô MVP** | MVP IELTS Speaking trước, kiến trúc mở để thêm "Giao tiếp" sau (chọn C ở câu 2) |
| **Domain** | `speaklab.vn` |
| **Target audience** | Người Việt Nam luyện IELTS Speaking, đang chuẩn bị thi |
| **USP** | Đề mới cập nhật **hàng tháng** (không cần chọn quý). Sample Band 6/7/8, AI chấm bài kèm pronunciation feedback. |

---

## 2. AI Strategy

### Loại tính năng AI (chọn D ở câu 3 — full loop)
- AI sinh câu mẫu kèm vocab/cấu trúc.
- AI chấm bài user (4 tiêu chí band IELTS).
- Ghi âm giọng nói (STT) + pronunciation feedback.

### Provider: OpenAI duy nhất (chọn ở câu 12)
| Model | Dùng cho | Cost ước lượng |
|---|---|---|
| `whisper-1` | STT — transcribe audio user | ~$0.006/phút |
| `gpt-4o` hoặc `gpt-4o-mini` | Sinh sample, chấm bài, sinh mind map, follow-up | ~$0.05–0.15/session |
| `gpt-4o-audio-preview` | Pronunciation feedback từ audio (nghe trực tiếp, không chỉ đọc transcript) | ~$0.10–0.20/session |
| `tts-1-hd` | Đọc câu mẫu, shadowing audio | ~$0.015/1K chars |

**Cost ước lượng full Mock Test (5–7ph audio + 4–5 lần gọi GPT-4o):** $0.30–0.50/session.

### Cảnh báo cost mình đã note
- 14 ngày trial × 2 session/ngày × N user → cần budget kiểm soát.
- Caching aggressive: câu hỏi giống nhau → kết quả đã sinh phải lưu DB, không gọi lại AI.
- Pronunciation chính xác bằng OpenAI sẽ không bằng Azure Pronunciation Assessment, nhưng "đủ tốt" cho MVP.

---

## 3. Nguồn câu hỏi (Question Bank)

**Quyết định**: chọn **D** ở câu 4 — crawl từ nguồn công khai (IELTS Liz, Forecast Ngọc Bách, IELTS Simon, v.v.).

⚠️ **User đã chấp nhận rủi ro bản quyền** sau khi mình flag rõ:
- Crawl nội dung có bản quyền + dùng thương mại = vi phạm rõ ràng (DMCA risk).
- Đối thủ trực tiếp có thể phát hiện và report.
- Có thể là deal-breaker khi gọi vốn / partner trung tâm lớn.

**Cập nhật bộ đề**: hàng tháng. Câu hỏi mới có badge "MỚI THÁNG X". Câu cũ archive, không xoá.

---

## 4. Tech Stack & Hosting (chọn B ở câu 5)

| Thành phần | Lựa chọn |
|---|---|
| **Frontend + Backend** | Next.js 15 (App Router) full-stack |
| **Hosting** | Mac mini M4 home server (24/7) |
| **Tunnel** | Cloudflared → `speaklab.vn` |
| **DB + Auth + Storage** | Supabase self-hosted (cùng instance với các project IELTS khác trên SSD external 1TB) |
| **Process manager** | PM2 hoặc Docker Compose để Next.js auto-restart |
| **Backup** | pg_dump cron daily + backup audio user upload riêng |

⚠️ Notes:
- Vercel **không** dùng cho project này (user chọn full local).
- Khi tải lớn (audio nhiều) có thể migrate Supabase sang Cloud sau.

---

## 5. Auth & Pricing

**Quyết định** (câu 6): bắt buộc đăng ký ngay từ đầu, **free trial 14 ngày full access**, hết trial rớt về free plan.

### Free plan (chọn C ở câu 14 — kết hợp giới hạn lượt + tính năng)
- **5 câu/ngày**
- Chỉ Mode Học **cơ bản** (1 sample, không có Band 6/7/8 / mind map / follow-up)
- **Không AI chấm bài** (không ghi âm được)
- **Chỉ Part 1**

### Paid plan (phase 2)
- Unlimited
- Full Mode Học (Band 6/7/8, mind map, follow-up examiner)
- AI chấm bài + pronunciation feedback
- Mock Test full format
- Part 2 + Part 3
- Câu tự thêm
- Dashboard tiến độ band

> Lý do gate đúng phần "đắt tiền" (AI chấm + STT + audio model = $0.30–0.50/session): cost không bùng. Mode Học cơ bản (text only, cache mạnh) thì cho free để user vẫn có lý do quay lại.

---

## 6. Cấu trúc Question Bank

**Luồng** (user feedback ở câu 7):
```
Part 1 / Part 2 / Part 3 / Câu tự thêm
   → Topic
      → Câu hỏi
         → Mode Học hoặc Mode Thi thử
```

- **Cập nhật hàng tháng**, không cần chọn quý.
- Badge "MỚI THÁNG X" cho câu hỏi mới.
- Archive câu cũ, không xoá.

### Câu tự thêm (chọn B ở câu 8 — UI tham khảo screenshot luyennoi.com)
- User paste câu hỏi → hệ thống xử lý y như câu trong bank (AI sinh mẫu, chấm).
- Lưu thành "My Questions", flat list (không folder/tag).
- Có search.
- Phase 2 mới có share / community.

---

## 7. Practice Modes (câu 9)

### 2 mode tách biệt:

#### Mode Học (chọn C ở câu 10 — full)
- Sample Band 6 / Band 7 / Band 8 (3 versions cho 1 câu hỏi)
- Vocab highlight 3 màu: từ vựng band 7+ (vàng), collocation (xanh), idiom (hồng)
- Bảng từ vựng chi tiết với phiên âm IPA + ví dụ
- Phân tích cấu trúc (intro → ý chính → example → kết)
- Mind map ý tưởng (3–4 hướng triển khai)
- Bản dịch tiếng Việt toggle
- TTS đọc câu mẫu (OpenAI tts-1-hd)
- Shadowing từng câu (nhại theo)
- 3 câu hỏi follow-up từ "examiner"

#### Mode Thi thử (chọn C ở câu 11)
2 chế độ thi thử:
- **Luyện 1 câu**: 1 câu hỏi đơn lẻ + timer + ghi âm + chấm.
- **Full Mock Test** (mô phỏng đúng format thi thật):
  - Part 1: 4–5 câu liên tiếp, mỗi câu 30s
  - Part 2: cue card đầy đủ (Topic + 4 bullet) + 1 phút chuẩn bị (note ảo) + chuông + 2 phút ghi âm + chuông kết thúc
  - Part 3: 4–6 câu hỏi sâu, mỗi câu 45–60s
  - Cuối session: AI chấm tổng hợp 4 tiêu chí band

### AI chấm bài (chọn B ở câu 12 — tiêu chuẩn)
- Transcript bài user
- Điểm 4 tiêu chí IELTS (Fluency / Lexical / Grammar / Pronunciation) + band tổng
- Highlight lỗi inline: grammar (đỏ + sửa), từ lủng củng (vàng + suggest), filler words ("uhm", "like" — gạch xám)
- Tốc độ nói (words/minute) so với chuẩn (130–160 wpm)
- Pronunciation: tô đỏ từ phát âm sai + audio mẫu để nghe lại
- So sánh với Sample Band 7/8 → suggest nâng cấp diễn đạt

---

## 8. Onboarding (chọn C ở câu 13 — đầy đủ)

5 bước:
1. **Mục tiêu**: IELTS Speaking / Giao tiếp (Giao tiếp = Sắp ra mắt ở MVP)
2. **Trình độ**: 3 level (Mới bắt đầu / Trung cấp / Nâng cao) + slider band ước lượng (4.0–9.0) + link "Làm bài test 5 phút" (skip OK)
3. **Mục tiêu band + ngày thi**: 4 chip (6.0/6.5/7.0/7.5+) + date picker (skip OK)
4. **Thời gian luyện/ngày**: 4 chip (15p / 30p / 60p / 90+p) — định kích thước "Bài tập hôm nay"
5. **Topic ưu tiên**: chọn 3–5 topic — AI ưu tiên đề thuộc nhóm này

→ **Welcome screen** với recap + ribbon "14 ngày dùng thử full" + nút "Vào Dashboard"

---

## 9. UI / Branding

**Quyết định** (câu 15 + screenshot LexieLingua user gửi): Modern + light gamification + premium edu tool.

### Brand palette (revised 2026-05-03 — eLearning premium direction)
| Vai trò | Color | Hex |
|---|---|---|
| Primary | Violet | `#7C3AED` |
| AI Accent | Teal | `#14B8A6` |
| Alert / Due | Rose | `#F43F5E` |
| Navbar / Text dark | Indigo Navy | `#1E1B4B` |
| Background | Slate-50 | `#F8FAFC` |

**Illustration**: Microsoft 3D Fluent Emoji (MIT, free) — signature 3D microphone for SpeakLab logo mark.

### Layout patterns
- Dark navbar indigo navy (`#1E1B4B`) với pill tabs trắng cho mục active
- Slate-50 (`#F8FAFC`) background sạch
- Card-based với rounded 12–16px, border `#E2E8F0`, shadow on hover
- AI Insights = lime/teal gradient block (`linear-gradient(135deg, #CCFBF1, #D9F99D)`)
- Streak bar với lightning icons indigo theo ngày
- Progress bar teal `#14B8A6` / progress ring violet `#7C3AED`
- Trial banner amber gradient (`linear-gradient(90deg, #fef3c7, #fde68a)`) khi còn trial
- Cue card Part 2 = amber gradient (yellow tones)
- Topic icons emoji trong light indigo bg circles `#EEF2FF`

### Design history

- **Original (2026-04-29)**: Indigo + lime palette (Duolingo-light tone, soft gamification).
- **Refresh #1 (2026-05-03)**: Pivot sang **violet + teal** LexieLingua-inspired (eLearning premium, Coursera/Skillshare-ish) — palette canonical bên trên, mascot 3D microphone. ✅ **Direction hiện tại.**
- **Refresh #2 (2026-05-03 → reverted 2026-05-03)**: Thử direction Duolingo full (palette `#58CC02` xanh lá, big shadow-drop buttons, path metaphor zigzag, mascot bouncing). Sau khi review thấy quá playful, không khớp với positioning "premium edu tool" cho người Việt thi IELTS nghiêm túc — **revert về Refresh #1**. Toàn bộ 9 mockup đã rebuild lại theo violet+teal.

---

## 10. Sitemap (9 màn hình chính)

| # | Screen | Path | Status |
|---|---|---|---|
| 1 | Landing public | `/` | ✅ Mockup `00-landing.html` |
| 2 | Onboarding 5 bước | `/onboarding` | ✅ Mockup `03-onboarding.html` |
| 3 | Dashboard | `/home` | ✅ Mockup `02-dashboard.html` |
| 4 | Question Bank | `/practice` | ✅ Mockup `04-question-bank.html` |
| 5 | Practice Mode Học | `/practice/[id]?mode=learn` | ✅ Mockup `05-practice-learn.html` |
| 6 | Practice Mode Thi thử | `/practice/[id]?mode=test` | ✅ Mockup `06-practice-test.html` |
| 7 | Mock Test Full | `/mock-test` | ✅ Mockup `07-mock-test.html` |
| 8 | Result / Scoring | `/result/[sessionId]` | ✅ Mockup `08-result.html` |

---

## 11. Việc còn lại

### Trước khi viết implementation plan
- [x] Mockup 06 — Practice Mode Thi thử (1 câu)
- [x] Mockup 07 — Mock Test Full (Part 2 cue card đặc biệt)
- [x] Mockup 08 — Result / Scoring page
- [ ] Mockup phụ — Landing public + Pricing (optional, có thể skip)
- [ ] Spec viết chính thức tại `docs/superpowers/specs/2026-04-29-speaklab-design.md`

### Khi implement
- [ ] Setup Next.js 15 + Tailwind + shadcn/ui
- [ ] Connect Supabase self-hosted (đã có sẵn instance)
- [ ] Auth (Supabase Auth) + 14-day trial flag
- [ ] Schema DB: users, questions (with month_added), topics, parts, attempts, scoring_results, audio_files, ai_cache (caching layer)
- [ ] Admin panel để upload câu hỏi monthly (hoặc pipeline crawl)
- [ ] OpenAI integration (cache layer aggressive)
- [ ] PM2 / Docker Compose + Cloudflared route `speaklab.vn`

---

## 12. Cấu trúc folder dự án này

```
~/Downloads/Speaklab.vn/
├── README.md                  ← file này
├── index.html                 ← entry point xem mockup
├── mockups/                   ← HTML standalone (frame baked, mở browser xem được)
│   ├── 01-overview.html
│   ├── 02-dashboard.html
│   ├── 03-onboarding.html       (step-by-step nav)
│   ├── 04-question-bank.html    (state A/B nav)
│   ├── 05-practice-learn.html
│   ├── 06-practice-test.html    (3 state: Ready/Recording/Analyzing)
│   ├── 07-mock-test.html        (6 state: Intro→P1→P2 prep→P2 rec→P3→Wrap)
│   └── 08-result.html
└── source-fragments/          ← HTML fragments gốc (không có frame, dùng copy paste vào Next.js)
    ├── 01-overview.html
    ├── 02-dashboard.html
    ├── 03-onboarding.html
    ├── 04-question-bank.html
    ├── 05-practice-learn.html
    ├── 06-practice-test.html
    ├── 07-mock-test.html
    └── 08-result.html
```

**Cách xem mockup**: double-click `index.html` → click vào card mockup.
