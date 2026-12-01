# 03 — الواجهة الأمامية وتدفق البيانات (Frontend & State Management)

> **المصدر:** فحص مباشر — 2026-11-19

---

## الإطار والتوجيه

| التقنية | الإصدار |
|---------|---------|
| Next.js | 15.5 (App Router) |
| React | 19 |
| Tailwind CSS | v4 |
| TypeScript | 5.9 |

### الصفحات — 116 صفحة في 6 مجموعات

| المجموعة | العدد | المسارات |
|----------|-------|----------|
| `(auth)` | 4 | login, register, forgot-password, reset-password |
| `(dashboard)` | 37 | dashboard, catalog, study, planner, my-plan, review, knowledge, library, notes, memory, quiz-bank, exam-mode, projects, referrals, certificates, subscriptions, settings, profile, notifications, search, achievements, daily-tasks, my-paths... |
| `(subscribe)` | 5 | subscribe, checkout, payment-status, group, checkout-mock |
| `admin` | 49 | academy, content-builder, hesi-studio, payments, users, analytics, quizzes, challenges, knowledge-hub, settings, security, messages, referrals, certificates, support, vessels... |
| `eg/` + `sa/` | 6 | landing, story, subjects |
| `hub/` | 6 | مكتبة معرفة عامة (SEO): subject, topic, glossary, vs, comparison |
| `verify/` | 1 | التحقق من الشهادات |
| `pages/` | 1 | صفحات ثابتة |

---

## إدارة الحالة

### `apiFetch` (`lib/api.ts`) — الدالة المركزية

| الميزة | التفاصيل |
|--------|----------|
| **Browser URL** | `/api` (عبر Next.js rewrites) |
| **Server URL** | `SERVER_API_URL` (مطلق — `http://localhost:3001/api`) |
| **Auth** | `Authorization: Bearer` من localStorage + `credentials: 'include'` (httpOnly Cookie) |
| **401 Handling** | أول 401 مع توكن = الجلسة ماتت → redirect to `/login?error=session_expired&next=...` |
| **ECONNREFUSED** | رسالة صادقة: "مفيش اتصال بالسيرفر" — لا بيانات وهمية |
| **Cache** | `cache: 'no-store'` على كل الطلبات |
| **apiUpload** | رفع ملفات FormData (بدون Content-Type يدوي) |

### `shared-store.ts` — المخزن المشترك

- إعدادات المنصة من localStorage أو السيرفر
- `DEFAULT_SETTINGS`: name='هيسي', email, maintenanceMode=false
- لا بيانات ديمو وهمية — السيرفر هو المصدر الوحيد

### `realtime.ts` — Socket.IO Client

- اتصال موثق بتوكن المستخدم
- نفس الدومين `/realtime` أو `NEXT_PUBLIC_REALTIME_URL`
- localhost: مباشر على 3001
- e2b: اشتقاق تلقائي للعنوان

### `next-themes` — Dark/Light Mode

- سياسة "الليلي أولًا من جوه" — الطالب يفتح على dark افتراضيًا
- التسويق والأدمن نهاريين افتراضيًا
- سكربت ما قبل الرسم يمنع الوميض
- `localStorage` يحفظ الاختيار

---

## المكونات المشتركة — 229 مكوّن

| المجلد | العدد | الوظيفة |
|--------|-------|---------|
| `ui/` | 37 | button, card, input, badge, avatar, skeleton, progress, tabs, modal, textarea, switch, label, confirm-modal, feedback, icon-tile, stats-counter, faq-accordion, marquee, animated-list... |
| `vessels/` | 76 | مختبرات تفاعلية: circuits, chemistry, physics, biology, math, accounting, geology, CSG, deepzoom, mindmap, timeline... |
| `builder/` | 8 | باني المحتوى: lesson-board, smart-compile-wizard, vessel-editors, intent-box, annotations-editor, add-block-menu, hesi-readiness-panel, lesson-gateway |
| `landing/` | 7 | navbar, footer, background, video-player, scroll-collage, gap-heading, landing-video-player |
| `planner/` | 3 | quick-plan-modal, settings-modal, ReviewSlotGlassCard |
| `audio/` | 5 | music-player, floating-capsule, equalizer-bars, swipeable-sheet, audio-global-wrapper |
| `pomodoro/` | 2 | مؤقت بومودورو + موسيقى تركيز |
| `blocks/zen/` | 4 | تمارين تنفس واسترخاء |
| `hesi-lesson-curtain/` | 5 | ستارة هيسي الانتقالية + أصوات |
| `group/` | 2 | member-card, smart-fill-panel |
| `referrals/` | 1 | student-referrals-card |
| `subscribe/` | 1 | sticky-checkout-cta |
| `admin/` | 1 | table-block-editor |
| `analytics/` | 2 | clarity-script, scroll-and-behavior-tracker |
| `quiz/` | 1 | question-time-tracker |
| `docs/` | 1 | books-showcase-demo |
| جذر components/ | 60+ | Hesi, Mascot, Theme, Notifications, BottomNav, Support, WordPreview, VideoBlock, AnnotationNotes, ActivityRenderer, HesiBlockShell... |

---

## تدفق البيانات

```
المستخدم → صفحة Next.js (Client Component)
  → apiFetch('/api/...')
    → Next.js Rewrites → NestJS API
      → Guards (Throttler → Maintenance → JWT → Roles)
        → Controller → Service → Prisma → PostgreSQL
      ← Response (JSON)
    ← apiFetch يعالج الأخطاء (401 → login, ECONNREFUSED → رسالة صادقة)
  ← setState → re-render
```

### Realtime Flow

```
المستخدم → Socket.IO Client (realtime.ts)
  → NestJS WebSocket Gateway (realtime.gateway.ts)
    → JWT verification + Origin allowlist
      → Redis Pub/Sub (distributed)
        ← أحداث: subscription:expired, notification, payment...
```

---

## الاختبارات

- **129 ملف اختبار** في `apps/web/src/`
- Vitest + jsdom
- تشمل: engines, policies, UI contracts, API contracts, theme, accessibility...
