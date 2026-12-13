---
version: alpha
name: Cobalt Slab
description: "A printed-bulletin iOS style: warm bone paper edge to edge, centred two-row condensed capitals over a short serif paragraph, square black posters. Exactly one electric-cobalt slab pinned above the home indicator carries the next step; all else is ink and stone on bone, zero radius, zero shadow."
colors:
  primary: "#111111"
  accent: "#0A3CFF"
  light:
    canvas: "#ECE9E4"
    sheet: "#F4F2EE"
    hero-fade: "#E2E2E4"
    poster: "#111111"
    hairline: "#C9C5BE"
    ink: "#111111"
    text: "#3E3E3E"
    secondary: "#8A8782"
    on-accent: "#FFFFFF"
    on-poster: "#FFFFFF"
    accent: "#0A3CFF"
    accent-pressed: "#0029C7"
    swirl: "#0010F0"
  dark:
    canvas: "#141414"
    sheet: "#1E1E1E"
    hero-fade: "#252527"
    poster: "#000000"
    hairline: "#3A3A3A"
    ink: "#F2EFEA"
    text: "#BDB9B2"
    secondary: "#7A7771"
    on-accent: "#FFFFFF"
    on-poster: "#F2EFEA"
    accent: "#2A56FF"
    accent-pressed: "#0A3CFF"
    swirl: "#1F33FF"
typography:
  headline: { fontFamily: Barlow Condensed, fontSize: 28px, fontWeight: 700, lineHeight: 30px, letterSpacing: 0px }
  masthead: { fontFamily: Barlow Condensed, fontSize: 19px, fontWeight: 700, lineHeight: 22px, letterSpacing: 0.6px }
  row-title: { fontFamily: Barlow Condensed, fontSize: 18px, fontWeight: 700, lineHeight: 20px, letterSpacing: 0px }
  date-numeral: { fontFamily: Barlow Condensed, fontSize: 24px, fontWeight: 700, lineHeight: 24px, letterSpacing: 0px }
  stat-figure: { fontFamily: Barlow Condensed, fontSize: 24px, fontWeight: 700, lineHeight: 26px, letterSpacing: 0px }
  slab: { fontFamily: Barlow Condensed, fontSize: 15px, fontWeight: 700, lineHeight: 18px, letterSpacing: 0.9px }
  reading: { fontFamily: Charter, fontSize: 15px, fontWeight: 400, lineHeight: 24px, letterSpacing: 0px }
  row-sub: { fontFamily: Charter, fontSize: 15px, fontWeight: 400, lineHeight: 20px, letterSpacing: 0px }
  label: { fontFamily: Barlow Condensed, fontSize: 11px, fontWeight: 700, lineHeight: 14px, letterSpacing: 0.66px }
  kicker: { fontFamily: Barlow Condensed, fontSize: 10px, fontWeight: 600, lineHeight: 12px, letterSpacing: 0.8px }
  meta: { fontFamily: Barlow Condensed, fontSize: 10px, fontWeight: 600, lineHeight: 12px, letterSpacing: 0.6px }
rounded:
  none: 0px
  slab: 0px
  poster: 0px
  thumb: 0px
  marker: 0px
  bar: 0px
  hero: 0px
spacing:
  margin: 14px
  slab-inset: 16px
  slab-height: 44px
  row-height: 88px
  info-row: 36px
  thumb: 56px
  section-gap: 24px
  tabs-height: 30px
---

# Design System: Cobalt Slab (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Cobalt Slab reads like a bulletin pinned to a noticeboard: warm bone paper (`#ECE9E4`) edge to edge, black condensed capitals, a short centred serif paragraph beneath. Every screen is one printed notice — kicker, two-row headline, three lines of prose, a few hairline fact rows — then the one thing to do.

The signature anchor is **the slab**: a flat, square electric-cobalt (`#0A3CFF`) bar pinned above the home indicator, white tracked caps left, a short value (`$36`, `FREE`) right — the only coloured fill, once per screen. The second anchor is the **poster**: a full-bleed black square carrying a thick ultramarine (`#0010F0`) hand-drawn loop with white square markers and corner captions.

Imagery is flat: black line drawings on a grey fade band (`#E2E2E4`), black square thumbnails with one white stroke. Light is the primary mode; dark is a faithful inversion (soot `#141414`).

**Key Characteristics:**
- Bone canvas `#ECE9E4`, never white
- Radius 0 everywhere
- One cobalt slab per screen, 44pt, inset 16pt
- Condensed bold caps headlines, centred, stacked exactly two rows
- Serif 15/24 reading text, centred, ~3 lines
- Text-only caps tabs; selected = 1pt underline
- 1pt `#C9C5BE` hairline rows, caps label left, stone value right
- Black squares with white strokes; one ultramarine swirl max

## 2. Color Palette & Roles

### Ink
- **Ink** `#111111`: headlines, titles, selected tab, figures, bars, spec values, poster fill.
- **Text (graphite)** `#3E3E3E`: serif reading paragraphs and row subtitles.
- **Stone** `#8A8782`: kickers, idle tabs, meta lines, info-row values, axis labels.

### Surfaces
- **Canvas** `#ECE9E4` — the only page background.
- **Sheet** `#F4F2EE` — lighter paper behind long reading only; flat, no border.
- **Hero fade** `#E2E2E4` — full-bleed hero band.
- **Poster** `#111111` — cover square and 56pt thumbnails; content `#FFFFFF`.
- **Hairline** `#C9C5BE`, 1pt — tab rule, row separators, baseline, stat dividers.

