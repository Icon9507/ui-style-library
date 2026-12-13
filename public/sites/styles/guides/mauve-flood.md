---
version: alpha
name: Mauve Flood
description: "A one-colour-per-day iOS style: the entire screen is flooded with a single saturated hue (mauve-rose by default), a white condensed all-caps day title sits top-left, tiny letter-spaced section labels at 60% white introduce tone-on-tone rows (white 12% fill, 14pt radius) that each carry a short coloured left tick. No cards on grey, no chrome colour, no second background — the day IS the colour."
colors:
  primary: "#9E5470"
  tick-warm: "#E08A2E"
  tick-white: "#FFFFFF"
  flood-hues:
    mauve: "#9E5470"
    slate-teal: "#3F6E72"
    ochre: "#A8782E"
    plum: "#6E4A7E"
    clay: "#A45A48"
    moss: "#5E7250"
    dusk: "#4E5A86"
  light:
    flood: "#B06A85"
    row: "#FFFFFF24"
    row-pressed: "#FFFFFF38"
    hairline: "#FFFFFF2E"
    ink: "#FFFFFF"
    text: "#FFFFFFEB"
    secondary: "#FFFFFFB3"
    tertiary: "#FFFFFF99"
  dark:
    flood: "#9E5470"
    row: "#FFFFFF1F"
    row-pressed: "#FFFFFF33"
    hairline: "#FFFFFF24"
    ink: "#FFFFFF"
    text: "#FFFFFFE6"
    secondary: "#FFFFFFA6"
    tertiary: "#FFFFFF99"
    deep: "#00000024"
typography:
  day-title: { fontFamily: SF Pro Condensed, fontSize: 52px, fontWeight: 800, lineHeight: 0.95, letterSpacing: 0.5px, textTransform: uppercase }
  hero-numeral: { fontFamily: SF Pro Condensed, fontSize: 76px, fontWeight: 800, lineHeight: 0.9, letterSpacing: -1px }
  date-line: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 500, lineHeight: 1.2, letterSpacing: 2.2px, textTransform: uppercase }
  section-label: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 2.6px, textTransform: uppercase }
  row-title: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 500, lineHeight: 1.25 }
  row-value: { fontFamily: SF Pro, fontSize: 26px, fontWeight: 700, lineHeight: 1.1 }
  row-sub: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.3 }
  body: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.45 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 500, lineHeight: 1.3 }
  chip: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 600, lineHeight: 1.2 }
rounded:
  tick: 4px
  cell: 6px
  row: 14px
  block: 18px
  full: 9999px
spacing:
  margin: 26px
  row-gap: 8px
  row-pad-h: 18px
  row-pad-v: 14px
  tick-width: 7px
  section-gap: 30px
  label-to-row: 12px
---

# Design System: Mauve Flood (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Everything describes the *style*; example copy is illustrative.

## 1. Visual Theme & Atmosphere

Mauve Flood treats a day — or any single unit of content — as **a colour**. The whole screen, status bar to home indicator, is one flat saturated hue: dusty mauve-rose `#9E5470` by default. There is no navigation bar band, no grey grouped background, no white card. Everything that sits on the flood is made from **the flood itself, lightened**: rows are a white 12% veil (`#FFFFFF1F`) with a 14pt continuous radius and a very soft, same-hue drop shadow so they feel like slightly raised paper of the same dye.

Type is white. The day name is set huge, condensed, heavy and in caps (`SUNDAY`) at the top-left; directly beneath it a tracked caps date line (`30 NOVEMBER`). Sections are introduced by tiny 12pt letter-spaced caps labels (`SCHEDULE`, `WEATHER`, `ACTIONS`) at 60% white — they whisper, the rows speak.

The one place colour other than the flood appears is the **tick**: a 7×30pt rounded vertical bar at the leading edge of a row. A warm orange tick (`#E08A2E`) marks a timed event; a solid white tick marks an open action (a "checkbox" that has not been checked yet). That is the entire accent vocabulary.

The signature move: **the flood hue rotates per day / per category** — mauve, slate teal, ochre, plum, clay, moss, dusk. Navigation between days is navigation between colours. All other rules stay identical across hues because every surface is defined *relative* to the flood (white alpha veils, black alpha deepening).

**Key Characteristics:**
- One flat saturated flood hue edge to edge; never a gradient wash, never pure black or grey canvas
- Tone-on-tone only: rows = white 12% veil, pressed = white 20%, deep wells = black 14%
- White condensed heavy ALL-CAPS day titles (52pt), tracked caps date line
- 12pt letter-spaced caps section labels at 60% white, 12pt above their rows
- 14pt-radius rows with 18pt inner padding and an optional 7pt coloured left tick
- Only two accents: warm orange tick and pure white tick/glyph
- Drawn, flat white weather glyphs (sun disc with a soft serrated halo), not emoji-coloured icons
- A single floating tone-on-tone capsule (white 18% + 1pt white 25% stroke) for "add"

## 2. Color Palette & Roles

### Flood (canvas)
- **Mauve** `#9E5470` — default / Sunday / "today".
- Rotation set (one per day or category, all at similar value ≈ L 45): Slate Teal `#3F6E72`, Ochre `#A8782E`, Plum `#6E4A7E`, Clay `#A45A48`, Moss `#5E7250`, Dusk `#4E5A86`.
- Light variant lifts the flood ~10% (`#B06A85`); the style is primarily shown dark-pinned (`#9E5470`).

### Surfaces (all relative to the flood)
- **Row veil** `#FFFFFF1F` (white 12%) — every row and block.
- **Row pressed / selected** `#FFFFFF33` (white 20%).
- **Deep well** `#00000024` (black 14%) — chart tracks, empty calendar cells, inset fields.
- **Hairline** `#FFFFFF24` — dividers *inside* a block only, inset 18pt.
- **Shadow** — same-hue: black 18%, radius 14, y 6. Never a grey/neutral glow outside a row.

