# SpeakLab.vn — Phase 7 SMTP + Signup Flow Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development. Steps use checkbox (`- [ ]`) syntax.

**Goal:** Resurrect speaklab dedicated Supabase stack, configure Gmail SMTP với `speaklab.vietnam@gmail.com`, tạo 4 email template branded SpeakLab.vn, verify end-to-end signup → confirm email → onboarding.

**Architecture:** Speaklab có dedicated docker-compose stack ở `/Volumes/Server SSD/speaklab-supabase/docker/`. Compose đã có `restart: unless-stopped` + `profiles: ["debug"]` cho vector/analytics. `.env` đã có SMTP_* placeholders. Phase 7 cập nhật SMTP credentials + branding env vars + tạo 4 HTML templates host trên speaklab.vn/auth-templates/, sau đó `docker compose up -d` resurrect 11 container.

**Tech additions:** none — Gmail SMTP (smtp.gmail.com:587), Supabase GoTrue templates qua HTTP URL.

**Spec:** `docs/superpowers/specs/2026-05-16-phase-7-smtp-signup-flow-design.md` (8 sections, approved 2026-05-16).

**User pre-requisite:**

Trước khi implement, user (Tùng Anh) phải:
1. Tạo Gmail `speaklab.vietnam@gmail.com` ở https://accounts.google.com/signup
2. Bật 2FA: Account → Security → 2-Step Verification
3. Sinh App Password: Account → Security → App passwords → "Mail" → "Other (SpeakLab SMTP)" → copy 16-char password
4. Cung cấp App Password khi implementation chạy đến Task 3

**Phase 7 Definition of Done:**
- ✅ 4 email templates trong `~/Documents/speaklab/public/auth-templates/` deploy tới test + prod
- ✅ 11 container `supabase-*-speaklab` healthy (skip analytics + vector via debug profile)
- ✅ Kong listen `localhost:8200`, `curl https://api.speaklab.vn/auth/v1/settings` → 200
- ✅ Test signup trên `test.speaklab.vn` → nhận email "[TEST] Xác nhận email — SpeakLab.vn" từ `speaklab.vietnam@gmail.com`
- ✅ Click link → redirect `/onboarding` → `/home`
- ✅ Cleanup test users
- ✅ Tunganhielts/hsk-speaklab/các project khác KHÔNG ảnh hưởng

---

### Task 1: Tạo 4 email templates trong speaklab Next.js

**Files:**
- Create: `~/Documents/speaklab-test/public/auth-templates/confirmation.html`
- Create: `~/Documents/speaklab-test/public/auth-templates/recovery.html`
- Create: `~/Documents/speaklab-test/public/auth-templates/email-change.html`
- Create: `~/Documents/speaklab-test/public/auth-templates/invite.html`

- [ ] **Step 1: Switch to develop worktree, verify clean**

```bash
cd ~/Documents/speaklab-test
git status
git pull origin develop
```

Expected: clean, on develop.

- [ ] **Step 2: Create `confirmation.html`**

Write `~/Documents/speaklab-test/public/auth-templates/confirmation.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head><meta charset="utf-8"><title>SpeakLab.vn — Xác nhận email</title></head>
<body style="margin:0;padding:0;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:#F8FAFC;">
  <div style="max-width:600px;margin:40px auto;background:white;border-radius:16px;overflow:hidden;box-shadow:0 4px 16px rgba(0,0,0,0.05);">
    <div style="background:linear-gradient(135deg,#7C3AED,#14B8A6);padding:32px;text-align:center;">
      <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png" width="64" height="64" alt="SpeakLab" style="display:inline-block;">
      <h1 style="color:white;margin:16px 0 0;font-size:24px;font-weight:bold;">SpeakLab.vn</h1>
    </div>
    <div style="padding:32px;">
      <p style="color:#1E1B4B;font-size:16px;margin:0 0 12px;">Xin chào,</p>
      <p style="color:#475569;font-size:15px;line-height:1.6;margin:0 0 12px;">
        Cảm ơn bạn đã đăng ký SpeakLab.vn — sản phẩm luyện IELTS Speaking với AI cho người Việt.
      </p>
      <p style="color:#475569;font-size:15px;line-height:1.6;margin:0 0 24px;">
        Vui lòng xác nhận email của bạn để hoàn tất đăng ký và bắt đầu 14 ngày dùng thử full tính năng:
      </p>
      <div style="text-align:center;margin:32px 0;">
        <a href="{{ .ConfirmationURL }}" style="display:inline-block;background:#7C3AED;color:white;font-weight:bold;padding:14px 32px;border-radius:12px;text-decoration:none;font-size:15px;">
          Xác nhận email →
        </a>
      </div>
      <p style="color:#94A3B8;font-size:13px;line-height:1.5;margin:24px 0 0;">
        Hoặc copy link vào browser:<br>
        <span style="word-break:break-all;color:#7C3AED;">{{ .ConfirmationURL }}</span>
      </p>
    </div>
    <div style="background:#F8FAFC;padding:24px;text-align:center;color:#94A3B8;font-size:12px;border-top:1px solid #E2E8F0;">
      <p style="margin:0 0 6px;">© 2026 SpeakLab.vn · Luyện IELTS Speaking với AI</p>
      <p style="margin:0;">Nếu bạn không đăng ký tài khoản này, hãy bỏ qua email này.</p>
    </div>
  </div>
</body>
</html>
```

