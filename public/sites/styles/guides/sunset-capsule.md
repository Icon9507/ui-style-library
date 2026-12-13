---
version: alpha
name: Sunset Capsule
description: "A night-studio iOS style: an indigo-to-ink gradient canvas with a violet glow in the top-left corner and a faint halftone dot band, deep navy panels that sink into it, periwinkle pills for every choice, and exactly one loud object per screen — a sunset-gradient capsule (amber to vermilion to magenta) with a pale peach rim. Rounded bold type throughout; a mint glyph marks where you are."
colors:
  primary: "#FF4E1F"
  accent: "#2EE6A8"
  dark:
    canvas-glow: "#5348CF"
    canvas: "#221A7C"
    canvas-deep: "#0C0838"
    panel: "#0F0A40"
    well: "#0B0733"
    pill: "#2C2A8E"
    pill-stroke: "#4441BF"
    iris: "#4A47CC"
    iris-edge: "#7C79F2"
    tab: "#2B2772"
    text: "#FFFFFF"
    secondary: "#B1AEE6"
    muted: "#7C79BE"
    line: "#8F8CF5"
    sun-amber: "#FFA83A"
    sun-vermilion: "#FF4E1F"
    sun-magenta: "#E83F92"
    sun-rim: "#FFD3B2"
    mint: "#2EE6A8"
    gold: "#FFC531"
