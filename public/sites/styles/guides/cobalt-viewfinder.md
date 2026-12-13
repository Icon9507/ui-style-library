---
version: alpha
name: Cobalt Viewfinder
description: "A bright, friendly study-tool iOS style: a misty blue-to-lilac canvas, two saturated jewel tiles (cobalt and violet) that carry the main actions, soft pastel tiles for everything else, chunky SF Rounded type, and one recurring mark — four rounded cobalt corner brackets, the camera viewfinder that frames any question."
colors:
  primary: "#1F6BFF"
  accent: "#FFD27A"
  light:
    canvas-top: "#E4EBFF"
    canvas-mid: "#F1EEFF"
    canvas: "#F7F8FC"
    surface: "#FFFFFF"
    paper: "#F3F6FB"
    hairline: "#E3E6F2"
    ink: "#14162B"
    text: "#2A2D45"
    secondary: "#6A6F8A"
    tertiary: "#A2A6BC"
    cobalt: "#1F6BFF"
    cobalt-light: "#3D86FF"
    cobalt-deep: "#0E4BDB"
    violet: "#8B42F5"
    violet-light: "#A65CFF"
    violet-deep: "#6A27D9"
    marker: "#FF7A2F"
    gold: "#FFD27A"
    mint: "#DDF3E6"
    mint-ink: "#1B7A4C"
    lavender: "#E9E2FB"
    lavender-ink: "#6A3FD0"
    peach: "#FCE4D6"
    peach-ink: "#C2531A"
    sky: "#DCEBFF"
    sky-ink: "#1657D6"
  dark:
    canvas: "#0E0F1C"
    surface: "#1B1D30"
    hairline: "#2E3150"
    ink: "#F4F5FF"
    text: "#DDDFF0"
    secondary: "#9A9FBC"
    tertiary: "#666B88"
    cobalt: "#4A8CFF"
    violet: "#A066FF"
    marker: "#FF8E4D"
    gold: "#FFD98A"
    mint: "#1D3A2C"
    mint-ink: "#8FE0B4"
    lavender: "#2C2550"
    lavender-ink: "#C3AEFF"
    peach: "#44291B"
    peach-ink: "#FFB58A"
    sky: "#1B2C52"
    sky-ink: "#9CC2FF"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 36px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 64px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  answer: { fontFamily: SF Pro Rounded, fontSize: 38px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -0.6px }
  title: { fontFamily: SF Pro Rounded, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.5px }
  tile-title: { fontFamily: SF Pro Rounded, fontSize: 24px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.3px }
  section: { fontFamily: SF Pro Rounded, fontSize: 22px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro Rounded, fontSize: 20px, fontWeight: 700, lineHeight: 1.0 }
  body: { fontFamily: SF Pro Rounded, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.3 }
  formula: { fontFamily: SF Mono, fontSize: 14.5px, fontWeight: 600, lineHeight: 1.3 }
rounded:
  formula: 12px
  icon-chip: 12px
  paper: 16px
  tile: 22px
  card: 26px
  jewel: 28px
  pill: 9999px
  lens: 9999px
spacing:
  margin: 20px
  tile-gap: 12px
  card-gap: 14px
  card-padding: 18px
  section-gap: 26px
  jewel-height: 178px
  cta-height: 60px
  tab-height: 62px
  lens-size: 64px
---

# Design System: Cobalt Viewfinder (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Cobalt Viewfinder is airy, optimistic and a little toy-like. The canvas is never flat — it fades from a cool blue mist (`#E4EBFF`) through pale lilac (`#F1EEFF`) into near-white (`#F7F8FC`). On that mist sit three weights of object: **jewel tiles** (saturated cobalt and violet gradients with white type), **pastel tiles** (mint, lavender, peach, sky — flat, borderless) and **white cards** with a barely-there blue-tinted shadow.

The signature is the **viewfinder bracket**: four rounded corner strokes in cobalt, 4–4.5pt thick, round-capped. It frames the photographed question on the cover and on the solution screen, and it is the brand mark in miniature. Only a captured question wears brackets.

Type is entirely SF Rounded, bold and confident for anything you tap, regular for anything you read. Gold (`#FFD27A`) appears only as a reward: the today-bar, the "up vs last week" pill, the correct-answer check.

**Key Characteristics:**
- Misty vertical gradient canvas `#E4EBFF → #F1EEFF → #F7F8FC` with soft lilac and blue blooms
- Two hero jewel tiles: cobalt `#3D86FF → #1F6BFF → #0E4BDB`, violet `#A65CFF → #8B42F5 → #6A27D9`, 28pt continuous radius
- Cobalt viewfinder brackets (round caps, 18–22pt arms) frame every captured question
- Orange marker `#FF7A2F` for the highlighted question and the "= ?" unknown
- Tab bar with a raised 64pt cobalt lens button in a 76pt white collar

## 2. Color Palette & Roles

