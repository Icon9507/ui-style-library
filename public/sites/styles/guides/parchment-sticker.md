---
version: alpha
name: Parchment Sticker
description: "A warm, storybook iOS style: a flat parchment canvas, engraved small-caps serif headlines in espresso ink with a single oxblood word, bookish serif body copy, and die-cut sticker illustrations — books, an open storybook, a lantern mascot — each wrapped in a pale mint-white outline with a soft brown drop shadow and a scatter of sky-blue four-point sparkles. Actions are one wide espresso slab button and one translucent hairline 'ghost' slab; progress is always thin segmented ink bars."
colors:
  primary: "#1E150C"
  accent: "#7C1F2C"
  light:
    canvas: "#F3EAD6"
    surface: "#FAF4E3"
    well: "#E7DCC3"
    bar: "#EEE4CD"
    hairline: "#D6CBB3"
    ink: "#1E150C"
    text: "#3D3226"
    secondary: "#6B5F4E"
    tertiary: "#A69A82"
    oxblood: "#7C1F2C"
    sticker-outline: "#F1F9E6"
    sparkle: "#4BA6DE"
    beam: "#FFE28A"
    lantern-amber: "#F4AE3D"
    lantern-teal: "#1F6B70"
    cover-coal: "#27211B"
    cover-navy: "#1F3C70"
    cover-maroon: "#7A2230"
    cover-saddle: "#8A5A2B"
    cover-gold: "#E8CE8A"
  dark:
    canvas: "#17120C"
    surface: "#211A12"
    well: "#2C241A"
    bar: "#261F16"
    hairline: "#3B3124"
    ink: "#F5ECD9"
    text: "#E0D5BF"
    secondary: "#A99D87"
    tertiary: "#73695A"
    oxblood: "#D0707C"
typography:
  display: { fontFamily: New York, fontSize: 36px, fontWeight: 700, lineHeight: 1.12, letterSpacing: 0px, fontFeature: small-caps }
  title: { fontFamily: New York, fontSize: 30px, fontWeight: 700, lineHeight: 1.12, letterSpacing: 0px, fontFeature: small-caps }
  card-title: { fontFamily: New York, fontSize: 19px, fontWeight: 700, lineHeight: 1.18, letterSpacing: 0px, fontFeature: small-caps }
  eyebrow: { fontFamily: New York, fontSize: 12px, fontWeight: 700, lineHeight: 1.2, letterSpacing: 2.2px, fontFeature: small-caps }
  figure: { fontFamily: New York, fontSize: 58px, fontWeight: 700, lineHeight: 1.0 }
  row-title: { fontFamily: New York, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: New York, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: New York, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  source: { fontFamily: New York, fontSize: 11.5px, fontWeight: 400, lineHeight: 1.3 }
  button: { fontFamily: SF Pro Rounded, fontSize: 19px, fontWeight: 500, lineHeight: 1.0 }
  wordmark: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.8px }
  tab: { fontFamily: New York, fontSize: 11.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.5px, fontFeature: small-caps }
rounded:
  button: 14px
  card: 18px
  tab-bar: 20px
  part-badge: 10px
  book: 5px
  chip: 9999px
  icon-button: 9999px
  segment: 9999px
spacing:
  margin: 22px
  card-padding: 16px
  card-gap: 12px
  section-gap: 22px
  button-height: 54px
  ghost-height: 50px
  segment-height: 3px
  sticker-outline: 6px
  tab-height: 66px
---

# Design System: Parchment Sticker (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: **Lorewick**, a fireside app for watching short animated retellings of myths, fables and epics.

## 1. Visual Theme & Atmosphere

Parchment Sticker feels like the title page of an old illustrated book that someone has decorated with fresh vinyl stickers. The whole screen is one flat sheet of warm parchment (`#F3EAD6`) — no gradients, no photographs, no glass. Type is set as if engraved: **small-caps serif** in near-black espresso ink (`#1E150C`), centred on onboarding screens and left-aligned on working screens, with exactly **one word per headline dipped in oxblood** (`#7C1F2C`).

The signature move is the **die-cut sticker**. Every illustration — a tilted hardback with a gilt title, an open storybook, the lantern mascot "Wick" — is a flat, friendly drawing wrapped in a 6pt pale mint-white outline (`#F1F9E6`) and lifted by one soft brown shadow. Stickers float freely on the parchment at ±8–14° tilts, with small **sky-blue four-point sparkles** (`#4BA6DE`) scattered between them. Hero moments add a soft yellow **light beam** fading down from the top.

Chrome is heavy and plain against this softness: one wide **espresso slab button**, its translucent hairline **ghost** sibling, and progress shown only as thin ink segments.

**Key Characteristics:**
- Flat parchment canvas `#F3EAD6`; cards are barely lighter `#FAF4E3` with a 1pt ink-14% hairline, no shadow
- Small-caps New York Bold headlines (lowercase = capitals at 79% size) with one oxblood `#7C1F2C` word
- Die-cut stickers: 6pt `#F1F9E6` outline + shadow `#5A3E14 20% / r9 / y7`
- Sky-blue four-point sparkles, 8–20pt, 4–8 per illustration
- Espresso slab button: 54pt tall, 14pt radius, cream rounded-sans label
- Ghost surfaces: ink 5% fill + ink 24% 1pt stroke (skip button, chips, icon circles, tab bar)
- Segmented progress: 3pt capsules, ink = done, oxblood = current, ink 16% = remaining

## 2. Color Palette & Roles

