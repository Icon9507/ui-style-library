---
version: alpha
name: Graphite Verdict
description: "A near-black, showroom-quiet iOS style for a card pre-grading app: graphite slabs fanned three deep under a soft top glow, light-weight grotesk headlines split into a white line and a grey line, oversized thin numerals divided by hairlines, one warm-ivory pill per screen, and a single salmon tone reserved for money lost."
colors:
  primary: "#F3F1EA"
  accent: "#F2A28E"
  dark:
    canvas: "#0A0A0B"
    glow: "#1C1C1E"
    surface: "#151516"
    slab-top: "#262628"
    slab-bottom: "#18181A"
    slab-edge: "#3D3D41"
    label: "#2C2C2F"
    hairline: "#29292C"
    ink: "#F6F4EE"
    ivory: "#F3F1EA"
    on-ivory: "#111112"
    secondary: "#9A9A9F"
    tertiary: "#66666B"
    salmon: "#F2A28E"
typography:
  display: { fontFamily: SF Pro, fontSize: 35px, fontWeight: 300, lineHeight: 1.12, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro, fontSize: 36px, fontWeight: 300, lineHeight: 1.0, letterSpacing: -0.9px }
  slab-grade: { fontFamily: SF Pro, fontSize: 35px, fontWeight: 300, lineHeight: 1.0, letterSpacing: -1.2px }
  row-grade: { fontFamily: SF Pro, fontSize: 23px, fontWeight: 300, lineHeight: 1.0, letterSpacing: -0.4px }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 500, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.4 }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 400, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 1.6px }
  serial: { fontFamily: SF Mono, fontSize: 7.5px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0.6px }
  tab: { fontFamily: SF Pro, fontSize: 9px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 1.1px }
rounded:
  slab: 17px
  slab-label: 9px
  card-face: 7px
  pill: 20px
  chip: 9999px
  icon-button: 9999px
  tab-bar: 24px
  bar: 2px
spacing:
  margin: 22px
  slab-padding: 10px
  fan-offset: 142px
  figure-padding: 18px
  row-padding: 11px
  section-gap: 24px
  pill-height: 56px
  tab-height: 62px
---

# Design System: Graphite Verdict (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Graphite Verdict looks like a display case photographed at night. The canvas is near-black (`#0A0A0B`) with one soft radial lift (`#1C1C1E`, centred high, ~460pt radius) so the top third reads as lit glass rather than a flat void. Colour comes only from the illustrated card faces sealed inside graphite slabs; the chrome stays monochrome.

The signature is **the slab fan**: three graphite holders, the centre one full strength and forward, the two flanking ones 15% smaller, pushed 142pt outward and dimmed to 42% so they bleed off both edges. A slab is always locked to its given width and never stretches with its container. Each slab carries a darker label plate with the card name at left and a very large, very thin grade numeral at right, a small brand tab that pokes above the top edge, and a monospaced serial underneath the card.

Type is one family at two extremes: **light-weight display and numerals** that feel engraved, against **tiny tracked uppercase eyebrows** that feel like lab labels. Every headline is two lines: the first in ink, the second in grey. Warm ivory (`#F3F1EA`) is the only filled control; salmon (`#F2A28E`) appears only where money was lost or a flaw was found.

**Key Characteristics:**
- Graphite slabs: vertical gradient `#262628 → #18181A`, 1pt `#3D3D41` edge, 17pt continuous radius, darker `#2C2C2F` label plate
- Fan of three: centre slab forward with a deep black shadow, side slabs smaller, dimmed, cropped by the screen edge
- Two-tone headline: 31–35pt weight 300, line one ink, line two secondary grey
- Split figure band: two oversized thin numerals between full-width hairlines, divided by a 1pt vertical rule
- One ivory pill (56pt, 20pt radius, near-black label); secondary action is plain ink text beneath it
- Uppercase 10.5pt eyebrows tracked +1.6 above every block and as table headers
- Salmon strictly for negatives and flagged defects; gains stay ink white

## 2. Color Palette & Roles

### Ink & action
- **Ink** `#F6F4EE`: headline first line, numerals, row titles, positive money values.
- **Ivory** `#F3F1EA`: the single primary pill, the selected filter chip, positive chart bars, filled score ticks. Label on ivory is `#111112`.
- **Secondary** `#9A9A9F`: headline second line, body copy, eyebrows, lab-grade column.
- **Tertiary** `#66666B`: table headers, footnotes, serials, unselected tabs, legal text.

### Surfaces
- **Canvas** `#0A0A0B` + **Glow** `#1C1C1E` — the only background.
- **Slab** `#262628 → #18181A`, edge `#3D3D41`; **Label plate** `#2C2C2F`.
- **Hairline** `#29292C` (1pt) — figure band rules, table separators, tab bar outline.

