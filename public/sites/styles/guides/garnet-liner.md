---
version: alpha
name: Garnet Liner
description: "A music-monthly reader with the confidence of a printed masthead: a garnet leather cover with stacked white poster capitals, a flat garnet mast bar, a pitch-black tab rail whose only selected colour is highlighter yellow, square-cornered cream story tiles with full-height sleeve art, and serif section heads that trail a thin ink rule to the margin. A cream record-crate divider tab with marker lettering is the one handmade gesture."
colors:
  primary: "#B3151B"
  accent: "#F6E636"
  light:
    canvas: "#FFFFFF"
    surface: "#F3F0EC"
    surface-deep: "#E7E2DA"
    mast: "#B3151B"
    mast-deep: "#7A0A10"
    rail: "#0A0A0A"
    ink: "#1B1B1B"
    secondary: "#5E5A55"
    tertiary: "#9A958E"
    rule: "#2A2A2A"
    hairline: "#DDD8D0"
    highlight: "#F6E636"
    search: "#2AA5D6"
    marker-ink: "#1E2A5E"
    divider-card: "#EFE9DC"
  dark:
    canvas: "#121010"
    surface: "#1F1B1A"
    surface-deep: "#2A2523"
    mast: "#9E1218"
    mast-deep: "#5C070B"
    rail: "#000000"
    ink: "#F4F1EC"
    secondary: "#B0AAA2"
    tertiary: "#77716A"
    rule: "#E4DFD7"
    hairline: "#38322F"
    highlight: "#F6E636"
    search: "#4DBBE6"
    marker-ink: "#1E2A5E"
    divider-card: "#E6DFD0"
typography:
  poster: { fontFamily: Gill Sans, fontSize: 62px, fontWeight: 700, lineHeight: 0.88, letterSpacing: 0px }
  wordmark: { fontFamily: Gill Sans, fontSize: 30px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.5px }
  eyebrow: { fontFamily: Gill Sans, fontSize: 11px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.8px }
  section: { fontFamily: New York, fontSize: 27px, fontWeight: 400, lineHeight: 1.1, letterSpacing: -0.3px }
  headline: { fontFamily: New York, fontSize: 34px, fontWeight: 400, lineHeight: 1.08, letterSpacing: -0.7px }
  figure: { fontFamily: New York, fontSize: 50px, fontWeight: 400, lineHeight: 1.0, letterSpacing: -1px }
  article: { fontFamily: New York, fontSize: 17px, fontWeight: 400, lineHeight: 1.45 }
  tile-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 700, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.4 }
  tab: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.0 }
  marker: { fontFamily: Marker Felt, fontSize: 19px, fontWeight: 700, lineHeight: 1.1, letterSpacing: 0.6px }
rounded:
  tile: 0px
  card: 0px
  tag: 0px
  search: 9999px
  stamp: 9999px
  play: 9999px
  divider-tab: 9px
spacing:
  margin: 16px
  mast-height: 54px
  rail-height: 62px
  tile-height: 136px
  tile-gap: 16px
  section-gap: 28px
  head-to-content: 16px
  hero-height: 176px
  search-overlap: 28px
---

# Design System: Garnet Liner (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Garnet Liner looks like a music monthly that has been bound, not coded. The first thing you meet is **garnet leather**: a deep red (`#B3151B` falling to `#6E080D`) with a pebbled grain, a warm spotlight a third of the way down and a heavy vignette at the corners. On it, a stack of white Gill Sans capitals is set tight like a gig poster, each line hard-shadowed 3pt down and right. A black record with a yellow label slides out of a cream sleeve at the foot of the page.

Inside, the app turns into print. The canvas is plain white, the masthead is a flat garnet bar with a chunky shadowed wordmark, and the tab rail is pure black with white glyphs. Exactly one tab is **highlighter yellow** (`#F6E636`) — the same yellow that fills the "COVER STORY" tag, the record label and the punched reward stamps. Content sits in **square-cornered cream tiles** (`#F3F0EC`) with no border and no shadow; a full-height square of sleeve art closes the right end. Section heads are regular-weight serif with a 1pt ink rule running from the title's cap height to the right margin.

The one handmade touch is the **divider tab**: a cream trapezoid crate card lettered in navy marker, tilted −1.6°, used once per screen at most.

**Key Characteristics:**
- Garnet leather cover: three-stop red gradient, pebble grain, warm spotlight, black vignette
- White Gill Sans Bold poster stack with a 3pt hard offset shadow, no blur
- Black tab rail; the selected item is yellow `#F6E636`, no pill, no indicator
- Square cream tiles `#F3F0EC`, 136pt tall, 136pt sleeve art flush right
- Serif section head (New York 27) + 1pt `#2A2A2A` rule to the margin
- Zero corner radius on content; circles only for stamps, record and play button

## 2. Color Palette & Roles

