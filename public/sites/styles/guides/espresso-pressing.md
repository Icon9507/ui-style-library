---
version: alpha
name: Espresso Pressing
description: "A collector's-catalogue iOS style on a warm espresso canvas: hairline-ringed cocoa cards, cream ink, one terracotta accent for ownership, a serif display voice for names, and a signature square sleeve with a coloured vinyl disc half-slid out to its right. Variants read as rows of mini sleeve+disc pairs underlined in terracotta when owned; chrome floats in smoked glass pills."
colors:
  primary: "#E2674B"
  primary-ink: "#2A120C"
  dark:
    canvas: "#1A1412"
    card: "#251D1A"
    card-raised: "#2E2420"
    hairline: "#3A2E29"
    track: "#3F322C"
    glass: "#2B221EE6"
    ink: "#F4EDE6"
    text: "#DCD1C8"
    secondary: "#9C8E85"
    tertiary: "#6E625B"
  light:
    canvas: "#F5EFE9"
    card: "#FCF8F4"
    card-raised: "#FFFFFF"
    hairline: "#E4D9CF"
    track: "#E9DFD6"
    glass: "#FCF8F4E6"
    ink: "#2A1F1B"
    text: "#45372F"
    secondary: "#7D6F66"
    tertiary: "#A89990"
  vinyl:
    black: "#17110F"
    pink: "#E6A2BE"
    smoke: "#8C8580"
    rose-smoke: "#B98A99"
    seafoam: "#8FC2AE"
    cobalt: "#3D63B8"
    gold: "#C9A66B"
    oxblood: "#7A2B2E"
    clear: "#D9D3CC"
