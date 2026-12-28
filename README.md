# Awesome Arabic Dev [![CI](https://github.com/mohmad-dev/awesome-arabic-dev/actions/workflows/ci.yml/badge.svg)](https://github.com/mohmad-dev/awesome-arabic-dev/actions/workflows/ci.yml)

English | [العربية](README.ar.md)

> A curated list of tools, libraries, fonts, APIs and communities for building Arabic-first software — RTL, Arabic text, Laravel, Next.js, and Egypt / Saudi / Gulf integrations.
>
> قائمة منتقاة بأدوات ومكتبات وخطوط وواجهات برمجية ومجتمعات لبناء برمجيات عربية أولًا — اتجاه RTL، معالجة النص العربي، Laravel وNext.js، وتكاملات مصر والسعودية والخليج.

**Contributing is one line.** Add a resource, open a PR, get merged. / **المساهمة سطر واحد:** ضيف مورد وافتح PR.

Contributors from anywhere in the world are welcome. The one condition: every listed resource must serve **Arabic-speaking developers** or Arabic-first software.

## Contents

- [RTL & Bidi](#rtl--bidi)
- [Arabic Text](#arabic-text)
- [Laravel & PHP](#laravel--php)
- [Next.js & JavaScript](#nextjs--javascript)
- [Fonts & Typography](#fonts--typography)
- [Egypt APIs & Payments](#egypt-apis--payments)
- [Saudi & Gulf APIs](#saudi--gulf-apis)
- [Data, NLP & AI](#data-nlp--ai)
- [Communities & Learning](#communities--learning)
- [Related Lists](#related-lists)
- [Contributing](#contributing)

## RTL & Bidi

| Resource | What it does | Stack |
|---|---|---|
| [rtlguard](https://github.com/mohmad-dev/rtlguard) | Catches RTL-breaking CSS (`ml-`, `text-left`, physical properties) in CI across React, Vue, Svelte, Astro, MDX, ERB, Handlebars, Twig, Nunjucks and Jinja2 | TypeScript |
| [bidi-guard](https://github.com/mohmad-dev/bidi-guard) | Arabic i18n QA: locale key parity, missing plural forms, bidi control balance, digit consistency | TypeScript |
| [next-rtl-kit](https://github.com/mohmad-dev/next-rtl-kit) | RTL utilities for Next.js apps | TypeScript |
| [HarfBuzz](https://github.com/harfbuzz/harfbuzz) | Text shaping engine used across browsers and platforms | C++ |
| [libraqm](https://github.com/HOST-Oman/libraqm) | Complex text layout library for Arabic and other scripts | C |

## Arabic Text

| Resource | What it does | Stack |
|---|---|---|
| [arabic-helpers](https://github.com/mohmad-dev/arabic-helpers) | Egyptian mobiles, Arabic-Indic digits, slugs, search normalization, EGP formatting, pluralization | PHP |
| [arabic-helpers-js](https://www.npmjs.com/package/@mohmad-dev/arabic-helpers-js) | Same helpers for JavaScript/TypeScript, incl. Gulf mobile numbers | TypeScript |
| [egypt-id-js](https://github.com/mohmad-dev/egypt-id-js) | Parse and validate Egyptian national IDs: birth date, governorate, gender, age | TypeScript |
| [arabify-js](https://github.com/mohmad-dev/arabify-js) | Arabic text utilities for JS | JavaScript |
| [arabic-slugify-cli](https://github.com/mohmad-dev/arabic-slugify-cli) | CLI for Arabic URL slugs | JavaScript |
| [PyArabic](https://pypi.org/project/PyArabic/) | Basic Arabic text manipulation | Python |
| [Mishkal](https://tahadz.com/mishkal) | Arabic text vocalization / diacritization | Web |
| [ar-php-laravel](https://github.com/still-code/ar-php-laravel) | Ar-PHP wrapper for Laravel: numbers to words, transliteration, sentiment | PHP |

## Laravel & PHP

| Resource | What it does | Stack |
|---|---|---|
| [arabic-helpers on Packagist](https://packagist.org/packages/mohmad-dev/arabic-helpers) | Framework-agnostic Arabic/Egyptian helpers | PHP |
| [laravel-egypt-pay](https://github.com/mohmad-dev/laravel-egypt-pay) | Egyptian payment gateway helpers for Laravel | PHP |
| [laravel-whatsapp-otp](https://github.com/mohmad-dev/laravel-whatsapp-otp) | WhatsApp OTP flow for Laravel | PHP |
| [laravel-arabic-invoices](https://github.com/mohmad-dev/laravel-arabic-invoices) | Arabic invoice generation | PHP |
| [laravel-arabic-numbers](https://github.com/mohmad-dev/laravel-arabic-numbers) | Arabic number formatting and tafqeet | PHP |
| [laravel-egypt-id](https://github.com/mohmad-dev/laravel-egypt-id) | Egyptian national ID validation/parsing for Laravel | PHP |
| [laravel-rtl-starter](https://packagist.org/packages/mohamed-haroun/laravel-rtl-starter) | Arabic-first Laravel scaffolding: locale in URL, correct `dir`, font choice | PHP |
| [php-arabic-support](https://packagist.org/packages/helturkey/php-arabic-support) | Arabic slugs, normalization, digits, tafqeet, Hijri, Laravel macros | PHP |
| [arab-dev-kit](https://packagist.org/packages/roeia/arab-dev-kit) | Saudi/Egyptian validators, IBAN, ZATCA QR, Hijri, tafqeet | PHP |

## Next.js & JavaScript

| Resource | What it does | Stack |
|---|---|---|
| [envpilot](https://github.com/mohmad-dev/envpilot) | Validate `.env` against `.env.example` in CI | TypeScript |
| [webhook-verify](https://github.com/mohmad-dev/webhook-verify) | Verify webhook signatures (Stripe, GitHub, and more) | TypeScript |
| [shipproof](https://github.com/mohmad-dev/shipproof) | Pre-ship repo checks: README, license, changelog, CI | TypeScript |
| [ar-faker](https://github.com/mohmad-dev/ar-faker) | Arabic fake data for tests and seeds | JavaScript |
| [moment-hijri](https://github.com/xsoh/moment-hijri) | Hijri calendar plugin for Moment.js | JavaScript |
| [Quran.com API](https://quran.com/developers) | Free REST API for Quranic text, translations and audio | API |
| [Aladhan API](https://aladhan.com/prayer-times-api) | Free prayer-times, Hijri calendar and Qibla API, no key required | API |

## Fonts & Typography

| Font | Best for | Link |
|---|---|---|
| IBM Plex Sans Arabic | Dashboards and dense UI | [Google Fonts](https://fonts.google.com/specimen/IBM+Plex+Sans+Arabic) |
| Cairo | Headings and bilingual interfaces | [Google Fonts](https://fonts.google.com/specimen/Cairo) |
| Tajawal | Clean headings and short body text | [Google Fonts](https://fonts.google.com/specimen/Tajawal) |
| Noto Sans Arabic | Body text, wide weight range | [Google Fonts](https://fonts.google.com/specimen/Noto+Sans+Arabic) |
| Noto Naskh Arabic | Long-form reading with full vowel marks | [Google Fonts](https://fonts.google.com/specimen/Noto+Naskh+Arabic) |
| Almarai | Simple, readable body text | [Google Fonts](https://fonts.google.com/specimen/Almarai) |
| Amiri | Classical naskh for books and formal text | [Google Fonts](https://fonts.google.com/specimen/Amiri) |
| ArbFonts | Large directory of free Arabic fonts | [arbfonts.com](https://arbfonts.com/) |

## Egypt APIs & Payments

| Resource | What it is |
|---|---|
| [Paymob](https://paymob.com/) | Egyptian payment gateway: cards, wallets, installments |
| [Fawry](https://www.fawry.com/) | Egypt payments network: cash, cards, wallets |
| [Kashier](https://developers.kashier.io/docs/api-reference) | Egyptian payment gateway: cards, wallets, payment links, payouts (developer API reference) |
| [laravel-egypt-pay](https://github.com/mohmad-dev/laravel-egypt-pay) | Laravel helpers for Egyptian gateways |
| [egypt-id-js](https://github.com/mohmad-dev/egypt-id-js) | Egyptian national ID parsing/validation |

## Saudi & Gulf APIs

| Resource | What it is |
|---|---|
| [Moyasar](https://moyasar.com/) | Saudi payment gateway |
| [Tap Payments](https://www.tap.company/) | Gulf payment gateway (Kuwait, Saudi, UAE, Egypt) |
| [ZATCA](https://zatca.gov.sa/en) | Saudi Zakat, Tax and Customs Authority — e-invoicing (Fatoora) |
| [arab-dev-kit](https://packagist.org/packages/roeia/arab-dev-kit) | ZATCA QR payloads, Saudi VAT/CR/ID checks, Gulf phones |

## Data, NLP & AI

| Resource | What it does |
|---|---|
| [CAMeL Tools](https://github.com/CAMeL-Lab/camel_tools) | Arabic NLP suite from NYU Abu Dhabi |
| [PyArabic](https://pypi.org/project/PyArabic/) | Arabic text basics for Python |
| [Mishkal](https://tahadz.com/mishkal) | Diacritization |
| [Farasa](https://alt.qcri.org/farasa/) | QCRI Arabic toolkit: segmentation, lemmatization, POS tagging, NER, diacritization (REST API; check terms for commercial use) |
| [AraBERT](https://github.com/aub-mind/arabert) | Pre-trained Arabic transformers (AraBERT, AraGPT2, AraELECTRA) from AUB |

## Communities & Learning

| Resource | What it is |
|---|---|
| [DEV Community](https://dev.to/) | Developer writing community (Arabic tags included) |
| [Laracasts](https://laracasts.com/) | Laravel learning platform |
| [Laravel News](https://laravel-news.com/) | Laravel ecosystem news |
| [Mostaql](https://mostaql.com/) | Arabic freelancing platform |
| [Khamsat](https://khamsat.com/) | Arabic micro-services marketplace |
| [Hsoub I/O](https://io.hsoub.com/) | Arabic tech community |

## Related Lists

- [awesome-arabic](https://github.com/canesee-project/awesome-arabic) — Arabic computational resources
- [awesome-arabic-tools](https://github.com/abdessamadbettal/awesome-arabic-tools) — tools for the Arabic-speaking web
- [awesome](https://github.com/sindresorhus/awesome) — all awesome lists

## Contributing

### How to contribute a resource

1. Choose a maintained resource that serves Arabic-speaking developers or Arabic-first software. Use its official HTTPS link and check whether it is already listed.
2. Fork the repository and add one row to the relevant table in `README.md`. Follow the existing columns and write a one-line factual description in Arabic or English. Place the row alphabetically by resource name when practical.
3. Run `node scripts/validate.mjs` with Node.js 20 or later. Open one PR per resource and title it `Add <Name> to <Category>`.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the row format and full guidelines. / شوف [دليل المساهمة](CONTRIBUTING.md) لتنسيق السطر والقواعد.

## License

[MIT](LICENSE) — the list itself; each resource keeps its own license.
