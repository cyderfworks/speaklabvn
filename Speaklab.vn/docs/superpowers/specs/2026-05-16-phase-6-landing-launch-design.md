# SpeakLab.vn — Phase 6 Landing + Pricing + Launch Prep Design Spec

**Version:** 1.0
**Date:** 2026-05-16
**Status:** Approved for implementation planning
**Author:** Tùng Anh (PM/Founder) + Claude (engineering brainstorm)
**Related:** `2026-04-29-speaklab-design.md` (main product spec, Section 11 Phase 6); `2026-05-16-test-environment-design.md` (deploy via develop → test → main → prod)

---

## 1. Mục tiêu

Hoàn thành lớp public + launch readiness:

- `/` landing page public (chưa cần auth) chạy SEO-friendly từ mockup `00-landing.html`.
- `/pricing` page đầy đủ với giá Premium **79.000đ/tháng** (thay stub Phase 5).
- SEO: meta tags, sitemap, robots.txt, OG image, structured data.
- Launch checklist ops: PM2 auto-restart, daily pg_dump backup, log rotation, uptime monitor, OpenAI billing cap.

**Định nghĩa "Done":**
- ✅ `speaklab.vn/` render landing đầy đủ 6 section (hero, features, "3 bước", dashboard preview, pricing, testimonials, CTA cuối).
- ✅ `speaklab.vn/pricing` render full feature comparison + mailto CTA.
- ✅ `View Source` ở landing có meta tags + JSON-LD structured data.
- ✅ `speaklab.vn/sitemap.xml` returns valid XML với 4 public URLs.
- ✅ `speaklab.vn/robots.txt` block authed paths.
- ✅ Logged-in user vào `/` thấy nav-bar "Vào Dashboard" thay vì "Đăng ký".
- ✅ pg_dump cron daily lưu vào `/Volumes/Server SSD/supabase/backups/`, giữ 14 ngày.
- ✅ PM2 log rotation max 10MB × 7 files.
- ✅ UptimeRobot ping `/api/health` mỗi 5 phút.
- ✅ OpenAI dashboard cap $50/tháng hard + $25 alert.

---

## 2. Scope & Routes

### 2.1 Routes mới

| Route | Type | Source | Auth |
|---|---|---|---|
| `/` | Server Component | Mockup `00-landing.html` chuyển đổi | Public |
| `/pricing` | Server Component | Rewrite stub Phase 5 thành full | Public |
| `/sitemap.xml` | Next.js `sitemap.ts` | Generated dynamic | Public |
| `/robots.txt` | Static `public/robots.txt` | Hand-written | Public |
| `/og-image.png` | Static asset `public/og-image.png` | User provides 1200×630 PNG | Public |

### 2.2 Middleware change

Currently `src/lib/supabase/middleware.ts` không xử lý `/`. Protected paths: `/onboarding`, `/home`, `/practice`, `/result`, `/mock-test`, `/admin`, `/api/admin`. Auth-page redirect: `/signin`+`/signup`. `/` không nằm trong cả 2 set → fall-through, public. **OK, không cần đổi middleware.**

### 2.3 Header điều kiện trên landing

Server-side fetch user, branch nav-bar:

```typescript
const supabase = await createClient();
const { data: { user } } = await supabase.auth.getUser();
// Header render:
// user ? "Vào Dashboard" link → /home
//      : "Đăng nhập" + "Đăng ký" links
```

---

## 3. Mockup conversion strategy

### 3.1 Approach

Mockup `00-landing.html` là HTML thuần với inline Tailwind classes. Conversion cơ học:

1. **Cut mockup body → `src/app/page.tsx`** (Server Component).
2. **Tách thành component nhỏ** dưới `src/components/landing/`:
   - `header.tsx` (~50 lines — logo + nav, điều kiện theo user)
   - `hero.tsx` (~80 lines — H1, USP, CTA, hero image)
   - `features.tsx` (~100 lines — grid 6 features)
   - `how-it-works.tsx` (~80 lines — "3 bước")
   - `dashboard-preview.tsx` (~80 lines — screenshot)
   - `pricing-section.tsx` (~100 lines — 3-tier card rút gọn, link `/pricing`)
   - `testimonials.tsx` (~80 lines)
   - `cta-final.tsx` (~40 lines)
   - `footer.tsx` (~40 lines — copyright + links)