typography:
  page-title: { fontFamily: SF Pro Display, fontSize: 36px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  artist-display: { fontFamily: New York, fontSize: 38px, fontWeight: 600, lineHeight: 1.05, letterSpacing: -0.5px }
  variant-display: { fontFamily: New York, fontSize: 32px, fontWeight: 600, lineHeight: 1.1 }
  card-name: { fontFamily: New York, fontSize: 21px, fontWeight: 600, lineHeight: 1.15 }
  nav-title: { fontFamily: SF Pro Text, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  group-title: { fontFamily: SF Pro Text, fontSize: 16px, fontWeight: 500, lineHeight: 1.25 }
  body: { fontFamily: SF Pro Text, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  count-line: { fontFamily: SF Pro Text, fontSize: 14px, fontWeight: 400, lineHeight: 1.25 }
  meta: { fontFamily: SF Pro Text, fontSize: 12px, fontWeight: 400, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro Text, fontSize: 11.5px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 1.6px }
  tab-label: { fontFamily: SF Pro Text, fontSize: 11px, fontWeight: 500, lineHeight: 1.1 }
rounded:
  sleeve: 2px
  bar: 2px
  card: 18px
  pill: 9999px
  glass-group: 9999px
spacing:
  gutter: 12px
  page-margin: 20px
  card-padding: 14px
  section-gap: 26px
  tab-bar-height: 64px
---

# Design System: Espresso Pressing (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: a 402pt-wide iPhone. This file describes the *style*; the record-collector product in the examples is only one way to dress it.

## 1. Visual Theme & Atmosphere

Espresso Pressing is a record shop at closing time: a deep roasted-brown canvas (`#1A1412`) that is warm, never black, with cocoa cards (`#251D1A`) outlined by a single 1pt hairline (`#3A2E29`). Cream ink (`#F4EDE6`) carries names and numbers; a dusty taupe (`#9C8E85`) carries everything that supports them. Against this low, brown, matte world there is one warm accent — **terracotta** (`#E2674B`) — and it always means the same thing: *mine*. Owned counts, the owned share of a progress bar, the underline beneath an owned variant, the check badge on a disc, the "In my collection" pill.

The signature object is the **sleeve + disc**: a square, flat cover with a coloured vinyl record half-slid out to its right. The disc carries the product's colour — pink, smoke, seafoam, cobalt, marbled, splatter — and it is the only place saturated colour is allowed to live. Grooves are drawn as faint concentric rings; a small centre label echoes the sleeve; a dark spindle hole finishes it. At grid size the pair reads as an object, at strip size as a swatch, at hero size as the subject of the screen.

Names are set in a **serif display** (New York) — artists, variants, card titles — which gives the catalogue the dignity of a printed liner note. Everything else is SF Pro Text in small, quiet sizes; eyebrow labels are tracked uppercase in Tertiary. Chrome floats: grouped glyph buttons sit in smoked-glass capsules at the top, and a floating pill tab bar with a separate circular camera button hovers above content at the bottom.

**Key Characteristics:**
- Espresso canvas `#1A1412` edge to edge; cocoa cards `#251D1A` with a 1pt `#3A2E29` ring and 18pt continuous corners
- One accent, terracotta `#E2674B`, reserved for ownership and the primary action — never decoration
- Sleeve + half-out coloured disc as the recurring hero, grid, strip and swatch object
- Serif display for proper names; SF Pro Text 12–16pt for meta; tracked uppercase eyebrows
- Smoked-glass capsule button groups (terracotta glyphs) top-left and top-right
- Floating pill tab bar (4 tabs) + detached circular camera button
- 12pt gutters, 20pt page margins, 2pt sleeve corners (objects are square, chrome is round)

## 2. Color Palette & Roles

### Accent
- **Terracotta** (`#E2674B`): owned count numerals, owned fill in progress bars, owned underline under a variant, check badge on a disc, filled "Following" / "In my collection" pills (text on it `#2A120C` or cream at 600), glyphs inside the top glass groups, the selected tab's icon + label. Same value in light mode (`#D2573C` if contrast needs it).

### Surfaces (Dark — the default)
- **Canvas** `#1A1412` — every screen background.
- **Card** `#251D1A` — artist cards, info cards, chips; always with a 1pt **Hairline** `#3A2E29` stroke.
- **Card Raised** `#2E2420` — selected segment, sheet surface, pressed rows.
- **Track** `#3F322C` — progress tracks, resting chart bars.
- **Glass** `#2B221E` @ 90% over `.ultraThinMaterial` — top button groups and tab bar.

### Surfaces (Light)
- Canvas `#F5EFE9`, Card `#FCF8F4`, Raised `#FFFFFF`, Hairline `#E4D9CF`, Track `#E9DFD6`. Ink `#2A1F1B`, Text `#45372F`, Secondary `#7D6F66`, Tertiary `#A89990`. Discs keep their colours; black vinyl gets a 1pt hairline ring on light canvas.

### Text
- **Ink** `#F4EDE6`: names, titles, figures. **Text** `#DCD1C8`: chip labels, row labels. **Secondary** `#9C8E85`: counts, meta, years. **Tertiary** `#6E625B`: eyebrows, disabled actions, chart labels.

### Vinyl (content colour)
| Finish | Base | Treatment |
|---|---|---|
| Black | `#17110F` | grooves `#FFFFFF` 6% |
| Pink | `#E6A2BE` | solid, grooves black 7% |
| Smoke | `#8C8580` | 70% opacity, radial darkening |
| Rose smoke | `#B98A99` | 75% opacity |
| Seafoam | `#8FC2AE` | solid |
| Cobalt | `#3D63B8` | solid |
| Gold | `#C9A66B` | solid |
| Marbled | two finishes | angular gradient, 6 stops |
| Splatter | base + dots | 14 deterministic dots of a second colour |

### Semantic
- Owned = terracotta. Wanted = cream outline bookmark. Missing = Track grey. No green, no red: a problem report uses terracotta text and counts as accent use.

## 3. Typography Rules

### Font Family
- **Display**: New York (`.system(design: .serif)`) 600 — artist names, variant names, card names, value figures.
- **UI**: SF Pro Text / Display — everything else. Tabular digits for counts and values.

### Hierarchy
| Role | Size | Weight | Colour | Notes |
|---|---|---|---|---|
| Page Title | 36pt | 700 SF | Ink | "Collection", "Stats" — left, under the glass bar |
| Artist Display | 38pt | 600 serif | Ink | Pushed artist page header |
| Variant Display | 32pt | 600 serif | Ink | Detail sheet, under the hero object |
| Value Figure | 40pt | 600 serif | Ink | One money/total figure per screen |
| Card Name | 21pt | 600 serif | Ink | Artist card in grid |
| Nav Title | 17pt | 600 SF | Ink | Centred title between glass groups |
| Group Title | 16pt | 500 | Ink | Release group head, year in Secondary 400 beside it |
| Body | 15pt | 400 | Secondary | Card copy |
| Count Line | 14pt | 400 | Secondary | "16 of 104 pressings" — the numeral 600 Terracotta |
| Meta | 12pt | 400 | Secondary | Captions, chip subtitles |
| Eyebrow | 11.5pt | 600, +1.6 tracking, UPPERCASE | Tertiary | Section labels, catalogue line "US · 2024 · HALFLIGHT" |
| Tab Label | 11pt | 500 | Secondary / Terracotta | Under tab glyphs |

### Principles
- Serif for *who/what* (names), sans for *how many/when* (data).
- Uppercase is allowed only for eyebrows and the stat words "HAVE · WANT · KNOWN"; never for buttons.
- Numbers that express ownership are terracotta; all other numbers are Ink.

## 4. Component Stylings

### Sleeve + Disc (signature)
- **Sleeve**: square, 2pt corners, flat abstract artwork (2–3 flat colours, one geometric motif), 0.5pt inner highlight `#FFFFFF` 8%, shadow `#000` 35% r6 y3.
- **Disc**: diameter = sleeve side × 0.94, positioned behind the sleeve, centre offset right by 0.5× side (half-out). 10–14 groove rings at 0.5pt; centre label 34% of diameter in the sleeve's colour; spindle hole 4% in Canvas.
- **Owned badge**: 26pt (hero) / 14pt (mini) terracotta circle with a bold check, at disc's lower right.
- Sizes: hero 150pt sleeve; grid 96pt with two back sleeves fanned behind (+12/+24pt, 3°/6°); strip 56pt; swatch disc 34pt alone.

### Buttons
- **Glass Group**: capsule, 50pt tall, Glass fill + hairline, 2 glyphs 22pt regular terracotta, 56pt per slot. Back button is a 50pt glass circle with a cream chevron.
- **Primary Pill**: terracotta capsule 48pt, cream 17pt 600 label + filled glyph. **Secondary Pill**: same shape, 1pt hairline, Tertiary label + outline glyph.
- **Follow Chip**: capsule 32pt, 1pt terracotta stroke, terracotta star + "Follow" 15pt 500. **Following**: filled terracotta, dark ink star.
- **Link Pill**: card-filled capsule, hairline, glyph + label + `chevron.right` 12pt.

### Cards
- Card fill, 1pt hairline, 18pt radius, 14pt padding. Inside: eyebrow → body → rows. Info cards may carry a leading 26pt outline glyph and trailing chevron.

### Progress Bar
- 4pt tall, capsule; Track `#3F322C`, owned part Terracotta. Always preceded by the count line it echoes.

### Navigation
- **Top**: glass group(s) at 20pt margins, 50pt tall, 8pt under the status bar; pushed screens add a centred 17pt 600 nav title.
- **Tab Bar**: floating capsule 64pt tall, 20pt from the leading edge, 12pt above the home indicator; 4 slots (glyph 22pt filled + 11pt label); selected slot gets a Raised inner capsule and terracotta colour. A 64pt glass circle with `camera` sits 10pt to its right.
- **Segmented control**: 40pt capsule track in Card; selected segment Raised with Ink label, unselected Secondary.

### Data
- **Decade bars**: vertical bars 22pt wide, 3pt radius, Track fill, the largest in Terracotta; value above, label below in 12pt Tertiary.
- **Value trend**: 2pt terracotta line, area fill terracotta 18%→0%, end dot 7pt with a 3pt Canvas ring; month labels 11pt Tertiary.
- **Colour swatches**: 4×2 grid of 34pt discs, name 13pt Text, count 12pt Secondary.

## 5. Layout Principles
- Page margin 20pt; gutter 12pt between grid columns and strip items; 26pt between sections; 10pt eyebrow→content.
- Grid: two columns of artist cards, card width = (W − 40 − 12) / 2.
- Variant strip: 4 per row, each pair = sleeve 56pt + 18pt of disc visible, 2pt underline under the sleeve.
- Content scrolls under floating chrome; bottom inset 110pt so the last row clears the tab bar.

## 6. Depth & Elevation
- Flat cards (hairline, no shadow). Only physical objects cast shadows: sleeves (r6 y3 35%) and the disc under the sleeve. Glass chrome uses material blur + hairline, no drop shadow beyond 25% r12.

## 7. Do's and Don'ts
### Do
- Let the disc be the colour; keep the rest brown, cream and taupe.
- Use terracotta only for ownership and the one primary action.
- Set names in serif and data in sans.
### Don't
- No purple, no neon, no gradients on chrome, no coloured header bands.
- No photographic covers with real artists — flat geometric artwork only.
- Don't round sleeves beyond 2pt; don't put discs in front of sleeves except on the detail hero.

## 8. Responsive Behavior
- 375pt: grid sleeves 84pt, strips 3 per row. 440pt: strips stay 4, gutters grow to 14pt.
- Dynamic Type scales body/meta; serif display caps at 44pt.
- Touch targets ≥ 44pt; strip pairs are 64pt tall tap areas.
- Floating tab bar respects bottom safe area + 8pt.

## 9. Agent Prompt Guide
### Quick Color Reference
Canvas `#1A1412` · Card `#251D1A` · Hairline `#3A2E29` · Ink `#F4EDE6` · Secondary `#9C8E85` · Tertiary `#6E625B` · Terracotta `#E2674B`.
### Example Component Prompts
- "A 175pt cocoa card with hairline ring: two fanned sleeves behind a front sleeve, a pink disc peeking out right, serif artist name 21pt, '9 of 14 pressings' with the 9 in terracotta, 4pt progress bar."
- "A release group: 16pt title + year, trailing terracotta '2/4', four 56pt sleeve+disc pairs, owned ones underlined in terracotta."
### Iteration Guide
- If a screen feels flat, enlarge the sleeve+disc, not the colour. If it feels busy, remove terracotta until only ownership remains.
