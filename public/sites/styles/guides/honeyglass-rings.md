---
version: alpha
name: Honeyglass Rings
description: "A dark-only instrument for arranging live things by feel: a near-black #111111 stage where molten honey and milky mint glass blobs glow through their own blurred halos, tethered by 0.75pt white hairline rings and tiny two-character node chips. Every word is lowercase monospace in three greys; colour exists only as emitted light, never in chrome, text or buttons."
colors:
  primary: "#F2F2F2"
  accent: "#FDB751"
  dark:
    canvas: "#111111"
    control: "#323232"
    glass: "#1E1E1E"
    glass-keyline: "#FFFFFF1A"
    segment-active: "#4A4A4A"
    hairline: "#FFFFFF24"
    ink: "#F2F2F2"
    secondary: "#8C8C8C"
    tertiary: "#5C5C5C"
    ink-on-glow: "#1C1204"
    honey-core: "#FFDD66"
    honey-body: "#FDB751"
    honey-edge: "#E2812F"
    mint-milk: "#DDF1E8"
    mint-body: "#9CC7B8"
    mint-edge: "#5F9186"
    ember: "#8E5943"
    ember-deep: "#2E1B16"
  light:
    canvas: "#111111"
    control: "#323232"
    glass: "#1E1E1E"
    glass-keyline: "#FFFFFF1A"
    segment-active: "#4A4A4A"
    hairline: "#FFFFFF24"
    ink: "#F2F2F2"
    secondary: "#8C8C8C"
    tertiary: "#5C5C5C"
    ink-on-glow: "#1C1204"
    honey-core: "#FFDD66"
    honey-body: "#FDB751"
    honey-edge: "#E2812F"
    mint-milk: "#DDF1E8"
    mint-body: "#9CC7B8"
    mint-edge: "#5F9186"
    ember: "#8E5943"
    ember-deep: "#2E1B16"
typography:
  hero-figure: { fontFamily: SF Mono, fontSize: 56px, fontWeight: 300, lineHeight: 1.0, letterSpacing: 1.5px }
  glow-figure: { fontFamily: SF Mono, fontSize: 44px, fontWeight: 300, lineHeight: 1.0, letterSpacing: 1px }
  screen-line: { fontFamily: SF Mono, fontSize: 22px, fontWeight: 400, lineHeight: 1.2, letterSpacing: 0.2px }
  unit: { fontFamily: SF Mono, fontSize: 13px, fontWeight: 400, lineHeight: 1.0, letterSpacing: 0px }
  item-title: { fontFamily: SF Mono, fontSize: 12.5px, fontWeight: 600, lineHeight: 1.3, letterSpacing: 0px }
  row: { fontFamily: SF Mono, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.3, letterSpacing: 0px }
  meta: { fontFamily: SF Mono, fontSize: 11px, fontWeight: 400, lineHeight: 1.35, letterSpacing: 0.2px }
  label: { fontFamily: SF Mono, fontSize: 10.5px, fontWeight: 400, lineHeight: 1.3, letterSpacing: 0.3px }
  segment: { fontFamily: SF Mono, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0.2px }
  axis: { fontFamily: SF Mono, fontSize: 9.5px, fontWeight: 400, lineHeight: 1.0, letterSpacing: 0.2px }
  code: { fontFamily: SF Mono, fontSize: 9px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0px }
rounded:
  plate: 0px
  blob-shell: 9999px
  chip: 9999px
  control: 9999px
  strip: 23px
  capsule: 28px
  segment: 22px
  dot: 9999px
spacing:
  margin: 28px
  plate-gutter: 16px
  section-gap: 32px
  row-height: 29px
  control-size: 36px
  chip-size: 26px
  strip-height: 46px
  capsule-height: 56px
---

# Design System: Honeyglass Rings (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

A dark room seen through warm glass: bare `#111111` edge to edge. On it float **blobs**: soft irregular rounds of molten honey (on), milky mint (cool) or dull ember (off), each a body with a hot core set low-right inside a translucent shell ~10% wider with a 1pt light rim, throwing a wide halo of its own hue. Blobs overlap freely; importance is size and brightness only.

**Rings** carry structure: 0.75pt white-14% concentric circles around a small target mark, cropped by the screen edges, labelled `2 m`/`4 m` in tertiary mono; one bright arc ends in a 5pt dot. **Node chips** (`r1`) sit on rims like pins. One lowercase mono in three greys; a two-line sentence replaces a title. Colour is only emitted light.

**Key Characteristics:**
- Dark only `#111111`; only surfaces are glass bars and 36pt `#323232` round controls
- Honey and mint blobs with own-hue halos (blur 48pt, ~40%)
- 0.75pt hairline rings around a 10pt target, cropped by edges
- Node chips 22–38pt glass, two-char mono code; selected = solid white
- All lowercase SF Mono; figures Light 300; max weight 600
- Square 0-radius plates, 2 columns, 16pt gutter, mono caption
- Beads on stems as the bar chart; hairline key–value rows
- Max two glowing hues per stage; chrome never coloured

## 2. Color Palette & Roles

**Single mode: dark.** `light` mirrors `dark`; force `.preferredColorScheme(.dark)`.

### Ink
- **Ink** `#F2F2F2`: screen line, figures, values, active labels.
- **Secondary** `#8C8C8C`: meta lines, row labels, caption line 2.
- **Tertiary** `#5C5C5C`: ring distances, axes, section heads, inactive segments.
- **Ink on glow** `#1C1204`: any text on a lit honey blob.