3. **Hero image `<img>` → Next.js `<Image>` với `priority`** (LCP optimization).
4. **CTAs**: "Đăng ký" → `/signup`. "Xem video demo →" → `#features` anchor (defer real video).

### 3.2 What stays / what changes

- ✅ **Stays**: layout, brand palette (violet `#7C3AED` + teal `#14B8A6`), copy.
- ✅ **Changes**: 
  - Hero CTA chỉ "Đăng ký free 14 ngày" (defer video demo link).
  - Pricing section trên landing chỉ 3-tier rút gọn, "Xem chi tiết" → `/pricing`.
  - Footer thêm link `/pricing`, `/signin`, copyright "© 2026 SpeakLab.vn".
- ❌ **Out**: animations on scroll, dark mode, i18n, real video demo.

---

## 4. Pricing page (`/pricing`)

### 4.1 Layout

3 cột card trên cùng + feature comparison table dưới + FAQ.

| Tier | Price | CTA |
|---|---|---|
| **Free** | 0đ | "Đăng ký free" → `/signup` |
| **Trial 14 ngày** | 0đ × 14 ngày | "Bắt đầu dùng thử" → `/signup` (default plan='trial') |
| **Premium** | **79.000đ/tháng** | "Nâng cấp" → `mailto:nttung.182@gmail.com` |

### 4.2 Feature comparison table

| Tính năng | Free | Trial | Premium |
|---|---|---|---|
| Câu/ngày | 5 | Unlimited | Unlimited (soft cap 20) |
| Mode Học | Sample Band 7 cơ bản | Full | Full |
| Sample Band 6/7/8 | ❌ | ✅ | ✅ |
| Mode Thi thử (AI chấm) | ❌ | ✅ | ✅ |
| Mock Test Full | ❌ | ✅ | ✅ |
| Câu tự thêm | ❌ | ✅ | ✅ |
| Part 1 / 2 / 3 | Chỉ Part 1 | Full | Full |
| Ghi âm | ❌ | ✅ | ✅ |
| Mind map ý tưởng | ❌ | ✅ | ✅ |
| Pronunciation feedback | ❌ | ✅ | ✅ |

### 4.3 FAQ (7 câu)

1. **"Trial 14 ngày có cần thẻ tín dụng không?"** → Không. Đăng ký free, tự động trial.
2. **"Hết trial thì sao?"** → Rớt về Free plan. Không tính phí, không charge thẻ.
3. **"Làm sao nâng cấp Premium?"** → Email `nttung.182@gmail.com` với subject "Nâng cấp Premium". Reply hướng dẫn chuyển khoản trong 24h.
4. **"Có gói năm không?"** → Hiện tại chỉ gói tháng 79k. Gói năm sẽ có khi có ≥10 user trả phí.
5. **"Hoàn tiền?"** → Trong 7 ngày đầu nếu không hài lòng, hoàn 100%.
6. **"Cancel cách nào?"** → Email mình bảo huỷ, hoặc không trả tháng kế.
7. **"Data của tôi có an toàn không?"** → DB self-hosted trên Mac mini cá nhân, không bán/chia sẻ. Backup daily.

### 4.4 Upgrade flow (manual MVP)

User click "Nâng cấp" → mở mailto:
```
to:      nttung.182@gmail.com
subject: SpeakLab — Nâng cấp Premium ({{user.email}})
body:    Xin chào, tôi muốn nâng cấp gói Premium 79k/tháng. Mong nhận hướng dẫn chuyển khoản. Cảm ơn!
```

Admin nhận → reply banking info → user chuyển khoản → admin run `update profiles set plan='paid', updated_at=now() where email='...';` → notify user qua email.

**Phase 7+ (defer)**: VNPay/MoMo webhook auto-flip plan='paid'.

---

## 5. SEO

### 5.1 Meta tags (per-page via `generateMetadata`)

