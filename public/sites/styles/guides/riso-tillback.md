---
version: alpha
name: Riso Tillback
description: "A printed-poster take on consumer finance for iOS: ivory paper canvas, a forest-green risograph stipple cloud, and hand-cut money objects (card, wallet, torn receipt, cheque) in forest green and vermilion orange. One bright 'go' green capsule carries every primary action; tight bold grotesk headlines do the talking. Grain is drawn, never photographed — every tinted surface carries a directional dot shade."
colors:
  primary: "#10AB2E"
  accent: "#F0521B"
  light:
    canvas: "#FBFAEE"
    surface: "#FFFFFA"
    well: "#F1F0DF"
    hairline: "#E2E1CC"
    ink: "#15211A"
    secondary: "#667066"
    tertiary: "#9BA398"
    go: "#10AB2E"
    forest: "#1F5E3B"
    pine: "#0F3D27"
    mint: "#DCEFD0"
    mint-deep: "#BFDDB4"
    vermilion: "#F0521B"
    amber: "#F68B1E"
    ember: "#C53A10"
    blush: "#FADDCB"
  dark:
    canvas: "#0E1711"
    surface: "#16221A"
    well: "#1C2A21"
    hairline: "#2A3A2F"
    ink: "#F3F2E2"
    secondary: "#A2AC9F"
    tertiary: "#6E786D"
    go: "#22C343"
    forest: "#2B7447"
    pine: "#0A2A1B"
    mint: "#22382A"
    mint-deep: "#2F4B38"
    vermilion: "#FF6A33"
    amber: "#FFA037"
    ember: "#FFB08A"
    blush: "#43241A"
typography:
  display: { fontFamily: SF Pro, fontSize: 37px, fontWeight: 700, lineHeight: 1.08, letterSpacing: -1.1px }
  title: { fontFamily: SF Pro, fontSize: 33px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -1.0px }
  figure: { fontFamily: SF Pro, fontSize: 58px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -2.2px }
  wordmark: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.9px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2, letterSpacing: -0.4px }
  row-title: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.25, letterSpacing: -0.2px }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  chip: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  tile: 15px
  row: 24px
  card: 28px
  hero: 30px
  chip: 9999px
  pill: 9999px
spacing:
  margin: 20px
  cover-margin: 24px
  card-padding: 18px
  hero-padding: 22px
  row-gap: 10px
  section-gap: 28px
  pill-height: 62px
  tab-height: 62px
---

# Design System: Riso Tillback (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Tillback is a fictional product that finds settlements, refunds and unclaimed property a person is owed.

## 1. Visual Theme & Atmosphere

Tillback looks like a two-colour risograph poster that happens to be an app. The canvas is ivory paper (`#FBFAEE`) with a faint green cast — never white. Onto it is "printed" a **forest-green stipple cloud**: a soft blurred green mass overprinted with thousands of 1–2pt dots whose density falls off toward the paper, then knocked back with a sparse layer of paper-coloured dots so the solid area still breathes.

Floating in that cloud are **hand-cut money objects** — a green card with an amber chip, a vermilion wallet, a blush receipt with a torn zig-zag edge, a mint cheque with a scribbled signature — built from flat shapes, short gradients and a directional dot shade. No photos, no glassy 3D, no emoji.

Under the illustration everything goes quiet: a tight bold grotesk headline in near-black green ink, one sentence of grey, and a single saturated **go-green capsule**.

**Key Characteristics:**
- Ivory canvas `#FBFAEE`; cards are `#FFFFFA` with a 1pt `#E2E1CC` hairline and no shadow
- Two inks only: forest green family (`#1F5E3B` / `#0F3D27` / `#DCEFD0`) and vermilion family (`#F0521B` / `#F68B1E` / `#FADDCB`)
- Go green `#10AB2E` reserved for the primary capsule, the wordmark, the selected tab and "money in" figures
- Stipple grain on every tinted surface: hero panels, icon tiles, chart bars, stat tiles
- Bold 700 headlines with strong negative tracking (−1.0 to −2.2); cents rendered smaller and lighter than dollars
- Illustrated objects are always tilted (7°–58°) and may bleed off an edge

## 2. Color Palette & Roles

### Paper & ink
- **Canvas** `#FBFAEE`: the only page background.
- **Surface** `#FFFFFA`: list rows, chart card, circular buttons, floating tab capsule.
- **Well** `#F1F0DF`: the borderless facts strip and other recessed groups.
- **Hairline** `#E2E1CC` (1pt): row and card outlines, gridlines, dividers.
- **Ink** `#15211A`: headlines, amounts, the selected filter chip fill.
- **Secondary** `#667066` / **Tertiary** `#9BA398`: explanations / axis labels, cents, legal copy.

### Green ink
- **Go** `#10AB2E`: primary capsule, wordmark, selected tab, completed-check bullets, estimated payout.
- **Forest** `#1F5E3B`: hero panels, peak chart bar, done timeline nodes, avatar.
- **Pine** `#0F3D27`: stipple shade over forest, hard offset shadows under objects.
- **Mint** `#DCEFD0` / **Mint Deep** `#BFDDB4`: calm status chips, ordinary chart bars, the cheque.

