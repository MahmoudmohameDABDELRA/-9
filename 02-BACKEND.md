# 02 — الواجهة الخلفية وقاعدة البيانات (Backend, APIs & Database)

> **المصدر:** فحص مباشر — 2026-11-19

---

## التقنيات

| التقنية | الإصدار | الوظيفة |
|---------|---------|---------|
| NestJS | 11 | Framework (Express 5) |
| Prisma | 7.10 | ORM + `@prisma/adapter-pg` |
| PostgreSQL | 16 | قاعدة البيانات |
| Redis | 7 | Cache + Queue |
| BullMQ | 6.3 | Job Queue |
| Socket.IO | 4.8 | Realtime (Redis Adapter) |
| Argon2 | @node-rs/argon2 2.2 | Password Hashing |
| Helmet | 8 | Security Headers |
| Turnstile | Cloudflare | Bot Protection |
| Throttler | @nestjs/throttler 6.4 | Rate Limiting |
| Sentry | 11.5 | Error Monitoring |
| Swagger | @nestjs/swagger 11 | API Docs (dev only) |
| ts-fsrs | 5.4 | Spaced Repetition (FSRS) |
| Speakeasy | 2.0 | TOTP 2FA |
| web-push | 3.6 | Web Push Notifications |

---

## قاعدة البيانات — 100 موديل + 30+ Enum

### schema.prisma: 2716 سطر | 76 migration

### المجموعات الوظيفية (12 مجموعة)

| المجموعة | العدد | الموديلات |
|----------|-------|-----------|
| **المستخدمين والأمان** | 8 | User, AdminBackupCode, Device, Session, AuditLog, PasswordResetToken, AuthChallenge, TotpSecurityState |
| **الهيكل الأكاديمي** | 11 | Academy, Cohort, CohortUser, Semester, Subject, SubjectStudySetting, Chapter, Part, ChapterPart, PartSection, Media |
| **المحتوى التفاعلي** | 9 | StoryScene, Question, QuestionBank, Quiz, QuizQuestion, Attempt, AnswerRecord, Mistake, TeachModeResponse |
| **التقدم والتحفيز** | 6 | XpTransaction, Streak, DailyTask, PartProgress, UserActivity, UserChapterPreview |
| **المشاريع والشهادات** | 4 | Project, ProjectSubmission, CertificateTemplate, Certificate |
| **المدفوعات** | 15 | SubscriptionPlan, Subscription, Payment, PaymentProviderOrder, PaymentCaptureReview, PaymentRefundReview, PaymentCouponSettlement, PaymentReceiptOutbox, Coupon, GroupPriceTier, GroupPurchase, LedgerEntry, ReconciliationRun, ReconciliationException, RefundRequest |
| **الرسائل والإشعارات** | 7 | Message, MessageRecipient, Notification, NotificationRecipient, NotificationTemplate, PushSubscription, StudyReminder |
| **الدعم والمجتمع** | 5 | SupportTicket, TicketReply, TelegramFileCache, TelegramMembershipEvent, TelegramGroupPost |
| **المكتبة والمعرفة** | 9 | LibraryItem, LibraryPurchase, Favorite, Note, KnowledgeSubject, KnowledgeGroup, KnowledgeTopic, ComparisonItem, GlossaryTerm |
| **المخطط الذكي** | 11 | StudyPlan, StudyPlanSubject, StudyPlanDay, StudyTask, StudyPlanEvent, StudySchedulePreference, StudyScheduleBlock, SpacedReviewSchedule, ChapterReviewReminder, StudySession, PlannerProfile |
| **التحديات والصوت** | 3 | ArenaChallenge, UserChallenge, FocusAudioTrack |
| **النظام** | 12 | Setting, SubjectRating, Testimonial, PlatformStats, WebhookEndpoint, WebhookDeliveryLog, CacheInvalidationOutbox, AmbassadorProfile, LandingVideoAsset, LandingVideoSlot, LandingVideoRevision |

### العلاقات الرئيسية

```
User ──┬── Device (1:N) ──── Session (1:N)
       ├── Subscription (1:N) ──── Payment (1:N)
       ├── StudyPlan (1:N) ──── StudyPlanDay (1:N) ──── StudyTask (1:N)
       ├── Attempt (1:N) ──── AnswerRecord (1:N)
       ├── Mistake (1:N)
       ├── Note (1:N)
       ├── Certificate (1:N)
       └── XpTransaction (1:N)

Academy ──── Cohort (1:N) ──── Subject (1:N) ──── Chapter (1:N) ──── Part (1:N)
                                                              └── ChapterPart (M:N)
Part ──── PartSection (1:N) ──── Media (1:N)
Part ──── Quiz (1:N) ──── QuizQuestion (M:N) ──── Question

Subject ──── SubscriptionPlan (1:N)
Subject ──── GroupPurchase (1:N) ──── GroupPriceTier (1:N)
```

