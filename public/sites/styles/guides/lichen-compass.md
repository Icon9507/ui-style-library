---
version: alpha
name: Lichen Compass
description: "A soft, map-first iOS style for local discovery: a washed grey-green street map sits behind everything, and a pale lichen drawer with 30pt top corners rises over it. Rounded geometric type in deep pine, grey capsule chips with exactly one citron-yellow selection, 28pt picture cards with white prompts on a dark fade, and a floating white ask capsule paired with a single jade circular action. Small slate pills label values and steps."
colors:
  primary: "#0F4A3F"
  accent: "#17B892"
  light:
    sheet: "#F3F5F1"
    surface: "#FFFFFF"
    well: "#E5E9E4"
    hairline: "#D9DED8"
    pine: "#0F4A3F"
    ink: "#1B2422"
    secondary: "#66706C"
    tertiary: "#9AA39F"
    jade: "#17B892"
    jade-soft: "#CDE6DC"
    citron: "#DAD82E"
    citron-ink: "#33360A"
    slate: "#3E4B48"
    pin: "#D98A1C"
    locate: "#2F7BE0"
    map-base: "#E6EBE6"
    map-block: "#DDE3DD"
    map-road: "#F7F9F6"
    map-park: "#C3E4C3"
    map-water: "#A9D3EE"
  dark:
    sheet: "#141A18"
    surface: "#1E2623"
    well: "#28312E"
    hairline: "#343E3A"
    pine: "#BFE6DA"
    ink: "#EEF2EF"
    secondary: "#9AA5A0"
    tertiary: "#6B7571"
    jade: "#2FCBA5"
    jade-soft: "#1F4A40"
    citron: "#DAD82E"
    citron-ink: "#33360A"
    slate: "#55635F"
    pin: "#E9A03A"
    locate: "#5B9BF0"
    map-base: "#1B2220"
    map-block: "#212A27"
    map-road: "#2C3633"
    map-park: "#234A36"
    map-water: "#1F4563"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 29px, fontWeight: 600, lineHeight: 1.15, letterSpacing: 0px }
  title: { fontFamily: SF Pro Rounded, fontSize: 27px, fontWeight: 600, lineHeight: 1.15 }
  prompt: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 500, lineHeight: 1.25 }
  tab: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 500, lineHeight: 1.0 }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 15.5px, fontWeight: 500, lineHeight: 1.25 }
  chip: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 500, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.3 }
  pill: { fontFamily: SF Pro Rounded, fontSize: 13.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  callout: 10px
  map-control: 14px
  tile: 22px
  post: 24px
  card: 28px
  sheet: 30px
  chip: 9999px
  ask: 9999px
  fab: 9999px
spacing:
  margin: 20px
  card-gap: 14px
  chip-gap: 8px
  chip-height: 36px
  control: 44px
  ask-height: 52px
  fab: 52px
---

# Design System: Lichen Compass (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The showcase product is **Alleyway**, a fictional neighbourhood guide set in Lisbon.

## 1. Visual Theme & Atmosphere

Lichen Compass looks like a city seen through morning haze. The base layer is always a **washed street map**: grey-green ground (`#E6EBE6`), near-white roads, one mint park, one powder-blue river. Nothing on it is saturated except the small **amber place pins**. Over that map rises a **drawer** in pale lichen (`#F3F5F1`) with 30pt top corners and a short grey grabber; all browsing happens inside the drawer, and the map keeps peeking above it.

Colour is rationed in three steps. **Deep pine** (`#0F4A3F`) is the voice — titles, selected tab, icons. **Jade** (`#17B892`) is the one thing you press: a single circular button bottom-right, plus the 2.5pt tab underline and the peak bar in a chart. **Citron** (`#DAD82E`) marks the one selected chip per screen. Everything else is soft grey capsules and white.

**Key Characteristics:**
- Pale map behind everything; amber `#D98A1C` round pins with white glyphs and amber labels
- Lichen drawer `#F3F5F1`, 30pt top radius, upward shadow `black 10% / r18 / y−4`, 38×4.5pt grabber
- Capsule chips 36pt tall in well grey `#E5E9E4`; exactly one citron chip per row
- Picture cards, 28pt continuous radius, black 0→52% fade, white 17pt prompt bottom-left
- Floating ask capsule (white, 52pt) + jade 52pt circular action, always as a pair
- Rounded geometric type for anything named or tappable; plain SF for sentences

## 2. Color Palette & Roles

### Ink
- **Pine** `#0F4A3F`: screen titles, selected tab, callout headings, glyphs in circular controls, stat numerals.
- **Ink** `#1B2422`: card titles, location name, wide-card prompts.
- **Secondary** `#66706C`: metadata, unselected tab, authors, units.
- **Tertiary** `#9AA39F`: placeholder text, inactive axis labels, counts of sources.

### Surfaces
- **Sheet** `#F3F5F1` — the drawer and any full-screen canvas.
- **Surface** `#FFFFFF` — floating controls, ask capsule, summary cards, callouts (map controls at 94–95% opacity).
- **Well** `#E5E9E4` — unselected chips, grouped wide cards, progress tracks, glyph discs.

### Accents
- **Jade** `#17B892`: the circular action, tab underline, route line, peak bar, progress fills. **Jade soft** `#CDE6DC` for non-peak bars.
- **Citron** `#DAD82E` with **citron ink** `#33360A`: the selected chip, one highlighted stat tile, the category tag on a place.
- **Slate** `#3E4B48`: small pills with white text (step, value, "Route", photo count).
- **Amber pin** `#D98A1C` (label `#B86F0E`) and **locate blue** `#2F7BE0` exist only on the map.

Contrast: Pine on Sheet 9.6:1; Ink on Sheet 14.5:1; Secondary on Sheet 4.8:1; Citron ink on Citron 9.1:1; white on Slate 9.0:1. White on Jade is glyph-only (never text).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Display | SF Pro Rounded | 29pt | 600 | Screen headline in pine |
| Title | SF Pro Rounded | 27pt | 600 | Place name, one line, scales to 80% |
| Prompt | SF Pro Rounded | 17pt | 500 | White first-person line on picture cards |
| Card title | SF Pro Rounded | 15.5pt | 500 | Community note titles, 2 lines |
| Body | SF Pro | 15pt | 400 | Summaries, line spacing +3 |
| Meta | SF Pro | 13–14.5pt | 400 | Authors, counts, sublines |
| Pill | SF Pro Rounded | 13.5pt | 600 | Slate pills, category tag |

Principles: rounded for names and controls, plain for sentences. Sentence case everywhere; no all-caps, no tracking tricks. Prompts are written as something a person would say, never as a category name. Counts use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Drawer**: uneven rounded rectangle, 30pt top corners, sheet fill, bleeds past the home indicator. Order inside: grabber (8pt from top) → tabs (20pt) → chips (18pt) → content (14–16pt).
- **Top chrome**: 44pt white circle (menu or back) on the left, a 44pt white location capsule on the right — pin glyph in pine, name in ink, tiny blue arrow. Shadow `black 8% / r8 / y2`.
- **Picture card**: full illustration, 28pt radius, 156pt tall in a two-column row with a 14pt gutter. No border, no shadow.
- **Note card** (community): picture with 24pt radius and a white place capsule top-left; title, then a 22pt initial avatar, author, bookmark count. Two staggered columns.
- **Ask capsule + action**: white 52pt capsule (`+`, placeholder, 34pt ringed mic) with shadow `black 10% / r14 / y4`; 10pt to its right a 52pt jade circle with a white 21pt glyph and a jade-tinted shadow. A 130pt sheet-coloured fade sits behind the pair.
- **Callout**: white, 10pt radius, 16×8pt tail, shadow `black 12% / r10 / y3`; pine 15.5pt heading, one meta line, slate pill on the right.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; two-column gutter 14pt; chip gap 8pt; stacked cards 12–14pt apart.
- The drawer starts ~348pt down on the home screen, ~130pt on list screens, ~285pt over a place picture; chip rows scroll horizontally and may run off the right edge (never the left); drawer content is clipped to the drawer and must not widen or lift the screen.
- The ask pair floats 4pt above the home-indicator inset and is allowed to overlap the last card; keep ≥110pt of non-essential content beneath it.

## 6. Data, Media & Interactive States

- **Illustrations**: flat Canvas scenes in dusty tones — layered ridges, a top-down coffee, blue tile repeat, a lit night street, terracotta rooftops over a river, a parasol shore. No outlines, no gradients inside shapes except skies.
- **Stat tiles**: three equal 82pt tiles, 22pt radius; white by default, one tile in citron for the headline figure.
- **Bars**: 26pt-wide columns, 10pt radius, jade-soft fill; the peak day is jade and carries a slate value pill with a tail. Day initials below, pine for the peak, tertiary otherwise. No axes or gridlines.
- **Selected**: citron fill (chips) or pine label + jade underline (tabs). **Pressed**: scale 0.97, no colour change. **Saved**: bookmark glyph turns jade.

## 7. Do's & Don'ts

**Do**
- Keep a slice of map (or a picture) visible above the drawer on every screen.
- Use one citron element and one jade action per screen; let pine and greys do the rest.
- Write card prompts in the first person, two short lines, white on the fade.
- Pair the ask capsule with the jade circle; never show one without the other.

**Don't**
- Don't saturate the map — no dark roads, no traffic colours, no heavy labels.
- Don't use citron or jade for body text, borders or large backgrounds.
- Don't add borders or drop shadows to picture cards; only floating chrome casts a shadow.
- Don't use a tab bar, a large navigation title, or system `List` grouping; the drawer is the navigation.
