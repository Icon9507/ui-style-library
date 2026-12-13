---
version: alpha
name: Salmon Dispatch
description: "A calm, confident news-brief iOS style: one full-bleed salmon-coral flood for the moments that matter, a warm oat canvas for everything else, heavy geometric sans headlines that end in a black full stop with exactly one word tinted coral, and a stack of 58pt capsule buttons — solid black, solid white, ink outline. No hairlines, no shadows on cards, no gradients; colour blocks and type weight do all the work."
colors:
  primary: "#111111"
  accent: "#F2827F"
  light:
    canvas: "#F2F0EB"
    surface: "#FFFFFF"
    flood: "#F2827F"
    flood-deep: "#D9605D"
    flood-soft: "#FBDDD9"
    well: "#E8E5DE"
    hairline: "#DAD6CD"
    ink: "#111111"
    text: "#2A2926"
    secondary: "#6B6862"
    tertiary: "#A6A29B"
    on-flood: "#FFFFFF"
  dark:
    canvas: "#151413"
    surface: "#211F1D"
    flood: "#F2827F"
    flood-deep: "#F7A29F"
    flood-soft: "#4A2826"
    well: "#2C2A27"
    hairline: "#3A3733"
    ink: "#F5F3EE"
    text: "#E3E0D9"
    secondary: "#9E9A93"
    tertiary: "#6D6A64"
    on-flood: "#FFFFFF"
typography:
  poster: { fontFamily: Avenir Next, fontSize: 50px, fontWeight: 900, lineHeight: 0.98, letterSpacing: -0.6px }
  headline: { fontFamily: Avenir Next, fontSize: 31px, fontWeight: 700, lineHeight: 1.14, letterSpacing: -0.5px }
  card-poster: { fontFamily: Avenir Next, fontSize: 29px, fontWeight: 900, lineHeight: 1.05, letterSpacing: -0.3px }
  figure: { fontFamily: Avenir Next, fontSize: 66px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -2px }
  section: { fontFamily: Avenir Next, fontSize: 17px, fontWeight: 700, lineHeight: 1.2 }
  pill: { fontFamily: Avenir Next, fontSize: 16.5px, fontWeight: 700, lineHeight: 1.0 }
  row-title: { fontFamily: Avenir Next, fontSize: 15.5px, fontWeight: 600, lineHeight: 1.3 }
  body: { fontFamily: Avenir Next, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.5 }
  meta: { fontFamily: Avenir Next, fontSize: 13px, fontWeight: 600, lineHeight: 1.3 }
  eyebrow: { fontFamily: Avenir Next, fontSize: 10.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.9px }
rounded:
  tag: 9999px
  pill: 9999px
  tab-capsule: 9999px
  row: 24px
  card: 28px
  flood-card: 30px
spacing:
  margin: 24px
  cover-margin: 26px
  card-padding: 20px
  flood-padding: 22px
  row-gap: 10px
  card-gap: 12px
  section-gap: 22px
  pill-height: 58px
  pill-gap: 10px
  tab-height: 62px
---

# Design System: Salmon Dispatch (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The sample product is **Plainly**, a fictional three-times-a-week news brief.

## 1. Visual Theme & Atmosphere

Salmon Dispatch is a morning paper folded down to one colour. The cover is a **full-bleed salmon-coral flood** (`#F2827F`) with nothing on it but a thin white ring mark, a soft "Welcome to" line and a three-line all-caps poster headline set in a heavy geometric sans. One white capsule sits at the bottom with its label in coral. It is loud in colour and quiet in everything else.

Past the cover the temperature drops. The canvas turns to a **warm oat off-white** (`#F2F0EB`) and coral retreats to a strict set of roles: one tinted word in each headline, one flood card per screen, one highlighted bar in a chart. Headlines are sentence-case, bold, black, and always finish with a **black full stop** — a small, stubborn piece of punctuation that gives the voice its plain-spoken confidence.

**Key Characteristics:**
- Salmon-coral flood `#F2827F` used full-bleed on the cover and as one hero card per inner screen
- Warm oat canvas `#F2F0EB`; borderless white `#FFFFFF` cards, radius 24–30pt, no shadow
- Heavy geometric sans (Avenir Next Bold/Heavy) for everything; no serif, no SF Pro text
- Headline formula: black sentence + one coral word + black full stop
- All-caps Heavy "poster" type only on coral floods, always white
- Capsule ladder: solid black / solid white / 1.5pt ink outline, each 58pt tall
- White ring mark: 1.5–3pt circle outline holding three shortening lines and a dot

## 2. Color Palette & Roles

### Flood & accent
- **Flood** `#F2827F`: cover background, hero issue card, streak card, illustration plate, the one tinted headline word, the "current" bar, story index numerals.
- **Flood Deep** `#D9605D`: coral text on white or on soft coral (button label on the white cover pill, tag labels, "Why it matters" eyebrow). Use this whenever coral is text below 20pt.
- **Flood Soft** `#FBDDD9`: tag capsule background on oat or white.

