---
version: alpha
name: Dusk Orbit
description: "A friendly night-sky iOS style for meeting people on the road: a deep navy starfield canvas, one large dusky-rose planet as the hero object, all-lowercase rounded bold type in white, translucent slate cards with emoji discs and overlapping avatar stacks, dashed elliptical orbit lines, and a single coral capsule that always means 'i'm in'."
colors:
  primary: "#EC5F78"
  accent: "#F4D9A6"
  dark:
    canvas-top: "#0B1330"
    canvas-mid: "#070B1C"
    canvas-bottom: "#04060F"
    sky-glow: "#1A2456"
    planet: "#4B2339"
    planet-lit: "#5C2A44"
    planet-shade: "#3D1D31"
    surface: "#363944"
    surface-deep: "#1B1F2E"
    tab-surface: "#1D2130"
    coral: "#EC5F78"
    coral-soft: "#EC5F7829"
    hairline: "#FFFFFF17"
    disc: "#FFFFFF14"
    text: "#FFFFFF"
    secondary: "#A9AEC0"
    tertiary: "#6C7289"
    moon: "#F4D9A6"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 36px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.8px }
  headline: { fontFamily: SF Pro Rounded, fontSize: 32px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.6px }
  title: { fontFamily: SF Pro Rounded, fontSize: 23px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.4px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 27px, fontWeight: 700, lineHeight: 1.0 }
  section: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 15.5px, fontWeight: 600, lineHeight: 1.25 }
  button: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro Rounded, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  caption: { fontFamily: SF Pro Rounded, fontSize: 12px, fontWeight: 500, lineHeight: 1.2 }
rounded:
  card: 26px
  hero-card: 30px
  day-chip: 22px
  bubble: 20px
  button: 9999px
  pill: 9999px
  disc: 9999px
spacing:
  margin: 20px
  cover-margin: 22px
  card-padding: 14px
  hero-padding: 18px
  card-gap: 10px
  section-gap: 24px
  button-height: 56px
  tab-height: 62px
  disc: 46px
  avatar: 28px
---

# Design System: Dusk Orbit (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Dusk Orbit looks like the sky an hour after sunset in a city you have just landed in. The canvas is a vertical navy gradient (`#0B1330` → `#070B1C` → `#04060F`) dusted with about ninety tiny white stars of uneven size and brightness, plus a faint indigo glow in the top-right corner. On that sky hangs **one planet**: a flat, matte, dusky-rose disc (`#4B2339`) with no outline, no highlight and no texture beyond a handful of stars showing through it. It is deliberately quiet — a colour field, not an illustration.

Everything social orbits that planet: thin dashed ellipses tilt around it, carrying emoji discs, avatars and city dots. The planet resizes per screen but is always present.

The voice is warm and unshouted: **every string is lowercase**, set in SF Pro Rounded bold. Cards are translucent slate (`#363944` at 82%) with a 1pt white-9% hairline, so the sky stays faintly visible behind them. Coral (`#EC5F78`) is the only saturated colour and it always means the same thing: *join in*.

**Key Characteristics:**
- Navy starfield canvas, never flat black; stars are 0.8–3pt dots at 18–85% white
- One matte dusky-rose planet per screen, soft coral glow `coral 14% / r50`
- Lowercase rounded bold white type everywhere, tight negative tracking on large sizes
- Slate translucent cards, 26pt continuous radius, 1pt hairline, no drop shadow
- Emoji disc (46pt, white 8% fill) on the left of every plan; avatar stack + "name + n going" on the right
- One coral capsule CTA, 56pt tall, with a coral glow shadow

## 2. Color Palette & Roles

### Sky & planet
- **Canvas** `#0B1330 → #070B1C → #04060F`: the only background, top to bottom.
- **Planet** `#5C2A44 → #4B2339 → #3D1D31`: diagonal gradient so subtle it reads as flat.

### Surfaces
- **Surface** `#363944` at 82%: plan rows, stat tiles, fact cards, host card.
- **Surface deep** `#1B1F2E`: the featured hero card and the backing of emoji discs that float on the sky.
- **Disc** white 8% with white 10% ring: emoji discs, circular icon buttons, chat bubbles.
- **Hairline** white 9%, 1pt: every card and pill edge.

### Text
- **Text** `#FFFFFF`: headlines, titles, numerals.
- **Secondary** `#A9AEC0`: place, time, "going" lines.
- **Tertiary** `#6C7289`: inactive tabs, counts, footnotes.

