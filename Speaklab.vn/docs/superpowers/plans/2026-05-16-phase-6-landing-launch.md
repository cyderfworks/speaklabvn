# SpeakLab.vn — Phase 6 Landing + Pricing + Launch Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development. Steps use checkbox (`- [ ]`) syntax.

**Goal:** Ship landing page `/` (từ mockup `00-landing.html`), full pricing page với giá 79k/tháng, SEO assets (meta tags, robots, sitemap, structured data), và launch ops (pg_dump backup, log rotation, smoke test).

**Architecture:** Convert mockup HTML → 9 Server Components dưới `src/components/landing/`. Header điều kiện theo auth state. Pricing page rewrite stub Phase 5 thành full feature table + 7-câu FAQ. SEO qua Next.js `generateMetadata` + `sitemap.ts` + static `robots.txt`. Launch ops qua shell scripts + crontab + UptimeRobot (user setup).

**Tech additions:** none — Next.js 16 native metadata + sitemap APIs.

**Spec:** `docs/superpowers/specs/2026-05-16-phase-6-landing-launch-design.md` (9 sections, approved 2026-05-16).

**Workflow:** Tất cả commit trên `develop` branch, deploy `test.speaklab.vn` verify, sau đó merge `main`, deploy prod.

**Phase 6 Definition of Done:**
- ✅ `speaklab.vn/` render 9 component (header, hero, features, how-it-works, dashboard-preview, pricing-section, testimonials, cta-final, footer)
- ✅ `speaklab.vn/pricing` render 3-tier card + feature comparison + 7 FAQ + JSON-LD FAQPage
- ✅ Logged-in user thấy "Vào Dashboard" thay vì "Đăng ký"
- ✅ `speaklab.vn/sitemap.xml` valid XML 4 URLs
- ✅ `speaklab.vn/robots.txt` block authed paths
- ✅ Meta tags + OG image render đúng (verify qua `curl | grep`)
- ✅ JSON-LD Organization trên `/`, FAQPage trên `/pricing`
- ✅ `scripts/backup-speaklab.sh` chạy được, ghi file vào `/Volumes/Server SSD/supabase/backups/`
- ✅ pm2-logrotate installed cho cả prod + test
- ✅ Crontab daily backup 3am
- ✅ README cập nhật workflow develop→test→main→prod + restore template
- ✅ Smoke test: 4 routes 200, meta tags present, JSON-LD valid

---

### Task 1: Branch setup + scope folder

**Files:** create folder `src/components/landing/` trên develop.

- [ ] **Step 1: Switch to develop worktree**

```bash
cd ~/Documents/speaklab-test
git status
git pull origin develop
```

Expected: clean working tree on `develop`. All Phase 5 code present.

- [ ] **Step 2: Create empty folder for landing components**

```bash
mkdir -p ~/Documents/speaklab-test/src/components/landing
echo "// Phase 6 landing components" > ~/Documents/speaklab-test/src/components/landing/.gitkeep
```

- [ ] **Step 3: Initial commit on develop**

```bash
cd ~/Documents/speaklab-test
git add src/components/landing/.gitkeep
git commit -m "chore(landing): scaffold folder for Phase 6 components"
```

(Push happens at end via Task 10 deploy.)

---

### Task 2: Landing Header (conditional nav)

**Files:**
- Create: `~/Documents/speaklab-test/src/components/landing/header.tsx`

- [ ] **Step 1: Write Header**

```tsx
import Link from "next/link";
import { createClient } from "@/lib/supabase/server";

export async function LandingHeader() {
  const supabase = await createClient();
  const { data: { user } } = await supabase.auth.getUser();

  return (
    <header className="sticky top-0 z-40 bg-white/80 backdrop-blur border-b border-slate-100">
      <div className="max-w-6xl mx-auto px-6 py-4 flex items-center justify-between">
        <Link href="/" className="inline-flex items-center gap-2">
          <span className="w-10 h-10 rounded-lg bg-gradient-to-br from-brand-violet to-brand-teal flex items-center justify-center overflow-hidden">
            <img
              src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png"
              alt="SpeakLab"
              className="w-7 h-7 object-contain"
            />
          </span>
          <span className="text-xl font-bold text-brand-navy">SpeakLab</span>
        </Link>

        <nav className="flex items-center gap-3 text-sm">
          <Link href="/pricing" className="text-slate-600 hover:text-brand-violet font-medium hidden sm:inline">
            Bảng giá
          </Link>
          {user ? (
            <Link
              href="/home"
              className="bg-brand-violet text-white font-semibold px-4 py-2 rounded-lg hover:bg-brand-violet/90"
            >
              Vào Dashboard →
            </Link>
          ) : (
            <>
              <Link href="/signin" className="text-slate-600 hover:text-brand-violet font-medium">
                Đăng nhập
              </Link>
              <Link
                href="/signup"
                className="bg-brand-violet text-white font-semibold px-4 py-2 rounded-lg hover:bg-brand-violet/90"
              >
                Đăng ký free
              </Link>
            </>
          )}
        </nav>
      </div>
    </header>
  );
}
```

- [ ] **Step 2: Type-check**

```bash
cd ~/Documents/speaklab-test
pnpm exec tsc --noEmit
```

Expected: clean.

- [ ] **Step 3: Commit**

```bash
cd ~/Documents/speaklab-test
git add src/components/landing/header.tsx
git commit -m "feat(landing): Header component with conditional nav (logged-in vs anon)"
```

---

### Task 3: Hero, Features, HowItWorks components

**Files:**
- Create: `~/Documents/speaklab-test/src/components/landing/hero.tsx`
- Create: `~/Documents/speaklab-test/src/components/landing/features.tsx`
- Create: `~/Documents/speaklab-test/src/components/landing/how-it-works.tsx`

- [ ] **Step 1: Write Hero**

Create `~/Documents/speaklab-test/src/components/landing/hero.tsx`:

