---
version: alpha
name: Malachite Scribble
description: "A dark, friendly AI-toolkit iOS style: green-tinted charcoal canvas, near-black cards whose top-left corner is lit by a soft radial glow in the tool's own colour, small saturated icon tiles, a faint hand-doodled wallpaper behind every conversation, and one glowing emerald circle that always means 'start something new'. Gold marks tools and prompts, emerald marks the assistant's work and the primary action, a single violet-to-magenta badge marks the paid tier."
colors:
  primary: "#14B88F"
  accent: "#E2B33C"
  dark:
    canvas: "#0B0D0C"
    surface: "#161918"
    raised: "#1E2221"
    well: "#262B29"
    hairline: "#FFFFFF12"
    ink: "#F4F6F5"
    secondary: "#9BA3A0"
    tertiary: "#5F6764"
    emerald: "#14B88F"
    emerald-glow: "#35E3B0"
    emerald-deep: "#0E3A2E"
    gold: "#E2B33C"
    gold-deep: "#B98A1E"
    violet: "#7C4DFF"
    magenta: "#C02BE8"
    azure: "#3B6FE0"
    bar-idle: "#3A4441"
typography:
  figure: { fontFamily: SF Pro, fontSize: 52px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.5px }
  title: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.3px }
  nav: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 600, lineHeight: 1.2 }
  section: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 600, lineHeight: 1.2 }
  card-title: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.2 }
  result: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 400, lineHeight: 1.4 }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  bubble: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 400, lineHeight: 1.4 }
  chip: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 600, lineHeight: 1.0 }
  caption: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  meta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.2 }
  badge: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 800, lineHeight: 1.0 }
rounded:
  badge: 9px
  icon-tile: 11px
  model-pill: 12px
  chip: 14px
  field: 16px
  bubble: 18px
  card: 22px
  dock: 9999px
  fab: 9999px
spacing:
  margin: 12px
  bar-margin: 20px
  card-padding: 16px
  card-gap: 10px
  section-gap: 24px
  row-height: 76px
  chip-height: 46px
  dock-height: 62px
  fab-size: 66px
---

# Design System: Malachite Scribble (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Malachite Scribble is a toolbox you open at night. The canvas is a charcoal with a trace of green in it (`#0B0D0C`) — not pure black, not blue-grey. Cards sit one step lighter (`#161918`) with a hairline of white at 7%, so they read as lit objects rather than outlined boxes.

The signature move is **the corner glow**: every hero card carries a radial gradient anchored near its top-left corner, in the colour of the tool it represents — gold for writing, violet for images, emerald for documents. The glow fades to nothing within about 210pt, so the card's lower half stays dark and its two-line title sits on calm ground. A small illustration built from rounded rectangles (a gold key deck with a sheet of paper, two tilted photo prints) floats in the glow, kept in the upper half; a surface-coloured fade from 34% to 58% of the card height guarantees the art never touches the title.

Conversations happen on a **doodle wallpaper**: thin line glyphs — paper planes, hearts, books, light bulbs — scattered and rotated at 6% white, joined by dashed trails. It keeps an empty chat from looking empty.

One object outshines everything: the **emerald circle**. 66pt, gradient from `#35E3B0` to `#14B88F`, with its own green halo, it rises out of the floating dock and means "new chat". The same gradient and halo are reused only for the single primary button on a detail screen.

**Key Characteristics:**
- Green-tinted charcoal canvas `#0B0D0C`; cards `#161918`, 22pt continuous radius, 0.5pt white-7% hairline
- Corner glow: radial gradient at (20%, 5%), tool colour 34% → 8% → clear, radius 210pt
- Saturated icon tiles: 40pt rounded squares (radius 28% of size), vertical gradient, white SF Symbol
- Doodle wallpaper at 6% white behind chat and tool screens; never behind dashboards
- Floating dock: dark capsule, 62pt tall, two glyphs, emerald 66pt circle lifted 6pt above centre

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#0B0D0C` — every screen background.
- **Surface** `#161918` — dashboard cards, grouped lists, segmented control track.
- **Raised** `#1E2221` — assistant bubbles, chips, composer field, model pill, secondary buttons.
- **Well** `#262B29` — selected segment, progress tracks, mini-action capsules.
- **Hairline** white 7% at 0.5pt — card edges and row separators.

### Text
- **Ink** `#F4F6F5` — titles, bubble copy, chevrons.
- **Secondary** `#9BA3A0` — captions, original text, unselected controls.
- **Tertiary** `#5F6764` — timestamps, word counts, axis labels, placeholder.

