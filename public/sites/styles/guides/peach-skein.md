---
version: alpha
name: Peach Skein
description: "A warm, unhurried iOS style for a crochet companion: a full-bleed peach gradient that fades from apricot to blush, translucent cream capsules that hold every row of content, one large salmon 'skein' disc crossed by two white light streaks, and a single espresso-brown capsule for the primary action. Coral is the only loud colour and it is used for exactly one phrase, one bar, one step."
colors:
  primary: "#2E1F1C"
  accent: "#FF5F5C"
  light:
    canvas-top: "#F5C9AE"
    canvas-mid: "#F9DCCB"
    canvas-low: "#FBE9E0"
    surface: "#FFF6EE"
    well: "#F3D5C3"
    ink: "#2E1F1C"
    secondary: "#86695F"
    tertiary: "#B79C90"
    coral: "#FF5F5C"
    salmon: "#F6957D"
    butter: "#F8D48A"
    sage: "#A9C19A"
    lilac: "#C4B2E6"
    tile-blush: "#FDE3DC"
    tile-butter: "#FCEBC8"
    tile-sage: "#E4EDD9"
    tile-lilac: "#E9E0F6"
  dark:
    canvas-top: "#3A2620"
    canvas-mid: "#2B1D19"
    canvas-low: "#211613"
    surface: "#3A2A25"
    well: "#4A352E"
    ink: "#FFF1E6"
    secondary: "#C9A999"
    tertiary: "#8C7267"
    coral: "#FF7A73"
    salmon: "#E98A72"
    butter: "#E5C27A"
    sage: "#9DB48E"
    lilac: "#B5A3D8"
