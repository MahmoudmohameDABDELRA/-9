# 06 — قواعد العمل الدائمة (مسودة `.clinerules`)

> **الغرض:** مرجع دائم لكل مهمة قادمة على المشروع
> **المصدر:** فحص مباشر — 2026-11-19

---

## الهوية

- **الاسم:** هيسي (Hesi) — منصة تعليمية تفاعلية للمواد الجامعية
- **الشخصية:** Calm Intelligent Learning — فخامة هادئة + أخضر فعل
- **اللغة:** عربية RTL بالكامل، مصري بسيط ودافئ، أرقام لاتينية
- **ممنوع:** إيموجي في الواجهات، kickers، رموز زخرفية، أزرق في الهوية العامة

---

## الألوان (مصدر واحد: `globals.css` `@theme`)

| الدور | القيمة |
|-------|--------|
| Primary | `#15803d` (أخضر) |
| Achievement | `#b45309` (ذهب) |
| Danger | `#dc2626` (أحمر) |
| Background | `#FAF8F5` (فاتح) / `#141414` (ليلي) |
| Ink | `#111111` (فاتح) / `#FFFFFF` (ليلي) |

- ممنوع hex/rgb/rgba مباشر في المكونات — توكنات فقط
- `science-*` للمحتوى العلمي فقط
- `vessel-*` للأوعية فقط
- `hesi-art-*` محمية — لا تدمج ولا تعدّل

---

## الخط

- **Readex Pro** (self-hosted) — 4 أوزان (400-700)
- `text-body`: 17px | `text-small`: 14px | `text-h1`: 36px | `text-h2`: 28px | `text-h3`: 22px
- ممنوع `text-sm` و `text-base` — استخدم `text-small` و `text-body`
- `letter-spacing: 0` على العربي دائمًا

---

## البنية

| الطبقة | التقنيات |
|--------|----------|
| **الباك إند** | NestJS 11 + Prisma 7 + PostgreSQL 16 + Redis 7 + BullMQ |
| **الفرونت** | Next.js 15 + React 19 + Tailwind CSS v4 |
| **قاعدة البيانات** | 100 موديل في `schema.prisma` |
| **API** | 24 controller + ~389 endpoint |
| **الصفحات** | 116 صفحة |
| **المكونات** | 229 مكوّن (76 وعاء تعليمي) |

---

## المصادقة

- JWT في httpOnly Cookie (Secure + SameSite=Lax)
- 7 أدوار: `SUPER_ADMIN → ADMIN → MODERATOR → CONTENT_MANAGER → SUPPORT → TEACHER → STUDENT`
- 2FA إجباري للأدمن في الإنتاج
- Turnstile على login/register
- Edge Middleware يفحص JWT قبل إرسال chunks

---

## الأجزاء المحمية (لا تعدّل بدون إذن)

| الجزء | السبب |
|-------|-------|
| `HesiCoreParts` | شخصية هيسي محمية |
| `HesiThemeCurtain` + ملفات الانتقال | ستارة هيسي محمية |
| `hesi-lesson-curtain` | ستارة الدرس محمية |
| `mascot` + `floating-pen-assistant` | التميمة محمية |
| كروت الباقات | مظهر مجمّد |
| `planner.rules.ts` | ثوابت الجدولة |
| `AttemptStatus` | `PASSED` و `FAILED` فقط |

---

## القواعد الصلبة

1. **السيرفر هو مصدر الحقيقة** في الصلاحيات والأسعار والعمليات الحساسة
2. **لا بيانات وهمية** — الفشل يُعرض بصدق
3. **لا تعديل بدون إذن المالك**
4. **لا migrations/seeds** على قاعدة المالك
5. `SUBJECT_LADDER_CHECKOUT_ENABLED` = `false` دائمًا
6. `WEBHOOK_CAPTURE_LEASE_RECOVERY_ENABLED` = `false` دائمًا
7. `PAYMENTS_AUTO_ACCEPT` = `false` في الإنتاج
8. **لا إيموجي** في الواجهات والنصوص الجديدة
9. **لا أزرق** في هوية المنصة العامة (علمي فقط)
10. **التوكنات المركزية إلزامية** لكل ألوان الواجهة

---

## الاختبارات

| النوع | العدد | المسار |
|-------|-------|--------|
| باك إند | 242 | `apps/api/test/` |
| فرونت | 129 | `apps/web/src/` |
| ساكنة | 3 | `check:colors` + `check:fonts` + `check:voice` |

- بيئة اختبار معزولة دائمًا — لا قاعدة المالك
- لا `FLUSH` أو حذف جماعي بدون إذن

---

## النشر

| الخدمة | الوظيفة |
|--------|---------|
| `db` | PostgreSQL 16 |
| `redis` | Redis 7 (noeviction + appendonly) |
| `api` | NestJS API (CRON_ROLE=api, WORKER_CONSUMERS=0) |
| `worker` | Background Worker (CRON_ROLE=worker, WORKER_CONSUMERS=1) |
| `web` | Next.js (standalone) |
| `caddy` | Reverse Proxy + SSL + Geo-IP |

- Swagger في التطوير فقط
- Sentry للمراقبة
- Docker Compose: `docker-compose.prod.yml`

---

## طريقة الكلام

- كلم المالك بالمصري البسيط الدافئ
- اشرح بدون مصطلحات غامضة أو وعود أكبر من الدليل
- لا تقل "انتهيت كل شيء" إلا لو انتهى النطاق فعلًا واتعملت الفحوص اللازمة
- اذكر ما تغيّر وأين، وما اختُبر فعلًا وكيف، والمخاطر والاستثناءات
