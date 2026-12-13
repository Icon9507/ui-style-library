---
version: alpha
name: Glacier Tone
description: "A crisp audio-utility style: icy blue-grey gradient canvas, frosted white cells, and one saturated azure used for the task card with its white action bar, the 92pt numeral and every primary button."
colors:
  primary: "#0A7BFF"
  accent: "#3A3A86"
  light:
    canvas-top: "#EDF4FC"
    canvas-mid: "#E2ECF6"
    canvas-bottom: "#DDE6EA"
    halo: "#CFE3FA"
    frost: "#FFFFFF9E"
    surface: "#FFFFFF"
    azure: "#0A7BFF"
    azure-deep: "#0766EE"
    azure-soft: "#3F98FB"
    azure-tint: "#D6E8FD"
    navy: "#0B2E63"
    ink: "#0B0C10"
    text: "#23272E"
    secondary: "#6C7682"
    tertiary: "#9AA4AF"
    chip-grey: "#DCE2E7"
    hairline: "#D3DCE5"
    indigo: "#3A3A86"
    zone-quiet: "#0A7BFF"
    zone-calm: "#30C759"
    zone-loud: "#F7BE1B"
    zone-risk: "#FB4A26"
  dark:
    canvas-top: "#0C1420"
    canvas-mid: "#0E1826"
    canvas-bottom: "#101B25"
    halo: "#16304F"
    frost: "#FFFFFF14"
    surface: "#18222F"
    azure: "#2B8DFF"
    azure-deep: "#0F6FF2"
    azure-soft: "#2A6FC4"
    azure-tint: "#15335A"
    navy: "#0B2E63"
    ink: "#F3F6FA"
    text: "#D9E0E8"
    secondary: "#8D98A6"
    tertiary: "#5F6B78"
    chip-grey: "#243140"
    hairline: "#263443"
    indigo: "#5453B8"
    zone-quiet: "#2B8DFF"
    zone-calm: "#32D15D"
    zone-loud: "#FFCB2E"
    zone-risk: "#FF5A38"
typography:
  screen-title: { fontFamily: SF Pro, fontSize: 25px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.4px }
  hero-title: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 600, lineHeight: 1.12, letterSpacing: -0.3px }
  numeral: { fontFamily: SF Pro, fontSize: 92px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -2px }
  gauge-value: { fontFamily: SF Pro, fontSize: 39px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.8px }
  stat-value: { fontFamily: SF Pro, fontSize: 23px, fontWeight: 700, lineHeight: 1.1 }
  card-title: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 600, lineHeight: 1.25 }
  plan-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  hint: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 400, lineHeight: 1.25 }
  button: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 600, lineHeight: 1.0 }
  action-bar: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.2px }
  body: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.35 }
  caption: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 400, lineHeight: 1.3 }
  unit: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 700, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  tile: 8px
  chip: 7px
  pill: 9px
  action-bar: 11px
  card: 12px
  cell: 14px
  button: 14px
  sheet: 26px
  tab-bar: 30px
  icon-button: 9999px
spacing:
  margin: 16px
  margin-wide: 24px
  card-padding: 16px
  row-gap: 10px
  section-gap: 24px
  button-height: 56px
  action-bar-height: 48px
  icon-button: 44px
  tile: 54px
  tab-height: 64px
---

# Design System: Glacier Tone (iOS)

