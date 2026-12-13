---
version: alpha
name: Carbon Cornermark
description: "A performance-retail iOS style: fog-white canvas, flat white 8pt cards with no borders, heavy uppercase grotesk headlines, and one signal red that is spent only on the capsule CTA and on the signature — four chamfered corner brackets that frame anything worth wanting. Hero moments flip to woven carbon black with chrome expanded lettering and glossy red brackets. A floating grey tab capsule anchors the bottom."
colors:
  primary: "#141414"
  accent: "#E4002B"
  light:
    canvas: "#F6F6F6"
    surface: "#FFFFFF"
    well: "#EDEDED"
    panel: "#EFEFF0"
    hairline: "#E2E2E2"
    ink: "#141414"
    text: "#2A2A2A"
    secondary: "#6B6B6B"
    tertiary: "#A0A0A0"
    red: "#E4002B"
    red-deep: "#A80018"
    red-glow: "#FF4B55"
    carbon: "#17181B"
    carbon-hi: "#2A2C31"
    steel: "#8D939C"
    dock: "#EEEEEE"
  dark:
    canvas: "#0E0F11"
    surface: "#17181B"
    well: "#232529"
    panel: "#1D1F23"
    hairline: "#2E3035"
    ink: "#F4F4F5"
    text: "#DCDDE0"
    secondary: "#9A9DA3"
    tertiary: "#65686E"
    red: "#F0183F"
    dock: "#202226"
typography:
  chrome: { fontFamily: SF Pro Expanded, fontSize: 37px, fontWeight: 900, lineHeight: 1.0, letterSpacing: 2.2px }
  screen-title: { fontFamily: SF Pro, fontSize: 25px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.4px }
  product-title: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro Condensed, fontSize: 58px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1px }
  section: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 800, lineHeight: 1.2, letterSpacing: -0.2px }
  row-title: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 700, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  cta: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.4px }
  eyebrow: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.9px }
  tab: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 400, lineHeight: 1.0 }
rounded:
  tag: 0px
  card: 8px
  sheet: 14px
  chip: 9999px
  cta: 9999px
  dock: 9999px
spacing:
  margin: 16px
  card-padding: 16px
  card-gap: 10px
  section-gap: 26px
  cta-height: 52px
  dock-height: 66px
  bracket-arm: 18px
  bracket-thickness: 4px
---

# Design System: Carbon Cornermark (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: **Korva**, a fictional performance-gear store with a loyalty tier called Korva Pass.

## 1. Visual Theme & Atmosphere

Carbon Cornermark is a locker-room-clean store: a fog-white canvas (`#F6F6F6`), flat white cards with an 8pt radius and no border or shadow, and black uppercase headlines set heavy enough to feel stamped. It is deliberately quiet so that the two loud things can be loud.

The first is **signal red** (`#E4002B`). It appears as a full-width capsule CTA and almost nowhere else. The second is the signature: **the cornermark** — four chamfered L-shaped brackets that sit at the corners of a rectangle like a camera viewfinder locking onto a target. Small and flat, they frame the membership lockup `[ KORVA ▼ PASS ]`. Large and glossy, they frame a hero.

Hero moments invert the room: the surface turns to **woven carbon** (dark gradient with a 5pt diagonal cross-hatch), lettering becomes **chrome** (SF Pro Expanded Black, white → steel gradient, hard drop shadow), and the brackets gain a red glow. One carbon surface per screen.

**Key Characteristics:**
- Fog canvas `#F6F6F6`; white `#FFFFFF` cards, 8pt continuous radius, no border, no shadow
- Heavy uppercase SF Pro (800) for screen titles, section heads and product names; sentence-case regular for everything explanatory
- Signal red `#E4002B` reserved for the capsule CTA, square tags, the cornermark and the "current" data point
- Cornermark: four chamfered L brackets — flat 2–4pt on light, glossy gradient (`#FF4B55 → #E4002B → #A80018`) on carbon
- Floating grey tab capsule (`#EEEEEE` 94%), 66pt tall, soft shadow; selected item goes solid black, the Pass tab goes red

## 2. Color Palette & Roles

### Ink & neutrals
- **Ink** `#141414`: headlines, icons, selected chip and size fills, chart bars.
- **Text** `#2A2A2A`: body copy inside cards.
- **Secondary** `#6B6B6B`: product category lines, captions, unselected tab items.
- **Tertiary** `#A0A0A0`: axis labels, sold-out sizes.

### Surfaces
- **Canvas** `#F6F6F6` — the only page background on light screens.
- **Surface** `#FFFFFF` — cards, chips, circular icon buttons.

