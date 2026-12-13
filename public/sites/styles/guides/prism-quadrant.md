---
version: alpha
name: Prism Quadrant
description: "A dark, cinematic iOS style for generative-video tools: a full-bleed 2×2 mosaic of saturated clips runs under the status bar, and a near-black sheet with 38pt top corners rises over it carrying a rounded geometric headline and one large white button. Colour belongs to the footage; the chrome is black, white and grey, with a single cyan→violet→pink spectrum reserved for one word or one data mark per screen."
colors:
  primary: "#FFFFFF"
  accent: "#8B7BFF"
  dark:
    canvas: "#08090B"
    sheet: "#101216"
    sheet-glow: "#3F4FA0"
    surface: "#181B21"
    surface-hi: "#252A33"
    hairline: "#FFFFFF14"
    ink: "#FFFFFF"
    secondary: "#A7ADB8"
    tertiary: "#6B717C"
    cta: "#FFFFFF"
    cta-ink: "#0B0C0F"
    spectrum-cyan: "#2FD4FF"
    spectrum-violet: "#8B7BFF"
    spectrum-pink: "#FF5FC8"
    toggle-on: "#34C759"
    scrim: "#00000073"
  light:
    canvas: "#F4F5F7"
    sheet: "#FFFFFF"
    sheet-glow: "#C9D2FF"
    surface: "#FFFFFF"
    surface-hi: "#E9EBF0"
    hairline: "#0B0C0F14"
    ink: "#0B0C0F"
    secondary: "#5A606B"
    tertiary: "#8C929D"
    cta: "#0B0C0F"
    cta-ink: "#FFFFFF"
    spectrum-cyan: "#12B4E6"
    spectrum-violet: "#6F5CF0"
    spectrum-pink: "#E63FA9"
    toggle-on: "#34C759"
    scrim: "#00000059"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 31px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.4px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 64px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  title: { fontFamily: SF Pro Rounded, fontSize: 27px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.3px }
  section: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 600, lineHeight: 1.2 }
  cta: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  prompt: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 500, lineHeight: 1.35 }
  body: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  eyebrow: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 3.2px }
  chip: { fontFamily: SF Pro Rounded, fontSize: 11.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  sheet: 38px
  hero-card: 28px
  card: 24px
  tile: 18px
  cta: 20px
  cell: 16px
  thumb: 14px
  capsule: 9999px
spacing:
  margin: 20px
  sheet-padding: 24px
  card-padding: 18px
  tile-gap: 10px
  mosaic-gap: 2px
  sheet-overlap: 38px
  section-gap: 24px
  cta-height: 62px
  chip-height: 22px
---

# Design System: Prism Quadrant (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The demo product is a fictional text-to-video studio called **Reelwisp**.

## 1. Visual Theme & Atmosphere

Prism Quadrant is a screening room. The interface is almost entirely black (`#08090B`) so the only colour in the room comes from the footage. The opening move is the **quadrant**: four generated clips tiled 2×2, edge to edge, running up under the status bar with a 2pt seam — warm dunes, a neon skyline, a toy-like creature, a ringed planet — so the wall reads as range, not as one image.

Over the bottom of that wall rises the **sheet**: a near-black panel (`#101216`) with 38pt top corners that overlaps the footage by its own radius, lit by a faint indigo glow at its top centre. On it sit a centred rounded headline, one grey line, and **one large white button** with near-black bold text and a right-pinned arrow. The **spectrum** (cyan → violet → pink) is the only chrome colour and is rationed to one word, numeral or bar per screen.

**Key Characteristics:**
- Full-bleed 2×2 clip mosaic under the status bar, 2pt seams, no rounding on the outer edge
- Near-black sheet `#101216`, 38pt top radius, overlapping the media by 38pt, indigo top glow
- One white CTA per screen: 62–64pt tall, 20pt radius, `#0B0C0F` bold label, arrow pinned 24pt from the right edge
- SF Pro Rounded bold headlines, centred on sheets, left-aligned on working screens
- Style tiles: artwork dimmed by a black scrim with a centred bold label; selection = 2.5pt white border + white check badge

## 2. Color Palette & Roles

### Chrome
- **Canvas** `#08090B` — every screen background, and the fade under the floating CTA.
- **Sheet** `#101216` — bottom sheets and the stats hero card; always paired with the indigo glow.
- **Surface** `#181B21` — prompt card, option cards, tiles, header capsules.
- **Surface-hi** `#252A33` — chips inside cards, inactive bars, ring track, the square secondary button.
- **Hairline** white 8% at 0.5pt — card edges, row separators, unselected tile borders.

### Text
- **Ink** `#FFFFFF` — headlines, values, selected labels.
- **Secondary** `#A7ADB8` — supporting lines, descriptions, units.
- **Tertiary** `#6B717C` — legal copy, counters, inactive axis labels.

### Action & accent
- **CTA** `#FFFFFF` fill with **CTA-ink** `#0B0C0F`. White is the action colour; nothing else in the chrome is a solid white block.
- **Spectrum** `#2FD4FF → #8B7BFF → #FF5FC8`: eyebrow wordmark, hero figure, today's bar, the credits ring, the leading share bar, the tiny bolt/sparkle glyphs. Never a button fill, never body copy.
- **Scrim** black 34% over unselected style tiles, 18% over the selected one; black 45% behind chips.

Contrast: Ink on Canvas ≈20:1; Secondary on Sheet ≈8:1. Tertiary is for non-interactive metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro Rounded | 64pt | 700 | −1.5 | Hero stat numeral, spectrum-filled |
| Screen Title | SF Pro Rounded | 32pt | 700 | −0.4 | Left-aligned title on working screens |
| Display | SF Pro Rounded | 31pt | 700 | −0.4 | Centred sheet headline, one line |
| Title | SF Pro Rounded | 27pt | 700 | −0.3 | Clip title on the detail sheet |
| Section | SF Pro Rounded | 19pt | 600 | 0 | Group heads, with a 15pt secondary trailing link |
| CTA | SF Pro Rounded | 18pt | 700 | 0 | White button label |
| Prompt / Tile | SF Pro Rounded | 17pt | 500 / 700 | 0 | Prompt text; centred style label |
| Chip | SF Pro Rounded | 11.5pt | 600 | 0 | Duration and style chips on footage |

Principles: bold is the default voice; regular weight is only for sentences. Uppercase appears only in the eyebrow and the speed capsule. All numerals in rows, bars and timers use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Quadrant mosaic**: two rows of two equal tiles, 2pt canvas-coloured seams, fills all space above the sheet. Each tile carries a 22pt chip (`Style · 0:12`) 12pt from its lower-left corner.
- **Sheet**: uneven rounded rectangle, 38pt top corners, 0 bottom; pulled up 38pt over the media. Content padding 24pt; headline starts 30pt below the edge. A 38×5pt white-22% grabber appears only on draggable sheets.
- **White CTA**: 62pt (64pt on cover), 20pt continuous radius, label centred, 18pt semibold `arrow.right` pinned right. No shadow, no gradient.
- **Prompt card**: Surface, 24pt radius, 18pt padding; tertiary label, 17pt medium prompt, then a row of 30pt Surface-hi capsules (ratio, length, spectrum "Enhance") and a right-aligned counter.
- **Style tile**: 128×140pt, 18pt radius, artwork + scrim + centred label with a soft black text shadow. The row bleeds off the right edge only — it is clipped to the screen width and never widens the page.
- **Controls on footage**: 34–40pt glass circles (black 42%, 0.5pt white-14% ring) and 22pt black-45% chips only.
- **Square secondary**: 62×62pt Surface-hi, 20pt radius, sits left of the CTA with a 10pt gap.

## 5. Layout, Spacing & Rhythm

- Cover and detail split vertically: media takes whatever the sheet leaves, so the sheet is always content-sized and never scrolls.
- The floating CTA sits 6pt above the home-indicator inset with a 44pt canvas fade above it; content may run underneath and dissolve.

## 6. Data, Media & Interactive States

- **Bars**: seven columns, 10pt gaps, 10pt radius, max height 72pt. Inactive = Surface-hi; the current day = spectrum top-down. Value above, weekday below, both tertiary unless current (ink, bold).
- **Ring**: 54pt, 7pt stroke, Surface-hi track, spectrum angular arc with round caps, small white sparkle centred.
- **Player**: black 35%→0→50% vertical scrim over the artwork, 74pt glass play button, white scrubber (12pt thumb) on a white-26% track, timecodes at 12.5pt semibold.

## 7. Do's & Don'ts

**Do**
- Let footage touch three screen edges and tuck under the sheet's rounded corners.
- Keep exactly one white CTA per screen and pin its arrow to the right.
- Spend the spectrum once per screen, on the thing you most want read.
- Put a dark capsule chip or glass circle behind anything that sits on footage.

**Don't**
- Don't tint surfaces or buttons with the spectrum; chrome stays black, grey and white.
- Don't round the outer corners of the mosaic or add margins around it.
- Don't add shadows to cards — depth comes from the sheet overlap and the glow.
