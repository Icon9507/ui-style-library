---
version: alpha
name: Raspberry Spindle
description: "A quiet, object-first iOS player style: a cool fog-grey canvas with no chrome, one photoreal black record with a raspberry label and a brushed-steel tonearm floating on a soft pool of shadow, bold SF Pro titles, mid-grey glyph controls, a white disc play button, and a 3pt scrub line with a raspberry dot. Sheets swap shadow for 1.2pt outlined cards and one raspberry capsule."
colors:
  primary: "#0B0B0D"
  accent: "#F7335B"
  light:
    canvas: "#F1F4F6"
    sheet: "#F2F2F6"
    surface: "#FFFFFF"
    chip: "#E3E6E9"
    track: "#D3D6DA"
    hairline: "#C4C7CC"
    ink: "#0B0B0D"
    glyph: "#6A6E73"
    secondary: "#8B8F95"
    tertiary: "#B4B8BD"
    raspberry: "#F7335B"
    raspberry-deep: "#E2264E"
    vinyl: "#141416"
    steel-light: "#F2F3F4"
    steel-dark: "#A4A7AC"
  dark:
    canvas: "#121315"
    sheet: "#17181B"
    surface: "#232528"
    chip: "#2A2C30"
    track: "#34373B"
    hairline: "#3F4246"
    ink: "#F4F5F6"
    glyph: "#A3A7AC"
    secondary: "#888C92"
    tertiary: "#5C6065"
    raspberry: "#FF4A6E"
    raspberry-deep: "#E2264E"
    vinyl: "#050506"
    steel-light: "#E4E6E8"
    steel-dark: "#8D9096"
typography:
  title: { fontFamily: SF Pro, fontSize: 23px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 0px }
  track: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 0px }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.25 }
  value: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.3 }
  chip: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.0 }
  time: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.2 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  badge: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.0 }
  cta: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  sleeve: 4px
  badge: 7px
  chip: 10px
  card: 14px
  cta: 9999px
  disc: 9999px
spacing:
  margin: 22px
  sheet-margin: 20px
  text-inset: 40px
  card-padding: 16px
  card-gap: 12px
  transport-gap: 44px
  play-disc: 62px
  record: 232px
  cta-height: 56px
---

# Design System: Raspberry Spindle (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed mode.

## 1. Visual Theme & Atmosphere

Raspberry Spindle is a record player that behaves like a still life. The screen is a cool **fog-grey desk** (`#F1F4F6`) with nothing drawn on it — no nav bar, no cards, no dividers — and one object placed in the middle: a **black record with a raspberry label**, a brushed-steel tonearm resting on its edge, and a wide, blurred pool of shadow underneath. Everything else is deliberately flat so the object is the only thing with depth.

Controls are **mid-grey glyphs** (`#6A6E73`) sitting directly on the canvas with no containers. The single exception is the play control: a 62pt **white disc** with a long, faint drop shadow, echoing the record above it. Text is plain SF Pro — a bold 22pt track title, grey times, nothing decorative. Sheets (membership, monthly rotation) drop depth entirely: outlined cards on `#F2F2F6`, closed by one raspberry capsule.

**Key Characteristics:**
- Fog-grey canvas `#F1F4F6`, edge to edge, no chrome and no cards on the player
- 232pt record: radial black `#232326 → #0A0A0B`, 0.5pt groove rings, two angular sheens, raspberry label at 33.5% of the diameter, steel spindle
- Brushed-steel tonearm: 37pt conic-gradient pivot knob, 6.5pt rounded stroke, dark headshell rotated 24°
- Shadow belongs only to physical objects: record pool `black 16% / blur 26`, play disc `black 10% / r22 / y12`
- 3pt scrub line on `#D3D6DA` track with a 10pt raspberry dot
- Outlined cards with no fill; selection = 2pt raspberry outline + filled check

## 2. Color Palette & Roles

### Ink & glyphs
- **Ink** `#0B0B0D`: titles, row titles, bold values.
- **Glyph** `#6A6E73`: every icon control — search, dial, shuffle, repeat, transport, queue, close.
- **Secondary** `#8B8F95`: artist lines, times, captions, footer links.
- **Tertiary** `#B4B8BD`: release year / track counts, overflow dots.

### Surfaces
- **Canvas** `#F1F4F6` — player and crate.
- **Sheet** `#F2F2F6` — membership and rotation.
- **Surface** `#FFFFFF` — play disc and the sheet's bottom action bar only.
- **Chip** `#E3E6E9` — the "Recents" dropdown and the 30pt close circle.
- **Track** `#D3D6DA` — scrub track, in-card dividers; **Hairline** `#C4C7CC` — card outlines.