### Ink & action
- **Ink** `#1E150C`: headlines, primary button fill, chart bars, completed segments, selected chip.
- **Text** `#3D3226`: body paragraphs.
- **Secondary** `#6B5F4E`: metadata, units, row subtitles.
- **Tertiary** `#A69A82`: source footnotes, inactive tab, future-day labels.
- **Oxblood** `#7C1F2C`: the accent word, the leading statistic in a paragraph, today's bar, the current segment, the "now playing" badge. Never a button fill.

### Surfaces
- **Canvas** `#F3EAD6` — the only page colour.
- **Surface** `#FAF4E3` — cards. **Well** `#E7DCC3` / illustration bay `#EFE3C8` — the band behind a card's artwork.
- **Bar** `#EEE4CD` — floating tab bar.
- **Hairline** — Ink at 14% on cards and separators; Ink at 22–26% on ghost controls.

### Sticker palette (illustration only)
- Outline `#F1F9E6`; sparkle `#4BA6DE`; beam `#FFE28A`.
- Lantern amber `#F4AE3D` + teal `#1F6B70`; book cloths coal, navy, maroon, saddle with gilt `#E8CE8A` lettering.
- These hues never leave the illustrations — UI controls stay ink, parchment and oxblood.

Contrast: Ink on Canvas 15.6:1; Text on Canvas 10.4:1; Oxblood on Canvas 8.6:1; Secondary on Surface 5.6:1. Tertiary is for footnotes only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | New York small caps | 36pt | 700 | 0 | Cover headline, 2 centred lines |
| Title | New York small caps | 30pt | 700 | 0 | Screen greeting / detail title |
| Card Title | New York small caps | 19pt | 700 | 0 | Featured tale, section heads (15–18pt) |
| Eyebrow | New York small caps | 12–14.5pt | 700 | +1.2 to +2.2 | Spaced line above or below a headline |
| Figure | New York | 58 / 32pt | 700 | 0 | Streak and tile numerals |
| Row Title | New York | 16.5pt | 600 | 0 | List rows, part names |
| Body | New York | 15.5pt | 400 | 0 | Synopsis, line spacing +3 |
| Button | SF Pro Rounded | 19pt | 500 | 0 | Slab button label |

Principles: headlines are always small caps and never italic; the big initial capitals do the rhythm, so tracking stays at zero on large sizes and opens up only on eyebrows. Body is a regular-weight serif — the UI has no sans except the button label and wordmark.

## 4. Component & Surface Craft

- **Slab button**: full width, 54pt, 14pt continuous radius, Ink fill, cream `#FBF4E3` label in SF Rounded 19 Medium, optional 15pt glyph. One per screen.
- **Ghost slab / ghost controls**: Ink 5% fill + Ink 24–26% 1pt stroke. Used for the secondary button (50pt, small-caps label), 40pt circular icon buttons, 32pt capsule chips and the streak pill.
- **Book sticker**: 1 : 1.32 rectangle, 7% radius; page-edge layer offset 3.5% right / 4% down; spine shade (black 24%, 9% width); thin gilt inner frame; gilt serif title, 2 lines. Outline 8.5% of width in `#F1F9E6`. Tilt ±4–14°.
- **Lantern mascot**: ring handle, teal cap and base, amber glass body with white eyes, cheek blush, smile and an oxblood flame emblem; one arm raised.
- **Card**: Surface fill, 18pt radius, 1pt hairline, 16pt padding, no shadow. A featured card has a 132pt illustration bay on top, a hairline, then text + a 50pt espresso play square.
- **Tab bar**: floating ghost bar, 20pt radius, 20pt side margins, 4 items; selected = Ink glyph + small-caps label + 18×3pt oxblood underline. Canvas fades up behind it.

## 5. Layout, Spacing & Rhythm

- Screen margin 22pt; card gap 12pt; section gap 22pt; card padding 16pt.
- Cover: logo top-left, illustration in the upper 45%, centred two-line headline, one-line source, slab button.
- Working screens: left-aligned small-caps title with a spaced eyebrow directly beneath (5pt gap).
- Detail: segmented progress at the very top, icon circles, 204pt illustration, centred title, left-aligned body, slab button pinned to the bottom.
- Leave at least 120pt of bottom padding under scrolling content for the tab bar.
- A horizontal chip row must fit inside the 22pt page margins (11pt chip padding, 7pt gaps); never let it widen the page.
- Size the last card on a screen so it ends above the tab bar's fade rather than being cut mid-row.

## 6. Data, Media & Interactive States

- **Segmented progress**: 3pt capsules with 3–8pt gaps. Done = Ink, current = Oxblood, remaining = Ink 16%. Used for story parts, episode progress and collection completion (12 segments).
- **Bar chart**: 22pt-wide bars, 5pt radius, Ink; today's bar Oxblood. Value above each bar in serif 11.5 semibold on a Surface-coloured backing so the goal line never strikes through it; day label below; one dashed Ink-35% goal line; a "Source" footnote under the plot. No gridlines, no axis.
- **Part rows**: 34pt rounded-square roman-numeral badge — ghost for watched/upcoming, solid Oxblood for the playing part with a "NOW PLAYING" small-caps tag.
- **Pressed**: slab scales to 0.98; ghost fill deepens to Ink 9%. **Selected chip**: solid Ink with cream text.

## 7. Do's & Don'ts

**Do**
- Give every illustration the pale die-cut outline and the same single soft shadow.
- Colour exactly one word (or one figure) per headline or paragraph in oxblood.
- Cite a small "Source: …" line under statistics and charts.
- Keep controls monochrome: ink, parchment, hairline.

**Don't**
- Don't use photographs, gradients on the canvas, glass blur or drop-shadowed cards.
- Don't set headlines in mixed case, italics or a sans face.
- Don't use sticker hues (blue, amber, teal) for buttons, text or chart bars.
- Don't use progress rings or continuous sliders — progress is always segmented.
