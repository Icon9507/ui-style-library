---
version: alpha
name: Loaf Almanac
description: "A warm, hobbyist iOS style: oat-paper canvas, one confident olive green, flat white tiles with no borders or shadows, and a heavy tight-tracked grotesque that states things plainly. Numbers live in a row of four white count tiles with spaced caps units; the one live tile turns olive. A single thick mono-line olive illustration carries each focused screen, and every flow ends in a full-width olive slab button with a stone-grey sibling beneath it."
colors:
  primary: "#677A25"
  accent: "#F6C511"
  light:
    canvas: "#F5F2EA"
    tile: "#FFFFFF"
    olive: "#677A25"
    olive-deep: "#566620"
    olive-wash: "#E9ECD9"
    cream-line: "#EFEBB0"
    ink: "#0B0B0A"
    label: "#55544F"
    secondary: "#86857F"
    stone: "#E3E0D8"
    track: "#DFDCD3"
    star: "#F6C511"
  dark:
    canvas: "#15160F"
    tile: "#22241A"
    olive: "#9DB349"
    olive-deep: "#869A3A"
    olive-wash: "#2D331B"
    cream-line: "#EFEBB0"
    ink: "#F5F2EA"
    label: "#BDBBB1"
    secondary: "#8F8E86"
    stone: "#2E2F27"
    track: "#35362D"
    star: "#F6C511"
typography:
  display: { fontFamily: SF Pro, fontSize: 36px, fontWeight: 800, lineHeight: 1.08, letterSpacing: -1.1px }
  figure: { fontFamily: SF Pro, fontSize: 60px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -2.2px }
  welcome: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.7px }
  prompt: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.5px }
  tile-value: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.6px }
  tile-unit: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 1.5px }
  badge: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 1.6px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 800, lineHeight: 1.2, letterSpacing: -0.3px }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 700, lineHeight: 1.25, letterSpacing: -0.2px }
  lead: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.3 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  tile: 16px
  button: 14px
  button-capsule: 32px
  chip: 10px
  bar: 6px
  badge: 9999px
  app-mark: 32px
spacing:
  margin: 22px
  button-margin: 16px
  tile-gap: 9px
  row-gap: 10px
  tile-height: 78px
  button-height: 58px
  button-gap: 16px
  section-gap: 30px
  step-bar: 4px
---

# Design System: Loaf Almanac (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Light mode is the designed mode; the dark tokens are a derived companion.

## 1. Visual Theme & Atmosphere

Loaf Almanac looks like a kitchen notebook kept by someone tidy. The canvas is oat paper (`#F5F2EA`) from edge to edge, warm enough that pure white reads as an object placed on it. There are only two kinds of object: **white tiles** (`#FFFFFF`, 16pt radius, no border, no shadow) and **olive things** (`#677A25`): the button, the badge, the progress fill, the icon strokes, the illustration. Olive is the only brand colour, and it is always flat.

The signature is **the count row**: four equal white tiles in a line, each holding one heavy numeral over a spaced-caps unit. The tile that is ticking, or that deserves attention, has its numeral in olive; the other three stay black. The same row serves a proof timer, a year summary and a step readout.

## 2. Color Palette & Roles

### Brand & action
- **Olive** `#677A25`: primary button fill, badge fill, step-bar fill, selected tab, SF Symbol tint on tiles, live numeral, text links, illustration stroke.
- **Olive Deep** `#566620`: pressed state of the slab button and the lower stop of the app-mark gradient.

### Text
- **Ink** `#0B0B0A`: headlines, numerals, row titles, lead sentences.
- **Label** `#55544F`: spaced-caps tile units, nav glyphs, quiet chip labels.
- **Secondary** `#86857F`: explanatory copy, captions, struck-through comparison figures, the label on the stone button.

### Surfaces
- **Canvas** `#F5F2EA`: the only background, including behind the tab strip.
- **Tile** `#FFFFFF`: count tiles, row tiles, feature tiles, chart tile.
- **Stone** `#E3E0D8`: secondary button and small "done" chips.
- **Track** `#DFDCD3`: step-bar track, inactive chart bars, the 1pt tab-strip rule.

