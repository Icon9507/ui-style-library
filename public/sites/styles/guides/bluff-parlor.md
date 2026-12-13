---
version: alpha
name: Bluff Parlor
description: "A loud-but-tidy party-game iOS style: cool fog-grey canvas, plain white setup cards, a compressed poster wordmark in slate, emoji-led all-caps section labels, soft grey chips, and one acid-lime slab button that owns every screen. A coral disc with a yellow crown and a magenta-to-violet sunburst hero are the only other loud moments."
colors:
  primary: "#1B1B1D"
  accent: "#CDFF2F"
  light:
    canvas: "#ECEFEE"
    surface: "#FFFFFF"
    chip: "#ECEEED"
    chip-edge: "#DDE0DF"
    well: "#F3F5F4"
    track: "#F1F3F2"
    ink: "#1B1B1D"
    slate: "#5B5E60"
    secondary: "#6C7072"
    tertiary: "#9EA3A4"
    lime: "#CDFF2F"
    lime-edge: "#A6D614"
    coral: "#F4505A"
    crown: "#FFD43A"
    gold: "#D9A441"
    hero-magenta: "#F0457E"
    hero-orchid: "#B03FB4"
    hero-violet: "#6238D6"
  dark:
    canvas: "#141516"
    surface: "#1F2122"
    chip: "#2A2D2E"
    chip-edge: "#383B3C"
    well: "#252829"
    track: "#2A2D2E"
    ink: "#F4F6F5"
    slate: "#C3C7C6"
    secondary: "#A0A5A6"
    tertiary: "#6F7475"
    lime: "#CDFF2F"
    lime-edge: "#A6D614"
    coral: "#F4505A"
    crown: "#FFD43A"
    gold: "#D9A441"
    hero-magenta: "#F0457E"
    hero-orchid: "#B03FB4"
    hero-violet: "#6238D6"
typography:
  wordmark-top: { fontFamily: SF Pro Compressed, fontSize: 50px, fontWeight: 900, lineHeight: 0.85, letterSpacing: 1px }
  wordmark-bottom: { fontFamily: SF Pro Compressed, fontSize: 76px, fontWeight: 900, lineHeight: 0.85, letterSpacing: 0.5px }
  figure: { fontFamily: SF Pro Compressed, fontSize: 84px, fontWeight: 900, lineHeight: 1.0 }
  poster-title: { fontFamily: SF Pro Compressed, fontSize: 40px, fontWeight: 900, lineHeight: 1.0 }
  section: { fontFamily: SF Pro Condensed, fontSize: 14.5px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.6px }
  button: { fontFamily: SF Pro Condensed, fontSize: 18px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.6px }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 700, lineHeight: 1.2 }
  chip: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
rounded:
  chip: 10px
  segment: 12px
  row: 13px
  plan: 14px
  tile: 16px
  card: 18px
  button: 20px
  hero-card: 22px
  disc: 9999px
spacing:
  margin: 14px
  card-padding: 20px
  card-gap: 14px
  chip-gap: 6px
  button-height: 60px
  bottom-inset: 120px
---

# Design System: Bluff Parlor (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed mode; the dark values are a derived mapping.

## 1. Visual Theme & Atmosphere

Bluff Parlor looks like a board-game box that has been tidied into a settings screen. The canvas is a cool, slightly green fog grey (`#ECEFEE`); everything you configure sits on plain white cards with an 18pt radius and a low, even shadow. Nothing is tinted, nothing has a border — until the one place you are meant to tap, which is a slab of **acid lime** (`#CDFF2F`) with black condensed capitals.

The voice comes from the **compressed poster type**: the two-line wordmark (a smaller top line stacked tightly over a larger bottom line) in slate grey, never black, so it reads as a printed logo rather than a headline. The same compressed face is reused for every number worth shouting — the catch rate, points, tile values.

Friendliness comes from **emoji as iconography**: each card opens with one emoji and an all-caps grey label, and SF Symbols are kept for chrome only.

Colour is rationed. Lime is the action. A **coral disc with a yellow crown** marks the premium entry and coral outlines the selected plan. A **magenta → orchid → violet sunburst** appears only as a pack hero. Everything else is white, grey and near-black.

## 2. Color Palette & Roles

### Neutrals
- **Canvas** `#ECEFEE` — every screen background except the pack sheet, which is pure white.
- **Surface** `#FFFFFF` — cards, review card, plan rows, circular icon buttons.
- **Chip** `#ECEEED` — chips, unselected segment, stepper, leaderboard rows. **Well** `#F3F5F4` for the facts strip; **Track** `#F1F3F2` behind chart bars.
- **Ink** `#1B1B1D` — body titles, selected segment fill, "caught" bars, all text on lime.
- **Slate** `#5B5E60` — wordmark and poster titles only.
- **Secondary** `#6C7072` / **Tertiary** `#9EA3A4` — explanations / metadata, axis labels, inactive glyphs.