### الـ Enums الرئيسية (30+)

| Enum | القيم |
|------|-------|
| Role | SUPER_ADMIN, ADMIN, MODERATOR, CONTENT_MANAGER, SUPPORT, TEACHER, STUDENT |
| UserStatus | ACTIVE, PENDING, ... |
| ContentStatus | DRAFT, PUBLISHED, ... |
| AttemptStatus | PASSED, FAILED |
| PaymentStatus | PENDING, PAID, FAILED, REFUNDED, ... |
| SubscriptionStatus | ACTIVE, EXPIRED, CANCELLED, ... |
| StudyPlanStatus | ACTIVE, COMPLETED, ... |
| StudyTaskType | STUDY, REVIEW, QUIZ, EXAM_PREP, ... |
| StudyTaskStatus | PENDING, COMPLETED, SKIPPED, ... |
| QuestionType | MCQ, TRUE_FALSE, FILL_BLANK, ... |
| NotificationType | INFO, WARNING, SUCCESS, ... |
| GroupKind | FAMILY, GROUP |
| LedgerEntryType | DEBIT, CREDIT |
| LedgerAccount | REVENUE, RECEIVABLE, ... |

---

## الـ API — 24 Controller + ~389 Endpoint

| Controller | المسار | الوظيفة |
|-----------|--------|---------|
| `AuthController` | `/api/auth/*` | login, register, logout, Google, Telegram, 2FA, password reset |
| `AdminAuthController` | `/api/auth/admin/*` | admin login, break-glass, backup codes |
| `ContentController` | `/api/content/*` | CRUD للمواد والفصول والأجزاء والكويزات + Analytics |
| `MediaController` | `/api/content/media/*` | رفع وإدارة الوسائط |
| `UploadController` | `/api/content/upload/*` | رفع ملفات (صور, صوت, فيديو) |
| `HesiAudioController` | `/api/content/hesi-audio/*` | بنك أصوات هيسي |
| `HesiTelemetryController` | `/api/content/hesi-telemetry/*` | تلمتري هيسي |
| `VesselMemoryController` | `/api/content/vessel-memory/*` | ذاكرة الأوعية |
| `LandingVideoController` | `/api/content/landing-video/*` | فيديوهات الصفحة الرئيسية |
| `PaymentsController` | `/api/payments/*` | Paymob + Group Purchase + Ledger + Refunds + Reconciliation |
| `PlannerController` | `/api/planner/*` | المخطط الذكي (خطط, جلسات, تذكيرات, briefs) |
| `UsersController` | `/api/users/*` | إدارة المستخدمين + Privacy |
| `MessagesController` | `/api/messages/*` | الرسائل والإشعارات |
| `TelegramController` | `/api/messages/telegram/*` | Telegram Bot |
| `TelegramCommunityController` | `/api/messages/telegram/community/*` | مجتمع تليجرام |
| `TelegramMediaController` | `/api/messages/telegram/media/*` | وسائط تليجرام |
| `KnowledgeHubController` | `/api/knowledge-hub/*` | مكتبة المعرفة (public + admin) |
| `CertificatesController` | `/api/certificates/*` | الشهادات + QR |
| `ChallengesController` | `/api/challenges/*` | حلبة التحديات |
| `ReferralsController` | `/api/referrals/*` | الإحالات |
| `SupportController` | `/api/support/*` | الدعم الفني |
| `FocusAudioController` | `/api/focus-audio/*` | أصوات التركيز |
| `HealthController` | `/api/health/*` | فحص صحة (shallow + deep) |
| `CacheAdminController` | `/api/cache-admin/*` | إدارة الكاش |

---

## معالجة الأخطاء

### GlobalExceptionFilter (`core/filters/global-exception.filter.ts`)

| نوع الخطأ | المعالجة |
|-----------|---------|
| `DomainException` | statusCode + errorCode + message + details |
| `HttpException` | NestJS standard |
| `PrismaClientKnownRequestError` | P2002 → 409 Conflict, P2025 → 404 Not Found, default → 400 |
| Unknown | 500 مع رسالة عامة (لا تسريب تفاصيل داخلية) |

### ValidationPipe (`main.ts`)

- `whitelist: true` — يحذف الحقول غير المعرّفة
- `forbidNonWhitelisted: true` — يرفض الحقول الزائدة
- رسائل عربية مخصصة لكل DTO
- رسائل إنجليزية خام من المكتبة → تُعمّم لرسالة عربية

---

## المصادقة والصلاحيات

### آلية المصادقة

