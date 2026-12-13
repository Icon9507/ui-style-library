---
version: alpha
name: Prism Bubble
description: "A playful, night-time iOS style for an emoji-blending sticker app: a near-black canvas washed by plum and indigo aurora glows, translucent white 'frost' tiles holding full-colour emoji, an iridescent soap-bubble ring that frames every finished blend, and one four-stop spectrum capsule (orchid → violet → rose → amber) that is the only saturated action on screen. Type is centred, semibold SF Pro with airy, letter-spaced supporting copy."
colors:
  primary: "#7B4DFF"
  accent: "#FFB02E"
  dark:
    canvas: "#0B0710"
    aurora-plum: "#7A2F78"
    aurora-indigo: "#33408F"
    aurora-violet: "#4B22B8"
    tile: "#FFFFFF17"
    tile-strong: "#FFFFFF24"
    tray: "#00000057"
    dock: "#1C1524"
    hairline: "#FFFFFF1F"
    ink: "#FFFFFF"
    secondary: "#FFFFFFB8"
    tertiary: "#FFFFFF75"
    spectrum-orchid: "#E26BF0"
    spectrum-violet: "#7B4DFF"
    spectrum-rose: "#E0509A"
    spectrum-amber: "#FFB02E"
    halo-ice: "#6FA8FF"
typography:
  display: { fontFamily: SF Pro, fontSize: 33px, fontWeight: 600, lineHeight: 1.12, letterSpacing: -0.4px }
  title: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.3px }
  name: { fontFamily: SF Pro, fontSize: 36px, fontWeight: 600, lineHeight: 1.05, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro, fontSize: 56px, fontWeight: 600, lineHeight: 1.0, letterSpacing: -1.5px }
  section: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 600, lineHeight: 1.2 }
  lede: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 500, lineHeight: 1.45, letterSpacing: 0.7px }
  pill: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.6px }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.3 }
  label: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 0.4px }
  meta: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 500, lineHeight: 1.2, letterSpacing: 0.3px }
  badge: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.2px }
rounded:
  tile: 24px
  card: 26px
  tray: 28px
  slot: 16px
  glyph-well: 13px
  pill: 9999px
  chip: 9999px
  ring: 9999px
spacing:
  margin: 18px
  card-padding: 18px
  card-gap: 14px
  grid-gap: 12px
  chip-gap: 8px
  pill-height: 58px
  chip-height: 36px
  icon-button: 44px
  dock-height: 60px
---

# Design System: Prism Bubble (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Prism Bubble is a toy shop after closing time. The canvas is almost black (`#0B0710`) at the top and bottom edges, and in between two large, soft glows drift in from the sides — **plum** (`#7A2F78`) from the lower left, **indigo** (`#33408F`) from the right, with a deeper violet (`#4B22B8`) behind the upper left. The glows are edge-less radial gradients, so the screen feels lit from within.

Against that dusk sit full-colour emoji on **frost tiles**: white at 9% opacity, 24pt continuous corners, no shadow. The emoji carry the colour; the chrome stays almost colourless.

The signature object is the **prism bubble**: a thin iridescent ring (angular gradient orchid → violet → ice blue → white → amber → rose) with a wide blurred copy behind it as glow, a near-black disc inside, and one short white specular arc at lower left. Every finished blend lives inside one. Its colours are echoed by exactly one other element per screen: the **spectrum capsule**, a 58pt pill running orchid → violet → rose → amber, left to right.

**Key Characteristics:**
- Near-black canvas `#0B0710` with edge-less plum / indigo / violet aurora glows; top and bottom 25% fade back to black
- Frost tiles: white 9% fill, 24–26pt continuous radius, 0.5pt white-12% hairline, no drop shadow
- Prism bubble ring: 3.5pt iridescent stroke + 21pt blurred halo + black-82% core + white specular arc
- One spectrum capsule per screen (`#E26BF0 → #7B4DFF → #E0509A → #FFB02E`), bold white label, rose glow beneath
- Centred, semibold white headlines; supporting copy at 72% white with +0.6–0.7 tracking
- Selection = spectrum stroke 2.5pt plus a numbered spectrum badge, never a flat tint

## 2. Color Palette & Roles

### Canvas & glow
- **Canvas** `#0B0710` — the base; also the fade behind the bottom action.
- **Aurora plum** `#7A2F78`, **indigo** `#33408F`, **violet** `#4B22B8` — radial glows only, 75–95% at centre fading to 0%. Never used as a fill for components.

### Surfaces
- **Tile** white 9% — picker tiles, glass cards, recipe tiles.
- **Tile strong** white 14% — icon buttons, emoji wells, selected tile fill (16%).
- **Hairline** white 12%, 0.5pt — every card and tile border.

