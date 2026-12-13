---
version: alpha
name: Coral Cadence
description: "A humane fitness-pacing iOS style: warm alabaster canvas, crisp white 20pt cards on a whisper shadow, big friendly bold titles, one warm coral for effort and action, one sage-mint for the healthy zone, and a soft periwinkle reserved for the dashed 'log something' card. Data is drawn as a smooth ribbon — the optimal band — with a single coral dot for where you are today."
colors:
  primary: "#FF5A36"
  zone: "#34C789"
  log: "#6E7BEA"
  light:
    canvas: "#F7F5F2"
    card: "#FFFFFF"
    well: "#EFEDEA"
    hairline: "#E8E4DE"
    coral-tint: "#FFE9E2"
    zone-tint: "#E2F6EC"
    ink: "#141414"
    text: "#2B2A28"
    secondary: "#77736D"
    tertiary: "#ABA69F"
    tab-rest: "#C9C6C1"
  dark:
    canvas: "#141312"
    card: "#1F1E1C"
    well: "#2A2826"
    hairline: "#33312E"
    coral-tint: "#3A231C"
    zone-tint: "#16301F"
    ink: "#F6F3EE"
    text: "#E2DED8"
    secondary: "#9E9991"
    tertiary: "#6C6862"
    tab-rest: "#4A4743"
  zones:
    z1: "#BFE9D3"
    z2: "#34C789"
    z3: "#FFC56B"
    z4: "#FF8A5B"
    z5: "#FF5A36"
typography:
  large-title: { fontFamily: SF Pro Rounded, fontSize: 34px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.4px }
  hero-figure: { fontFamily: SF Pro Rounded, fontSize: 44px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1px }
  headline: { fontFamily: SF Pro Rounded, fontSize: 24px, fontWeight: 700, lineHeight: 1.15 }
  section-head: { fontFamily: SF Pro Rounded, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.35 }
  button: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  metric: { fontFamily: SF Pro Rounded, fontSize: 22px, fontWeight: 700, lineHeight: 1.1 }
  meta: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.3 }
  caption: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.25 }
  tab-label: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.1 }
  badge: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.4px }
rounded:
  bar: 4px
  chip: 10px
  icon-button: 16px
  card: 20px
  hero-card: 24px
  full: 9999px
spacing:
  page-margin: 20px
  card-padding: 18px
  card-gap: 14px
  section-gap: 28px
  icon-button: 44px
  cta-height: 54px
  tab-bar-height: 64px
---

# Design System: Coral Cadence (iOS)

All dimensions are iOS points (1px = 1pt in the front matter). Reference device: iPhone 17 Pro, 402pt wide. The example product is **Pacer**, a humane running / cycling / recovery companion — but everything below is the style, transferable to any wellbeing, habit or health product.

## 1. Visual Theme & Atmosphere

Coral Cadence feels like a kind coach: warm, plain-spoken, generous with space, never shouting. The page is a warm alabaster (`#F7F5F2`) — not stark white, not grey — and content sits on it in crisp **pure-white cards** with a 20pt continuous radius and a shadow so soft you notice it only as a lift. Titles are big, bold and friendly (SF Pro Rounded 700); body copy is plain SF Pro at a comfortable 17pt.

Colour is spent like a budget. **Coral** (`#FF5A36`) means *effort and action*: the one primary capsule button, the "you are here" dot on the activity ribbon, duration pills, the current bar. **Sage-mint** (`#34C789`) means *the healthy zone*: the optimal band on every chart, the readiness ring, "in your sweet spot" status. A soft **periwinkle** (`#6E7BEA`) appears in exactly one place — the dashed "Anything to add?" log card — so the user always knows where to add their own input. Everything else is warm ink and warm greys.

The signature graphic is the **Activity Path ribbon**: a smooth, wide, translucent sage band that drifts across a white card showing the range of effort that is right for you, with a thin ink line for what you actually did and a coral dot with a white ring marking today. It replaces gauges, scores and streak flames — progress is a place you walk, not a number you chase.