```tsx
import Link from "next/link";

export function Hero() {
  return (
    <section className="bg-gradient-to-br from-slate-50 to-violet-50/30">
      <div className="max-w-6xl mx-auto px-6 py-20 md:py-28 text-center">
        <div className="inline-flex items-center gap-2 bg-violet-100 text-brand-violet px-4 py-1.5 rounded-full text-xs font-bold uppercase tracking-wide mb-6">
          🎙 Đề mới hàng tháng — AI chấm 4 tiêu chí band
        </div>
        <h1 className="text-4xl md:text-6xl font-bold text-brand-navy leading-tight mb-6">
          Luyện <span className="text-brand-violet">IELTS Speaking</span><br />
          với giáo viên AI 24/7
        </h1>
        <p className="text-lg md:text-xl text-slate-600 max-w-2xl mx-auto mb-8">
          Sample Band 6/7/8, ghi âm + AI chấm Fluency · Lexical · Grammar · Pronunciation,
          Mock Test mô phỏng đúng định dạng thi thật.
        </p>
        <div className="flex flex-col sm:flex-row gap-3 justify-center">
          <Link
            href="/signup"
            className="bg-brand-violet text-white font-semibold px-8 py-3.5 rounded-xl text-base hover:bg-brand-violet/90 shadow-lg"
          >
            Bắt đầu dùng thử 14 ngày →
          </Link>
          <Link
            href="#features"
            className="bg-white text-brand-navy font-semibold px-8 py-3.5 rounded-xl text-base border-2 border-slate-200 hover:border-brand-violet"
          >
            Xem tính năng
          </Link>
        </div>
        <p className="text-xs text-slate-500 mt-4">
          Không cần thẻ tín dụng · Hủy bất kỳ lúc nào
        </p>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Write Features**

Create `~/Documents/speaklab-test/src/components/landing/features.tsx`:

```tsx
const FEATURES = [
  { icon: "🤖", title: "AI chấm 4 tiêu chí", body: "Fluency · Lexical · Grammar · Pronunciation. Highlight lỗi inline, suggest từ band 7+." },
  { icon: "📚", title: "Sample Band 6/7/8", body: "Cùng 1 câu hỏi, 3 sample khác level. Thấy rõ vocab + cấu trúc cần nâng cấp." },
  { icon: "🎯", title: "Mock Test Full", body: "Part 1 + Part 2 cue card + Part 3 đúng format thi thật. 9 câu liên tiếp + chấm tổng hợp." },
  { icon: "📅", title: "Đề mới hàng tháng", body: "Forecast theo kỳ thi sắp tới. Badge MỚI THÁNG X cho câu hỏi mới." },
  { icon: "🗣", title: "Pronunciation feedback", body: "AI nghe trực tiếp audio, tô đỏ từ phát âm sai, có audio mẫu để nhại theo." },
  { icon: "📊", title: "Dashboard tiến độ", body: "Streak ngày luyện, band ring, AI Insights bài tập đề xuất dựa trên lỗi lặp." },
];

