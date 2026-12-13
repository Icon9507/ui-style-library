---
version: alpha
name: Onyx Trellis
description: "A dark, terminal-flavoured knowledge-base style for iOS: near-black onyx canvas with a faint lime glow in one corner, a bento grid of hairline tiles, monospaced eyebrows and metadata, and a page tree whose branches are drawn as glowing fluorescent-lime elbow connectors. One solid lime tile per screen carries the headline number; violet and coral appear only as tiny category tints."
colors:
  primary: "#C8F542"
  accent: "#C8F542"
  dark:
    canvas: "#0B0C0A"
    tile: "#151713"
    tile-raised: "#1D201A"
    hairline: "#2A2E25"
    lime: "#C8F542"
    on-lime: "#0B0C0A"
    text: "#EDEFE6"
    secondary: "#7E8574"
    tint-violet: "#9C8CFF"
    tint-coral: "#FF7A59"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 38px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -0.4px }
  figure-hero: { fontFamily: SF Pro Rounded, fontSize: 62px, fontWeight: 700, lineHeight: 1.0 }
  figure: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 700, lineHeight: 1.0 }
  page-title: { fontFamily: SF Pro Rounded, fontSize: 36px, fontWeight: 700, lineHeight: 1.1 }
  heading: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 600, lineHeight: 1.2 }
  row-root: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.45 }
  command: { fontFamily: SF Mono, fontSize: 14px, fontWeight: 400, lineHeight: 1.0 }
  eyebrow: { fontFamily: SF Mono, fontSize: 10px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 1.4px }
  meta: { fontFamily: SF Mono, fontSize: 11px, fontWeight: 400, lineHeight: 1.0 }
rounded:
  heat-cell: 4px
  chip: 7px
  icon-well: 8px
  command-bar: 16px
  mini-tile: 20px
  tile: 24px
  dock: 9999px
  button: 9999px
spacing:
  margin: 16px
  tile-padding: 16px
  tile-gap: 12px
  tree-row: 42px
  tree-indent: 44px
  hero-tile-height: 178px
  mini-tile-height: 104px
  dock-height: 56px
  bottom-inset: 110px
---

# Design System: Onyx Trellis (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Onyx Trellis looks like a well-kept terminal that learned to garden. The canvas is a green-tinted near-black (`#0B0C0A`) with one soft radial wash of lime (12–20% opacity, 360pt radius) leaking from a top corner — the only gradient in the system. Everything else sits in a **bento grid**: rounded onyx tiles (`#151713`) outlined by a 1pt olive hairline (`#2A2E25`), separated by a strict 12pt gutter.

The signature move is **the trellis**: the page hierarchy is drawn as a real structure. Child pages hang off their parent on 1.5pt fluorescent-lime elbow connectors with a rounded 8pt corner and a 4pt lime glow, so the tree reads as lit wiring rather than indentation.

Voice is split by typeface. **Monospace speaks for the machine** — uppercase tracked eyebrows (`TRELLIS / PINNED`), counts, timestamps, the `>` command prompt with its block cursor. **SF Pro speaks for the person** — page names, body copy. **SF Pro Rounded bold** is reserved for big numerals and titles. Exactly one tile per screen is flooded solid lime with onyx ink; it holds the number that matters most.

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#0B0C0A` — the only background; also the ink colour on lime.
- **Tile** `#151713` — every bento tile, command bar, circular icon buttons.
- **Tile Raised** `#1D201A` — root icon wells, ring/bar tracks, the dock body, keycap chips.
- **Hairline** `#2A2E25` (1pt) — tile borders, in-tile dividers, breadcrumb slashes.

### Ink
- **Text** `#EDEFE6` — titles, root rows, figures. Child rows and body paragraphs use it at 82%.
- **Secondary** `#7E8574` — eyebrows, mono metadata, units, placeholder, completed todos.

### Lime discipline
- **Lime** `#C8F542` is structure and state, never decoration: trellis connectors, live dots, the prompt and cursor, the active dock pill, the primary button, checked boxes, today's bar, ring progress, and the single hero tile.
- On a lime surface all text is Canvas `#0B0C0A`; secondary text is the same at 55–65%.

### Category tints
- **Violet** `#9C8CFF` — money, travel, databases. **Coral** `#FF7A59` — ideas, errands. Used as a 13–14pt glyph colour, a 6pt dot, a 6pt progress capsule, or a chip (tint text on 14% tint fill). Never a tile fill.

