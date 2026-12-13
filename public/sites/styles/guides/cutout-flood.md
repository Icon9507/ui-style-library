---
version: alpha
name: Cut-Out Flood
description: "A festive-print iOS style: every screen floods one flat traditional colour edge to edge and centres a single geometric cut-out sheet on it: a white disc, a parchment scroll or a crimson diamond carrying one hand-made black brush mark and a tiny vermilion seal. The flood and the sheet carry all the colour; the interface stays ink, white and graphite, with coral reserved for the one share key."
colors:
  primary: "#0D0910"
  accent: "#FC5331"
  light:
    flood-cream: "#F2EADD"
    flood-red: "#D83320"
    flood-teal: "#558B97"
    flood-marigold: "#F7A01B"
    sheet: "#FFFFFF"
    sheet-diamond: "#D0021B"
    scroll-mount: "#FEFCF7"
    scroll-parchment: "#C9A26A"
    roller: "#0D0910"
    seal: "#D83320"
    ink: "#0D0910"
    on-flood: "#FFFFFF"
    secondary: "#5C5651"
    muted: "#A8A29A"
    hairline: "#D9D1C4"
    strip: "#E6E6E6"
    strip-ink: "#515151"
    tray: "#515151"
    tray-glyph: "#9A9A9A"
    key: "#0D0910"
    key-label: "#FFFFFF"
    share: "#FC5331"
    badge: "#D3A746"
    bar-future: "#C98A1E"
  dark:
    flood: "#1B1512"
    sheet: "#FFFFFF"
    sheet-diamond: "#D0021B"
    seal: "#D83320"
    ink: "#F2EADD"
    on-flood: "#F2EADD"
    secondary: "#A89F94"
    muted: "#6F675F"
    hairline: "#3A322C"
    strip: "#2A2420"
    strip-ink: "#BDB5AA"
    tray: "#120E0C"
    tray-glyph: "#6F675F"
    key: "#F2EADD"
    key-label: "#0D0910"
    bar-future: "#4A3F36"
typography:
  hero-title: { fontFamily: SF Pro Display, fontSize: 40px, fontWeight: 400, lineHeight: 1.05, letterSpacing: -0.6px }
  detail-title: { fontFamily: SF Pro Display, fontSize: 36px, fontWeight: 400, lineHeight: 1.08, letterSpacing: -0.5px }
  screen-title: { fontFamily: SF Pro Display, fontSize: 24px, fontWeight: 400, lineHeight: 1.15, letterSpacing: -0.3px }
  figure: { fontFamily: SF Pro Display, fontSize: 30px, fontWeight: 400, lineHeight: 1.0, letterSpacing: -0.5px }
  lede: { fontFamily: SF Pro Text, fontSize: 15px, fontWeight: 400, lineHeight: 1.35, letterSpacing: 0px }
  callout: { fontFamily: SF Pro Text, fontSize: 16px, fontWeight: 400, lineHeight: 1.25, letterSpacing: 0px }
  row-title: { fontFamily: SF Pro Text, fontSize: 12px, fontWeight: 500, lineHeight: 1.25, letterSpacing: 0px }
  row-meta: { fontFamily: SF Pro Text, fontSize: 10px, fontWeight: 400, lineHeight: 1.2, letterSpacing: 0px }
  eyebrow: { fontFamily: SF Pro Text, fontSize: 10px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 1.0px }
  meta: { fontFamily: SF Pro Text, fontSize: 12px, fontWeight: 400, lineHeight: 1.2, letterSpacing: 0px }
  key: { fontFamily: SF Pro Text, fontSize: 13px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0px }
  tab: { fontFamily: SF Pro Text, fontSize: 10px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0px }
rounded:
  flood: 0px
  sheet-square: 0px
  seal: 1px
  strip: 0px
  disc: 9999px
  key: 9999px
  bar: 0px
spacing:
  margin: 22px
  sheet-inset: 22px
  scroll-pad: 14px
  section-gap: 24px
  row-height: 37px
  key-size: 52px
  strip-height: 28px
  tray-height: 78px
---

# Design System: Cut-Out Flood (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Every screen is a festive print. No neutral backdrop: the whole screen, status bar included, floods one flat colour — slate teal `#558B97` (today), lacquer red `#D83320` (overview), marigold `#F7A01B` (numbers), rice cream `#F2EADD` (reading).

In the middle sits **one cut-out sheet**: a white disc, a parchment scroll between two black roller bars, or a crimson diamond (square turned 45°). On it is a single hand-made black brush mark filling ~70% of the sheet — never typeset, never an icon — and a small vermilion **seal square** stamped near one edge. Around it: plain sans, one black round key, a pale strip and a graphite tray.

Primary mode is **light**. Dark swaps every flood for lacquer black `#1B1512`; sheets, seal and coral stay identical.

**Key Characteristics:**
- One flat flood colour per screen, edge to edge, no texture, no gradient
- Exactly one cut-out sheet per screen: disc, scroll or diamond, centred, 22pt from the screen edges
- Hero mark: hand-drawn black brush art at ~70% of the sheet
- 22pt vermilion seal square stamped at one edge of the sheet
- 52pt solid black round key with white 13pt label at lower right; coral `#FC5331` disc only for Share
- 28pt pale strip `#E6E6E6` above a flat graphite `#515151` tray

## 2. Color Palette & Roles