- [ ] **Step 3: Create `recovery.html`**

Write `~/Documents/speaklab-test/public/auth-templates/recovery.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head><meta charset="utf-8"><title>SpeakLab.vn — Đặt lại mật khẩu</title></head>
<body style="margin:0;padding:0;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:#F8FAFC;">
  <div style="max-width:600px;margin:40px auto;background:white;border-radius:16px;overflow:hidden;box-shadow:0 4px 16px rgba(0,0,0,0.05);">
    <div style="background:linear-gradient(135deg,#7C3AED,#14B8A6);padding:32px;text-align:center;">
      <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png" width="64" height="64" alt="SpeakLab" style="display:inline-block;">
      <h1 style="color:white;margin:16px 0 0;font-size:24px;font-weight:bold;">SpeakLab.vn</h1>
    </div>
    <div style="padding:32px;">
      <p style="color:#1E1B4B;font-size:16px;margin:0 0 12px;">Xin chào,</p>
      <p style="color:#475569;font-size:15px;line-height:1.6;margin:0 0 12px;">
        Bạn yêu cầu đặt lại mật khẩu SpeakLab.vn.
      </p>
      <p style="color:#475569;font-size:15px;line-height:1.6;margin:0 0 24px;">
        Click vào nút dưới đây để đặt mật khẩu mới (link có hiệu lực trong 1 giờ):
      </p>
      <div style="text-align:center;margin:32px 0;">
        <a href="{{ .ConfirmationURL }}" style="display:inline-block;background:#7C3AED;color:white;font-weight:bold;padding:14px 32px;border-radius:12px;text-decoration:none;font-size:15px;">
          Đặt lại mật khẩu →
        </a>
      </div>
      <p style="color:#94A3B8;font-size:13px;line-height:1.5;margin:24px 0 0;">
        Hoặc copy link vào browser:<br>
        <span style="word-break:break-all;color:#7C3AED;">{{ .ConfirmationURL }}</span>
      </p>
    </div>
    <div style="background:#F8FAFC;padding:24px;text-align:center;color:#94A3B8;font-size:12px;border-top:1px solid #E2E8F0;">
      <p style="margin:0 0 6px;">© 2026 SpeakLab.vn · Luyện IELTS Speaking với AI</p>
      <p style="margin:0;">Nếu bạn không yêu cầu đặt lại, hãy bỏ qua email này.</p>
    </div>
  </div>
</body>
</html>
```

- [ ] **Step 4: Create `email-change.html`**

