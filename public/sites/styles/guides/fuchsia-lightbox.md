---
version: alpha
name: Fuchsia Lightbox
description: "A cheerful tracing-studio iOS style: warm paper-grey canvas, borderless white squircle tiles that each hold one black line drawing, and a single loud coral-to-fuchsia gradient reserved for the hero card and the primary action. A glossy black capsule sits inside the gradient, tiny mint 'Free' and amber 'PRO' badges pin to tile corners, and a blush streak pill floats above the tab bar."
colors:
  primary: "#121112"
  accent: "#FF2D8A"
  light:
    canvas: "#F4F3EE"
    surface: "#FFFFFF"
    well: "#E4E2DC"
    hairline: "#E9E7E1"
    ink: "#121112"
    secondary: "#76746E"
    tertiary: "#A9A7A0"
    coral: "#FF6A5C"
    pink: "#FF2D8A"
    magenta: "#F21FA6"
    tangerine: "#FFA640"
    blush: "#FFEAF3"
    badge-free: "#62E6A4"
    badge-free-ink: "#0B4A2C"
    badge-pro: "#FFB700"
    badge-pro-ink: "#3B2A00"
    grid-dot: "#DEDCD6"
  dark:
    canvas: "#141314"
    surface: "#211F21"
    well: "#2C2A2C"
    hairline: "#343134"
    ink: "#F6F4EF"
    secondary: "#A19E98"
    tertiary: "#6E6B67"
    coral: "#FF7A6C"
    pink: "#FF4B9B"
    magenta: "#F53DB2"
    tangerine: "#FFB45C"
    blush: "#3A1F2C"
    badge-free: "#62E6A4"
    badge-free-ink: "#0B4A2C"
    badge-pro: "#FFB700"
    badge-pro-ink: "#3B2A00"
    grid-dot: "#3A373A"
typography:
  nav-title: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  hero-title: { fontFamily: SF Pro, fontSize: 27px, fontWeight: 700, lineHeight: 1.1 }
  detail-title: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 700, lineHeight: 1.1 }
  figure: { fontFamily: SF Pro Rounded, fontSize: 44px, fontWeight: 700, lineHeight: 1.0 }
  section: { fontFamily: SF Pro, fontSize: 21px, fontWeight: 700, lineHeight: 1.2 }
  banner-script: { fontFamily: New York, fontSize: 34px, fontWeight: 600, fontStyle: italic, lineHeight: 1.0 }
  button: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.35 }
  chip: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  badge: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 700, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  badge: 8px
  segment: 13px
  thumb: 16px
  stat-pill: 20px
  tile: 24px
  card: 28px
  hero: 34px
  capsule: 9999px
spacing:
  margin: 16px
  tile-gap: 12px
  card-padding: 20px
  hero-padding: 22px
  section-gap: 30px
  chip-height: 36px
  cta-height: 60px
  circle-button: 40px
---

# Design System: Fuchsia Lightbox (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: **Paperglow**, a camera-overlay tracing app.

## 1. Visual Theme & Atmosphere

Fuchsia Lightbox looks like a sheet of drawing paper under a lamp with one neon sticker on it. The canvas is a warm paper grey (`#F4F3EE`), and almost everything on it is a plain white squircle with **no border and no shadow** — the 5% tone difference between paper and tile is all the separation there is. Each tile carries one black line drawing, centred, with generous air.

Against that quiet, one object shouts: the **hero card**, a diagonal gradient from coral `#FF6A5C` through hot pink `#FF2D8A` to magenta `#F21FA6`, sprinkled with white dust specks, holding a **glossy black capsule** as its action. Two tilted white-framed photo cards (84×108, ±8°) break its top edge. The gradient returns only for the primary action, the selected tab glyph, progress fills and the "today" bar.

**Key Characteristics:**
- Warm paper canvas `#F4F3EE`; white tiles with no border, no shadow, 22–28pt continuous radius
- Black 1.7pt round-capped line art (drawn on a 100-unit grid) as the only imagery; optional flat washes
- One coral→pink→magenta hero gradient per screen, 34pt radius, pink glow `#FF2D8A 28% / r18 / y10`
- Glossy black capsule CTA (60pt) inside the gradient, with a diagonal white 22% sheen
- Corner badges: mint `Free`, amber `PRO`, 22pt tall, 8pt radius, bold 11.5pt
- Floating blush streak pill above a flat white tab bar; selected tab = gradient glyph + pink label

## 2. Color Palette & Roles

