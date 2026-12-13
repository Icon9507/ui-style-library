---
version: alpha
name: Glass Trinket
description: "A sweet, airy iOS style for a widget and lock-screen studio: a pastel aurora (sky, lilac, blush, butter) that melts into pure white, frosted glass tiles outlined in white and filled with white line doodles, SF Pro Rounded everywhere, a yellow highlighter stroke under one headline word, and a single aqua capsule button with ink text. Coral-pink is the charm colour: it marks 'Free', 'today' and the lock-screen clock."
colors:
  primary: "#74E4EE"
  accent: "#FF4D7A"
  light:
    canvas: "#FFFFFF"
    surface: "#FFFFFF"
    well: "#F3F6F9"
    hairline: "#E6EBF0"
    ink: "#14202B"
    text: "#33414D"
    secondary: "#7C8894"
    tertiary: "#B3BCC5"
    aqua: "#74E4EE"
    coral: "#FF4D7A"
    marker: "#FFE66B"
    aurora-sky: "#A9DCFF"
    aurora-lilac: "#C9BBFF"
    aurora-blush: "#FFC7DD"
    aurora-butter: "#FFF1B5"
    glass-fill: "rgba(255,255,255,0.30)"
    glass-stroke: "rgba(255,255,255,0.90)"
  dark:
    canvas: "#10161D"
    surface: "#1A222B"
    well: "#232D38"
    hairline: "#2C3743"
    ink: "#F3F7FA"
    text: "#D5DDE4"
    secondary: "#93A0AC"
    tertiary: "#5D6975"
    aqua: "#74E4EE"
    coral: "#FF6A90"
    marker: "#8A7A1F"
    aurora-sky: "#27456B"
    aurora-lilac: "#45397A"
    aurora-blush: "#6B2F4E"
    aurora-butter: "#5C5226"
    glass-fill: "rgba(255,255,255,0.10)"
    glass-stroke: "rgba(255,255,255,0.45)"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 31px, fontWeight: 700, lineHeight: 1.1, letterSpacing: 0px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 62px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0px }
  clock: { fontFamily: SF Pro Rounded, fontSize: 88px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0px }
  title: { fontFamily: SF Pro Rounded, fontSize: 27px, fontWeight: 700, lineHeight: 1.15 }
  section: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  button: { fontFamily: SF Pro Rounded, fontSize: 20px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro Rounded, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 13.5px, fontWeight: 500, lineHeight: 1.3 }
  tab: { fontFamily: SF Pro Rounded, fontSize: 14px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  glass-tile: 22px
  card: 28px
  banner: 30px
  stage: 36px
  orb: 9999px
  button: 9999px
  tab-capsule: 9999px
spacing:
  margin: 20px
  card-padding: 16px
  grid-gap: 14px
  section-gap: 22px
  button-height: 60px
  tab-height: 62px
---

# Design System: Glass Trinket (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed mode.

## 1. Visual Theme & Atmosphere

Glass Trinket looks like a tray of sea-glass charms laid on a sunrise. The top of every screen is a **pastel aurora** — sky `#A9DCFF`, lilac `#C9BBFF`, blush `#FFC7DD` and butter `#FFF1B5` blended diagonally, with three large blurred blooms of aqua, blush and butter on top — and it always **melts into pure white** somewhere between a third and two thirds down the screen.

On the aurora float **glass trinkets**: rounded tiles and perfect circles filled with 22–30% white, outlined with a crisp 1.2–1.4pt white stroke, and carrying only white glyphs — a heart inside a sound wave, a ribbon bow, a day counter, a tiny calendar, a bunny. They are never shadowed or coloured.

The voice is soft and round. Every piece of type is **SF Pro Rounded**. One word in each headline sits on a **yellow highlighter stroke** (`#FFE66B`), as if marked by hand. There is exactly one primary action per screen: an **aqua capsule** (`#74E4EE`) with ink text and a small chevron pinned to its right edge. **Coral-pink** is the charm colour — the lock-screen clock, the "Free" sticker, the today bar.

**Key Characteristics:**
- Aurora top that fades to `#FFFFFF`; never a flat colour background, never grey
- Glass tiles: white 22–30% fill, 1.2pt white 90% stroke, 22pt continuous radius, white line doodles only
- SF Pro Rounded in bold/heavy for headlines and numerals; ink `#14202B`, never pure black
- Yellow marker stroke under one headline word (30% of cap height, capsule ends)
- Aqua capsule CTA, 60pt tall, ink label, chevron right, aqua glow shadow
- Floating white tab capsule; selected tab is an aqua pill with icon + label

## 2. Color Palette & Roles

### Ink & reading
- **Ink** `#14202B`: headlines, button labels, selected chip fill, phone bezel.
- **Text** `#33414D`: paragraph copy under headlines.
- **Secondary** `#7C8894`: metadata, creator line, axis labels.

### Action & charm
- **Aqua** `#74E4EE` (gradient to `#8DEBF2`): the one primary capsule, selected tab pill, chart bars, progress ring. Label on aqua is always Ink (contrast 11.6:1).
- **Teal** `#3DBDB5`: text links ("See all"), positive deltas, the active page-dot.
- **Coral** `#FF4D7A`: Free label, today's bar, sticker check, minus badge glyph.
- **Pink** `#FF8FB4`: lock-screen clock and charm glyphs, selected swatch ring, hearts.
- **Marker** `#FFE66B`: highlighter stroke only. Never text, never a fill for controls.

### Surfaces
- **Canvas / Surface** `#FFFFFF`; cards carry a 1pt `#E6EBF0` hairline and shadow `#6C7FA8 10% / r18 / y8`.
- **Well** `#F3F6F9`: bar tracks, ring track, unselected segments.
- **Glass**: white 30% fill + white 90% stroke on aurora; white 55% + white 100% stroke for chrome buttons and chips.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Clock | SF Pro Rounded | 88pt | 800 | Lock-screen time, always Pink |
| Figure | SF Pro Rounded | 62pt | 800 | Hero numeral on a gradient card, white |
| Display | SF Pro Rounded | 31pt | 700 | Screen titles; second word marker-underlined |
| Title | SF Pro Rounded | 27–29pt | 700 | Cover and detail headline |
| Section | SF Pro Rounded | 19pt | 700 | "Trending this week" |
| Button | SF Pro Rounded | 20pt | 600 | Aqua capsule label |
| Body | SF Pro Rounded | 15.5pt | 400 | Centered two-line pitch, line spacing +3 |
| Meta | SF Pro Rounded | 13.5pt | 500 | Date line, creator, counts |

Principles: sentence case; no all-caps except the stacked `LO / VE` charm (weight 900, tracking 18% of size). Numerals in rows use `.monospacedDigit()`. Never mix in a serif or a monospace.

## 4. Component & Surface Craft

- **Glass tile / orb**: 64pt tall. Orbs are 64pt circles; tiles are 156–168pt wide with 22pt radius. Glyphs 25–28pt, white. Rows use 12pt gaps and are centre-aligned then clipped, so the outermost shapes are cut by the screen edge. Overflowing rows (trinkets, filter chips) clip inside the screen width and must never widen the page.
- **Phone**: 318pt wide, Ink bezel 8pt, outer radius 54pt, inner 46pt, 96×29 black island. Wallpaper is butter→blush→lilac. Bottom 96pt dissolves into white with a linear fade — the phone never shows its lower edge.
- **Edit tray**: 372×100, glass 42% with a 2.2pt white stroke, 26pt radius, soft pink shadow. Inside: one flexible tile plus two 80pt tiles, white 92%, 18pt radius, each with a 24pt white minus badge (pink ring, coral glyph) hanging off the top-left corner by 8pt.
- **Aqua capsule**: 60pt, 28pt side margins, shadow `#4FD3E2 35% / r16 / y8`. Chevron 15pt bold at 24pt from the right, Ink 65%.
- **Featured banner**: 176pt tall, 30pt radius, blush→butter→lilac; copy column on the left with 16pt vertical padding, a tilted (8°) mini phone overlaid top-right and cropped by the banner's lower edge.
- **Free sticker**: white capsule 44pt, coral check 21pt + heavy "Free", rotated 7°, overlapping the stage's top-right corner.
- **Tab capsule**: white 94%, 6pt inner padding, 50pt items; shadow `#6C7FA8 20% / r22 / y10`.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; CTA margin 28pt; grid and card gap 14pt; section gap 22pt.
- Aurora-to-white fade: cover 42%→63% of screen height, detail 36%→60%, feed 4%→36%, stats 2%→30%. The more a screen is about reading, the earlier it turns white.
- The CTA sits 10pt above the home-indicator safe area; tabbed screens reserve 120pt bottom inset.

## 6. Data, Media & Interactive States

- **Streak hero**: sky→lilac→pink gradient card with white 62pt numeral, a glass orb bow, and seven 30pt day orbs — past days are glass with a white check, today is solid white with a coral heart.
- **Ring**: 8pt aqua stroke on an 8pt Well track, round cap, heavy numeral centred.
- **Bars**: 22pt-wide capsules on full-height Well tracks; aqua gradient (`#A6F0F5`→`#74E4EE`); today's bar is pink→coral with its value in coral. Value labels sit above each bar, weekday below.
- **Selected**: segments gain an aqua 35% fill and 1.6pt aqua-deep stroke; swatches gain a 2pt ring 5pt outside the dot.

## 7. Do's & Don'ts

**Do**
- Let the aurora fade completely to white before any long text or the CTA.
- Keep trinkets white-on-glass; let the background supply all the colour.
- Use the marker stroke on exactly one word per headline.
- Keep one aqua capsule per screen and give it room — 28pt margins, nothing beside it.

**Don't**
- Don't use pure black, grey canvases or dark cards in the light theme.
- Don't put shadows on glass tiles or strokes darker than white on the aurora.
- Don't colour the CTA label white — it is always Ink on aqua.
- Don't introduce square corners, system `List` styling, or a non-rounded typeface.