### Signal colours
- **Lime** `#CDFF2F`: the primary button, the trial badge, the count pill, the first-place row, the toggle knob when on. Text on lime is always Ink (contrast 15.6:1), never white.
- **Coral** `#F4505A`: crown disc, selected plan outline (2.5pt), "escaped" bars, the bluffer card. Never used for text.
- **Crown yellow** `#FFD43A`: crown glyph and rating stars. **Gold** `#D9A441`: laurel branches.
- **Hero gradient** `#F0457E → #B03FB4 → #6238D6`, top to bottom, only behind a pack title.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark top | SF Pro Compressed | 50pt (44 in-app) | 900 | +1 | First line of logo lockup |
| Wordmark bottom | SF Pro Compressed | 76pt (66 in-app) | 900 | +0.5 | Second line, overlaps by 14pt |
| Figure | SF Pro Compressed | 84pt | 900 | 0 | Hero percentage; unit at 44pt |
| Poster title | SF Pro Compressed | 40pt | 900 | 0 | Screen titles such as SCOREBOARD |
| Section | SF Pro Condensed | 14.5pt | 800 | +0.6 | All-caps card labels after an emoji |
| Button | SF Pro Condensed | 18pt | 800 | +0.6 | All-caps labels on lime |
| Row title | SF Pro | 16–16.5pt | 700 | 0 | Plan names, player names |
| Chip | SF Pro | 15.5pt | 600 | 0 | Chip labels |
| Body | SF Pro | 14.5–15.5pt | 400 | 0 | Mode explainer, review quote |

Principles: compressed type shouts, regular-width SF explains. All-caps is reserved for the wordmark, section labels, buttons and badges; sentences stay sentence case. Timers and prices use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Setup card**: white, 18pt continuous radius, 20pt padding. Row 1 is emoji (19pt) + section label. Content sits 14pt below. Cards that drill in carry a 14pt bold chevron in `#B4B8B7`, vertically centred on the right.
- **Mode segment**: two equal 50pt-tall cells, 12pt radius, 8pt gap. Selected = Ink fill, white glyph + label, shadow `black 18% / r5 / y3`. Unselected = Chip fill with 1pt `#DDE0DF` edge, slate content.
- **Chip**: 34pt tall, 12pt horizontal padding, 10pt radius. Player chips lead with an 11pt pencil in tertiary; pack chips lead with an emoji. Overflow is a `+3` chip in secondary. Chip labels never truncate: wrap to a new row (two long sample chips per row on the pack sheet) and end with a plain `+116 more` count. The cover's secret-word card sets its word at 25pt compressed so ten letters fit on one line.
- **Lime slab**: full width minus 32pt margins, 60pt tall (66pt when floating), 20pt radius, 1pt darker-lime edge. Optional leading SF Symbol at 19pt black weight.
- **Plan row**: 62pt tall, 14pt radius, 1.5pt `#D3D6D5` outline; selected switches to 2.5pt coral with a lime badge straddling the top edge.

## 5. Layout, Spacing & Rhythm

- Screen margin 14pt for cards; primary buttons inset further at 32pt so they read as objects floating above the card column.
- Card gap 14pt; chip gap 6pt both ways; label-to-content gap 14pt.
- Scroll content keeps a 110–120pt bottom inset; the floating button pair sits 16pt above the home-indicator area over a transparent-to-canvas gradient so cards visibly slide under it.
- The pack screen is a two-part stack: a 312pt full-bleed hero, then a white sheet with 18pt margins holding sample chips, a three-fact strip, plan rows, slab and legal footer.

## 6. Data, Media & Interactive States

- **Round bars**: one bar per round drawn in Canvas, 7pt gaps, 6pt continuous radius, each on a full-height `#F1F3F2` track. Height = time taken to vote, capped by a dashed `#CFD3D2` limit line at the timer. Ink = bluffer caught, coral = bluffer escaped. A two-swatch legend sits in the card header.
- **Hero figure**: compressed 84pt number + 44pt unit set 2pt apart as one tight group, a secondary caption on the same baseline, and a lime capsule delta (`↗ 9 pts`) right-aligned.
- **Sunburst hero**: 18 wedges radiating from 56% height, white at 7.5%, over the gradient; four translucent rounded-square emoji tokens float at ±8–14°. Title is white compressed type with a hard 3pt shadow (no blur).

## 7. Do's & Don'ts

**Do**
- Keep exactly one lime slab visible per screen and make it the widest, heaviest thing on it.
- Open every card with one emoji and an all-caps condensed label.
- Set the wordmark and all big numerals in compressed black weight, in slate or ink — never in colour.
- Put Ink text on lime and white text on coral or the gradient.

**Don't**
- Don't add hairlines or tinted backgrounds to setup cards; white on fog grey with a soft shadow is the whole system.
- Don't use lime for text, icons or chart fills other than the first-place row.
- Don't place the sunburst gradient behind forms or lists; it is a hero treatment only.
- Don't use red/green for outcomes; caught versus escaped is ink versus coral.