### Ink
- **Ink** `#0D0910`: brush marks, rollers, type on marigold/cream, bars, keys.
- **On-flood white** `#FFFFFF`: all text on teal and red floods.
- **Secondary** `#5C5651`: sublines and row labels on cream/marigold.
- **Muted** `#A8A29A`: future/unreached rows in the scroll list.
- **Graphite** `#515151`: strip text and tray fill.

### Surfaces
- **Floods**: cream, red, teal, marigold (above). Dark: `#1B1512`.
- **Sheets**: white disc `#FFFFFF`; crimson diamond `#D0021B`; scroll mount `#FEFCF7` inside parchment border `#C9A26A`.
- **Strip** `#E6E6E6`; **Tray** `#515151`; **Hairline** `#D9D1C4` (0.5pt, detail rows and stats divider only).

### Accent discipline
- **Seal** `#D83320`: seal square, current marker, current-row date.
- **Coral** `#FC5331`: Share key fill only. Never text, never a second button.
- **Gold** `#D3A746`: one badge ≤16pt.

Contrast: Ink/cream 17.6:1; Ink/marigold 10.4:1; white/red 4.6:1; white/teal 3.6:1 — on teal keep text ≥12pt Medium.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero Title | SF Pro Display | 40pt | 400 | −0.6 | Cover title, bottom-left |
| Detail Title | SF Pro Display | 36pt | 400 | −0.5 | Title under the diamond |
| Screen Title | SF Pro Display | 24pt | 400 | −0.3 | Header, top-left |
| Figure | SF Pro Display | 30pt | 400 | −0.5 | Stat numerals; unit in Lede 13pt |
| Lede | SF Pro Text | 15pt | 400 | 0 | 2–3 line description |
| Callout | SF Pro Text | 16pt | 400 | 0 | Summary beside the key |
| Row Title | SF Pro Text | 12pt | 500 | 0 | Scroll list entries |
| Row Meta | SF Pro Text | 10pt | 400 | 0 | Dates under entries |
| Eyebrow | SF Pro Text | 10pt | 500 | +1.0 | Caps group heads, scroll only |
| Meta | SF Pro Text | 12pt | 400 | 0 | Top corner labels, strip, chart captions |
| Key | SF Pro Text | 13pt | 500 | 0 | White key labels |
| Tab | SF Pro Text | 10pt | 500 | 0 | Tray labels |

Principles: regular weight for large type — the brush mark is the only heavy element. Corner year sits on the title baseline. Numbers `.monospacedDigit()`. **Chinese**: the hero stays hand-made art; labels and titles in PingFang SC (Regular for titles, Medium for labels/keys), line height +10%, drop eyebrow tracking to 0.

## 4. Component & Surface Craft

- **Disc sheet**: white circle, 358pt on cover, ~250pt on stats; no stroke.
- **Diamond sheet**: `#D0021B` 212pt square rotated 45°; seal at right shoulder.
- **Scroll sheet**: full width; 6pt black rollers top/bottom; 14pt parchment `#C9A26A` border; `#FEFCF7` mount; 2pt shadow `black 25% / r2 / y2` under the bottom roller.
- **Seal**: 22pt red square, white carved glyph; 12pt version marks the current row.
- **Top labels**: Meta 12pt left/right, 12pt below the status bar.
- **Primary key**: 52pt black disc, white label, 22pt from right, centred on the callout.
- **Action row (detail)**: replaces strip+tray — ink disc Back, two-line caption, ink Keep + coral Share discs, 8pt apart, 46pt.
- **Scroll rows**: two columns; 10pt brush-leaf glyph + Row Title + Row Meta, 31pt pitch; group gap 18pt.
- **Detail rows**: 56pt label column + Lede value, 37pt, 0.5pt hairlines.
- **Strip**: 28pt `#E6E6E6`, Meta graphite, state left, date right.
- **Tray**: flat `#515151`, 78pt incl. safe area; diamond/disc/square/fan glyphs 14pt; selected white, others `#9A9A9A`. No blur.

## 5. Layout, Spacing & Rhythm

- Screen margin 22pt for all text, keys and sheets.
- Title 16pt under status bar; sheet 20–24pt below; hero title 24pt below the disc.
- Section gap 24pt between figures, dividers and charts.
- Callout + key 16pt above the strip; strip + tray fixed.
- Leave the flood around the sheet empty.

## 6. Data, Media & Interactive States

- **Brush ring**: hand-drawn black enso on the white disc, sweep = fraction elapsed, dry-brush tail; no track, no label.
- **Figure pair**: two Figures side by side, unit in Lede, Meta caption below; 0.5pt ink-20% divider.
- **Bars**: 10pt wide, 4pt gaps, square ends; ink past, `#C98A1E` future; 6pt seal marker under the current bar; Meta captions at both ends.
- **List states**: past ink; current = seal glyph + red date; future muted.
- **Pressed**: keys scale 0.96; rows dim to 60%.
- **Empty state**: bare sheet + seal + one Lede line.

## 7. Do's & Don'ts

**Do**
- Flood each screen with one flat traditional colour, edge to edge.
- Centre exactly one cut-out sheet with one brush mark and one seal.
- Use white text on teal/red, ink on marigold/cream.
- Keep keys solid round discs: black for actions, coral only for Share.

**Don't**
- Never use gradients anywhere.
- Never stack cards or put two sheets on one screen.
- Never use outlined keys or system blue.
- Never use frosted/blurred panels or texture on the flood.
- Don't typeset the hero mark or use an SF Symbol for it.
- Don't add shadows beyond the scroll's 2pt.
- Don't use coral or gold twice per screen.
