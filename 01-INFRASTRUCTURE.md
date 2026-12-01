# 01 — البنية التحتية والملفات (Project Structure & Configs)

> **المصدر:** فحص مباشر للملفات — 2026-11-19

---

## شجرة المشروع الكاملة

```
d:\appmee\
├── AGENTS.md                      # تعليمات إلزامية للـ AI
├── WORK_RULES.md                  # ❌ مفقود (مذكور في AGENTS.md لكنه غير موجود)
├── package.json                   # Prisma 7.10, Next 16.3, React 19.3, Framer 13.4, GSAP 3.15
├── .env.example                   # 106 سطر — كل متغيرات البيئة موثقة بالعربي
├── docker-compose.yml             # تطوير: PostgreSQL:16 + Redis:7 (منافذ 5433/6380)
├── docker-compose.prod.yml        # إنتاج: 6 خدمات (db + redis + api + worker + web + caddy)
├── start-platform.bat/.ps1        # تشغيل محلي
├── test-all.bat/.js/.ps1          # اختبارات مجمعة
│
├── apps/
│   ├── api/                       # ===== الباك إند (NestJS 11 + Prisma 7) =====
│   │   ├── package.json           # 40+ dependency
│   │   ├── Dockerfile
│   │   ├── prisma/
│   │   │   ├── schema.prisma      # 2716 سطر — 100 موديل + 30+ enum
│   │   │   ├── migrations/        # 76 migration (2026-07 → 2026-10)
│   │   │   ├── seed.ts / seed-prod.ts / legal-pages.ts
│   │   ├── src/
│   │   │   ├── main.ts            # Bootstrap: Helmet + CORS + Compression + Swagger + ValidationPipe
│   │   │   ├── worker.ts          # معالج خلفي مستقل (BullMQ + Crons)
│   │   │   ├── app.module.ts      # 18 وحدة + 3 Global Guards + Audit Interceptor
│   │   │   ├── config/            # JWT secret management
│   │   │   ├── core/              # filters, interceptors, errors, crypto, monitoring, resilience
│   │   │   ├── common/            # 4 guards + decorators + interceptors + 15+ utility
│   │   │   ├── auth/              # JWT + Google + Telegram + 2FA + Password Reset + Turnstile
│   │   │   ├── users/             # CRUD + Privacy Cron (PDPL)
│   │   │   ├── content/           # المواد والفصول + Hesi Audio + Media + Upload + Landing Video
│   │   │   ├── payments/          # Paymob + Group Purchase + Ledger + Refunds + 8 Engines
│   │   │   ├── planner/           # 31 Engine + Reminders + Crons
│   │   │   ├── messages/          # Notifications + Telegram Bot + Push + Crons
│   │   │   ├── knowledge-hub/     # مكتبة معرفة مفتوحة (SEO)
│   │   │   ├── certificates/      # شهادات رقمية + QR
│   │   │   ├── challenges/        # Arena
│   │   │   ├── referrals/         # إحالات
│   │   │   ├── support/           # دعم فني
│   │   │   ├── focus-audio/       # أصوات تركيز
│   │   │   ├── analytics/         # تحليلات
│   │   │   ├── realtime/          # Socket.IO + Redis Adapter
│   │   │   ├── redis/             # Smart Cache + Cache Invalidation
│   │   │   ├── prisma/            # PrismaService + Cache Hooks + Advisory Locks
│   │   │   ├── health/            # فحص صحة
│   │   │   ├── audit/             # سجل عمليات
│   │   │   ├── snapshot/          # Student Snapshot
│   │   │   └── throttler/         # Redis Rate Limiting
│   │   ├── test/                  # 242 ملف اختبار (.spec.ts)
│   │   └── scripts/               # 20+ سكريبت
│   │
│   └── web/                       # ===== الفرونت إند (Next.js 15 + React 19) =====
│       ├── package.json           # 35+ dependency
│       ├── next.config.mjs        # CSP + HSTS + Rewrites + Standalone
│       ├── Dockerfile
│       ├── public/                # icons, images, manifest.json, sw.js (PWA)
│       ├── scripts/               # check-colors, check-typography, check-voice
│       └── src/
│           ├── middleware.ts       # Edge: JWT + Geo-routing + Protected routes
│           ├── app/
│           │   ├── layout.tsx      # Readex Pro + ThemeProvider + Dark-first
│           │   ├── globals.css     # 1695 سطر — نظام تصميم كامل
│           │   ├── page.tsx        # بوابة اختيار البلد
│           │   ├── fonts/          # Readex Pro (4 أوزان) + IBM Plex (7 أوزان)
│           │   ├── (auth)/         # login, register, forgot-password, reset-password
│           │   ├── (dashboard)/    # 37 صفحة طالب
│           │   ├── (subscribe)/    # checkout, payment-status, group
│           │   ├── admin/          # 49 صفحة أدمن
│           │   ├── eg/ + sa/       # صفحات تسويقية بالبلد
│           │   ├── hub/            # مكتبة معرفة عامة (SEO)
│           │   ├── verify/         # التحقق من الشهادات
│           │   └── pages/          # صفحات ثابتة
│           ├── components/         # 229 مكوّن
│           │   ├── ui/             # 37 مكوّن أساسي
│           │   ├── vessels/        # 76 وعاء تعليمي تفاعلي
│           │   ├── builder/        # باني المحتوى (8 مكونات)
│           │   ├── landing/        # صفحة الهبوط (7 مكونات)
│           │   ├── planner/        # المخطط (3 مكونات)
│           │   ├── audio/          # مشغل صوتي (5 مكونات)
│           │   ├── pomodoro/       # مؤقت بومودورو
│           │   ├── blocks/zen/     # تمارين تنفس (4 مكونات)
│           │   ├── hesi-lesson-curtain/  # ستارة هيسي (5 مكونات)
│           │   └── [60+ مكوّن في الجذر]
│           ├── hooks/              # useReviewSlot
│           ├── lib/                # 200+ ملف (api, engines, policies, tests)
│           ├── types/              # KaTeX types
│           └── utils/              # animation engine, cn
│
├── deploy/                        # Caddyfile, deploy.sh, backup.sh, security-check.mjs
├── scripts/                       # 40+ سكريبت (e2e, backup, seed)
├── docs/                          # 60+ وثيقة
├── audit/ + audits/               # تقارير تدقيق سابقة
├── design-lib/                    # مكتبة تصميم
├── tasks/                         # مهام
└── uploads/                       # مرفوعات
```

