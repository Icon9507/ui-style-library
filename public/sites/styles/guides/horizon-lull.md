---
version: alpha
name: Horizon Lull
description: "A soft, memory-keeping iOS style: every screen sits on a vertical horizon gradient that fades from pale sky blue through haze into warm sand. A lowercase serif speaks in a hushed voice, photographs float as rounded cards with blue-tinted shadows, frosted white panels hold the data, and every choice resolves with the same pair of pills — outlined ink and solid ink-navy. One apricot dot is the only warm accent."
colors:
  primary: "#0E1B26"
  accent: "#5FA8D8"
  light:
    sky-top: "#D6EAF7"
    sky-mid: "#A9D3EE"
    haze: "#D3D9DC"
    sand: "#EDD9C0"
    sand-deep: "#E4C9A8"
    surface: "#FFFFFF"
    paper: "#FBF1E2"
    ink: "#0E1B26"
    text: "#24333F"
    secondary: "#5B6B77"
    tertiary: "#8D9BA5"
    tide-light: "#9CCDEC"
    tide: "#5FA8D8"
    tide-deep: "#3C86BA"
    apricot: "#E9955C"
    hairline: "#0E1B261A"
typography:
  wordmark: { fontFamily: New York, fontSize: 50px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -1px }
  display: { fontFamily: New York, fontSize: 38px, fontWeight: 500, lineHeight: 1.05, letterSpacing: -0.9px }
  promise: { fontFamily: New York, fontSize: 31px, fontWeight: 500, lineHeight: 1.08, letterSpacing: -0.6px }
  figure: { fontFamily: New York, fontSize: 64px, fontWeight: 400, lineHeight: 1.0, letterSpacing: -2px }
  card-title: { fontFamily: New York, fontSize: 18px, fontWeight: 500, lineHeight: 1.2 }
  note: { fontFamily: New York, fontSize: 17px, fontWeight: 400, lineHeight: 1.45 }
  caption: { fontFamily: New York, fontSize: 15px, fontWeight: 500, lineHeight: 1.2 }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 500, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  micro: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  day-cell: 10px
  day-chip: 18px
  photo: 20px
  hero-photo: 30px
  panel: 24px
  figure-panel: 26px
  pill: 9999px
  tab-capsule: 9999px
spacing:
  margin: 20px
  panel-padding: 18px
  grid-gap: 12px
  panel-gap: 14px
  section-gap: 26px
  pill-height: 50px
  pill-gap: 14px
  tab-height: 62px
---

# Design System: Horizon Lull (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Horizon Lull looks like standing on a beach at ten in the morning: pale sky above, a band of sea haze, warm sand under your feet. That is literally the background — a single vertical gradient from sky `#D6EAF7` through `#A9D3EE`, a grey haze `#D3D9DC`, into sand `#EDD9C0`. There is no flat canvas colour anywhere. On the cover the gradient is saturated; on working screens it is washed out so content stays readable, but the sand always returns at the bottom edge.

The product is a private album of "pieces" — photos, notes, places — so the UI steps back. Type is **lowercase serif**, hushed and diary-like. Photographs are the only saturated things on screen; they sit as rounded cards with a **blue-tinted shadow** so they appear to float in air rather than rest on paper. Data lives in **frosted white panels** (white at 62% with a bright 1pt white rim). Actions are always the same two capsules: outlined ink, solid ink-navy `#0E1B26`.

**Key Characteristics:**
- Full-bleed horizon gradient: sky → haze → sand, never a solid background
- Lowercase serif (New York 500) for wordmark, headlines, captions and figures; SF Pro for metadata
- Peeking carousel: one hero photo centred, neighbours cropped by both screen edges at ~80% opacity
- Photo cards 20–30pt continuous radius, shadow `#3C86BA 14–28% / r14–24 / y8–14`
- Frosted panels: white 62%, 1pt white 90% rim, 24pt radius
- Paired pills, 50pt tall: 1.2pt ink outline + solid ink-navy with white label
- Floating white tab capsule plus a detached ink "+" circle

## 2. Color Palette & Roles

### Horizon (background only)
- **Sky top** `#D6EAF7`, **Sky mid** `#A9D3EE`, **Haze** `#D3D9DC`, **Sand** `#EDD9C0`. Cover stops: 0 / 0.50 / 0.70 / 0.86. Working screens use the washed set `#D6EAF7 → #E6F1F8 → #F1EFEA → #F1E3D0`.

### Ink
- **Ink** `#0E1B26`: headlines, solid pill, selected day chip, "+" button, the peak bar in a chart.
- **Text** `#24333F`: note body, row titles.
- **Secondary** `#5B6B77`: sublines, legal copy, units.
- **Tertiary** `#8D9BA5`: weekday letters, unselected tabs, future days.

