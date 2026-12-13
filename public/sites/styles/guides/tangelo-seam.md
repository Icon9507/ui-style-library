---
version: alpha
name: Tangelo Seam
description: "A bright, image-first iOS style for a room-restyling product: warm paper-white canvas with a faint apricot glow, full-width picture cards with 28pt corners, and one recurring gesture — a 2pt white seam that splits every picture into before and after. Heavy geometric sans headlines, frosted glass pills sitting on the imagery, a black credit pill with a gold coin, and a single tangelo orange for everything that is active."
colors:
  primary: "#16140F"
  accent: "#F2551E"
  light:
    canvas: "#FAFAF6"
    surface: "#FFFFFF"
    well: "#F1EFE8"
    hairline: "#E9E6DE"
    ink: "#16140F"
    secondary: "#6F6B62"
    tertiary: "#A8A49A"
    accent: "#F2551E"
    accent-soft: "#EE8A4E"
    accent-tint: "#FDE9DD"
    glow: "#FFF0CC"
    coin: "#F7B500"
    pill-black: "#121110"
  dark:
    canvas: "#121110"
    surface: "#1D1B18"
    well: "#292622"
    hairline: "#34312C"
    ink: "#F6F4EE"
    secondary: "#A5A096"
    tertiary: "#6E6A62"
    accent: "#FF6A33"
    glow: "#3A2C14"
    coin: "#F7B500"
typography:
  wordmark: { fontFamily: SF Pro, fontSize: 27px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.6px }
  display: { fontFamily: SF Pro, fontSize: 33px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  screen-title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.4px }
  figure: { fontFamily: SF Pro, fontSize: 54px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1.5px }
  title: { fontFamily: SF Pro, fontSize: 23px, fontWeight: 800, lineHeight: 1.15, letterSpacing: -0.4px }
  card-title: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 700, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.3 }
  tab: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  picture-card: 28px
  hero: 30px
  card: 26px
  icon-tile: 12px
  thumb: 27%
  pill: 9999px
spacing:
  margin: 18px
  card-gap: 12px
  card-padding: 18px
  chip-height: 46px
  cta-height: 60px
  thumb: 62px
  seam: 2px
---

# Design System: Tangelo Seam (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The demo product is a fictional room-restyling app called **Halden**.

## 1. Visual Theme & Atmosphere

Tangelo Seam is a picture book with one trick. The canvas is a warm paper white (`#FAFAF6`) that blooms into a soft apricot radial glow (`#FFF0CC`) behind headlines — late-morning sun on a painted wall. Almost everything on top of it is a **picture card**: full content width, 28pt continuous corners, no border, with the image running edge to edge.

The signature move is **the seam**. Every picture is two pictures: the room as it is on the left, the room as it could be on the right, divided by a 2pt white vertical rule with a 6pt soft shadow on its left edge. It sits off-centre (42–60%) so stacked cards never look mechanical; on detail it grows a 44pt white handle.

Chrome sits *on* the pictures: frosted glass pills, a white icon tile, white bold titles over a bottom-up black scrim. Off the pictures the UI is plain — heavy sans in near-black ink, white capsule chips, and one hot colour: tangelo orange (`#F2551E`) for whatever is active. A black credit pill with a gold coin is the only other saturated object.

**Key Characteristics:**
- Paper-white canvas `#FAFAF6` with an optional apricot radial glow (`#FFF0CC`, 300–330pt radius)
- Before/after seam: 2pt white rule at 95% opacity, off-centre allowed (0.42–0.60)
- Style thumbnails: 62pt squares, 27% corner radius, 2pt white border; selected = 3pt tangelo

## 2. Color Palette & Roles

### Ink & neutrals
- **Ink** `#16140F`: wordmark, headlines, figures, chip labels, neutral bars in charts.
- **Secondary** `#6F6B62` captions and unselected tabs; **Tertiary** `#A8A49A` axis labels and chevrons.
- **Hairline** `#E9E6DE` (0.5pt): tab bar top, row separators, outlined round buttons.

### Surfaces
- **Canvas** `#FAFAF6` page; **Surface** `#FFFFFF` chips, data cards, tab bar, icon tiles.
- **Well** `#F1EFE8` ring tracks, empty bars, neutral tiles. **Glow** `#FFF0CC` radial only, never a flat fill.

### Accent discipline
- **Tangelo** `#F2551E`: primary CTA fill, selected tab, selected thumbnail ring, the peak bar, the lead percentage, the progress dash, the wordmark dot.
- **Tangelo soft** `#EE8A4E`: first line of a two-tone headline — text only. **Tint** `#FDE9DD`: tag and delta capsules.
- **Coin** `#F7B500`: the credit coin and the bolt inside the credit ring. Nothing else.
- **Pill black** `#121110`: the credit pill only.

