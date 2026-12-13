---
version: alpha
name: Larder Lens
description: "A friendly grocery-scanner iOS style: warm cream canvas scattered with a barely-there wallpaper of hand-drawn food doodles, heavy black geometric headlines centred like a poster, one saturated cobalt capsule for the single primary action, and mint-green scan brackets that frame flat navy-and-cream packaging illustrations. Verdicts are three calm traffic tones — green, amber, coral — always shown as a soft tinted disc with a ring."
colors:
  primary: "#1D4ED8"
  accent: "#3FBF7F"
  light:
    canvas: "#FBF6EA"
    surface: "#FFFFFF"
    well: "#F3ECDA"
    hairline: "#E6DECA"
    outline: "#6E6C78"
    ink: "#0E0E0C"
    text: "#33322E"
    secondary: "#6F6C63"
    tertiary: "#A7A294"
    cobalt: "#1D4ED8"
    cobalt-deep: "#1638A8"
    cobalt-soft: "#E2E9FB"
    green: "#3FBF7F"
    green-soft: "#DCF3E5"
    green-ink: "#1C7448"
    amber: "#E9A23B"
    amber-soft: "#FBEBCB"
    amber-ink: "#855608"
    coral: "#E2614B"
    coral-soft: "#FBE0DA"
    coral-ink: "#9A3222"
    pack-navy: "#1F3A5F"
    pack-gold: "#D9A441"
    pack-cream: "#F4EAD2"
    steel: "#D9DCD5"