**`/` (landing)**:
```typescript
export const metadata: Metadata = {
  title: "SpeakLab.vn — Luyện IELTS Speaking với AI · Đề mới hàng tháng",
  description: "Luyện IELTS Speaking online với AI chấm 4 tiêu chí band, sample Band 6/7/8, Mock Test full format. Đề mới cập nhật mỗi tháng. Dùng thử 14 ngày miễn phí.",
  openGraph: {
    title: "SpeakLab.vn — Luyện IELTS Speaking với AI",
    description: "AI chấm 4 tiêu chí band IELTS, sample Band 6/7/8, Mock Test mô phỏng thi thật.",
    url: "https://speaklab.vn/",
    siteName: "SpeakLab",
    images: [{ url: "/og-image.png", width: 1200, height: 630 }],
    locale: "vi_VN",
    type: "website",
  },
  twitter: { card: "summary_large_image" },
  alternates: { canonical: "https://speaklab.vn/" },
};
```

**`/pricing`**:
```typescript
export const metadata: Metadata = {
  title: "Gói trả phí · SpeakLab.vn",
  description: "So sánh gói Free / Trial 14 ngày / Premium 79.000đ/tháng. Unlimited AI chấm, Mock Test Full, Câu tự thêm. Hoàn tiền 7 ngày.",
  openGraph: { /* same shape */ },
  alternates: { canonical: "https://speaklab.vn/pricing" },
};
```

### 5.2 `robots.txt` (`public/robots.txt`)

```
User-agent: *
Allow: /
Allow: /pricing
Allow: /signin
Allow: /signup
Disallow: /home
Disallow: /practice
Disallow: /result
Disallow: /mock-test
Disallow: /admin
Disallow: /api
Disallow: /onboarding

Sitemap: https://speaklab.vn/sitemap.xml
```

### 5.3 `sitemap.xml` (`src/app/sitemap.ts`)

```typescript
import { MetadataRoute } from "next";

export default function sitemap(): MetadataRoute.Sitemap {
  const now = new Date();
  return [
    { url: "https://speaklab.vn/",        lastModified: now, changeFrequency: "weekly",  priority: 1.0 },
    { url: "https://speaklab.vn/pricing", lastModified: now, changeFrequency: "monthly", priority: 0.8 },
    { url: "https://speaklab.vn/signup",  lastModified: now, changeFrequency: "monthly", priority: 0.7 },
    { url: "https://speaklab.vn/signin",  lastModified: now, changeFrequency: "yearly",  priority: 0.5 },
  ];
}
```

### 5.4 OG image

`public/og-image.png` (1200×630 PNG). MVP: user provides design (hoặc AI gen). Fallback: 3D microphone PNG đã có sẵn.

### 5.5 Structured data (JSON-LD)

Inline `<script type="application/ld+json">`:

**Trang `/`** — Organization:
```json
{
  "@context": "https://schema.org",
  "@type": "Organization",
  "name": "SpeakLab.vn",
  "url": "https://speaklab.vn",
  "logo": "https://speaklab.vn/og-image.png"
}
```

**Trang `/pricing`** — FAQPage:
```json
{
  "@context": "https://schema.org",
  "@type": "FAQPage",
  "mainEntity": [
    { "@type": "Question", "name": "Trial 14 ngày có cần thẻ?", "acceptedAnswer": { "@type": "Answer", "text": "Không..." } }
    /* 6 more */
  ]
}
```

---

## 6. Launch prep checklist

### 6.1 PM2 startup on Mac reboot

User chạy lệnh sudo:
```bash
sudo env PATH=$PATH:/opt/homebrew/Cellar/node/25.9.0_2/bin pm2 startup launchd -u server --hp /Users/server
```

### 6.2 Daily pg_dump backup

Script `scripts/backup-speaklab.sh`:
```bash
#!/usr/bin/env bash
set -euo pipefail
BACKUP_DIR="/Volumes/Server SSD/supabase/backups"
DATE=$(date +%F)
docker exec supabase-db-speaklab pg_dump -U postgres -d postgres -F c -f /tmp/dump.sqlc
docker cp supabase-db-speaklab:/tmp/dump.sqlc "$BACKUP_DIR/speaklab-$DATE.sqlc"
docker exec supabase-db-speaklab rm /tmp/dump.sqlc
find "$BACKUP_DIR" -name "speaklab-*.sqlc" -mtime +14 -delete
echo "Backed up to $BACKUP_DIR/speaklab-$DATE.sqlc"
```

Crontab entry:
```
0 3 * * * cd /Users/server/Documents/speaklab && ./scripts/backup-speaklab.sh >> /Users/server/.pm2/backup.log 2>&1
```