typography:
  figure: { fontFamily: SF Pro Rounded, fontSize: 44px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0px }
  title: { fontFamily: SF Pro Rounded, fontSize: 25px, fontWeight: 800, lineHeight: 1.15, letterSpacing: 0px }
  cta: { fontFamily: SF Pro Rounded, fontSize: 21px, fontWeight: 800, lineHeight: 1.0 }
  nav: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  section: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 700, lineHeight: 1.2 }
  body: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 600, lineHeight: 1.4 }
  segment: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 700, lineHeight: 1.0 }
  chip: { fontFamily: SF Pro Rounded, fontSize: 14px, fontWeight: 700, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 600, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro Rounded, fontSize: 11px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.8px }
  tab: { fontFamily: SF Pro Rounded, fontSize: 11px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  icon-square: 13px
  art-small: 14px
  row: 22px
  panel: 26px
  panel-large: 28px
  tab-bar: 30px
  art-hero: 36px
  pill: 9999px
spacing:
  margin: 20px
  panel-padding: 18px
  panel-gap: 14px
  section-gap: 20px
  row-gap: 10px
  chip-height: 36px
  cta-height: 62px
  cta-inset: 30px
  tab-height: 72px
  tab-inset: 10px
---

# Design System: Sunset Capsule (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Demo product: **Humline**, a fictional AI song studio.

## 1. Visual Theme & Atmosphere

Sunset Capsule is a recording booth at midnight with one warm lamp on. The canvas is never flat: a vertical run from indigo `#221A7C` to ink `#0C0838`, a violet glow `#5348CF` blooming from the top-left corner, and a faint **halftone dot band** across the middle (13pt grid, 0.6–3pt dots, 5–18% opacity) that reads as a distant waveform.

Everything you type into or read from is a **navy panel** (`#0F0A40` at 92%) that sits *darker* than the canvas, so panels look carved in rather than stacked on. Choices are **periwinkle pills**. The whole colour budget is then spent on one object: the **sunset capsule**, an amber → vermilion → magenta gradient with a 2pt peach rim and an orange glow, floating just above the tab bar. Type is SF Pro Rounded, bold and heavy only.

**Key Characteristics:**
- Indigo-to-ink gradient canvas with top-left violet glow and a faint halftone dot band
- Navy panels darker than the canvas, 26–28pt continuous radius, 1pt white 5% edge, no shadow
- Sunset capsule: `#FFA83A → #FF4E1F → #E83F92`, 62pt tall, 2pt `#FFD3B2` rim, glow `#FF4E1F 45% / r20 / y10`
- Periwinkle pills (`#2C2A8E`) for options; outlined twin (`#4441BF`, 1.5pt) for unselected
- Selected state = iris fill `#4A47CC` plus a lighter 1.5pt `#7C79F2` rim, never a colour change alone
- Floating tab bar: 72pt tall, 30pt radius, `#2B2772`; selected glyph is mint `#2EE6A8`
- Gold `#FFC531` reserved for credits and "in progress" eyebrows

## 2. Color Palette & Roles

### Night surfaces
- **Canvas** `#221A7C → #0C0838 → #090529`: the only background, always a gradient.
- **Panel** `#0F0A40`: prompt areas, rows, chart cards, lyric block.
- **Well** `#0B0733`: segmented-control trough, bar-chart tracks, progress tracks.

### Periwinkle controls
- **Pill** `#2C2A8E`: filled chips, play buttons, action pills, toggle track (off).
- **Pill stroke** `#4441BF`: outlined chips, "More Styles", unplayed waveform bars.
- **Iris** `#4A47CC` + **Iris edge** `#7C79F2`: the selected segment, selected chip, active bars, the "rendering" card.

### Text
- **Text** `#FFFFFF`: titles, typed prompt, chip labels, selected tab label.
- **Secondary** `#B1AEE6`: descriptors, style lines, units.
- **Muted** `#7C79BE`: hints, counters, neighbouring lyric lines, inactive tabs.

### Accent discipline
- **Sunset** (amber `#FFA83A`, vermilion `#FF4E1F`, magenta `#E83F92`): the primary capsule, the active play/pause disc, the played portion of the waveform, the single peak bar in a chart. One *large* sunset object per screen; small echoes must be the same action or the same data point.
- **Mint** `#2EE6A8`: "you are here" — selected tab glyph, section eyebrow of the current lyric, leading style bar, credit meter, toggle on.
- **Gold** `#FFC531`: credits badge, `RENDERING` tag, recap eyebrow. Never a button.

Contrast: white on Panel 18.6:1; Secondary 9.1:1; Muted 4.7:1 (metadata only). Capsule labels stay ≥ 20pt heavy.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro Rounded | 44pt | 800 | 0 | Recap numeral; unit beside it at 17pt 700 |
| Title | SF Pro Rounded | 25pt | 800 | 0 | Song title on the player |
| CTA | SF Pro Rounded | 21pt | 800 | 0 | Sunset capsule label |
| Section | SF Pro Rounded | 17pt | 700 | 0 | Group heads, with a muted "(Optional)" hint |
| Body | SF Pro Rounded | 15–16pt | 600 | 0 | Typed prompt (16pt); row titles (15pt, 700) |
| Chip | SF Pro Rounded | 14pt | 700 | 0 | Pills and action buttons |
| Meta | SF Pro Rounded | 12.5–13.5pt | 600 | 0 | Style lines, durations, captions |
| Eyebrow | SF Pro Rounded | 10.5–12pt | 800 | +0.8 | `RENDERING`, `CHORUS`, `THIS WEEK` |
| Tab | SF Pro Rounded | 11pt | 700 | 0 | Tab labels |

Principles: minimum weight is semibold. Title Case for buttons and section heads; all-caps only for the 11pt eyebrows. Durations, counters and chart values use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Segmented capsule**: Well trough, 4pt padding, two 112×36 segments. Selected = Iris fill + Iris-edge rim. Centred in the top chrome between two 40pt icon squares.
- **Prompt panel**: 28pt radius, 20pt padding; text at 16pt/600 with 4pt line spacing, counter bottom-right, then a footer row — a filled pill on the left, label + toggle on the right.
- **Sunset capsule**: 62pt tall, 30pt side inset, glyph + label centred. Sits 10pt above the tab bar; list content fades out beneath it via a gradient mask.
- **Tab bar**: 10pt side inset, four items, 20pt glyph over 11pt label, 6pt gap.
- **Song row**: 72pt tall, 22pt radius, 52pt art tile (14pt radius), title + style line (flexible column, may shrink to 90% before truncating), heart, duration, 38pt play disc, 10pt gaps. The playing row gains an Iris-edge rim and a sunset disc.
- **Hero art**: 252pt square, 36pt radius, 1.5pt white 14% rim, magenta glow `35% / r30 / y16`.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; panel gap 14pt; section gap 20pt; title-to-panel 10pt; row gap 10pt.
- Bottom dock (capsule + tab bar) occupies ~146pt; keep the last fully legible element above it and let the rest fade.
- One panel per idea. Never nest a panel inside a panel — use pills or a Well track inside instead.

## 6. Data, Media & Interactive States

- **Waveform**: 52 capsule bars, 3pt gap, heights from layered sines (14–100%). Played portion masked with the sunset gradient; the rest Pill-stroke at 80%.
- **Bar chart**: seven columns on 62pt Well tracks, 9pt radius. Ordinary days Iris; zero days a 6pt Pill stub; the single peak day takes the sunset gradient with a peach rim and white labels.
- **Cover art**: drawn in Canvas from a seed — three motifs (low sun over horizon stripes, off-centre record rings, ribbon waves with a moon) across six palettes, finished with a white 16% top sheen.
- **Pressed**: scale 0.97 and drop the glow; **disabled** capsule desaturates to Pill with Muted label.

## 7. Do's & Don'ts

**Do**
- Keep the canvas alive: gradient, corner glow and dot band on every screen.
- Make panels darker than what is behind them.
- Pair every selected state with the lighter Iris-edge rim.
- Let the sunset capsule be the brightest and widest object in view.

**Don't**
- Don't use the sunset gradient for decoration, text, or more than one large element per screen.
- Don't put drop shadows on navy panels; only the capsule, tab bar and hero art glow.
- Don't use regular or light font weights, or switch to the default (non-rounded) design.
- Don't use system `List`, `Form` or a standard `TabView` bar — the dock is custom and floating.
