---
version: alpha
name: Violet Tiltwall
description: "A night-studio iOS style for generative photo apps: near-black canvas, full-bleed imagery that melts into it, a tilted wall of rounded photo tiles, and one electric violet reserved for selection, glow and the single primary pill. A white-ringed round selfie with a hand-drawn curved arrow explains the product without a word: this face in, that shot out."
colors:
  primary: "#8B5CF6"
  accent: "#A78BFA"
  dark:
    canvas: "#0B0B0D"
    surface: "#17171B"
    raised: "#222228"
    violet: "#8B5CF6"
    violet-soft: "#A78BFA"
    violet-deep: "#241A52"
    violet-well: "#15102B"
    cta-top: "#9B6DFF"
    cta-bottom: "#7C4DF0"
    hairline: "#FFFFFF1A"
    outline: "#FFFFFF38"
    ink: "#FFFFFF"
    secondary: "#A3A3AD"
    tertiary: "#6B6B76"
    mint: "#34D399"
    flare: "#FF4D5E"
typography:
  display: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro, fontSize: 44px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1.2px }
  hero-title: { fontFamily: SF Pro, fontSize: 27px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.3px }
  section: { fontFamily: SF Pro, fontSize: 21px, fontWeight: 700, lineHeight: 1.2 }
  plan: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 700, lineHeight: 1.2 }
  cta: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  tile-label: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 700, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  pack-card: 14px
  tile: 16px
  plan: 16px
  card: 22px
  wall-tile: 24px
  hero-image: 28px
  pill: 9999px
  bubble: 9999px
spacing:
  margin: 16px
  tile-gap: 10px
  mosaic-gap: 4px
  card-padding: 18px
  section-gap: 26px
  plan-height: 70px
  cta-height: 58px
  wall-tilt: -11deg
---

# Design System: Violet Tiltwall (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: **Poze**, a selfie-to-photoshoot generator.

## 1. Visual Theme & Atmosphere

Violet Tiltwall is a dark studio after hours. The canvas is a near-black `#0B0B0D` and the pictures are the light source: imagery runs full-bleed to the screen edges and always dissolves into the canvas through a long vertical gradient, so photos never end on a hard line.

Two signature moves carry the identity. **The tiltwall**: a four-column wall of tall rounded photo tiles (24pt radius, 10pt gaps), rotated −11° and staggered so no two columns align, bleeding off every edge. **The source bubble**: a round selfie with a solid white ring that overlaps a generated shot, joined to it by a thin white hand-curved arrow — before and after in one glance.

Violet is rationed. It is the selected radio, the selected plan border, the active tab, the peak bar, and the one gradient pill at the bottom of a screen, which is the only element allowed to glow.

**Key Characteristics:**
- Near-black canvas `#0B0B0D`; cards are `#17171B` with no border and no shadow
- Full-bleed imagery faded into the canvas by an 80→100% gradient over the last 45% of its height
- Tiltwall: 156pt-wide tiles, 24pt continuous radius, 10pt gaps, −11° rotation, per-column vertical stagger
- Source bubble: 58–92pt circle, 2–3pt white ring, drop shadow `black 45% / r12 / y6`, plus a 2.2pt white curved arrow with an open head
- One violet gradient pill per screen (`#9B6DFF → #7C4DF0`, 58pt, glow `violet 45% / r22 / y8`)
- Heavy SF Pro (700–800) with tight tracking; white only, never tinted body text

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#0B0B0D` — every screen background, tab bar, and the end stop of every image fade.
- **Surface** `#17171B` — stat cards, option tiles, list containers.
- **Violet Well** `#15102B` — selected plan fill and the balance card; always paired with a violet border.
- **Violet Deep** `#241A52` — brand mark disc, Upgrade capsule, icon wells, category chips.

### Violet
- **Violet** `#8B5CF6` — selection: radio dot, plan border (1.5pt), active tab, peak bar, toggle track, thumbnail ring.
- **Violet Soft** `#A78BFA` — violet text and glyphs on dark (contrast 7.3:1 on Canvas).
- **CTA gradient** `#9B6DFF → #7C4DF0`, top to bottom — the single primary pill.

### Text
- **Ink** `#FFFFFF` — titles, labels, figures.
- **Secondary** `#A3A3AD` — sub-labels, descriptions, inactive tabs (7.6:1 on Canvas).
- **Tertiary** `#6B6B76` — axis labels and denominators only.

