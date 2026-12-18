# Right-to-left layout

## Web and apps
- Set `<html lang="ar" dir="rtl">` for Arabic pages; mark mixed-language fragments with `lang`
  and `dir` attributes.
- Use **logical CSS properties**: `margin-inline-start`, `padding-inline-end`, `inset-inline-start`,
  `text-align: start` — so one stylesheet serves both directions.
- **Mirror**: page layout, navigation order, back/forward arrows, progress direction, sliders,
  carousels, chevrons, icons that imply direction (e.g. "reply", "send" arrows in some designs).
- **Don't mirror**: logos, brand marks, media play/pause buttons (play points right in both
  languages by convention), clocks, checkmarks, graphs' time axes in many cases, Latin text and
  numbers.
- **Bidi**: wrap user-generated or mixed strings with `<bdi>` or `unicode-bidi: isolate` so
  numbers, URLs and English words don't jump; use the Unicode isolates (FSI/PDI) in plain text.
- Forms: phone numbers, emails and codes are typed left-to-right; set `dir="ltr"` on those inputs.
- `hreflang` and separate URLs for Arabic and English versions (see `web-ux-quality`).

## Documents and slides
Word, PowerPoint and Google tools support RTL paragraphs and tables: set paragraph direction,
table direction and the proofing language; check bullets and numbering appear on the right.
