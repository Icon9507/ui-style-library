---
version: alpha
name: Oxblood Gazette
description: "A newsletter reader typeset as a morning broadsheet: warm newsprint canvas, near-black ink, and a single oxblood spot colour. Every screen opens with a double-rule masthead, headlines are heavy serif, labels are tracked monospace datelines, and each lead story starts with an oxblood drop cap. No cards, no shadows, no rounded corners — structure comes entirely from rules of three weights."
colors:
  primary: "#1D1A16"
  accent: "#8A1F24"
  light:
    canvas: "#F3ECDD"
    plate: "#E8DEC9"
    ink: "#1D1A16"
    soft: "#6E6557"
    oxblood: "#8A1F24"
    rule: "#1D1A16"
    rule-column: "#1D1A1659"
    rule-row: "#1D1A1640"
    hatch: "#1D1A1629"
    on-ink: "#F3ECDD"
typography:
  nameplate: { fontFamily: New York, fontSize: 58px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -1.5px }
  figure: { fontFamily: New York, fontSize: 68px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -2px }
  headline: { fontFamily: New York, fontSize: 33px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.6px }
  drop-cap: { fontFamily: New York, fontSize: 76px, fontWeight: 900, lineHeight: 0.9 }
  pull-quote: { fontFamily: New York, fontSize: 21px, fontWeight: 600, lineHeight: 1.3, fontStyle: italic }
  section: { fontFamily: New York, fontSize: 21px, fontWeight: 700, lineHeight: 1.1, fontStyle: italic }
  row-title: { fontFamily: New York, fontSize: 18px, fontWeight: 600, lineHeight: 1.2, letterSpacing: -0.2px }
  body: { fontFamily: New York, fontSize: 16px, fontWeight: 400, lineHeight: 1.5 }
  deck: { fontFamily: New York, fontSize: 13px, fontWeight: 400, lineHeight: 1.35, fontStyle: italic }
  dateline: { fontFamily: SF Mono, fontSize: 10px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 1.2px }
  kicker: { fontFamily: SF Mono, fontSize: 9.5px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 1px }
rounded:
  all: 0px
  monogram: 9999px
spacing:
  margin: 20px
  column-gap: 12px
  section-gap: 18px
  row-padding: 9px
  rule-heavy: 2.5px
  rule-hair: 0.8px
  double-rule-gap: 2.5px
  button-height: 38px
  tab-height: 56px
---

# Design System: Oxblood Gazette (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode only. The in-app product name is the invented "The Quire Daily".

## 1. Visual Theme & Atmosphere

Oxblood Gazette treats a pile of subscription emails as one morning paper. The canvas is warm newsprint (`#F3ECDD`) edge to edge, printed in two inks only: near-black (`#1D1A16`) and oxblood (`#8A1F24`). Nothing floats — there are no cards, shadows, blurs, gradients or rounded rectangles. Hierarchy is typeset, not boxed.

The signature is the **double-rule masthead with an oxblood drop cap**. Every screen opens with a monospace dateline strip, a 2.5pt + 0.8pt double rule, a black-weight serif nameplate flanked by small oxblood italics ("*The* **Quire** *Daily*"), and a mirrored double rule closing it. Below, the lead story begins with a 50–76pt oxblood capital hanging three lines deep.

Illustration is a two-ink "engraving": hatch lines, an oxblood sun with concentric rings, ink hills and one small bird, framed by a 1pt ink keyline and captioned "Fig. 1 —" in italic. It is drawn in code; there are no photographs.

**Key Characteristics:**
- Newsprint canvas `#F3ECDD`; ink `#1D1A16`; one spot colour `#8A1F24`
- Double rule (2.5pt + 0.8pt, 2.5pt gap) above and mirrored below every nameplate
- Three rule weights carry all structure: 2.5pt section, 0.8pt hairline, 0.8pt at 25–35% for rows and columns
- Heavy serif headlines; italic serif section heads; tracked uppercase monospace for datelines, kickers and tabs
- Oxblood drop cap on every lead paragraph; oxblood italic numerals rank list items
- Square corners everywhere; the only circle is the ink monogram avatar

## 2. Color Palette & Roles

### Ink
- **Ink** `#1D1A16`: headlines, body, rules, solid button fill, chart bars, monogram fill.
- **Soft** `#6E6557`: kickers, timestamps, captions, italic decks, read-state text.

### Paper
- **Canvas** `#F3ECDD` — the only screen background; also the label colour on ink and oxblood fills.
- **Plate** `#E8DEC9` — engraving ground and the single boxed notice (subscription dues). Always paired with a 1pt ink keyline.

### Spot colour discipline
- **Oxblood** `#8A1F24` is used for: nameplate italics, drop caps, ranking numerals, the filled slug label (`LEAD LETTER`), big stat numerals, the engraving sun, section notes, the 6pt square unread mark, today's chart bar, and selected-tab state.
- Oxblood is never a button fill, never body text, and never a background larger than a slug.
- No greens, blues or status colours exist. Unread = oxblood square + full-ink title; read = title at 60% ink.

