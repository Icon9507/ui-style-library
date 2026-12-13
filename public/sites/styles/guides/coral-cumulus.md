---
version: alpha
name: Coral Cumulus
description: "A buoyant, toy-like iOS style for a speak-first Spanish app: a daylight sky-blue canvas, a bank of oversized glossy white cloud spheres rising from the bottom edge, and one hot coral-to-magenta gradient with a wet highlight reserved for the brand and the voice. SF Rounded everywhere, sky-blue capsules for actions, white cloud cards for content, and a small coral hot-air balloon as mascot."
colors:
  primary: "#3EA3F0"
  accent: "#FF5A66"
  light:
    canvas-top: "#BDE9FB"
    canvas-bottom: "#DFF5FE"
    surface: "#FFFFFF"
    cloud-shade: "#D6E2F8"
    well: "#E4F3FE"
    ink: "#17293A"
    secondary: "#5B7286"
    tertiary: "#93A8B8"
    blue: "#3EA3F0"
    blue-deep: "#2B86D6"
    coral-top: "#FF8A5C"
    coral-mid: "#FF5A66"
    coral-deep: "#EE2F6C"
    coral-soft: "#FFE3DE"
    mint: "#2FBF9B"
    sun: "#FFB82E"
    violet: "#8B6BF2"
  dark:
    canvas-top: "#0E2238"
    canvas-bottom: "#16324F"
    surface: "#1D3A58"
    cloud-shade: "#2A4A6C"
    well: "#234567"
    ink: "#F2F8FD"
    secondary: "#A9C0D4"
    tertiary: "#6F8AA2"
    blue: "#5BB6F8"
    blue-deep: "#3E9CEA"
    coral-top: "#FF9A70"
    coral-mid: "#FF6B76"
    coral-deep: "#F2477E"
    coral-soft: "#4A2A3A"
    mint: "#45D2AE"
    sun: "#FFC650"
    violet: "#A48BFA"
