---
name: devrev-cx-slide-builder
description: "Build DevRev CX presentations and slide decks for customer-facing meetings. Use this skill whenever Nicolas asks to create, build, prepare, or generate a presentation, deck, or slides for a customer — including demos, QBRs, onboarding sessions, case studies, executive briefings, or training sessions. Also use it to check if a piece of copy complies with Computer's brand guidelines, or to quickly look up brand colors, typography, tone of voice, or style rules. Trigger any time the words 'deck', 'slides', 'presentation', 'QBR', 'demo deck', 'onboarding deck', 'case study', 'exec briefing', 'brand', 'brand check', or 'brand guidelines' appear in context."
---

# DevRev CX Slide Builder

Generates complete slide-by-slide presentations for customer-facing meetings, fully aligned with Computer's brand guidelines. Also validates copy compliance and serves as a quick brand reference.

## Supported presentation types

| Type | Key use case |
|------|-------------|
| `demo` | Product demos and discovery sessions |
| `qbr` | Quarterly business reviews |
| `onboarding` | New customer onboarding |
| `caseStudy` | Customer success stories |
| `executiveBriefing` | Executive / C-suite meetings |
| `training` | Training and enablement sessions |

## How to build a presentation

When the user asks for a presentation, collect the following — ask for anything missing before starting:

- **Presentation type** (see table above)
- **Company name** – the customer or prospect
- **Topic** – 5–6 word headline for the deck
- **Date** – when the presentation takes place (default: today)
- **Presenter** – who will present (default: Nicolas Rodrigues da Cruz)
- **Pain points** – from discovery notes or context (optional but recommended)
- **Metrics** – key numbers to highlight, e.g. `-40% resolution time` (optional)
- **Customer quote** – text, author name, and title (optional)

Then generate the full deck using the slide templates in `references/templates.md`. Build every slide with:

1. Slide number and layout name
2. Title (sentence case, max 7 words)
3. Bullet content (3–5 bullets, concise, active voice)
4. Speaker notes (conversational, first-person, 2–4 sentences — sound like a human talking to another human)
5. Design spec (background color, fonts, accent, logo placement)

Run an automatic compliance check on all generated text before returning output. Report any issues found at the end. Read `references/brand.md` for the full brand system.

---

## How to check brand compliance

When the user pastes copy for review, check for:

1. **Computer naming** — always capitalized, never "the Computer" / "a Computer" / "my Computer"
2. **Em dashes** — never use `—` (em dash); always use `–` (en dash)
3. **Jargon** — flag and suggest replacements (see jargon swaps in `references/brand.md`)
4. **Exclamation marks** — max 1 per piece
5. **"Users"** — replace with "people", "teammates", "leaders", or "customer support heroes"
6. **"Artificial intelligence"** — prefer "Team Intelligence"
7. **Sentence case** — titles and headings should not be in Title Case
8. **Passive voice** — flag instances; prefer active voice

Return a numbered list of issues (type: error or warning, what was found, suggested fix). If asked to auto-fix, also return the corrected text.

---

## How to return brand reference

When the user asks for colors, fonts, tone, or style rules, read `references/brand.md` and return the relevant section clearly formatted.

Sections available: `colors`, `typography`, `tone`, `style`, `logos`, or `all`.

---

## Output format

For presentations, use this structure for each slide:

```
════════════════════════════════════════════════════════════════════════
  SLIDE [N] │ [LAYOUT NAME]
════════════════════════════════════════════════════════════════════════

  TITLE:  [slide title]
  FONT:   [font], [size]pt, [color hex]

────────────────────────────────────────────────────────────────────────
  CONTENT:
────────────────────────────────────────────────────────────────────────
    • [bullet 1]
    • [bullet 2]
    • [bullet 3]

────────────────────────────────────────────────────────────────────────
  SPEAKER NOTES:
────────────────────────────────────────────────────────────────────────
    [speaker notes]

────────────────────────────────────────────────────────────────────────
  DESIGN SPEC:
────────────────────────────────────────────────────────────────────────
    Background:  [hex]
    Body font:   [font], [size]pt
    Body color:  [hex]
    Accent:      [hex]
    Visual:      [description of visual element]
    Logo:        [logo placement instructions]
```

End each deck with:
- A brand compliance report (or ✅ if all clear)
- A final checklist for the presenter to review before the meeting

---

## Reference files

- `references/brand.md` — full brand system: colors, typography, tone of voice, style rules, jargon swaps, logo guidelines
- `references/templates.md` — slide-by-slide templates for each presentation type with default content
