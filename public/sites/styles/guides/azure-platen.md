---
version: alpha
name: Azure Platen
description: "A dark document-scanner style: graphite-black canvas, near-black tiles outlined by a 1pt white hairline, and one saturated azure that does all the talking — tool glyphs, the selected tab, the split 'New Scan' pill and a glowing scan beam that sweeps across cream paper. The only other colour is a fan of saturated file-format tags (PDF red, DOC blue, XLS green, TXT lime, JPG orange) shaped like sheets with a folded corner."
colors:
  primary: "#2F9BF2"
  accent: "#E5484D"
  dark:
    canvas: "#0B0C0E"
    surface: "#17181B"
    raised: "#202226"
    bar: "#131416"
    hairline: "#FFFFFF1A"
    hairline-soft: "#FFFFFF0F"
    ink: "#FFFFFF"
    secondary: "#9A9FA8"
    tertiary: "#62666E"
    azure: "#2F9BF2"
    azure-deep: "#1668C9"
    azure-tint: "#2F9BF224"
    paper: "#F6F4EE"
    paper-ink: "#2A2C31"
    bar-idle: "#2C2F35"
    format-pdf: "#E5484D"
    format-doc: "#2F7DE1"
    format-xls: "#2FA84F"
    format-txt: "#A3C51C"
    format-jpg: "#F27A1A"
    format-zip: "#3D4C90"
  cover:
    sky-top: "#1C7BE0"
    sky-mid: "#1456A8"
    sky-low: "#0A1D3A"
    sky-floor: "#070B14"
typography:
  display: { fontFamily: SF Pro, fontSize: 38px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro, fontSize: 52px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -1.5px }
  title: { fontFamily: SF Pro, fontSize: 26px, fontWeight: 600, lineHeight: 1.15, letterSpacing: -0.3px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 600, lineHeight: 1.2 }
  tile-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  caption: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 400, lineHeight: 1.2 }
  badge: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.2px }
  tab: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  paper: 8px
  split-seam: 6px
  export-chip: 18px
  tile: 22px
  card: 26px
  preview: 28px
  bed: 40px
  pill: 9999px
spacing:
  margin: 16px
  tile-gap: 10px
  tile-padding: 14px
  card-padding: 20px
  section-gap: 24px
  tile-height: 106px
  row-height: 76px
  pill-height: 56px
  cta-height: 60px
---

# Design System: Azure Platen (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Azure Platen looks like the inside of a flatbed scanner with the lid down: almost black, quiet, and then a single line of blue light moves across the glass. The canvas is graphite black (`#0B0C0E`). Tiles sit one step lighter (`#17181B`) and are separated from the canvas by a 1pt white hairline at 10% rather than by shadow — the surface is flat, like matte plastic.

The signature is **the beam**: a 3pt azure capsule that fades out at both ends, a white-hot core, a 10pt azure glow, and a blue wash falling away beneath it (42% → 0%). It always crosses a sheet of warm cream paper (`#F6F4EE`), which is the only light surface in the product. Everything the beam has passed is "scanned"; the wash tells you which side that is.

Colour is strictly rationed. **Azure `#2F9BF2`** carries every interactive meaning. The one exception is the **format tags** — small saturated sheets with a folded corner and a heavy white label. They are identity colours for file types, never decoration, and on the cover they fan out of the paper along the right edge, growing as they descend.

**Key Characteristics:**
- Graphite canvas `#0B0C0E`; tiles `#17181B` with a 1pt `white 10%` hairline, no shadow
- One accent, azure `#2F9BF2`, for glyphs, selected tab, pills, beam and the highlighted bar
- Scan beam: 3pt glowing capsule + blue wash below, always over cream paper
- Folded-corner format tags in six saturated identity colours with 800-weight white labels
- Split pill: main action and chevron as two azure segments, 2pt seam, 6pt inner radii
- Canvas-drawn paper: cream sheet, dark title block, grey rule lines, azure signature flourish

## 2. Color Palette & Roles

### Ground
- **Canvas** `#0B0C0E` — every in-app screen. The home screen adds a barely visible `#12161C` lift at the top.
- **Surface** `#17181B` — tool tiles, list cards, stat cards, circular icon buttons, the PLUS capsule.
- **Hairline** `white 10%` (1pt) outlines every tile; **Hairline-soft** `white 6%` for row separators and chart gridlines.

### Text
- **Ink** `#FFFFFF`: titles, tile names, figures, unselected tab labels (at 86%).
- **Secondary** `#9A9FA8`: tile captions, file metadata, units, legend labels.
- **Tertiary** `#62666E`: axis labels, row overflow glyphs. Metadata only.

### Azure
- **Azure** `#2F9BF2`: tool glyphs, selected tab, CTA and split pill fills, beam, highlighted bar, sparkline, selected export chip border, delta chip text.
- **Azure tint** `azure 12–14%`: delta chip and selected export chip backgrounds.

