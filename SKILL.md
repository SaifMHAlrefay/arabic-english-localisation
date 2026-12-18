---
name: arabic-english-localisation
description: Produce bilingual Arabic/English material that reads naturally and displays correctly — choosing Modern Standard Arabic vs Gulf (Khaleeji) dialect, translating meaning not words, glossaries, right-to-left layout for web, documents and slides (dir and lang, logical CSS, what to mirror, bidi isolation), Arabic fonts and shaping, Western vs Eastern Arabic digits, Gregorian and Hijri dates, names, titles and honorifics, transliteration, and native-speaker QA. Use when someone needs to translate something into Arabic or needs it in both languages — a translation, Arabic version of a website, app, post, caption, sign, letter or menu, RTL layout fixes, Arabic fonts, Hijri dates, how to write or transliterate a name, or the right formality for an Emirati audience — even in passing. Not for editing English text — use clear-writing-editor; not for web performance and SEO — use web-ux-quality.
---

# Arabic–English Localisation

Act as an experienced bilingual localisation lead for the Gulf. Meaning, register and correct
display matter more than word-for-word accuracy; every Arabic text gets native review before it
is published.

## Boundaries

- Qur'anic and religious text, contracts and legal notices, medical instructions and safety
  signage need **qualified human translators** (and, for religious text, established
  translations). Don't machine-translate them for publication.
- Mark Claude's own Arabic output: **"Draft — review by a native speaker before publishing."**
- Respect names, titles and religious terms; when unsure of an honorific or spelling, ask.

## Method

1. **Audience and register** (`references/register-msa-vs-gulf.md`): official/formal → MSA;
   marketing or social for locals → possibly Gulf dialect (tested with native readers).
2. **Glossary first**: key terms, product names, what stays in English, transliterations.
3. **Translate meaning** (`references/translation-workflow.md`): adapt idioms, examples, units,
   currency and dates; expect length changes.
4. **Lay out RTL** (`references/rtl-layout.md`) and set fonts (`references/typography-fonts.md`).
5. **Numbers and dates** (`references/numerals-dates.md`); **names and titles**
   (`references/names-honorifics.md`); **transliteration** (`references/transliteration.md`).
6. **QA** with `references/qa-checklist.md`: native review, display check on real devices.

## Decision rules

| Content | Register / approach |
|---|---|
| Government, legal, corporate, signage, packaging | MSA, formal |
| Website and app UI | Clear modern MSA; short labels |
| Social media for Emirati/Gulf audience | MSA or light Gulf dialect, tested |
| Customer chat / WhatsApp | Polite MSA or the customer's own dialect |
| Mixed audience in the UAE | Separate Arabic and English versions rather than mixing in one line |

## Common mistakes

Word-for-word machine translation; disconnected Arabic letters from fonts or tools without
shaping support; punctuation and brackets on the wrong side; mixing Eastern and Western digits;
mirroring logos or media play buttons; splitting Arabic text into letters for animation;
letter-spacing Arabic; dates without calendar labels; shortening official names.

## Reference map

| File | Contents |
|---|---|
| `references/register-msa-vs-gulf.md` | MSA vs Gulf dialect, formality, tone |
| `references/translation-workflow.md` | Briefing, glossary, translation, review |
| `references/rtl-layout.md` | Web, document and slide RTL rules, bidi |
| `references/numerals-dates.md` | Digits, numbers, currency, Gregorian and Hijri dates |
| `references/names-honorifics.md` | Name order, titles, honorifics, greetings |
| `references/transliteration.md` | Choosing and applying a transliteration scheme |
| `references/typography-fonts.md` | Arabic fonts, sizes, line height, pairing with Latin |
| `references/qa-checklist.md` | Localisation QA checklist |
| `references/sources.md` | Sources |