### Surfaces
- **Canvas** `#111111` only. **Control** `#323232` round buttons.
- **Glass** `#1E1E1E` 70% over dark material, 0.75pt keyline white 10%.
- **Segment active** `#4A4A4A` inner capsule. **Hairline** white 14%: rings, rows, stems.

### Accent discipline
- **Honey** = on/warm/primary series: `#FFDD66` core → `#FDB751` → `#E2812F`.
- **Mint** = cool/secondary series: `#DDF1E8` → `#9CC7B8` → `#5F9186`.
- **Ember** = off: `#8E5943` → `#2E1B16`, halo ≤ 20%.
- 6pt legend dots are the only colour beside text. Plates may use any hue; chrome never.

Contrast: Ink/Canvas 17:1; Secondary 5.9:1; Tertiary 2.9:1 (metadata only, never tappable).

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero Figure | SF Mono | 56pt | 300 | +1.5 | Stat; 13pt unit |
| Glow Figure | SF Mono | 44pt | 300 | +1 | On a blob |
| Screen Line | SF Mono | 22pt | 400 | +0.2 | 2 lines max |
| Item Title | SF Mono | 12.5pt | 600 | 0 | Captions |
| Row | SF Mono | 12.5pt | 400 | 0 | Rows |
| Meta | SF Mono | 11pt | 400 | +0.2 | Subtitles, legend |
| Label | SF Mono | 10.5pt | 400 | +0.3 | Heads, counts |
| Segment | SF Mono | 10.5pt | 500 | +0.2 | Tabs |
| Axis | SF Mono | 9.5pt | 400 | +0.2 | Axes, rings |
| Code | SF Mono | 9pt | 500 | 0 | Chip codes |

Principles: one family, all lowercase (Menlo fallback); no capitals, no second family, nothing above 600; figures tabular. Current axis letter Ink 600. **Chinese:** PingFang SC Regular at the same size with mono Latin figures and codes; line height 1.45, tracking 0.

## 4. Component & Surface Craft

- **Blob**: irregular path (5 points, ±12% jitter); radial core → body → edge, centre offset (+18%, +22%). Shell: path ×1.1, hue 18%, 1pt rim white 25%. Halo: hue 40%, blur 48pt, ×1.35. Hero 150–220pt; peers 60–150pt.
- **Rings**: 0.75pt circles, radii step ~60pt, around a 10pt target (1pt ring + 3pt dot). Bright arc 1.25pt `#F2F2F2`, round cap, 5pt end dot.
- **Node chip**: 26pt glass circle, 0.75pt keyline; selected `#F2F2F2` fill, `#111111` code. Name 11pt Ink + value 10.5 Secondary, 8pt right.
- **Round control**: 36pt `#323232`, 16pt Ink glyph, 28pt from edge. Logo: two overlapping circles.
- **Plate**: square, 0 radius, 165pt wide. Caption 10pt below: title 12.5/600, meta 10.5 Secondary. `• new` tag 9pt, inset 6pt.
- **Mini strip**: 46pt, 23pt radius, glass, 8pt above capsule; title + meta left, pause right; honey wash when playing.
- **Tab capsule**: 56pt, 28pt radius, glass, 28pt margins, 2 segments; active inner `#4A4A4A` capsule, 6pt inset. Glyph 16pt over label.
- **Range control** (`day / week / month`): same, 42pt, 3 segments. **Action pair** (`— cooler / + warmer`): active side gets a honey halo from below, never a fill.
- **Hairline rows**: 32pt, 0.75pt separators, label 11pt Secondary left, value 12.5 Ink right.

## 5. Layout, Spacing & Rhythm

- Margin 28pt; gutter 16pt; section gap 32pt; rhythm on multiples of 4.
- Screen line 26pt below top chrome; meta 8pt under it.
- Stage takes ~55% of height, bleeds off edges.
- Stats: label→figure 6pt, →legend 14pt, →chart 40pt, →rows 24pt; rows 29pt pitch.
- Bottom inset ≥ 130pt so content scrolls under the glass. Leave black empty; halos are the only texture.

## 6. Data, Media & Interactive States

- **Beads on stems**: 7 columns; honey bead 22–40pt, size + height encode value; 0.75pt stem to baseline; value 9.5pt above, today Ink 600.
- **Companion line**: 0.75pt mint polyline, 5pt `#9CC7B8` points, labels 9.5pt below; no fill, no grid.
- **Row bars**: 1pt hairline track, 1.5pt honey fill, 5pt honey end dot; 18pt chip at row start.
- **Dial**: blob centred inside a ring arc labelled min/max (`16°`/`26°`); bright arc + `now` dot; chip rides the ring at target.
- **Status**: glow only — on honey, off ember + `off` text; no badges, no red/green.
- **Selected**: chip solid white; lighter inner capsule; blob halo +15%. **Pressed**: scale 0.97, spring 0.35/0.7.
- **Empty**: one ember shell outline on rings + one Secondary line. **Motion**: blobs breathe 1.0↔1.03 over 5s; honour Reduce Motion.

## 7. Do's & Don'ts

**Do**
- Let light carry all colour: honey on, mint cool, ember off.
- Keep every string lowercase mono, tabular figures.
- Anchor structure with hairline rings and node chips.
- Use glass strip + capsule for bottom chrome.
- Encode importance by blob size and brightness only.

**Don't**
- Don't use cards or filled panels.
- Don't round the corners of catalogue plates.
- Don't use uppercase or title case, or a sans or serif headline.
- Don't colour text or buttons.
- Don't draw flat hard circles for blobs; no drop shadows.
- Don't put over two glowing hues on a stage.
- Don't ship a light appearance.
