---
version: alpha
name: Specimen Plate
description: "A natural-history plate rendered as an iOS screen: one flat sheet of warm bone paper, one full-colour cut-out subject standing in front of its own wide-set caps name, and two overlapping flat discs — large sage, small deep slate — bleeding off the edge behind it. Graphite type and 1pt bracket hairlines do the rest; the interface has no hue of its own."
colors:
  primary: "#2B2F31"
  accent: "#AEB5A3"
  light:
    canvas: "#F6F2F1"
    canvas-fade-top: "#E9E9E9"
    key: "#FCFCFC"
    ink: "#2B2F31"
    secondary: "#6E7275"
    tertiary: "#9A9EA0"
    hairline: "#2B2F31"
    disc-sage: "#AEB5A3"
    disc-sage-pale: "#DBE1D7"
    disc-fern: "#75897D"
    disc-slate: "#404B50"
    select-key: "#DBE1D7"
    ground-shadow: "#2B2F3133"
  dark:
    canvas: "#1E2426"
    canvas-fade-top: "#252C2E"
    key: "#2E3639"
    ink: "#ECE8E6"
    secondary: "#9EA3A5"
    tertiary: "#71777A"
    hairline: "#ECE8E6"
    disc-sage: "#5E6858"
    disc-sage-pale: "#3A4440"
    disc-fern: "#4E5E55"
    disc-slate: "#2A3336"
    select-key: "#3A4440"
    ground-shadow: "#00000066"
typography:
  plate-title: { fontFamily: SF Pro Expanded, fontSize: 34px, fontWeight: 400, lineHeight: 36px, letterSpacing: -0.6px }
  shelf-title: { fontFamily: SF Pro Expanded, fontSize: 30px, fontWeight: 400, lineHeight: 32px, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro Expanded, fontSize: 28px, fontWeight: 300, lineHeight: 30px, letterSpacing: -0.4px }
  figure-unit: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 400, lineHeight: 14px, letterSpacing: 0px }
  row-name: { fontFamily: SF Pro Expanded, fontSize: 15px, fontWeight: 400, lineHeight: 18px, letterSpacing: 0px }
  nav-label: { fontFamily: SF Pro, fontSize: 10px, fontWeight: 400, lineHeight: 12px, letterSpacing: 0.9px }
  section-label: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 400, lineHeight: 14px, letterSpacing: 0.9px }
  prose: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 18px, letterSpacing: 0px }
  aside: { fontFamily: SF Mono Italic, fontSize: 10.5px, fontWeight: 400, lineHeight: 14px, letterSpacing: 0px }
  fact: { fontFamily: SF Mono Italic, fontSize: 10.5px, fontWeight: 400, lineHeight: 13px, letterSpacing: 0px }
  value-mono: { fontFamily: SF Mono, fontSize: 10.5px, fontWeight: 400, lineHeight: 14px, letterSpacing: 0px }
  axis: { fontFamily: SF Mono Italic, fontSize: 9px, fontWeight: 400, lineHeight: 11px, letterSpacing: 0px }
rounded:
  none: 0px
  bracket-tick: 0px
  thumb: 0px
  round-key: 9999px
  select-key: 9999px
  disc: 9999px
  chart-node: 9999px
spacing:
  margin: 24px
  key-size: 44px
  select-size: 64px
  thumb-size: 40px
  row-height: 56px
  bracket-tick: 6px
  section-gap: 28px
  prose-column: 176px
---

# Design System: Specimen Plate (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

A field-guide plate on a phone: one flat sheet of warm bone (`#F6F2F1`), no cards, no panels. Each screen shows one **full-colour cut-out subject**, unframed. Behind it, a large sage disc (`#AEB5A3` / pale `#DBE1D7`) and a smaller slate disc (`#404B50`) overlap each other and bleed off the screen edge. They are the only UI colour.

The signature move: **the subject stands in front of its own name**. Wide, tight, Regular caps (34pt) sit behind the object, which hides part of the word. Mono-italic bracketed asides like `(Weight)` annotate it. Sections open and close with a 1pt graphite **bracket hairline** with 6pt down-turned ends. Light is the lead mode. Dark is a mapped night variant, never the default.

**Key Characteristics:**
- One flat bone sheet; cover may fade from mist `#E9E9E9` to bone over the top 40%
- Unframed cut-out subject; only shadow is its ground ellipse (`ink 20% / r24 / y14`)
- 2–3 flat overlapping discs: sage ~300pt + slate ~150pt, clipped by the screen edge
- Caps names in SF Pro Expanded Regular 30–36pt, tracking −0.6, partly hidden by the subject
- Bracketed asides in SF Mono Italic 10.5pt, stone `#6E7275`
- Bracket hairlines (1pt, 6pt ticks) frame every section; no row separators
- Only circles are round: 44pt `#FCFCFC` keys, 64pt pale-sage select key
- No interface hue: no coloured icons, buttons, tags or chart fills

## 2. Color Palette & Roles

### Ink
- **Graphite** `#2B2F31`: titles, prose, figures, glyphs, hairlines, chart line. 12.2:1 on bone.
- **Stone** `#6E7275`: asides, units, axis labels. 4.4:1, so use it only ≥10.5pt and never for interactive labels.