### Accent discipline
- **Cobalt** `#0A3CFF` (pressed `#0029C7`): slab fill only, under white caps. Never text, icon or chart.
- **Swirl** `#0010F0`: one loose stroke inside one poster per screen, maximum.
- Dark: `#141414` / `#1E1E1E` / `#3A3A3A`; ink `#F2EFEA`, text `#BDB9B2`, stone `#7A7771`; cobalt `#2A56FF`.

Contrast: ink/bone 15.8:1; graphite/bone 9.0:1; white/cobalt 7.4:1; stone/bone 3.0:1 — metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size / LH | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Headline | Condensed grotesk | 28 / 30 | 700 | 0 | 2 centred rows |
| Masthead | Condensed grotesk | 19 / 22 | 700 | +0.6 | Top bar title |
| Row Title | Condensed grotesk | 18 / 20 | 700 | 0 | List title |
| Date Numeral | Condensed grotesk | 24 / 24 | 700 | 0 | Date column |
| Stat Figure | Condensed grotesk | 24 / 26 | 700 | 0 | Stat strip |
| Slab | Condensed grotesk | 15 / 18 | 700 | +0.9 | Slab text |
| Reading | Charter | 15 / 24 | 400 | 0 | Notice prose |
| Row Sub | Charter | 15 / 20 | 400 | 0 | List subtitle |
| Label | Condensed grotesk | 11 / 14 | 700 | +0.66 (6%) | Tabs, rows |
| Kicker | Condensed grotesk | 10 / 12 | 600 | +0.8 | Eyebrow |
| Meta | Condensed grotesk | 10 / 12 | 600 | +0.6 | Meta, axis |

Two faces only — caps name, serif explains. Fallback: SF Pro `.fontWidth(.condensed)` bold; Charter ships with iOS. Grotesk always uppercase, serif sentence case; tabular digits in meta and stats. **Chinese:** PingFang SC Semibold for headlines and caps-label roles (tracking 0, no faux caps), PingFang SC Regular at 15/26 for reading text; Latin runs inside Chinese keep the two faces.

## 4. Component & Surface Craft

- **Top bar**: 44pt; 18pt hamburger left, centred masthead, 22pt outline person icon right; no fill, no divider.
- **Section tabs**: 4 equal Label-role texts, 30pt row; idle stone, selected ink + 1pt underline at text width; full-width hairline below.
- **Cobalt slab**: full width minus 16pt each side, 44pt tall, `#0A3CFF`, radius 0. Label left at 14pt padding, value right-aligned at 14pt; both Slab role, white. Pinned 12pt above the safe area.
- **Poster**: edge to edge, ~402 × 295, `#111111`; white Label captions 12pt from each corner; swirl 14pt round-cap `#0010F0`; 7pt white square waypoints with caps captions.
- **Notice block**: kicker → 10pt → headline → 12pt → centred prose.
- **Info row**: 36pt, hairlines; 14pt outline icon, Label ink left, Meta stone right.
- **Spec row**: 34pt; stone Label left, ink value right.
- **List row**: 88pt, hairline separators. 36pt date column (weekday / numeral / month); 14pt gap; Row Title, Row Sub graphite, Meta stone; 56pt black thumbnail right with white 1.5pt stroke.
- **Section header**: 30pt, Label ink left, Meta stone right, hairline beneath.
- **Detail header**: back arrow + Label left, `07 / 12` stone right; no masthead.
- **Hero band**: full-bleed `#E2E2E4` fade, ~250pt, black 2pt line drawing centred.
- No bottom tab bar: the slab owns the bottom edge.

## 5. Layout, Spacing & Rhythm

- Margin 14pt; slab inset 16pt; centred prose padded 34pt per side.
- Section gap 24pt; 20pt from tab row to first content.
- Only poster and hero band run edge to edge.
- Bottom inset = safe area + 68pt so nothing hides under the slab.
- 4pt grid; one notice block per screen; ≤6 list rows above the slab.

## 6. Data, Media & Interactive States

- **Bar chart**: solid ink bars, radius 0, ~32pt wide, 6pt gaps, 1pt hairline baseline; ink Meta values 4pt above, stone month labels 8pt below. Peak bar is not recoloured.
- **Stat strip**: 3 centred columns split by 1pt × 32pt hairlines; figure + Meta unit, stone caption.
- **Status**: inline meta switches stone → ink 700; no pills or colour tags.
- **Selected tab**: ink + 1pt underline. **Pressed slab**: `#0029C7`, no scale. **Pressed row**: `#E2E2E4` fill.
- **Disabled slab**: `#C9C5BE` fill, stone label.
- **Empty**: notice block only; slab remains.

## 7. Do's & Don'ts

**Do**
- Put exactly one cobalt slab on every screen, pinned near the bottom, label left and short value right.
- Stack headlines in two centred rows of condensed caps above a centred serif paragraph.
- Keep corners square and surfaces flat; hairlines separate.
- Set times and addresses in tracked caps beside thin outline icons.

**Don't**
- Never use rounded corners — not on slabs, thumbnails, bars or markers.
- Never use white pages; the ground is always bone `#ECE9E4` (or soot in dark).
- Never introduce a second accent; cobalt and the single swirl are the only blues, nothing else is coloured.
- Never use outlined buttons, gradient bars, or more than one slab per screen.
- Don't add cards, shadows, capsules or filled icons.
- Don't left-align notice headlines or exceed two typefaces.