### Signals
- **Mint** `#34D399` — the reassurance check and positive deltas.
- **Flare** `#FF4D5E` — the 8pt unread dot on a tab glyph, nothing else.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 32pt | 800 | −0.6 | Screen and pack titles |
| Figure | SF Pro | 44 / 34pt | 800 | −1.2 / −0.8 | Balance and weekly totals |
| Hero Title | SF Pro | 27pt | 800 | −0.3 | Effect name over hero imagery |
| Section | SF Pro | 21pt | 700 | 0 | Row headers with a trailing glyph |
| Plan / CTA | SF Pro | 18pt | 700 | 0 | Plan price line, primary pill |
| Tile Label | SF Pro | 15pt | 700 | 0 | Pack names, effect names |
| Body | SF Pro | 15pt | 400 | 0 | Descriptions, line spacing +3 |
| Meta | SF Pro | 12.5–14pt | 500–600 | 0 | Counts, sub-prices, chips |
| Tab | SF Pro | 11pt | 600 | 0 | Tab labels |

Principles: Title Case for names and actions, sentence case for descriptions. Weight does the hierarchy — there are only two text colours. Every number uses `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Tiltwall**: HStack of four VStacks, tiles 156pt wide and 150–270pt tall, column offsets +40 / −50 / +10 / −70, rotated −11°, clipped to a 560pt band, then overlaid with a canvas gradient (35% at top, clear through the middle, solid at the bottom).
- **Source bubble + arrow**: the bubble overlaps the image edge by roughly a quarter of its diameter; the arrow is a single quadratic curve with a two-stroke open head, round caps, pointing into the result.
- **Plan row**: 70pt tall, 16pt radius. Radio 26pt ring with a 14pt dot. A corner tag hugs the top-right, rounded only on its bottom-left (12pt) and top-right (16pt). Selected = Violet Well fill + 1.5pt violet border + violet tag; unselected = canvas fill + 1pt white 16% border + grey tag.
- **Primary pill**: full width, 58pt, violet gradient, white 18pt bold label, violet glow. A spark-cost capsule (white 22%) may sit inline.
- **Glass capsules on imagery**: black 45–55% fill with a 0.5–1pt white 14–40% stroke; 36–40pt tall. Circular icon buttons are 38pt.
- **Pack card**: 2×2 mosaic with 6pt outer padding, then name (15 bold) and `6 Photos` (12.5 secondary); 14pt radius, Raised→Surface gradient.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt; tile and card gaps 10–12pt; section gap 26pt; header to row 14pt.
- Home: 400pt hero ignoring the top safe area, title / glass pill / page dots stacked at its base with 12pt spacing.
- Paywall: wall on top, offer stack pinned to the bottom — headline, two plans (12pt apart), 22pt, pill, reassurance line, legal links.
- Detail: one 372pt image at 28pt radius with 16pt side margins; the source bubble hangs off its bottom-right corner; the generate pill is pinned over a canvas fade.

## 6. Data, Media & Interactive States

- **Bars**: 26pt wide, 9pt radius, white 13%; only the peak day gets the violet gradient, a violet glow and its value printed above. Day labels are tertiary, the peak label Violet Soft.
- **Progress**: 5–6pt capsules on a white 8–10% track; the leading item is violet, the rest white 55%.
- **Balance card**: Violet Well with a 1pt violet 55% border; a 62×36pt violet toggle sits in a radial violet halo (60% → 0% over 62pt) as the "plan active" state — the only decorative glow besides the pill.
- **Deltas**: mint with an up-right arrow; never red.
- **Selection**: 2pt violet ring on thumbnails, unselected at 80% opacity; radios fill with violet.

## 7. Do's & Don'ts

**Do**
- Let every image fade into the canvas; reserve hard edges for rounded tiles.
- Keep the tiltwall tilted, staggered and cropped by the screen on all four sides.
- Show the source bubble and arrow wherever a result is promoted.
- Use exactly one violet gradient pill per screen, and let only it glow.

**Don't**
- Don't lift surfaces lighter than `#222228` or use pure `#000000` panels beside the canvas.
- Don't tint body text or icons violet for decoration — violet means selected or primary.
- Don't use red for negative data; Flare is a notification dot only.
