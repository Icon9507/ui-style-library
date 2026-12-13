---
version: alpha
name: Laurel Stanza
description: "A hushed, literary iOS style for reading one line at a time: a cool paper-white canvas, shadow-lifted white cards with no borders, New York serif for every title and every quoted line, small grey SF Pro for chrome, one solid black capsule per screen, and a single crimson reserved for the line being read. A fading wheel picker, a thin line rail and a Canvas-drawn laurel emblem are the signature objects."
colors:
  primary: "#0B0B0C"
  accent: "#A3262E"
  light:
    canvas: "#F5F9FA"
    surface: "#FFFFFF"
    well: "#ECEFF0"
    well-soft: "#F3F5F6"
    hairline: "#E3E7E9"
    ink: "#0B0B0C"
    text: "#222426"
    secondary: "#858B8F"
    tertiary: "#B5BABD"
    crimson: "#A3262E"
    amber: "#E0A91B"
  dark:
    canvas: "#0E1011"
    surface: "#1A1D1F"
    well: "#25292B"
    well-soft: "#1F2325"
    hairline: "#2E3336"
    ink: "#F4F6F7"
    text: "#DDE1E3"
    secondary: "#8E9599"
    tertiary: "#5C6266"
    crimson: "#E0646B"
    amber: "#E8B93A"
typography:
  display: { fontFamily: New York, fontSize: 30px, fontWeight: 400, lineHeight: 1.15, letterSpacing: -0.4px }
  screen-title: { fontFamily: New York, fontSize: 34px, fontWeight: 400, lineHeight: 1.1, letterSpacing: -0.6px }
  figure: { fontFamily: New York, fontSize: 54px, fontWeight: 400, lineHeight: 1.0, letterSpacing: -1px }
  reference: { fontFamily: New York, fontSize: 29px, fontWeight: 400, lineHeight: 1.15, letterSpacing: -0.3px }
  line: { fontFamily: New York, fontSize: 27px, fontWeight: 500, lineHeight: 1.3, letterSpacing: -0.2px }
  quote: { fontFamily: New York Italic, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  eyebrow: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 1.3px }
  pill: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  chip: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  thumb: 16px
  inset: 16px
  tile: 22px
  card: 26px
  hero-card: 28px
  pill: 9999px
  chip: 9999px
  glyph: 9999px
spacing:
  margin: 20px
  card-padding: 22px
  card-gap: 14px
  feed-gap: 16px
  pill-height: 60px
  inner-pill-height: 50px
  chrome-button: 40px
  action-button: 46px
  rail-inset: 12px
---

# Design System: Laurel Stanza (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Laurel Stanza looks like a reading room at eight in the morning. The canvas is a cool paper-white (`#F5F9FA`) with the faintest blue cast — it is not grey and not pure white, which is what lets pure-white cards read as sheets resting on it. Cards carry **no border at all**; they are separated from the canvas only by a wide, low shadow (`black 7% / r18 / y8`).

Type does the decorating. **New York serif, regular weight**, sets every headline, every reference (`Sonnet 29 : 10–12`), every quoted line and even the study prose, so the interface feels typeset rather than assembled. SF Pro appears only as small grey scaffolding: ledes, tracked uppercase eyebrows, chips, tab labels.

Two inks only: **black** (`#0B0B0C`) for the one capsule action per screen, **crimson** (`#A3262E`) for the line being read. Signature objects: a fading wheel picker, a thin left line rail, and a Canvas-drawn laurel emblem in a white tile.

**Key Characteristics:**
- Cool paper canvas `#F5F9FA`; borderless white cards, 26–28pt continuous radius, shadow `black 7% / r18 / y8`
- New York regular for headlines, references, quotes and study prose; SF Pro only for grey chrome
- One solid black capsule CTA per screen (60pt page-level, 50pt inside a card)
- Wheel picker: 5 rows fading 16% → 42% → 100%, selected row on a `#ECEFF0` capsule well

## 2. Color Palette & Roles

### Ink & action
- **Ink** `#0B0B0C`: headlines, references, black capsule fill, completed day dots, bars, progress fill, selected tab.
- **Secondary** `#858B8F`: ledes, eyebrows, meta lines, chip labels, counts.
- **Tertiary** `#B5BABD`: unselected tabs, rail ticks, disclosure chevrons, swipe hints.

### Surfaces
- **Canvas** `#F5F9FA` — the only page background.
- **Surface** `#FFFFFF` — cards, tiles, circular buttons, emblem tile, tab bar.
- **Well** `#ECEFF0` — wheel selection capsule, topic capsule, progress track, empty day dots, rail track.
- **Hairline** `#E3E7E9` — outlined chips (1pt) and the tab bar top edge (0.5pt). Never around cards.

