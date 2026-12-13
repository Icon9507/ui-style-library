---
version: alpha
name: Cumulus Dial
description: "A soft, optimistic iOS weather-health style: a clear-sky gradient resting on a bank of white cumulus with a peach underside, a two-tone heavy wordmark, pale blue icon tiles on near-white hairline cards, and one sky-blue capsule that carries every primary action. Data is a 270° pressure ring with a single riding bead and a rounded azure curve. Green, amber and coral appear only as risk status."
colors:
  primary: "#3F9DEA"
  accent: "#1C9AD6"
  light:
    canvas: "#F4F9FC"
    surface: "#FAFDFF"
    tile: "#E0EFFA"
    hairline: "#D5E4EF"
    sky-top: "#A9D6F7"
    sky-mid: "#C9E6FA"
    sky-low: "#E6F3FC"
    cloud-haze: "#EAF5FD"
    cloud-peach: "#FFE4C7"
    ink: "#2A3E50"
    secondary: "#66798B"
    tertiary: "#9DB0C0"
    ok: "#1BB37A"
    ok-fill: "#DDF5EA"
    warn: "#F0A23A"
    warn-fill: "#FFF3DF"
    alert: "#EC6B5C"
    alert-fill: "#FDE8E4"
  dark:
    canvas: "#0F1A24"
    surface: "#172532"
    tile: "#1F3547"
    hairline: "#2A4052"
    sky-top: "#16324A"
    sky-mid: "#1B3C57"
    sky-low: "#14283A"
    cloud-haze: "#22394D"
    cloud-peach: "#5A4636"
    ink: "#EEF5FA"
    secondary: "#A3B5C4"
    tertiary: "#6C8194"
    ok: "#35C790"
    ok-fill: "#173B2F"
    warn: "#F3B257"
    warn-fill: "#43341B"
    alert: "#F08274"
    alert-fill: "#47241F"
typography:
  wordmark: { fontFamily: SF Pro, fontSize: 50px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -2.2px }
  display: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -1.1px }
  headline: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 800, lineHeight: 1.12, letterSpacing: -1.0px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 800, lineHeight: 1.2, letterSpacing: -0.4px }
  figure-xl: { fontFamily: SF Pro Rounded, fontSize: 44px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1.2px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 24px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.5px }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.4 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.0 }
  eyebrow: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.6px }
  tag: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  tile: 11px
  card: 22px
  hero: 28px
  pill: 9999px
  tab-capsule: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  card-gap: 12px
  section-gap: 26px
  pill-height: 56px
  tab-height: 64px
---

# Design System: Cumulus Dial (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Cumulus Dial looks like the view out of an aeroplane window on a good day. The top of the screen is a **clear-sky gradient** (`#A9D6F7` → `#C9E6FA` → `#E6F3FC`) with a few blurred white wisps; the bottom is a **bank of cumulus** built from overlapping circles — a hazy blue-white back row, then a white front row with a **peach glow** (`#FFE4C7`) tucked just above it, as if low sun were catching the undersides. That warm peach is the whole mood: the product is about pain and weather, and the art insists the day is still gentle.

Everything on top is light, rounded and blue. Cards are near-white (`#FAFDFF`) with a 1pt cool hairline (`#D5E4EF`) and a faint blue-tinted shadow. Each row starts with a **pale blue icon tile** (`#E0EFFA`, 40pt, soft-square) holding a thin azure SF Symbol. The primary action is always a single **sky-blue capsule** (`#3F9DEA`) with its own blue glow. Ink is a slate navy (`#2A3E50`), never black.

**Key Characteristics:**
- Sky gradient top, cumulus bank bottom; clouds are flat overlapping circles, white over peach over haze
- Two-tone wordmark: azure + navy, weight 900, tracking −2.2
- Near-white cards, 22pt continuous radius, 1pt `#D5E4EF` hairline, shadow `#4A86B8 7% / r14 / y6`
- One sky-blue capsule per screen, 56pt tall (64pt when it carries a caption line), glow `#3F9DEA 32% / r16 / y8`
- Pressure ring: 270° arc, 16pt round-cap stroke, one white bead with a navy rim

## 2. Color Palette & Roles

### Sky & cloud (atmosphere only)
- **Sky top / mid / low** `#A9D6F7` / `#C9E6FA` / `#E6F3FC`: vertical gradient behind cover, the top 470pt of Today, and hero cards.
- **Cloud haze** `#EAF5FD`: back cloud row. **Cloud white** `#FFFFFF`: front row. **Cloud peach** `#FFE4C7`: the same front-row circles drawn 10pt higher, underneath white.

