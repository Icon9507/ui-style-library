---
version: alpha
name: Ember Orbit
description: "A warm, appetite-first iOS style: cream-to-apricot canvas, white hairline cards with a tinted tile inside, produce glyphs floating on dotted orbit rings around one hero dish, a segmented progress rail, and a single ember-to-amber gradient capsule for every primary action."
colors:
  primary: "#E8672C"
  accent: "#F7A928"
  light:
    canvas-top: "#FFFAF3"
    canvas-bottom: "#FDEEDB"
    surface: "#FFFFFF"
    inset: "#FFFBF6"
    hairline: "#F0E3D2"
    track: "#F1E5D4"
    ink: "#1C1612"
    secondary: "#6F6257"
    tertiary: "#A6978A"
    ember-deep: "#D4502A"
    ember: "#E8672C"
    amber: "#F7A928"
    leaf: "#5C9A4B"
    leaf-soft: "#E4EFD8"
    tint-peach: "#FDE5D2"
    tint-butter: "#FCEEC2"
    tint-rose: "#FBDCD6"
    rose-ink: "#D9716A"
  dark:
    canvas-top: "#1B1512"
    canvas-bottom: "#241A14"
    surface: "#2B211B"
    inset: "#322720"
    hairline: "#40322A"
    track: "#3A2D25"
    ink: "#FBF3EA"
    secondary: "#C2B2A4"
    tertiary: "#8A7A6D"
    ember-deep: "#DE5A32"
    ember: "#F07636"
    amber: "#F9B440"
    leaf: "#86C273"
    leaf-soft: "#2C3A26"
    tint-peach: "#4A3024"
    tint-butter: "#473C1E"
    tint-rose: "#472B28"
    rose-ink: "#EE9189"
typography:
  display: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.6px }
  title: { fontFamily: SF Pro, fontSize: 27px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 38px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.8px }
  card-title: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  section: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  lead: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.4 }
  row: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 600, lineHeight: 1.25 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  hero: 30px
  card: 26px
  card-small: 22px
  tile: 15px
  day: 16px
  chip: 9999px
  button: 9999px
  rail: 9999px
spacing:
  margin: 24px
  button-margin: 30px
  card-padding: 16px
  card-gap: 12px
  section-gap: 22px
  rail-height: 5px
  rail-gap: 5px
  button-height: 58px
  tab-height: 64px
---

# Design System: Ember Orbit (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Showcase product: **Ladle**, a fictional weekly dinner planner.

## 1. Visual Theme & Atmosphere

Ember Orbit feels like a kitchen at six in the evening: low warm light, nothing urgent. The canvas runs from warm cream (`#FFFAF3`) to soft apricot (`#FDEEDB`) with one faint peach bloom top-right. On it sit only **white cards** with a 1pt cream hairline and the **ember capsule** — a full-width pill travelling from burnt orange (`#D4502A`) through ember (`#E8672C`) to amber (`#F7A928`), glowing in its own colour.

The signature move is **the orbit**: a hero dish in a pale radial glow, ringed by dotted circles carrying bare ingredient glyphs at uneven angles. It shrinks down everywhere — one ring behind tonight's thumbnail, two in the recipe hero. Progress is always a **segmented rail** of 5pt capsules: done = gradient, current = 35% ember ghost, rest = cream track. Type is bold SF Pro in cocoa ink; money and counts use SF Pro Rounded. Leaf green marks only what is done, owned or saved.

**Key Characteristics:**
- Cream → apricot gradient canvas; never pure white, never grey
- One ember → amber capsule per screen, 58pt, glow `ember 30% / r16 / y9`
- Dotted orbit rings (1pt, dash 2/7, ember 22%) with floating produce glyphs
- White cards, 22–26pt radius, 1pt `#F0E3D2` hairline, shadow `#8A4B1E 7% / r14 / y6`
- Tile-in-card: tinted inset tile with one food glyph, label below
- Segmented rail with a two-sided caption; rounded bold numerals
- Floating white tab capsule; selected tab in a peach well

## 2. Color Palette & Roles

