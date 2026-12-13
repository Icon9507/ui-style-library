---
version: alpha
name: Cyan Vessel
description: "A hydration-first iOS style on cool alpine white: one luminous cyan that behaves like liquid (it fills vessels, primary capsules and switched-on toggles, and nothing else), sculptural geometric vessels with a moving wave meniscus, bold SF Rounded numerals, soft cool-grey pill cards with no borders, round corner keys, and a wrapping chip cloud with a single navy selection."
colors:
  primary: "#22B8CF"
  primary-text: "#14A7BF"
  primary-back: "#8EDDE9"
  selection: "#22303C"
  light:
    canvas: "#FAFAFC"
    pill: "#F1F4F7"
    glass: "#EBEFF2"
    mist: "#E3F6F9"
    key-solid: "#D3D9DE"
    hairline: "#E3E8EC"
    ink: "#22303C"
    secondary: "#87919B"
    tertiary: "#B3BAC1"
  dark:
    canvas: "#0F1418"
    pill: "#1A2127"
    glass: "#222B32"
    mist: "#0E2E35"
    key-solid: "#3A444D"
    hairline: "#2A333B"
    ink: "#EEF3F6"
    secondary: "#9AA5AF"
    tertiary: "#5F6B75"
typography:
  hero-figure: { fontFamily: SF Pro Rounded, fontSize: 60px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.5px }
  hero-unit: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 700, lineHeight: 1.0 }
  volume-figure: { fontFamily: SF Pro Rounded, fontSize: 50px, fontWeight: 700, lineHeight: 1.0 }
  page-title: { fontFamily: SF Pro Rounded, fontSize: 36px, fontWeight: 700, lineHeight: 1.1 }
  detail-title: { fontFamily: SF Pro Rounded, fontSize: 28px, fontWeight: 700, lineHeight: 1.15 }
  tile-figure: { fontFamily: SF Pro Rounded, fontSize: 32px, fontWeight: 700, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 18.5px, fontWeight: 600, lineHeight: 1.2 }
  card-head: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 700, lineHeight: 1.2 }
  chip: { fontFamily: SF Pro Rounded, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.0 }
  hero-subtitle: { fontFamily: SF Pro Rounded, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.3 }
  fact: { fontFamily: SF Pro Rounded, fontSize: 16.5px, fontWeight: 500, lineHeight: 1.2 }
  row-note: { fontFamily: SF Pro Rounded, fontSize: 14px, fontWeight: 500, lineHeight: 1.25 }
  cta: { fontFamily: SF Pro Rounded, fontSize: 21px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.6px }
  eyebrow: { fontFamily: SF Pro Rounded, fontSize: 12px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 1.1px }
  chart-label: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 600, lineHeight: 1.2 }
rounded:
  bar: 9999px
  tile: 20px
  row-card: 24px
  panel: 26px
  key: 9999px
  full: 9999px
spacing:
  page-margin: 20px
  card-padding: 18px
  row-height: 72px
  fact-row: 42px
  card-gap: 10px
  key-size: 50px
  cta-height: 62px
---

# Design System: Cyan Vessel (iOS)

All dimensions are iOS points (the front matter writes them as `px`; 1px = 1pt). Reference device: a 402pt-wide iPhone 17 Pro. This file describes the *style*. The example product, **Dewdrop** (a calm daily tracker for water, tea and electrolyte drinks), is only there to show the treatment.

## 1. Visual Theme & Atmosphere

Cyan Vessel is a clean, cool sheet of white (`#FAFAFC`) with **one liquid on it**. The cyan (`#22B8CF`) isn't really a brand colour. It's water. It shows up where something is *filled*: the liquid inside a vessel, the inside of a bar, the knob track of a switched-on toggle, and the one primary capsule that pours more in. If a thing isn't filled, it isn't cyan.

