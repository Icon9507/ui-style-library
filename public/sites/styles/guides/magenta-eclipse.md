---
version: alpha
name: Magenta Eclipse
description: "A release-night iOS style for sneaker drops: true-black canvas, near-black cards held by 1pt graphite hairlines, headlines in extended heavy SF Pro, and a single white pill for the one action that matters. Colour is rationed — mint for money, yellow bolts for live, and one 'eclipse' wallpaper of overlapping violet and magenta-coral discs that appears once per flow as the hero."
colors:
  primary: "#FFFFFF"
  accent: "#FF3F8E"
  dark:
    canvas: "#000000"
    surface: "#0C0C0E"
    raised: "#17171A"
    field: "#1F1F23"
    hairline: "#26262B"
    hairline-soft: "#1A1A1E"
    ink: "#FFFFFF"
    text: "#E9E9EE"
    secondary: "#9A9AA3"
    tertiary: "#5E5E67"
    mint: "#3EDB8A"
    bolt: "#FFD23F"
    magenta: "#FF3F8E"
    coral: "#FF6A5C"
    violet: "#7A4DFF"
    indigo: "#2B1E6B"
    night: "#0B0A1C"
    glass: "#1B1730"
typography:
  display: { fontFamily: SF Pro Expanded, fontSize: 31px, fontWeight: 800, lineHeight: 1.08, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro Expanded, fontSize: 38px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1px }
  title: { fontFamily: SF Pro Expanded, fontSize: 23px, fontWeight: 800, lineHeight: 1.15, letterSpacing: -0.3px }
  section: { fontFamily: SF Pro Expanded, fontSize: 16px, fontWeight: 600, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro Expanded, fontSize: 12.5px, fontWeight: 600, lineHeight: 1.2 }
  wordmark: { fontFamily: SF Pro Expanded, fontSize: 15px, fontWeight: 900, lineHeight: 1.0, letterSpacing: 1.6px }
  pill: { fontFamily: SF Pro Expanded, fontSize: 15.5px, fontWeight: 700, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  alert: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  value: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.2 }
  eyebrow: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 400, lineHeight: 1.2 }
  label: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 400, lineHeight: 1.2 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  field: 12px
  tile: 12px
  banner: 14px
  pill: 16px
  card: 18px
  hero: 24px
  stage: 34px
  capsule: 9999px
spacing:
  margin: 20px
  card-padding: 14px
  row-padding: 11px
  card-gap: 12px
  section-gap: 26px
  pill-height: 56px
  field-height: 46px
  segment-bar: 4px
---

# Design System: Magenta Eclipse (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Magenta Eclipse is the feeling of a phone lighting up at 9:59 on release morning. The canvas is **true black** (`#000000`), not charcoal — on OLED the cards seem to float in nothing. Structure comes from **1pt graphite hairlines** (`#26262B`) around near-black cards (`#0C0C0E`); there are no shadows and almost no fills.

The voice is **extended heavy SF Pro**: wide, low letterforms borrowed from shoebox labels. It names things — wordmark, headlines, products, the big figure. Everything that explains is regular-width SF Pro in three greys.

Colour is rationed into three jobs. **Mint** (`#3EDB8A`) means money: resale prices, premiums, upward trend glyphs. **Bolt yellow** (`#FFD23F`) appears only as a pair of lightning glyphs bracketing something live. And the **eclipse** — a violet disc, a coral-to-magenta disc and a night-blue crescent overlapping on `#0B0A1C` — is the single piece of theatre: the cover's stage and the detail hero, never a background for lists.

**Key Characteristics:**
- True-black canvas; cards `#0C0C0E` with 1pt `#26262B` hairline, 18pt continuous radius, zero shadow
- Extended heavy SF Pro (`.width(.expanded)`, weight 800) for names, titles and figures; standard SF Pro for the rest
- One white pill per screen: `#FFFFFF`, 56pt tall, 16pt radius, black extended-bold label
- Eclipse wallpaper (violet `#7A4DFF` → indigo, coral `#FF6A5C` → magenta `#FF3F8E`) used once per flow

## 2. Color Palette & Roles

### Ink & surfaces
- **Canvas** `#000000`: every screen background, tab bar, sticky footers.
- **Surface** `#0C0C0E`: hairline cards and size chips. **Raised** `#17171A`: sneaker tiles. **Field** `#1F1F23`: search field, control troughs, icon buttons, chart tracks.
- **Hairline** `#26262B` (1pt) for card borders and dividers between sections; **Hairline-soft** `#1A1A1E` between rows inside a card.
- **Ink** `#FFFFFF`: headlines, values, the primary pill, selected states.
- **Secondary** `#9A9AA3`: explanatory copy, placeholder text. **Tertiary** `#5E5E67`: micro labels, timestamps, idle tabs.

