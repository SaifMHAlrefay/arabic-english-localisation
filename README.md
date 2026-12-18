# Arabic–English Localisation

**Bilingual Arabic/English content that reads naturally and displays correctly: register, translation workflow, RTL layout, fonts, numerals, Hijri dates and honorifics.**

A [Claude Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)
(Localisation). Built from current primary sources — standards bodies, official documentation,
peer-reviewed research and recognised practitioners — and checked in December 2026.
Time-sensitive facts are dated inside the files; re-verify anything you rely on.

Machine-translated or AI-drafted Arabic must be reviewed by a native speaker before publishing.

## What's inside

```
arabic-english-localisation/
├── SKILL.md        # when to use it, method, rules (loaded first)
└── references/     # detailed reference files, loaded only when needed
```

| File | Contents |
|---|---|
| `references/names-honorifics.md` | Names, titles and honorifics |
| `references/numerals-dates.md` | Numbers and dates |
| `references/qa-checklist.md` | Localisation QA checklist |
| `references/register-msa-vs-gulf.md` | Register: MSA vs Gulf dialect |
| `references/rtl-layout.md` | Right-to-left layout |
| `references/sources.md` | Sources |
| `references/translation-workflow.md` | Translation workflow |
| `references/transliteration.md` | Transliteration |
| `references/typography-fonts.md` | Arabic typography |

## Install

**Claude Code (all projects)**
```bash
git clone https://github.com/SaifMHAlrefay/arabic-english-localisation ~/.claude/skills/arabic-english-localisation
```

**Claude Code (one project)**
```bash
git clone https://github.com/SaifMHAlrefay/arabic-english-localisation .claude/skills/arabic-english-localisation
```

**Claude.ai / Claude desktop app**: download [`dist/arabic-english-localisation.skill`](dist/arabic-english-localisation.skill) (a ready-made
skill package) and upload it under Settings → Capabilities → Skills (the exact menu may change).

## Example prompts

> Make an Arabic version of this landing page.

> MSA or Emirati dialect for this Instagram caption?

> Our Arabic text shows disconnected letters — why?

> How should I write this Hijri date and the English date together?

> What's the correct way to address a minister in a letter?

## Sources

Every claim traces to `references/sources.md`. Corrections and updates are welcome via issues
or pull requests.

## License

MIT © 2026 SaifMHAlrefay
