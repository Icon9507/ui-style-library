---
version: alpha
name: Stance Harbor
description: "A showroom-quiet iOS style for a car build studio: an overcast harbor photograph that dissolves downward into warm paper, centred geometric Futura headlines, and exactly one black capsule action per screen. The car is the only saturated thing in view; a white sweep light wipes old paint into new. Chrome is ink, paper and hairline — one harbor red marks what is next."
colors:
  primary: "#1F1F1F"
  accent: "#C5302A"
  light:
    canvas: "#F8F8F5"
    surface: "#FFFFFF"
    well: "#EEEEE9"
    hairline: "#E2E2DC"
    ink: "#1F1F1F"
    secondary: "#5C5C58"
    tertiary: "#9C9C96"
    sky-top: "#8793A0"
    sky-low: "#D6DADC"
    quay: "#858A90"
    paint-graphite: "#6E7177"
    paint-red: "#BB2B23"
    paint-blue: "#27426E"
    paint-green: "#2F5A45"
    paint-sand: "#BFAA87"
    wheel-bronze: "#C59A62"
    wheel-silver: "#D5D8DC"
  dark:
    canvas: "#141414"
    surface: "#1E1E1D"
    well: "#2A2A28"
    hairline: "#343431"
    ink: "#F4F4F0"
    secondary: "#A5A5A0"
    tertiary: "#6E6E69"
    sky-top: "#2C343D"
    sky-low: "#4A525B"
    quay: "#3A3E43"