Contrast: Ink on Canvas 14.7:1; Soft on Canvas 4.9:1; Oxblood on Canvas 7.8:1 (and the reverse for slug labels).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Nameplate | New York | 58pt | 900 | −1.5 | Front-page title, flanked by 22pt oxblood italics |
| Figure | New York | 68pt | 900 | −2.0 | Hero stat; units in 22pt italic |
| Headline | New York | 33–35pt | 700 | −0.6 | Lead story, 3 lines max |
| Drop cap | New York | 50 / 76pt | 900 | 0 | Oxblood, hangs 3 lines; the continuation runs on at body line spacing with no paragraph gap |
| Pull quote | New York italic | 21pt | 600 | 0 | Between a heavy and a hair rule |
| Section | New York italic | 19–21pt | 700 | 0 | "In the Post", "Most Read" |
| Row title | New York | 14.5–18pt | 600 | −0.2 | List headlines |
| Body | New York | 16pt (13.5 on cover) | 400 | 0 | Line spacing +5pt (+3 on cover) |
| Deck / caption | New York italic | 10–13pt | 400 | 0 | Standfirsts, "Fig." captions, bylines |
| Dateline | SF Mono | 10pt | 600 | +1.2 | Top strip, uppercase |
| Kicker | SF Mono | 8–9.5pt | 600–700 | +1.0 | Publication names, meta, uppercase |

Principles: serif carries every word a person wrote; monospace carries everything the press stamped (dates, counts, sources). Italic signals voice — section names, captions, quotes. All-caps appears only in monospace. No sans-serif text anywhere.

## 4. Component & Surface Craft

- **Masthead**: dateline strip (mono 10) → 8pt → double rule → nameplate with 4pt vertical padding → mirrored double rule. The cover adds a three-cell stat strip (serif 18 oxblood numeral + mono label) split by 22pt column rules and closed with a hairline.
- **Slug**: oxblood rectangle, canvas mono 9.5 bold label, 7pt h / 3.5pt v padding, square corners. One per screen.
- **Ranked row**: oxblood italic black numeral (24–30pt) in a fixed 20–28pt gutter; kicker and time on one line; serif title beneath; rows divided by 25% hairlines that span the column.
- **Buttons**: 38pt tall, square. Primary = ink fill, canvas serif label, optional trailing arrow. Secondary = 1pt ink outline, transparent. Icon-only actions are bare glyphs.
- **Dotted leader**: 1pt line dashed `[1, 3]` at 45% ink, linking a title to its figure in tables.
- **Tab bar**: 1.5pt ink rule on top, canvas fill, four items (glyph 17pt + mono label). Selected: oxblood, filled glyph, 44×3pt bar hanging from the rule.
- **Reading bar** (detail): the top rule doubles as progress — 1.5pt ink track with a 3pt oxblood segment; bare glyph actions left, solid ink "Listen" right.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; content width 362pt. No inner padding on sections — rules touch both margins.
- Two-column moments use a 12–14pt gap with a 0.8pt column rule; the narrow column is fixed at 138pt.
- Section rhythm: 16–22pt above a heavy rule, 8pt from rule to italic section head, 9–11pt row padding.
- Each screen ends with a footer strip between two hairlines: oxblood glyph, italic note, mono page folio (`P. 2 / 6`).

## 6. Data, Media & Interactive States

- **Bar chart**: square 26pt ink bars on a 1.5pt baseline, serif bold value above each, mono weekday below; today's bar, value and label switch to oxblood. Three dotted gridlines at 30% ink; value labels sit on a newsprint knock-out so a gridline never strikes through a numeral. Captioned as "Fig. 2 —".
- **Deltas**: mono `▲ 38 MIN` in oxblood with a soft mono qualifier; never red/green.
- **Engraving**: plate ground, 0.7pt hatch at 16% ink, sun ≈ 54% of the short side with three 0.9pt rings, two sine hills (ink, then canvas with ink keyline), one glyph bird. 1pt ink frame, italic caption beneath.
- **Unread / read**: 6pt oxblood square + full-ink title vs. 60% ink title and a `READ` mono suffix.
- **Selected filter / tab**: ink label, oxblood count, 3pt oxblood underline. Pressed buttons invert (ink ↔ canvas); no scale or glow.

## 7. Do's & Don'ts

**Do**
- Open every screen with the dateline strip and double-rule masthead.
- Start each lead paragraph with an oxblood drop cap three lines deep.
- Let rules, not containers, separate content; pick the weight by level (2.5 / 0.8 / 0.8 at 25%).
- Caption every illustration and chart as a numbered figure.

**Don't**
- Don't round corners, add shadows, blurs or gradients.
- Don't introduce a third ink or use oxblood for buttons and body copy.
- Don't use sans-serif text, system `List`/`Form` styles or large navigation bars.
- Don't use photographs or remote images; illustration is drawn in two inks.