### Ink
- **Ink** `#111111`: headlines, full stops, primary pill fill, outline strokes, chart bars, selected tab.
- **Text** `#2A2926`: body copy in article sections.
- **Secondary** `#6B6862`: captions, units, eyebrow topics.
- **Tertiary** `#A6A29B`: timestamps, counts, inactive tab glyphs, axis labels.

### Surfaces
- **Canvas** `#F2F0EB`: every non-cover background; also the inset circle behind row arrows and chart tracks.
- **Surface** `#FFFFFF`: story rows, stat cards, tab capsule, avatar.

### Discipline
- White is the only colour allowed on a flood; one flood surface per inner screen.
- No green/red semantics: current is coral, past is ink, missing is an outline.

Contrast: Ink on Canvas 16.6:1; Secondary on Canvas 4.9:1; white on Flood 2.6:1, so white-on-coral copy is bold and ≥ 13pt.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Poster | Avenir Next Heavy | 50pt | 900 | −0.6 | Cover headline, all caps, white, 3 lines |
| Figure | Avenir Next Heavy | 66pt | 900 | −2.0 | Streak numeral on flood |
| Headline | Avenir Next Bold | 30–31pt | 700 | −0.5 | Screen statement with coral word + full stop |
| Section | Avenir Next Bold | 17pt | 700 | 0 | "In this issue", "What happened" |
| Pill | Avenir Next Bold | 16.5pt | 700 | 0 | Capsule labels |
| Row Title | Avenir Next DemiBold | 15.5pt | 600 | 0 | Story titles, 2 lines max |
| Body | Avenir Next Regular | 15.5pt | 400 | 0 | Article copy, +4.5pt line spacing |
| Eyebrow | Avenir Next Bold | 10.5pt | 700 | +0.9 | Topic tags, card labels, all caps |

Principles: weight carries hierarchy, not colour. All caps is reserved for poster type on coral and for 10.5pt eyebrows. Every headline is a full sentence and ends in a full stop. Tint exactly one word, and make it the noun the screen is about ("brief", "streak", "strike").

## 4. Component & Surface Craft

- **Ring mark**: circle outline, stroke ≈ 4.7% of diameter; inside, three round-capped lines shortening downward (42%, 30%, 20% of width) and a dot closing the last line. White at 66pt on the cover, ink at 34pt in the top bar.
- **Capsule ladder**: 58pt tall, full width, 10pt apart. Solid black + white label (primary); solid white + coral-deep label (on flood); 1.5pt ink outline + ink label (secondary). Optional 16pt semibold SF Symbol 10pt left of the label.
- **Flood card**: coral, 30pt continuous radius, 22pt padding, concentric arcs clipped inside. Top row: translucent white tag (white 22%) ··· clock + read time. Then card-poster title, then a 44pt white pill and a 44pt white-outline pill.
- **Story row**: white, 24pt radius, 18×15pt padding. Coral Heavy two-digit index (26pt column) · eyebrow topic + dot + minutes · DemiBold title · 32pt oat circle with `arrow.up.right`.
- **Tab capsule**: floating white capsule, 24pt side margins, 7pt inner padding, shadow `black 7% / r22 / y10` (the only shadow in the system). Selected item expands into a black capsule with icon + label; others are tertiary icons at 58pt width. Behind it (and behind the story dock) sits a short canvas scrim — transparent to solid oat over ~20pt — so scrolled content dissolves before the capsule instead of peeking out beneath it.

## 5. Layout, Spacing & Rhythm

- Screen margin 24pt (26pt on the cover). Cards are full content width.
- Cover: mark 56pt below the safe area, greeting +26pt, poster +6pt, chips +22pt; page dots and the pill are pinned to the bottom with 22pt between them.
- Inner screens: top bar → headline (+18pt) → flood card (+20pt) → section head (+26pt) → rows at 10pt gaps or cards at 12pt gaps.
- Story: tag row +18pt → headline +12pt → 122pt plate +20pt → section +18pt → fact card +16pt (20×18pt padding), sized so the fact card clears the bottom dock on first view.

## 6. Data, Media & Interactive States

- **Streak grid**: 20pt dots, 7pt gaps, Mon/Wed/Fri columns × 4 weeks on the flood. Read = white dot with coral-deep check; missed = white 60% outline; upcoming = dashed white outline.
- **Bars**: 18pt-wide capsules, max 78pt tall, ink; the current week is coral with a coral-deep value label. Value above, week label below, no gridlines or axes.
- **Pressed**: capsules scale to 0.97; rows dim to 92% opacity. **Selected**: black capsule fill, never a coral tint.

## 7. Do's & Don'ts

**Do**
- End every headline with a black full stop and tint exactly one word coral.
- Keep cards borderless and flat; let oat vs. white do the separating.
- Keep one flood surface per inner screen.

**Don't**
- Don't put black or grey text on the coral flood — white only.
- Don't add decorative gradients, glows, blur or card shadows (the canvas scrim under the floating bars is the one functional fade).
- Don't mix in a serif or SF Pro text; the geometric sans is the whole voice.
- Don't use system `List`/`Form`, a large-title nav bar or a standard tab bar.
