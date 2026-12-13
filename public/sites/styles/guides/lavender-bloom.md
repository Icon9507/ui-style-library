---
version: alpha
name: Lavender Bloom
description: "A soft, pearl-lit wellness journal style: a near-white lavender canvas that fades a shade cooler toward the bottom, crisp white 20pt cards on a whisper of violet shadow, near-black ink and one near-black capsule action per screen — and at its heart a translucent six-lobed lavender bloom with a two-stroke face that quietly wears the user's mood."
colors:
  primary: "#17151F"
  bloom-core: "#C9B8F2"
  bloom-rim: "#E7DEFB"
  bloom-face: "#6E5DB8"
  lavender: "#8E7BD6"
  apricot: "#EDB98E"
  mood-scale: ["#ADA9CF", "#BAB2E4", "#C9B8F2", "#D2B6F0", "#DDB4EA"]
  light:
    canvas-top: "#F7F6FB"
    canvas-bottom: "#EEEAF8"
    card: "#FFFFFF"
    well: "#F1EFF6"
    track: "#E8E5F0"
    lavender-soft: "#EFE9FC"
    hairline: "#ECE9F2"
    dash: "#D3CEDF"
    ink: "#17151F"
    text: "#3B3846"
    secondary: "#8A859A"
    tertiary: "#B3AFC0"
    destructive: "#D9694A"
  dark:
    canvas-top: "#121118"
    canvas-bottom: "#17141F"
    card: "#1E1C26"
    well: "#26232F"
    track: "#2C2937"
    lavender-soft: "#2A2440"
    hairline: "#2B2834"
    dash: "#3D3949"
    ink: "#F3F1F8"
    text: "#D6D2E0"
    secondary: "#9A95AA"
    tertiary: "#6B6779"
    destructive: "#E68062"