The chrome is light iOS: a large left-aligned title, then on the right a row of **grey squircle icon buttons** (44pt, `#EFEDEA`, 16pt radius) ending in a **peach avatar disc** (coral-tint fill, coral person glyph). At the bottom, a four-tab bar with *filled* glyphs: active tab in ink with a semibold label, resting tabs in a pale warm grey.

**Key Characteristics:**
- Warm alabaster canvas `#F7F5F2`; white cards with 20pt continuous radius and a whisper shadow (black 5%, y 4, blur 16)
- Large Title 34pt SF Pro Rounded Bold, left-aligned, sharing the row with grey squircle icon buttons and a peach avatar disc
- One coral capsule CTA per screen (54pt tall, full width, white 17pt semibold label)
- Sage-mint optimal band as the backbone of every chart; coral dot = today/you
- The dashed log card: 1.5pt dashed `#D5D1CB` border, 20pt radius, periwinkle title, grey subtitle, chevron
- Black capsule "NEW" badges (11pt bold white, letter-spaced) — the only all-caps text
- Filled-glyph tab bar, ink active / `#C9C6C1` resting, 11pt semibold labels
- No illustrations of characters, no mascots, no confetti; visuals are SF Symbols and drawn data

## 2. Color Palette & Roles

### Accents
- **Coral** (`#FF5A36`, same in dark): primary action fill, today's dot, duration pills (as text on Coral Tint), the current bar, Zone 5.
- **Sage Zone** (`#34C789`): the optimal band (at 22–28% opacity for fills, 100% for its edge stroke), readiness ring, "in range" status text, Zone 2.
- **Periwinkle Log** (`#6E7BEA`): only the title of the dashed log card and its tiny dotted glyph.