### Signal colours
- **Mint** `#3EDB8A`: resale price, premium %, trend arrows, the chart line, the "real time" dot.
- **Bolt** `#FFD23F`: lightning glyphs only. Never text, never a fill.
- **Magenta** `#FF3F8E`: urgent countdowns ("Closes in 28m"), live raffle tag, personalised-reason labels.

### Eclipse
- Base `#0B0A1C`; violet disc `#7A4DFF → #2B1E6B` at top-left, 150% of width so it fills both top corners; magenta disc `#FF6A5C → #FF3F8E → #B02A8F`, 86% of width, centre-right; night crescent `#1A1740 → #0B0A1C` rising from bottom-left; a black 0→55% fade over the lower half so content and pagers stay legible.

Contrast: Ink on Canvas 21:1; Secondary on Surface 7.1:1. Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Expanded | 31pt | 800 | −0.6 | Cover promise, two lines, centred |
| Figure | SF Pro Expanded | 38pt | 800 | −1.0 | Season value; monospaced digits |
| Title | SF Pro Expanded | 23–27pt | 800 | −0.3 | "Dropping today", screen titles, product name |
| Section | SF Pro Expanded | 16–18pt | 600–800 | 0 | In-page group heads |
| Row title | SF Pro Expanded | 12.5–13pt | 600 | 0 | Sneaker and retailer names, one line |
| Pill | SF Pro Expanded | 15.5pt | 700 | 0 | Primary action label |
| Value | SF Pro | 12.5pt | 500 | 0 | Micro-stat values, monospaced digits |
| Eyebrow / Label | SF Pro | 12 / 11pt | 400 | 0 | Counts above titles, column labels |

Principles: wide type names things, normal type measures them. Sentence case for headlines; all-caps only for the wordmark and the single nav eyebrow. A small grey eyebrow above a heavy title opens each section.

## 4. Component & Surface Craft

- **Hairline card**: `#0C0C0E`, 18pt continuous radius, 1pt `#26262B` border, 12–16pt padding. Rows inside are separated by 1pt `#1A1A1E` lines and end with a centred text action ("See all releases", SF 14 semibold).
- **Release row**: 71×60 tile (`#17171A`, 12pt radius, hairline) holding the sneaker; to its right a one-line extended name, then four fixed-width micro-stat columns.
- **White pill**: full width minus 20pt margins, 56pt tall, 16pt radius (deliberately not a full capsule). An optional bolt glyph precedes the label. One per screen.
- **Glass alert row** (eclipse only): 36pt black rounded tile with white bolt, 15pt semibold title, 13.5pt body at 86% white, time at 55%.
- **Size chip**: 54pt tall, 12pt radius; size in extended bold, resale in mint beneath; selected chip inverts to white with black text.
- **Tab bar**: black, 1pt top hairline, five filled SF Symbols; active white, idle tertiary. No pill, no tint.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; cards span the full content width. Two-up tiles use a 12pt gutter.
- Row vertical padding 11–13pt; micro-stat columns 46–52pt wide so values align down the list.
- Detail keeps the pill in a sticky black footer with a top hairline; feed and stats use the tab bar instead — never both.

## 6. Data, Media & Interactive States

- **Line chart**: 2.2pt mint stroke with smooth cubic joins, mint 28% → 0% area fill, four dashed `#26262B` gridlines, final point as a 9pt white dot in an 18pt mint halo, inset 9pt from the right edge so the halo is never clipped. Month labels in tertiary below.
- **Ring**: 9pt stroke on a `#1F1F23` track; progress uses the coral → magenta → violet gradient — the one place the eclipse palette enters data. Extended figure centred.
- **Sneaker art**: flat side-profile silhouettes — upper, toe cap, heel counter, eyestay, five laces, twin side bars, midsole, outsole — over a soft black ground ellipse. Pale uppers on dark tiles; no gradients on the shoe.

## 7. Do's & Don'ts

**Do**
- Keep the canvas pure black and let hairlines, not fills, define cards.
- Set every product name and headline in extended SF Pro; keep it to one or two lines.
- Reserve mint for money and bolt yellow for live — and always bracket live messages with two bolts.
- Keep exactly one white pill per screen.

**Don't**
- Don't use shadows, blurs behind cards, or grey canvases; depth comes from black.
- Don't colour buttons — the primary action is white, secondary actions are text.
- Don't use system `List`/`Form` styles, large nav bars, or a tinted tab bar.
