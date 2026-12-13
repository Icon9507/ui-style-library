---
version: alpha
name: Apricot Orb
description: "A warm companion style for conversational iOS apps: a cream page that washes down into a peach-to-tangerine horizon, one glossy apricot orb as the companion's only presence, rounded bold sans headlines with a single tangerine accent phrase, a quiet transcript marked by tiny coloured speaker dots, white rounded inline cards, and a pill input that sits in the warmest part of the wash."
colors:
  primary: "#F26B1D"
  orb-pink: "#FF6FB0"
  orb-coral: "#FF5A4E"
  orb-amber: "#FFC21A"
  speaker-you: "#3D5BFF"
  speaker-companion: "#FF6A4D"
  light:
    cream: "#FBF6EF"
    wash-peach: "#FFD9B8"
    wash-tangerine: "#FF9A5A"
    card: "#FFFFFF"
    card-warm: "#F8F2EA"
    hairline: "#EDE3D7"
    ink: "#2F2B28"
    text: "#3E3935"
    secondary: "#7D756D"
    tertiary: "#ADA49A"
  dark:
    cream: "#1D1916"
    wash-peach: "#3A2618"
    wash-tangerine: "#7A3A14"
    card: "#2A2420"
    card-warm: "#241F1B"
    hairline: "#3A322C"
    ink: "#F6EEE5"
    text: "#E2D8CD"
    secondary: "#A99D90"
    tertiary: "#766B60"
typography:
  hero-display: { fontFamily: SF Pro Rounded, fontSize: 40px, fontWeight: 700, lineHeight: 1.08, letterSpacing: -0.8px }
  page-title: { fontFamily: SF Pro Rounded, fontSize: 32px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.5px }
  streak-figure: { fontFamily: SF Pro Rounded, fontSize: 64px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  section-head: { fontFamily: SF Pro Rounded, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  transcript: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 400, lineHeight: 1.45 }
  card-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.25 }
  speaker: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.2 }
  subtitle: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.4 }
  pill: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 500, lineHeight: 1.2 }
  meta: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.3 }
  note: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.45 }
  caption: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.2 }
rounded:
  thumb: 10px
  card: 18px
  panel: 24px
  chip: 9999px
  pill: 9999px
  orb: 9999px
spacing:
  margin: 24px
  speaker-gap: 8px
  turn-gap: 28px
  card-padding: 12px
  section-gap: 32px
  pill-height: 52px
---

# Design System: Apricot Orb (iOS)