Write `~/Documents/speaklab-test/public/auth-templates/email-change.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head><meta charset="utf-8"><title>SpeakLab.vn — Xác nhận đổi email</title></head>
<body style="margin:0;padding:0;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:#F8FAFC;">
  <div style="max-width:600px;margin:40px auto;background:white;border-radius:16px;overflow:hidden;box-shadow:0 4px 16px rgba(0,0,0,0.05);">
    <div style="background:linear-gradient(135deg,#7C3AED,#14B8A6);padding:32px;text-align:center;">
      <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png" width="64" height="64" alt="SpeakLab" style="display:inline-block;">
      <h1 style="color:white;margin:16px 0 0;font-size:24px;font-weight:bold;">SpeakLab.vn</h1>
    </div>
    <div style="padding:32px;">
      <p style="color:#1E1B4B;font-size:16px;margin:0 0 12px;">Xin chào,</p>
      <p style="color:#475569;font-size:15px;line-height:1.6;margin:0 0 24px;">
        Bạn yêu cầu đổi email tài khoản SpeakLab.vn sang địa chỉ này. Click vào nút dưới đây để xác nhận:
      </p>
      <div style="text-align:center;margin:32px 0;">
        <a href="{{ .ConfirmationURL }}" style="display:inline-block;background:#7C3AED;color:white;font-weight:bold;padding:14px 32px;border-radius:12px;text-decoration:none;font-size:15px;">
          Xác nhận email mới →
        </a>
      </div>
      <p style="color:#94A3B8;font-size:13px;line-height:1.5;margin:24px 0 0;">
        Hoặc copy link vào browser:<br>
        <span style="word-break:break-all;color:#7C3AED;">{{ .ConfirmationURL }}</span>
      </p>
    </div>
    <div style="background:#F8FAFC;padding:24px;text-align:center;color:#94A3B8;font-size:12px;border-top:1px solid #E2E8F0;">
      <p style="margin:0 0 6px;">© 2026 SpeakLab.vn · Luyện IELTS Speaking với AI</p>
      <p style="margin:0;">Nếu bạn không yêu cầu đổi email, hãy bỏ qua email này và đổi mật khẩu ngay.</p>
    </div>
  </div>
</body>
</html>
```

- [ ] **Step 5: Create `invite.html`**

Write `~/Documents/speaklab-test/public/auth-templates/invite.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head><meta charset="utf-8"><title>SpeakLab.vn — Bạn được mời</title></head>
<body style="margin:0;padding:0;font-family:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;background:#F8FAFC;">
  <div style="max-width:600px;margin:40px auto;background:white;border-radius:16px;overflow:hidden;box-shadow:0 4px 16px rgba(0,0,0,0.05);">
    <div style="background:linear-gradient(135deg,#7C3AED,#14B8A6);padding:32px;text-align:center;">
      <img src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png" width="64" height="64" alt="SpeakLab" style="display:inline-block;">
      <h1 style="color:white;margin:16px 0 0;font-size:24px;font-weight:bold;">SpeakLab.vn</h1>
    </div>
    <div style="padding:32px;">
      <p style="color:#1E1B4B;font-size:16px;margin:0 0 12px;">Xin chào,</p>
      <p style="color:#475569;font-size:15px;line-height:1.6;margin:0 0 24px;">
        Bạn được mời tham gia SpeakLab.vn — sản phẩm luyện IELTS Speaking với AI. Click vào nút dưới đây để tạo tài khoản:
      </p>
      <div style="text-align:center;margin:32px 0;">
        <a href="{{ .ConfirmationURL }}" style="display:inline-block;background:#7C3AED;color:white;font-weight:bold;padding:14px 32px;border-radius:12px;text-decoration:none;font-size:15px;">
          Tham gia ngay →
        </a>
      </div>
      <p style="color:#94A3B8;font-size:13px;line-height:1.5;margin:24px 0 0;">
        Hoặc copy link vào browser:<br>
        <span style="word-break:break-all;color:#7C3AED;">{{ .ConfirmationURL }}</span>
      </p>
    </div>
    <div style="background:#F8FAFC;padding:24px;text-align:center;color:#94A3B8;font-size:12px;border-top:1px solid #E2E8F0;">
      <p style="margin:0;">© 2026 SpeakLab.vn · Luyện IELTS Speaking với AI</p>
    </div>
  </div>
</body>
</html>
```

- [ ] **Step 6: Commit on develop**

```bash
cd ~/Documents/speaklab-test
git add public/auth-templates/
git commit -m "feat(auth): SpeakLab-branded email templates (4 files, violet/teal gradient + microphone)"
```

---

### Task 2: Deploy templates lên test.speaklab.vn

- [ ] **Step 1: Push develop + deploy test**

```bash
cd ~/Documents/speaklab-test
git push origin develop
cd ~/Documents/speaklab
./scripts/deploy.sh test
```

Expected: `[test] deployed.`

- [ ] **Step 2: Verify templates reachable**

