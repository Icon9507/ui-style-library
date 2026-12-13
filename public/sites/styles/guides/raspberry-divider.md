---
version: alpha
name: Raspberry Divider
description: "A dark, diagrammatic iOS style for a split-collage tool: pure black canvas, a flat charcoal panel, square tiles drawn with thick white outlines that read as layout blueprints, wide-set uppercase labels, and saturated liquid-colour artwork that only ever appears inside white frames. One raspberry divider line with a round drag handle cuts through the artwork and is the single accent for every action and selection."
colors:
  primary: "#FFFFFF"
  accent: "#E0416B"
  dark:
    canvas: "#000000"
    panel: "#232524"
    tile: "#1B1D1C"
    raised: "#2E3130"
    hairline: "#3A3D3C"
    frame: "#FFFFFF"
    text: "#FFFFFF"
    secondary: "#9C9E9D"
    tertiary: "#6A6D6C"
    accent: "#E0416B"
    accent-tint: "#2F1920"
typography:
  display: { fontFamily: SF Pro, fontSize: 38px, fontWeight: 700, lineHeight: 1.08, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro, fontSize: 68px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -2.5px }
  title: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  nav-caps: { fontFamily: SF Pro Expanded, fontSize: 14px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 2.2px }
  eyebrow: { fontFamily: SF Pro Expanded, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 1.6px }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  button: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro Expanded, fontSize: 8.5px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 1px }
rounded:
  tile: 0px
  chip: 0px
  frame: 0px
  button: 8px
  hero: 16px
  handle: 9999px
spacing:
  margin: 20px
  panel-inset: 10px
  tile-gap: 14px
  tile-stroke: 3.5px
  frame-border: 6px
  divider-width: 4px
  divider-overshoot: 10px
  section-gap: 22px
  button-height: 52px
  tab-height: 64px
---

# Design System: Raspberry Divider (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Sample product: **Diptyk**, a split-collage maker.

## 1. Visual Theme & Atmosphere

Raspberry Divider looks like a darkroom contact sheet drawn by a draughtsman. The canvas is true black (`#000000`), and the only second surface is a flat charcoal panel (`#232524`) that runs edge to edge with no radius and no shadow. On that panel sit **outlined tiles**: perfect squares with a 3.5pt white stroke, mitred corners, and a diagram of a layout inside — two columns, three shelves, a circle, a star.

Colour is rationed. Chrome is black, charcoal, white and grey. All the saturation lives in **liquid artwork** — cyan-and-pink ice, lime-on-violet acid, orange ember — and that artwork is always held inside a white frame, never bleeding into the UI. The signature gesture is the **raspberry divider** (`#E0416B`): a 4pt vertical line that overshoots the artwork by 10pt at each end, with a 36pt round handle in the middle. Raspberry is used for nothing that isn't an action, a selection, or "now".

Labels are wide-set uppercase (SF Pro Expanded, positive tracking); reading copy drops back to plain SF Pro in grey.

**Key Characteristics:**
- True black canvas `#000000`; one flat charcoal panel `#232524`, full-bleed, square corners
- Square tiles with 3.5pt white outlines and same-weight interior layout lines; tile fill `#1B1D1C`
- Raspberry `#E0416B` as the only accent: divider line, handle, primary button, selected tile, today's bar
- Liquid-colour artwork only inside white frames (6pt border, 0 radius) — the UI itself stays monochrome
- Uppercase expanded labels with 1.2–2.2pt tracking; bold tight sentence-case headlines

## 2. Color Palette & Roles

### Chrome
- **Canvas** `#000000` — screen background, top bar, bottom bar.
- **Panel** `#232524` — the grid tray, chart tray, editor tool tray. Always full width.
- **Tile** `#1B1D1C` — inside of outlined tiles and hollow bars; slightly darker than Panel so the outline pops.
- **Frame** `#FFFFFF` — tile outlines, photo frames, outline buttons, the selected chip fill.

### Text
- **Text** `#FFFFFF` — headlines, row titles, values.
- **Secondary** `#9C9E9D` — body copy, eyebrows, captions.
- **Tertiary** `#6A6D6C` — inactive tabs, footnotes, axis letters.

### Accent
- **Raspberry** `#E0416B` — primary button fill, divider + handle, selected tile outline and check badge, the leading segment of a split bar, today's bar, positive delta text.