### Accent discipline
- **Salmon** `#F2A28E` means loss: negative net values, the "lost" figure, negative chart bars, the last tick and note of a flagged subgrade. Never a button, never decoration, never more than one column of it per screen.
- Card faces may use any saturated colour; the chrome never borrows it.

Contrast: Ink on Canvas 18.1:1; Secondary on Canvas 7.2:1; Salmon on Canvas 9.6:1; Tertiary 3.6:1 is restricted to labels of 10pt+ that are never the sole carrier of meaning.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 31–35pt | 300 | −0.6 | Two-line, two-tone screen headline |
| Figure | SF Pro | 34–36pt | 300 | −0.9 | Split band numerals, expected net |
| Slab Grade | SF Pro | 35pt (scales with slab) | 300 | −1.2 | The grade on the label plate |
| Row Grade | SF Pro | 20–24pt | 300 | −0.4 | Grades and subgrades in tables |
| Body | SF Pro | 15–15.5pt | 400 | 0 | Supporting paragraph, 3pt line spacing |
| Pill | SF Pro | 17pt | 600 | 0 | Ivory pill; text action is 16–17pt 500 |
| Eyebrow | SF Pro | 10.5pt | 500 | +1.6 | Uppercase block labels and column heads |
| Serial | SF Mono | 7.5pt | 500 | +0.6 | Slab serial under the card |

Principles: big things are thin, small things are tracked. Never bold a numeral. Minus signs use the true `−` glyph.

## 4. Component & Surface Craft

- **Slab**: proportional to its width `w` (unit `k = w/200`). 10k side padding, 13k top; label plate 64k tall with 9k radius; card face `w − 20k` wide at 0.716 aspect with 7k radius; serial row 10k. Brand tab 36k × 18k, 6k radius, offset −9k so it straddles the top edge. Centre slab shadow `black 70% / r30 / y18`.
- **Ivory pill**: full width minus margins, 56pt, 20pt continuous radius, optional SF Symbol at 19pt. Only one per screen; the alternative sits below as bare ink text in a 46–54pt tap row.
- **Figure band**: hairline, two cells with 18pt vertical padding, 1pt vertical divider, hairline. Left cell flexes; right cell is fixed 142–158pt with 18–20pt leading inset. Eyebrow under each numeral in tertiary.
- **Table row**: 26–30pt card thumbnail, title + meta stack, then right-aligned fixed columns. 1pt hairline above every row and after the last. Column heads are tertiary eyebrows aligned to the same widths.
- **Tab bar**: floating 62pt bar, 24pt radius, `#161617` with hairline, 22pt side margins; 18pt glyph over a 9pt tracked uppercase label; selected is ink, others tertiary. No pill highlight.

## 5. Layout, Spacing & Rhythm

- Screen margin 22pt everywhere; horizontal slab rail scrolls edge to edge with 22pt content inset and 14pt gaps.
- Cover is centre-aligned; every other screen is strictly left-aligned with numbers right-aligned in columns.
- Bottom inset ≥ 110pt on tabbed screens; the detail screen pins its pill over a canvas fade instead of a tab bar.

## 6. Data, Media & Interactive States

- **Net bars**: one bar per submission in the order they came back, max 10pt wide, 2pt radius, diverging from a 1pt `#3D3D41` zero line with a 1.5pt gap. Above zero ivory, below zero salmon. Linear scale; only the best and worst bars carry a direct label. Month ticks every other month (JAN, MAR … NOV) in tertiary. No gridlines, no legend.
- **Score ticks**: ten 14pt-tall segments with 3pt gaps on a white 12% track; segments fill bottom-up, the last one partially for fractional scores. A flagged subgrade turns its final segment and its note salmon.
- **Pressed**: pill scales to 0.98 and drops to 92% opacity; rows gain a white 4% fill. **Disabled** pill: white 14% fill with tertiary label.

## 7. Do's & Don'ts

**Do**
- Let slabs overflow the screen edge; a cropped, dimmed neighbour is what makes the centre one feel physical.
- Split every headline into an ink line and a grey line.
- Keep numerals thin and large, with a tracked eyebrow directly beneath.
- Show losses as plainly as gains — salmon, true minus sign, same size.

**Don't**
- Don't tint chrome with card colours, and don't add a brand hue; the palette is black, greys, ivory, salmon.
- Don't use salmon for emphasis, warnings unrelated to money or flaws, or any button.
- Don't wrap tables or figures in rounded cards; only slabs have surfaces.
- Don't use bold numerals, gradients on text, or green for positive values.