### Neutrals
- **Canvas** `#F4F3EE` — the only screen background; also the track colour for bars, rings and sliders.
- **Surface** `#FFFFFF` — tiles, cards, circle buttons, unselected chips, tab bar.
- **Well** `#E4E2DC` — segmented control track.
- **Ink** `#121112` — titles, line art, selected chip, black CTA, past-day bars.
- **Secondary** `#76746E` — body, captions, unselected chip text. **Tertiary** `#A9A7A0` — inactive tabs, axis labels.
- **Hairline** `#E9E7E1` (0.5pt) — only inside list cards and atop the tab bar.

### Signal gradient
- **Hero** — `#FF6A5C → #FF2D8A → #F21FA6`, top-leading to bottom-trailing. Hero card and the streak stat tile.
- **Sunset** — `#FFA640 → #FF5A6E → #FF2D8A`. Primary button on paper, progress fills, selected tab glyph, focus brackets, stat-pill icons.
- **Pink** `#FF2D8A` flat — emphasised words in a sentence, delta pills, selected tab label.
- **Blush** `#FFEAF3` — the streak pill and delta pill background.

### Badges
- **Free** `#62E6A4` with `#0B4A2C` text. **PRO** `#FFB700` with `#3B2A00` text. The amber also colours the crown.

Contrast: Ink on Canvas 16.9:1; Secondary on Surface 4.7:1; white on Pink 3.5:1, so text on the gradient is ≥15.5pt or bold.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Nav title | SF Pro | 20pt | 700 | Centred screen name |
| Hero title | SF Pro | 27pt | 700 | White, on the gradient |
| Figure | SF Pro Rounded | 44–50pt | 700 | Weekly time, streak count |
| Section | SF Pro | 21pt | 700 | Shelf titles |
| Banner script | New York italic | 34pt | 600 | One editorial word-pair per banner |
| Button | SF Pro | 18–19pt | 600 | Capsule labels |
| Chip | SF Pro | 15pt | 400 / 600 selected | Category chips |
| Meta | SF Pro | 12–14pt | 400 | Captions, dates |
| Badge | SF Pro | 11.5pt | 700 | Free / PRO |

Principles: bold sans does the talking; the serif italic appears once per screen at most. Digits in charts and percentages use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Template tile**: white square, 24pt radius (22pt at 128pt shelf size). Art inset 26pt with caption, 16pt without. Badge 10pt from top-right. Caption bottom-left: name 13pt 600 + minutes 12pt tertiary.
- **Hero card**: 222pt tall, 34pt radius, 22pt padding. Title at 30pt from top, subcopy limited to 210pt width so the photo cards have room, CTA pinned 20pt from bottom.
- **Black capsule CTA**: `#121112`, 60pt, `plus` glyph + label in white; 46pt-wide white 22% sheen rotated 22°, clipped to the capsule.
- **Chips**: 36pt capsules, 16pt horizontal padding, 10pt gap; selected is Ink with white 600 text. The row fades into a white circle "more" button on the right.
- **Streak pill**: blush capsule, 66pt, 1pt pink 22% stroke, pink glow; white 46pt circle with gradient brush glyph; one pink phrase in the headline.
- **Paper stage** (detail): white card, 34pt radius, 22pt dot grid `#DEDCD6`, art at 1.5pt line, 3pt gradient corner brackets, black `LIVE GUIDE` chip top-left, white opacity slider capsule docked at the bottom.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt; tile gap 12pt; card padding 20pt; section gap 30pt; title-to-shelf 14pt.
- Grids are two equal columns; shelves use 128pt tiles and bleed off the right edge.
- Floating pill keeps 28pt side margins and 12pt above the tab bar; scroll content reserves 110pt beneath.
- Only one gradient block and one floating element per screen.

## 6. Data, Media & Interactive States

- **Bars**: 22pt-wide capsules on 112pt Canvas tracks. Past days Ink, today Sunset (vertical), future empty. Value above in 11.5pt; today's value pink.
- **Ring**: 9pt stroke on a Canvas track, angular tangerine→magenta, round cap, rounded bold percentage centred.
- **Progress**: 6pt Sunset capsule on Canvas track; percentage right-aligned; 100% turns the label mint-ink.
- **Line art**: always Ink on white; washes are flat, at most three per drawing; never gradients inside art.
- **Steps**: 84pt white tiles; current step has a 2pt Sunset ring and a black index dot; upcoming steps draw at 28% ink.

## 7. Do's & Don'ts

**Do**
- Keep tiles borderless and shadowless; let paper-vs-white do the work.
- Limit the gradient to one hero block plus small accents per screen.
- Use black for selection and structure; pink for emphasis and progress.

**Don't**
- Don't put body-size regular text on the gradient.
- Don't outline tiles, add drop shadows to them, or tint their backgrounds.
- Don't mix photos or 3D renders into the grid — line art only.
- Don't use system grouped `List`, large titles, or a translucent tab bar.
