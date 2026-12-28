# Awesome Arabic Dev [![CI](https://github.com/mohmad-dev/awesome-arabic-dev/actions/workflows/ci.yml/badge.svg)](https://github.com/mohmad-dev/awesome-arabic-dev/actions/workflows/ci.yml)

[English](README.md) | العربية

> قائمة منتقاة بأدوات ومكتبات وخطوط وواجهات برمجية ومجتمعات لبناء برمجيات عربية أولًا — اتجاه RTL، معالجة النص العربي، Laravel وNext.js، وتكاملات مصر والسعودية والخليج.
>
**المساهمة سطر واحد:** ضيف موردًا وافتح PR وسيتم دمجه.

المساهمون من أي مكان في العالم مرحّب بهم. الشرط الوحيد: أن يخدم كل مورد مدرج **المطورين الناطقين بالعربية** أو البرمجيات العربية أولًا.

## المحتويات

- [الاتجاه من اليمين لليسار وثنائية الاتجاه](#الاتجاه-من-اليمين-لليسار-وثنائية-الاتجاه)
- [النص العربي](#النص-العربي)
- [Laravel وPHP](#laravel-وphp)
- [Next.js وJavaScript](#nextjs-وjavascript)
- [الخطوط والتيبوغرافيا](#الخطوط-والتيبوغرافيا)
- [واجهات مصر البرمجية والمدفوعات](#واجهات-مصر-البرمجية-والمدفوعات)
- [واجهات السعودية والخليج البرمجية](#واجهات-السعودية-والخليج-البرمجية)
- [البيانات ومعالجة اللغة والذكاء الاصطناعي](#البيانات-ومعالجة-اللغة-والذكاء-الاصطناعي)
- [المجتمعات والتعلم](#المجتمعات-والتعلم)
- [قوائم ذات صلة](#قوائم-ذات-صلة)
- [المساهمة](#المساهمة)

## الاتجاه من اليمين لليسار وثنائية الاتجاه

| المورد | وظيفته | التقنية |
|---|---|---|
| [rtlguard](https://github.com/mohmad-dev/rtlguard) | Catches RTL-breaking CSS (`ml-`, `text-left`, physical properties) in CI across React, Vue, Svelte, Astro, MDX, ERB, Handlebars, Twig, Nunjucks and Blade | CLI / JS |
| [bidi-guard](https://github.com/mohmad-dev/bidi-guard) | Arabic i18n QA: locale key parity, missing plurals, un-isolated RTL text, hardcoded Arabic/English UI strings | CLI / TS |
| [next-rtl-kit](https://github.com/mohmad-dev/next-rtl-kit) | RTL utilities for Next.js apps | TypeScript |
| [HarfBuzz](https://github.com/harfbuzz/harfbuzz) | Text shaping engine used across browsers and platforms | C++ |
| [libraqm](https://github.com/HOST-Oman/libraqm) | Complex text layout library for Arabic and other scripts | C |

## النص العربي

| المورد | وظيفته | التقنية |
|---|---|---|
| [arabic-helpers](https://github.com/mohmad-dev/arabic-helpers) | Egyptian mobiles, Arabic-Indic digits, slugs, EGP money, Arabic dates & plurals — zero dependencies | PHP |
| [arabic-helpers-js](https://www.npmjs.com/package/@mohmad-dev/arabic-helpers-js) | Same helpers for JavaScript / TypeScript | JS / TS |
| [egypt-id-js](https://github.com/mohmad-dev/egypt-id-js) | Parse and validate Egyptian national IDs: birthdate, gender, governorate, checksum | JS / TS |
| [arabify-js](https://github.com/mohmad-dev/arabify-js) | Arabic text utilities for JS | JavaScript |
| [arabic-slugify-cli](https://github.com/mohmad-dev/arabic-slugify-cli) | CLI for Arabic URL slugs | JavaScript |
| [PyArabic](https://pypi.org/project/PyArabic/) | Basic Arabic text manipulation | Python |
| [Mishkal](https://tahadz.com/mishkal) | Arabic text vocalization / diacritization | Web |
| [ar-php-laravel](https://github.com/still-code/ar-php-laravel) | Ar-PHP wrapper for Laravel: numbers, dates, text shaping | PHP |

## Laravel وPHP

| المورد | وظيفته | التقنية |
|---|---|---|
| [arabic-helpers on Packagist](https://packagist.org/packages/mohmad-dev/arabic-helpers) | Framework-agnostic Arabic helpers (works in Laravel) | PHP |
| [laravel-egypt-pay](https://github.com/mohmad-dev/laravel-egypt-pay) | Egyptian payment gateway helpers | PHP |
| [laravel-whatsapp-otp](https://github.com/mohmad-dev/laravel-whatsapp-otp) | WhatsApp OTP flow for Laravel | PHP |
| [laravel-arabic-invoices](https://github.com/mohmad-dev/laravel-arabic-invoices) | Arabic invoice generation | PHP |
| [laravel-arabic-numbers](https://github.com/mohmad-dev/laravel-arabic-numbers) | Arabic number formatting | PHP |
| [laravel-egypt-id](https://github.com/mohmad-dev/laravel-egypt-id) | Egyptian national ID validation/parsing | PHP |
| [laravel-rtl-starter](https://packagist.org/packages/mohamed-haroun/laravel-rtl-starter) | Arabic-first Laravel RTL starter: auth, dashboard, Arabic locale, dark mode | Laravel |
| [Filament](https://filamentphp.com/) | Admin panels with first-class RTL support | Laravel |
| [spatie/laravel-translatable](https://github.com/spatie/laravel-translatable) | Translatable Eloquent models | Laravel |

## Next.js وJavaScript

| المورد | وظيفته | التقنية |
|---|---|---|
| [next-intl](https://next-intl.dev/) | i18n for Next.js App Router | Next.js |
| [next-i18next](https://github.com/i18next/next-i18next) | i18n for Next.js (Pages Router) | Next.js |
| [i18next](https://www.i18next.com/) | i18n framework for JavaScript | JS |
| [react-i18next](https://react.i18next.com/) | React bindings for i18next | React |
| [FormatJS / react-intl](https://formatjs.io/) | ICU MessageFormat for React | React |
| [date-fns](https://date-fns.org/) | Date utilities with Arabic locale | JS |
| [dayjs](https://day.js.org/) | Lightweight dates with Arabic locale | JS |

## الخطوط والتيبوغرافيا

| الخط | الأنسب لـ | الرابط |
|---|---|---|
| IBM Plex Sans Arabic | UI, dashboards | [Google Fonts](https://fonts.google.com/specimen/IBM+Plex+Sans+Arabic) |
| Cairo | Headings, marketing | [Google Fonts](https://fonts.google.com/specimen/Cairo) |
| Tajawal | Body text, clean UI | [Google Fonts](https://fonts.google.com/specimen/Tajawal) |
| Almarai | Body text, interfaces | [Google Fonts](https://fonts.google.com/specimen/Almarai) |
| Noto Kufi Arabic | Display, UI | [Google Fonts](https://fonts.google.com/noto/specimen/Noto+Kufi+Arabic) |
| Noto Naskh Arabic | Long-form text | [Google Fonts](https://fonts.google.com/noto/specimen/Noto+Naskh+Arabic) |
| Amiri | Classical / Quranic text | [Google Fonts](https://fonts.google.com/specimen/Amiri) |
| Rubik | Friendly UI (Arabic subset) | [Google Fonts](https://fonts.google.com/specimen/Rubik) |

## واجهات مصر البرمجية والمدفوعات

| المورد | وظيفته |
|---|---|
| [Paymob](https://paymob.com/) | Egyptian payment gateway (cards, wallets, installments) |
| [Fawry](https://www.fawry.com/) | Egypt's largest e-payment network |
| [Meeza](https://www.meeza.eg/) | Egypt's national payment scheme |
| [Vodafone Cash](https://web.vodafone.com.eg/en/vodafone-cash) | Mobile wallet payments |
| [Egypt Post](https://www.egyptpost.org/) | Postal & financial services |

## واجهات السعودية والخليج البرمجية

| المورد | وظيفته |
|---|---|
| [Moyasar](https://moyasar.com/) | Saudi payment gateway (mada, Apple Pay, cards) |
| [HyperPay](https://www.hyperpay.com/) | Payment gateway across Saudi / UAE / MENA |
| [Telr](https://telr.com/) | Payment gateway for UAE & Saudi merchants |
| [ZATCA e-invoicing](https://zatca.gov.sa/en/E-Invoicing/Pages/default.aspx) | Saudi Fatoora e-invoicing (phase 2) — docs & SDKs |

## البيانات ومعالجة اللغة والذكاء الاصطناعي

| المورد | وظيفته |
|---|---|
| [QCRI Arabic resources](https://github.com/qcri) | Arabic NLP tools & datasets |
| [CAMeL Lab](https://github.com/CAMeL-Lab) | Arabic NLP research & tools |
| [AraBERT](https://github.com/aub-mind/arabert) | Pretrained Arabic BERT |
| [MARBERT](https://github.com/UBC-NLP/MARBERT) | Arabic dialectal BERT |
| [Arabic datasets on Hugging Face](https://huggingface.co/datasets?language=ar) | Community Arabic datasets |

## المجتمعات والتعلم

| المورد | وظيفته |
|---|---|
| [Elzero Web School](https://elzero.org/) | Arabic web-dev courses |
| [Hsoub Academy](https://academy.hsoub.com/) | Arabic programming courses |
| [Mostaql](https://mostaql.com/) | Arabic freelancing platform |
| [Khamsat](https://khamsat.com/) | Arabic micro-services marketplace |
| [Hsoub I/O](https://io.hsoub.com/) | Arabic tech community |

## قوائم ذات صلة

- [awesome-arabic](https://github.com/canesee-project/awesome-arabic) — Arabic computational resources
- [awesome-arabic-tools](https://github.com/abdessamadbetta/awesome-arabic-tools) — tools for the Arabic-speaking web
- [awesome](https://github.com/sindresorhus/awesome) — all awesome lists

## المساهمة

### كيفية المساهمة بمورد

1. اختر موردًا يتم صيانته ويخدم المطورين الناطقين بالعربية أو البرمجيات العربية أولًا. استخدم رابطه الرسمي عبر HTTPS وتحقق مما إذا كان مدرجًا بالفعل.
2. اعمل fork للمستودع وأضف صفًا واحدًا إلى الجدول المناسب في `README.md`. اتبع الأعمدة الحالية واكتب وصفًا واقعيًا من سطر واحد بالعربية أو الإنجليزية. ضع الصف أبجديًا حسب اسم المورد عندما يكون ذلك عمليًا.
3. شغّل `node scripts/validate.mjs` باستخدام Node.js 20 أو أحدث. افتح PR واحدًا لكل مورد وعنونه `Add <Name> to <Category>`.

راجع [CONTRIBUTING.md](CONTRIBUTING.md) لتنسيق الصف والإرشادات الكاملة. / شوف [دليل المساهمة](CONTRIBUTING.md) لتنسيق السطر والقواعد.

## الترخيص

[MIT](LICENSE) — القائمة نفسها؛ كل مورد يحتفظ بترخيصه الخاص.