typography:
  page-title: { fontFamily: SF Pro Display, fontSize: 28px, fontWeight: 600, lineHeight: 1.15, letterSpacing: -0.4px }
  mood-name: { fontFamily: SF Pro Display, fontSize: 26px, fontWeight: 600, lineHeight: 1.15, letterSpacing: -0.3px }
  stat-figure: { fontFamily: SF Pro Display, fontSize: 30px, fontWeight: 600, lineHeight: 1.0 }
  section-head: { fontFamily: SF Pro Display, fontSize: 20px, fontWeight: 600, lineHeight: 1.2 }
  card-title: { fontFamily: SF Pro Text, fontSize: 17px, fontWeight: 600, lineHeight: 1.25 }
  button: { fontFamily: SF Pro Text, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro Text, fontSize: 15.5px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro Text, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro Text, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  caption: { fontFamily: SF Pro Text, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.3 }
  tab-label: { fontFamily: SF Pro Text, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.2 }
rounded:
  hairline-chip: 8px
  tile: 14px
  row-card: 18px
  card: 20px
  photo: 20px
  full: 9999px
spacing:
  gutter: 20px
  card-padding: 18px
  row-padding: 14px
  card-gap: 12px
  section-gap: 26px
  pill-height: 56px
  tab-height: 62px
---

# Design System: Lavender Bloom (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. This file describes a *style*; the example product (a food-and-feeling journal) is only a carrier — move the treatment to any calm, personal tracking product.

## 1. Visual Theme & Atmosphere

Lavender Bloom feels like a pearl held up to morning light. The canvas is almost white — `#F7F6FB` at the top — and drifts, over the full height of the screen, to a faint cool lilac `#EEEAF8` at the bottom. There is no header band, no coloured bar, no hero banner: a 28pt semibold title in near-black ink sits directly on the canvas, and everything else lives on crisp white 20pt cards lifted by a single, very soft violet-tinted shadow (`0 8 24 rgba(80,60,140,.06)`). Cards look like paper laid on frosted glass, not like tiles stamped onto a grid.

Colour is spent with great restraint. Ink is near-black `#17151F`; support text is a lilac-tinged grey `#8A859A`. The only saturated object on most screens is **the bloom** — a translucent, six-lobed lavender flower built from three crossing frosted capsules, a pearly core, and a two-stroke face. Its overlapping lobes darken where they cross, like layered vellum, and on the home screen a wide radial glow lets it float. The bloom is the product's voice: five expressions on a five-stop scale (very unpleasant → very pleasant), and its core tint warms from cool grey-lavender `#ADA9CF` to pink-lavender `#DDB4EA` as the mood rises. Everywhere else lavender appears only as hushed support — a slider fill, a bar, a soft `#EFE9FC` disc behind a glyph.

Actions are **near-black capsules**: one full-width 56pt `#17151F` pill with white 17pt semibold text, at most once per screen, anchoring the bottom of the scroll or pinned above the home indicator. Secondary actions are soft grey capsules or 40pt white circular icon buttons with a 1pt hairline ring.

The mood is calm, kind and clinical in the best sense: generous 20pt gutters, quiet vertical cadence, nothing shouting. Data is gentle — thin rounded bars, a single macro ring, a strip of tiny blooms — never a dense dashboard.

**Key Characteristics:**
- Pearl canvas with a top-to-bottom gradient `#F7F6FB → #EEEAF8`; never pure white, never a coloured header
- White 20pt continuous-radius cards with one soft violet shadow; rows inside cards split by 1pt `#ECE9F2` hairlines inset past the thumbnail
- The signature **bloom**: three crossing frosted capsules (6 lobes) + pearl core + two-stroke face; five moods, five tints
- Near-black ink `#17151F`; secondary `#8A859A`; lavender only for mood and gentle data
- One near-black 56pt capsule CTA per screen, white semibold label
- Soft rounded food tiles: pastel ground + white disc + tinted SF Symbol
- Floating white capsule tab bar with filled/semibold active glyph in ink
- Sentence case everywhere; SF Pro Display for headings, SF Pro Text for everything else

## 2. Color Palette & Roles

### Ink & Action
- **Ink** (`#17151F`): titles, values, active tab, the CTA capsule fill, selected date disc.
- **Text** (`#3B3846`): notes, body lines, nutrient names.
- **Secondary** (`#8A859A`): subtitles, meta, inactive tab, slider end labels.
- **Tertiary** (`#B3AFC0`): timestamps, footnotes, chevrons, goal values.

### Canvas & Surfaces (Light)
- **Canvas** (`#F7F6FB → #EEEAF8`): vertical gradient behind every screen, edge to edge.
- **Card** (`#FFFFFF`): every grouped surface; 20pt radius (18pt for single-row cards).
- **Well** (`#F1EFF6`): stepper capsules, camera disc, quiet fills inside cards.
- **Track** (`#E8E5F0`): slider track, empty progress segments, segmented control ground.
- **Lavender Soft** (`#EFE9FC`): disc behind insight glyphs, selected mood in a picker, mood-entry tiles.
- **Hairline** (`#ECE9F2`) and **Dash** (`#D3CEDF`, 1.5pt 5/4 dashed — empty photo slot).

### Canvas & Surfaces (Dark)
- Canvas `#121118 → #17141F`; card `#1E1C26` with no shadow and a 1pt `#2B2834` ring; well `#26232F`; track `#2C2937`; lavender soft `#2A2440`.
- Ink `#F3F1F8`; text `#D6D2E0`; secondary `#9A95AA`; tertiary `#6B6779`.
- In dark mode the CTA capsule inverts: fill `#F3F1F8`, label `#17151F`. The bloom keeps its light tints and gains a 20% stronger glow.

### The Bloom
| Part | Value |
|------|-------|
| Lobe gradient | rim `#E7DEFB` (top) → mood core (bottom), 82% opacity so crossings deepen |
| Lobe edge | 1.4% of size, white at 75% |
| Core | radial white 85% → 25%, 50% of size |
| Face stroke | `#6E5DB8`, 3.4% of size, round caps |
| Glow (hero only) | radial mood core 45% → 0, 1.8× size |

Mood cores: very unpleasant `#ADA9CF` · unpleasant `#BAB2E4` · neutral `#C9B8F2` · slightly pleasant `#D2B6F0` · very pleasant `#DDB4EA`.

### Data
- **Lavender** `#8E7BD6` (protein, primary series), **Bloom core** `#C9B8F2` (carbs / secondary series), **Apricot** `#EDB98E` (fat / third series). No other chart colours.

### Food Tiles (content colour)
Pastel ground with a white 68% disc and a tinted glyph: fish `#F6E7DA / #C57A47`, greens `#E5F0DF / #6E9C5E`, grains `#F3ECDD / #B49461`, bakery `#F6EBDD / #C69A62`, roots `#FBE6D6 / #E08A4E`, berries `#F5E1EA / #C45C82`, coffee `#EDE6DF / #8A6A55`.

### Semantic
- **Destructive**: `#D9694A` glyph on a `#FCEDE7` disc — only for delete. Never red text in lists.
- **Positive change**: lavender-face `#6E5DB8` text on Lavender Soft capsule. No green.

## 3. Typography Rules

### Font Family
- **Headings**: SF Pro Display (`Font.system(size:weight:)` ≥ 20pt). **Everything else**: SF Pro Text. No rounded, serif or mono faces.
- **Numbers**: `.monospacedDigit()` for timestamps, kcal, grams, deltas.
- **Chinese**: PingFang SC, Semibold for heads, Regular for body; drop negative tracking.

### Hierarchy

| Role | Size | Weight | Colour | Tracking | Notes |
|------|------|--------|--------|----------|-------|
| Page Title | 28pt | 600 | Ink | −0.4 | Left-aligned on canvas, top of every tab |
| Mood Name | 26pt | 600 | Ink | −0.3 | Centred beneath the bloom |
| Stat Figure | 30pt | 600 | Ink | 0 | With a 14pt Secondary unit on the baseline |
| Meal Title | 26pt | 600 | Ink | −0.3 | Detail headline |
| Section Head | 20pt | 600 | Ink | 0 | Above card groups, 26pt above / 12pt below |
| Card Title | 17pt | 600 | Ink | 0 | Inside cards; also the CTA label (white) |
| Row Title | 15–15.5pt | 600 | Ink | 0 | Journal and ingredient rows |
| Body / Note | 13.5pt | 400 | Text | 0 | One-line note snippet |
| Meta | 13pt | 500 | Secondary | 0 | kcal · mood, card captions with a 13pt glyph |
| Caption | 12.5pt | 400 | Tertiary | 0 | Timestamps, footnotes |
| Tab Label | 10.5pt | 500 / 600 | Secondary / Ink | 0 | Under 19pt glyph |

### Principles
- Two weights do the work: 600 for what matters, 400/500 for support.
- Only the mood block is centred (prompt, bloom, mood name, timestamp, slider). Everything else is left-aligned.
- Sentence case; no ALL-CAPS eyebrows.

## 4. Component Stylings

### Buttons
**Primary Capsule** — full width minus 20pt gutters, 56pt, fill Ink `#17151F`, label 17pt semibold white, optional 16pt semibold leading glyph. One per screen. Pressed: 0.85 opacity.
**Soft Capsule** — 50pt, Track `#E8E5F0` at 70%, label 16pt semibold Ink. Sits above a primary capsule ("Add details").
**Circle Icon** — 40pt white disc, 1pt Hairline ring, 16pt medium glyph in Ink. Destructive variant: `#FCEDE7` disc, `#D9694A` glyph.

### Cards
- White, 20pt continuous radius, shadow `rgba(80,60,140,.06)` radius 12 y 8, 16–18pt padding.
- Stat card: 13pt Secondary glyph+label → 30pt figure + 14pt unit → a 6pt progress row (capsule segments; filled Ink for counts, Bloom Core for scales, Track for empty).
- List card: rows 14pt padding, 1pt hairline inset to the text edge (78pt with a 52pt tile).

### The Bloom (signature)
- **Hero** 160pt, centred, with glow, 18pt vertical breathing room, prompt above ("How you feel today") and mood name below.
- **Badge** 16pt without face, inline in meta lines; 38pt with face inside a 52pt Lavender Soft tile for mood-only entries; 38pt in the week strip.
- **Picker** five blooms (40pt idle at 60% opacity; 50pt selected inside a 58pt Lavender Soft disc with a 1.5pt Bloom Core ring).
- Faces: 0 — slanted brows, closed downward eyes, frown; 1 — flat brows, dot eyes, slight frown; 2 — dot eyes, straight mouth; 3 — dot eyes, gentle smile; 4 — happy arc eyes, wide smile.

### Mood Slider
30pt Track capsule; lavender gradient fill (`#E7DEFB → #C9B8F2`) up to the knob; 6pt Secondary dots at five stops; knob 34pt white with a soft shadow and a 16pt Lavender centre; 13pt Secondary end labels.

### Navigation
- **Tab bar**: floating white capsule (92% opacity), 62pt tall, 20pt from the screen sides, 1pt Hairline ring + soft shadow. Four items: glyph 19pt + 10.5pt label; active is filled glyph, semibold, Ink; inactive outline, Secondary.
- **Pushed screen**: 40pt circular back button left, 16pt semibold centred title in Text, circular action right. No system large-title bar.
- **Segmented control**: Track capsule, 3pt inset, white selected capsule with soft shadow, 14pt semibold Ink vs medium Secondary.

### Lists & Inputs
- Journal row: 52pt food tile, title + right-aligned time, meta line (kcal · bloom badge · mood name), note snippet in Text.
- Ingredient row: 44pt tile, title + meta, trailing stepper capsule (Well fill, hairline ring, − value +).
- Photo slots: 150pt squares, 20pt radius; empty slot dashed with a 46pt Well camera disc.

### Data
- **Week strip of blooms**: seven 38pt blooms tinted by mood, a 4pt capsule under each whose height encodes meal count (today in Ink, others Track), day label beneath.
- **Correlation card**: 44pt Lavender Soft disc with outline glyph, "Cause → effect" in 15pt semibold with a tertiary arrow, evidence line in 13pt Secondary, trailing delta 17pt semibold with "mood" caption.
- **Nutrient bars**: 8pt Track capsule, fill in series colour, value semibold Ink + "/ goal" Tertiary.
- **Macro ring**: 92pt, 11pt stroke, three round-capped arcs with small gaps, total kcal centred.

## 5. Layout Principles

### Spacing
- Gutters 20pt; card gap 12pt; section gap 26pt; inner card padding 16–18pt; row padding 14pt.
- Bottom scroll inset ≥110pt on tabbed screens so the floating tab bar never covers content.

### Screen Archetypes
- **Today**: greeting header → centred mood block (prompt, hero bloom, name, timestamp, slider) → two stat cards → one suggestion row card → primary capsule.
- **Timeline**: title + icon circles → week date strip card → day header (title + summary) → list card, repeated.
- **Insights**: title → segmented control → week bloom card → section head → correlation cards → nutrient card.
- **Entry**: pushed nav → photo slots → headline + meta → macro card → ingredient card → feeling picker → pinned primary capsule over a canvas fade.

### Border Radius Scale
8 (small chips) · 14 (tiles) · 18 (single-row cards) · 20 (cards, photos) · full (pills, discs, tab bar).

## 6. Depth & Elevation

| Level | Treatment | Use |
|-------|-----------|-----|
| 0 | Canvas gradient | Background |
| 1 | `rgba(80,60,140,.06)` blur 24 y 8 | Cards, tab bar |
| 2 | `rgba(0,0,0,.10)` blur 8 y 2 | Slider knob, segmented thumb |
| Glow | Radial mood-core halo | Hero bloom only |

No glassmorphism panels, no inner shadows, no gradients on cards. The bloom is the only translucent object.

### Motion
- Bloom morphs between faces with a 0.35s spring; lobes gently scale 0.97→1.0 on change.
- Slider knob snaps to stops with a light haptic.

## 7. Do's and Don'ts

### Do
- Keep the pearl gradient canvas edge to edge
- Put grouped content on white 20pt cards with the soft violet shadow
- Let the bloom be the only expressive, saturated object on a screen
- Use exactly one near-black capsule CTA per screen
- Tint blooms by mood using the five-step scale
- Use pastel food tiles instead of photos when imagery is unavailable

### Don't
- Don't add coloured header bars, purple gradients, or neon glows
- Don't use lavender for buttons, links or titles
- Don't use more than three data colours
- Don't use system `List`/`Form`/`NavigationStack` large titles — they break the canvas
- Don't centre anything except the mood block
- Don't stack two primary capsules

## 8. Responsive Behavior

| Device | Width | Changes |
|--------|-------|---------|
| iPhone SE / mini | 375pt | Hero bloom 132pt; stat figures 26pt; photo slots 130pt |
| iPhone 17 / 17 Pro | 393–402pt | Reference |
| Pro Max | 430–440pt | Hero bloom 180pt; gutters 22pt |
| iPad | 768pt+ | Single 560pt column centred on canvas |

- Touch targets ≥44pt (stepper glyphs 30pt within a 44pt hit row; circle icons 40pt + padding).
- Dynamic Type scales titles, rows and notes; bloom sizes, ring and tab labels stay fixed.
- Canvas runs under status bar and home indicator; pinned CTA sits 8pt above the safe area.

## 9. Agent Prompt Guide

### Quick Color Reference
- Canvas: `#F7F6FB → #EEEAF8` (dark `#121118 → #17141F`)
- Card: `#FFFFFF` (dark `#1E1C26`)
- Ink / CTA: `#17151F`
- Secondary: `#8A859A`; Tertiary `#B3AFC0`
- Bloom: rim `#E7DEFB`, core `#C9B8F2`, face `#6E5DB8`
- Data: `#8E7BD6` · `#C9B8F2` · `#EDB98E`

### Example Component Prompts
- "Build a Lavender Bloom hero: a 160pt bloom made of three `Capsule`s (40% × 98% of size) rotated 30/90/150°, each filled with a `#E7DEFB → #C9B8F2` vertical gradient at 82% opacity with a white 75% stroke, a radial white core at 50% size, and a `#6E5DB8` two-stroke smile face; behind it a radial `#C9B8F2` 45% glow at 1.8× size. Below: 26pt semibold `#17151F` 'Slightly pleasant', a 13pt `#8A859A` timestamp, and a five-stop mood slider."
- "Create a stat card: white, 20pt radius, shadow rgba(80,60,140,.06) r12 y8, 16pt padding; 13pt medium `#8A859A` glyph+label; 30pt semibold figure with 14pt unit; a row of 6pt capsule segments."
- "Make the primary action: full-width 56pt capsule `#17151F`, white 17pt semibold 'Add to journal', pinned 8pt above the home indicator over a canvas fade."

### Iteration Guide
1. Canvas is a pearl gradient — no bars, no bands.
2. White cards, one soft violet shadow, 20pt radius.
3. The bloom is the one expressive object; tint by mood.
4. One near-black capsule CTA per screen.
5. Ink near-black, support lilac-grey; lavender only for mood and gentle data.
6. Floating capsule tab bar; pushed screens use circular nav buttons.