typography:
  poster: { fontFamily: SF Pro, fontSize: 40px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -1.3px }
  title: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -1.0px }
  product: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.9px }
  figure: { fontFamily: SF Pro, fontSize: 64px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -2.5px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.4px }
  lead: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 500, lineHeight: 1.3 }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.2px }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 500, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 500, lineHeight: 1.3 }
  tag: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 600, lineHeight: 1.0 }
  code: { fontFamily: SF Mono, fontSize: 12px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  thumb: 18px
  tile: 22px
  card: 26px
  banner: 28px
  hero: 32px
  phone: 36px
  pill: 9999px
  badge: 9999px
spacing:
  margin: 20px
  cta-margin: 24px
  card-padding: 18px
  row-gap: 10px
  tile-gap: 12px
  section-gap: 26px
  pill-height: 56px
  chip-height: 38px
  tab-height: 68px
  doodle-cell: 104px
---

# Design System: Larder Lens (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Larder Lens looks like the inside of a nice paper grocery bag. The canvas is a warm cream (`#FBF6EA`) and, printed on it at roughly 5% ink, a loose wallpaper of **line doodles** — leaves, citrus slices, mushrooms, sprigs, beans — rotated and scattered so no two neighbours match.

On top sits a deliberately small cast. **Heavy black headlines** (SF Pro Bold, tight tracking) are centred on onboarding like a poster and left-aligned everywhere else. **One cobalt capsule** (`#1D4ED8`) carries the primary action; it is the only saturated blue object on a screen besides the scan banner. **Mint-green scan brackets** (`#3FBF7F`) — four rounded corner strokes — frame whatever is being looked at, and a green disc with a white check says the look succeeded. Products are drawn, not photographed: flat **navy-and-cream packaging** with gold pinstripes.

**Key Characteristics:**
- Cream canvas `#FBF6EA` with a 5–6% ink doodle wallpaper on a staggered 104 × 92pt grid
- Black SF Pro Bold headlines, −1.0 to −1.3 tracking; poster-centred on cover
- One cobalt capsule CTA, 56pt tall, full width, cobalt-tinted shadow
- Green corner brackets (3–4pt round-cap stroke) around the scanned object
- Floating white tab capsule with a raised cobalt scan button in the centre

## 2. Color Palette & Roles

### Ink & paper
- **Ink** `#0E0E0C`: headlines, row titles, selected filter chip fill, phone bezel stroke, doodles (at 5–6%).
- **Text** `#33322E`: lead paragraphs and verdict sentences.
- **Secondary** `#6F6C63`: brand lines, units, eyebrow dates. **Tertiary** `#A7A294`: timestamps, inactive tabs, chevrons, idle page dots.
- **Canvas** `#FBF6EA`: the only page background. **Well** `#F3ECDA`: thumbnail tiles, hero tile, bar tracks, segmented track.
- **Surface** `#FFFFFF`: cards, outline pills, tab capsule. **Hairline** `#E6DECA` at 1pt.

### Action
- **Cobalt** `#1D4ED8`: primary capsule, scan banner, tab scan button, today's bar, text links. **Cobalt Soft** `#E2E9FB`: icon discs, avatar; **Cobalt Deep** `#1638A8` for text on soft or white-on-cobalt chips.

### Verdict tones (solid / soft / ink)
- **Clean** `#3FBF7F` / `#DCF3E5` / `#1C7448` — score ≥ 75; also brackets and success.
- **Fair** `#E9A23B` / `#FBEBCB` / `#855608` — score 50–74, "watch" ingredients.
- **Flagged** `#E2614B` / `#FBE0DA` / `#9A3222` — score < 50.

Tones appear only as discs, dots, tag chips and the stacked mix bar. Text on a soft tint always uses that tone's ink.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Poster | SF Pro | 40pt | 700 | −1.3 | Cover headline, centred, 2 lines |
| Title | SF Pro | 34pt | 700 | −1.0 | Screen title under a date eyebrow |
| Figure | SF Pro | 64pt | 700 | −2.5 | Basket clarity score, monospaced digits |
| Section | SF Pro | 20pt | 700 | −0.4 | Group heads; trailing cobalt link 14/600 |
| Row Title | SF Pro | 16.5pt | 700 | −0.2 | Product and ingredient rows |
| Pill | SF Pro | 17pt | 600 | 0 | Capsule button labels |
| Body | SF Pro | 14.5pt | 500 | 0 | Verdict sentences |
| Tag | SF Pro | 12pt | 600 | 0 | Tone chips |
| Code | SF Mono | 12pt | 600 | 0 | Barcode digits only |

Principles: bold or medium, almost never regular — the cream paper needs weight. Sentence case throughout; no all-caps. Every numeral that can change uses `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Cobalt capsule**: 56pt, full capsule, white 17/600 label, shadow `cobalt 28% / r14 / y8`. One per screen.
- **Outline capsule**: 56pt, white fill, 1.5pt `#6E6C78` stroke, ink label with optional leading glyph.
- **Scan brackets**: four corner strokes, 20–26pt arm, 6–9pt corner radius, round caps, green 3.5–4pt. White on the cobalt banner.
- **Score disc**: 40 / 46 / 76pt. Soft tint fill, ring 7.5% of diameter trimmed to score/100 starting at 12 o'clock, bold number at 36% of diameter.
- **Product row**: white card, 12pt padding; 66 × 70 well tile (18pt radius) holding a 50 × 60 pack illustration; title, brand line, one tag chip; score disc and timestamp right.
- **Packaging art**: drawn in Canvas inside a clip — colour bands, gold pinstripes, three abstract label bars, 20% white highlight on the left, 8–10% shadow on the right. No real brand text.
- **Tab capsule**: 68pt, white, hairline, shadow `warm brown 14% / r22 / y10`; four items plus a 58pt cobalt disc lifted 10pt. A 30pt canvas fade sits above it so scrolled cards dissolve instead of peeking around the capsule.
- **Filter chips**: 38pt capsules, 11pt side padding, 6pt gap, single line always (never wrap a label); the row scrolls horizontally if it outgrows the margin.
- **Detail hero**: 248pt well tile, 150 × 186 pack tilted −4°, a 216 × 144 bracket frame across the pack's middle; the "Matched" pill (top-left) and barcode pill (bottom-right) sit 12pt in and never touch the brackets.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (24pt for the cover CTA). Card padding 18–20pt; list cards use 6pt outer with 12pt row insets.
- Row gap 10pt, tile gap 12pt, section gap 26pt, head-to-content 12pt.
- Cover is a single vertical poster: wordmark → headline → lead → tilted phone (−7°) → CTA → page dots (three 6pt dots and one 22pt cobalt dash).
- Scroll content keeps 130pt bottom inset to clear the tab capsule or action bar; the tab capsule and the detail action bar both fade into canvas with a gradient rather than a hard edge, and the detail nutrition tiles sit fully above the action bar on first load.

## 6. Data, Media & Interactive States

- **Day bars**: 112pt well tracks, 12pt radius; filled portion cobalt at 24%, today solid cobalt with a cobalt value label; future days show only the track.
- **Mix bar**: 14pt capsule segments with 4pt gaps — green, amber, coral, widths proportional to counts; legend below with 8pt dots.
- **Ingredient rows**: 36pt soft disc with a check (fine) or eye (watch), verdict word in tone ink, tertiary chevron.
- **Selected**: ink-filled capsule with white label (filters, segmented). **Pressed**: scale 0.97, no colour change.

## 7. Do's & Don'ts

**Do**
- Keep the doodle wallpaper faint enough that it disappears when you read; 5–6% ink is the ceiling.
- Give each screen exactly one cobalt capsule and let everything else be ink, white or tone.
- Frame the subject with green brackets whenever a product is the hero.

**Don't**
- Don't use pure white or grey as a page background, or drop the doodles on one screen.
- Don't use photographs or real brand marks on packaging; keep it flat navy, cream and gold.
- Don't use coral for buttons, deltas or decoration — it means "flagged" only.