### Surfaces
- **Canvas** `#F4F9FC`: page background once the sky fades out.
- **Surface** `#FAFDFF`: standard cards. **Glass** white at 78–92%: cards floating on sky.
- **Tile** `#E0EFFA`: icon tiles, ring track, bar tracks, eyebrow capsule, selected tab.
- **Hairline** `#D5E4EF`: 1pt card borders and row dividers.

### Ink
- **Ink** `#2A3E50`: headlines, figures, row titles, ring bead rim.
- **Secondary** `#66798B`: body copy, units, captions.
- **Tertiary** `#9DB0C0`: axis labels, timestamps, unselected tabs.

### Action & data
- **Action** `#3F9DEA`: the primary capsule, text links, selected range segment.
- **Data** `#1C9AD6`: curve stroke, ring progress, tile glyphs, progress bars, selected tab.

### Risk status
- **OK** `#1BB37A` on `#DDF5EA`; **Warn** `#F0A23A` on `#FFF3DF`; **Alert** `#EC6B5C` on `#FDE8E4`.
- Scores below 4.5 are OK, 4.5–6.9 Warn, 7.0 and above Alert. These colours are never used decoratively.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro | 50pt | 900 | −2.2 | Cover only, two-tone |
| Display | SF Pro | 34pt | 800 | −1.1 | Tab screen titles |
| Headline | SF Pro | 30pt | 800 | −1.0 | Date title, centred report headline |
| Section | SF Pro | 20pt | 800 | −0.4 | Group headings, with a blue text link opposite |
| Figure XL | SF Pro Rounded | 42pt | 800 | −1.2 | Reading inside the ring |
| Figure | SF Pro Rounded | 21–26pt | 700 | −0.5 | Stat tiles, hero stats |
| Row Title | SF Pro | 16pt | 600–700 | 0 | List rows, report titles |
| Button | SF Pro | 17–19pt | 700 | 0 | Capsule label; caption line 13pt 500 at 88% white |

Principles: words are SF Pro, **numbers are SF Pro Rounded** — the rounded numerals match the capsule geometry. Report headlines are Title Case with a closing full stop; everything else is sentence case.

## 4. Component & Surface Craft

- **Primary capsule**: full capsule, Action fill, white bold label, blue glow. Horizontal inset 24–32pt from the screen edge. Two-line variant: 13pt caption over 19pt label.
- **Soft card**: Surface fill, 22pt radius, 1pt hairline, 18pt padding. Grouped list cards use 0 padding with 16pt/13pt row insets and full-width 1pt dividers.
- **Hero card**: 28pt radius, white 92%, white 1pt edge, shadow `#3B82B8 16% / r24 / y12`. On Detail the hero is filled with the sky gradient and a 30%-scale cloud bank along its bottom edge.
- **Icon tile**: 40pt square (32pt in stat tiles), radius 28% of size, glyph 44% of size, medium weight. Alert rows swap to coral glyph on `#FDE8E4`.
- **Floating tab capsule**: white, hairline, shadow `#4A86B8 16% / r20 / y10`, 20pt side margins, 6pt inner padding; four items; the selected item sits in a Tile capsule and turns azure.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt. Card gap 12pt. Section gap 26pt, with 12pt between a section heading and its card.
- Today: sky runs 470pt deep and dissolves into Canvas over the last 70pt, so the hero card sits in the sky and the lists sit on plain canvas.

## 6. Data, Media & Interactive States

- **Pressure ring**: 208pt, 270° sweep starting bottom-left. Track Tile, progress a `#7CC4F4` → Data gradient, both 16pt round-cap. 28 inner ticks every 10° (every third is longer and Tertiary). The bead is 26pt white with a 5pt Ink rim and sits on the arc at the current value; scale ends are labelled `980` and `1040`.
- **Pressure curve**: 3pt Data stroke with horizontal-tangent smoothing; area fill Action 26% → 0%; dotted hairline grid (2 on / 5 off); dashed Tertiary line at 1013.2 hPa for sea-level normal; the latest point is a white dot with a navy rim and a 22pt azure halo.

## 7. Do's & Don'ts

**Do**
- Let the sky and clouds show on every entry point; fade to Canvas before dense lists begin.
- Keep the peach strictly beneath the white cloud row — it is a glow, not a colour block.
- Lead every list row with a pale blue icon tile and end it with a status mark or value.
- Use exactly one sky-blue capsule per screen.

**Don't**
- Don't use black or neutral grey; ink is slate navy and greys are blue-tinted.
- Don't use green, amber or coral for anything except risk status.
- Don't use system navigation bars, grouped `List` styling or a full-width tab bar.