typography:
  display: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 600, lineHeight: 1.15, letterSpacing: -0.6px }
  title: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 600, lineHeight: 1.15, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 54px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -1.5px }
  section: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.35 }
  label: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 600, lineHeight: 1.2 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.25 }
  numeral: { fontFamily: SF Pro Rounded, fontSize: 13.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  row: 9999px
  card: 34px
  tile-card: 30px
  fact: 26px
  button: 9999px
  tab: 9999px
  motif: 9999px
spacing:
  margin: 22px
  card-padding: 20px
  row-height: 66px
  row-gap: 10px
  card-gap: 12px
  section-gap: 22px
  button-height: 58px
  tab-height: 64px
---

# Design System: Peach Skein (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed mode.

## 1. Visual Theme & Atmosphere

Peach Skein looks like late-afternoon light on a craft table. The whole screen is one vertical gradient — apricot `#F5C9AE` at the status bar, blush `#F9DCCB` through the middle, nearly-cream `#FBE9E0` at the home indicator.

Everything that holds content is a **cream capsule** — `#FFF6EE` at 86% opacity with a 1pt white inner rim and a peach-tinted shadow, so it reads like a pill of frosted milk glass rather than a card. List rows are full capsules 66pt tall; larger groups keep the same softness with a 30–34pt continuous radius.

The hero object is the **skein disc**: a flat salmon circle (`#F6957D`) with barely visible wound-thread ellipses inside it and two white light streaks cutting past its edge at −22°. It appears huge on the cover (316pt) and small behind the pattern motif on a detail screen (168pt).

Text and the one primary button are **espresso brown** `#2E1F1C`, never black. **Coral** `#FF5F5C` is the single loud colour: it tints one phrase of the headline, today's bar, and the current round.

**Key Characteristics:**
- Full-bleed peach gradient `#F5C9AE → #F9DCCB → #FBE9E0`, top to bottom, on every screen
- Cream capsules `#FFF6EE` @ 86% with 1pt white rim and shadow `#C97F5A 14% / r16 / y8`
- Salmon skein disc with two white gradient streaks at −22°
- Espresso `#2E1F1C` capsule button, 58pt tall, cream label
- Circular motif tiles (46pt) in pale blush / butter / sage / lilac holding Canvas-drawn crochet motifs
- Floating cream tab capsule; the selected tab expands into an espresso pill with its label

## 2. Color Palette & Roles

### Ink
- **Espresso** `#2E1F1C`: all headlines and titles, the primary button, selected chip and selected tab fill.
- **Cocoa** `#86695F`: secondary copy, metadata, unselected tab glyphs.
- **Dust** `#B79C90`: tertiary — axis letters, future days, counts on finished or upcoming rounds.

### Surfaces
- **Peach canvas** (gradient above) — the only background.
- **Cream** `#FFF6EE`: capsules, cards, circular icon buttons, tab capsule (94% for the tab bar, 60% for de-emphasised rows).
- **Well** `#F3D5C3`: progress tracks, empty streak dots, upcoming step badges.

### Accent discipline
- **Coral** `#FF5F5C`: the highlighted headline phrase, the current bar / current round, progress fill, small eyebrow labels ("On your hook"), tiny glyphs. Never a full-width button.
- **Salmon** `#F6957D`: the skein disc, completed bars at 50%, done-step badges, the counter chip inside the espresso button.
- **Yarn colours** — butter `#F8D48A`, sage `#A9C19A`, lilac `#C4B2E6`: used only as data (yarn swatches, stash segments, motif strokes), never as chrome.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 31pt | 600 | −0.6 | Cover headline, two-tone |
| Title | SF Pro | 28–30pt | 600 | −0.5 | Screen and pattern titles |
| Figure | SF Pro Rounded | 54pt | 600 | −1.5 | The one hero number per stats screen |
| Figure small | SF Pro Rounded | 32pt | 600 | 0 | Tile numbers; unit follows in SF Pro 14 cocoa |
| Section | SF Pro | 17pt | 600 | 0 | Sentence-case section heads |
| Row title | SF Pro | 16.5pt | 600 | 0 | Capsule row titles |
| Button | SF Pro | 18pt | 600 | 0 | Espresso capsule label |
| Label | SF Pro | 14pt | 600 | 0 | Card eyebrows, chips |
| Meta | SF Pro | 12.5–13pt | 400 | 0 | Row subtitles, stitch instructions |
| Numeral | SF Pro Rounded | 13–14pt | 600 | 0 | Times, counts, percentages |

Principles: semibold is the default voice — regular weight appears only in secondary copy. Numbers are always rounded so they feel as soft as the capsules. Sentence case throughout; no all-caps, no serif.

## 4. Component & Surface Craft

- **Capsule row**: 66pt tall, full capsule, cream surface. 10pt leading inset to a 46pt circular motif tile, 12pt gap, title + one-line meta, trailing rounded numeral in cocoa at 20pt inset.
- **Motif tile**: a circle in a pale tint with a Canvas motif padded 20% — dashed granny-square rounds, puff flower, ripple chevrons, beanie, wound skein. Motifs use at most three yarn colours.
- **Project card**: 34pt radius, 18pt padding; 64pt motif tile, coral eyebrow, title, meta; below, an 8pt coral progress capsule on a Well track, rounded percentage, and a 36pt espresso "Resume" pill.
- **Espresso button**: 58pt capsule, shadow `espresso 22% / r14 / y8`. It may carry one salmon counter chip (`18 / 36`) after the label.
- **Step row**: 58pt capsule with a 38pt badge — salmon + check when done, coral + number when current, Well + number when upcoming. The current row is 96% cream with a 1.5pt coral rim; others are 60% cream.
- **Tab capsule**: floats 28pt from the edges, 64pt tall; four items, the selected one stretches into an espresso pill with glyph + label.

## 5. Layout, Spacing & Rhythm

- Screen margin 22pt; capsule rows are 10pt apart; cards 12pt apart; sections 22pt apart.
- The cover is three bands: words (top third), skein disc (middle, centred, allowed to nearly touch both margins), actions (bottom).
- Keep ≥ 76pt clear at the bottom of any screen with a floating button or tab capsule.

## 6. Data, Media & Interactive States

- **Bars**: 26pt-wide capsules, minimum height 26pt (a perfect circle), max 96pt. Past days salmon @ 50%, today coral, future days a dashed dust outline circle. Value in rounded 11.5pt above, weekday letter below.
- **Stash bar**: one 14pt segmented capsule, 4pt gaps, widths proportional to metres; legend below is a 4-column row of dot + rounded value + name.
- **Delta chip**: 30pt capsule, coral @ 12% fill, coral arrow + rounded percentage.
- **Imagery**: none photographic. Every illustration is a flat Canvas motif or the skein disc.

## 7. Do's & Don'ts

**Do**
- Keep the gradient uninterrupted from status bar to home indicator.
- Make every container a capsule or a very round rectangle (≥ 26pt).
- Reserve coral for one highlight per region: one phrase, one bar, one step.
- Let the skein disc be big and nearly empty — its calm is the brand.

**Don't**
- Don't use pure white backgrounds, pure black text, or grey separators.
- Don't put coral on the primary button — the primary action is always espresso.
- Don't use sharp corners, hairline borders in dark colours, or system `List` styling.
- Don't add photos, gradients inside cards, or more than three yarn colours in one motif.
