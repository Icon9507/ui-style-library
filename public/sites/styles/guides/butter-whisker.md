---
version: alpha
name: Butter Whisker
description: "A soft, sunny iOS style for companion apps: a sky-blue-to-butter dawn gradient at the top, a white sheet with 38pt top corners rising over it, borderless fog-grey tiles, a glowing butter orb as the single hero object, flat hand-drawn pet mascots with pink blush, and one sun-yellow capsule that carries every primary action with dark ink text."
colors:
  primary: "#FFC721"
  accent: "#FF8C8C"
  light:
    sky: "#E8F3FB"
    butter: "#FBF0D2"
    butter-soft: "#FFF6DC"
    sun: "#FFC721"
    sun-deep: "#F2A900"
    sun-pale: "#FCE7A6"
    sheet: "#FFFFFF"
    tile-top: "#F0F2F4"
    tile-bottom: "#FBFBFC"
    hairline: "#E9EAEE"
    ink: "#2C2C2E"
    secondary: "#6C6C72"
    tertiary: "#A6A6AD"
    blush: "#FFB5BA"
    blush-wash: "#FFE3E4"
    coral: "#FF8C8C"
    sky-ink: "#4E86B8"
    sky-wash: "#DCECF8"
    mascot-navy: "#222C47"
    mascot-calico: "#F2A02E"
    mascot-cocoa: "#5B3A29"
    mascot-cream: "#FFE8B6"
  dark:
    sky: "#1B2430"
    butter: "#2A2418"
    butter-soft: "#3A3220"
    sun: "#FFC721"
    sun-deep: "#FFD45C"
    sun-pale: "#5C4A14"
    sheet: "#1C1C1E"
    tile-top: "#2A2A2D"
    tile-bottom: "#242426"
    hairline: "#38383C"
    ink: "#F5F5F7"
    secondary: "#A9A9B0"
    tertiary: "#6E6E75"
    blush: "#E8959B"
    blush-wash: "#3D2628"
    coral: "#FF9C9C"
    sky-ink: "#8FBDE6"
    sky-wash: "#22303D"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 26px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 0px }
  quote: { fontFamily: SF Pro Rounded, fontSize: 25px, fontWeight: 700, lineHeight: 1.2, letterSpacing: 0px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0px }
  section: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  prompt: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 500, lineHeight: 1.3 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 500, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.35 }
  chip: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  sheet: 38px
  tile: 26px
  tile-small: 24px
  fact: 20px
  chip: 9999px
  button: 9999px
  dock: 9999px
spacing:
  margin: 20px
  sheet-padding: 18px
  tile-padding: 16px
  tile-gap: 14px
  button-height: 58px
  icon-button: 44px
  dock-height: 66px
---

# Design System: Butter Whisker (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: **Mewmo**, a playful translator for cat and dog sounds.

## 1. Visual Theme & Atmosphere

Butter Whisker feels like early sunlight on a kitchen floor. The top of every screen is a **dawn gradient**: pale sky blue (`#E8F3FB`) melting into warm butter (`#FBF0D2`) by about 40% of the height. Over it rises one **white sheet** with 38pt top corners that runs to the bottom edge.

The hero is always the same object: a **glow orb** — a white-to-butter disc sitting in a radial halo of sun yellow that fades to nothing. It holds a glyph, a number or a mascot, and nothing else glows.

Content sits in **fog tiles**: borderless rounded rectangles with a vertical gradient from `#F0F2F4` to `#FBFBFC`, so they look lit from below rather than outlined. The characters are flat, Canvas-drawn **mascots** — a calico cat with closed happy eyes and a navy-and-white dog — with pink blush ovals and small "charm bubbles" (a round thought bubble with a heart, star or fork) pinned at their shoulder. One **sun-yellow capsule** (`#FFC721`) with dark ink text is the only primary action.

**Key Characteristics:**
- Dawn gradient `#E8F3FB → #FBF0D2`, then a white sheet with 38pt top corners
- One glow orb per screen: radial sun halo + white core, 72–176pt
- Borderless fog tiles, 24–26pt continuous radius, top-to-bottom grey-to-white gradient
- Sun-yellow capsule CTA, 58pt tall, ink label (never white), soft yellow shadow
- Flat mascots with pink blush, closed smiling eyes, charm bubbles and 4-point sparkles

## 2. Color Palette & Roles