The hero of the system is the **vessel**: a big, sculptural, flat-shaded container drawn as a geometric shape (an architectural carafe with neck, shoulder and wide body, or a tapered tumbler with a rounded base). The empty part is a pale cool glass grey (`#EBEFF2`). The liquid rises from the bottom with a slow two-layer sine meniscus (a paler back wave `#8EDDE9` and the full cyan front wave), plus two or three faint white bubbles and one vertical highlight capsule. There's no outline, gloss, gradient or drop shadow. It reads like a well-made object, not a cartoon.

Everything else stays soft and quiet. Secondary surfaces are **cool-grey pills** (`#F1F4F7`): rounded 24–26pt cards with no border and no shadow, a little darker than the canvas. Corner navigation is a pair of **round keys** (50pt circles). Type is **SF Pro Rounded** throughout. Numbers are big and bold, and words are medium and grey. Navy ink (`#22303C`) does the titles, and it's also the *only* selected-state fill (a navy chip with white text), so selection never competes with liquid.

The mood is fresh, calm and tactile, like a glass of cold water on a bright counter. Screens are airy, centred where it's ceremonial (titles, hero figure, vessel) and left-aligned inside cards.

**Key Characteristics:**
- Cool white canvas `#FAFAFC` edge to edge; no coloured header bars, no gradients behind content
- One cyan `#22B8CF` that only means "filled / pour": vessel liquid, bars, on-toggles, the primary capsule
- A large geometric vessel with a two-layer animated wave meniscus is the hero of the home screen
- SF Pro Rounded only; bold tabular numerals, with a unit set smaller in the same colour
- Cool-grey pill cards (`#F1F4F7`, 24–26pt continuous radius) with no stroke and no shadow
- 50pt circular corner keys: solid grey with a white glyph (back/close), soft grey (menu), mist with a cyan glyph (secondary action)
- A wrapping, centred chip cloud with a single navy `#22303C` selected chip
- Uppercase heavy rounded text only on CTAs and tiny column eyebrows (`+ LOG CUP`, `HYDRATION`)
- Drink identity comes from flat mini-tumblers filled with a muted drink colour; no mascots, no 3D icons

## 2. Color Palette & Roles

### Liquid (the only accent)
- **Cyan** (`#22B8CF`): vessel liquid front wave, chart bar fill, toggle "on" track, primary capsule fill, streak badge, selected-tile stroke.
- **Cyan Text** (`#14A7BF`): the hero figure and figure tiles. A notch deeper so large numerals hold on white.
- **Back Wave** (`#8EDDE9`): the rear meniscus layer, and a bar that's still filling (today's bar).
- **Mist** (`#E3F6F9` / dark `#0E2E35`): tint behind a selected tile, the highlighted stat tile, and secondary round keys (with a cyan glyph).

### Canvas & Surfaces (Light)
- **Canvas** (`#FAFAFC`): every screen, behind the status bar and home indicator.
- **Pill** (`#F1F4F7`): row cards, panels, unselected chips, soft keys.
- **Glass** (`#EBEFF2`): the empty part of any vessel, bar tracks, ring tracks, mini-cup bodies.
- **Key Solid** (`#D3D9DE`): back/close keys (white glyph) and the off toggle track.
- **Hairline** (`#E3E8EC`): 1pt dividers inside fact cards, gradation ticks, peeking neighbour values.

### Canvas & Surfaces (Dark)
- **Canvas** `#0F1418`, **Pill** `#1A2127`, **Glass** `#222B32`, **Key Solid** `#3A444D`, **Hairline** `#2A333B`. Cyan stays `#22B8CF`; Back Wave drops to `#1E6F7C`; the selected chip flips to Ink `#EEF3F6` with Canvas text.

### Text
- **Ink** (`#22303C` / dark `#EEF3F6`): page titles, row titles, values, the detail volume figure, the selected chip fill.
- **Secondary** (`#87919B` / dark `#9AA5AF`): hero subtitles, row notes, hydration percentages, fact labels, soft key glyphs.
- **Tertiary** (`#B3BAC1` / dark `#5F6B75`): unselected chip labels, eyebrows, chart day letters, counts, ml units on tiles.