### Tide (the data colour)
- **Tide light** `#9CCDEC`, **Tide** `#5FA8D8`, **Tide deep** `#3C86BA`. One hue, three depths. Used for the wordmark, heat-map cells, bars, icon wells (light at 40%), small positive deltas and shadows. Never for buttons.

### Warmth
- **Sand / Paper** `#EDD9C0` / `#FBF1E2`: note-card gradient, the "links" segment.
- **Apricot** `#E9955C`: quote mark on a note, the "best day" dot on the calendar, the "places" segment. At most two apricot marks per screen.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | New York | 50 / 30pt | 600 | −1.0 | Cover / in-app header, blue gradient fill |
| Display | New York | 38pt | 500 | −0.9 | Screen title, two lines, lowercase |
| Promise | New York | 31pt | 500 | −0.6 | Centred cover headline |
| Figure | New York | 64pt | 400 | −2.0 | Hero statistic; unit in SF Pro 17 secondary |
| Card title | New York | 18–22pt | 500 | 0 | Panel headings, section heads |
| Note | New York | 16.5–17pt | 400 | 0 | Written memories, line spacing +5 |
| Pill | SF Pro | 17pt | 500 | 0 | Button labels, lowercase |
| Body | SF Pro | 15pt | 400 | 0 | Sublines, row titles |
| Meta | SF Pro | 13pt | 500 | 0 | Timestamps, deltas, tags |

Principles: everything the user wrote or the product says in its own voice is lowercase serif. Proper nouns (places, people) keep capitals and are set in SF Pro. Numbers in rows use `.monospacedDigit()`; serif figures stay proportional.

## 4. Component & Surface Craft

- **Photo piece**: full-column width, 20pt continuous radius, bottom scrim 120pt tall (black 0 → 46% → 66%), soft text shadow, serif caption + SF 11.5 time in white, 12pt inset. Blue-tinted shadow.
- **Note piece**: paper→sand vertical gradient, 20pt radius, 15pt padding; apricot `quote.opening` glyph, serif text, `note · 8:05 am` meta.
- **Place piece**: Canvas mini-map (sand land, `#B5D8EF` water, white roads, dashed tide trace, ink pin with halo) over a white caption block with name, street, `mappin` visit count.
- **Frosted panel**: white 62%, 1pt white rim, 24pt radius, 18pt padding, shadow `#3C86BA 10% / r18 / y8`.
- **Pills**: capsule, 50pt tall. Outlined = clear fill + 1.2pt Ink stroke (filled sand-white `#F4E9DA` when it floats over scrolling content). Solid = Ink fill, white label. On the cover they stack at 204pt wide; elsewhere they sit side by side at equal width.
- **Day chip**: 74pt tall, 18pt radius; weekday (SF 11.5), date (serif 19), 5pt tide dot when the day has pieces. Today is solid Ink with white type.
- **Tab capsule**: white 97% capsule with four items, sitting on a sand `#F1E3D0` fade so scrolled content dissolves beneath it; the selected one gets a tide-light 38% inner capsule. A separate 62pt Ink circle with a white plus sits to its right.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; the detail hero photo breaks it to 12pt so it feels larger than the text column.
- Feed is a two-column staggered grid, 12pt gutters, mixed card heights (150–222pt) so photos, notes and places interleave.
- Panels stack with 14pt gaps; section titles sit 26pt below the previous block.
- Scroll content keeps a 120–130pt bottom inset for the floating tab capsule or action pills.

## 6. Data, Media & Interactive States

- **Month heat-map**: 7-column grid, 36pt cells, 10pt radius, five tide steps (0 = white 55%, 1–3, 4–6, 7–9, 10+). Date numerals turn white from the fourth step. The fullest day carries one apricot dot.
- **Weekday bars**: capsule columns, tide-light→tide gradient; the tallest is solid Ink with its value in Ink. Values above, letters below.
- **Kind split**: one 14pt segmented bar, 3pt gaps, 6pt radius; legend beneath pairs a dot + label with a serif count.
- **Deltas**: `arrow.up.right` + SF 13 medium in Tide deep. No red or green anywhere.
- **Photographs** are drawn with Canvas (dusk wing, park bench, doorway, inlet, café table, window light) — warm and saturated against the cool chrome.
- **Selected state**: Ink fill (day chip, segment) or a tide-light well (tab). **Disabled / future**: white 30% surface with Tertiary type.

## 7. Do's & Don'ts

**Do**
- Let the gradient show: keep panels translucent and leave generous gaps so sky and sand read through.
- Write product copy in lowercase serif and keep it short and unhurried.
- Use one blue hue at three depths for all data.
- End every decision with the outlined + solid ink pair.

**Don't**
- Don't use a flat white, grey or black background.
- Don't colour buttons blue or apricot — actions are ink only.
- Don't use uppercase eyebrows, bold sans headlines or system grouped lists.
- Don't exceed two apricot marks on a screen.