| الطريقة | التفاصيل |
|---------|----------|
| **JWT Bearer Token** | `Authorization: Bearer <token>` header |
| **httpOnly Cookie** | `auth_token` — Secure في الإنتاج, SameSite=Lax, 7 أيام |
| **Google OAuth 2.0** | Passport strategy |
| **Telegram Login Widget** | HMAC verification |
| **TOTP 2FA** | Speakeasy — إجباري للأدمن في الإنتاج |
| **Turnstile** | Cloudflare bot protection على login/register |
| **Argon2** | Password hashing |

### الأدوار (7)

```
SUPER_ADMIN → ADMIN → MODERATOR → CONTENT_MANAGER → SUPPORT → TEACHER → STUDENT
```

### الحراس (Guards)

| Guard | النوع | الوظيفة |
|-------|-------|---------|
| `SmartThrottlerGuard` | Global (APP_GUARD) | Rate limiting: 100/دقيقة، موزع على Redis، شخصي للموثّقين |
| `MaintenanceGuard` | Global (APP_GUARD) | وضع الصيانة: 503 للطلاب، سماح للأدمن، كاش 30 ثانية |
| `RolesGuard` | Per-route | التحقق من الأدوار + 2FA enforcement للأدمن |
| `ProPlanGuard` | Per-route | التحقق من الاشتراك PRO |
| `SubscriptionGuard` | Per-route | التحقق من الاشتراك النشط |

### Edge Middleware (Frontend)

- فحص JWT HMAC-SHA256 عبر Web Crypto API
- 22 مسار محمي (PROTECTED_APP_PREFIXES)
- 6 أدوار إدارية مسموحة (ADMIN_ROLES)
- Geo-routing: EG/SA

### JWT Secret Management (`config/configuration.ts`)

- **الإنتاج:** `JWT_SECRET` إجباري — بدونه السيرفر يرفض الإقلاع (`process.exit(1)`)
- **التطوير:** سر عشوائي مؤقت لكل تشغيلة (لا سر ثابت مكشوف)
- الحد الأدنى: 32 حرف
- أسرار ضعيفة معروفة مرفوضة: `dev-secret`, `secret`, `changeme`...

---

## الوحدات (Modules) — 18 وحدة

| الوحدة | الوظيفة |
|--------|---------|
| `CoreModule` | النواة: filters, interceptors, errors, crypto, monitoring |
| `PrismaModule` | PrismaService + Cache Invalidation |
| `RedisModule` | Smart Cache + Cache Invalidation Router |
| `RealtimeModule` | Socket.IO Gateway + Redis Adapter |
| `AuthModule` | JWT + Google + Telegram + 2FA + Password Reset |
| `UsersModule` | CRUD + Privacy Cron |
| `ContentModule` | المواد والفصول + Hesi + Media + Upload |
| `HesiTelemetryModule` | تلمتري هيسي |
| `MessagesModule` | Notifications + Telegram + Push |
| `PaymentsModule` | Paymob + Group Purchase + Ledger + Refunds |
| `PlannerModule` | المخطط الذكي + Reminders + Crons |
| `CertificatesModule` | الشهادات + QR |
| `KnowledgeHubModule` | مكتبة المعرفة |
| `ReferralsModule` | الإحالات |
| `SupportModule` | الدعم الفني |
| `ChallengesModule` | Arena |
| `FocusAudioModule` | أصوات التركيز |
| `AnalyticsModule` | التحليلات |

---

## المحركات المتخصصة

### Planner Engines (31 محرك)

absence, addable-subjects, after-exam, briefs, coverage, day-schedule, distribution, emergency, error-review, evidence, exam-night, exam-phase, exam-risk, exam-week, feasibility, final-hours, my-status, notification-decision, personality, progress, rebalance, reminder-preferences, reminders, student-state, study-window, subject-settings, unified-schedule, weekly-review, workload, zoned-time, dates, types

### Payment Engines (8 محركات)

coupon-security, group-activation, group-pricing, payment-guards, payment-mode, subject-offers, subject-package-pricing, term-subscription

### Content Engines

chemistry-engine, expr-eval, hesi-generator, hesi-voice-templates, theory-interactions, vessel-brains, vessel-type-templates

---

## Worker (المعالج الخلفي)

- **ملف:** `src/worker.ts`
- **الوظيفة:** NestJS ApplicationContext بدون HTTP server
- **المهام:** BullMQ consumers + Crons (Planner, Privacy, Content)
- **البيئة:** `CRON_ROLE=worker`, `WORKER_CONSUMERS=1`
- **Graceful Shutdown:** معالجة إشارات الإغلاق

---

## الاختبارات

- **242 ملف اختبار** في `apps/api/test/`
- تشمل: auth, payments, planner, content, security, PDPL, performance, Telegram, WebSocket...
- Jest + ts-jest