```bash
sleep 5
for tpl in confirmation recovery email-change invite; do
  curl -sS -o /dev/null -w "$tpl: %{http_code}\n" "https://test.speaklab.vn/auth-templates/$tpl.html"
done
```

Expected: 4× `200`.

- [ ] **Step 3: Visual spot-check (manual)**

Open `https://test.speaklab.vn/auth-templates/confirmation.html` trong browser. Verify violet→teal gradient header, microphone logo, "Xác nhận email →" button, footer copyright.

If broken: fix HTML và quay lại Task 1.

---

### Task 3: Update speaklab Supabase stack `.env` với SMTP + branding

**Files:**
- Modify: `/Volumes/Server SSD/speaklab-supabase/docker/.env`

**🛑 USER INPUT NEEDED:** App Password 16-char từ Gmail `speaklab.vietnam@gmail.com`. If user chưa provide, STOP và report BLOCKED.

- [ ] **Step 1: Backup current `.env`**

```bash
cp "/Volumes/Server SSD/speaklab-supabase/docker/.env" "/Volumes/Server SSD/speaklab-supabase/docker/.env.backup-$(date +%F)"
```

- [ ] **Step 2: Inspect existing SMTP keys**

```bash
grep -E "^(SMTP_|MAILER_|SITE_URL|API_EXTERNAL_URL|GOTRUE_)" "/Volumes/Server SSD/speaklab-supabase/docker/.env" | sed -E 's/PASS=.*/PASS=<redacted>/' | head -30
```

Note current values để biết key nào replace.

- [ ] **Step 3: Update SMTP + site vars**

Edit `/Volumes/Server SSD/speaklab-supabase/docker/.env`. Set/replace các key sau (giữ JWT_SECRET, ANON_KEY, SERVICE_ROLE_KEY, POSTGRES_PASSWORD nguyên):

```env
SITE_URL=https://speaklab.vn
API_EXTERNAL_URL=https://api.speaklab.vn
ADDITIONAL_REDIRECT_URLS=https://speaklab.vn/auth/callback

STUDIO_DEFAULT_ORGANIZATION=speaklab
STUDIO_DEFAULT_PROJECT=speaklab

KONG_HTTP_PORT=8200
KONG_HTTPS_PORT=8543
STUDIO_PORT=3200

SMTP_ADMIN_EMAIL=speaklab.vietnam@gmail.com
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=speaklab.vietnam@gmail.com
SMTP_PASS=<USER PROVIDES 16-CHAR APP PASSWORD>
SMTP_SENDER_NAME=SpeakLab.vn

ENABLE_EMAIL_AUTOCONFIRM=false
ENABLE_EMAIL_SIGNUP=true

MAILER_URLPATHS_CONFIRMATION=/auth/v1/verify
MAILER_URLPATHS_INVITE=/auth/v1/verify
MAILER_URLPATHS_RECOVERY=/auth/v1/verify
MAILER_URLPATHS_EMAIL_CHANGE=/auth/v1/verify
```

If `SMTP_PASS` value vẫn là placeholder `<USER PROVIDES...>`, **STOP** và report BLOCKED requesting App Password.

- [ ] **Step 4: Append GoTrue template URLs + subjects**

Trong cùng `.env` file, append (hoặc replace nếu tồn tại):

```env
GOTRUE_MAILER_TEMPLATES_CONFIRMATION=https://speaklab.vn/auth-templates/confirmation.html
GOTRUE_MAILER_TEMPLATES_RECOVERY=https://speaklab.vn/auth-templates/recovery.html
GOTRUE_MAILER_TEMPLATES_EMAIL_CHANGE=https://speaklab.vn/auth-templates/email-change.html
GOTRUE_MAILER_TEMPLATES_INVITE=https://speaklab.vn/auth-templates/invite.html

GOTRUE_MAILER_SUBJECTS_CONFIRMATION=Xác nhận email — SpeakLab.vn
GOTRUE_MAILER_SUBJECTS_RECOVERY=Đặt lại mật khẩu — SpeakLab.vn
GOTRUE_MAILER_SUBJECTS_EMAIL_CHANGE=Xác nhận đổi email — SpeakLab.vn
GOTRUE_MAILER_SUBJECTS_INVITE=Bạn được mời tham gia SpeakLab.vn
```