### Content colours (drink identity only)
Muted, flat fills inside mini-tumblers. They never appear as UI colour.

| Drink | Fill |
|------|------|
| Water | `#22B8CF` |
| Green tea | `#8FCB5A` |
| Sparkling | `#A6E4EE` |
| Electrolyte citrus | `#F4C34D` |
| Oolong | `#D49A55` |
| Cold brew | `#7A5243` |
| Hibiscus | `#E0637F` |
| Oat milk | `#DCD6CB` |

### Semantic
- **Goal met**: a filled cyan circle with a white heavy checkmark (week strip). No green.
- **Goal line**: Ink at 45% opacity, 1.5pt, dash 4/4, with a small pill-backed value label.
- **Error**: Ink sentence in a pill card; never a red banner.

## 3. Typography Rules

### Font Family
- **Everything**: SF Pro Rounded (`.system(size:weight:design: .rounded)`). No second family.
- **Numbers**: `.monospacedDigit()` on every value that changes or aligns (percentages, ml, chart labels). Use `.contentTransition(.numericText())` when a figure changes.
- **Chinese**: PingFang SC, Semibold for figures and titles, Medium for labels.

### Hierarchy

| Role | Size | Weight | Colour | Notes |
|------|------|--------|--------|-------|
| Hero Figure | 60pt | 700 | Cyan Text | centred; unit at 30pt/700 on the same baseline |
| Volume Figure | 50pt | 700 | Ink | detail screen; neighbours peek at 26pt in Hairline |
| Page Title | 36pt | 700 | Ink | centred below the key bar |
| Detail Title | 28pt | 700 | Ink | centred; subtitle 15.5pt/600 Secondary |
| Tile Figure | 32pt | 700 | Cyan Text or Ink | unit 17pt/700 |
| Row Title | 18.5pt | 600 | Ink | list cards |
| Card Head | 18pt | 700 | Ink | inside panels; trailing meta 14pt/600 Tertiary |
| Chip | 15–16.5pt | 600 | Tertiary / white | capsule height = 2.25 × size |
| Hero Subtitle | 16.5pt | 600 | Secondary | "of 2,500 ml · 74% of your goal" |
| Fact | 16.5pt | 500 / 700 | Secondary / Ink | label / value |
| Row Note | 14pt | 500 | Secondary | "25 mg caffeine" |
| CTA | 0.34 × height | 800 | white | UPPERCASE, +0.6pt tracking, preceded by a heavy `plus` |
| Eyebrow | 12pt | 800 | Tertiary | UPPERCASE, +1.1pt tracking, column heads only |
| Chart Label | 13pt | 600 / 800 | Tertiary / Ink | today in 800 Ink |

### Principles
- **Figures are the loudest thing.** One hero figure per screen, bold rounded, with a smaller unit in the same colour.
- **Weight ladder**: 800 for CTAs/eyebrows, 700 for titles and figures, 600 for rows and chips, 500 for notes. No light weights.
- **Uppercase only on actions and eyebrows.** Everything else is sentence or title case as written.
- **Centred ceremony, left-aligned content.** Titles, hero and vessel are centred; text inside cards is left-aligned with trailing values.

## 4. Component Stylings

### Buttons

**Primary Capsule (pour)**
- Capsule, 60–62pt tall, horizontal padding = height / 2, fill Cyan, no shadow
- Label: heavy `plus` glyph + UPPERCASE CTA text, white
- One per screen, centred in a bottom row between two round keys

**Compact Add Capsule**
- 46pt-tall Cyan capsule with `+ ADD`, top-right corner of a library screen

