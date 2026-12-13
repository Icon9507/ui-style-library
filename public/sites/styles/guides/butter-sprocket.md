---
version: alpha
name: Butter Sprocket
description: "A dark, late-night camera style: a near-black canvas tiled with staggered rounded photos, one glossy butter-yellow gradient for every primary action, film-strip cards with sprocket holes down both edges, orange CCD date stamps in monospace, and a red-to-green spectrum glow that leaks up from the bottom edge like a light leak."
colors:
  primary: "#F6F08C"
  accent: "#FF8A2A"
  dark:
    canvas: "#0B0B0C"
    surface: "#19191B"
    hairline: "#FFFFFF1A"
    text: "#F6F5EF"
    secondary: "#A6A59E"
    tertiary: "#6B6A65"
    butter-hi: "#FDFBB8"
    butter: "#F6F08C"
    butter-lo: "#EDE56A"
    butter-ink: "#17160A"
    stamp: "#FF8A2A"
    spectrum-red: "#FF4D3D"
    spectrum-orange: "#FF9A2E"
    spectrum-green: "#3DDC84"
typography:
  wordmark: { fontFamily: SF Pro Expanded, fontSize: 84px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -3px }
  display: { fontFamily: SF Pro Expanded, fontSize: 38px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -1.2px }
  figure: { fontFamily: SF Pro Expanded, fontSize: 60px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -2.5px }
  title: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 700, lineHeight: 1.15 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.35 }
  metric: { fontFamily: SF Mono, fontSize: 17px, fontWeight: 700, lineHeight: 1.0 }
  eyebrow: { fontFamily: SF Mono, fontSize: 11px, fontWeight: 700, lineHeight: 1.0 }
  stamp: { fontFamily: SF Mono, fontSize: 10px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  tile: 16px
  button: 20px
  card: 24px
  film-card: 26px
  chip: 9999px
spacing:
  margin: 20px
  tile-gap: 10px
  card-padding: 18px
  film-padding-x: 34px
  section-gap: 20px
  button-height: 56px
  tab-height: 68px
---

# Design System: Butter Sprocket (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The demo product is a fictional Y2K / CCD camera app called **LEMO**.

## 1. Visual Theme & Atmosphere

Butter Sprocket is a photo wall seen at night. The canvas is near-black (`#0B0B0C`) and the pictures do the colouring: rounded tiles in three staggered columns, bleeding off the top and both sides, with no captions and no chrome between them. Everything the user is meant to press is the same **glossy butter yellow** — a three-stop vertical gradient (`#FDFBB8 → #F6F08C → #EDE56A`) with a 1pt white inner rim and a faint yellow bloom underneath, carrying near-black ink.

**Film cards** — charcoal slabs with sprocket holes punched down each side — hold the one thing that matters most on a screen. **Date stamps**, the orange monospace digits of a CCD compact (`'26 12 04`), double as the interface's eyebrow voice. A **spectrum** of red, orange, butter and green rises as a blurred light leak from the bottom of the cover; inside the app it shrinks to thin progress bars.

**Key Characteristics:**
- Near-black canvas `#0B0B0C`; photos are the palette
- Staggered three-column mosaic, 16pt tile radius, 10–12pt gaps, columns offset vertically so rows never line up
- Butter gradient for every primary action, selected chip and shutter; near-black ink on top
- Film card: charcoal gradient `#262628 → #161617`, 26pt radius, 9×12pt sprocket holes every 24pt on both edges
- Orange monospace stamps `#FF8A2A` for dates, exposure data and eyebrows
- Spectrum (red → orange → butter → green) as a bottom light leak and as 3–6pt progress fills
- Heavy expanded SF Pro for wordmark, titles and hero numerals
- Floating charcoal tab capsule with a 58pt butter shutter in the centre
- Before/after split: white 1.5pt divider, white round handle and tooltip pill

## 2. Color Palette & Roles

- **Canvas** `#0B0B0C` — the only background; never pure black, never grey.
- **Surface** `#19191B` — flat cards, unselected chips, secondary buttons. Tab capsule sits one step up at `#1D1D20`.
- **Film** `#262628 → #161617` diagonal gradient — sprocket cards only.
- **Hairline** white 10%, 0.5pt — every card, chip and capsule edge.
- **Text** `#F6F5EF` titles and values; **Secondary** `#A6A59E` descriptions; **Tertiary** `#6B6A65` axis labels and inactive tabs.
- **Butter** `#FDFBB8 / #F6F08C / #EDE56A` gradient — primary button, selected chip, shutter, slider thumb, peak bar. Flat `#F6F08C` for selected glyphs and outlines. Only **butter ink** `#17160A` may sit on it.
- **Stamp orange** `#FF8A2A` — photo date stamps and monospace eyebrows. Never a fill.
- **Spectrum** `#FF4D3D → #FF9A2E → #F6F08C → #3DDC84` — cover light leak, roll progress, the top-ranked bar.
- **Iris** `#5AD8FF → #FF7AD9 → #FF9A2E` — the diagonal slash in the wordmark only. **Record red** `#FF4D3D` marks `● REC`, once.

Contrast: Text on Canvas 17.6:1; Butter ink on Butter 15.4:1; Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro Expanded | 84pt | 800 | −3 | Cover logo, white with iris slash |
| Display | SF Pro Expanded | 38pt | 800 | −1.2 | Screen titles: Rolls, Darkroom |
| Figure | SF Pro Expanded | 60pt | 800 | −2.5 | Hero numeral, filled with butter gradient |
| Title | SF Pro | 24pt | 700 | 0 | Roll name, camera name |
| Section | SF Pro | 18pt | 700 | 0 | Group heads, sentence case |
| Button | SF Pro | 17pt | 600 | 0 | Butter and outlined buttons |
| Body | SF Pro | 14.5pt | 400 | 0 | Descriptions in secondary |
| Metric | SF Mono | 17pt | 700 | 0 | Small stats, counters |
| Eyebrow | SF Mono | 11pt | 700 | 0 | Uppercase orange line above titles |
| Stamp | SF Mono | 10pt | 700 | 0 | Date burned into a photo corner |

Principles: expanded heavy sans shouts, regular sans explains, monospace measures. Anything that reads like camera data — dates, frame counts, ISO, filter codes — is monospace and uppercase. Titles are sentence case.

## 4. Component & Surface Craft

- **Photo tile**: 16pt continuous radius, no border, no shadow; grain and vignette belong to the image. Optional orange stamp bottom-right, 8pt inset, 3pt glow.
- **Film card**: 26pt radius, charcoal gradient, hairline. Sprocket holes 9×12pt, black 62%, 9pt from each edge, 24pt pitch; content inset 34pt to clear them. Rows: butter eyebrow + code pill, 24pt title, secondary line, four 58pt frame thumbnails, spectrum progress + `24 / 36`.
- **Butter button**: 56pt tall, 20pt radius, 1pt white 65% inner rim, shadow `butter 28% / r18 / y6`. Pressed: scale 0.98.
- **Outlined cover button**: 216×58pt, black 45% fill, 1.2pt butter-to-green stroke, butter label.
- **Chips**: 34pt capsules; selected = butter gradient with white rim; others = Surface with hairline.
- **Circle icon button**: 42pt, ultra-thin material, hairline ring.
- **Tab capsule**: floating, 22pt side margin, 68pt tall, hairline, shadow `black 50% / r20 / y10`. Selected glyph is butter with a 4pt dot; centre is a 58pt butter shutter with a 2pt ink ring.
- **Compare handle**: 1.5pt white divider, 40pt white circle with two ink chevrons, 28pt white tooltip pill; `RAW` / filter-code tags in black 50% capsules.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; tile gap 10pt in-app, 12pt on the cover mosaic.
- Cover: mosaic columns are 130pt wide and offset −28 / −64 / −40pt so the wall looks cropped, not gridded. A canvas scrim runs from clear at the top to 88% at 72% height; wordmark, subtitle and button sit centred in the lower third above three pager dots. The `● REC` strip sits 66pt from the top, clear of the status bar.
- In-app screens open with an orange monospace eyebrow, then the 38pt expanded title.
- One film card per screen, directly under the header; flat cards and lists follow at 12–20pt gaps.
- Detail: photo is full-bleed for the top 540pt and fades into the canvas over its last 90pt. Its date stamp sits right-aligned just above the filter-code tag, clear of the fade.
- Bottom content inset ≥ 110pt; content fades into the canvas behind the tab capsule.

## 6. Data, Media & Interactive States

- **Hero figure**: butter-gradient numeral with a secondary unit word; three monospace metrics below; a 3pt spectrum line along the card's bottom edge.
- **Bars**: 8pt-radius columns, max 78pt. Peak day is butter, today white 30%, the rest white 12%; monospace value above, weekday letter below.
- **Ranked rows**: 48pt processed thumbnail (12pt radius), title and monospace count on one line, a 5pt bar beneath — spectrum for rank one, white 38% for the rest.
- **Progress / slider**: 4–6pt capsule track in white 9%, spectrum or butter fill, monospace value to the right; slider thumb is an 18pt butter circle.
- **Processed look**: reduced saturation and contrast, slight lift and blur, heavier grain, pink-to-violet screen tint, orange stamp. The original side of a comparison has none of these.
- **Selected**: butter outline 2pt around a thumbnail (3pt gap), or butter fill on a chip. Never a tint of another hue.
- **Empty roll**: film card with eyebrow `NO ROLL LOADED`, a secondary line and a butter button.

## 7. Do's & Don'ts

**Do**
- Let photos reach the screen edges on the cover and the detail view.
- Keep butter for things that act or are selected; one butter button per screen.
- Write camera data in uppercase monospace, dates as `'YY MM DD`.
- Use one film card per screen and keep text clear of the sprocket holes.

**Don't**
- Don't put white text on butter, or butter text on photos without a dark backing.
- Don't add borders or drop shadows to photo tiles.
- Don't align the mosaic into even rows.
- Don't use the spectrum as a button or card fill.
- Don't use system `List` / `Form` styling or large navigation bars.
- Don't introduce a second accent hue — orange is for stamps, butter is for action.