If `GOTRUE_MAILER_TEMPLATES_*` env vars đã tồn tại trỏ về `tunganhielts.com`, replace với speaklab URLs.

- [ ] **Step 5: Verify YAML syntax**

```bash
cd "/Volumes/Server SSD/speaklab-supabase/docker"
docker compose config 2>&1 | head -10
```

Expected: YAML output, không có error.

---

### Task 4: Apply same SMTP + template config cho test stack

**Files:**
- Modify: `/Volumes/Server SSD/supabase/docker-test/.env`

- [ ] **Step 1: Backup**

```bash
cp "/Volumes/Server SSD/supabase/docker-test/.env" "/Volumes/Server SSD/supabase/docker-test/.env.backup-$(date +%F)"
```

- [ ] **Step 2: Update test `.env` với SMTP + `[TEST]` subjects**

Edit `/Volumes/Server SSD/supabase/docker-test/.env`. Replace SMTP + template + subject keys:

```env
SMTP_ADMIN_EMAIL=speaklab.vietnam@gmail.com
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=speaklab.vietnam@gmail.com
SMTP_PASS=<SAME 16-char App Password from Task 3>
SMTP_SENDER_NAME=SpeakLab.vn (Test)

ENABLE_EMAIL_AUTOCONFIRM=false

GOTRUE_MAILER_TEMPLATES_CONFIRMATION=https://speaklab.vn/auth-templates/confirmation.html
GOTRUE_MAILER_TEMPLATES_RECOVERY=https://speaklab.vn/auth-templates/recovery.html
GOTRUE_MAILER_TEMPLATES_EMAIL_CHANGE=https://speaklab.vn/auth-templates/email-change.html
GOTRUE_MAILER_TEMPLATES_INVITE=https://speaklab.vn/auth-templates/invite.html

GOTRUE_MAILER_SUBJECTS_CONFIRMATION=[TEST] Xác nhận email — SpeakLab.vn
GOTRUE_MAILER_SUBJECTS_RECOVERY=[TEST] Đặt lại mật khẩu — SpeakLab.vn
GOTRUE_MAILER_SUBJECTS_EMAIL_CHANGE=[TEST] Xác nhận đổi email — SpeakLab.vn
GOTRUE_MAILER_SUBJECTS_INVITE=[TEST] Bạn được mời tham gia SpeakLab.vn

SITE_URL=https://test.speaklab.vn
API_EXTERNAL_URL=https://api-test.speaklab.vn
ADDITIONAL_REDIRECT_URLS=https://test.speaklab.vn/auth/callback
```

Note: test stack templates trỏ về `speaklab.vn` (PROD URL) — chủ ý, tái dùng template assets từ prod.

- [ ] **Step 3: Verify YAML**

```bash
cd "/Volumes/Server SSD/supabase/docker-test"
docker compose config 2>&1 | head -5
```

---

### Task 5: Merge develop → main, deploy prod templates, resurrect speaklab stack

- [ ] **Step 1: Merge develop → main**

```bash
cd ~/Documents/speaklab
git checkout main
git pull origin main
git merge develop --no-ff -m "merge: Phase 7 email templates into main"
git push origin main
```

- [ ] **Step 2: Deploy prod (templates available trên speaklab.vn)**

```bash
cd ~/Documents/speaklab
./scripts/deploy.sh prod
```

Expected: `[prod] deployed.`

- [ ] **Step 3: Verify prod templates**

```bash
sleep 5
for tpl in confirmation recovery email-change invite; do
  curl -sS -o /dev/null -w "$tpl: %{http_code}\n" "https://speaklab.vn/auth-templates/$tpl.html"
done
```

Expected: 4× `200`.

- [ ] **Step 4: Bring up speaklab dedicated stack**

```bash
cd "/Volumes/Server SSD/speaklab-supabase/docker"
docker compose up -d
```

Note: services với `profiles: ["debug"]` (analytics, vector) sẽ KHÔNG start (đây là intent).

Wait 30-60s:

```bash
sleep 45
docker ps --filter "name=-speaklab$" --format "table {{.Names}}\t{{.Status}}" | head -15
```

Expected: 9-11 container `Up X seconds` hoặc `(healthy)`.

If any container Exited:
```bash
docker compose -f "/Volumes/Server SSD/speaklab-supabase/docker/docker-compose.yml" logs <failing-service> | tail -30
```
Report BLOCKED with logs.