### Accent discipline
- **Coral** `#EC5F78`: primary button, selected day, selected tab, the current bar in a chart, city dots, tiny status dots. Never body text longer than three words.
- **Coral soft** coral 16%: status pills and icon wells.
- **Moon** `#F4D9A6`: at most one element per screen (a lone star, one standout figure).
- Avatars carry their own pastel hues; these never appear on UI chrome.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Rounded | 36pt | 700 | −0.8 | Screen titles, two short lines |
| Headline | SF Pro Rounded | 32pt | 700 | −0.6 | Cover promise, centred, three lines |
| Title | SF Pro Rounded | 23pt | 700 | −0.4 | Featured card name |
| Figure | SF Pro Rounded | 27–36pt | 700 | 0 | Stat numerals |
| Section | SF Pro Rounded | 17pt | 600 | 0 | "more this week", "group chat" |
| Row title | SF Pro Rounded | 15.5pt | 600 | 0 | Plan row name, host line |
| Button | SF Pro Rounded | 17pt | 600 | 0 | Coral capsule label |
| Body | SF Pro Rounded | 14.5pt | 400 | 0 | Chat bubbles |
| Meta | SF Pro Rounded | 13pt | 400 | 0 | Place · time, "n going" |

Principles: lowercase always, including names, cities and buttons. Only two weights do the talking — 700 for things you read first, 400 for things you read second; 600 bridges them on small sizes. No italics, no all-caps, no serif.

## 4. Component & Surface Craft

- **Wordmark**: 24pt white ring with a coral satellite dot, then the name in 18pt bold; cover only.
- **Plan row**: slate card, 14pt padding. Left 46pt emoji disc; middle title (15.5/600) over "place · time" (13/400 secondary); right-aligned avatar stack (26pt, −32% overlap, 2pt ring in the card colour) over "name + n going" (12/400).
- **Featured card**: 204pt tall, `#1B1F2E`, 30pt radius, own sparse starfield, a 210pt planet cropped off the right edge with an emoji on it; status pill, title, meeting line, then avatar stack and a 40pt coral "i'm in" capsule.
- **Coral button**: full-width capsule, 56pt, white 17/600 label, shadow `coral 35% / r22 / y10`. One per screen.
- **Day chip**: equal-width, 76pt tall, 22pt radius; day name, date numeral, 5pt activity dot. Selected = solid coral, others white 6% with hairline.
- **Tab capsule**: floating, 44pt side margins, 7pt inner padding; selected item expands into a coral capsule with icon + label, the other three are icon-only in tertiary.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (22pt on the cover); card gap 10pt; section gap 24pt; card padding 14pt, hero padding 18pt.
- Cover is a single centred column: wordmark → headline → planet (takes all flexible space) → one plan card → coral button → tertiary sign-in line.
- Inner screens are left-aligned: chrome row (42pt controls) → display title → one-line summary → content.
- The planet may bleed off a card edge or sit under numerals.
- Bottom inset ≥ 120pt so the last card clears the floating tab capsule or the sticky CTA bar.

## 6. Data, Media & Interactive States

- **Orbit map**: three concentric dashed ellipses (92 / 124 / 156pt horizontal radii, 0.62 flattening) that all clear the 108pt planet, so no ring or city label touches the disc; each visited city is a coral dot sized by plans joined (`7 + plans × 1.1`pt) with an 18% coral halo twice its size and an 11.5pt label beneath. The planet centre holds the headline figure.
- **Bar chart**: six capsule bars with equal widths, value above, month below. Past months white 14%; the latest month solid coral with white labels. No axis lines or grid.
- **Delta**: coral 12.5/600 with `arrow.up.right`, phrased in words ("5 more than oct").
- **Pressed**: scale 0.97 and 85% opacity. **Joined**: the coral capsule becomes slate with a coral check and "you're in".

## 7. Do's & Don'ts

**Do**
- Keep exactly one planet on every screen and let stars show through it.
- Write everything in lowercase rounded bold; let the tone be casual and brief.
- Reserve coral for the act of joining and for "now" markers.

**Don't**
- Don't use pure black backgrounds or flat grey cards without a hairline.
- Don't add gloss, craters, rings of light or 3D shading to the planet.
- Don't introduce a second saturated colour; moon-gold is a single dot, not a theme.
- Don't capitalise, and don't use system `List`/`Form` chrome or a standard opaque tab bar.
