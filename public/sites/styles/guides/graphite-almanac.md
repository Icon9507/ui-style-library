---
version: alpha
name: Graphite Almanac
description: "A dark, starlit study-prep style for iOS: near-black canvas flecked with faint stars, matte graphite slabs with doodles etched into them, a white-to-indigo glowing meter that always carries its percentage on the left, wide-tracked monospaced captions, and one indigo gradient pill per screen. Amber appears only as a tiny spark — the brand orbit, a streak flame, a bolt."
colors:
  primary: "#2F5BFF"
  accent: "#F6B414"
  dark:
    canvas: "#0A0C0C"
    panel: "#13161A"
    surface: "#171A1F"
    raised: "#20252C"
    track: "#1D2127"
    hairline: "#FFFFFF14"
    ink: "#FFFFFF"
    text: "#DDE2EA"
    secondary: "#98A1B0"
    tertiary: "#5F6775"
    indigo-start: "#2F5BFF"
    indigo-end: "#7480FF"
    periwinkle: "#A9B4FF"
    amber: "#F6B414"
    mint: "#46D9A0"
    graphite-hi: "#444B57"
    graphite-mid: "#2E333C"
    graphite-lo: "#1B1E24"
    etch: "#0D0F12"
typography:
  hero: { fontFamily: SF Pro, fontSize: 38px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.9px }
  figure: { fontFamily: SF Pro, fontSize: 76px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -3px }
  title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.7px }
  question: { fontFamily: SF Pro, fontSize: 23px, fontWeight: 700, lineHeight: 1.25, letterSpacing: -0.4px }
  row-title: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.4 }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  caption: { fontFamily: SF Mono, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.2, letterSpacing: 1.5px }
  wordmark: { fontFamily: SF Pro Rounded, fontSize: 22px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.4px }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  badge: 12px
  option: 20px
  tile: 22px
  card: 24px
  hero-card: 28px
  pill: 9999px
  meter: 9999px
  tab-capsule: 9999px
spacing:
  margin: 20px
  cover-margin: 24px
  card-padding: 20px
  tile-padding: 16px
  tile-gap: 12px
  section-gap: 28px
  pill-height: 56px
  meter-height: 8px
  tab-height: 68px
  arc-rise: 34px
---

# Design System: Graphite Almanac (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark-only style.

## 1. Visual Theme & Atmosphere

Graphite Almanac is a desk at 1 a.m. under a clear sky. The canvas is near-black with a breath of green (`#0A0C0C`), scattered with seventy faint stars. Nothing is glossy: surfaces are matte graphite slabs in three quiet tones (`#13161A` → `#171A1F` → `#20252C`), separated by a 0.5pt white-8% hairline instead of shadows.

The hero object is the **graphite book** — an open volume drawn in Canvas, pages shading from `#444B57` to `#1B1E24`, four darker page-stacks fanning beneath, and study doodles (trend chart, checklist, rising bars) *etched* in near-black 2.6pt strokes. It reads as carved slate, not an icon.

Light enters one way: the **glow meter** — a thin capsule filled white → periwinkle → indigo with a soft bloom, its bold percentage always on the left. It is the loading bar on the cover, readiness on the home card, mastery in stats and progress in a question. The same indigo makes the single gradient pill per screen. Amber (`#F6B414`) is only a spark.

**Key Characteristics:**
- Near-black `#0A0C0C` canvas with a deterministic faint starfield; no gradients on the background itself
- Matte graphite surfaces `#171A1F` with 0.5pt white-8% hairline, continuous corners 22–28pt, no drop shadows
- Glow meter: percent label + capsule track, fill white → `#A9B4FF` → `#2F5BFF`, bloom `indigo 55% / r6`
- One indigo gradient pill (`#2F5BFF` → `#7480FF`), 56pt tall, with bloom `indigo 38% / r18 / y8`
- Curved "horizon" panel on the cover: a `#13161A` sheet whose top edge arcs upward 34pt with a fading indigo rim line
- Amber only as a ≤14pt glyph: brand orbit mark, streak flame, bolt, bookmark, "focus next" tag

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#0A0C0C` — every screen background, under the starfield.
- **Panel** `#13161A` — cover horizon sheet, tab capsule, explanation card.
- **Surface** `#171A1F` — cards, tiles, option rows, circular chrome buttons.
- **Raised** `#20252C` — badges inside cards (countdown block, deck code square, option letter), selected segment, secondary pill.
- **Hairline** white 8% at 0.5pt — the only edge treatment; row separators start at the text edge.

### Text
- **Ink** `#FFFFFF`: headlines, figures, percentages, selected tab.
- **Text** `#DDE2EA`: body copy, explanation steps.
- **Secondary** `#98A1B0`: units, meta values, supporting sentences.
- **Tertiary** `#5F6775`: section captions, axis letters, unselected tabs.