- [ ] **Step 5: Verify Kong + Auth reachable**

```bash
curl -sS -w "Kong: %{http_code}\n" -o /dev/null http://localhost:8200/
curl -sS http://localhost:8200/auth/v1/settings | head -3
```

Expected: Kong returns 404 (root) hoặc 200. Auth settings returns JSON.

Verify external:
```bash
curl -sS https://api.speaklab.vn/auth/v1/settings | head -5
```

Expected: JSON config.

- [ ] **Step 6: Apply migrations vào speaklab dedicated DB**

```bash
cd ~/Documents/speaklab
./scripts/apply-migrations.sh prod
```

Expected: `[prod] Migrations up to date. (0 new applied)` HOẶC apply mới (acceptable nếu DB chưa có Phase 5 schemas).

---

### Task 6: End-to-end signup test trên test.speaklab.vn

- [ ] **Step 1: Restart test auth để pick up env**

```bash
cd "/Volumes/Server SSD/supabase/docker-test"
docker compose restart auth
sleep 10
```

- [ ] **Step 2: Sign up từ test.speaklab.vn**

Mở browser, vào `https://test.speaklab.vn/signup`:
- Tên: `Phase7 Test`
- Email: `dinhhuynhba.work+phase7test@gmail.com` (Gmail `+suffix` aliasing routes về same inbox)
- Mật khẩu: `TestPass123!`
- Submit

Expected: redirect `/auth/check-email`.

- [ ] **Step 3: Check inbox**

Vào inbox `dinhhuynhba.work@gmail.com`. Expected email:
- From: `SpeakLab.vn (Test) <speaklab.vietnam@gmail.com>`
- Subject: `[TEST] Xác nhận email — SpeakLab.vn`
- Body: violet gradient header, microphone logo, "Xác nhận email →" button

If email không đến trong 2 phút:
```bash
docker logs supabase-auth-test --tail 30 | grep -iE "smtp|email|error"
```
Common: app password wrong, Gmail blocked sign-in (verify từ Google account dashboard).

- [ ] **Step 4: Click confirm link**

Click "Xác nhận email →" trong email. Expected: redirect `https://test.speaklab.vn/onboarding`.

- [ ] **Step 5: Complete onboarding**

5 steps:
- Mục tiêu: IELTS Speaking → Tiếp theo
- Trình độ: bất kỳ → Tiếp theo
- Mục tiêu band: bất kỳ → Tiếp theo
- Thời gian: bất kỳ → Tiếp theo
- Topic: Hometown + Music + Travel → Vào Dashboard

Expected: redirect `/home`. Profile `plan='trial'`.

- [ ] **Step 6: Verify profile in DB**

```bash
docker exec supabase-db-speaklab-test psql -U postgres -d postgres -c "select email, plan, trial_ends_at from auth.users join profiles on auth.users.id = profiles.id where email like '%phase7test%';"
```

Expected: 1 row, `plan='trial'`, `trial_ends_at` ≈ 14 days from now.

- [ ] **Step 7: Cleanup test user**

```bash
docker exec supabase-db-speaklab-test psql -U postgres -d postgres -c "delete from auth.users where email like '%phase7test%';"
```

Expected: `DELETE 1`.

---

### Task 7: End-to-end signup test trên speaklab.vn (PROD)

- [ ] **Step 1: Restart prod auth**

```bash
cd "/Volumes/Server SSD/speaklab-supabase/docker"
docker compose restart auth
sleep 10
```

- [ ] **Step 2: Verify SMTP loaded**

```bash
docker logs supabase-auth-speaklab --tail 20 | grep -iE "smtp|mailer"
```

Expected: SMTP config loaded, no errors.

- [ ] **Step 3: Sign up từ speaklab.vn**

Mở browser, vào `https://speaklab.vn/signup`:
- Tên: `Phase7 Prod`
- Email: `dinhhuynhba.work+phase7prod@gmail.com`
- Mật khẩu: `TestPass123!`
- Submit

Expected: redirect `/auth/check-email`.

- [ ] **Step 4: Check inbox**

Expected email:
- From: `SpeakLab.vn <speaklab.vietnam@gmail.com>` (no `(Test)`)
- Subject: `Xác nhận email — SpeakLab.vn` (no `[TEST]`)
- Same branding