### Surfaces
- **Canvas** `#F6F2F1`: the only ground. **Cover fade** `#E9E9E9 → #F6F2F1`: the only gradient.
- **Key** `#FCFCFC`: 44pt back/close fill, no border, no shadow.
- **Select key** `#DBE1D7`: 64pt confirm circle; graphite label 10.1:1.

### Accent discipline
- Discs: sage `#AEB5A3`, pale sage `#DBE1D7`, fern `#75897D` (may replace one), slate `#404B50`. Flat, opaque, no stroke, never tappable, max three per screen.
- Dark (secondary mode): canvas `#1E2426`, ink `#ECE8E6` (12.9:1), stone `#9EA3A5` (6.2:1), discs `#5E6858` / `#2A3336`, keys `#2E3639`.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Plate title | SF Pro Expanded | 34pt | 400 | −0.6 | Subject name, caps, may clip at edge |
| Shelf title | SF Pro Expanded | 30pt | 400 | −0.5 | Collection name, caps |
| Figure | SF Pro Expanded | 28pt | 300 | −0.4 | Stat numerals |
| Figure unit | SF Pro | 12pt | 400 | 0 | `kg`, `°Brix`, 4pt after numeral, baseline |
| Row name | SF Pro Expanded | 15pt | 400 | 0 | List names, caps |
| Nav label | SF Pro | 10pt | 400 | +0.9 | Centred screen label, caps |
| Section label | SF Pro | 11pt | 400 | +0.9 (+8%) | Section heads, caps |
| Prose | SF Pro | 13pt | 400 | 0 | Justified narrow column, 18pt leading |
| Aside / Fact | SF Mono Italic | 10.5pt | 400 | 0 | `(Label)` stone; fact text graphite |
| Value mono | SF Mono | 10.5pt | 400 | 0 | `1.6 kg`, `40 min` |
| Axis | SF Mono Italic | 9pt | 400 | 0 | Chart ticks, endpoints |

Principles: nothing is bold (max 400). Caps only for names, nav and section labels; asides are sentence case in parentheses. Mono fallback: IBM Plex Mono.

**Chinese**: PingFang SC Regular for prose (13/20pt) and labels (11pt, +0.5, no caps). Chinese subject names: PingFang SC Light 30pt. Asides **stay Latin mono italic**.

## 4. Component & Surface Craft

- **Round keys**: 44pt `#FCFCFC` circles at the 24pt margins, 12pt below the status bar; 18pt chevron/close, 1.25pt graphite stroke. Nav label centred on their midline. No bar, no divider.
- **Cover hero**: aside row (`(No. 3 of 9)` left, season right) 50pt below keys; title centred ~130pt lower; ~330pt cut-out overlaps the title's lower 40%. Sage disc bleeds right, slate disc bleeds left behind the base.
- **Header (list/stats/detail)**: title left at margin, its tail under a 180–220pt cut-out on the right; discs bleed off the right edge. Left column ≤176pt holds aside + prose or figures.
- **Bracket hairline**: 1pt graphite, full content width, 6pt end ticks. Section label 8pt below at left; its aside right-aligned on the same baseline.
- **Fact row**: 3 equal columns, aside over value-mono (4pt), then prose 12pt below.
- **Specimen row**: 56pt, no separator. 40pt unframed thumbnail, 24pt gap, row name over taste aside (4pt); right side `(Roast)` over `40 min`. A bracket closes the group.
- **Paging footer**: `← PREV` / `NEXT →` in section-label caps; centred 64pt select key labelled `SELECT`; 32pt above home indicator.
- **Detail columns**: 120pt aside/fact pairs (16pt apart), 16pt gutter, justified prose.
- **Tab bar**: none.

## 5. Layout, Spacing & Rhythm

- Margin 24pt (content 354pt). Only discs and cut-outs may cross it and bleed off-screen.
- Section gap 28pt (close → open bracket); bracket → label 8pt; label → content 14pt.
- Figure stack: aside 4pt above figure, 18pt between figures.
- Last element ≥34pt above home indicator.
- 4pt grid; one hero; ≥30% bare sheet.

## 6. Data, Media & Interactive States

- **Line chart**: 140pt tall under a bracketed section; 1pt graphite polyline with 2.5pt nodes; no fill, no grid; only min/max y ticks in axis style.
- **Peak**: 10pt open ring (1pt) around the node, annotated `(Peak) 11.4, week 6` in aside style; endpoints `(Harvest)` / `(Week 14)` below.
- **Stats**: typeset numerals + units only. No rings, bars or meters.
- **Media**: transparent 3× cut-outs; never masked.
- **Empty**: disc pair, no subject, centred aside `(Nothing here yet)`.
- **Selected**: select key fills `#AEB5A3`; selected row gets a 1pt underline under its name. No tints.
- **Pressed**: keys scale 0.94 (120ms ease-out); rows go to 60% opacity.

## 7. Do's & Don'ts

**Do**
- Overlap the subject onto its own caps name on every hero.
- Limit colour to the disc pair plus the subject's own colours.
- Put every annotation in parentheses, in mono italic.
- Frame sections with down-ticked bracket hairlines.
- Bleed discs and cut-outs off the edge; keep type inside the margin.

**Don't**
- Never use rounded cards or tinted panels.
- Never use coloured icons or buttons.
- Never use bold display type.
- Never place more than three discs.
- Never frame pictures: no boxes, masks or rounded thumbnails.
- Never make dark the lead appearance.
- Don't add shadow, blur or gradient beyond the ground shadow and cover fade.