### Accent discipline
- **Crimson** `#A3262E`: the verse on the immersive reader; today's ring/dot and today's bar on stats. Maximum one crimson object group per screen. Never a button fill, never an icon tint.

Contrast: Ink on Canvas 18.6:1; Crimson on Canvas 7.6:1; Secondary on Surface 3.6:1 (metadata only, ≥13pt or tracked caps).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | New York | 30pt | 400 | −0.4 | Centred cover headline, 2 lines |
| Screen title | New York | 34pt | 400 | −0.6 | Left-aligned tab title |
| Figure | New York | 54pt | 400 | −1.0 | Streak numeral; unit in SF 16 secondary |
| Reference | New York | 29pt | 400 | −0.3 | Card title such as `Sonnet 29 : 10–12` |
| Line | New York | 27pt | 500 | −0.2 | Crimson verse, centred, line spacing +6 |
| Quote | New York Italic | 15pt | 400 | 0 | Quoted lines under the reference |
| Pill | SF Pro | 18 / 16pt | 600 | 0 | Capsule labels |
| Eyebrow | SF Pro | 11pt | 600 | +1.3 | `WHAT IT MEANS`, `DID YOU KNOW?` |
| Meta / Chip | SF Pro | 13.5 / 12.5pt | 400 / 500 | 0 | Day counts, chips |

Principles: serif is never bold — hierarchy comes from size and colour. Verse and headlines are centred; study prose is left-aligned.

## 4. Component & Surface Craft

- **Card**: white, 26pt radius (28pt for hero/feed cards), 18–22pt padding, two-layer shadow (`7% r18 y8` + `3% r2 y1`), no stroke.
- **Black capsule**: full capsule, Ink fill, white SF 600 label. 60pt tall with 44pt side margins at page level; 50pt tall, full card width inside a card. One per screen.
- **Wheel picker**: three columns (138 / 34 / 34pt, 34pt gaps). Row heights 20·28·36·28·20; sizes 13·17·20·17·13; opacity 16·42·100·42·16%. Selected row sits on a Well capsule that overhangs the text by 14pt each side.
- **Inset box**: Well-soft, 16pt radius, 14pt padding; eyebrow with amber bulb, then serif 15.
- **Chrome circle / pill**: 40pt white circle or capsule, shadow `8% r8 y3`, Ink glyph or SF 13 600 label; action circles on the reader are 46pt, stacked 14pt apart on the trailing edge with grey counts beneath.
- **Emblem tile**: 92pt white rounded square (22pt radius) holding the Canvas laurel — 22 paired leaf ellipses on an open ring.
- **Tab bar**: flat opaque Surface with 0.5pt Hairline on top; 4 items; selected = filled glyph + bold Ink label, others Tertiary.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (26pt for the cover's showcase cards); card gap 14pt; feed gap 16pt. Stat tiles in a row share one height and keep labels on a single line.
- Cover: wordmark → 20pt → headline → 12pt → lede → 26pt → cards. The CTA floats over a canvas gradient so lower cards dissolve instead of being cut.
- Feed: one full card in view, with the action row of the previous card (its top edge running off-screen behind the status bar) and the head of the next peeking above and below — the list is always visibly continuous.
- Reader: emblem 96pt from top, verse optically centred with 50pt side padding, rail 12pt from the leading edge, actions 18pt from the trailing edge.

## 6. Data, Media & Interactive States

- **Progress track**: 8–10pt capsule, Well track, Ink fill, percentage in SF 13 600 on the right.
- **Week dots**: 32pt circles — done = Ink with white checkmark; today = white with 1.5pt crimson ring and 6pt crimson centre; upcoming = Well.
- **Bar chart**: 12pt-wide capsule bars, height = minutes × 3pt, Ink; today crimson; empty days a 12pt Well stub. Value above in SF 11, weekday below. No axes or gridlines.
- **Line rail**: 3pt Well track, 1pt ticks per line, 5×22pt Ink thumb, current number in SF 10.5 bold to its right; first/last numbers in Tertiary at the ends.
- **Media**: no photographs or remote images; every illustration is SwiftUI shapes or Canvas.

## 7. Do's & Don'ts

**Do**
- Set every title, reference and quotation in New York regular and centre the verse.
- Keep cards borderless and let the soft shadow carry separation on the cool canvas.
- Use one black capsule per screen and keep crimson for the line being read.

**Don't**
- Don't add strokes, tints or gradients to cards, or colour to buttons and icons.
- Don't bold the serif or use it for chrome; don't use SF Pro for verse.
- Don't introduce a second accent — status is expressed with fill vs. well, not with green or red.
