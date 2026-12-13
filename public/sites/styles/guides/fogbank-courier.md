---
version: alpha
name: Fogbank Courier
description: "A broadsheet-calm iOS news style: fog-white canvas between white chrome bands, heavy serif headlines in near-black ink, and a signature stack of three shrinking alert slips fanned down an ink-outlined device over a pale sky wash. Ink capsules, underlined links, one red live dot."
colors:
  primary: "#1E1E1E"
  accent: "#D5E7F1"
  light:
    canvas: "#F5F7F6"
    surface: "#FFFFFF"
    slip: "#F3F4F3"
    sky: "#D5E7F1"
    sky-deep: "#A9CBDD"
    hairline: "#DADEDC"
    rule: "#B9BEBC"
    ink: "#1E1E1E"
    text: "#2C2D2D"
    secondary: "#636766"
    tertiary: "#9A9F9D"
    signal: "#B3261E"
  dark:
    canvas: "#121414"
    surface: "#1A1C1C"
    slip: "#262929"
    sky: "#22343E"
    sky-deep: "#3F6377"
    hairline: "#2E3231"
    rule: "#444948"
    ink: "#F1F3F2"
    text: "#DDE0DF"
    secondary: "#9BA09E"
    tertiary: "#6A6F6D"
    signal: "#E5645C"
typography:
  masthead: { fontFamily: New York, fontSize: 23px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.6px }
  display: { fontFamily: New York, fontSize: 31px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.5px }
  figure: { fontFamily: New York, fontSize: 46px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.4px }
  headline: { fontFamily: New York, fontSize: 27px, fontWeight: 700, lineHeight: 1.14, letterSpacing: -0.5px }
  row-title: { fontFamily: New York, fontSize: 18.5px, fontWeight: 600, lineHeight: 1.2, letterSpacing: -0.2px }
  article: { fontFamily: New York, fontSize: 17.5px, fontWeight: 400, lineHeight: 1.5 }
  pull-quote: { fontFamily: New York, fontSize: 23px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.3px }
  pill: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 500, lineHeight: 1.0 }
  kicker: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 1.1px }
rounded:
  plate: 3px
  tile: 0px
  slip: 10px
  device: 34px
  pill: 9999px
spacing:
  margin: 16px
  masthead-height: 52px
  pill-height: 50px
  slip-overlap: 8px
  slip-step: 13%
  row-padding: 16px
  section-gap: 28px
---

# Design System: Fogbank Courier (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Fogbank Courier looks like a morning paper read in clear, flat daylight. The page is a cool fog-white (`#F5F7F6`) sandwiched between two pure white bands: the masthead at the top and the action or tab band at the bottom, each closed off by a 0.5pt hairline. That sandwich is the whole chrome: no floating cards, no gradients, no tinted navigation.

The signature is **the slip stack**: three notification slips fanned downwards, each 13% smaller than the one above and tucked 8pt beneath it, with a soft drop shadow. On the cover they sit over the top half of an ink-outlined phone whose screen is washed in pale sky blue (`#D5E7F1`), the device cut off by a single ink baseline. The stack says the product's promise without words: a few things, in order. It reappears small in the feed's "While you were away" band.

**Key Characteristics:**
- Fog-white canvas `#F5F7F6` between white masthead and white bottom band, each edged with a 0.5pt `#DADEDC` hairline
- Centred serif masthead: roman word, 5pt ink diamond, italic word
- Heavy serif headlines, centred on the cover, left-aligned everywhere else
- Slip stack: 3 slips, scale 1.0 / 0.87 / 0.74, 8pt overlap, shadow `black 16% / r9 / y5`
- Ink device outline (34pt top corners, 8pt bezel) with sky wash screen, sliced by a 1.2pt ink baseline wider than the device
- Ink capsules, 50pt tall: solid ink with white label, or white with a 1.2pt ink outline
- "OR" divider: two 0.8pt rules either side of a small tracked label
- One red live dot (`#B3261E`) per screen at most

## 2. Color Palette & Roles

### Ink
- **Ink** `#1E1E1E`: masthead, headlines, solid pill, outlined pill stroke, device bezel, selected tab, the peak bar in a chart, emphasis rules.
- **Text** `#2C2D2D`: article body and slip copy.
- **Secondary** `#636766`: standfirsts, kickers, price lines, unselected section names.
- **Tertiary** `#9A9F9D`: timestamps, read times, captions, unselected tabs.

### Surfaces
- **Canvas** `#F5F7F6`: the reading field.
- **Surface** `#FFFFFF`: masthead band, bottom band, stat tiles, outlined pill fill.
- **Slip** `#F3F4F3`: alert slips, with a 0.5pt white inner edge.
- **Hairline** `#DADEDC` (0.5pt) for band edges and row separators; **Rule** `#B9BEBC` (0.8pt) for the OR divider.