### Text
- **Ink** `#FFFFFF` — headlines, values, selected labels.
- **Secondary** white 72% — ledes, card eyebrows, counts.
- **Tertiary** white 46% — axis labels, operators (`+`, `=`), inactive tabs, captions.

### Spectrum (action & data highlight)
- Linear, leading → trailing: **orchid** `#E26BF0`, **violet** `#7B4DFF`, **rose** `#E0509A`, **amber** `#FFB02E`.
- Roles: primary capsule, selected tile stroke and badge, the hero figure text fill, progress fills, the selected tab.

### Rarity
- Common = white 30–40%; Rare = violet `#7B4DFF`; Mythic = amber `#FFB02E` with black label text.

Tertiary is metadata only; capsule labels are always bold white at 17pt.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 33pt | 600 | −0.4 | Cover headline, centred, 2 lines |
| Title | SF Pro | 31pt | 600 | −0.3 | Screen titles |
| Name | SF Pro | 36pt | 600 | −0.5 | The blend's name on detail |
| Figure | SF Pro | 56pt | 600 | −1.5 | Hero stat, spectrum-filled |
| Section | SF Pro | 19pt | 600 | 0 | Card headings |
| Lede | SF Pro | 16–17pt | 500 | +0.6–0.7 | Sub-headlines, line spacing +5 |
| Pill | SF Pro | 17pt | 700 | +0.6 | Capsule labels; all-caps allowed for the blend trigger only |
| Body | SF Pro | 15pt | 600 | 0 | Row names and values |
| Meta | SF Pro | 12pt | 500 | +0.3 | Captions, axis labels |

Principles: titles are tight and solid; everything beneath is airy, with positive tracking as the house texture. Onboarding and picker copy is centred; studio data is left-aligned. Row numbers use `.monospacedDigit()`. Emoji: 54pt in tiles, 104–112pt in the bubble, 24–34pt in wells.

## 4. Component & Surface Craft

- **Spectrum capsule**: full width minus 18pt margins, 58pt tall, full capsule, spectrum fill, 1pt white-22% inner stroke, shadow `rose 35% / r22 / y10`. Optional 16pt bold SF Symbol before the label. One per screen.
- **Prism bubble**: diameters 236 (cover), 214 (detail), 74 (tray preview). Layer order: blurred ring → black core → violet inner rim glow → crisp ring → specular arc (trim 0.56–0.72, inset 2.6× line width).
- **Blend glyph**: base emoji at size *s*; topper at 0.52*s*, rotated −14°, offset (−0.10*s*, −0.50*s*); whole glyph nudged down 0.10*s* to stay optically centred.
- **Picker tile**: square, three per row with 12pt gaps. Selected state adds white-16% fill, spectrum stroke, and a 24pt spectrum badge (`1`, `2`) in the top-right at 9pt inset.
- **Recipe tray**: black 34%, 28pt radius; slot · `+` · slot · `=` · mini bubble showing a spectrum `?` until blended.
- **Tab capsule**: floating, 60pt tall, dock fill, 6pt inner padding; selected tab is a spectrum capsule with white label, others tertiary. The dock fill is fully opaque and sits on a 150pt Canvas fade (clear → 96% at 42% → solid) so scrolled content never shows through or beside it.

## 5. Layout, Spacing & Rhythm

- Screen margin 18pt; card gap 14pt; grid gap 12pt; chip gap 8pt.
- Cover is a single centred column: headline, bubble (330pt stage), lede, three 14pt page dots (active white, rest white 30%), capsule, one tertiary line.

## 6. Data, Media & Interactive States

- **Weekly bars**: 22pt-wide capsules, height = value × 3.6pt, white 17%. Only the peak day takes the vertical spectrum plus a rose glow (`r12`); its value and weekday label rise to Ink. Values sit above each bar in 12pt semibold.
- **Hero figure**: spectrum-filled numerals with a neutral white-13% delta capsule (`arrow.up.right` + text). Deltas are never red or green.
- **Streak ring**: 7pt track at white 12%, 7pt halo-gradient progress with round caps, starts at 12 o'clock. Its caption is a single centred line; the Streak and Rarity cards share one content height (157pt) so their edges align.

## 7. Do's & Don'ts

**Do**
- Let emoji be the only full-colour illustration; keep chrome translucent white on dark.
- Put every finished blend inside a prism bubble, with its ingredients named nearby.
- Keep exactly one spectrum capsule per screen and let it be the brightest thing there.

**Don't**
- Don't give glows hard edges, and don't use aurora colours as button or card fills.
- Don't add drop shadows to frost tiles — the hairline and translucency are the depth.
- Don't indicate selection with a flat colour tint; use the spectrum stroke and numbered badge.
