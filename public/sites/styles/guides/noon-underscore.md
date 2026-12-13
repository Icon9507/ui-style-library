---
version: alpha
name: Noon Underscore
description: "A loud-but-tidy business-news iOS style: pure white newsprint canvas, heavy black grotesque headlines with tight tracking, and exactly one electric-blue underscore that marks whatever is selected, titled or live. Stories are separated by round-dot dotted rules instead of cards, images are square-cornered and full-bleed, and a single amber sunburst block announces the audio briefing."
colors:
  primary: "#0B0B0D"
  accent: "#0A32FF"
  light:
    canvas: "#FFFFFF"
    surface: "#FFFFFF"
    bone: "#F4F1EA"
    ink: "#0B0B0D"
    body: "#1D1D21"
    meta: "#5C5C61"
    faint: "#98989D"
    hairline: "#DEDEDE"
    rule: "#C9C9CC"
    card-stroke: "#CFCFD2"
    blue: "#0A32FF"
    sun: "#FCEB66"
    honey: "#F9D36A"
    amber: "#F5A742"
    pill-cream: "#FFF8DC"
    up: "#0B8A4B"
    down: "#D6311F"
  dark:
    canvas: "#0B0B0D"
    surface: "#151518"
    bone: "#1E1D1A"
    ink: "#FFFFFF"
    body: "#E6E6EA"
    meta: "#A0A0A6"
    faint: "#6B6B70"
    hairline: "#2A2A2E"
    rule: "#3A3A3F"
    card-stroke: "#333338"
    blue: "#4D6BFF"
    sun: "#FCEB66"
    honey: "#F9D36A"
    amber: "#F5A742"
    pill-cream: "#FFF8DC"
    up: "#3CCB83"
    down: "#FF6A57"
typography:
  wordmark: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -1.2px }
  figure: { fontFamily: SF Pro, fontSize: 60px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -2px }
  headline: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -1px }
  section: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.8px }
  hero-title: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 800, lineHeight: 1.18, letterSpacing: -0.6px }
  row-title: { fontFamily: SF Pro, fontSize: 17.5px, fontWeight: 800, lineHeight: 1.22, letterSpacing: -0.35px }
  topic: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 500, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.5 }
  deck: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 500, lineHeight: 1.35 }
  eyebrow: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.7px }
  tag: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.7px }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  image: 0px
  tag: 2px
  card-image: 10px
  level-card: 14px
  card: 18px
  pill: 9999px
spacing:
  margin: 24px
  row-padding: 18px
  card-padding: 20px
  card-gap: 14px
  section-gap: 28px
  underscore-height: 4px
  thumb: 100px
  tab-height: 58px
---

# Design System: Noon Underscore (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Noon Underscore is a tabloid-confident business paper folded into a phone. The canvas is **pure white** — not cream, not grey — and nearly everything on it is **ink black** set in a heavy grotesque (SF Pro at weight 800–900 with tight negative tracking). Headlines do the decorating; there are almost no boxes, shadows or tints around them.

The signature is **the underscore**: a short, square-ended bar of electric blue (`#0A32FF`). It trails the wordmark (`NOON▁`), sits under the selected topic, under every section title as a 28×4pt rule, and becomes the fill of the one "live" datum on a chart. Blue never appears as a large surface — it is punctuation.

Structure comes from rules, not containers. A 1pt grey hairline closes the masthead and the topic strip; a solid `#C9C9CC` rule ends a block; **round-dot dotted rules** separate stories in a list and columns in a stat row. Photography slots are square-cornered and full-bleed, with a white tab cut into the bottom-left of the hero so the eyebrow reads on paper, not on picture.

**Key Characteristics:**
- White canvas `#FFFFFF`, ink `#0B0B0D`, zero shadows on content
- Heavy grotesque headlines (800) with −0.35 to −1.0pt tracking; black (900) for wordmark and figures
- Electric-blue underscore `#0A32FF`: 4pt tall, square ends, 28pt wide under section titles
- Dotted rules: 1.6pt round dots on a 5pt pitch in `#98989D`
- Flat white tab bar with a top hairline; selected = filled glyph in ink, never blue

## 2. Color Palette & Roles

### Ink
- **Ink** `#0B0B0D`: every headline, the wordmark, chart bars, bullets, the floating listen bar fill.
- **Meta** `#5C5C61`: read times, datelines, unselected tabs, stat labels.