### Sky wash (the only tint)
- **Sky** `#D5E7F1`: device screen, briefing band (at 55%), delta capsule, byline avatar.
- **Sky deep** `#A9CBDD`: ordinary chart bars and share bars.

### Signal
- **Signal red** `#B3261E`: a 7pt dot and its "LIVE" kicker. Never a fill, never a button.

Contrast: Ink on Canvas 15.6:1; Secondary on Canvas 5.6:1. Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Masthead | New York | 23pt (19 compact) | 800 | −0.6 | Product name, second word italic |
| Display | New York | 31pt | 700 | −0.5 | Cover promise, stats title |
| Figure | New York | 46pt / 38pt | 700 | −1.4 / −1.0 | Hero and tile numerals |
| Headline | New York | 27–30pt | 700 | −0.5 | Lead story, article title |
| Pull quote | New York | 23pt | 700 italic | −0.3 | One per article |
| Row title | New York | 18.5pt | 600 | −0.2 | Story rows |
| Article | New York | 17.5pt | 400 | 0 | Body, 5pt extra leading |
| Pill | SF Pro | 18pt | 500 | 0 | Button labels |
| Slip | SF Pro | 15pt | 600 / 400 | 0 | Sender name / alert text |
| Kicker | SF Pro | 11.5pt | 600 | +1.1 | Uppercase section labels |
| Meta | SF Pro | 13pt | 400 | 0 | Bylines, read times |

Principles: serif carries the journalism, sans carries the machine. Uppercase only for kickers and "OR". Chart numerals use `.monospacedDigit()`. Drop caps are 62pt serif bold.

## 4. Component & Surface Craft

- **Masthead band**: white, 52pt, wordmark centred, optional plain glyph or "Skip ›" at the edges, hairline below. No large titles, no blur.
- **Alert slip**: `#F3F4F3`, 10pt continuous radius, 11pt / 10pt padding. Left: 44pt ink emblem (9pt radius, white ring, italic serif initial). Right: sender in SF 600 with a tertiary timestamp opposite, then two lines of alert text.
- **Slip stack**: `VStack(spacing: −8)`; each slip scales type, padding and width by 1 − 0.13·index; higher slips have higher z-order.
- **Device stage**: 274×196pt ink shape with 34pt top corners, sky screen inset 8pt, slips starting 16pt from the top; a 306pt ink baseline closes it.
- **Ink pill**: full capsule, 50pt, edge-to-edge inside 16pt margins. Solid for the main action, outlined for the alternative; an optional 15pt glyph sits left of the label.
- **Story row**: kicker, serif row title, meta on the left; 96pt square plate (3pt radius) on the right; 16pt vertical padding; hairline between rows.
- **Stat tile**: white, square corners, 0.5pt hairline, 16pt padding: kicker, serif figure with sans unit, one note line.
- **Tab bar**: white band; the selected tab gets a 28×2pt ink rule above a filled glyph; others are tertiary outlines.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt throughout; imagery runs full bleed.
- Cover: masthead → flexible gap → centred display → device stage → serif subcopy → bottom band. Gaps flex equally so the stage sits at the optical centre.
- Feed: section rail (22pt between names, 2pt ink underline on the current one) → date line → full-bleed lead plate 206pt → headline block → sky briefing band → rows.
- Section headings in data screens sit on a full-width 0.5pt **ink** rule, like a newspaper column head.

## 6. Data, Media & Interactive States

- **Bars**: square-cornered, 22pt wide, sky-deep; the day being discussed is ink. Value above, weekday below; an ink baseline closes the chart.
- **Share bars**: 8pt tall, hairline track, scaled to the largest share; the leader is ink, the rest sky-deep; percentage right-aligned in monospaced digits.
- **Deltas**: ink text with an up-right arrow in a sky capsule; no green or red.
- **Plates**: flat Canvas illustrations — harbour, skyline, field, colonnade — in sky, slate, ink and white, used wherever a photograph would go. Captions in 12pt tertiary.
- **Live**: red dot plus red kicker; nothing else changes.
- **Selected**: ink colour and a 2pt ink rule; never a tinted background.

## 7. Do's & Don'ts

**Do**
- Keep the white–fog–white band sandwich on every screen.
- Show the slip stack as exactly three slips, largest on top.
- Set every headline, figure and quote in the serif; keep controls in the sans.
- Underline links and keep them ink.
- Let images and tiles stay square-cornered.

**Don't**
- Don't introduce a brand colour; sky blue is a wash, not an accent for text or buttons.
- Don't round cards or add shadows to anything except slips.
- Don't use more than one solid ink pill per screen.
- Don't use blackletter or any ornamental masthead face — the wordmark is plain heavy serif with a diamond.
- Don't colour-code data with green and red.