---

## ملفات التهيئة الرئيسية

### `package.json` (الجذر)

| التبعية | الإصدار | الوظيفة |
|---------|---------|---------|
| `@prisma/client` | ^7.10.0 | Prisma ORM Client |
| `next` | ^16.3.6 | Next.js Framework |
| `react` | ^19.3.0 | React Library |
| `framer-motion` | ^13.4.4 | Animation Library |
| `gsap` | ^3.15.0 | GSAP Animation |
| `lucide-react` | ^1.48.0 | Icons |
| `next-themes` | ^0.4.6 | Dark/Light Mode |
| `nodemailer` | ^10.0.13 | Email |
| `bcryptjs` | ^3.0.3 | Password Hashing |

### `apps/api/package.json`

| التبعية | الإصدار | الوظيفة |
|---------|---------|---------|
| `@nestjs/common` | ^11.0.0 | NestJS Framework |
| `@prisma/client` | ^7.10.1 | Prisma ORM |
| `@prisma/adapter-pg` | ^7.10.1 | PostgreSQL Driver Adapter |
| `bullmq` | ^6.3.2 | Job Queue |
| `socket.io` | ^4.8.3 | Realtime |
| `@node-rs/argon2` | ^2.2.2 | Password Hashing |
| `helmet` | ^8.1.0 | Security Headers |
| `express` | ^5.2.1 | HTTP Server |
| `ioredis` | ^5.6.0 | Redis Client |
| `passport-jwt` | ^4.0.1 | JWT Auth |
| `passport-google-oauth20` | ^2.0.0 | Google OAuth |
| `speakeasy` | ^2.0.0 | TOTP 2FA |
| `web-push` | ^3.6.7 | Web Push Notifications |
| `ts-fsrs` | ^5.4.2 | Spaced Repetition (FSRS) |
| `@sentry/node` | ^11.5.0 | Error Monitoring |

### `apps/web/package.json`

