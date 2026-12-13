---
version: alpha
name: Seafoam Pass
description: "A professional-kitchen iOS style with almost nothing on the table: a warm bone canvas, one grainy seafoam glow rising from the bottom-right corner, charcoal geometric type, and charcoal 15pt-radius slabs for every primary action. Social proof is typeset, not decorated — comma decimals, five ink stars, a laurel wreath around a number. Food appears as top-down plates on dark slate."
colors:
  primary: "#222221"
  accent: "#6ECDBD"
  light:
    canvas: "#EEEDE8"
    surface: "#F8F7F3"
    well: "#E4E2DB"
    hairline: "#D8D6CE"
    ink: "#222221"
    text: "#3A3936"
    secondary: "#6C6A64"
    tertiary: "#A3A19A"
    mint: "#6ECDBD"
    mint-soft: "#CDEBE4"
    teal: "#1E6B62"
    slate: "#2B2B29"
    plate: "#F4F2EC"
  dark:
    canvas: "#181817"
    surface: "#222221"
    well: "#2E2E2B"
    hairline: "#3A3A36"
    ink: "#F2F1EC"
    text: "#DDDBD4"
    secondary: "#9C9A93"
    tertiary: "#6B6963"
    mint: "#58B8A8"
    mint-soft: "#1F3B37"
    teal: "#8FDDCF"
    slate: "#101010"
    plate: "#EDEBE4"