### Vermilion ink
- **Vermilion** `#F0521B`: urgency — "Ready to file", "9 days left", the current-month bar, the active timeline node.
- **Amber** `#F68B1E`: card chip, cheque amount box, third data series.
- **Ember** `#C53A10`: stipple shade over vermilion, warning text on blush.
- **Blush** `#FADDCB`: receipt paper, soft warning chips and tiles.

Rule of thumb: green means *settled or safe*, vermilion means *act now*.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro | 58pt | 700 | −2.2 | Lifetime recovered total |
| Display | SF Pro | 37pt | 700 | −1.1 | Cover headline, two lines |
| Title | SF Pro | 33pt | 700 | −1.0 | Screen titles and feed greeting |
| Section | SF Pro | 20pt | 700 | −0.4 | Group headings |
| Row title | SF Pro | 16.5pt | 600 | −0.2 | Company names, amounts (700) |
| Button | SF Pro | 17pt | 600 | 0 | Capsule labels, Title Case |
| Body | SF Pro | 15.5pt | 400 | 0 | Descriptions, 3pt extra leading |
| Meta | SF Pro | 13pt | 400–500 | 0 | Sub-lines, legal, captions |
| Chip | SF Pro | 11.5pt | 600 | 0 | Status capsules |

Principles: headlines are sentence case and always bold; no all-caps, no serif. Money uses `.monospacedDigit()` in rows; in figures the cents drop to roughly half size and shift to a lighter tone (tertiary on paper, mint on forest).

## 4. Component & Surface Craft

- **Primary capsule**: full width, 62pt tall, `#10AB2E`, white 17/600 label, no shadow, no gradient. One per screen.
- **Green hero panel**: 30–32pt radius, forest gradient (`#2B7447 → #1F5E3B → #0F3D27`), pine stipple pooling in one corner and mint stipple in the opposite; holds one figure, one sentence, one paper capsule and an optional outlined ghost capsule. An illustrated object may crop into a corner but must never sit under the text.
- **Claim row**: surface card, 24pt radius, 14pt padding. 50pt grained icon tile → company + one-line reason + a tertiary timing line (each a single line, never truncated mid-word) → right-aligned amount with a 22pt status chip underneath.
- **Filter chips**: 38pt capsules; selected = ink fill with paper label, others surface + hairline; count sits after the label in a dimmer tone.
- **Facts strip**: borderless well, three equal columns split by 1pt hairlines; label 12.5 above value 19/700.
- **Timeline**: 22pt nodes on a 2pt rail — done = forest with mint check, current = vermilion with white dot, upcoming = dashed tertiary ring.
- **Tab capsule**: floating, surface + hairline + soft pine shadow (`10% / r18 / y8`); the selected item expands into a go-green capsule with icon + label, others are icon-only in secondary.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (24pt on the cover); card padding 18pt; hero padding 22pt.
- Rows stack with a 10pt gap; sections are separated by 28pt; headline-to-hero is 20pt.
- Cover composition: illustration occupies the top ~60%, text block is left-aligned and anchored to the bottom safe area, with clear air between the wordmark and the lowest illustrated object; the stipple cloud enters from the top-right corner and dissolves toward bottom-left.
- Sticky bottom elements (tab capsule, filing CTA) sit in a `safeAreaInset`; the CTA rests on a canvas fade rather than a bar.

## 6. Data, Media & Interactive States

- **Bars**: top-rounded 9pt columns, 9pt gap, on a 1.5pt ink baseline. Ordinary months are mint-deep with forest grain, the best month is forest, the current month is vermilion; only those two carry value labels. Gridlines are 1pt hairlines with right-hand tertiary labels.
- **Share bar**: an 18pt segmented capsule strip (forest / vermilion / amber, 4pt gaps) followed by legend rows with amount and percentage.
- **Stipple recipe**: deterministic seeded dots, 0.8–2.4pt, density = distance falloff from one anchor corner; shade ink is always the darker sibling of the base colour.
- **Illustration shadows**: soft coloured drop (same-family ink at 18–25%) or a hard pine offset for a print-misregistration feel.
- **Pressed**: scale 0.97 and 8% darker fill. **Disabled capsule**: mint fill with forest 50% label.

## 7. Do's & Don'ts

**Do**
- Keep the palette to two inks plus paper; mix by overprinting dots, not by adding hues.
- Give every tinted surface some grain so it feels printed.
- Tilt illustrated objects and let at least one bleed off an edge.
- Reserve go green for the one thing the user should tap.

**Don't**
- Don't use pure white, cool greys, blue, or purple anywhere.
- Don't add blur-glass materials, glossy gradients or neumorphic shadows.
- Don't put drop shadows on cards — hairlines only; shadows belong to illustrations and the tab capsule.
- Don't use vermilion for more than one urgent thing per row or section.
- Don't use system `List`/`Form` styling, large nav bars or all-caps eyebrows.