### Format identity
PDF `#E5484D` · DOC/DOCX `#2F7DE1` · XLS `#2FA84F` · TXT `#A3C51C` · JPG `#F27A1A` · ZIP `#3D4C90`. Used only on format tags, the 15pt format chip on a file thumbnail, and the "Exported as" mix bar. The Convert tool glyph may borrow PDF red; no other UI element may.

## 3. Typography & Hierarchy

SF Pro throughout, set heavier than usual: the house weight is **600**, regular is reserved for captions and metadata.

| Role | Size | Weight | Tracking | Use |
|---|---|---|---|---|
| Display | 38pt | 600 | −0.8 | Cover headline, two centred lines; second line azure |
| Figure | 52pt | 600 | −1.5 | Hero stat numeral, monospaced digits |
| Title | 26pt | 600 | −0.3 | Screen title, top-left |
| Section | 20pt | 600 | 0 | "Quick Tools", "Recent" |
| Tile Title | 17pt | 600 | 0 | Tool name, card heading |
| Row Title | 16pt | 600 | 0 | File name, one line, truncates |
| Pill | 17–18pt | 600 | 0 | Button labels |
| Body | 17pt | 400 | 0 | Cover sub-copy at white 72% |
| Meta | 13pt | 400 | 0 | `6 pages · 2.4 MB · Today, 09:42` |
| Badge | 27% of tag width | 800 | +0.2 | Format tag label, always caps |

Principles: title case for tools and sections; three-letter caps only inside format tags and the PLUS capsule. All counts, sizes and times use `.monospacedDigit()`. Two-tone headlines put the verb or promise in azure.

## 4. Component & Surface Craft

- **Tool tile**: 106pt tall, 22pt continuous radius, 14pt padding. Azure SF Symbol (23pt semibold) top-left, title and caption pinned to the bottom. Three per row, 10pt gaps.
- **File row**: 76pt. 40×52 paper thumbnail with a 15pt format chip overhanging its bottom-right corner; title + meta; tertiary ellipsis. Rows share one 24pt card; separators start at the text edge.
- **Format tag**: sheet silhouette, top-right corner clipped at 30% width, fold drawn as `black 22%`; label or glyph sits 14% below centre. Shadow `black 35%`. Height = 1.16 × width.
- **Split pill**: 56pt tall. Main segment radii 28/28/6/6, chevron segment 54pt wide with mirrored radii, 2pt gap. Floats bottom-right, 16pt above the tab bar.
- **CTA pill**: 60pt full-width capsule, azure with a 1-step lighter top, label + trailing arrow.
- **Tab bar**: three equal items, 20pt glyph over 12.5pt label; selected is azure, others white 86%. No pill, no blur.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt — tighter than iOS default so three tool tiles fit at a comfortable width.
- Tile gap 10pt everywhere (grid, stat pairs, export chips, stacked cards).
- Section head sits 24pt below the previous block and 12pt above its content.
- Card padding 20pt; tile padding 14–16pt.

## 6. Data, Media & Interactive States

- **Week bars**: 26pt wide, top radius 8, bottom 3. Idle bars `#2C2F35 → #24262B`; the peak day is azure with a glow and its value printed above in Ink. Three soft gridlines; day labels tertiary, peak day Ink semibold.
- **Delta chip**: 26pt capsule, azure tint fill, azure text with an up-right arrow. Never red or green.
- **Mix bar**: 14pt tall, segments in format colours, 3pt gaps, 5pt radii; legend below as swatch + label + count in four equal columns.
- **Export chip**: 76pt tall, 18pt radius; selected = azure 1.5pt border + azure 12% fill + Ink label.
- **Page preview**: 396pt tall, 28pt radius. Status capsules (28pt, `black 55%`) sit in a row 14pt from the top; the paper and its viewfinder corners are dropped 18pt so they start below that row and never touch it. The beam's wash is clipped to the paper width.
- **Page strip**: 46×60 thumbnails with a 6pt gap so six pages plus the add button fit inside the 16pt margins; selected page = 2pt azure outline, others at 55%.
- **Selected state** is always azure (fill, ring or glyph); **pressed** scales to 0.97.

## 7. Do's & Don'ts

**Do**
- Let the beam cross paper wherever a document is being captured or shown at hero size.
- Keep tiles flat: hairline outline, no drop shadow, no gradient fill.
- Use format colours only to name a file type.
- Split the primary action when it has variants — never hide them in a long-press.

**Don't**
- Don't introduce a second accent; warnings and successes are still azure or white.
- Don't put the azure sky gradient behind in-app screens — it belongs to the cover.
- Don't draw paper pure white or give it a visible border; cream plus shadow is enough.
- Don't use blur materials or a floating capsule for the tab bar.