### Artwork palettes (content only)
Ice (`#19D3F0`, `#FF4FA3`), Acid (`#B6F01E`, `#5A1FD0`), Ember (`#FF7A1A`, `#FF2E6E`), Lagoon (`#18E0B0`), Pearl (greys + one raspberry streak). These never colour text, icons or controls.

Contrast: Text on Canvas 21:1; Secondary on Panel 5.6:1; white on Raspberry 4.1:1 (labels on raspberry are ≥15pt semibold).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro | 68pt | 700 | −2.5 | The one hero number on a stats screen |
| Display | SF Pro | 38pt | 700 | −0.8 | Cover headline, centred, 2 lines |
| Title | SF Pro | 32pt | 700 | −0.6 | Screen title under the top bar |
| Nav Caps | SF Pro Expanded | 14pt | 700 | +2.2 | Top-bar title, wordmark |
| Eyebrow | SF Pro Expanded | 10.5pt | 600 | +1.6 | Section labels, chip labels, chart captions |
| Row Title | SF Pro | 16–17pt | 600 | 0 | List rows, selection bar |
| Button | SF Pro | 16pt | 600 | 0 | Sentence-case button labels |

Principles: uppercase expanded type is for *naming things* (sections, tabs, tiles); sentence case is for *saying things*. Never set body copy in caps. Numerals in rows and charts use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Outlined tile**: square, 0 radius, 3.5pt white stroke (2–2.5pt below 60pt), fill Tile. Interior dividers use the same stroke and touch the border. Shape tiles (circle, heart, star, triangle, pentagon) centre an outlined shape at ~62% of the side. A text tile carries two lines of 12pt caps.
- **Selected tile**: stroke and interior lines switch to Raspberry, fill becomes Raspberry tint, plus a 24pt raspberry check badge overlapping the top-right corner with a 2.5pt Panel ring.
- **Photo frame**: white background, 6pt border and 6pt gutters between panels, 0 radius. Panel index tags are 20pt white squares with black digits.
- **Divider**: 4pt Raspberry line, overshoots the frame by 10pt top and bottom; handle is a 36pt Raspberry circle with a 2.5pt white ring and a horizontal-arrows glyph.
- **Primary button**: Raspberry, 8pt radius, 50–52pt tall, white 16pt semibold label, optional leading glyph. **Outline button**: transparent, 2pt white stroke, same geometry. Pairs sit side by side with 12pt gap.
- **Chips**: square, 34pt tall. Selected = white fill, black caps label. Idle = 2pt Hairline outline, white label. 10pt horizontal padding, 8pt gap; labels never truncate — the row of four must fit the 20pt page margins.
- **Top bar**: 48pt; hamburger left, Nav Caps title centred, 30pt raspberry circle action right. Editor variant: "Cancel" left, check circle right.
- **Bottom bar**: black, four line glyphs at 22pt with Tab labels; active is white with a 18×3pt raspberry underscore; inactive Tertiary.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt for text and controls; the charcoal panel ignores margins and spans the full width, with its tile grid inset 10pt.
- Tile grid: 3 columns, 14pt gaps, 22pt vertical padding inside the panel.
- Section gap 22pt; eyebrow sits 12pt above its content.

## 6. Data, Media & Interactive States

- **Hollow bars**: weekly bars are Tile-filled rectangles with a 2.5pt white outline, square ends; the current/best day is solid Raspberry. Value sits above in 12pt, weekday letter below in caps.
- **Split bar**: proportions are shown as a white-framed strip divided by 3pt white gutters — literally a split layout. Leading segment Raspberry, others Tile; labels inside in 12pt bold.
- **Rank rows**: 36pt outlined tile, title + grey descriptor, right-aligned count, 3pt progress line (Raspberry for rank 1, white for the rest) on a Raised track.
- **Artwork**: rendered locally as layered blurred wave strokes over a dark base, then a subtle bottom shade. Always clipped by a frame or the 16pt hero radius.

## 7. Do's & Don'ts

**Do**
- Keep tiles perfectly square with mitred corners and one consistent stroke weight per size.
- Let the raspberry divider overshoot the artwork — the overshoot is the signature.
- Keep chrome monochrome and let framed artwork carry every other hue.

**Don't**
- Don't round tiles, chips or frames; only buttons (8pt), the hero (16pt) and handles are rounded.
- Don't add shadows, glass materials or gradients to panels and bars.
- Don't use raspberry for decoration, long text, or more than one selection per group.
- Don't set headlines or body copy in expanded caps — caps are labels only.