### Light & accent
- **Indigo gradient** `#2F5BFF` → `#7480FF`: the primary pill, the tab spark button, today's bar. Never a text colour.
- **Periwinkle** `#A9B4FF`: eyebrow captions above titles, tool-tile glyphs, step numbers, topic chips (on indigo 14%).
- **Amber** `#F6B414`: brand mark and micro-glyphs only. Never a fill larger than 24pt, never a button.
- **Mint** `#46D9A0`: correct answer and positive deltas — ring, letter badge, 10% tint. No red anywhere; wrong or unchosen options simply dim to Secondary.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero | SF Pro | 38pt | 700 | −0.9 | Cover promise, two centred lines |
| Figure | SF Pro | 76pt | 700 | −3.0 | Readiness numeral; `%` at 30pt secondary |
| Title | SF Pro | 30pt | 700 | −0.7 | Screen titles, greeting |
| Question | SF Pro | 23pt | 700 | −0.4 | Practice question stem |
| Row title | SF Pro | 15.5pt | 600 | 0 | Deck rows, tile names, topics |
| Body | SF Pro | 14.5pt | 400 | 0 | Explanation steps, line spacing +3 |
| Pill | SF Pro | 17pt | 600 | 0 | Button labels |
| Caption | SF Mono | 9.5–11pt | 500 | +1.3–1.5 | Uppercase eyebrows, dates, units, tags |
| Wordmark | SF Pro Rounded | 20–23pt | 700 | −0.4 | Lower-case brand name beside the orbit mark |

Principles: two voices only. **Bold sans states**, **spaced mono annotates**. Every mono caption is uppercase and uses `·` as its separator. Changing numerals use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Glow meter**: `HStack(10)` of percent label + capsule. Heights: 10pt (hero), 8pt (cover, card), 5–6pt (rows). Fill minimum width = height so 0% still shows a bead. The label may be dropped only when a large numeral already states the value.
- **Indigo pill**: full capsule, 56pt (50pt inside a card), white 17pt semibold label, optional trailing `arrow.right` at 14pt bold, 0.5pt white-18% inner stroke, indigo bloom. One per screen.
- **Slab card**: Surface fill, hairline, 24pt radius (28pt for the hero card), 18–20pt padding.
- **Answer option**: 62pt row, 20pt radius; 32pt circular letter badge; formula in 16.5pt semibold, plain name in 12.5pt tertiary. Correct = mint 10% fill, 1pt mint-65% ring, mint badge with canvas-coloured letter, trailing check.
- **Explanation card**: Panel fill, 26pt radius, 0.8pt rim fading indigo 55% → white 6%; amber `sparkles` + mono heading, numbered steps, periwinkle topic chips.
- **Tab capsule**: floating, 20pt side margins, 68pt tall, Panel fill, white-10% hairline, shadow `black 50% / r24 / y10`; four glyph+label tabs around a 52pt indigo `sparkles` circle. Selected = Ink, others Tertiary; no pill highlight.
- **Horizon panel** (cover only): Panel sheet with a quadratic arc top (rise 34pt), 1pt rim stroke fading clear → indigo 70% → clear.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (24pt on the cover); card padding 20pt; tile gap 12pt; section gap 28pt; caption-to-content gap 12pt.
- Cover is a strict vertical poem: wordmark row → hero → meter (236pt wide, centred) → mono status line → book → horizon panel with counter, pill and login line. The book overlaps the horizon by ~40pt so it appears to rest behind it.
- Scroll content keeps a 120pt bottom inset so nothing sits under the tab capsule or action dock; both the tab capsule and the detail dock sit on a canvas scrim (clear → canvas, opaque by the top edge of the controls, extending through the home-indicator area) so scrolled content fades out instead of showing through or beside them — never a hard bar.
- Segment labels (`Week / Month / Term`) and tab labels are single-line and never truncate; the segmented capsule sizes to its content.
- Greetings follow the clock (morning at 09:41).

## 6. Data, Media & Interactive States

- **Bars** (weekly focus time): 26pt wide, 9pt radius, max 112pt tall. Past days graphite gradient, future days the same at 45%, today indigo gradient with bloom and a bold value label above. Weekday letters in mono; today's letter in Ink.
- **Deltas**: mint text on mint-12% capsule with `arrow.up.right`; captions like `+6% THIS WEEK` in mint mono. Declines are stated in Secondary — never red.
- **Illustration**: Canvas only; mirrored quad-curve pages, stacks offset 5pt out / 4.5pt down, indigo radial glow (22%) beneath.
- **Loading**: the glow meter itself — never a spinner.


## 7. Do's & Don'ts

**Do**
- Put a percentage beside the meter whenever no larger numeral already states it.
- Keep exactly one indigo gradient pill per screen; everything else is graphite.
- Write every label, date and unit as an uppercase spaced mono caption.
- Draw illustration as etched graphite — dark strokes on a lighter slab.

**Don't**
- Don't use amber for fills, buttons or text blocks; it is a spark under 24pt.
- Don't introduce red, or any second saturated hue beyond indigo, amber and mint.
- Don't use system `List`/`Form`, navigation bars or segmented controls with default styling.
- Don't centre text outside the cover.