| التبعية | الإصدار | الوظيفة |
|---------|---------|---------|
| `next` | ^15.5.27 | Next.js Framework |
| `react` | ^19.0.0 | React Library |
| `tailwindcss` | ^4.0.0 | CSS Framework |
| `framer-motion` | ^12.43.0 | Animation |
| `three` | ^0.185.1 | 3D Graphics |
| `katex` | ^0.18.7 | Math Rendering |
| `recharts` | ^3.10.1 | Charts |
| `@dnd-kit/core` | ^6.3.1 | Drag & Drop |
| `socket.io-client` | ^4.8.3 | Realtime Client |
| `lucide-react` | ^0.469.0 | Icons |
| `@hugeicons/react` | ^1.1.10 | Additional Icons |
| `howler` | ^2.2.4 | Audio |
| `next-themes` | ^0.4.4 | Dark/Light Mode |
| `sonner` | ^2.0.8 | Toast Notifications |
| `gsap` | ^3.15.0 | GSAP Animation |

### `.env.example` (106 سطر)

| القسم | المتغيرات |
|-------|-----------|
| الدومينات والمسارات | `NODE_ENV`, `PORT`, `FRONTEND_URL`, `NEXT_PUBLIC_APP_URL`, `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_REALTIME_URL`, `SERVER_API_URL` |
| قاعدة البيانات | `DATABASE_URL`, `SHADOW_DATABASE_URL`, `REDIS_URL` |
| الأمان | `JWT_SECRET`, `JWT_EXPIRES_IN`, `TWO_FACTOR_SECRET_KEY`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY` |
| الدفع (Paymob) | `PAYMOB_API_KEY`, `PAYMOB_HMAC_SECRET`, `PAYMOB_CURRENCY`, `PAYMOB_IFRAME_ID`, `PAYMOB_INTEGRATION_ID_*` (6 معرفات), `PAYMENTS_AUTO_ACCEPT` |
| الإشعارات | `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `MAIL_FROM`, `WHATSAPP_*` |
| التخزين السحابي | `S3_ENDPOINT`, `S3_REGION`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_BUCKET_NAME`, `S3_PUBLIC_DOMAIN` |
| المراقبة | `SENTRY_DSN`, `NEXT_PUBLIC_SENTRY_DSN`, `NEXT_PUBLIC_GA_ID` |
| البذر | `SEED_ADMIN_EMAIL`, `SEED_ADMIN_NAME`, `SEED_ADMIN_PASSWORD` |

### `docker-compose.yml` (التطوير)

| الخدمة | الصورة | المنفذ | الأمان |
|--------|--------|--------|--------|
| `postgres` | postgres:16 | 127.0.0.1:5433:5432 | معزول على localhost |
| `redis` | redis:7-alpine | 127.0.0.1:6380:6379 | كلمة مرور + معزول |

### `docker-compose.prod.yml` (الإنتاج)

| الخدمة | الوظيفة | Healthcheck |
|--------|---------|-------------|
| `db` | PostgreSQL 16-alpine | `pg_isready` |
| `redis` | Redis 7-alpine (noeviction + appendonly) | `redis-cli ping` |
| `api` | NestJS API (CRON_ROLE=api, WORKER_CONSUMERS=0) | HTTP health |
| `worker` | Background Worker (CRON_ROLE=worker, WORKER_CONSUMERS=1) | `pgrep` |
| `web` | Next.js (standalone) | HTTP |
| `caddy` | Reverse Proxy + SSL + Geo-IP | — |

### `next.config.mjs`

| الإعداد | القيمة | الوظيفة |
|---------|--------|---------|
| `output` | `standalone` (عند BUILD_STANDALONE=1) | Docker build |
| `productionBrowserSourceMaps` | `false` | منع تسريب الكود |
| `poweredByHeader` | `false` | إخفاء X-Powered-By |
| `images.unoptimized` | `true` | صور بدون تحسين (قرار مقصود) |
| CSP | `default-src 'self'` + `unsafe-inline` | حماية XSS |
| HSTS | `max-age=63072000; includeSubDomains; preload` | HTTPS إجباري |
| Rewrites | `/api/*` → API, `/socket.io/*` → API, `/uploads/*` → API | Proxy |

### `middleware.ts` (Edge)

| الوظيفة | التفاصيل |
|---------|----------|
| JWT Verification | HMAC-SHA256 عبر Web Crypto API |
| Geo-Routing | EG/SA عبر Caddy GeoLite2 أو Vercel/Cloudflare headers |
| Protected Routes | 22 prefix محمي (dashboard, catalog, study, planner...) |
| Admin Roles | 6 أدوار إدارية مسموحة |
| Country Cookie | `selected_country` محفوظة 365 يوم |
| Redirects | `/admin/cohorts` → `/admin/academy`, `/reviews` → `/review?tab=smart` |
