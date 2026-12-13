---
version: alpha
name: Fizz Parade
description: "A loud, joyful dark iOS style for a zero-sugar soda club: deep violet night canvas with a radial glow and faint sunburst rays, chunky black-weight serif headlines, candy-gradient cards (hot pink, grape, electric blue, sunshine), white and sunshine-yellow capsule controls with navy ink labels, four-point confetti sparkles, and a floating cream tab capsule. Sticker lettering with a navy outline and pink extrusion is the brand flourish."
colors:
  primary: "#FFD23F"
  accent: "#FF2E93"
  dark:
    canvas: "#170B3F"
    canvas-glow: "#5A1FD0"
    glass: "#FFFFFF17"
    glass-stroke: "#FFFFFF29"
    ink: "#1A1040"
    text: "#FFFFFF"
    secondary: "#D9D0FF"
    cream: "#F4F0DC"
    pink: "#FF2E93"
    magenta: "#D816B4"
    grape-a: "#8A3BFF"
    grape-b: "#4A1FC4"
    blue-a: "#3A78FF"
    blue-b: "#2238CC"
    sun: "#FFD23F"
    amber: "#FFB01F"
    cyan: "#6FE3FF"
    lime: "#9BE44B"
    coral: "#FF5A4E"
typography:
  display: { fontFamily: New York, fontSize: 46px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -1.2px }
  figure: { fontFamily: New York, fontSize: 72px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -2px }
  card-title: { fontFamily: New York, fontSize: 25px, fontWeight: 900, lineHeight: 1.02, letterSpacing: -0.5px }
  eyebrow: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 1.4px }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 500, lineHeight: 1.35 }
  caption: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  button: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 800, lineHeight: 1.0 }
  chip: { fontFamily: SF Pro Rounded, fontSize: 13.5px, fontWeight: 700, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  badge: 12px
  option: 20px
  tile: 24px
  card: 26px
  hero: 32px
  pill: 9999px
  tab-capsule: 9999px
spacing:
  margin: 16px
  cover-margin: 24px
  card-padding: 18px
  card-gap: 12px
  chip-height: 36px
  icon-button: 44px
  cta-height: 60px
  tab-height: 68px
  tab-inset: 34px
---

# Design System: Fizz Parade (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Fizz Parade looks like a soda fountain at a night carnival. The canvas is a deep violet night (`#170B3F`) lit from above by a radial violet glow (`#5A1FD0`), so the top of every screen feels like a spotlight and the bottom falls into near-black indigo. On the cover the canvas brightens to a full grape gradient (`#6A1FE0` → `#4212B0`) with **sunburst rays** at 7% white fanning from the centre.

On that stage sit **candy-gradient cards**: hot pink to magenta for the primary action, grape for community, electric blue for collecting, sunshine yellow for play. Each card carries a soft top-left highlight, a 1pt white edge that fades downward, and a coloured glow shadow of its own hue — cards look lit from inside, not laid on top.

Typography is the personality: a **chunky black-weight serif** (New York Black, tight negative tracking) shouts every headline in white, with one word allowed in sunshine yellow. Everything quiet is SF Pro medium in lavender-white. Tiny all-caps eyebrows in cyan, yellow or lime label each card. The brand flourish is **sticker lettering** — white serif face, navy outline, pink extrusion down-left, rotated −7° — scattered with four-point sparkles and small rings.

**Key Characteristics:**
- Violet night canvas `#170B3F` + radial glow `#5A1FD0`; cover uses sunburst rays at white 7%
- Black-weight serif headlines, white, tracking −0.5 to −2; one yellow word max
- Candy-gradient cards, 26pt continuous radius, inner highlight, fading white edge, hue-matched glow
- Controls are capsules: sunshine-yellow gradient or solid white, always navy `#1A1040` ink
- 44pt white circular icon buttons with navy glyphs
- Four-point sparkles and 2.5pt rings as confetti in lime, cyan, yellow, coral
- Floating cream tab capsule `#F4F0DC`, inset 34pt, grape selected item

## 2. Color Palette & Roles

### Stage
- **Canvas** `#170B3F` — every in-app background, with the violet glow on top.
- **Glass** white 9% + white 16% stroke — neutral cards (charts, lists, notice rows).
- **Ink** `#1A1040` — all labels on white, cream or yellow surfaces; sticker outline; the one dark button on yellow.

### Candy gradients (top-leading → bottom-trailing)
- **Pink** `#FF4F8B` → `#FF2E93` → `#D816B4`: the primary destination card and product hero.
- **Grape** `#8A3BFF` → `#4A1FC4`: community / referral, stat tiles.
- **Blue** `#3A78FF` → `#2238CC`: collection and progress.
- **Sun** `#FFE066` → `#FFD23F` → `#FFB01F`: primary CTA, selected option, points pill, play card.

### Accents
- **Cyan** `#6FE3FF`, **Sun** `#FFD23F`, **Lime** `#9BE44B`, **Pink** `#FF2E93` colour the eyebrows — one hue per card.
- **Secondary text** `#D9D0FF` on canvas; white 85% on gradients.

Contrast: white on Canvas 17.6:1; Ink on Sun 12.9:1; Ink on white 17.8:1. Never put white text on the yellow gradient.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | New York | 72pt | 900 | −2 | Hero stat numeral |
| Hero Card | New York | 50pt | 900 | −1.4 | One-word title on the pink card |
| Display | New York | 42–46pt | 900 | −1.2 | Screen titles, product name |
| Card Title | New York | 25–28pt | 900 | −0.5 | Two-line card names |
| Eyebrow | SF Pro | 11.5pt | 800 | +1.4 | All-caps label above titles |
| Lead | SF Pro | 16.5pt | 500 | 0 | Cover / welcome sub copy |
| Body | SF Pro | 15pt | 500 | 0 | Descriptions |
| Button | SF Pro Rounded | 18pt | 800 | 0 | CTA labels |
| Chip | SF Pro Rounded | 13.5pt | 700 | 0 | White chip labels |
| Tab | SF Pro | 12pt | 500/600 | 0 | Tab capsule |

Principles: serif shouts, sans whispers. Eyebrows are the only all-caps. Copy is short, punchy, full stops between fragments ("Sip it. Stamp it."). Numbers in sans rows use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Gradient card**: 26pt continuous radius; gradient fill + radial white 22% highlight from top-left; 1pt stroke white 45% → 8%; shadow = card hue 38% / r18 / y10. Padding 16–20pt.
- **Hero card**: eyebrow → 50pt one-word title → caption → 38pt white pill with arrow; illustrated cup tilted 9° on the right with 2–3 sparkles.
- **Sun pill (CTA)**: full capsule, 58–62pt, yellow gradient, inner white 55% hairline, amber glow shadow, navy rounded label.
- **White chip**: 36pt capsule, coloured 11pt glyph + navy label.
- **Circle button**: 44pt white disc, navy 17pt glyph, optional 11pt pink badge ringed white.
- **Sticker text**: serif black; layers = navy outline (5% of size) → pink extrusion offset (−1, +1.2) × depth → navy outline shifted → white face.
- **Tab capsule**: 68pt cream capsule, 34pt side inset, white 70% stroke, shadow black 35% / r20 / y10; 5 outline glyphs; selected `#4A1FC4`, idle `#B7B0C6`.
- **Glass card**: white 9% fill, white 16% stroke, 22–26pt radius, no shadow.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt in-app, 24pt on the cover; card gap 12pt everywhere.
- Home order: points pill + circle buttons → centred badge, 46pt greeting, two-line lead → full-width hero → two half cards → full-width play card → glass notice row.
- Bottom content inset ≥ 120pt so the tab capsule floats over the last card rather than hiding it.
- Detail screens drop the tab capsule for a sticky total + CTA bar that fades into the canvas; keep the product hero near 280pt so the last option row clears the bar. Confetti never sits on headline or body copy.

## 6. Data, Media & Interactive States

- **Stamp grid**: 8 per row; collected = solid candy disc with inner white ring and sparkle; next = white disc with plus; empty = dashed white 45% ring.
- **Progress**: 8pt capsule track white 20%, yellow gradient fill, percentage in rounded heavy.
- **Bars**: 11pt-radius columns, white 30%; zero days are a 10pt stub at white 10%; today is yellow gradient with the weekday letter in a yellow disc.
- **Illustration**: cups are drawn in Canvas — dome lid, white rim, two-tone gradient body, bubbles, striped straw. No photography.
- **Selected option**: yellow gradient fill + navy text; unselected = glass. Selected add-on = glass 20% with a 1.5pt pink ring and pink check disc.

## 7. Do's & Don'ts

**Do**
- Give each card one gradient, one eyebrow hue and one glow in the same family.
- Keep navy ink on every white, cream and yellow surface.
- Let the violet glow sit behind the top third of each screen.

**Don't**
- Don't use flat grey or black backgrounds; the canvas is always violet-tinted.
- Don't set headlines in sans or in regular weight — black serif only.
- Don't put white text on yellow, or yellow text on pink.
- Don't use system `List`, nav bars, or a full-width opaque tab bar.