Contrast: Text on Canvas 16.8:1; Secondary on Tile 4.7:1; Canvas on Lime 15.6:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro Rounded | 38pt | 700 | −0.4 | Cover headline; last line in lime |
| Hero Figure | SF Pro Rounded | 62pt | 700 | 0 | The number on the lime tile |
| Figure | SF Pro Rounded | 28–40pt | 700 | 0 | Streaks, ring %, weekly words |
| Page Title | SF Pro Rounded | 36pt | 700 | 0 | Detail screen title |
| Heading | SF Pro | 20pt | 600 | 0 | In-page H2, prefixed by lime mono `##` |
| Root Row | SF Pro | 16pt | 600 | 0 | Top-level tree nodes |
| Child Row | SF Pro | 15pt | 400 | 0 | Nested nodes, todo text, body |
| Command | SF Mono | 13–14pt | 400 | 0 | Prompt placeholder, callout text |
| Eyebrow | SF Mono | 10pt | 600 | +1.4 | Uppercase tile labels, `A / B` paths |
| Meta | SF Mono | 11pt | 400 | 0 | Counts, timestamps, `db·36`, units |

Principles: mono is lowercase except eyebrows; metadata uses terse notation (`db·36`, `412 w`, `wk 48`) rather than sentences.

## 4. Component & Surface Craft

- **Bento tile**: `#151713`, 24pt continuous radius, 1pt hairline, 16pt padding. First row is always an eyebrow, optionally with a right-aligned mono hint or lime `+`.
- **Lime hero tile**: same geometry, solid `#C8F542`, no border. Eyebrow + corner glyph on top, Rounded figure bottom-left, 14pt semibold caption, then an 8-segment progress strip (6pt tall, onyx 100% / 20%) or a 2pt onyx sparkline.
- **Tree row**: 42pt tall, rows stack with zero spacing so connectors join. Root = 30pt icon well (8pt radius, Tile Raised) + semibold title + mono count. Child = 14pt leading pad, 20pt-wide elbow, bare glyph, regular title. Deeper levels add a straight rail per ancestor that still has siblings below. A 6pt glowing lime dot marks the page being edited.
- **Command bar**: 50pt tall, 16pt radius tile; `>` in lime mono bold, placeholder in Secondary, block cursor, `⌘K` keycap on Tile Raised.
- **Mini tile**: 104pt tall, 20pt radius, three per row; tinted glyph top-left, mono figure + 9pt unit, 13pt label.
- **Dock**: floating capsule on Tile Raised with hairline and `black 60% / r20 / y10` shadow, 6pt inner padding. Active = 44pt lime pill with glyph + label; inactive = 48×44pt glyph.
- **Chips**: 22pt tall, 7pt radius, mono 11pt semibold. Status = solid lime with onyx text; tags = tint on 14% tint.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt (20pt on the cover); every gap between tiles is 12pt, horizontally and vertically.
- Bento rhythm per screen: header row → optional command bar → a 2-up of 178pt hero tiles (lime left, data right) → one full-width tree or chart tile → a 3-up of mini tiles.
- Header is content, not chrome: no navigation bar. 40pt lime logo mark or Rounded title on the left, mono status line beneath, circle buttons or a segmented mono capsule on the right.
- Bottom content inset ≥ 110pt so the dock never covers the last tile.

## 6. Data, Media & Interactive States

- **Heat grid**: 7 columns × 5 rows, 4pt gaps, 15pt cells; lime at 10 / 40 / 80 / 100%; the pending day is clear with a 1pt dashed lime outline.
- **Bars**: 7pt-radius columns, 11pt per unit; past days are lime at 10–45% scaled by value, today is solid lime with an 8pt glow and a lime mono value above.
- **Ring**: 9pt stroke on a Tile Raised track, round cap, starts at 12 o'clock, 6pt lime glow; Rounded percentage centred.
- **Todos**: 20pt box, 6pt radius; unchecked = 1.5pt Secondary outline, checked = solid lime with onyx checkmark and struck-through Secondary text.
- **Selected / active**: always a lime fill with onyx ink. **Pressed**: scale 0.97, no colour change. **Disabled**: 40% opacity.

## 7. Do's & Don'ts

**Do**
- Draw every parent→child relationship with the glowing elbow connector; keep row spacing at zero so the trunk is unbroken.
- Give each screen exactly one solid lime tile and let it own the biggest number.
- Label every tile with a mono uppercase eyebrow, using `/` to express paths.
- Keep the 12pt gutter sacred; tiles align to a 2-up or 3-up grid.

**Don't**
- Don't use lime for body text or large decorative fills beyond the hero tile, active pill and primary button.
- Don't fill tiles with violet or coral — they are glyph and chip tints only.
- Don't use system `List`, grouped forms or a navigation bar; headers are built from tiles and circle buttons.