All dimensions are iOS points (1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed mode.

## 1. Visual Theme & Atmosphere

Glacier Tone looks like a clean instrument panel laid on a sheet of ice. The canvas is a vertical gradient from pale sky (`#EDF4FC`) to a greener grey-blue (`#DDE6EA`) with one faint radial halo (`#CFE3FA`) behind the upper third. Cards are **frosted cells** — white at 62% with a 1pt white rim — so the gradient always breathes through.

Against that cold field sits one loud colour, **azure `#0A7BFF`**, in three guises: a full-width **task card** with translucent white discs, a clipped illustration and a white action bar; a 92pt **numeral** floating alone mid-screen; and the 56pt **primary button** above the tab bar. Everything else is black bold SF Pro and slate grey. Home sits on a white 55% sheet with 26pt bottom corners; the tab bar mirrors it with 30pt top corners.

**Key Characteristics:**
- Icy gradient canvas `#EDF4FC → #E2ECF6 → #DDE6EA` with one soft halo; never flat white
- One azure `#0A7BFF` for task cards, big numerals, primary buttons and the selected tab
- Task card: 12pt radius, white 7–10% discs, white 48pt action bar with navy uppercase label + arrow
- Frosted cells: white 62%, 1pt white rim, 12–14pt radius, no shadow
- Four-zone arc gauge (blue / green / amber / red) with frosted tick blocks and a white hub
- Sheet tab bar: white 80%, 30pt top corners, four glyph + label items

## 2. Color Palette & Roles

- **Azure** `#0A7BFF` (gradient to `#0766EE`): task card, primary buttons, hero numerals, selected tab, tile glyphs, the rule under the waveform.
- **Azure Soft** `#3F98FB`: plan strip only, so two blue cards can stack without merging.
- **Azure Tint** `#D6E8FD`: 54pt icon tiles, soft "Start" pill, selected segment.
- **Navy** `#0B2E63`: label on the white action bar. Never on canvas.
- **Ink** `#0B0C10`: titles, stat values, units, gauge needle. **Text** `#23272E`: cell descriptions.
- **Secondary** `#6C7682`: helper copy, stat labels, unselected tabs. **Tertiary** `#9AA4AF`: axis labels.
- **Chip Grey** `#DCE2E7`: unselected chips, "Done" pills. **Hairline** `#D3DCE5`: 1pt dividers.
- **Indigo** `#3A3A86`: the single status pill under the gauge; one per screen.
- **Zones**: quiet `#0A7BFF`, calm `#30C759`, loud `#F7BE1B`, risk `#FB4A26` — gauge only; green also drives the switch.

## 3. Typography & Hierarchy

| Role | Size | Weight | Tracking | Use |
|---|---|---|---|---|
| Screen Title | 25pt | 700 | −0.4 | Top-left on every screen |
| Hero Title | 31pt | 600 | −0.3 | Two-line task name on azure |
| Numeral | 92pt | 600 | −2.0 | Frequency reading, azure |
| Gauge Value | 39pt | 700 | −0.8 | Hub reading, ink |
| Stat Value | 23pt | 700 | 0 | Average / Min / Max |
| Card Title | 15.5pt | 600 | 0 | Routine and quick-card titles |
| Button | 15.5pt | 600 | 0 | Primary button label, white |
| Action Bar | 15pt | 700 | +0.2 | UPPERCASE navy label + arrow |
| Body / Caption | 14.5 / 12pt | 400 | 0 | Helper sentences, cell descriptions |
| Unit | 11pt | 700 | 0 | `dB` suffix; `hz` is 21pt bold |

All SF Pro; weight does the work. Uppercase only on the action bar and gauge zone names. Numbers use `.monospacedDigit()`; units are small, bold, ink, baseline-aligned.

## 4. Component & Surface Craft

- **Header**: title left, one or two 44pt white circular icon buttons right, 16pt margins. No nav bar.
- **Plan strip**: `#3F98FB`, 12pt radius, 16pt padding; title + subtitle, chevron, 1pt white 22% divider, seven circles edge to edge. Today = 2pt white ring; future = 1pt white 45% ring.
- **Task card**: meta row (`Day 3 | 45 seconds`), 30pt gap, hero title, "Today's focus", hashtag chips (white 20%, 7pt radius), then the action bar (48pt, 11pt radius, shadow `#05306F 30% / r10 / y6`).
- **Frosted cell**: 54pt Azure Tint tile (8pt radius) + title and two-line caption + soft pill (96×32, 9pt radius).
- **Primary button**: 56pt, 14pt radius, azure, shadow `azure 28% / r12 / y6`; may pair with a 56pt frosted square button.
- **Segments & chips**: 32–38pt tall, 9–10pt radius; selected = azure fill or Azure Tint + azure rim; rest Chip Grey.
- **Tab bar**: 19pt glyph over 11.5pt label; selected azure, others Secondary; extends under the home indicator.

## 5. Layout, Spacing & Rhythm

- Margin 16pt on list screens, 24pt on instrument screens (meter, tone) so controls feel centred.
- Card padding 16pt; rows 10pt apart; sections 24pt apart. The canvas glow orb is drawn as an overlay so it never widens the layout past the screen.
- Instrument screens do not scroll: title on top, instrument in the optical centre, controls stacked above the tab bar with 16pt clearance; flexible spacers absorb height.
- The primary button is always the last element above the tab bar.

## 6. Data, Media & Interactive States

- **Arc gauge**: 240° sweep from 150°. 15pt butt-capped band in four zones with 1° gaps and rotated white labels; three rows of 34 frosted tick blocks, tinted with the zone colour up to the reading; 3.2pt ink needle; 152pt white hub with a pale-blue double ring.
- **Waveform**: three filled sine layers in azure 10/14/20% plus a 1.5pt line, resting on a full-bleed 1pt azure rule.
- **States**: done rows show a grey "✓ Done" pill; pressed buttons darken to `#0766EE`; disabled = 40% opacity.

## 7. Do's & Don'ts

**Do**
- Keep azure to one large block or numeral per screen, plus the primary button.
- Put the white action bar inside azure cards and the azure button on canvas — never the reverse.
- Keep cells translucent and rimmed in white; float instruments in generous empty space.

**Don't**
- Don't use flat white or grey backgrounds, or shadows on frosted cells.
- Don't add a second brand hue; zone colours stay inside the gauge.
- Don't use serif or rounded fonts, system `List`/`Form` grouping, large-title nav bars or a floating capsule tab bar.
