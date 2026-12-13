---
version: alpha
name: Stitched Iris
description: "A friendly sketch-studio iOS style: a pale dot-grid paper canvas, big soft white cards, black hand-drawn line art as the only imagery, and one unmistakable control — a solid iris-violet capsule with a dashed white 'stitched' inner outline. Leaf green marks learning progress, peach and mint pastel tiles carry the entry points, and a floating grey tab capsule holds the bottom."
colors:
  primary: "#6B5BE6"
  accent: "#1DB45A"
  light:
    canvas: "#F3F4F1"
    dot: "#E2E4DF"
    surface: "#FFFFFF"
    paper: "#FFFEFB"
    ink: "#121214"
    text: "#2C2D33"
    secondary: "#6F7078"
    tertiary: "#A6A8AE"
    hairline: "#DFE1DC"
    track: "#E4E6E1"
    tab-fill: "#E7E8E5"
    iris: "#6B5BE6"
    iris-deep: "#5646D2"
    iris-tint: "#E8E5FC"
    iris-ghost: "#CFC9F7"
    leaf: "#1DB45A"
    leaf-deep: "#16874A"
    mint: "#D2EDDC"
    peach: "#FBD3CA"
    peach-ink: "#E0607A"
    gold: "#F2B01E"
  dark:
    canvas: "#141416"
    dot: "#232428"
    surface: "#1E1F23"
    paper: "#26272C"
    ink: "#F4F4F1"
    text: "#DEDFE3"
    secondary: "#9A9BA3"
    tertiary: "#65666E"
    hairline: "#303137"
    track: "#2C2D33"
    tab-fill: "#26272C"
    iris: "#8577F2"
    iris-deep: "#B3A9FA"
    iris-tint: "#2A2750"
    iris-ghost: "#4A4391"
    leaf: "#2CCB6C"
    leaf-deep: "#8FE3B2"
    mint: "#1D3A2A"
    peach: "#47282B"
    peach-ink: "#F58FA3"
    gold: "#F5BE3D"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 31px, fontWeight: 700, lineHeight: 1.1, letterSpacing: 0px }
  hero: { fontFamily: SF Pro Rounded, fontSize: 29px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 0px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0px }
  section: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 700, lineHeight: 1.2 }
  pill: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  chip: { fontFamily: SF Pro Rounded, fontSize: 13.5px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  plan: 22px
  tile: 24px
  card: 30px
  hero: 34px
  icon-tile: 12px
  pill: 9999px
  tab-capsule: 9999px
  medallion: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  card-gap: 12px
  section-gap: 28px
  dot-step: 22px
  stitch-inset: 4.5px
  pill-height: 58px
  icon-button: 44px
  tab-height: 64px
  medallion: 112px
---

# Design System: Stitched Iris (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Demo product: **Loomline**, a studio app that floats a picture over real paper so you can trace it.

## 1. Visual Theme & Atmosphere

Stitched Iris looks like a clean drawing desk seen from above. The whole screen is a sheet of **dot-grid paper** — a cool off-white (`#F3F4F1`) with 2pt dots every 22pt — and everything on it is either a soft white card or a pastel tile. There are no photos: imagery is **black single-weight line art** (a magnolia, a fern, a koi, a cat), the same thing the user is about to draw.

The signature is the **stitched pill**: a solid iris-violet capsule (`#6B5BE6`) with a dashed white line running 4.5pt inside its edge, like thread on a fabric patch. It is the one primary action on every screen and it is allowed to hang off the bottom edge of a hero card. On full-width CTAs two diagonal sheen stripes cross the left third.

Colour has jobs. **Iris** means "act / selected". **Leaf green** (`#1DB45A`) means "learning and progress" — progress rings, the lesson button, completed segments. **Peach** and **mint** are entry-point tiles only. Line art that has not been traced yet appears in **iris ghost** (`#CFC9F7`) underneath the black ink, so progress is literally the drawing filling in.

**Key Characteristics:**
- Dot-grid canvas `#F3F4F1` / dots `#E2E4DF`, 22pt step, full bleed
- Stitched pill: iris capsule + dashed white inner outline (1.2pt, dash 5 / 4.5, inset 4.5pt), soft iris shadow
- Black round-cap line art (1.5–2.6pt) as the only imagery; untraced part drawn in iris ghost
- Large white cards, 28–34pt continuous radius, no border, shadow `black 4.5% / r16 / y6`
- Pastel gradient tiles (peach, mint) with right-aligned two-line labels in the tile's own ink
- Lesson trail: 6pt dashed grey path winding between 112pt circular medallions with green progress rings
- Floating grey tab capsule; the selected tab is an iris-tint capsule with iris glyph and label

## 2. Color Palette & Roles

### Ink & neutrals
- **Ink** `#121214`: headings, line art, prices.
- **Secondary** `#6F7078`: captions, step counts, legal note.
- **Track** `#E4E6E1`: ring track, slider track, pending step segments.

### Surfaces
- **Canvas** `#F3F4F1` + **Dot** `#E2E4DF` — every scrolling screen.
- **Surface** `#FFFFFF` — cards, icon buttons, medallions, unselected plan.
- **Paper** `#FFFEFB` — the drawing sheet only (hero page, trace view), with its own finer 18pt dot grid.

### Brand & meaning
- **Iris** `#6B5BE6`: stitched pills, selected plan border, today's bar, slider fill, AR corner marks, "View all" links.
- **Iris tint** `#E8E5FC`: selected plan fill, selected tab, step chip, active tool.
- **Iris ghost** `#CFC9F7`: untraced guide lines, past-day bars.
- **Leaf** `#1DB45A` / **Leaf deep** `#16874A` / **Mint** `#D2EDDC`: progress rings, lesson pill, done segments, hint card, positive delta chip.
- **Peach** `#FBD3CA` / **Peach ink** `#E0607A`: the prompt tile, liked hearts.

Contrast: Ink on Canvas 16.6:1; white on Iris 4.7:1; Leaf deep on Mint 4.0:1 (labels ≥ 12.5pt semibold only).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Display | SF Pro Rounded | 31pt | 700 | Screen title, left aligned beside icon buttons |
| Hero | SF Pro Rounded | 29pt | 700 | Paywall headline, centred |
| Section | SF Pro Rounded | 19pt | 700 | "Trace from", "Line packs", "Lesson trail" |
| Card title | SF Pro Rounded | 17–18pt | 700 | Card and tile headlines, plan price |
| Pill | SF Pro Rounded | 18–19pt | 600 | Stitched pill label, white |
| Body | SF Pro | 14.5–15pt | 400 | Subtitles, plan period |
| Tab | SF Pro | 11.5pt | 500 / 600 | Tab labels |

Principles: sentence case everywhere, no all-caps, no tracking tricks. Tile labels are two lines — a regular line and a bold line — right aligned. Digits use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Stitched pill**: capsule, 54–60pt tall, iris fill, dashed inner outline at 60% white, label + optional 18pt SF Symbol, shadow `iris 28% / r14 / y8`. Sheen variant adds two 32° stripes (26pt and 10pt wide, white 16%).
- **Plan card**: 72pt, 22pt radius. Selected = iris tint fill, 2pt iris border, filled check radio, iris badge riding the top-right edge. Unselected = white, 1pt grey border, empty radio.
- **Medallion**: 112pt white circle, 6pt track, 6pt leaf ring from 12 o'clock. Done = green check badge; current = green "Continue" tag overlapping the top; untouched = art in tertiary.
- **Tab capsule**: floating, 22pt side margins, 5pt inner padding, 54pt items, 1pt white rim, shadow `black 10% / r20 / y10`.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card gap 12pt; section gap 28–30pt; card padding 18pt.
- Paywall: illustration takes all leftover height and fades to white; feature chips form a row that is deliberately cropped by both screen edges.
- Bottom inset ≥ 96pt so content clears the tab capsule; the detail CTA sits in a bottom safe-area inset with a canvas fade behind it.

## 6. Data, Media & Interactive States

- **Line art**: drawn in a 100×100 unit box with round caps and joins, stroke only, never filled. Progress is shown by trimming the black stroke over the full ghost stroke.
- **Bars**: 24pt-wide capsules. Today = iris with a miniature stitched outline; past days = iris ghost; empty days = an 8pt track stub and an en dash.
- **Step strip**: one capsule per step — done leaf 6pt, current iris 10pt, pending track 6pt — with three phase labels beneath.
- **Pressed**: scale 0.97; pills darken to iris deep `#5646D2`.

## 7. Do's & Don'ts

**Do**
- Keep exactly one stitched pill per screen and let it overlap a card edge where possible.
- Use line art for every thumbnail; show the untraced remainder in iris ghost.
- Reserve green for learning progress and iris for actions and selection.

**Don't**
- Don't use photos, 3D renders or filled illustrations.
- Don't draw the dashed stitch on anything that isn't iris (no stitched green or grey pills).
- Don't add borders to white cards; the soft shadow is enough. Borders belong to plan cards only.
- Don't use gold beyond the crown and the streak flame.