### Accents
- **Emerald** `#14B88F` / **Glow** `#35E3B0` — the action circle, primary button, caret, today's bar, highlighted phrases in a result, selected tone chip. **Emerald Deep** `#0E3A2E` is the user bubble and positive-delta capsule fill.
- **Gold** `#E2B33C` — prompt-chip glyphs, writing tools, streak flame, small deltas.
- **Violet** `#7C4DFF` / **Magenta** `#C02BE8` — the PLUS badge gradient; violet alone tints image tools.

Accent colours identify *tools*; they never colour body text. Contrast: Ink on Canvas 17.6:1; Secondary on Surface 6.9:1; white on Emerald 2.5:1 is reserved for ≥17pt semibold labels and glyphs.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Figure | SF Pro | 52pt | 700 | Hero stat numeral, monospaced digits |
| Title | SF Pro | 28pt | 700 | Tool name on a detail screen |
| Nav | SF Pro | 20pt | 600 | Centred screen title |
| Section | SF Pro | 19pt | 600 | "Featured Tools" group heads |
| Card Title | SF Pro | 18pt | 600 | Two-line tool card title |
| Result | SF Pro | 18pt | 400 | Rewritten text, line spacing 5 |
| Row Title | SF Pro | 17pt | 600 | List rows, model name, primary button |
| Bubble | SF Pro | 16.5pt | 400 | Chat copy, line spacing 4 |
| Caption | SF Pro | 13.5pt | 400 | Card and row sublines in Secondary |

Principles: one family, weight does the work. Titles are semibold or bold; explanatory copy is regular and grey. Title Case for tool names and buttons, sentence case for captions. No all-caps except the badge. Every number uses `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Tool card**: Surface + corner glow, 22pt radius, clipped. Illustration top-left inside the glow; title + two-line caption pinned bottom-left with 16pt insets. Tall variant 232pt, short variant 180pt, two per row with a 10pt gutter.
- **Featured list**: one Surface container, 22pt radius, 76pt rows: icon tile, title, one-line caption, bold Ink chevron. Separators start at 70pt, after the tile.
- **Floating dock**: 34pt side margins, Capsule `#1A1D1C` fully opaque, shadow black 55% / r22 / y10, sitting on a 30pt canvas fade so scrolled content never shows through. Active glyph Ink, inactive Tertiary. The emerald circle carries shadow emerald 65% / r18 / y4.
- **Assistant bubble**: Raised, 18pt radius, 18/14pt padding, left aligned, no tail. **User bubble**: Emerald Deep with a 0.5pt emerald-35% edge, right aligned.
- **Composer**: 36pt Emerald Deep circle with a glow-coloured plus, 48pt Raised field (16pt radius) with a 2pt emerald caret, grey mic.
- **Primary button**: 54pt, 16pt radius, emerald gradient, halo emerald 50% / r16 / y4, sitting beside 54pt square Raised secondary buttons.

## 5. Layout, Spacing & Rhythm

- Content margin is a tight 12pt so cards feel large; top-bar glyphs sit at 20pt.
- Card gutter 10pt in both directions; section gap 24pt above a section header, 12pt below it.
- Bottom inset ≥ 110pt on any screen with the dock or a pinned action bar; pinned bars (and the chat scroll above the prompt chips) fade into the canvas with a ~28pt gradient rather than a divider; behind the buttons themselves the canvas is solid.

## 6. Data, Media & Interactive States

- **Bars**: 26pt wide, 8pt radius. Past days use a grey-green gradient (`#3A4441` → `#2A312F`), today uses the emerald gradient with a halo and its value printed above in Glow, future days fall back to Well at 70%. Three dashed white-7% gridlines, no axis.
- **Delta capsule**: 24pt, Emerald Deep fill, Glow arrow + percentage. Negative or neutral deltas use Gold text with no capsule — never red.
- **Selected**: segments fill with Well; tone chips fill solid Emerald with white text. **Pressed**: scale 0.97 and drop the halo.

## 7. Do's & Don'ts

**Do**
- Anchor each glow to the top-left corner and let it die before the title.
- Give every tool one colour and reuse it for its tile, its glow and its share bar.
- Keep the emerald circle the brightest thing on screen.

**Don't**
- Don't use pure black, blue-greys, or visible card borders — the hairline is 7% white, never more.
- Don't put the emerald gradient on more than one control per screen.
- Don't use system `List`/`Form` styles, large-title nav bars, or bubble tails.