**Round Key**
- 50pt circle (54pt in the bottom action row); glyph at 38% of the diameter, bold rounded SF Symbol
- *Solid*: Key Solid fill + white glyph (back `chevron.left`, close `xmark`)
- *Soft*: Pill fill + Secondary glyph (menu, utility)
- *Mist*: Mist fill + Cyan glyph (secondary action that relates to liquid)

**Status Capsule**
- 44pt Pill capsule, UPPERCASE 14.5pt/800 Tertiary text (e.g. date range); informational, not a CTA

### Core Atoms

**Vessel (hero)**
- Geometric silhouette (carafe or tumbler), filled Glass for the empty part
- Liquid = two `WaveShape` layers clipped to the silhouette: back wave Back Wave colour, amplitude 5pt, faster phase; front wave Cyan, amplitude 6pt, sitting 1.5% lower
- 2–3 white bubbles at 20–26% opacity; one 7pt-wide white highlight capsule at 30% on the left wall
- Optional gradation ticks outside the right wall: 12×1.5pt Hairline ticks + 11pt Tertiary values
- No stroke, no shadow, no gradient

**Mini Tumbler**
- 24–28pt wide, tapered with rounded base, Glass body, filled 80% with the drink's content colour and a 2.5pt white meniscus line at 28%

**Chip**
- Capsule, Pill fill + Tertiary label; selected = Ink fill + white label. Exactly one selected per group
- Chip clouds wrap and centre (8pt gaps both ways)

**Capsule Toggle**
- 54×32 capsule, white 26pt knob with a 1.5pt soft shadow; on = Cyan track, off = Key Solid track

**Week Ring**
- 28pt ring, 4pt stroke: Glass track + Cyan trim with round caps; a completed day = filled Cyan circle with a white check; day letter 12.5pt above (today in 800 Ink)

**Streak Badge**
- 50pt Cyan circle with a white 20pt/800 number and a small 22×5 Cyan capsule "lid" floating above it

### Navigation
- No tab bar and no navigation bar backgrounds. The top row is two round keys at the page margin (left = back or the streak badge, right = menu or a compact add/status capsule); a centred date/title stack may sit between them.
- The bottom action row (key · primary capsule · key) is the main control surface on hero screens.

### Lists
- Each row is its own Pill card (24pt radius, 72pt min height, 18pt horizontal padding, 10pt gap between cards)
- Row anatomy: mini tumbler (34pt slot) · title + optional note · trailing Secondary value · trailing toggle
- An Eyebrow column head (`HYDRATION`) sits above the value column, with a Tertiary count at the left

### Data
- **Fill bars**: 30pt-wide capsule tracks in Glass with a Cyan fill from the bottom; today/partial uses Back Wave. Day letters below.
- **Goal line**: dashed Ink 45% across the plot, value in a small Pill capsule at the right end
- **Stat tiles**: two side by side, 24pt radius; the liquid metric gets a Mist tile with a Cyan Text figure, the other a Pill tile with an Ink figure
- **Balance bar**: 14pt capsule split into segments with 3pt gaps, using a cyan tint ramp `#22B8CF → #62CBDC → #9BDDE8 → #CDEFF4`; legend rows below with a 10pt dot, name, ml, and a bold percentage
- **Fact card**: Pill card, 42pt rows split by 1pt Hairlines; label Secondary 500, value Ink 700 tabular

### Input Fields
- Pill-filled 52pt rounded rectangle (16pt radius), 17pt/600 Ink text, Tertiary placeholder; focused = 2pt Cyan inner stroke on a Mist fill. No underlines.

## 5. Layout Principles

### Spacing System
- Base 2pt; common steps 6 / 10 / 14 / 18 / 20 / 26
- Page margin 20pt; bottom action row inset 26pt
- Card padding 18pt; card gap 10pt; section gap 16–26pt