### Surfaces (Light / Dark)
- **Canvas** `#F7F5F2` / `#141312` — every screen background.
- **Card** `#FFFFFF` / `#1F1E1C` — all content containers.
- **Well** `#EFEDEA` / `#2A2826` — icon buttons, segmented-control track, inactive chips, progress tracks.
- **Hairline** `#E8E4DE` / `#33312E` — table rows inside cards, chart gridlines.
- **Coral Tint** `#FFE9E2` / `#3A231C` — avatar disc, duration pills, selected chip.
- **Zone Tint** `#E2F6EC` / `#16301F` — the advice/encouragement card (the source's mint info card).

### Text
- **Ink** `#141414` / `#F6F3EE` — titles, figures, card titles.
- **Text** `#2B2A28` / `#E2DED8` — body, row labels.
- **Secondary** `#77736D` / `#9E9991` — subtitles, units, metadata.
- **Tertiary** `#ABA69F` / `#6C6862` — chart axes, timestamps, footnotes.

### Heart-rate Zones (warm ramp, cool-to-hot)
| Zone | Name | Colour |
|------|------|--------|
| Z1 | Easy | `#BFE9D3` |
| Z2 | Steady | `#34C789` |
| Z3 | Tempo | `#FFC56B` |
| Z4 | Threshold | `#FF8A5B` |
| Z5 | Max | `#FF5A36` |

### Semantic
- Success / in range: Sage text + `checkmark.circle.fill`.
- Caution / overreaching: Coral text, never red.
- Destructive: system red only inside confirmation sheets.

## 3. Typography Rules

### Font Family
- **Display & numbers**: SF Pro Rounded (`.system(size:weight:design: .rounded)`) — titles, card titles, figures, buttons.
- **Reading text**: SF Pro default — body, meta, captions, tab labels.
- Tabular digits (`.monospacedDigit()`) on splits tables and any aligned column.

### Hierarchy
| Role | Size | Weight | Colour | Notes |
|------|------|--------|--------|-------|
| Large Title | 34 | 700 R | Ink | −0.4 tracking, top-left under the status bar |
| Hero Figure | 44 | 700 R | Ink | One per screen; unit at 17 Secondary |
| Headline | 24 | 700 R | Ink | Hero card statement ("In your sweet spot") |
| Section Head | 20 | 700 R | Ink | Above card groups; optional trailing "See all ›" in Coral 15 |
| Card Title | 17 | 600 R | Ink | |
| Body | 17 | 400 | Text | 1.35 line height |
| Metric | 22 | 700 R | Ink | Inside tiles, unit 13 Secondary |
| Button | 17 | 600 R | White on Coral | |
| Meta | 15 | 400 | Secondary | |
| Caption | 13 | 500 | Secondary/Tertiary | Chart labels, tile labels |
| Tab Label | 11 | 600 | Ink / Tab Rest | |
| Badge | 11 | 700 | White on Ink | Only all-caps text ("NEW") |

### Principles
- Friendly, not cute: rounded display, plain reading face.
- Title Case for screen titles and buttons ("Start Tempo Run"), sentence case for everything else.
- Make importance with size and weight, then colour; coral text only for links and pills.

## 4. Component Stylings

### Buttons
**Coral Capsule (primary)** — 54pt tall, full width inside its card or page margin, Coral fill, white 17pt semibold rounded label, optional leading SF Symbol. Pressed: scale 0.97 + opacity 0.9. One per screen.

**Squircle Icon Button** — 44×44, Well fill, 16pt continuous radius, 18pt semibold Ink glyph. Used in the title row (calendar, filter, plus).

**Avatar Disc** — 44pt circle, Coral Tint fill, `person.fill` 20pt Coral. Always the last item of the title row.

**Text Link** — Coral 15pt medium + `chevron.right` 12pt semibold.

### Cards
- **Content Card**: white, 20pt radius, 18pt padding, shadow black 5% y4 blur16. No border in light; 1pt Hairline border in dark (shadows vanish).
- **Hero Card**: same with 24pt radius and 20pt padding; holds the Activity Path ribbon.
- **Zone Advice Card**: Zone Tint fill, no shadow, centred SF Symbol (28pt Ink) above a 17pt semibold title and 15pt Text body — the calm "here is what to do" card.
- **Dashed Log Card**: transparent, 1.5pt dashed `#D5D1CB` (dash 6, gap 5), 20pt radius; left a 3-dot glyph in Periwinkle, title Periwinkle 17pt semibold, subtitle Secondary 15pt, trailing chevron Tertiary.

### Pills & Badges
- **Duration Pill**: Coral Tint capsule, Coral 13pt semibold text with `timer` glyph, 6×10 padding.
- **NEW Badge**: Ink capsule, white 11pt bold, tracking 0.4, 4×8 padding.
- **Filter Chip**: 34pt capsule; inactive Well + Text, active Ink + white.

### Data
- **Activity Path Ribbon**: a smooth Catmull-style curve band (sage 24% fill, 1.5pt sage edges top & bottom at 60%), actual-effort line 2.5pt Ink with round caps, today's dot 14pt Coral with 3pt white ring and a soft coral halo (Coral 20%, 28pt).
- **Zone Mini-bar**: 6pt-tall capsule split into five zone segments proportional to time.
- **Zone Bar Chart**: five vertical rounded bars (6pt corners) in zone colours, minutes above in Caption Ink, zone names below in Tertiary.
- **Mix Bar**: horizontal 10pt capsule, Well track, fill per activity (Coral run, Sage ride, `#FFC56B` walk, Periwinkle yoga).
- **Week Dots**: 7 circles 28pt; done = Sage fill + white check, rest day = Well, today = Coral ring.
- Gridlines Hairline 1pt dashed; axis labels Caption Tertiary.

### Lists inside cards
Rows 48pt, Text label left, Ink semibold value right (tabular), 1pt Hairline between rows inset 0 within the card padding; the fastest split's value is Coral.

### Navigation
- **Title row**: Large Title left, icon buttons + avatar right, 8pt gaps, sits 8pt below the status bar; no navigation bar background.
- **Pushed screen**: 44pt circular Card button with `chevron.left` (Ink, semibold 17) top-left, matching circular share button top-right; title as Headline below.
- **Tab bar**: 4 items (Today `heart.fill`, Sessions `figure.run`, Trends `chart.xyaxis.line`, Profile/Insights `square.grid.2x2.fill`), filled glyphs 24pt, labels 11pt semibold; canvas-coloured background with a top Hairline and an 8% fade.

## 5. Layout Principles
- Page margin 20pt; card gap 14pt; section gap 28pt.
- Cover rhythm: title row → greeting line (Meta) → hero ribbon card → today's session card with CTA → 2-up biometric tiles → dashed log card.
- Tiles in grids of 2 with 14pt gutters; never 3-up below 402pt width.
- Every scroll view ends with 100pt bottom inset so the tab bar never covers content.

### Border Radius Scale
4 bars · 10 chips/tiles' inner wells · 16 icon buttons · 20 cards · 24 hero card · capsule for buttons, pills, badges.

## 6. Depth & Elevation
- Level 0: canvas.
- Level 1: cards (black 5%, y 4, blur 16).
- Level 2: tab bar (top hairline only) and floating back buttons (black 8%, y 2, blur 8).
- Dark mode: no shadows; cards separate by tone and a 1pt Hairline.

### Motion
Spring (response 0.35, damping 0.85) for chip and tab changes; the ribbon draws left-to-right over 0.6s on first appear; pressed controls scale to 0.97.

## 7. Do's and Don'ts
### Do
- Show "where you are" against "where is good for you" — a band and a dot.
- Use encouraging, specific copy ("A gentle 30-min tempo keeps you in range").
- Keep coral for action and effort only; sage for healthy range only.
- Fill every screen with real data; the dashed log card is the only invitation to add more.

### Don't
- No mascots, illustrated characters, flames, trophies or streak-shaming.
- No full-bleed coloured headers or gradient backgrounds.
- No more than one coral capsule per screen.
- No purple-dark themes; periwinkle never fills a surface.
- No ALL CAPS besides the NEW badge.

## 8. Responsive Behavior
- 375–440pt widths: margins stay 20pt; hero figure drops to 38pt under 390pt.
- Dynamic Type: titles scale to AX1, cards grow vertically; tiles reflow to single column at AX3.
- Touch targets ≥ 44pt; pills sit inside larger tappable rows.
- Respect safe areas; the tab bar background extends under the home indicator.

## 9. Agent Prompt Guide
### Quick Color Reference
Canvas `#F7F5F2` · Card `#FFFFFF` · Well `#EFEDEA` · Ink `#141414` · Secondary `#77736D` · Coral `#FF5A36` · Coral Tint `#FFE9E2` · Sage `#34C789` · Zone Tint `#E2F6EC` · Periwinkle `#6E7BEA`

### Example Component Prompts
- "Hero card: white, 24pt radius, whisper shadow; Headline 'In your sweet spot' with sage check; below, a 160pt Activity Path ribbon — sage band, ink actual line, coral today dot with white ring; day letters in Tertiary caption."
- "Session card: white 20pt card, 44pt Coral Tint circle with figure.run in Coral, title 'Morning River Run', meta '5.4 km · 142 bpm avg', trailing coral duration pill '32 min', 6pt zone mini-bar below."
- "Title row: 'Trends' Large Title, squircle calendar button, peach avatar disc."

### Iteration Guide
1. Check canvas is warm alabaster and cards are pure white.
2. Count coral capsules — exactly one (or zero) per screen.
3. Every chart has a sage band or zone ramp; today/you is the coral dot.
4. Titles rounded bold; body plain SF Pro.
5. No illustrations; SF Symbols + drawn data only.