### Brand
- **Garnet** `#B3151B`: mast bar, cover footer, lead bar in a chart, rating stars, drop cap, quote spine, eyebrow text.
- **Garnet Deep** `#7A0A10` / **Night** `#3D0508`: bottom of the leather gradient, record spindle, art shadows.
- **Highlight Yellow** `#F6E636`: selected tab, cover-story tag fill, record label, earned stamps, audio progress, play button. Always carries ink text, never white.

### Print neutrals
- **Paper** `#FFFFFF` — the reading canvas and the status area.
- **Cream** `#F3F0EC` — story tiles, pull-quote block, chart tracks. **Cream Deep** `#E7E2DA` for empty stars.
- **Ink** `#1B1B1B` — headlines, tile text, default chart bars, rules (`#2A2A2A`).
- **Secondary** `#5E5A55` standfirsts and units; **Tertiary** `#9A958E` bylines and axis letters.
- **Rail Black** `#0A0A0A` — tab rail and audio rail only.

### Utility
- **Search Cyan** `#2AA5D6`: the search capsule outline and placeholder. Nowhere else.
- **Marker Navy** `#1E2A5E` on **Divider Card** `#EFE9DC`: divider tab only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Poster | Gill Sans | 62pt | Bold | 0 | Cover stack, caps, −8pt line gap |
| Wordmark | Gill Sans | 30pt | Bold | −0.5 | Mast bar, white over 35% black offset copy |
| Eyebrow | Gill Sans | 11pt | Bold | +1.8 | Tags, issue line, quote credit, caps |
| Section | New York | 27pt | Regular | −0.3 | Section heads with rule |
| Headline | New York | 34pt | Regular | −0.7 | Article title |
| Figure | New York | 50pt | Regular | −1.0 | Stat numerals; unit in SF 16 medium |
| Article | New York | 17pt | Regular | 0 | Body copy, 5pt line spacing; quote 21 italic |
| Tile Title | SF Pro | 16.5pt | Bold | 0 | One line, truncates |
| Tile Dek | SF Pro | 15.5pt | Regular | 0 | Two lines, may be caps, ends in an ellipsis |
| Marker | Marker Felt | 19pt | Wide | +0.6 | Divider tab only, caps |

Principles: Gill Sans shouts, the serif narrates, SF Pro labels. Serif is never bold — weight comes from size. Counts and times use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Mast bar**: 54pt, garnet (`#BD181F` → `#A91117`), 16pt side padding. Left: wordmark. Right: person glyph over an 11.5pt name, then a menu of three 30×2.5pt white bars 6pt apart. The status area above stays white.
- **Search slab**: white rectangle, shadow `black 14% / r6 / y3`, 10pt padding, inset 20pt from the screen edge, overlapping the hero by 28pt. Inside: 34pt capsule, 1.2pt cyan stroke, cyan placeholder, ink magnifier.
- **Story tile**: 136pt tall, square. Text block on cream with 10pt left / 22pt right padding, title starting 28pt from the top; 18pt bookmark bottom-right (garnet when saved). Art is a 136pt square flush right.
- **Tab rail**: black to the bottom edge; four equal columns, 19pt glyph over label, 5pt gap.
- **Highlight card**: 214pt tall, square, sleeve art full-bleed under a black scrim (0% at 28% → 66% at 58% → 88% at the bottom) so the white serif title never sits on bare art; title carries a soft `black 45% / r3 / y1` shadow. Dek is one line and written to fit — no truncation.
- **Audio rail**: rail black with a 3pt yellow progress line on top; 42pt record, title over a single-line 12.5pt meta (`Reader · elapsed / total`), 15s-back glyph, 40pt yellow pause button.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt; tiles and cards run the full content width (370pt on a 402pt device).
- Section head sits 28pt below the previous block; content starts 16pt under the head; tiles are 16pt apart.
- The cover reserves the top 55% for type and lets the record and sleeve bleed off the left, right and bottom; a 72pt garnet footer holds five 11pt page dots (left, 40pt inset) and `SKIP` (right).

## 6. Data, Media & Interactive States

- **Week bars**: seven square-ended columns on a 1pt ink baseline, ink fill, max height 74pt. Only the peak day turns garnet and prints its value above; its weekday letter turns garnet too.
- **Delta**: `arrow.up.right` + SF 12.5 semibold in garnet. No green, no red-as-warning.
- **Selected / saved**: yellow on black, garnet on paper. **Pressed**: 85% opacity, no scale.

## 7. Do's & Don'ts

**Do**
- Keep every content surface square-cornered; let circles belong to records, stamps and the play button.
- Run the 1pt ink rule from each section head to the right margin.
- Use yellow once per region: one tab, one tag, one control.
- Limit the divider tab to one appearance per screen.

**Don't**
- Don't round tiles, add card shadows or draw borders around cream surfaces.
- Don't put white text on yellow or use yellow on white paper as text.
- Don't set the serif in bold, or the poster face in lower case for headlines.
- Don't use cyan outside the search capsule.
- Don't tint the tab rail or add a selection pill — colour change is the whole state.