typography:
  display: { fontFamily: Futura, fontSize: 37px, fontWeight: 700, lineHeight: 1.12, letterSpacing: 0.4px }
  figure: { fontFamily: Futura, fontSize: 58px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.5px }
  title: { fontFamily: Futura, fontSize: 34px, fontWeight: 700, lineHeight: 1.1, letterSpacing: 0.3px }
  card-title: { fontFamily: Futura, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: Futura, fontSize: 19px, fontWeight: 500, lineHeight: 1.0 }
  subtitle: { fontFamily: Futura, fontSize: 17px, fontWeight: 500, lineHeight: 1.3 }
  row: { fontFamily: Futura, fontSize: 16px, fontWeight: 500, lineHeight: 1.25 }
  meta: { fontFamily: Futura, fontSize: 14px, fontWeight: 500, lineHeight: 1.3 }
  caption: { fontFamily: Futura, fontSize: 12px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  card: 28px
  tile: 24px
  button: 9999px
  chip: 9999px
  dot: 9999px
spacing:
  margin: 20px
  cta-inset: 50px
  card-padding: 18px
  card-gap: 18px
  section-gap: 24px
  cta-height: 58px
  tab-height: 62px
  hero-ratio: 0.47
---

# Design System: Stance Harbor (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Stance Harbor looks like a car brochure laid on a drafting table. The top of the screen is a single wide photograph — a boxy 4×4 parked on a rain-wet quay, a suspension bridge and a hazy skyline behind it under a flat grey sky. The photograph has **no bottom edge**: from roughly three quarters of its height it dissolves into the warm paper canvas (`#F8F8F5`), so the car appears to stand on the page itself. Below it there is almost nothing: a row of page dots, a two-line headline, one sentence, one button.

The scene is deliberately desaturated — slate sky, steel bridge, grey cobbles — so that **the car's paint is the only colour on screen**. Changing the build changes the mood of the whole screen without touching the chrome. The signature moment is the **sweep light**: a 3pt vertical white bar with a soft bloom that travels across the car, old paint to its right, fresh paint to its left.

Type is one family, **Futura**: Bold for centred headlines with a hint of positive tracking, Medium for everything else.  Chrome is ink (`#1F1F1F`) and paper only; harbor red (`#C5302A`) appears once per screen to mark the stage that comes next.

**Key Characteristics:**
- Full-bleed hero scene, 40–47% of screen height, fading to canvas from 72–76% of its own height
- Warm paper canvas `#F8F8F5`; white cards, 28pt continuous radius, shadow `black 5–6% / r16–18 / y8`, no border
- Futura Bold headlines, centred on hero screens, left-aligned on list screens
- One black capsule action per screen, 58pt tall, inset 50pt per side, label + right arrow
- Capsule page dots: 5pt circles, active one stretched to 20pt
- Paint swatches as glossy 30pt discs with a 1.5pt ink selection ring
- Floating black tab capsule; the selected tab is a paper pill with ink label

## 2. Color Palette & Roles

### Ink & paper
- **Ink** `#1F1F1F`: headlines, the action capsule, tab capsule, completed check discs, chart bars.
- **Secondary** `#5C5C58`: subtitles, spec lines, axis labels.
- **Tertiary** `#9C9C96`: pending stages, swatch caption, inactive bar values.
- **Canvas** `#F8F8F5`: the page, and the colour the hero fades into. Never pure white.
- **Surface** `#FFFFFF`: cards, outlined filter chips, circular back button.
- **Well** `#EEEEE9`: icon discs, bar tracks, pending stage discs.
- **Hairline** `#E2E2DC` (1pt): chip outlines, row separators starting at the text edge.

### Accent discipline
- **Harbor Red** `#C5302A`: the "Up next" stage ring and tag, the current month's bar, an in-progress dot. One role per screen; never a button fill.

### Scene & paint (content colours)
- Sky `#8793A0 → #D6DADC`, steel `#4D5661`, quay `#63686F → #B3B6B8`, window lights `#FFE3AE`.
- Paints are three-stop vertical gradients (highlight / body / shadow): Quay Graphite `#9A9DA3/#6E7177/#45474C`, Harbor Red `#E5503F/#BB2B23/#7A1712`, Night Ferry `#4A6C9C/#27426E/#142544`, Dockyard Green `#58866D/#2F5A45/#183729`, Dune Satin `#E2D2B3/#BFAA87/#8A785A`.
- Wheels: Silver `#D5D8DC`, Bronze `#C59A62`, Gloss Black `#4A4C50`.

Contrast: Ink on Canvas 15.4:1; Secondary on Canvas 6.5:1; white on Ink 16.4:1. Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | Futura | 37pt | Bold | +0.4 | Centred two-line hero headline |
| Title | Futura | 34pt | Bold | +0.3 | Left-aligned screen titles |
| Figure | Futura | 58pt | Bold | −0.5 | The single ledger total |
| Card Title | Futura | 20pt | Bold | 0 | Build names |
| Button | Futura | 19pt | Medium | 0 | Capsule label |
| Subtitle | Futura | 17pt | Medium | 0 | One sentence under a headline |
| Row | Futura | 16–17pt | Medium | 0 | Stage names, category rows, prices |
| Meta | Futura | 13–15pt | Medium | 0 | Specs, base vehicle, chips |
| Caption | Futura | 11.5–12.5pt | Medium | 0 | Stage labels, tags, bar values |

Principles: Title Case for headlines and buttons, sentence case for subtitles. Headlines are two lines, never three. No italics, no all-caps, no weight between Medium and Bold.

## 4. Component & Surface Craft

- **Hero scene**: drawn back to front — sky, blurred clouds, skyline with sparse warm windows, bridge cable, water, railing, cobbled quay, car reflection at 22%, contact shadow, car. Finish with a canvas gradient: clear to 72%, solid at the bottom.
- **Car**: side profile, nose left; three-stop paint gradient, smoked glass, black arch flares, lit headlamp with bloom. Wheels are a shadow disc with 6, 10 or 14 spokes and a rim ring.
- **Sweep light**: 3pt white bar the height of the car plus a blurred white bloom (radius ≈ 3% of car width). New paint is clipped to its left.
- **Action capsule**: Ink fill, 58pt, full capsule, white Futura 19 + `arrow.right` 15pt semibold, shadow `black 16% / r14 / y8`.
- **Ink pill**: 34pt capsule, Ink at 92%, white 13pt label and glyph. Sits top-right over the photo.
- **Build card**: white, 28pt radius; 188pt scene on top with a white wash on its lower 50pt; status pill top-left; title + spend on one baseline; base vehicle; four stage segments (4pt capsules, Ink when done, Well otherwise) with captions.
- **Stage row**: 38pt disc (Ink + check / red ring + number / Well + number), name and one spec line, price right-aligned. 1pt hairline between rows from the text edge.
- **Tab capsule**: Ink, 62pt, inset 44pt; four glyphs; selected = Canvas pill with glyph + label in Ink, others white at 70%.

## 5. Layout, Spacing & Rhythm

- Hero screens: scene on top, then dots overlapping its faded edge, a quiet middle, headline, subtitle 14pt below, action 44pt below that, 46–70pt from the bottom edge. Leave the empty paper — it is the showroom floor.
- List screens: title 70pt from the top, 20–22pt margins, chips 20pt below the title, cards 18pt apart.
- Bottom content inset ≥ 130pt so nothing rests under the tab capsule.

## 6. Data, Media & Interactive States

- **Monthly bars**: 26pt-wide full capsules in Ink, value above in Tertiary, month below in Secondary; the current month alone is Harbor Red. No gridlines, no axes.
- **Category split**: 5pt capsule bars, Ink on a Well track, scaled to the largest category; label and amount share the line above.
- **Stage progress**: four equal segments; completed = Ink. Progress is never a percentage.
- **Total**: one Futura Bold figure with a plain-language caption and a small red up-right delta.
- **Pressed**: capsules scale to 0.97.
- **Selected**: Ink fill with white label (chips), or a 1.5pt Ink ring (swatches). Never a tint.

## 7. Do's & Don'ts

**Do**
- Let the photograph melt into the page; the fade is the whole trick.
- Keep the scene grey so the paint carries the colour.
- Give every screen one black capsule and one clear next step.

**Don't**
- Don't crop the hero with a hard edge, rounded corners or a card frame on hero screens.
- Don't colour buttons, tabs or chips — ink and paper only.
- Don't use red for more than one idea per screen.
- Don't mix in SF Pro for text, or use weights other than Futura Medium and Bold.
- Don't show real marques, badges or grille emblems on the car.