### Text
- **Ink** `#FFFFFF` — day title, numerals, row titles.
- **Text** white 90% — body copy.
- **Secondary** white 65% — times, subtitles, units.
- **Tertiary / labels** white 60% — section labels, chart axis letters.

### Accent discipline
- **Warm tick** `#E08A2E` — timed events, the one "hot" bar in a chart. Max ~3 per screen.
- **White tick** `#FFFFFF` — open actions. Checked actions become a white tick with a dark check (`checkmark` in flood colour) and row title drops to 65% white.
- No red, no green, no blue system tint. Errors are white text in a deep well.

## 3. Typography & Hierarchy

Families: **SF Pro Condensed** (`.system(size:weight:).width(.condensed)`) for titles and numerals; **SF Pro** for everything else; **SF Mono** never; **New York** never.

| Role | Size | Weight | Colour | Tracking | Notes |
|---|---|---|---|---|---|
| Day Title | 52pt | Heavy 800, condensed | Ink | +0.5 | ALL CAPS, one line, 2 lines max for event titles (44pt) |
| Hero Numeral | 76pt | Heavy, condensed | Ink | −1 | Stats only; unit beside in 15pt caps Secondary |
| Date Line | 19pt | Medium | Ink 90% | +2.2 | ALL CAPS, 2pt under title |
| Section Label | 12pt | Semibold | 60% | +2.6 | ALL CAPS, 30pt above, 12pt below |
| Row Title | 18pt | Medium | Ink | 0 | Sentence case |
| Row Value | 26pt | Bold | Ink | 0 | Temperatures, counts inside rows |
| Row Sub | 15.5pt | Regular | Secondary | 0 | Times with → arrow ("6:30 PM → 7:30 PM") |
| Body | 17pt | Regular | Text | 0 | Notes, "on this day" — lead year in Bold |
| Meta | 13.5pt | Medium | Secondary | +0.3 | counts, axis values |
| Chip | 14pt | Semibold | Ink | 0 | Reminder chips |

Principles: caps + tracking only for labels/titles; rows are sentence case. Numerals use `.monospacedDigit()` in rows and charts. Never use a colour to make text important — size/weight only.

## 4. Component & Surface Craft

- **Row**: full content width (402 − 2×26), min height 62pt, 14pt continuous radius, white 12% fill, soft same-hue shadow; 18pt horizontal padding.
- **Tick**: 7×30pt (or 7×full-row-minus-24 for tall rows), radius 4, 16pt from row edge, 16pt gap to text. Orange = timed; white = open action; white + check = done.
- **Block**: multi-line row (weather, note) with 22pt padding and 18pt radius.
- **Weather glyph**: drawn white disc (r 26) inside a serrated halo of 16 points at white 45%, inner ring white 30%.
- **Chips**: capsule, white 12% fill + 1pt white 22% stroke, 14pt semibold, 8×14 padding, optional SF Symbol 12pt.
- **Floating add**: 58pt capsule/circle, white 18% fill, 1pt white 28% stroke, `plus` 22pt semibold white; bottom-trailing, 26pt from edges above home indicator.
- **Navigation chrome**: no bar backgrounds. Top: bare white glyphs (`chevron.left`, `ellipsis`) 18pt semibold in 40pt tone-on-tone circles. Bottom tab: a tone-on-tone capsule (white 12%) with 3–4 glyphs, selected glyph sits in a white 22% pill.
- **Never**: white cards, grey separators across the full screen, system List/Form styling, blur material that greys the hue.

## 5. Layout, Spacing & Rhythm

- Screen margin 26pt. Content begins ~72pt below safe-area top (titles sit low and confident, as in a printed day page).
- Title block → first section label: 40pt. Section gap 30pt. Label → row 12pt. Row → row 8pt.
- Rows never touch screen edges; full-bleed is reserved for the flood itself and for stacked day bands in a week view (bands are full-width, square edges, each a different flood hue).
- Bottom: reserve 100pt for the floating capsule / tab capsule + home indicator.

## 6. Data, Media & Interactive States

- **Calendar grid**: 7 columns of 40pt squares, radius 6, gap 6. Fill = white alpha scaled by load (0 → black 14% well, 1 → 12%, 2 → 24%, 3 → 40%, 4+ → 70%); today = white 100% with flood-coloured numeral.
- **Bars**: tone-on-tone vertical bars, radius 5, white 35%; the peak bar white 100% or orange tick colour. Tracks are black 14% wells.
- **Ring**: white stroke 12pt, round cap, on a black 14% track; centre numeral condensed heavy.
- **Week bands**: full-width bands in rotating hues; collapsed band 84pt tall; today expanded with preview rows.
- **Empty state**: one white 60% sentence in a black 14% well, no illustration.
- **Selected**: white 20% veil. **Pressed**: scale 0.98 + veil 20%. **Done**: tick filled white with flood check, title 65%.

## 7. Do's & Don'ts

**Do**
- Flood the entire screen with one hue; define every surface relative to it.
- Use condensed heavy caps for the day/event title and tracked caps for labels.
- Keep accents to the orange tick and white.
- Rotate hue per day/category to signal context.
- Draw icons/glyphs flat in white.

**Don't**
- Don't place white/grey cards or system grouped lists on the flood.
- Don't use gradients across the canvas, or mix two hues on one screen (except the week-band view).
- Don't use colourful emoji or multi-colour SF Symbols.
- Don't add bold blue tint, red badges, or green success states.
- Don't set row text in caps, or labels in sentence case.