All dimensions are iOS points (written as `px` above; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the canonical expression.

## 1. Visual Theme & Atmosphere

Apricot Orb is a warm evening sky in an app. The top of every screen is soft cream (`#FBF6EF`); toward the bottom the page dissolves into a **horizon wash** — peach (`#FFD9B8`) deepening into tangerine (`#FF9A5A`) — drawn as two or three overlapping soft bands with gently tilted top edges, like distant hills at dusk. The wash is the floor the conversation stands on: the input pill, the primary "Talk" pill and the bottom navigation always sit inside its warmest part.

The companion has no mascot and no face. Its whole identity is the **orb**: a glossy sphere built from a pink → coral → amber gradient (`#FF6FB0` → `#FF5A4E` → `#FFC21A`), lit from the upper left with a soft white specular highlight and a faint warm glow halo on the page around it. It appears large on the welcome screen (≈ 180pt), medium at the top of a conversation (≈ 72pt) and small as a byline mark (≈ 28pt). Nothing else in the UI uses that three-stop gradient.

Type is friendly but grown-up: **rounded bold display headlines** in warm charcoal, where exactly one phrase per headline turns **tangerine** (`#F26B1D`) — "Hi, I'm *Kindling*". Body text is plain SF Pro at 18pt, generous leading, no bubbles: the transcript reads like a printed dialogue, with each turn introduced by a tiny glowing speaker dot (cobalt for You, coral for the companion) and a semibold name.

Content the companion offers — a practice, a recording, a summary — arrives as **white rounded inline cards** with a small warm-gradient thumbnail on the left, a semibold title, a meta line with a tiny glyph, and a single play/chevron glyph at the trailing edge. Cards float with a very soft warm shadow and nothing else.

**Key Characteristics:**
- Cream top, peach-to-tangerine horizon wash at the bottom of every screen; bands have tilted, soft edges
- One glossy three-stop orb as the companion presence — no face, no mascot, no avatar photo
- Rounded 700 headlines in Ink with exactly one tangerine accent phrase
- Bubble-less transcript: 7pt glowing speaker dots + 15pt semibold names + 18pt regular text
- White 18pt-radius inline cards with warm gradient thumbnails and a soft warm shadow
- Capsule pills everywhere for actions, prompts, chips and input; the primary is solid tangerine
- Tangerine is reserved for: the headline accent phrase, the one primary pill, the streak numeral, and the selected tab

## 2. Color Palette & Roles

### Accent
- **Tangerine** (`#F26B1D`): the accent phrase in headlines, the single solid primary pill (white label), the key numeral (streak), the selected tab glyph. Never body text, never a card background, never more than one solid tangerine control per screen.

### Companion Orb (identity, not UI)
- Pink `#FF6FB0`, Coral `#FF5A4E`, Amber `#FFC21A`: always together, as a sphere — linear from upper-left pink to lower-right amber with coral in the middle, plus a radial white highlight (35% → 0%) at the upper-left third and a 12% coral halo blurred around it.

### Canvas
- **Cream** (`#FBF6EF`): page top and default background.
- **Wash Peach** (`#FFD9B8`) and **Wash Tangerine** (`#FF9A5A`): the horizon bands. Back band peach at 70–90% opacity, front band blends peach → tangerine. The wash occupies the bottom 22–35% of the screen; on data screens it shrinks to a 160pt glow behind the tab bar.
- **Card** (`#FFFFFF`): inline content cards, input pill fill (at 80% on the wash), white glass circular buttons.
- **Card Warm** (`#F8F2EA`): secondary panels and quiet chip fills on cream.
- **Hairline** (`#EDE3D7`): 1pt card borders on cream, dividers, empty chart dots.

### Text
- **Ink** (`#2F2B28`): headlines, card titles, numerals.
- **Text** (`#3E3935`): transcript and body prose.
- **Secondary** (`#7D756D`): meta lines, subtitles, system notes.
- **Tertiary** (`#ADA49A`): placeholders, axis labels, timestamps.

### Speaker Dots
- **You** `#3D5BFF` and **Companion** `#FF6A4D`, 7pt circles with a 4pt same-colour blur glow at 45%. The only cool colour in the system is the You dot.

### Mood Scale (data)
Cool-to-warm: `#E9DFD3` (low) → `#FFD9B8` → `#FFB27A` → `#FF8A4C` → `#F26B1D` (bright). Mood is warmth, never red/green.

## 3. Typography & Hierarchy

- **Display**: SF Pro Rounded (`.system(design: .rounded)`), 700. **Body/UI**: SF Pro default design. **Numerals in data**: SF Pro Rounded 700 with `.monospacedDigit()` in columns. No serif, no mono.

| Role | Size | Weight | Colour | Notes |
|---|---|---|---|---|
| Hero Display | 40pt | 700 rounded | Ink + 1 Tangerine phrase | Centered on cover; tracking −0.8 |
| Page Title | 32pt | 700 rounded | Ink + optional Tangerine word | Left-aligned on data/detail screens |
| Streak Figure | 64pt | 700 rounded | Tangerine | One per screen |
| Section Head | 20pt | 700 rounded | Ink | Left-aligned |
| Transcript | 18pt | 400 | Text | Line spacing +6pt |
| Subtitle | 17pt | 400 | Secondary | One line under a headline |
| Card Title | 17pt | 600 | Ink | |
| Speaker Name | 15pt | 600 | Ink | 8pt after the dot |
| Pill Label | 15.5pt | 500 | Text (600 white on primary) | |
| System Note | 14.5pt | 400 | Secondary | Centered, max 2 lines |
| Meta | 14pt | 400 | Secondary | With 12pt glyph |
| Caption / Axis | 12.5pt | 500 | Tertiary | Sentence case |

Principles: sentence case everywhere; the accent phrase is colour only (same size/weight); never more than one tangerine phrase per headline; no all-caps eyebrows.

## 4. Component & Surface Craft

- **Orb**: see palette. Sizes 180 / 72 / 28pt. Optional slow-breathing scale 1.0–1.03.
- **Glass circle buttons**: 40pt circles, white at 70% over the wash/cream, glyph 15pt semibold Ink (`ellipsis`, `xmark`, `chevron.left`). No borders.
- **Primary pill**: 54pt tall capsule, solid Tangerine, white 17pt 600 label + leading SF Symbol (`mic.fill`), soft shadow `#F26B1D` 25% / y 8 / blur 18. One per screen.
- **Prompt pills**: capsule, white 85% fill, 1pt Hairline, 15.5pt 500 Text, 14pt horizontal padding, 40pt tall; may carry a 13pt tangerine glyph.
- **Input pill**: 52pt capsule, white 80%, 1.5pt border `#E6D8C8`, placeholder "Share your thoughts…" in Tertiary 17pt; trailing 36pt tangerine mic/arrow circle.
- **Inline card**: white, 18pt continuous radius, 12pt padding, shadow `#C9884F` 14% / y 6 / blur 16, 1pt Hairline. Leading 64×56pt thumbnail (10pt radius) filled with a warm two-stop gradient (amber→tangerine or peach→coral) and one soft circle shape inside. Trailing `play.fill` 16pt Ink.
- **Chips (themes)**: capsule, Card Warm fill, 15pt 500 Text + count in Tertiary; selected chip is white with Tangerine 1.5pt border.
- **Feedback glyphs**: `hand.thumbsup` / `hand.thumbsdown` 17pt Tertiary, 18pt apart, under companion turns.
- **Tab bar**: floating capsule, white 85% with soft shadow, 64pt tall, inset 20pt; 4 glyphs, selected glyph Tangerine with a 4pt dot under it, others Tertiary. It sits on the wash.

## 5. Layout, Spacing & Rhythm

- Screen margin 24pt. Transcript turn gap 28pt; dot → name 8pt; name → text 8pt.
- Section gap 32pt; section head → content 14pt.
- Cover: orb at ~32% of screen height, headline 36pt below, subtitle 12pt below, prompt pills stacked/centered 28pt below; Talk pill in the wash 40pt above home indicator.
- Content never touches the wash bands' edges awkwardly: put the last interactive element *inside* the wash, not straddling it.
- Generous air: no screen should exceed ~7 distinct blocks.

## 6. Data, Media & Interactive States

- **Mood strip**: 30 dots (14pt) in a 10×3 grid or one-row strip, each filled from the Mood Scale; today ringed with 2pt Tangerine. Missing day = Hairline outline.
- **Energy area chart**: smooth Catmull-Rom line 2.5pt Tangerine; fill gradient from Wash Tangerine 45% to Cream 0%; no gridlines except one dashed Hairline average line; axis labels Caption Tertiary.
- **Streak**: Streak Figure in Tangerine + "nights in a row" Secondary 17pt.
- **Saved note**: centered System Note with a 12pt `bookmark.fill` Tangerine glyph.
- **Selected**: white fill + Tangerine border or Tangerine glyph; never invert to solid tangerine except the one primary pill.
- **Empty**: small orb (72pt) at 60% opacity + one line of Secondary text.
- **Pressed**: opacity 0.7, scale 0.98.

## 7. Do's & Don'ts

**Do**
- Keep the cream → tangerine horizon on every screen; it is the brand.
- Let the orb be the only "character"; keep it glossy and faceless.
- Use one tangerine phrase per headline and one solid tangerine pill per screen.
- Keep the transcript bubble-less, with dots and names.
- Use white rounded cards with warm gradient thumbnails for offered content.

**Don't**
- Don't add chat bubbles, avatars, mascots or faces.
- Don't use pure black, pure grey, or cool blue surfaces; the only blue is the You dot.
- Don't use the orb gradient on buttons, charts or thumbnails.
- Don't use system Form/List styling, grouped insets or default navigation bars.
- Don't let the wash become a flat orange block — it must be layered and soft.
- Don't use red/green for mood; warmth is the scale.