### Brand
- **Cobalt** `#1F6BFF` (gradient `#3D86FF → #0E4BDB`): primary CTA, lens button, brackets, step numerals, section ticks, the weekly hero card, the answer card.
- **Violet** `#8B42F5` (gradient `#A65CFF → #6A27D9`): the second jewel tile only. Never a button.
- **Gold** `#FFD27A`: reward accent — today's bar, delta pill, correct check. Always with Ink text on top.
- **Marker** `#FF7A2F`: the highlighted worksheet line, the unknown in a figure, streak flame and streak dots.

### Neutrals
- **Ink** `#14162B`: headlines, selected tab, selected segment fill.
- **Text** `#2A2D45`, **Secondary** `#6A6F8A`, **Tertiary** `#A2A6BC` (meta and unselected tabs only).
- **Surface** `#FFFFFF`: cards, tool tiles, circular chrome buttons (85% white over the mist).
- **Paper** `#F3F6FB`: the photographed-question well. **Hairline** `#E3E6F2`.

### Pastels (fill / ink)
- Mint `#DDF3E6` / `#1B7A4C` — tutoring, accuracy, chemistry.
- Lavender `#E9E2FB` / `#6A3FD0` — geometry, streak strip.
- Peach `#FCE4D6` / `#C2531A` — flashcards, streak, physics.
- Sky `#DCEBFF` / `#1657D6` — scan, algebra, formula wells.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Rounded | 36pt | 700 | −0.6 | Cover headline, two lines, centred |
| Figure | SF Rounded | 64pt | 700 | −1.5 | Weekly total on the cobalt hero |
| Answer | SF Rounded | 38pt | 700 | −0.6 | Final answer on the answer card |
| Tile Title | SF Rounded | 24pt | 700 | −0.3 | Jewel tiles, white 95% |
| Section | SF Rounded | 22pt | 700 | 0 | "AI Study Tools", "Ace It" |
| Card Title | SF Rounded | 17–18pt | 700 | 0 | Pastel tiles (17pt, single line), tick labels (18pt) |
| Button | SF Rounded | 20 / 16.5pt | 700 | 0 | Primary CTA / paired pills |
| Body | SF Rounded | 15.5 / 14pt | 400 | 0 | Sub-copy, step notes |
| Meta | SF Rounded | 12.5pt | 500 | 0 | Captions, counts, chips (700) |
| Formula | SF Mono | 14.5pt | 600 | 0 | Worked lines in sky wells |

Principles: bold means tappable or final; regular means explanation. Maths is monospaced.

## 4. Component & Surface Craft

- **Jewel tile**: 178pt tall, 28pt radius, diagonal three-stop gradient, a 150pt white-14% circle and an 86pt white-16% rounded square rotated −12° in the lower right holding a 42pt SF Symbol. Title top-left, 38pt white arrow chip bottom-left. Shadow in own hue, 30% / r16 / y10.
- **Viewfinder brackets**: `Shape` of four corner strokes, 8pt corner radius, round caps. 4pt on thumbnails, 4.5pt on heroes.
- **Tick label**: 4×18pt cobalt capsule + 18pt bold title; heads every result block.
- **Pastel tile**: 70pt tall, 22pt radius, flat fill, 34pt solid icon chip (11pt radius) with white glyph; 17pt label kept on one line (shrinks to 80% before it would wrap).
- **Primary CTA**: 60pt capsule, cobalt gradient, centred 20pt label, arrow pinned 26pt from the trailing edge, cobalt shadow 35%.
- **Paired pills** (detail): 56pt; white with 1.5pt hairline + cobalt gradient, equal widths, 12pt gap. They sit on a near-white scrim that fades in over the 30pt above them, so scrolled content never shows between the pills.
- **Tab bar**: white, 62pt, upward shadow; 4 items around a 64pt lens raised 14pt in a 76pt white collar.

## 5. Layout, Spacing & Rhythm

- 20pt screen margins; 12pt between tiles; 14pt between stacked cards; 26pt above each section title; 12pt from section title to content.
- Scroll content keeps a 120pt bottom inset so the lens button never covers a tile label. The solution screen uses 136pt to clear its pill bar.

## 6. Data, Media & Interactive States

- **Bar chart**: lives inside the cobalt hero; 26pt bars, 9pt radius, white 28%; today's bar and value in gold. No axes or gridlines.
- **Ring**: 10pt stroke, mint-ink on white 80% track, round cap, percentage centred with a caption beneath.
- **Mastery rows**: 38pt pastel icon chip, 7pt progress capsule in the pastel's ink over its fill, right-aligned monospaced-digit percentage.
- **Steps**: 26pt cobalt numeral circles joined by a 2pt sky rail; each step is title → note → formula well (sky 55%, 12pt radius).
- **Selected segment**: Ink capsule with white label. **Selected tab**: Ink glyph + bold label. Pressed: scale 0.97, no colour change.

## 7. Do's & Don'ts

**Do**
- Reserve the two jewel gradients for the top-level actions and one hero card per screen.
- Put brackets on every captured question — and only there.
- Use gold sparingly, always meaning "you earned this".

**Don't**
- Don't place a flat white or grey background behind content; the mist gradient is the canvas.
- Don't use violet for buttons or cobalt for body text.
- Don't mix SF Pro default or serif faces with the rounded family.
- Don't show charts with axes, legends or red/green deltas.