typography:
  wordmark: { fontFamily: Avenir Next, fontSize: 52px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -1.8px }
  figure: { fontFamily: Avenir Next, fontSize: 54px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -2.2px }
  display: { fontFamily: Avenir Next, fontSize: 31px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -1.0px }
  title: { fontFamily: Avenir Next, fontSize: 19px, fontWeight: 600, lineHeight: 1.2, letterSpacing: -0.4px }
  row-title: { fontFamily: Avenir Next, fontSize: 15.5px, fontWeight: 600, lineHeight: 1.25, letterSpacing: -0.2px }
  button: { fontFamily: Avenir Next, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  link: { fontFamily: Avenir Next, fontSize: 16px, fontWeight: 600, lineHeight: 1.0, textDecoration: underline }
  body: { fontFamily: Avenir Next, fontSize: 14.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: Avenir Next, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.3 }
  eyebrow: { fontFamily: Avenir Next, fontSize: 11px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.0px }
  tab: { fontFamily: Avenir Next, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  tag: 8px
  chip: 11px
  thumb: 14px
  button: 15px
  card: 20px
  feature: 22px
  tab-bar: 22px
  hero-bottom: 28px
  glyph: 9999px
spacing:
  margin: 16px
  card-padding: 18px
  card-gap: 10px
  section-gap: 26px
  button-height: 54px
  chip-height: 36px
  tab-height: 68px
  glow-radius: 430px
---

# Design System: Seafoam Pass (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Demo product: **saltline**, a working notebook for line cooks.

## 1. Visual Theme & Atmosphere

Seafoam Pass is a stainless pass at 4 pm: wiped down, empty, a little daylight coming in from one side. The canvas is a warm **bone** (`#EEEDE8`). Exactly one piece of atmosphere is allowed on it: a **grainy seafoam glow** (`#6ECDBD`) that blooms out of the bottom-right corner as a radial gradient and dissolves by mid-screen, dusted with a 1pt monochrome grain so it reads as printed ink rather than a digital blur.

Everything else is **charcoal** (`#222221`), never pure black. The wordmark is lowercase geometric demi-bold with tight tracking; the primary button is a full-width charcoal slab with a modest 15pt radius (deliberately not a capsule); the secondary action is just an underlined charcoal link. Credibility is expressed typographically: a rating written the European way (`4,9`) above five ink stars, and a laurel wreath wrapped around a count.

Food is always a **top-down plate** — bone porcelain on dark slate (`#2B2B29`) — drawn in vectors so the plate circle echoes the ring-and-dot brand mark. Food colours live only inside plates.

**Key Characteristics:**
- Bone canvas `#EEEDE8` edge to edge; cards one step lighter (`#F8F7F3`) with a 0.5pt `#D8D6CE` hairline and no shadow
- One seafoam radial glow anchored bottom-trailing (radius ≈ 430pt on cover, ≈ 370pt elsewhere at 75–85% strength) plus fine grain
- Charcoal `#222221` is ink, button, selected chip, tab bar and the highlighted bar — one colour for all emphasis
- Buttons are 54pt slabs with 15pt radius; chips are 36pt with 11pt radius; nothing is a full pill
- Laurel wreath + number as the recurring trophy motif; five ink stars, never yellow
- Floating charcoal tab bar (22pt radius) with a 5pt seafoam dot above the selected item

## 2. Color Palette & Roles

### Ink & action
- **Ink** `#222221`: wordmark, headlines, figures, primary button fill, selected chip, tab bar, chart line, peak bar.
- **Text** `#3A3936`: body copy, chip labels, meta inside cards.
- **Secondary** `#6C6A64`: sublabels, units, card captions.
- **Tertiary** `#A3A19A`: axis labels, index numerals, inactive counters.

### Surfaces
- **Canvas** `#EEEDE8` — the only page background.
- **Surface** `#F8F7F3` — cards, unselected chips, icon buttons.
- **Well** `#E4E2DB` — ring track, empty bars, icon tiles.
- **Slate** `#2B2B29` — the tabletop behind every plate; **Plate** `#F4F2EC` porcelain.

### Accent discipline
- **Seafoam** `#6ECDBD`: the corner glow, regular bars, area fill under the line (45% → 0%), the tab dot, the live dot in a hero tag. Never text, never a button.
- **Mint-soft** `#CDEBE4`: one highlighted card per screen (the laurel card), avatar discs, positive delta tags.
- **Teal** `#1E6B62`: the readable sibling — uppercase eyebrows, delta text, the chart end-point.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | Avenir Next | 52pt | 600 | −1.8 | Cover lockup, lowercase, with ring mark |
| Figure | Avenir Next | 54pt | 600 | −2.2 | Hero metric; unit at 22pt 500 secondary |
| Display | Avenir Next | 31–33pt | 600 | −1.0 | Screen headline, 2 lines max |
| Title | Avenir Next | 19pt | 600 | −0.4 | Section heads, sentence case |
| Row title | Avenir Next | 15.5pt | 600 | −0.2 | Recipe rows, component names |
| Button | Avenir Next | 17pt | 600 | 0 | White on charcoal slab |
| Eyebrow | Avenir Next | 10.5–11pt | 700 | +1.0 | Uppercase station/category in teal |

Principles: one family, weight does the hierarchy. Large type always tightens; small uppercase always loosens. Numbers use comma decimals. Uppercase is reserved for the single teal eyebrow above a title.

## 4. Component & Surface Craft

- **Ink button**: full width minus 16pt margins, 54pt tall, 15pt continuous radius, `#222221`, white 17pt demi label, optional 15pt SF Symbol leading. When floating over content: shadow `black 18% / r16 / y8`.
- **Brand mark**: an open ring (stroke 13% of size, gap at upper right) with a solid centre dot — a plate seen from above. Sits 0.2em left of the wordmark.
- **Chip**: 36pt tall, 11pt radius, 15pt horizontal padding. Selected = ink fill, white label. Default = surface + hairline.
- **Card**: surface fill, 20pt continuous radius, 0.5pt hairline, 16–18pt padding, no shadow.
- **Feature card**: 196pt plate hero on slate with a left-to-right black 55% → 0% scrim, frosted 26pt tag (white 16%, 8pt radius, seafoam live dot), white 25pt title; 58pt surface footer with meta and a 38pt ink play disc.
- **Tab bar**: floating charcoal slab, 68pt tall, 22pt radius, 16pt side margins; selected item white with a 5pt seafoam dot above, others white 45%.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt (matches the button inset); card gap 10pt; section gap 26pt.
- Cover plates sit directly on the canvas (no slate, no grain) with a soft `black 20%` drop shadow; give each plate canvas ~1.34× the plate size so the blur never clips. On slate the plate shadow is `black 45%`.
- The detail screen runs the status bar in light-content style (white glyphs) over the slate hero; all other screens use dark glyphs on bone.
- The cover is bottom-weighted: plates float in the upper half, the lockup sits around 60% height, the button and link close the screen. Keep the top third airy.

## 6. Data, Media & Interactive States

- **Line chart**: 2.2pt ink curve, seafoam 45% → 0% area fill, dashed 1pt tertiary target line, end-point = 9pt teal dot with a 14pt surface halo. The plot stops 8pt short of the right edge so the dot and halo are never clipped. Three axis labels only.
- **Bars**: 4pt-radius columns, seafoam by default, the peak day in ink, closed days as a 5pt well stub; weekday initials below.
- **Ring**: 9pt stroke, ink on well, round cap, figure centred (`18` / `of 24`).

## 7. Do's & Don'ts

**Do**
- Keep the glow to one corner and let it fade out before the screen's midpoint.
- Use charcoal for every emphasis: button, selected chip, peak bar, tab bar.
- Write numbers with comma decimals and pair ratings with ink stars or a laurel.
- Show food only as top-down plates on slate.

**Don't**
- Don't use pure black, pure white, or a second glow colour.
- Don't turn buttons or chips into full capsules; the 11–15pt radius is the brand's posture.
- Don't colour stars yellow or deltas red/green.
- Don't crowd the cover's top third or centre the glow.