### Accent discipline
- **Raspberry** `#F7335B`: record label, scrub fill and dot, the active repeat glyph, now-playing title, selected outline, check, badges, feature icons, the CTA capsule.
- Never tint a background with it, never use it for body copy.
- Extra hues (mustard, cobalt, moss, burnt orange) may appear only *inside* artwork: sleeve thumbnails and the labels of other records.

Contrast: Ink on Canvas 18.0:1; Glyph on Canvas 4.7:1; white on Raspberry 3.7:1 (CTA is 17pt semibold, large-text compliant).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Title | SF Pro | 23pt | 700 | Sheet headline, ink + raspberry halves, centred |
| Track | SF Pro | 22pt | 700 | Now-playing title, crate header |
| Row title | SF Pro | 17pt | 600 | Record names, plan names, card heads |
| Value | SF Pro | 17pt | 700 | Prices, totals, right-aligned figures |
| Body | SF Pro | 17pt | 400 | Feature lines |
| Time | SF Pro | 15pt | 400 | Elapsed / remaining, artist line |
| Meta | SF Pro | 13.5pt | 400 | Captions under values, timeline labels |
| CTA | SF Pro | 17pt | 600 | Capsule label |

Principles: one family, hierarchy by weight alone (400 / 600 / 700). Sentence case everywhere; no all-caps, no tracking tricks. All numerals use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Record**: 232pt circle; label 33.5%; dead-wax ring (black 55%) at 40%; grooves every 2.4pt from 42% to 96.5% radius, each ninth ring brighter. Small versions (34–50pt) drop the grooves.
- **Play disc**: 62pt white circle, glyph 26pt in Glyph grey; play glyph is nudged 2pt right for optical centring. Skip glyphs 25pt, 44pt away on each side.
- **Scrub line**: 3pt capsule; fill and 10pt dot in raspberry; times below, 9pt gap.
- **Dropdown chip**: 36pt tall, 10pt radius, Chip fill, 16pt semibold label + bold chevron.
- **Crate row**: 52pt sleeve (4pt radius, two-tone gradient, faint ring) with a 50pt record peeking 20pt out to the right; title / artist / meta stacked; 0.5pt separator starting at the text edge.
- **Outlined card**: 14pt continuous radius, 1.2pt Hairline, 16pt/14pt padding, no fill. Selected: 2pt raspberry + white 55% fill.
- **Two-dot line**: 2pt raspberry rule capped with 7pt dots; labels left- and right-aligned beneath — used for "today → after trial" and "first drop → longest session".
- **CTA bar**: white panel with a 0.5pt top rule; 56pt raspberry capsule; three grey text links evenly spaced below.

## 5. Layout, Spacing & Rhythm

- Player margin 22pt for icons; text and scrub line are inset 40pt so they sit under the record's width.
- Vertical order on the player is fixed: icons → record → title block → transport → utility row. Flexible space is distributed between them; the record never touches text.
- In the crate the record slides up until only its lower quarter is visible and the arm swings off the right edge; the list occupies the freed space.
- Sheets use a 20pt margin and a 12pt gap between cards; the title has 6pt extra below it.

## 6. Data, Media & Interactive States

- **Week bars**: 9pt capsules, heights proportional to minutes; past days Glyph 55%, today raspberry, empty day a 5pt Track stub. Day initials below; today's is bold ink.
- **Ranked list**: 34pt mini record carrying the album's label colour, title / artist, spin count in secondary.
- **Now playing**: title turns raspberry and the trailing glyph becomes a raspberry waveform.
- **Active toggle**: glyph switches from Glyph grey to raspberry (`repeat` → `repeat.1`); no pill behind it.
- **Pressed**: glyphs drop to 60% opacity; play disc scales to 0.96.

## 7. Do's & Don'ts

**Do**
- Keep exactly one dimensional object per screen and let it own all the shadow.
- Put controls straight on the canvas as grey glyphs.
- Use outline weight and colour, not fill, to show selection on sheets.

**Don't**
- Don't add a navigation bar, tab bar or card behind the player controls.
- Don't introduce a second accent hue in chrome; other colours live only inside sleeve art.
- Don't fill cards with white or drop shadows under them.
- Don't use thin or light weights, all-caps labels or serif type.
