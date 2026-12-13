---
version: alpha
name: Glimmer Loom
description: "A night-studio iOS style for glow-art drawing: a midnight indigo-black canvas, mandalas drawn as neon tubes (blurred halo, saturated stroke, white-hot core), chunky rounded type, and one pink-to-violet gradient action per screen. Cyan is the currency and the selection colour, amber is the streak, yellow is PRO."
colors:
  primary: "#FF63D8"
  accent: "#3FF2F7"
  dark:
    canvas: "#09091A"
    canvas-deep: "#05050D"
    surface: "#13142B"
    surface-hi: "#1B1C38"
    hairline: "#2C2D4F"
    hairline-soft: "#1F2040"
    ink: "#FFFFFF"
    secondary: "#A9A8C6"
    tertiary: "#6B6A8C"
    neon-magenta: "#FF63D8"
    neon-cyan: "#3FF2F7"
    neon-amber: "#FFAE3D"
    neon-yellow: "#FFD94A"
    neon-violet: "#B583FF"
    neon-lime: "#9CFF6E"
    on-neon: "#190B26"
    cyan-well: "#0D2730"
    cta-start: "#FF6AD5"
    cta-mid: "#D27BFF"
    cta-end: "#A985FF"
typography:
  wordmark: { fontFamily: SF Pro Rounded, fontSize: 46px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -1.2px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 66px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -2px }
  title: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.6px }
  section: { fontFamily: SF Pro Rounded, fontSize: 21px, fontWeight: 700, lineHeight: 1.2 }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 700, lineHeight: 1.25 }
  button: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 13.5px, fontWeight: 500, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro Rounded, fontSize: 11.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.2px }
  chip: { fontFamily: SF Pro Rounded, fontSize: 12px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  option: 16px
  tile: 20px
  cta: 22px
  card: 24px
  preview: 30px
  chip: 9999px
  icon-button: 9999px
spacing:
  margin: 20px
  card-padding: 15px
  panel-padding: 18px
  tile-gap: 14px
  section-gap: 24px
  cta-height: 58px
  icon-button: 40px
  tile-size: 150px
  tab-height: 64px
---

# Design System: Glimmer Loom (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Glimmer Loom is a drawing studio with the lights off. The canvas is a midnight indigo-black (`#09091A`) — blue enough that neon reads as light rather than as flat colour, never neutral grey and never pure black except inside art tiles (`#05050D`), where the darkest value makes the tubes look switched on.

The signature move is **the neon tube**. Every piece of artwork is a symmetric line drawing rendered in three passes: a wide blurred halo at 80% opacity, the saturated stroke, and a thin white core at 30% of the stroke width. The result looks like bent glass tubing, not like a coloured outline. Mandalas repeat rings, petals, rays and stars at 6×, 8× or 12× symmetry.

Around the art, the chrome stays calm: indigo cards (`#13142B`) with a 1pt border (`#2C2D4F`), chunky rounded type in white, lavender-grey secondary copy. Colour has jobs. **Magenta** is the brand and the selected tab. **Cyan** is the currency ("lumens"), selection and the start-drawing action. **Amber** belongs to the streak — the flame, the level pill, the ember-tinted card. **Yellow** means PRO. The single loudest thing on a screen is the **pink-to-violet gradient button** with dark ink text and a soft magenta bloom beneath it.

**Key Characteristics:**
- Midnight canvas `#09091A`; art tiles on near-black `#05050D` with a 1pt `#2C2D4F` border
- Neon tubes: halo (blur ≈ 2.4× stroke) + saturated stroke + white core; round caps and joins always
- SF Pro Rounded, heavy and bold weights; two-tone wordmark (white + cyan)
- One gradient CTA per screen: `#FF6AD5 → #D27BFF → #A985FF`, 22pt radius, ink `#190B26`
- Coloured shadows only — a glow is always the colour of the thing casting it

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#09091A` — every screen background. Heroes may add one radial tint fading to clear.
- **Canvas Deep** `#05050D` — art tiles, inset rows inside cards.
- **Surface** `#13142B` / **Surface Hi** `#1B1C38` — cards, icon buttons, unreached reward nodes.
- **Hairline** `#2C2D4F` (1pt) — card and tile borders; `#1F2040` for dividers and the tab bar top edge.

### Text
- **Ink** `#FFFFFF` — titles, figures, card titles.
- **Secondary** `#A9A8C6` — metadata, descriptions, unselected tabs.
- **Tertiary** `#6B6A8C` — disabled and locked labels.
- **On-neon** `#190B26` — text on the gradient CTA; `#04262B` on solid cyan; `#2B1500` on amber and yellow pills.

### Neon roles
- **Magenta** `#FF63D8` — brand, selected tab, "For you" header, symmetry badge.
- **Cyan** `#3FF2F7` — lumens wallet, reward chips, selected option, today's bar, the Start button.
- **Amber** `#FFAE3D` — streak flame, level pill, completed milestones, streak status copy.
- **Yellow** `#FFD94A` — PRO tags, ratings, countdown copy ("2 days ›").
- **Violet** `#B583FF`, **Lime** `#9CFF6E` — artwork colours; lime also marks a positive delta.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro Rounded | 46pt | 800 | −1.2 | Cover lockup; 25pt in the feed header |
| Figure | SF Pro Rounded | 66pt | 800 | −2.0 | Streak count; 32pt for card figures |
| Title | SF Pro Rounded | 30pt | 800 | −0.6 | Screen and template titles |
| Section | SF Pro Rounded | 21pt | 700 | 0 | Carousel headers, tinted by role |
| Card Title | SF Pro Rounded | 16–20pt | 700 | 0 | Template names, card headings |
| Button | SF Pro Rounded | 18pt | 700 | 0 | CTA labels |
| Meta | SF Pro Rounded | 13.5pt | 500 | 0 | `Symmetry · 8×`, `18.2k traced` |
| Eyebrow | SF Pro Rounded | 11.5pt | 700 | +1.2 | `CANVAS SIZE`, `PALETTE` — the only all-caps |
| Chip / Tab | SF Pro Rounded | 12pt | 700 | 0 | Capsules and tab labels |

Principles: weight carries hierarchy, not size jumps — almost nothing is lighter than medium. Sentence case for names ("Lotus halo"). Numbers use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Art tile**: 150pt square, 20pt continuous radius, `#05050D`, 1pt hairline, mandala inset 8pt. Reward chip bottom-left, PRO tag top-right, each inset 9pt.
- **Gradient CTA**: 54–60pt tall, 22pt radius, three-stop gradient, 1pt white overlay stroke at 35%, shadow `magenta 45% / r18 / y6`. Optional bonus capsule inside: dark ink well at 78%, flame + `+20` + sparkle.
- **Cyan CTA**: solid `#3FF2F7`, ink `#04262B`, cyan shadow; only where a drawing session begins.
- **Chips**: 24–26pt capsule, dark tinted well, 1pt stroke of the tint at ~50%, 12pt bold label plus a 9pt sparkle.
- **Streak card**: 24pt radius, fill `#2A1B10 → #15142A`, amber border fading 70% → 15% on the diagonal, 15pt padding; inner "next reward" row on Canvas Deep with a 4pt gradient progress line.
- **Option cell**: 54pt tall, 16pt radius; selected = cyan well + 2pt cyan stroke + cyan glow; unselected = Surface + hairline.
- **Tab bar**: flat, 3 items, 21pt glyphs with 12pt labels; selected magenta with an 8pt glow, others Secondary.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; carousels bleed off the trailing edge with the third tile cut to signal scroll.
- Card padding 15–18pt; tile gap 14pt; 24pt between sections.
- Hero screens stack centred: glyph → figure → pill row → status capsule, then return to the left-aligned card rhythm.

## 6. Data, Media & Interactive States

- **Weekly bars**: 20pt wide, 7pt radius, magenta-to-violet vertical gradient; today's bar is cyan with a stronger glow and its weekday letter sits in a filled cyan disc. Days not yet reached are 22pt dashed hairline stubs — never zero-height.
- **Milestone track**: 40pt nodes on a 3pt line; completed = amber gradient fill + check; next = 2pt cyan ring with glow; locked = Surface Hi with a tertiary glyph.
- **Deltas**: lime text on a 12% lime capsule with an up-right arrow.
- **Pressed**: scale 0.97, glow halved. **Disabled**: no glow, tertiary tint.

## 7. Do's & Don'ts

**Do**
- Draw every artwork as a tube: halo, stroke, white core, round caps.
- Give each neon colour one job per screen and let the gradient CTA be the only gradient-filled button.
- Tint shadows with the colour of the emitter; keep the canvas blue-black so the glow has something to bloom into.

**Don't**
- Don't use grey or black drop shadows, or put neon strokes on mid-tone surfaces where the halo disappears.
- Don't fill large areas with saturated neon; neon is for lines, dots, small pills and one button.
- Don't use thin or light font weights, sharp corners, or system `List`/`Form` grouped styles.
