# 04 — الهوية البصرية ونظام التصميم (Brand Identity & UI/UX System)

> **المصدر:** `globals.css` (1695 سطر) + `layout.tsx` + `theme-provider.tsx` — 2026-11-19

---

## الخطوط

| الخط | المصدر | الأوزان | الاستخدام |
|------|--------|---------|-----------|
| **Readex Pro** | Self-hosted WOFF2 | 400, 500, 600, 700 | الخط الوحيد لكل المنصة |
| IBM Plex Sans Arabic | Self-hosted WOFF2 | 7 أوزان (احتياطي) | موجود في `fonts/` لكن غير مستخدم حاليًا |

### توصيل الخط

```css
--font-display: var(--font-readex), sans-serif;
--font-body: var(--font-readex), sans-serif;
--font-quote: var(--font-readex), sans-serif;
--font-mono: var(--font-readex), sans-serif;
--font-sans: var(--font-readex), sans-serif;
```

---

## لوحة الألوان

### الهوية العامة (أخضر + ذهب)

| الدور | القيمة | التباين |
|-------|--------|---------|
| Primary (أخضر الفعل) | `#15803d` | AA 5.02:1 |
| Primary Dark | `#166534` | — |
| Primary Bright | `#4ade80` | زخرفي فقط |
| Achievement (ذهب الإنجاز) | `#b45309` | AA 5.02:1 |
| Achievement Dark | `#92400e` | — |
| Achievement Bright | `#f59e0b` | زخرفي فقط |
| Danger (أحمر الخطر) | `#dc2626` | AA 4.83:1 |
| Danger Dark | `#b91c1c` | — |
| Danger Bright | `#ef4444` | زخرفي فقط |

### الخلفيات والنصوص

| التوكن | فاتح | ليلي |
|--------|------|------|
| Background | `#FAF8F5` | `#141414` |
| Surface | `#FFFFFF` | `#262626` |
| Surface Muted | `#F1EFE9` | `rgba(255,255,255,0.10)` |
| Surface Raised | `#FFFFFF` | `#2E2E2E` |
| Surface Input | — | `#1E1E1E` |
| Ink (نص أساسي) | `#111111` | `#FFFFFF` |
| Ink Secondary | `#525252` | `rgba(255,255,255,0.72)` |
| Ink Secondary Strong | `#525252` | `#CBD5E1` |
| Edge | `#E2E8F0` | `rgba(255,255,255,0.22)` |
| Edge Warm | `#E8E3D9` | `rgba(255,255,255,0.22)` |

### مدرجات البراند (4 عائلات × 11 درجة)

- **Green:** 50→950 (الفعل/النجاح)
- **Gold:** 50→950 (الإنجاز/التحفيز)
- **Red:** 50→950 (الخطر/الخطأ)
- **Gray:** 50→950 (الحياد)

### مدرجات العلم (science-*) — للمحتوى العلمي فقط

6 عائلات × 11 درجة: Blue, Cyan, Teal, Violet, Pink, Orange

### لوحة الأوعية (vessel-*) — مستقلة

Royal Blue `#2563EB`, Teal `#0D9488`, Violet `#7C3AED`, Sky `#38BDF8`, Amber `#F59E0B`, Orange `#F97316`, Pink `#EC4899`

### لوحة Hesi الأصلية (hesi-art-*) — محمية

50+ درجة محفوظة كما رُسمت — لا تدمج ولا تعدّل

---

## الأحجام

| التوكن | القيمة | الاستخدام |
|--------|--------|-----------|
| `text-h1` | 36px | عنوان الصفحة |
| `text-h2` | 28px | عنوان القسم |
| `text-h3` | 22px | عنوان فرعي |
| `text-body` | 17px | نص الجسم |
| `text-small` | 14px | نص ثانوي |
| `text-xs` | 12px | تسميات فقط (≤30 حرف) |

### Landing Page (lp-*)

| الكلاس | الحجم |
|--------|-------|
| `lp-h1` | clamp(38px → 52px) |
| `lp-h2` | clamp(29px → 40px) |
| `lp-h2-sm` | clamp(24px → 31px) |
| `lp-h4` | 17px → 18px |
| `lp-lead` | 17px → 19px |
| `lp-body` | 15px |
| `lp-small` | 13px |
| `lp-eyebrow` | 12px |

---

## الأشكال

| التوكن | القيمة |
|--------|--------|
| `--radius-button` | 14px |
| `--radius-card` | 26px |
| `--shadow-button` | `0 8px 20px -6px rgb(21 128 61 / 0.35)` |
| `--ease-out-quick` | `cubic-bezier(0.2, 0, 0, 1)` |

---

## الوضع الليلي (Dark Mode)

### السياسة

- **الطالب:** ليلي افتراضيًا (Dark-first) — يمكنه التغيير
- **التسويق (/eg, /sa):** نهاري افتراضيًا
- **الأدمن:** نهاري افتراضيًا
- **سكربت ما قبل الرسم:** يمنع الوميض قبل الـ hydration

### محرك التباين (WCAG AAA Contrast Engine)

