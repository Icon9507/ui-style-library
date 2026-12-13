---
version: alpha
name: Aqua Parley
description: "A deep-water iOS style for live call translation: an abyss-navy canvas lit by a teal lagoon glow from the top-right corner, frosted glass cards with a light-catching top edge, heavy rounded type, and one luminous aqua-to-mint 'tide' gradient reserved for whatever speaks or dials. Every sentence appears as a twin bubble — original on top, translation beneath — and the user's own turns glow in tide."
colors:
  primary: "#21DDE6"
  accent: "#2BF5B2"
  dark:
    canvas-top: "#0D2147"
    canvas-mid: "#0A1638"
    canvas-bottom: "#070A26"
    glow-lagoon: "#17595F"
    glow-cobalt: "#1E3C8C"
    surface: "rgba(255,255,255,0.06)"
    surface-hi: "rgba(255,255,255,0.10)"
    bubble-in: "rgba(255,255,255,0.11)"
    dock: "#0E1A40"
    hairline: "rgba(255,255,255,0.12)"
    ink: "#FFFFFF"
    secondary: "#B4C2DC"
    tertiary: "#7385A8"
    tide-start: "#21DDE6"
    tide-end: "#2BF5B2"
    bubble-out: "#3AD9EA"
    on-tide: "#05203A"
    violet: "#8E82FF"
    sky: "#5FA8FF"
    coral: "#FF5266"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 33px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 54px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1.5px }
  title: { fontFamily: SF Pro Rounded, fontSize: 28px, fontWeight: 800, lineHeight: 1.15, letterSpacing: -0.5px }
  section: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  number: { fontFamily: SF Pro Rounded, fontSize: 23px, fontWeight: 700, lineHeight: 1.1 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 16.5px, fontWeight: 700, lineHeight: 1.25 }
  bubble: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 600, lineHeight: 1.3 }
  bubble-sub: { fontFamily: SF Pro Rounded, fontSize: 14px, fontWeight: 500, lineHeight: 1.3 }
  body: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 500, lineHeight: 1.4 }
  button: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 13.5px, fontWeight: 600, lineHeight: 1.3 }
  tab: { fontFamily: SF Pro Rounded, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  bubble: 18px
  badge: 15px
  chip: 18px
  row: 22px
  card: 28px
  cta: 18px
  hero: 36px
  dock: 9999px
  key: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  row-gap: 10px
  tile-gap: 12px
  section-gap: 28px
  cta-height: 58px
  key-size: 58px
  dock-height: 64px
---

# Design System: Aqua Parley (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Aqua Parley looks like a phone held up at night next to an aquarium. The canvas is never flat: a vertical gradient falls from navy (`#0D2147`) to near-black indigo (`#070A26`), and a **teal lagoon glow** (`#17595F`, 380pt radius) leaks in from the top-right corner, with a fainter cobalt bloom on the left. That off-axis light is the mood of the whole product — calm, deep, slightly electric.

On top of the water float **frosted glass cards**: white at 6% opacity with a 1pt border that fades from 22% white at the top to 4% at the bottom, so each card appears to catch light on its upper edge. There are no drop shadows on cards; depth comes from translucency.

The signature is the **tide gradient** — aqua `#21DDE6` to mint `#2BF5B2`, left to right. It is rationed to things that *speak or dial*: the primary button, the call key, the user's own speech bubbles, today's bar, the big figure. Text on tide is always deep ink `#05203A`, never white. Everything else stays white-on-navy.

The second signature is the **twin bubble**: every utterance is two stacked lines in one bubble — the original sentence in semibold, its translation underneath in a quieter weight. Incoming turns are frosted grey; outgoing turns are tide with a soft aqua glow.

Type is SF Pro Rounded at heavy weights — friendly, geometric, confident. The brand mark is drawn, not imported: a navy disc with a mint→aqua→violet ring, five white voice bars and one tilted orbit arc.

## 2. Color Palette & Roles

### Water (backgrounds)
- **Canvas top** `#0D2147`, **mid** `#0A1638`, **bottom** `#070A26` — linear, top to bottom.
- **Lagoon glow** `#17595F` — radial at (100%, 8%), fades to clear by 380pt.

### Glass (surfaces)
- **Surface** white 6% — cards, rows, quick chips.
- **Surface-hi** white 10% — pills inside cards, circular nav buttons, duration capsules.
- **Dock** `#0E1A40` — opaque tab dock (over a 150pt abyss fade scrim so rows dissolve beneath it); call-control tray at 90%.
- **Hairline** white 12% — 1pt strokes.

### Voice (accent)
- **Tide** `#21DDE6 → #2BF5B2` — CTA, call key, active control key, selected tab glyph, hero figure.
- **Bubble-out** `#3AD9EA → #35EBCB` diagonal — the user's twin bubbles.
- **On-tide ink** `#05203A` — all text and glyphs on tide.
- **Mint** `#2BF5B2` solo — live dot, positive delta, link text, outgoing arrow.
- **Violet** `#8E82FF` and **Sky** `#5FA8FF` — tertiary language tints and the ring's starting hue; never buttons.
- **Coral** `#FF5266` — End call only.

### Text
- **Ink** `#FFFFFF`; **Secondary** `#B4C2DC` (body, translations in grey bubbles); **Tertiary** `#7385A8` (dates, captions, inactive tabs).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Rounded | 33pt | 800 | −0.6 | Cover headline, two centred lines |
| Figure | SF Pro Rounded | 54pt | 800 | −1.5 | Hero stat, filled with tide |
| Title | SF Pro Rounded | 28–30pt | 800 | −0.5 | Screen greeting / title |
| Number | SF Pro Rounded | 23pt | 700 | 0 | Phone number, timer (monospaced digits) |
| Section | SF Pro Rounded | 19pt | 700 | 0 | Group heads, sentence case |
| Button | SF Pro Rounded | 18pt | 700 | 0 | CTA label in on-tide ink |
| Row title | SF Pro Rounded | 16.5pt | 700 | 0 | Call rows, language names |
| Bubble | SF Pro Rounded | 15pt | 600 | 0 | Original sentence |

Principles: weights start at medium — nothing is thin on dark water. Sentence case throughout, no all-caps eyebrows. Timers, durations and phone numbers use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Glass card**: white 6%, 26–28pt radius, 18–20pt padding, top-lit 1pt border (white 22% → 4%).
- **Tide CTA**: full width minus 22pt margins, 58pt tall, 18pt radius, tide fill, overlay-blended white 45% inner stroke, glow `mint 35% / r22 / y10`; label + heavy arrow in `#05203A`.
- **Twin bubble**: 15pt h / 12pt v padding, 18pt radius, 5pt between lines. Max width leaves a 46pt gutter on the opposite side. A 11pt tertiary timestamp sits beneath, aligned to the bubble's side. Bubbles never truncate — text wraps, and showcase copy is kept to one line per language. On the cover the tilted hero bubble is scaled to 88% so it breaks the card edge but stops short of the language rail.
- **Language badge**: 40–48pt square, radius 32% of size, code in bold at 32% of size, tint fill 14% + stroke 35%.
- **Dial card**: two language pills (white 10%, 16pt radius, caption above name) around a 36pt tide swap disc; below, a black-22% well holding the number and a 56pt tide call disc with mint glow.
- **Call row**: 48pt badge · name with a tiny direction arrow (mint out, violet in) · one translated quote line in secondary · right column with date and a duration capsule. 22pt radius, 13pt padding.
- **Control tray**: dock-coloured 32pt-radius tray; three 58pt circular keys (white 11%, active = tide) and one 78×58pt coral End capsule with coral glow.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (22pt for the cover CTA, 24pt for the cover wordmark row).
- Card padding 18pt; rows 10pt apart; tiles 12pt apart; section head 28pt above, list 14pt below it.
- The live call screen does not scroll: header pill, caller row, 44pt waveform, transcript, tray.

## 6. Data, Media & Interactive States

- **Week bars**: seven 26pt-wide columns, 9pt radius, max height 112pt, value above and weekday below. Past days white 13%; today is a mint→aqua vertical gradient with glow and white weekday label.
- **Accuracy ring**: 112pt, 11pt stroke, round cap, angular gradient violet → aqua → mint over a white 10% track; heavy 27pt value centred.
- **Waveform**: 46 rounded bars with 3pt gaps; played portion in aqua ramping 55% → 100% opacity, remainder white 16%.
- **Selected**: tide glyph or tide fill; **pressed**: scale 0.97 and glow radius halved.
- All imagery is drawn in SwiftUI (shapes, gradients, Canvas, SF Symbols) — no photos, no remote assets.

## 7. Do's & Don'ts

**Do**
- Keep the lagoon glow in the top-right on every screen; it is the brand's light source.
- Show both languages in every bubble, original first.
- Put dark ink `#05203A` on tide surfaces for crisp contrast.
- Use language codes in tinted badges instead of flags — languages are not countries.

**Don't**
- Don't flatten the canvas to a single colour or use pure black.
- Don't put white text on the tide gradient.
- Don't use coral for anything except ending a call.
- Don't add drop shadows to glass cards; only tide and coral elements glow.
- Don't use thin or regular weights, system `List` styles, or large navigation bars.