export function Features() {
  return (
    <section id="features" className="py-20 md:py-24">
      <div className="max-w-6xl mx-auto px-6">
        <div className="text-center mb-12">
          <h2 className="text-3xl md:text-4xl font-bold text-brand-navy mb-3">
            Mọi thứ bạn cần để chinh phục band điểm
          </h2>
          <p className="text-slate-600 max-w-xl mx-auto">
            Không chỉ là luyện đề — đây là AI giáo viên cá nhân theo bạn từ Band 5 lên 7+.
          </p>
        </div>
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6">
          {FEATURES.map((f) => (
            <div
              key={f.title}
              className="bg-white border border-slate-200 rounded-2xl p-6 hover:border-brand-violet hover:shadow-lg transition-all"
            >
              <div className="text-4xl mb-3">{f.icon}</div>
              <h3 className="font-bold text-brand-navy mb-2 text-lg">{f.title}</h3>
              <p className="text-sm text-slate-600 leading-relaxed">{f.body}</p>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
```

- [ ] **Step 3: Write HowItWorks**

Create `~/Documents/speaklab-test/src/components/landing/how-it-works.tsx`:

```tsx
const STEPS = [
  { n: 1, title: "Đăng ký + onboarding 5 bước", body: "Cho biết mục tiêu band, ngày thi, thời gian luyện/ngày. AI tự lập bài tập hôm nay." },
  { n: 2, title: "Luyện đề + ghi âm",            body: "Chọn câu hỏi, đọc sample Band 7, bấm 🎙 để nói. AI chấm + sửa lỗi trong 15 giây." },
  { n: 3, title: "Mock Test mô phỏng",           body: "Khi sẵn sàng, làm Mock Test full Part 1+2+3 như thi thật. Nhận band tổng hợp." },
];

export function HowItWorks() {
  return (
    <section className="bg-slate-50 py-20 md:py-24">
      <div className="max-w-6xl mx-auto px-6">
        <div className="text-center mb-12">
          <h2 className="text-3xl md:text-4xl font-bold text-brand-navy mb-3">
            3 bước, nói tự tin trong 14 ngày
          </h2>
        </div>
        <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
          {STEPS.map((s) => (
            <div key={s.n} className="bg-white rounded-2xl p-6 border border-slate-200 relative">
              <div className="w-12 h-12 rounded-full bg-gradient-to-br from-brand-violet to-brand-teal text-white font-bold text-xl flex items-center justify-center mb-4">
                {s.n}
              </div>
              <h3 className="font-bold text-brand-navy mb-2 text-lg">{s.title}</h3>
              <p className="text-sm text-slate-600 leading-relaxed">{s.body}</p>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
```

- [ ] **Step 4: Type-check**

```bash
cd ~/Documents/speaklab-test
pnpm exec tsc --noEmit
```

Expected: clean.

- [ ] **Step 5: Commit**

```bash
cd ~/Documents/speaklab-test
git add src/components/landing/hero.tsx src/components/landing/features.tsx src/components/landing/how-it-works.tsx
git commit -m "feat(landing): Hero + Features (6 cards) + HowItWorks (3 steps)"
```

---

### Task 4: DashboardPreview, Testimonials, CTAFinal, Footer

**Files:**
- Create: `~/Documents/speaklab-test/src/components/landing/dashboard-preview.tsx`
- Create: `~/Documents/speaklab-test/src/components/landing/testimonials.tsx`
- Create: `~/Documents/speaklab-test/src/components/landing/cta-final.tsx`
- Create: `~/Documents/speaklab-test/src/components/landing/footer.tsx`

- [ ] **Step 1: Write DashboardPreview**

```tsx
export function DashboardPreview() {
  return (
    <section className="py-20 md:py-24">
      <div className="max-w-6xl mx-auto px-6">
        <div className="text-center mb-10">
          <h2 className="text-3xl md:text-4xl font-bold text-brand-navy mb-3">
            Dashboard sạch · feedback rõ · không phân tâm
          </h2>
          <p className="text-slate-600 max-w-xl mx-auto">
            Mỗi lần luyện xong, bạn thấy ngay band tăng/giảm, lỗi lặp lại 7 ngày, và bài tập đề xuất.
          </p>
        </div>
        <div className="bg-gradient-to-br from-indigo-900 to-indigo-950 rounded-3xl p-6 md:p-10 shadow-2xl">
          <div className="bg-white rounded-2xl p-6 md:p-8">
            <div className="grid grid-cols-1 md:grid-cols-3 gap-4 mb-6">
              <div className="bg-violet-50 rounded-xl p-4">
                <div className="text-xs text-violet-700 font-semibold uppercase tracking-wide mb-1">Streak</div>
                <div className="text-3xl font-bold text-brand-navy">⚡ 7 ngày</div>
              </div>
              <div className="bg-teal-50 rounded-xl p-4">
                <div className="text-xs text-teal-700 font-semibold uppercase tracking-wide mb-1">Band hiện tại</div>
                <div className="text-3xl font-bold text-brand-navy">6.5</div>
              </div>
              <div className="bg-rose-50 rounded-xl p-4">
                <div className="text-xs text-rose-700 font-semibold uppercase tracking-wide mb-1">Còn lại</div>
                <div className="text-3xl font-bold text-brand-navy">23 ngày</div>
              </div>
            </div>
            <div className="bg-gradient-to-r from-teal-100 to-lime-100 rounded-xl p-5 border border-teal-200">
              <div className="font-bold text-teal-900 mb-2">🤖 AI Insights · 4 bài luyện đề xuất</div>
              <ul className="text-sm text-teal-900 space-y-1.5">
                <li>• Lỗi grammar lặp: <b>"used to"</b> trong 3 lần gần nhất → luyện câu Hometown.</li>
                <li>• Pronunciation: âm /θ/ vẫn còn yếu → 5 phút shadowing audio mẫu.</li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Write Testimonials**

```tsx
const TESTIMONIALS = [
  { name: "Minh Anh", role: "Sinh viên năm 3, mục tiêu 7.0", band: "5.5 → 6.5",
    quote: "Sample Band 6/7/8 cho thấy rõ vocab cần lên. Trước mình chỉ biết answer dài là tốt, giờ biết cấu trúc đoạn 4 phần đúng kiểu band 7." },
  { name: "Quốc Bảo", role: "Đi làm, thi IELTS để định cư", band: "5.5 → 6.5",
    quote: "Mock Test giống thi thật. Lần đầu làm xong nhận 5.5, sốc thật nhưng feedback chi tiết — sau 3 tuần lên 6.5." },
  { name: "Hà My", role: "Học viên trung tâm, luyện thêm tại nhà", band: "6.0 → 7.0",
    quote: "Pronunciation feedback cứu mình. /θ/ /ð/ phát âm sai 5 năm không ai chỉ. Nghe AI tô đỏ + audio mẫu, 2 tuần fix được." },
];

export function Testimonials() {
  return (
    <section className="bg-slate-50 py-20 md:py-24">
      <div className="max-w-6xl mx-auto px-6">
        <div className="text-center mb-12">
          <h2 className="text-3xl md:text-4xl font-bold text-brand-navy mb-3">
            Người Việt thi IELTS — đã dùng và tăng band
          </h2>
        </div>
        <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
          {TESTIMONIALS.map((t) => (
            <div key={t.name} className="bg-white rounded-2xl p-6 border border-slate-200">
              <div className="text-brand-violet font-bold mb-3">{t.band}</div>
              <p className="text-sm text-slate-700 leading-relaxed mb-4 italic">"{t.quote}"</p>
              <div className="border-t border-slate-100 pt-3">
                <div className="font-semibold text-brand-navy text-sm">{t.name}</div>
                <div className="text-xs text-slate-500">{t.role}</div>
              </div>
            </div>
          ))}
        </div>
        <p className="text-xs text-slate-400 text-center mt-8 italic">
          Tên + chi tiết đã thay đổi để bảo vệ quyền riêng tư. Trải nghiệm có thể khác nhau.
        </p>
      </div>
    </section>
  );
}
```

- [ ] **Step 3: Write CTAFinal**

```tsx
import Link from "next/link";

export function CtaFinal() {
  return (
    <section className="py-20 md:py-24">
      <div className="max-w-3xl mx-auto px-6 text-center">
        <h2 className="text-3xl md:text-5xl font-bold text-brand-navy mb-4">
          Sẵn sàng nói tiếng Anh tự tin?
        </h2>
        <p className="text-lg text-slate-600 mb-8">
          14 ngày dùng thử full tính năng. Không cần thẻ tín dụng.
        </p>
        <Link
          href="/signup"
          className="inline-block bg-gradient-to-r from-brand-violet to-brand-teal text-white font-bold px-10 py-4 rounded-2xl text-lg shadow-xl hover:opacity-95"
        >
          Bắt đầu ngay — Miễn phí →
        </Link>
      </div>
    </section>
  );
}
```

- [ ] **Step 4: Write Footer**

```tsx
import Link from "next/link";

export function Footer() {
  return (
    <footer className="bg-brand-navy text-slate-300 py-12">
      <div className="max-w-6xl mx-auto px-6 grid grid-cols-2 md:grid-cols-4 gap-6 text-sm">
        <div className="col-span-2 md:col-span-1">
          <div className="inline-flex items-center gap-2 mb-3">
            <span className="w-9 h-9 rounded-lg bg-gradient-to-br from-brand-violet to-brand-teal flex items-center justify-center overflow-hidden">
              <img
                src="https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png"
                alt="SpeakLab"
                className="w-6 h-6 object-contain"
              />
            </span>
            <span className="text-lg font-bold text-white">SpeakLab.vn</span>
          </div>
          <p className="text-xs text-slate-400 leading-relaxed">
            Luyện IELTS Speaking với AI cho người Việt. Đề mới hàng tháng.
          </p>
        </div>
        <div>
          <div className="font-semibold text-white mb-3">Sản phẩm</div>
          <ul className="space-y-2">
            <li><Link href="/pricing" className="hover:text-white">Bảng giá</Link></li>
            <li><Link href="/signup" className="hover:text-white">Đăng ký</Link></li>
            <li><Link href="/signin" className="hover:text-white">Đăng nhập</Link></li>
          </ul>
        </div>
        <div>
          <div className="font-semibold text-white mb-3">Hỗ trợ</div>
          <ul className="space-y-2">
            <li><a href="mailto:nttung.182@gmail.com" className="hover:text-white">Email</a></li>
          </ul>
        </div>
        <div>
          <div className="font-semibold text-white mb-3">Pháp lý</div>
          <p className="text-xs text-slate-400 leading-relaxed">
            Đề tham khảo từ cộng đồng. Sample sinh bằng AI. Liên hệ takedown qua email.
          </p>
        </div>
      </div>
      <div className="max-w-6xl mx-auto px-6 mt-8 pt-6 border-t border-slate-700 text-xs text-slate-500">
        © 2026 SpeakLab.vn · Made in Vietnam
      </div>
    </footer>
  );
}
```

- [ ] **Step 5: Type-check + commit**

```bash
cd ~/Documents/speaklab-test
pnpm exec tsc --noEmit
git add src/components/landing/dashboard-preview.tsx src/components/landing/testimonials.tsx src/components/landing/cta-final.tsx src/components/landing/footer.tsx
git commit -m "feat(landing): DashboardPreview + Testimonials + CTAFinal + Footer"
```

---

### Task 5: PricingSection (landing rút gọn)

**Files:**
- Create: `~/Documents/speaklab-test/src/components/landing/pricing-section.tsx`

- [ ] **Step 1: Write PricingSection**

```tsx
import Link from "next/link";

const TIERS = [
  {
    name: "Free", price: "0đ", note: "Mãi mãi",
    features: ["5 câu/ngày", "Chỉ Part 1", "Sample Band 7 cơ bản", "Không AI chấm"],
    cta: { label: "Đăng ký free", href: "/signup", style: "outline" as const },
  },
  {
    name: "Trial 14 ngày", price: "0đ", note: "Full tính năng",
    features: ["Unlimited 14 ngày", "Mode Học + Thi thử", "Mock Test Full", "Sample Band 6/7/8"],
    cta: { label: "Dùng thử ngay", href: "/signup", style: "primary" as const },
    highlight: true,
  },
  {
    name: "Premium", price: "79.000đ", note: "mỗi tháng",
    features: ["Unlimited (soft 20/ngày)", "Mind map ý tưởng", "Câu tự thêm", "Pronunciation feedback"],
    cta: { label: "Nâng cấp", href: "/pricing", style: "outline" as const },
  },
];

export function PricingSection() {
  return (
    <section className="py-20 md:py-24">
      <div className="max-w-6xl mx-auto px-6">
        <div className="text-center mb-12">
          <h2 className="text-3xl md:text-4xl font-bold text-brand-navy mb-3">
            Bắt đầu free, nâng cấp khi sẵn sàng
          </h2>
          <p className="text-slate-600 max-w-xl mx-auto">
            Trial 14 ngày không cần thẻ. Hết trial rớt về Free, không tự động charge.
          </p>
        </div>
        <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
          {TIERS.map((t) => (
            <div
              key={t.name}
              className={`rounded-2xl p-6 ${
                t.highlight
                  ? "bg-gradient-to-br from-brand-violet to-brand-teal text-white shadow-2xl md:scale-105"
                  : "bg-white border border-slate-200"
              }`}
            >
              {t.highlight && (
                <div className="inline-block bg-white/20 text-white text-xs font-bold uppercase tracking-wide px-3 py-1 rounded-full mb-3">
                  Phổ biến nhất
                </div>
              )}
              <h3 className={`font-bold text-xl mb-1 ${t.highlight ? "text-white" : "text-brand-navy"}`}>
                {t.name}
              </h3>
              <div className={`text-4xl font-bold mb-1 ${t.highlight ? "text-white" : "text-brand-navy"}`}>
                {t.price}
              </div>
              <div className={`text-xs mb-5 ${t.highlight ? "text-white/80" : "text-slate-500"}`}>
                {t.note}
              </div>
              <ul className={`space-y-2 mb-6 text-sm ${t.highlight ? "text-white/95" : "text-slate-700"}`}>
                {t.features.map((f) => (
                  <li key={f} className="flex items-start gap-2">
                    <span>✓</span><span>{f}</span>
                  </li>
                ))}
              </ul>
              <Link
                href={t.cta.href}
                className={`block text-center font-semibold py-2.5 rounded-lg ${
                  t.cta.style === "primary"
                    ? "bg-white text-brand-violet"
                    : t.highlight
                    ? "bg-white/20 text-white hover:bg-white/30"
                    : "border-2 border-brand-violet text-brand-violet hover:bg-brand-violet hover:text-white"
                }`}
              >
                {t.cta.label}
              </Link>
            </div>
          ))}
        </div>
        <div className="text-center mt-8">
          <Link href="/pricing" className="text-brand-violet hover:underline text-sm font-semibold">
            Xem so sánh chi tiết →
          </Link>
        </div>
      </div>
    </section>
  );
}
```

- [ ] **Step 2: Type-check + commit**

```bash
cd ~/Documents/speaklab-test
pnpm exec tsc --noEmit
git add src/components/landing/pricing-section.tsx
git commit -m "feat(landing): PricingSection 3-tier rút gọn"
```

---

### Task 6: Wire landing in `src/app/page.tsx` + metadata + JSON-LD

**Files:**
- Modify (overwrite): `~/Documents/speaklab-test/src/app/page.tsx`

- [ ] **Step 1: Read current `page.tsx`**

```bash
cat ~/Documents/speaklab-test/src/app/page.tsx
```

Note current content for the commit message context.

- [ ] **Step 2: Overwrite as landing**

```tsx
import { Metadata } from "next";
import { LandingHeader } from "@/components/landing/header";
import { Hero } from "@/components/landing/hero";
import { Features } from "@/components/landing/features";
import { HowItWorks } from "@/components/landing/how-it-works";
import { DashboardPreview } from "@/components/landing/dashboard-preview";
import { PricingSection } from "@/components/landing/pricing-section";
import { Testimonials } from "@/components/landing/testimonials";
import { CtaFinal } from "@/components/landing/cta-final";
import { Footer } from "@/components/landing/footer";

export const metadata: Metadata = {
  title: "SpeakLab.vn — Luyện IELTS Speaking với AI · Đề mới hàng tháng",
  description:
    "Luyện IELTS Speaking online với AI chấm 4 tiêu chí band, sample Band 6/7/8, Mock Test full format. Đề mới cập nhật mỗi tháng. Dùng thử 14 ngày miễn phí.",
  openGraph: {
    title: "SpeakLab.vn — Luyện IELTS Speaking với AI",
    description:
      "AI chấm 4 tiêu chí band IELTS, sample Band 6/7/8, Mock Test mô phỏng thi thật.",
    url: "https://speaklab.vn/",
    siteName: "SpeakLab",
    images: [{ url: "/og-image.png", width: 1200, height: 630 }],
    locale: "vi_VN",
    type: "website",
  },
  twitter: { card: "summary_large_image" },
  alternates: { canonical: "https://speaklab.vn/" },
};

const ORG_LD = {
  "@context": "https://schema.org",
  "@type": "Organization",
  name: "SpeakLab.vn",
  url: "https://speaklab.vn",
  logo: "https://speaklab.vn/og-image.png",
};

export default async function LandingPage() {
  return (
    <>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{ __html: JSON.stringify(ORG_LD) }}
      />
      <LandingHeader />
      <main>
        <Hero />
        <Features />
        <HowItWorks />
        <DashboardPreview />
        <PricingSection />
        <Testimonials />
        <CtaFinal />
      </main>
      <Footer />
    </>
  );
}
```

- [ ] **Step 3: Type-check + build**

```bash
cd ~/Documents/speaklab-test
pnpm exec tsc --noEmit
pnpm build 2>&1 | tail -25
```

Expected: build succeeds; route listing shows `/` (likely `ƒ` dynamic because of auth.getUser).

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab-test
git add src/app/page.tsx
git commit -m "feat(landing): wire 9 components into / with metadata + Organization JSON-LD"
```

---

### Task 7: Full pricing page (`/pricing`)

**Files:**
- Modify (overwrite): `~/Documents/speaklab-test/src/app/pricing/page.tsx`

- [ ] **Step 1: Read current stub**

```bash
cat ~/Documents/speaklab-test/src/app/pricing/page.tsx
```

This is the Phase 5 "coming soon" stub. Overwrite.

- [ ] **Step 2: Overwrite with full version**

```tsx
import { Metadata } from "next";
import Link from "next/link";
import { LandingHeader } from "@/components/landing/header";
import { Footer } from "@/components/landing/footer";

export const metadata: Metadata = {
  title: "Gói trả phí · SpeakLab.vn",
  description:
    "So sánh gói Free / Trial 14 ngày / Premium 79.000đ/tháng. Unlimited AI chấm, Mock Test Full, Câu tự thêm. Hoàn tiền 7 ngày.",
  openGraph: {
    title: "Gói trả phí · SpeakLab.vn",
    description: "Premium 79.000đ/tháng · Trial 14 ngày miễn phí · Hoàn tiền 7 ngày.",
    url: "https://speaklab.vn/pricing",
    siteName: "SpeakLab",
    images: [{ url: "/og-image.png", width: 1200, height: 630 }],
    locale: "vi_VN",
    type: "website",
  },
  twitter: { card: "summary_large_image" },
  alternates: { canonical: "https://speaklab.vn/pricing" },
};

const FAQ = [
  { q: "Trial 14 ngày có cần thẻ tín dụng không?",
    a: "Không. Bạn chỉ đăng ký email + mật khẩu, tự động được Trial 14 ngày full tính năng." },
  { q: "Hết trial thì sao?",
    a: "Tài khoản tự rớt về Free plan (5 câu/ngày, chỉ Part 1). Không tính phí, không charge thẻ. Bạn vẫn dùng được Mode Học cơ bản miễn phí." },
  { q: "Làm sao nâng cấp Premium?",
    a: "Click nút Nâng cấp ở dưới — sẽ mở email tới nttung.182@gmail.com. Mình reply hướng dẫn chuyển khoản trong 24h. Sau khi nhận tiền, mình kích hoạt Premium cho tài khoản bạn." },
  { q: "Có gói năm không?",
    a: "Hiện tại chỉ gói tháng 79.000đ. Khi có ≥10 user trả phí, sẽ mở gói năm (giảm ~20%)." },
  { q: "Hoàn tiền?",
    a: "Trong 7 ngày đầu nếu không hài lòng, hoàn 100%. Sau 7 ngày, không hoàn nửa tháng còn lại nhưng không tự động gia hạn." },
  { q: "Cancel cách nào?",
    a: "Email mình bảo huỷ, hoặc đơn giản hơn — không trả tháng kế, hết tháng tự động về Free plan." },
  { q: "Data của tôi có an toàn không?",
    a: "DB self-hosted trên Mac mini cá nhân, không bán/chia sẻ với bên thứ ba. Backup daily, giữ 14 ngày. Audio recording sẽ xoá sau 30 ngày để tiết kiệm storage." },
];

const FAQ_LD = {
  "@context": "https://schema.org",
  "@type": "FAQPage",
  mainEntity: FAQ.map((item) => ({
    "@type": "Question",
    name: item.q,
    acceptedAnswer: { "@type": "Answer", text: item.a },
  })),
};

const FEATURES_COMPARE = [
  { label: "Câu/ngày",                free: "5",      trial: "Unlimited", paid: "Unlimited (soft 20)" },
  { label: "Part 1",                  free: "✅",     trial: "✅",        paid: "✅" },
  { label: "Part 2 (cue card)",       free: "❌",     trial: "✅",        paid: "✅" },
  { label: "Part 3 (deep Q)",         free: "❌",     trial: "✅",        paid: "✅" },
  { label: "Sample Band 7",           free: "✅",     trial: "✅",        paid: "✅" },
  { label: "Sample Band 6 + Band 8",  free: "❌",     trial: "✅",        paid: "✅" },
  { label: "Mode Thi thử (AI chấm)",  free: "❌",     trial: "✅",        paid: "✅" },
  { label: "Mock Test Full (9 câu)",  free: "❌",     trial: "✅",        paid: "✅" },
  { label: "Câu tự thêm",             free: "❌",     trial: "✅",        paid: "✅" },
  { label: "Ghi âm",                  free: "❌",     trial: "✅",        paid: "✅" },
  { label: "Mind map ý tưởng",        free: "❌",     trial: "✅",        paid: "✅" },
  { label: "Pronunciation feedback",  free: "❌",     trial: "✅",        paid: "✅" },
];

const MAILTO =
  "mailto:nttung.182@gmail.com?subject=SpeakLab%20%E2%80%94%20N%C3%A2ng%20c%E1%BA%A5p%20Premium&body=Xin%20ch%C3%A0o%2C%20t%C3%B4i%20mu%E1%BB%91n%20n%C3%A2ng%20c%E1%BA%A5p%20g%C3%B3i%20Premium%2079k%2Fth%C3%A1ng.%20Mong%20nh%E1%BA%ADn%20h%C6%B0%E1%BB%9Bng%20d%E1%BA%ABn%20chuy%E1%BB%83n%20kho%E1%BA%A3n.%20C%E1%BA%A3m%20%C6%A1n%21";

export default function PricingPage() {
  return (
    <>
      <script
        type="application/ld+json"
        dangerouslySetInnerHTML={{ __html: JSON.stringify(FAQ_LD) }}
      />
      <LandingHeader />
      <main className="bg-slate-50">
        <section className="py-16 md:py-20 text-center">
          <div className="max-w-3xl mx-auto px-6">
            <h1 className="text-4xl md:text-5xl font-bold text-brand-navy mb-4">
              Bảng giá đơn giản, không bí mật
            </h1>
            <p className="text-lg text-slate-600">
              Trial 14 ngày không cần thẻ. Premium chỉ 79.000đ/tháng. Hoàn tiền 7 ngày.
            </p>
          </div>
        </section>

        <section className="pb-16">
          <div className="max-w-6xl mx-auto px-6 grid grid-cols-1 md:grid-cols-3 gap-6">
            <div className="bg-white rounded-2xl p-6 border border-slate-200">
              <h3 className="font-bold text-xl text-brand-navy mb-1">Free</h3>
              <div className="text-4xl font-bold text-brand-navy mb-1">0đ</div>
              <div className="text-xs text-slate-500 mb-5">Mãi mãi</div>
              <Link
                href="/signup"
                className="block text-center border-2 border-brand-violet text-brand-violet font-semibold py-2.5 rounded-lg hover:bg-brand-violet hover:text-white"
              >
                Đăng ký free
              </Link>
            </div>
            <div className="bg-gradient-to-br from-brand-violet to-brand-teal text-white rounded-2xl p-6 shadow-2xl md:scale-105">
              <div className="inline-block bg-white/20 text-white text-xs font-bold uppercase tracking-wide px-3 py-1 rounded-full mb-3">
                Phổ biến nhất
              </div>
              <h3 className="font-bold text-xl mb-1">Trial 14 ngày</h3>
              <div className="text-4xl font-bold mb-1">0đ</div>
              <div className="text-xs text-white/80 mb-5">Full tính năng × 14 ngày</div>
              <Link
                href="/signup"
                className="block text-center bg-white text-brand-violet font-semibold py-2.5 rounded-lg"
              >
                Bắt đầu dùng thử
              </Link>
            </div>
            <div className="bg-white rounded-2xl p-6 border-2 border-amber-200">
              <h3 className="font-bold text-xl text-brand-navy mb-1">Premium</h3>
              <div className="text-4xl font-bold text-brand-navy mb-1">79.000đ</div>
              <div className="text-xs text-slate-500 mb-5">mỗi tháng</div>
              <a
                href={MAILTO}
                className="block text-center bg-amber-500 text-white font-semibold py-2.5 rounded-lg hover:bg-amber-600"
              >
                Nâng cấp Premium
              </a>
            </div>
          </div>
        </section>

        <section className="pb-16">
          <div className="max-w-5xl mx-auto px-6">
            <h2 className="text-2xl font-bold text-brand-navy mb-6 text-center">So sánh chi tiết</h2>
            <div className="bg-white rounded-2xl border border-slate-200 overflow-hidden">
              <table className="w-full text-sm">
                <thead className="bg-slate-100 text-slate-700">
                  <tr>
                    <th className="text-left px-4 py-3 font-semibold">Tính năng</th>
                    <th className="text-center px-4 py-3 font-semibold">Free</th>
                    <th className="text-center px-4 py-3 font-semibold">Trial</th>
                    <th className="text-center px-4 py-3 font-semibold">Premium</th>
                  </tr>
                </thead>
                <tbody>
                  {FEATURES_COMPARE.map((row, i) => (
                    <tr key={row.label} className={i % 2 === 0 ? "bg-white" : "bg-slate-50"}>
                      <td className="px-4 py-3 text-brand-navy font-medium">{row.label}</td>
                      <td className="text-center px-4 py-3 text-slate-700">{row.free}</td>
                      <td className="text-center px-4 py-3 text-slate-700">{row.trial}</td>
                      <td className="text-center px-4 py-3 text-slate-700">{row.paid}</td>
                    </tr>
                  ))}
                </tbody>
              </table>
            </div>
          </div>
        </section>

        <section className="pb-20">
          <div className="max-w-3xl mx-auto px-6">
            <h2 className="text-2xl font-bold text-brand-navy mb-6 text-center">Câu hỏi thường gặp</h2>
            <div className="space-y-4">
              {FAQ.map((item) => (
                <details key={item.q} className="bg-white rounded-xl border border-slate-200 p-4">
                  <summary className="font-semibold text-brand-navy cursor-pointer">{item.q}</summary>
                  <p className="text-sm text-slate-600 mt-3 leading-relaxed">{item.a}</p>
                </details>
              ))}
            </div>
          </div>
        </section>
      </main>
      <Footer />
    </>
  );
}
```

- [ ] **Step 3: Type-check + build**

```bash
cd ~/Documents/speaklab-test
pnpm exec tsc --noEmit
pnpm build 2>&1 | tail -10
```

- [ ] **Step 4: Commit**

```bash
cd ~/Documents/speaklab-test
git add src/app/pricing/page.tsx
git commit -m "feat(pricing): full /pricing — 3-tier cards + 12-row compare table + 7 FAQ + JSON-LD"
```

---

### Task 8: SEO assets — robots.txt + sitemap.ts + OG image fallback

**Files:**
- Create: `~/Documents/speaklab-test/public/robots.txt`
- Create: `~/Documents/speaklab-test/src/app/sitemap.ts`
- (Optional) Create: `~/Documents/speaklab-test/public/og-image.png`

- [ ] **Step 1: Write `public/robots.txt`**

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

- [ ] **Step 2: Write `src/app/sitemap.ts`**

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

- [ ] **Step 3: OG image fallback**

```bash
cd ~/Documents/speaklab-test/public
if [ ! -f og-image.png ]; then
  curl -fsSL -o og-image.png \
    "https://raw.githubusercontent.com/microsoft/fluentui-emoji/main/assets/Microphone/3D/microphone_3d.png"
fi
ls -lh og-image.png
```

Expected: PNG present.

- [ ] **Step 4: Type-check + build**

```bash
cd ~/Documents/speaklab-test
pnpm exec tsc --noEmit
pnpm build 2>&1 | grep -E "(sitemap|robots)" | head -5
```

Expected: build output mentions `/sitemap.xml`.

- [ ] **Step 5: Commit**

```bash
cd ~/Documents/speaklab-test
git add public/robots.txt src/app/sitemap.ts public/og-image.png
git commit -m "feat(seo): robots.txt + sitemap.ts (4 URLs) + og-image placeholder"
```

---

### Task 9: Launch scripts — backup + log rotation + crontab + README

**Files (on `main` branch — `~/Documents/speaklab/`):**
- Create: `~/Documents/speaklab/scripts/backup-speaklab.sh`
- Modify: `~/Documents/speaklab/README.md`

- [ ] **Step 1: Write `scripts/backup-speaklab.sh`**

```bash
#!/usr/bin/env bash
set -euo pipefail

BACKUP_DIR="/Volumes/Server SSD/supabase/backups"
DATE=$(date +%F)
RETENTION_DAYS=14

if [ ! -d "$BACKUP_DIR" ]; then
  echo "Backup dir missing: $BACKUP_DIR" >&2
  exit 1
fi

CONTAINER=supabase-db-speaklab
if ! docker ps --format '{{.Names}}' | grep -q "^${CONTAINER}$"; then
  echo "Container $CONTAINER not running" >&2
  exit 1
fi

OUT="$BACKUP_DIR/speaklab-$DATE.sqlc"
docker exec "$CONTAINER" pg_dump -U postgres -d postgres -F c -f /tmp/dump.sqlc
docker cp "$CONTAINER":/tmp/dump.sqlc "$OUT"
docker exec "$CONTAINER" rm /tmp/dump.sqlc

find "$BACKUP_DIR" -name 'speaklab-*.sqlc' -type f -mtime "+${RETENTION_DAYS}" -delete

SIZE=$(du -h "$OUT" | awk '{print $1}')
echo "$(date '+%Y-%m-%d %H:%M:%S')  Backed up $OUT ($SIZE)"
```

```bash
chmod +x ~/Documents/speaklab/scripts/backup-speaklab.sh
```

- [ ] **Step 2: Smoke test backup**

```bash
cd ~/Documents/speaklab
./scripts/backup-speaklab.sh
ls -lh "/Volumes/Server SSD/supabase/backups/" | tail -3
```

Expected: 1 new `.sqlc` file with today's date, size > 0.

- [ ] **Step 3: Install PM2 log rotation**

```bash
pm2 install pm2-logrotate
pm2 set pm2-logrotate:max_size 10M
pm2 set pm2-logrotate:retain 7
pm2 set pm2-logrotate:compress true
pm2 save
```

- [ ] **Step 4: Add crontab entry**

```bash
crontab -l 2>/dev/null
```

If no existing backup entry, append:

```bash
(crontab -l 2>/dev/null; echo "0 3 * * * cd /Users/server/Documents/speaklab && ./scripts/backup-speaklab.sh >> /Users/server/.pm2/backup.log 2>&1") | crontab -
crontab -l | grep backup-speaklab
```

Expected: 1 matching line.

- [ ] **Step 5: Update README**

Append to `~/Documents/speaklab/README.md` (after existing "Deploy" section):

```markdown

## Operations

### Backup
Daily pg_dump cron 3am → `/Volumes/Server SSD/supabase/backups/speaklab-YYYY-MM-DD.sqlc`, giữ 14 ngày.

Manual: `./scripts/backup-speaklab.sh`

Restore:
```
docker cp /Volumes/Server\ SSD/supabase/backups/speaklab-2026-05-16.sqlc supabase-db-speaklab:/tmp/restore.sqlc
docker exec supabase-db-speaklab pg_restore -U postgres -d postgres --clean --if-exists /tmp/restore.sqlc
```

### Monitoring
- UptimeRobot ping `https://speaklab.vn/api/health` mỗi 5 phút → email alert.
- OpenAI dashboard hard cap $50/tháng.

### PM2 log rotation
`pm2-logrotate`: max 10MB × 7 files, compressed.

### Architecture
- Prod: Mac mini → PM2 `speaklab` (port 3000) → Next.js 16
- Test: same Mac mini → PM2 `speaklab-test` (port 3001) → Next.js 16
- DB: Supabase self-hosted Docker (prod + test stacks side-by-side)
- Tunnel: Cloudflared (homeserver tunnel) → routing per hostname

### Development workflow
```
git checkout develop && ... && git push origin develop
./scripts/deploy.sh test          # → test.speaklab.vn
# verify
git checkout main && git merge develop && git push origin main
./scripts/deploy.sh prod          # → speaklab.vn
```
```

- [ ] **Step 6: Commit on main**

```bash
cd ~/Documents/speaklab
git checkout main
git add scripts/backup-speaklab.sh README.md
git commit -m "feat(ops): daily backup script + README Operations section + log rotation"
```

- [ ] **Step 7: Push main + merge to develop**

```bash
cd ~/Documents/speaklab
git push origin main
git checkout develop
git merge main --no-ff -m "merge: ops scripts + README into develop"
git push origin develop
git checkout main
```

---

### Task 10: Deploy + final smoke test

**Files:** None.

- [ ] **Step 1: Deploy test env**

```bash
cd ~/Documents/speaklab
./scripts/deploy.sh test
```

Expected: pulls develop (now has all Phase 6 code), builds, restarts `speaklab-test`. Output: `[test] deployed.`

- [ ] **Step 2: Smoke test on test.speaklab.vn**

```bash
sleep 5
curl -sS -o /dev/null -w "test / : %{http_code}\n"           https://test.speaklab.vn/
curl -sS -o /dev/null -w "test /pricing: %{http_code}\n"     https://test.speaklab.vn/pricing
curl -sS -o /dev/null -w "test /sitemap.xml: %{http_code}\n" https://test.speaklab.vn/sitemap.xml
curl -sS -o /dev/null -w "test /robots.txt: %{http_code}\n"  https://test.speaklab.vn/robots.txt
echo "--- meta + JSON-LD ---"
curl -sSL https://test.speaklab.vn/        | grep -c 'og:image'
curl -sSL https://test.speaklab.vn/pricing | grep -c '79.000'
curl -sSL https://test.speaklab.vn/        | grep -c '"@type":"Organization"'
curl -sSL https://test.speaklab.vn/pricing | grep -c '"@type":"FAQPage"'
```

Expected: 4× 200; meta+LD counts ≥1 each (≥2 for `'79.000'`).

If any fail: `pm2 logs speaklab-test --lines 20 --nostream` + report BLOCKED.

- [ ] **Step 3: Visual check (manual)**

Open `https://test.speaklab.vn/` in browser, verify: Hero / 6 Features / 3 Steps / Dashboard preview / 3 Pricing cards (79.000đ) / 3 Testimonials / CTA cuối / Footer.

Then `https://test.speaklab.vn/pricing`: 3 cards / 12-row table / 7 FAQ accordions / "Nâng cấp Premium" → mailto.

- [ ] **Step 4: Deploy prod**

```bash
cd ~/Documents/speaklab
git checkout main
git merge develop --no-ff -m "merge: Phase 6 landing + pricing + SEO + ops into main"
git push origin main

./scripts/deploy.sh prod
```

Expected: `[prod] deployed.`

- [ ] **Step 5: Smoke test prod**

```bash
sleep 8
curl -sS -o /dev/null -w "prod / : %{http_code}\n"           https://speaklab.vn/
curl -sS -o /dev/null -w "prod /pricing: %{http_code}\n"     https://speaklab.vn/pricing
curl -sS -o /dev/null -w "prod /sitemap.xml: %{http_code}\n" https://speaklab.vn/sitemap.xml
curl -sS -o /dev/null -w "prod /robots.txt: %{http_code}\n"  https://speaklab.vn/robots.txt
curl -sSL https://speaklab.vn/        | grep -c 'og:image'
curl -sSL https://speaklab.vn/pricing | grep -c '79.000'
curl -sSL https://speaklab.vn/        | grep -c '"@type":"Organization"'
curl -sSL https://speaklab.vn/pricing | grep -c '"@type":"FAQPage"'
```

Expected: same pattern.

- [ ] **Step 6: Final summary**

```bash
echo "============================="
echo "🎉 PHASE 6 COMPLETE — LAUNCH READY"
echo "============================="
echo "Live      : https://speaklab.vn"
echo "Pricing   : https://speaklab.vn/pricing"
echo "Sitemap   : https://speaklab.vn/sitemap.xml"
echo "Test env  : https://test.speaklab.vn"
echo ""
echo "User TODO:"
echo "  1. Setup UptimeRobot → https://speaklab.vn/api/health"
echo "  2. Setup OpenAI hard cap \$50/month"
echo "  3. Replace public/og-image.png with proper 1200x630 design"
echo "  4. Run sudo pm2 startup if not done"
echo ""
git log --oneline | head -8
```

---

## Phase 6 Done — what's next

**Operational (user setup, no code):**
- UptimeRobot account + monitor URL
- OpenAI dashboard cap
- Proper OG image design (replace placeholder)
- Submit `https://speaklab.vn/sitemap.xml` to Google Search Console

**Phase 7+ (defer):**
- VNPay/MoMo auto-payment integration
- SMTP setup → fix `MAILER_AUTOCONFIRM=false` blocking signup flow
- Sentry error tracking
- Plausible/PostHog analytics
- Real video demo
- Content marketing blog

## Out of scope for Phase 6

Documented in spec Section 7. Tóm tắt: no video, no auto-payment, no observability, no analytics, no blog, no i18n, no status page, no admin reset-trial UI.