### Paper & rules
- **Canvas** `#FFFFFF`: the only page colour.
- **Bone** `#F4F1EA`: the Gist box, skeleton loaders, the candlestick illustration ground.
- **Hairline** `#DEDEDE` (1pt): under masthead, under topic strip, above tab bar.

### Accent discipline
- **Blue** `#0A32FF`: underscore, selected-topic bar, Exclusive tag, today's bar, leading topic bar, play button, queue numerals. Never body text, never a background wash.
- **Sunburst** `#FCEB66 → #F9D36A → #F5A742` radial: briefing banner and the level card. Text on it is ink at 62–100% opacity.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro | 31pt | 900 | −1.2 | `NOON` + blue underscore, masthead |
| Figure | SF Pro | 60pt | 900 | −2.0 | Weekly reading time; units 22pt 800 |
| Headline | SF Pro | 30pt | 800 | −1.0 | Article title, Pulse title |
| Section | SF Pro | 25–28pt | 800 | −0.8 | "7 Must Reads", "Editor's Picks" |
| Hero Title | SF Pro | 24pt | 800 | −0.6 | Lead story under the hero image |
| Row Title | SF Pro | 17.5pt | 800 | −0.35 | List stories, card titles (18.5pt) |
| Body | SF Pro | 17pt | 400 | 0 | Article copy, 6pt line spacing |
| Eyebrow | SF Pro | 12pt | 800 / 600 | +0.7 | CATEGORY + N MIN READ |
| Tag | SF Pro | 11pt | 800 | +0.7 | Exclusive / The Big Read |

Principles: weight carries hierarchy, not colour or size jumps. Headlines are sentence case; only eyebrows, tags and tiny labels are uppercase. Numerals in rows and axes use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Topic strip**: heavy `+`, then topics separated by a vertical trio of 2pt grey dots. Selected topic is heavy with a 3.5pt blue bar flush to the strip's bottom hairline.
- **Hero**: full-bleed 244pt image; a white tab (full width minus 24pt on the right) rises from its bottom edge and holds the eyebrow; title follows on paper.
- **Story row**: eyebrow, 9pt gap, row title; 100×76 thumbnail top-aligned at right; 18pt vertical padding; dotted rule between rows, inset 24pt.
- **Pick card**: 234pt wide, 18pt radius, 1pt stroke, 20pt padding; 194×130 image with 10pt radius; title capped at 3 lines; `by Author` bold; 34pt circular audio button + duration. The playing card's button turns solid blue with a pause glyph.
- **Gist box**: bone fill, square corners, 4pt blue bar on the leading edge, blue caps label, 6pt square ink bullets.
- **Floating listen bar** (article only): ink capsule, 60pt tall, 40pt blue play disc, 3pt white progress line, shadow `black 22% / r18 / y8` — the single shadow in the system.
- **Tab bar**: flat white, hairline on top, 5 items, 20pt glyphs; selected = filled glyph + bold label in ink.

## 5. Layout, Spacing & Rhythm

- Screen margin 24pt everywhere; images ignore it and run edge to edge.
- Section title sits 24–28pt below the preceding rule; its blue underscore 9pt below the title; subline 12pt below that.
- Rows breathe at 18pt top and bottom; cards sit 14pt apart and scroll horizontally with a visible peek of the next card.

## 6. Data, Media & Interactive States

- **Bars**: square-cornered, 26pt wide, ink; today's bar is blue with its value in blue above. Bars stand directly on a 2pt ink baseline; dotted gridlines sit exactly at 20/40/60 on the bar scale with right-aligned faint labels, and today's value is knocked out on canvas so no rule runs through it.
- **Topic share**: 10pt-tall square bars on a shared scale; the leader and its percentage are blue, the rest ink; rows split by dotted rules.
- **Illustration**: flat Canvas art — sky-blue harbour with colour-block containers, amber skyline, green wafer, lilac orbit, bone candlesticks. Square crops, no overlays or gradient scrims.

## 7. Do's & Don'ts

**Do**
- Put the blue underscore under every section title and the selected topic — same height, square ends.
- Separate list items with dotted rules and blocks with a solid grey rule.
- Let images run full-bleed and square; keep headlines directly on white.

**Don't**
- Don't tint backgrounds blue or use blue for paragraphs and links in bulk.
- Don't wrap stories in shadowed cards; the only outlined cards are the horizontal picks.
- Don't round hero or thumbnail corners, and don't lay text over photographs.
- Don't use more than one sunburst block per screen, or put white text on it.