- [ ] **Step 5: Click confirm + onboarding**

Same as Task 6 Step 4-5, on `https://speaklab.vn`.

- [ ] **Step 6: Verify + cleanup**

```bash
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "select email, plan from auth.users join profiles on auth.users.id = profiles.id where email like '%phase7prod%';"
docker exec supabase-db-speaklab psql -U postgres -d postgres -c "delete from auth.users where email like '%phase7prod%';"
```

Expected: 1 row before delete, `DELETE 1`.

---

### Task 8: Update spec + README + final summary

**Files:**
- Modify: `/Users/server/Downloads/Speaklab.vn/docs/superpowers/specs/2026-04-29-speaklab-design.md`
- Modify: `~/Documents/speaklab/README.md`

- [ ] **Step 1: Update main spec**

Edit `/Users/server/Downloads/Speaklab.vn/docs/superpowers/specs/2026-04-29-speaklab-design.md`. Find Section 11 "Implementation Phases" — append after Phase 6 bullet:

```
7. **Phase 7 — SMTP + Signup Flow** ✅ **DONE 2026-05-16** — resurrected speaklab dedicated Supabase stack (11 containers, skip debug profile), Gmail SMTP via speaklab.vietnam@gmail.com (App Password), 4 SpeakLab-branded email templates (confirmation/recovery/email-change/invite) host trên speaklab.vn/auth-templates/, end-to-end signup verified trên test + prod, isolation từ tunganhielts maintained.
```

- [ ] **Step 2: Update README** (on main worktree)

Append to `~/Documents/speaklab/README.md` (after existing "Operations" section):

```markdown

### Email (Auth)
- Sender: `speaklab.vietnam@gmail.com` via Gmail SMTP (App Password)
- Templates: `public/auth-templates/{confirmation,recovery,email-change,invite}.html`
- Subjects: "Xác nhận email — SpeakLab.vn" (prod), "[TEST] ..." (test env)
- Auth stack: `/Volumes/Server SSD/speaklab-supabase/docker/` (dedicated, 11 containers)
- Test stack: `/Volumes/Server SSD/supabase/docker-test/` (shared templates URL, different sender display name)

Restart Auth after env changes:
\`docker compose -f "/Volumes/Server SSD/speaklab-supabase/docker/docker-compose.yml" restart auth\`
```

- [ ] **Step 3: Commit on main + propagate to develop**

```bash
cd ~/Documents/speaklab
git checkout main
git add README.md
git commit -m "docs(auth): Phase 7 email/SMTP setup in Operations section"
git push origin main

git checkout develop
git merge main --no-ff -m "merge: Phase 7 README updates into develop"
git push origin develop
git checkout main
```

- [ ] **Step 4: Final summary**

```bash
echo "============================="
echo "🎉 PHASE 7 COMPLETE — SIGNUP WORKS"
echo "============================="
echo "Sender    : speaklab.vietnam@gmail.com"
echo "Templates : https://speaklab.vn/auth-templates/{confirmation,recovery,email-change,invite}.html"
echo "Prod Auth : Kong @ localhost:8200 → api.speaklab.vn"
echo "Test Auth : Kong @ localhost:8100 → api-test.speaklab.vn"
echo ""
echo "Verified flows:"
echo "  - Signup test.speaklab.vn → email [TEST] → confirm → onboarding → home ✅"
echo "  - Signup speaklab.vn      → email branded → confirm → onboarding → home ✅"
echo ""
docker ps --filter "name=-speaklab$" --format "{{.Names}}: {{.Status}}" | head -15
```

---

## Phase 7 Done — what's next

**Phase 8+ (defer)**:
- Stripe/VNPay auto-payment integration
- Custom domain sender `noreply@speaklab.vn` (Google Workspace) + DNS SPF/DKIM/DMARC
- Social login (Google/Facebook OAuth)
- Bot CAPTCHA cho signup
- Sentry error tracking + Plausible analytics
- Email click-tracking
- Reset trial UI cho admin
- Module "Giao tiếp" (product line mới)

## Out of scope for Phase 7

Documented trong spec Section 6. Tóm tắt: no social login, no magic link, no SMS, no custom domain sender, no auth.users migration, no DMARC, no click tracking, no CAPTCHA.