Restore template (README):
```bash
docker cp speaklab-2026-05-16.sqlc supabase-db-speaklab:/tmp/restore.sqlc
docker exec supabase-db-speaklab pg_restore -U postgres -d postgres --clean --if-exists /tmp/restore.sqlc
```

### 6.3 PM2 log rotation

```bash
pm2 install pm2-logrotate
pm2 set pm2-logrotate:max_size 10M
pm2 set pm2-logrotate:retain 7
pm2 set pm2-logrotate:compress true
```

Áp dụng cho cả `speaklab` và `speaklab-test`.

### 6.4 Uptime monitor

UptimeRobot (free tier) hoặc BetterStack:
- Monitor URL: `https://speaklab.vn/api/health`
- Interval: 5 phút
- Alert: email `nttung.182@gmail.com` khi down ≥2 lần liên tiếp.

User tự setup account, không cần code change.

### 6.5 OpenAI billing cap

Trên https://platform.openai.com/account/limits:
- Hard cap: $50/tháng combined prod+test.
- Soft alert: $25/tháng.

User tự setup.

### 6.6 README update

Update `~/Documents/speaklab/README.md` thêm:
- "Architecture" (Next.js + Supabase + Cloudflared, test env)
- "Operations" (backup/restore, log rotation, monitor)
- "Development workflow" (develop → test → main → prod)

### 6.7 Manual smoke test post-deploy

```bash
curl -sS -o /dev/null -w "/: %{http_code}\n" https://speaklab.vn/
curl -sS -o /dev/null -w "/pricing: %{http_code}\n" https://speaklab.vn/pricing
curl -sS -o /dev/null -w "/sitemap.xml: %{http_code}\n" https://speaklab.vn/sitemap.xml
curl -sS -o /dev/null -w "/robots.txt: %{http_code}\n" https://speaklab.vn/robots.txt
curl -sSL https://speaklab.vn/ | grep -c 'og:image'  # expect ≥1
curl -sSL https://speaklab.vn/pricing | grep -c '79'  # expect ≥2
```

All expected 200 + meta tags present.

---

## 7. Out of Scope

- Video demo thực — defer khi có content.
- Stripe/VNPay/MoMo auto-payment — defer Phase 7.
- Sentry / Datadog observability — defer.
- Plausible / PostHog analytics — defer.
- Content marketing blog — defer.
- Backlink strategy — defer.
- A/B testing infrastructure — defer.
- Multi-language (i18n) — chỉ vi-VN.
- Status page riêng (`status.speaklab.vn`) — optional, defer.
- Reset trial flow / admin UI flip plan — defer.

---

## 8. Risks & Mitigations

| Risk | Severity | Mitigation |
|---|---|---|
| OpenAI cost > revenue khi user paid max usage | High | Soft cap 20/day. Monitor `ai_cost_usd` daily. Top user > $50 cost/tháng → giảm cap. |
| Bot signup spam vì free 14-day trial | Medium | `GOTRUE_MAILER_AUTOCONFIRM=false` đã chặn (cần fix SMTP). CAPTCHA Phase 7. |
| Crawler hit `/api/*` đốt OpenAI | Medium | `robots.txt` Disallow `/api`. APIs có auth check. |
| Cloudflared tunnel down → site 502 | Medium | UptimeRobot phát hiện. Manual restart `cloudflared` container. |
| pg_dump cron fail silently | Medium | Cron log tới `/Users/server/.pm2/backup.log`. Manual check weekly. |
| Mac mini disk full | Medium | Backups giữ 14 ngày only. PM2 log rotate 10MB×7. |
| Bản quyền câu hỏi (đã chấp nhận từ Phase 0) | High | Footer disclaimer "Đề tham khảo từ cộng đồng" + takedown form. |
| User refund nhưng đã sài hết tháng | Low | Policy refund 7 ngày đầu only. Document trong FAQ. |

---

## 9. Approval

- ✅ User approved Section 1 (scope + 6 routes + middleware no-change)
- ✅ User approved Section 2 (mockup conversion strategy)
- ✅ User approved Section 3 (pricing 79k + 3-tier + mailto upgrade)
- ✅ User approved Section 4 (SEO meta + robots + sitemap + OG)
- ✅ User approved Section 5 (launch checklist: pg_dump, logrotate, uptime, OpenAI cap)
- ⏳ User reviews this spec doc → confirm để tiếp tục writing-plans