typography:
  wordmark: { fontFamily: SF Pro Rounded, fontSize: 68px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -2px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 50px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0px }
  display: { fontFamily: SF Pro Rounded, fontSize: 32px, fontWeight: 800, lineHeight: 1.1, letterSpacing: 0px }
  title: { fontFamily: SF Pro Rounded, fontSize: 25px, fontWeight: 800, lineHeight: 1.15, letterSpacing: 0px }
  section: { fontFamily: SF Pro Rounded, fontSize: 21px, fontWeight: 700, lineHeight: 1.2 }
  phrase: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 700, lineHeight: 1.3 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 16.5px, fontWeight: 700, lineHeight: 1.25 }
  button: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  body: { fontFamily: SF Pro Rounded, fontSize: 14px, fontWeight: 500, lineHeight: 1.35 }
  eyebrow: { fontFamily: SF Pro Rounded, fontSize: 11.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.6px }
  tab: { fontFamily: SF Pro Rounded, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  chip: 9999px
  row-card: 24px
  bubble: 24px
  card: 30px
  hero: 32px
  button: 9999px
  dock: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  row-padding: 14px
  row-gap: 10px
  card-gap: 14px
  section-gap: 26px
  button-height: 58px
  dock-height: 64px
---

# Design System: Coral Cumulus (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Coral Cumulus looks like the view from a balloon basket on a clear morning. The whole screen is sky: a vertical gradient from `#BDE9FB` at the top to an almost-white `#DFF5FE` at the horizon. Rising from the bottom edge is the **cloud bank** — three or four enormous white spheres, each shaded with a radial gradient that falls off to a cool lavender-blue (`#D6E2F8`) on its lower right, so they read as soft inflated volumes, not flat blobs. They overlap, crop off-screen, and sit behind the controls.

Against that calm, one hot object: the **coral gradient** (`#FF8A5C → #FF5A66 → #EE2F6C`, top to bottom), always finished with a white highlight fading from the top edge so it looks glossy and candy-like. It dresses the lowercase rounded wordmark, the balloon mascot, the hero card and the microphone button — the things that are the brand or the learner's voice. Everything interactive but ordinary is **sky blue** (`#3EA3F0`) in full capsules.

Type is SF Rounded at heavy weights. Content lives on white **cloud cards** with large continuous radii and blue-tinted shadows; there are no hairlines anywhere.

## 2. Color Palette & Roles

### Sky & cloud
- **Canvas top** `#BDE9FB` / **Canvas bottom** `#DFF5FE` — the only background, always as a top-to-bottom gradient.
- **Surface** `#FFFFFF` — cards (at 94% so the sky breathes through), chips, the tab dock, incoming speech bubbles.
- **Cloud shade** `#D6E2F8` — the outer stop of every cloud sphere's radial gradient.
- **Well** `#E4F3FE` — selected tab, ring and bar tracks, level chips, idle day dots.

### Text
- **Ink** `#17293A` — a deep navy, never black. Headlines, phrases, figures.
- **Secondary** `#5B7286` — translations, captions, units.
- **Tertiary** `#93A8B8` — axis letters, unselected tabs, durations.

### Action & voice
- **Blue** `#3EA3F0` (gradient `#56B4F7 → #3497EA` on fills) — primary button, links, progress, the learner's own speech bubble, ratings.
- **Coral gradient** `#FF8A5C → #FF5A66 → #EE2F6C` — brand, hero, mic button, the peak bar of a chart, the fluency ring. Solid `#FF6F5B` for small coral glyphs (streak flame); `#EE2F6C` for coral eyebrow text.

### Category tints (glyph orbs and skill bars only)
- **Sun** `#FFB82E` café/food · **Mint** `#2FBF9B` market/positive deltas · **Violet** `#8B6BF2` home/vocabulary · **Blue** transit.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Rounded | 68pt | 900 | −2 | Lowercase brand, coral gradient + gloss |
| Figure | SF Rounded | 50pt | 800 | 0 | Hero stat; unit beside it at 18pt 700 secondary |
| Display | SF Rounded | 32pt | 800 | 0 | Screen greeting / title |
| Title | SF Rounded | 25–26pt | 800 | 0 | Hero card and lesson titles, 2 lines |
| Phrase | SF Rounded | 17pt | 700 | 0 | Spanish line in a bubble |
| Button | SF Rounded | 18pt | 700 | 0 | Capsule labels |
| Body | SF Rounded | 13.5–14pt | 500 | 0 | Translations, sub-lines |
| Eyebrow | SF Rounded | 11.5pt | 700 | +1.6 | Caps labels: `TODAY'S FLIGHT`, `YOUR TURN` |

Principles: the target language is always the bolder line; its translation sits directly underneath, lighter and smaller. Caps are allowed only on eyebrows. Keep Spanish punctuation (¡ ¿) — it is part of the charm.

## 4. Component & Surface Craft

- **Wordmark**: text filled with the coral gradient, overlaid by a white 55% → 0% top-to-centre gradient masked to the glyphs, shadow `#EE2F6C 25% / r10 / y8`.
- **Balloon mascot**: teardrop envelope in the coral gradient, a 56%-wide amber ellipse gore, a 22%-wide coral centre gore, a blurred white gloss upper-left; two rope strokes; wicker basket `#D99A55 → #A9682F`.
- **Primary button**: capsule, 58pt, blue gradient, white 18pt bold label, shadow `#2B86D6 35% / r14 / y8`. Secondary action is plain ink text at 80% below it.
- **Cloud card**: white 94%, 24pt radius for rows, 30pt for stat cards, padding 14–20pt.
- **Hero card**: 208pt tall, 32pt radius, diagonal coral gradient, blurred white sheen top-left, two cloud spheres and the balloon clipped into the lower right, white capsule CTA with coral label.
- **Speech bubbles**: 24pt radius. Theirs: white, blue speaker name with a speaker glyph. Yours: blue gradient, white text, plus a white accuracy chip (`94%`).
- **Mic button**: 74pt coral gradient circle with gloss, flanked by two 50pt white circular buttons with blue glyphs.
- **Tab dock**: floating white capsule, 6pt inner padding, 52pt items with icons in a fixed 22pt box so the labels share one baseline, shadow `#4A8FC4 22% / r20 / y10`.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card gap 14pt; row gap 10pt; 26pt above a section heading, 12pt below.
- Cover: mascot + wordmark float in the upper-middle; copy and rating pill sit where sky meets cloud (the pill is solid white with a soft `#4A8FC4 18% / r10 / y5` shadow so its edge survives against the cloud); the button rests on the clouds, 20pt from the edges.
- Bottom content inset ≥ 120pt for the dock (250pt on the conversation screen, whose dock is taller); paired stat cards stretch to the height of the fluency card beside them; the conversation dock fades the sky colour up from the bottom instead of using a hard bar.

## 6. Data, Media & Interactive States

- **Bars**: 24pt-wide capsules, blue gradient `#8CCBFA → #4FAAF2`; the peak day alone is the coral gradient with its value in coral. Values above, weekday letters below, no axes or gridlines.
- **Ring**: 13pt stroke, round cap, coral gradient on a Well track, heavy figure centred with `of 100` beneath.
- **Row states**: complete = mint check; in progress = 30pt blue ring with percent; untouched = blue play glyph in a Well circle.
- **Pressed**: scale 0.97 and shadow radius halved; never darken the fill.

## 7. Do's & Don'ts

**Do**
- Let the sky show: keep at least a third of every screen as uncovered gradient or cloud.
- Reserve the coral gradient for brand and voice moments — one or two per screen.
- Give every coral or orb surface its gloss highlight; that wetness is the style.

**Don't**
- Don't use grey shadows, hairlines, or black text — ink is navy.
- Don't flatten the clouds into plain white shapes or add outlines to them.
- Don't put coral on ordinary buttons or blue on the wordmark.
- Don't add a bird or any animal mascot; the balloon is the only character.