### Accent discipline
- **Star Gold** `#F6C511` appears only as five filled stars beside a rating. It is never a fill, a tag or a text colour.


## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro | 60pt | 800 | −2.2 | One hero number per screen, baseline-paired with a 24pt/800 noun |
| Display | SF Pro | 36pt | 800 | −1.1 | Left-aligned headline, two lines, under a badge |
| Prompt | SF Pro | 24pt | 700 | −0.5 | Centred instruction under an illustration |
| Tile Value | SF Pro | 30pt | 800 | −0.6 | Count-tile numeral, monospaced digits |
| Section | SF Pro | 20pt | 800 | −0.3 | Group heading with an olive text link opposite |
| Button | SF Pro | 18pt | 700 | 0 | Slab label, white |
| Row Title | SF Pro | 16.5pt | 700 | −0.2 | Tile titles |
| Body | SF Pro | 15–15.5pt | 400 | 0 | Grey explanation, 2 lines |
| Badge | SF Pro | 12.5pt | 800 | +1.6 | Uppercase, white on olive |
| Tile Unit | SF Pro | 11.5pt | 600 | +1.5 | Uppercase unit under a numeral |

Principles: weight does the hierarchy, not size jumps or colour. Uppercase is allowed in exactly two places, the badge and the tile unit, and both are widely tracked. A struck-through grey figure beside the hero figure is the house way to show "before".

## 4. Component & Surface Craft

- **Count tile**: white, 16pt continuous radius, 78pt tall, equal widths with 9pt gaps. Numeral 30pt/800 centred, unit 5pt below. 6pt inner side padding so long unit labels shrink before touching the tile edge. Live tile changes only the numeral colour to olive.
- **Badge pill**: olive capsule, 27pt tall, 13pt horizontal padding, sits 12pt above the display headline, left-aligned with it.
- **Slab button**: full width minus 16pt margins, 58pt tall, 14pt radius, olive, white 18pt bold label. On a sales or commitment screen it may become a 64pt full capsule; never both shapes on one screen.
- **Stone button**: same size and radius in `#E3E0D8` with a regular-weight secondary label. Always below the slab, 16pt gap.
- **Row tile**: white, 16pt radius, 14pt padding. Left: 46pt olive-wash circle with a regular-weight olive SF Symbol. Middle: bold title, grey detail, then a 4pt step bar. Right: a 12.5pt semibold stage label, olive only when in progress.
- **Step bar**: 4pt capsule, track `#DFDCD3`, olive fill, pinned 10pt under the status bar with 16pt margins.
- **Tab strip**: canvas-coloured, 1pt track rule on top, four items; selected is olive with semibold glyph and bold label.

## 5. Layout, Spacing & Rhythm

- Content margin 22pt; buttons use a tighter 16pt margin so they look wider than the text column.
- Headline block order is fixed: badge, 12pt, display, 16pt, count row, 12pt, grey caption.
- Section gap 30pt; tiles in a list are 10pt apart; count tiles 9pt apart.
- Focused screens are a three-part stack: illustration centred in the upper half, prompt in the middle, button pair pinned to the bottom with 14pt above the home indicator.

## 6. Data, Media & Interactive States

- **Bars**: twelve columns, 6pt radius, inactive in Track, previous period in olive at 55%, current in solid olive. Value sits above each bar in 11pt bold; initial below in 11.5pt semibold. No axes, no gridlines.
- **Hero figure**: 60pt numeral, 24pt noun, 21pt struck-through prior value, all on one baseline; one black 16pt semibold sentence explains it.
- **Illustration**: drawn in Canvas as open paths, 7pt stroke, round caps and joins, olive only, no fill, no shadow. One per screen.

## 7. Do's & Don'ts

**Do**
- Keep tiles flat: white on oat is the entire elevation system.
- Lead every data screen with badge, heavy headline and the four-tile count row.
- Use olive for one numeral in a count row, the one the user is waiting on.
- Pair the olive slab with a stone sibling when there is a way out.

**Don't**
- Don't add borders, hairlines or shadows to tiles or buttons.
- Don't introduce a second brand colour; gold is for stars only.
- Don't use light or thin weights for headlines, or centre a display headline.
- Don't fill the illustration or mix stroke widths within it.