- **Ink** `#1C1612`: headlines, titles, row labels, numerals. **Secondary** `#6F6257`: supporting copy. **Tertiary** `#A6978A`: dates, right-hand captions, unselected tabs.
- **Canvas** `#FFFAF3 → #FDEEDB`: the only background, always a gradient.
- **Surface** `#FFFFFF`: cards, chips, icon buttons, tab capsule. **Inset** `#FFFBF6`: secondary pills inside cards.
- **Hairline** `#F0E3D2` (1pt): every card, chip and divider. **Track** `#F1E5D4`: empty rail segments, ring track, non-current bars.
- **Ember gradient** `#D4502A → #E8672C → #F7A928`: primary capsule, done rail segments, today's pill, current bar, the "add" dot.
- **Ember** `#E8672C` solo: chip icons, eyebrows, text links, selected tab. **Amber** `#F7A928` solo: sparkles and stars only.
- **Leaf** `#5C9A4B` on **Leaf soft** `#E4EFD8`: cooked ticks, pantry checks, savings pill.
- **Peach / Butter / Rose** `#FDE5D2` / `#FCEEC2` / `#FBDCD6`: tile backgrounds at 75–80% opacity. Rose ink `#D9716A` is the fourth chart category.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 31pt | 700 | −0.6 | Cover headline, centred, 2 lines |
| Title | SF Pro | 27–28pt | 700 | −0.5 | Screen title, recipe name |
| Figure | SF Pro Rounded | 38pt | 700 | −0.8 | Hero money value |
| Card title | SF Pro | 20pt | 700 | −0.3 | Tonight's dish |
| Section | SF Pro | 19pt | 700 | 0 | "Up next", "Ingredients" |
| Button | SF Pro | 18pt | 600 | 0 | Ember capsule label (15.5pt in the compact 46pt variant) |
| Lead | SF Pro | 17pt | 400 | 0 | Cover subtitle in Secondary |
| Row | SF Pro | 15.5pt | 600 | 0 | Ingredient and list rows |
| Meta | SF Pro | 13.5pt | 400 | 0 | Rail captions, durations, prices |
| Eyebrow | SF Pro | 13pt | 600 | 0 | "Tonight · 6:30 pm" in ember |
| Tab | SF Pro | 11pt | 600 | 0 | Tab labels |

Principles: sentence case everywhere, no all-caps. Prices and counts use `.monospacedDigit()` in rows and the rounded design when they are the headline.

## 4. Component & Surface Craft

- **Ember capsule**: 58pt tall, 30pt side margins, leading SF Symbol + white label, inner 1pt white 28% stroke. Compact 46pt variant sits inside a card beside an Inset outlined pill.
- **Tile-in-card**: white card (22pt radius, 9pt padding) holding a 70pt tinted tile (15pt radius) with a 40pt glyph and a white day badge; title and meta centred beneath.
- **Tonight card**: 26pt radius. 100pt peach thumbnail with one orbit ring; ember eyebrow, card title, meta; then compact capsule + "Swap" pill.
- **Day pill**: 70pt tall, 16pt radius, white + hairline. Today = vertical amber → ember fill with glow. Cooked = leaf check; upcoming = track dot.
- **Hero panel**: 30pt radius, 206pt peach gradient, white bloom, two orbit rings, 92pt dish glyph, 44pt white circular buttons, rating capsule bottom-left — controls are overlaid on the clipped panel with a 12pt inset so the orbit never crops them.
- **Ingredient row**: 56pt; 40pt tinted glyph tile, name + quantity, price, then a 26pt dot — ember gradient `plus` (to buy) or leaf-soft `checkmark` (in pantry). Dividers start at 66pt.
- **Tab capsule**: floating, 64pt tall, white, hairline, shadow `#8A4B1E 12% / r20 / y10`; selected = peach well + ember.

## 5. Layout, Spacing & Rhythm

- Screen margin 24pt; the primary capsule is inset to 30pt so it reads as a separate floating object.
- Card padding 14–18pt; sibling cards 12pt apart; 22pt before a section header, 12pt after.
- Header: Tertiary date line, 3pt, title; rail 18pt below, caption 8pt under that.
- One hero object per screen; on detail the capsule is pinned over a 28pt canvas fade.

## 6. Data, Media & Interactive States

- **Segmented rail**: one segment per unit (7 dinners, 5 steps), captioned left (what) and right (how much).
- **Bars**: 10pt-radius columns in track colour; only the current period takes the amber → ember fill. A dotted ember guide marks the budget. Columns span the full card width; the hero figure sits on its own single line under the label + delta-badge row. Paired stat tiles are top-aligned and equal height.
- **Ring**: 8pt stroke, round caps, angular amber → ember-deep sweep; glyph in the centre, count beside it.
- **Deltas**: leaf-soft capsule with a leaf arrow when spending fell; peach capsule when it rose. No red.
- **Pressed**: capsule scales to 0.98. **Disabled**: 45% opacity, gradient kept.

## 7. Do's & Don'ts

**Do**
- Keep exactly one ember capsule per screen.
- Float ingredients at uneven angles and radii — scattered, not clock-like.
- Caption every rail on both sides.
- Use leaf green only for finished, owned or saved.

**Don't**
- Don't flatten the canvas to one colour or use cool greys.
- Don't fill cards with the ember gradient; it belongs to capsules, rails, today's pill and the current bar.
- Don't put orbit glyphs inside bordered circles — they float bare.
- Don't use red for overspend; use ember-deep text on peach.
- Don't use system `List`/`Form` styles, large nav bars or all-caps labels.