- **Sky** `#E8F3FB` / **Butter** `#FBF0D2`: the two stops of the top gradient. Never used as tile fills.
- **Sheet** `#FFFFFF`: the content sheet, the dock, mascot avatar discs.
- **Tile** `#F0F2F4 → #FBFBFC`: every card. No border, no shadow.
- **Sun** `#FFC721`: primary button, selected tile ring (2.5pt), selected filter pill, played waveform bars, today's bar, mic button.
- **Sun Deep** `#F2A900`: yellow text and glyphs on pale washes (never Sun itself as text).
- **Sun Pale** `#FCE7A6`: inactive bars. **Butter Soft** `#FFF6DC`: chip washes, orb core edge.
- **Ink** `#2C2C2E`: titles, quotes, button labels. **Secondary** `#6C6C72`: prompts, captions. **Tertiary** `#A6A6AD`: timestamps, axis labels, idle tabs.
- **Blush** `#FFB5BA` / **Coral** `#FF8C8C` / **Blush Wash** `#FFE3E4`: mascot cheeks, heart charms, the "Content/Playful" mood family.
- **Sky Ink** `#4E86B8` / **Sky Wash** `#DCECF8`: the cool mood family (Excited, Alert).

Dark: sheet `#1C1C1E`, tiles `#2A2A2D → #242426`, gradient `#1B2430 → #2A2418`; Sun keeps its ink label and the orb halo drops to 35%.

Contrast: Ink on Sun 9.1:1; Ink on Sheet 13.9:1; Secondary on tile 4.9:1. Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Display | SF Pro Rounded | 26pt | 700 | Greeting or screen title on the gradient |
| Quote | SF Pro Rounded | 25pt | 700 | The translated sentence on a detail screen |
| Figure | SF Pro Rounded | 30–34pt | 700 | Stat numerals, orb score |
| Section | SF Pro Rounded | 19pt | 700 | Sheet section heads |
| Prompt | SF Pro | 18pt | 500 | The onboarding question, in Secondary |
| Button | SF Pro | 17pt | 600 | Capsule labels |
| Row title | SF Pro | 15.5pt | 600 | Card quotes in lists, reason titles |
| Meta | SF Pro | 12.5–13.5pt | 400 | Captions, times (monospaced digits) |
| Chip | SF Pro | 12.5pt | 600 | Mood chips, filter pills |

Rounded is for voice and numbers; plain SF explains. Sentence case everywhere, no all-caps, no tracking tricks.

## 4. Component & Surface Craft

- **Sheet**: white, 38pt continuous top corners, bleeds past the home indicator; shadow `sun-deep 10% / r24 / y−6` so the gradient seems to light its edge.
- **Fog tile**: 26pt radius (24pt in lists, 20pt for fact tiles), gradient fill, 14–18pt padding. Selected = 2.5pt Sun ring plus a 24pt Sun check disc top-right.
- **Glow orb**: halo diameter 1.25× the nominal size, core 0.62×; core shadow `sun 35% / r18 / y6`.
- **Sun button**: 58pt capsule, Sun fill, shadow `sun 45% / r16 / y8`, optional 16pt leading SF Symbol. Secondary action beside it is a 58pt fog circle with an ink glyph.
- **Mood chip**: 26pt capsule, wash fill, tinted 10.5pt glyph and 12.5pt label.
- **Chat card**: 54pt white avatar disc with a mascot, name + time + mood chip, quoted line, then a 24pt Sun play dot with a 3pt-bar waveform and duration.
- **Dock**: floating white capsule, 66pt tall, 20pt side margins, 0.5pt hairline, shadow `black 8% / r22 / y8`; four tabs around a 58pt Sun mic disc lifted 10pt. Tab glyphs sit in a fixed 22pt-tall slot so all four labels share one baseline.

## 5. Layout, Spacing & Rhythm

- Screen margin 20–22pt on the gradient, 18–20pt inside the sheet.
- The gradient zone takes 25–35% of the height; the sheet takes the rest. The orb sits fully on the gradient and never overlaps the sheet edge.
- Tile gap 14pt; list card gap 12pt; section gap 16pt. Side-by-side tiles stretch to the same height, content top-aligned.

## 6. Data, Media & Interactive States

- **Bars**: 22pt-wide full capsules, Sun Pale for past days and Sun for the peak; value above in 11pt, weekday initial below; today's initial turns Ink bold.
- **Waveform**: capsule bars 3–5pt wide with 0.75× gaps; played portion Sun, rest `#DCDDE2`.
- **Mood mix**: a 10pt segmented capsule (Sun / Blush / sky `#A9CDEB`) with a three-row dot legend and right-aligned percentages.
- **Pressed**: scale 0.97 and halo opacity −10%. **Disabled button**: Sun at 30% with Tertiary label.

## 7. Do's & Don'ts

**Do**
- Keep exactly one glow orb and one Sun capsule per screen.
- Put dark ink on yellow; let yellow be a fill, never a text colour on white.
- Draw mascots flat, with blush and closed happy eyes; pin a charm bubble or sparkle beside them.
- Write translations in the pet's voice, in curly quotes.

**Don't**
- Don't outline tiles or give them drop shadows; the gradient fill is the whole effect.
- Don't extend the dawn gradient behind the content; the sheet is always white.
- Don't use photographs, 3D renders or emoji as the pet imagery.
- Don't add a second saturated accent; coral and sky appear only as small chips and washes.
