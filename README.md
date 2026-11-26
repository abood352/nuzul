<div align="center">

# نُزُل · Nuzul

**Chalet and rest-house booking with nightly pricing and a host dashboard**

[![Live app](https://img.shields.io/badge/Live%20app-Open-1f4d3a?style=for-the-badge)](https://abdulhadi.review/projects/nuzul/) [![Portfolio](https://img.shields.io/badge/Portfolio-abdulhadi.review-b9a779?style=for-the-badge)](https://abdulhadi.review)

`React 19` · `TypeScript` · `CSS Modules` · `Figma`

<img src="docs/cover.webp" alt="Nuzul screenshot" width="900" />

</div>

---

<div dir="rtl" align="right">

## عن المشروع

**حجز شاليهات واستراحات ولوحة مضيف** · 2026

منصة حجز لعطلات نهاية الأسبوع تعمل كاملة في المتصفح: 48 مكاناً في الرياض وجدة والعلا وأبها والخبر، بحث يعرض المتاح فعلاً لتواريخك، تقويم بسعر كل ليلة (الخميس والجمعة أعلى)، دفع بمدى أو Apple Pay أو التقسيط مع تابي، رمز دخول يظهر يوم الوصول، إلغاء يعرض المبلغ المسترد قبل التأكيد، وتقييم بعد الإقامة. ولوحة للمضيف: طلبات الحجز، تقويم لتعديل الأسعار وإغلاق الأيام، وأسعار كل مكان.

**المشكلة:** حجز الشاليهات والاستراحات يتم غالباً برسائل وتحويلات يدوية: لا تعرف هل المكان متاح، ولا كم ستدفع فعلاً للويكند، ولا ماذا يحدث لو ألغيت، والمضيف يدير تقويمه في دفتر.

**الحل:** تقويم حي بسعر كل ليلة، وتسعير شفاف يشمل التنظيف والضريبة ويفصل التأمين المسترد، وسياسة إلغاء محسوبة بالأرقام، ودخول ذاتي برمز، ولوحة مضيف تغيّر السعر أو تغلق الأيام بلمسة.

### أبرز المزايا

- بحث بالمتاح فعلاً للتواريخ مع فلاتر المسبح والعائلات والمرافق
- تقويم بسعر كل ليلة وليالي الويكند والتاريخ الهجري
- دفع بمدى وApple Pay وتقسيط تابي وأكواد خصم
- حجز فوري أو طلب يوافق عليه المضيف
- رمز دخول ذاتي، إلغاء بمبلغ مسترد واضح، وتقييم بعد الإقامة
- لوحة مضيف: طلبات، تقويم أسعار وإغلاق، وأسعار كل مكان
- عربي/إنجليزي، فاتح/داكن، والجوال أولاً

</div>

---

## Run locally

```bash
npm install
npm run dev        # http://localhost:<port>/projects/nuzul/
npm run build      # type-check, build and prerender to dist/
```

Runs fully in the browser on a built-in mock server, so no backend is needed. `core/` holds the shared plumbing (service layer, auth, i18n, theme, router, formatters) used by all my portfolio apps.

## Technical notes

# نُزُل · Nuzul

Weekend getaways — chalets, rest houses, desert camps, farms and mountain apartments — with nightly
pricing on a live calendar and a host dashboard. Frontend-only, deployed at
`https://abdulhadi.review/projects/nuzul/`. Arabic (RTL) first with English, light/dark, phone-first.

```bash
npm run dev:nuzul       # from the repo root → http://localhost:5187/projects/nuzul/
npm run build           # from the repo root → dist/projects/nuzul/
```

**Try it:** pick "this weekend" on the home page, open a chalet and choose dates on its calendar
(weekend nights are priced higher), book with the code `NUZUL50` and pay with Tabby. Open your trips:
one stay starts today and shows its door code, one is waiting for a review. Then sign in as the demo
host, accept the waiting request, set a custom price for a few nights and close a date — the guest's
calendar updates.

Demo accounts: one-tap buttons on the sign-in page; the code is shown on screen in mock mode (`1234`).

## Structure

```
src/
  api/          types.ts · services.ts · stay.ts (nights, weekend & peak prices, VAT, refunds — shared by UI and mock)
  mock/         server.ts (availability, quotes, bookings, host calendar) · seed.ts (48 places, relative dates)
  state/        session (phone OTP) · trip (dates + guests carried across pages)
  components/   Shell · UnitArt · RangeCalendar · TripBar · UnitCard · PriceBreakdown
  pages/        Home · Search · Unit · Checkout · Trips · Trip · Saved · Auth · Account · host/Host
docs/           api-contract.md · database-schema.md · architecture.md · lighthouse.json
```

Switch to a real backend with `VITE_USE_MOCK=false` and `VITE_API_URL=…` (see `docs/architecture.md`).

---

Designed and built by **Abdulhadi Almohammad** ([@abood352](https://github.com/abood352)) · [abdulhadi.review](https://abdulhadi.review)