Room palettes (oat/clay, citrus, teal, plum) live inside pictures and thumbnails, never in chrome. White on Tangelo is 3.6:1, so CTA labels are 17pt bold or larger.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro | 27pt | 800 | +0.6 | All-caps product name with a tangelo dot |
| Display | SF Pro | 33pt | 700 | −0.6 | Two-line cover headline, line 1 tangelo-soft, line 2 ink |
| Screen title | SF Pro | 30pt | 800 | −0.4 | "Insights" |
| Figure | SF Pro | 54pt | 800 | −1.5 | Hero stat; tile figures drop to 26pt |
| Title | SF Pro | 23pt | 800 | −0.4 | Detail name, one line |
| Card title | SF Pro | 18pt | 700 | 0 | White on scrim; also data-card heads in ink |
| CTA | SF Pro | 17–18pt | 700 | 0 | Capsule button labels |
| Chip / Glass pill | SF Pro | 16pt | 600 | 0 | Category chips, frosted pills |
| Body | SF Pro | 15pt | 600 | 0 | Row titles, style names |
| Caption | SF Pro | 13–13.5pt | 500 | 0 | Subtitles, metadata |
| Tab | SF Pro | 11.5pt | 500 / 700 selected | 0 | Tab labels |

Principles: weights do the hierarchy — 800 names and numbers, 700 actions, 600 labels, 500 explanation; nothing lighter. Digits use `.monospacedDigit()`. The wordmark is the only all-caps text.

## 4. Component & Surface Craft

- **Picture card**: 208–212pt tall, 28pt continuous radius, clipped image + scrim. Bottom row (18pt inset): 42pt white icon tile (12pt radius, ink glyph) · title 18/700 white + subtitle 13.5/500 white 78% · glass pill `Try it`.
- **Quick Create card**: same shell; a row of 62pt style thumbnails overflows both edges at the top, a centred glass pill with a wand glyph sits 20pt from the bottom.
- **Seam**: 2pt white rule, full card height. Handle (detail only): 44pt white circle, `arrow.left.and.right` 15/700 ink, shadow `black 22% / r10 / y4`.
- **Glass pill**: capsule, 38pt (32pt compact), 15pt horizontal padding, dark ultra-thin material, 0.5pt white 22% stroke, white 600 label, optional trailing glyph.
- **Category chip**: white capsule, 46pt, glyph + label, shadow `black 6% / r10 / y4`; the active chip tints only its glyph.
- **Credit pill**: `#121110` capsule, 34pt; 22pt gold circle with a white bolt; bold white count.
- **Primary CTA**: tangelo capsule, 58–60pt, label left-aligned at 26–28pt inset, arrow or cost badge (white 22% capsule) right.
- **Data card**: white, 26pt radius, 14–18pt padding, shadow `black 5% / r16 / y6`, no border.
- **Tab bar**: flat white to the bottom edge, 0.5pt hairline top, four items, 21pt glyph over 11.5pt label.

## 5. Layout, Spacing & Rhythm

- Screen margin 18pt (20pt on the cover); cards are 12pt apart — tight enough that the feed reads as one continuous wall of pictures.
- Cover: wordmark row → two-tone headline (14pt) → progress dashes (14pt) → hero picture fills remaining height (18pt) → CTA (18pt) → trial line (14pt).
- Detail: the picture bleeds under the status bar to 356pt, bottom corners 32pt; blocks 14pt apart; the variation row (five 52pt thumbnails + a 52pt "New" tile, 10pt gaps) must fit inside the 18pt margins; the CTA bar floats over a canvas fade.
- The cover's 112pt style thumbnail is tilted −3° and tied to the "after" half by a 5.5pt white arrow.

## 6. Data, Media & Interactive States

- **Imagery**: flat vector rooms and facades drawn in Canvas (400×300 design space, aspect-filled). "Before" is grey-beige with a ladder, boxes and a bare bulb; "after" carries palette, furniture and plants.
- **Bars**: 14 daily columns, 6pt radius, ink at 86%; zero days are a 6pt Well stub; the peak day is tangelo with its value above in 11/700. Three axis dates only.
- **Ring**: 7pt tangelo arc on a 7pt Well track, round caps, gold bolt centred.
- **Selected**: tangelo ring (thumbnail), tangelo glyph (chip, tab), tangelo dash 26pt vs 9pt neutral (pager).
- **Toggle**: 32×19pt tangelo capsule, 15pt white knob, marks an enabled trial.

## 7. Do's & Don'ts

**Do**
- Split every hero picture with the seam; vary its position between cards.
- Put actions on the picture as glass pills and keep the scrim strong enough for white text.
- Let thumbnails overflow or tilt slightly.

**Don't**
- Don't outline picture cards or give them heavy shadows; the image is the surface.
- Don't introduce a second chrome hue (no lime, no purple rings) — palette colours stay inside images.
- Don't use system `List`/`Form` styling or large navigation bars.
- Don't reuse the black pill for buttons; it means credits only.