### Red discipline
- **Signal Red** `#E4002B`: one capsule CTA per screen, square status tags (`PRO`, `PASS EARLY ACCESS`), cornermarks, the latest bar in a chart, a saved heart, points-earned microcopy.
- Red is never a background wash, never body text longer than three words, never a secondary button.

### Carbon set
- **Carbon** `#17181B`, **Carbon Hi** `#2A2C31`, **Steel** `#8D939C` (labels on carbon), chrome gradient `#FFFFFF → #C9CED6 → #7C828C → #E6E9EE`.

Contrast: Ink on Canvas 16.9:1; Secondary on Surface 5.3:1; white on Signal Red 4.9:1; Steel on Carbon 5.6:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Chrome | SF Pro Expanded | 30–37pt | 900 | +1 to +2.2 | Hero wordmarks on carbon only |
| Figure | SF Pro Condensed | 58pt | 800 | −1 | Points balance; 19–26pt for stat tiles |
| Product Title | SF Pro | 28pt | 800 | −0.5 | Uppercase, two lines max |
| Screen Title | SF Pro | 25pt | 800 | −0.4 | Uppercase, top-left (`GOOD AFTERNOON`) |
| Section | SF Pro | 19pt | 800 | −0.2 | Uppercase group heads |
| Body | SF Pro | 15pt | 400 | 0 | Card copy, line spacing +2 |
| CTA | SF Pro | 15pt | 700 | +0.4 | Uppercase, white on red |
| Eyebrow / Tag | SF Pro | 9.5–11pt | 800 | +0.6 to +1.2 | Uppercase tags, carbon footers |

Principles: uppercase is for names and commands; sentences stay sentence-case. Width does the work that colour would elsewhere — Expanded for swagger, Condensed for numbers, Standard for reading. All numerals use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Cornermark**: four L polygons, arm 18pt / thickness 4pt at card scale (7 / 2 in the lockup, 54 / 15 on the cover), outer corner chamfered by 55% of the thickness. Inset 8pt from a card's edge, or outset 30pt around a hero frame so it overlaps the chrome lettering.
- **Pass lockup**: `KORVA` Expanded Black + chevron mark + `PASS` Expanded Medium, 11.5pt, wide tracking, wrapped in a flat red cornermark. Ink on white, white on carbon.
- **Red capsule CTA**: full width, 52–54pt tall, `#E4002B`, white uppercase label. One per screen. Pressed: 92% brightness.
- **Card**: white, 8pt radius, 16pt padding. Navigational cards end in a 16pt medium chevron.
- **Carbon card**: clipped to 8pt, glossy cornermark inset 8pt, 20–24pt padding, white capsule for its secondary action (34pt tall).
- **Tags**: square, 20–24pt tall, 7–10pt horizontal padding. Red/white for member status, white/Ink for neutral.
- **Tab dock**: floating capsule, 16pt side margins, 66pt tall, 5 items, 21pt glyphs, fog fill at 86% over a regular material blur so content scrolling beneath never reads through the labels. The centre item is a viewfinder glyph echoing the cornermark.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt; card padding 16pt; gap between sibling cards 10pt; section gap 26pt.
- Cover splits roughly 58 / 42 between carbon hero and sheet; the hero frame is inset 62pt per side so the outset brackets stay on screen. The cover is the one screen that asks for a light (white) status bar, since its top half is carbon.
- Bottom content inset ≥ 120pt to clear the dock or the buy bar.

## 6. Data, Media & Interactive States

- **Product art**: drawn in Canvas (shoe, tee, short, duffel) — chalk or graphite body with a vertical shade gradient, black trim, three red speed slashes. Always on Panel or sky/track scenery, never on pure white.
- **Bars**: square-ended, Ink; the current period is Signal Red with a red heavy value above. Past values Tertiary. No gridlines.
- **Progress**: 5pt square track at white 14% on carbon, red-deep → red-glow fill, labels beneath left/right.
- **Saved**: heart fills red. **Selected**: Ink fill. **Disabled**: Well + Tertiary + strikethrough.

## 7. Do's & Don'ts

**Do**
- Put a cornermark on the one thing per screen the user should want most.
- Keep the page flat: white cards on fog, separated by space rather than shadow.
- Use Expanded and Condensed widths for drama instead of adding colours.

**Don't**
- Don't use red for more than one button per screen, or for any secondary action.
- Don't place two carbon surfaces on one screen, or chrome lettering on a light surface.
- Don't add borders or drop shadows to white cards; only the dock and product art cast shadows.
- Don't round tags or square off CTAs.