- 200+ سطر من overrides في `.dark`
- نصوص primary/success/danger/achievement تُضيء ليلًا
- حقول الإدخال والقوائم المنسدلة مظلمة
- KaTeX والمعادلات بيضاء
- Prose content مقلوب بالكامل

---

## الحركة (Motion System)

### Utilities (25+)

| Utility | الوظيفة |
|---------|---------|
| `hover-lift` | تكبير عند المرور (scale 1.03) |
| `press` | انضغاط عند الضغط (scale 0.97) |
| `card-hover` | رفع + ظل عند المرور |
| `menu-item` | خلفية + تكبير عند المرور |
| `rise-in` | ظهور من الأسفل (400ms) |
| `page-enter` | انتقال بين الصفحات (250ms) |
| `border-glow` | توهج الإطار عند المرور |
| `framed` | إطار لكل عنصر تفاعلي |
| `active-pulse` | نبض خفيف للحالة النشطة |
| `gentle-pulse` | نبض مهم (2s) |
| `achievement-pop` | فتح الإنجاز (0.8→1.1→1) |
| `xp-float` | ظهور XP وصعوده |
| `progress-animate` | شريط التقدم |
| `animate-marquee` | ماركي آراء الطلاب |
| `animate-bell-ring` | رنين الجرس |
| `animate-badge-pop` | نطّة الشارة |
| `mascot-float` | طفو هادئ للتميمة |
| `mascot-bounce` | قفزة فرح |
| `mascot-shake` | اهتزاز حزن |
| `mascot-celebrate` | احتفال |
| `mascot-think` | ترقب |
| `badge-shine` | لمعان ذهبي (Epic) |
| `badge-glow` | توهج نابض (Legendary) |
| `badge-unlock` | انفتاح شارة الإنجاز |
| `animate-aurora-bg` | خلفية أورورا |

### Keyframes (19)

rise-in, marquee-scroll, bell-ring, badge-pop, active-pulse, achievement-pop, xp-float, page-enter, gentle-pulse, mascot-float, mascot-bounce, mascot-shake, mascot-celebrate, mascot-think, badge-shine, badge-glow, badge-unlock, aurora-bg, hesiFlashKf

### احترام تقليل الحركة

```css
@media (prefers-reduced-motion: reduce) {
  html.calm, html.calm body { transition: none !important; }
  .paper-mode * { animation: none !important; transition: none !important; }
}
```

---

## Paper Mode (الوضع الورقي)

- خلفية ورقية دافئة `#F6F1E7`
- كل الحركات الاستعراضية تتوقف (`animation-play-state: paused`)
- الحركات الوظيفية (spinner, pulse) تستمر
- التفعيل من زر "الوضع الورقي" في سايدبار الطالب

---

## Glass Surface (الزجاج)

```css
.glass-surface {
  background: rgba(255,255,255,0.66);
  backdrop-filter: blur(22px) saturate(1.6);
  border: 1px solid var(--platform-edge);
}
.dark .glass-surface {
  background: rgba(20,20,20,0.55);
}
```

---

## RTL/LTR

- `dir="rtl"` على `<html>` — المنصة عربية بالكامل
- `lang="ar"`
- أرقام لاتينية دائمًا (`.stats-num` مع `tabular-nums`)
- `letter-spacing: 0` إلزامي على العربي (متصل)
- `overflow-x: clip` على `<html>` — منع التمرير الأفقي

---

## الأيقونات

| المكتبة | الاستخدام |
|---------|-----------|
| **Lucide React** | الأيقونات الرئيسية — `stroke-width: 2.5` عالميًا |
| **HugeIcons** | مكتبة إضافية |

---

## التدرجات (Gradients)

| الكلاس | الوظيفة |
|--------|---------|
| `.grad-brand` | تدرج أخضر (للشرايط وأرقام البطل) |
| `.grad-gold` | تدرج ذهبي |
| `.grad-text` | نص متدرج أخضر |
| `.grad-text-gold` | نص متدرج ذهبي |
| `.k-visual` | خلفية كروت المعرفة (أخضر داكن) |

---

## الخلفية (Mesh Background)

```css
body {
  background-image:
    radial-gradient(900px 520px at 88% -8%, rgba(22,163,74,0.12), transparent 62%),
    radial-gradient(760px 480px at -12% 14%, rgba(22,163,74,0.07), transparent 58%),
    radial-gradient(680px 420px at 50% 118%, rgba(217,119,6,0.06), transparent 60%);
}
.dark body {
  background-image:
    radial-gradient(900px 520px at 88% -8%, rgba(34,197,94,0.09), transparent 62%),
    radial-gradient(700px 420px at 50% 118%, rgba(245,158,11,0.05), transparent 60%);
}
```

---

## بوابة الألوان الآلية

```css
@theme {
  --color-*: initial; /* تصفير لوحة Tailwind الافتراضية بالكامل */
  /* أي لون مش معرّف هنا = مش موجود في المنصة أصلًا */
}
```

**النتيجة:** أي كلاس لوني غير معرّف في `@theme` يتوقف عن التوليد آليًا — "الألوان من مكان واحد" حقيقة آلية مش اتفاقًا على الورق.