### Screen Archetypes
- **Hero (Today)**: key row → week strip → centred hero figure + subtitle → vessel (flexible, takes the remaining height) → 4 quick-add tiles → action row
- **Library**: key row → centred title → chip cloud → eyebrow row → stacked row cards (scroll)
- **Summary (Rhythm)**: key row → centred title → segmented chips → two stat tiles → chart panel → balance panel (scroll)
- **Calibration (Detail)**: key row → centred title + subtitle → tumbler preview → peeking volume carousel → preset chips → fact card → action row

### Whitespace Philosophy
The vessel needs air: give it at least 270pt of height and keep everything else around it compact. Never put cards or chips beside the vessel.

### Border Radius Scale
- Tiles 20pt · row cards 24pt · panels 26pt · chips, keys, toggles, bars, CTAs: full capsule/circle. Always `.continuous`.

## 6. Depth & Elevation
- Flat. The only shadow in the system is the 1.5pt soft shadow under a toggle knob.
- Hierarchy comes from tone steps (Canvas → Pill → Glass → Key Solid) and the cyan liquid, never from elevation.

### Motion
- The meniscus moves all the time (phase ~1.1–1.5 rad/s); level changes animate with `.snappy(0.45–0.5)`
- Figures roll with `.numericText()`; chip and toggle selection uses `.snappy(0.2–0.3)`

## 7. Do's and Don'ts

### Do
- Keep cyan for liquid, fill and pour, and let navy handle selection
- Make the vessel big, geometric and calm, with a soft moving meniscus
- Use rounded bold numerals with same-colour smaller units
- Use soft pill cards without strokes, and round corner keys
- Tie data to the liquid metaphor: bars fill like glasses, and goal lines are dashed

### Don't
- Don't use mascots, characters, 3D illustrations or sticker art
- Don't use filled cyan header bars or big cyan hero cards. Cyan never paints a large flat panel.
- Don't use gradients, glossy glass, drop shadows on cards, or outlines on vessels
- Don't put more than one primary capsule per screen
- Don't use red badges, countdown promos or purple/violet accents
- Don't use small grey text for anything you can tap

## 8. Responsive Behavior

### Device Sizes
- 375–440pt widths: the vessel scales by height (min 220pt). Quick-add tiles stay four across, with labels allowed to shrink to 80%.

### Dynamic Type
- Rows and chips grow; the hero figure caps at 72pt; the chip cloud rewraps.

### Touch Targets
- Keys 50–54pt, toggles 54×32, chips ≥ 34pt tall, row cards ≥ 72pt.

### Safe Area Handling
- Canvas runs under the status bar and home indicator; the action row sits 8pt above the safe area.

## 9. Agent Prompt Guide

### Quick Color Reference
- Canvas `#FAFAFC` · Pill `#F1F4F7` · Glass `#EBEFF2` · Mist `#E3F6F9`
- Cyan `#22B8CF` · Cyan Text `#14A7BF` · Back Wave `#8EDDE9`
- Ink `#22303C` · Secondary `#87919B` · Tertiary `#B3BAC1` · Hairline `#E3E8EC` · Key Solid `#D3D9DE`

### Example Component Prompts
- "A 196×270 geometric carafe: Glass `#EBEFF2` body, a two-layer sine meniscus at 74% (back `#8EDDE9`, front `#22B8CF`), three faint white bubbles, no outline, with 500 ml ticks on the right."
- "A 62pt Cyan capsule reading `+ LOG CUP` in 21pt heavy rounded white, between a soft-grey 54pt round key and a mist round key with a cyan grid glyph."
- "A list card: `#F1F4F7` 24pt continuous radius, a mini tumbler filled 80% with `#8FCB5A`, 'Green Tea' 18.5pt/600 Ink, '25 mg caffeine' 14pt Secondary, trailing '90%' Secondary tabular, and a cyan capsule toggle."

### Iteration Guide
1. If a screen feels loud, find the cyan that isn't liquid and remove it.
2. If it feels empty, make the vessel or the figure bigger. Don't add cards.
3. Check there's one navy selection per chip group and one cyan capsule per screen.
4. Check every numeral is rounded, bold and tabular.
