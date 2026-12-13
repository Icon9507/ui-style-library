---
version: alpha
name: Coral Darkroom
description: "A near-black photo-editor style where the pictures do all the colouring: a tilted wall of rounded photo tiles melts into a black floor, a dashed white seam splits every hero image into raw and developed halves, and one coral-to-maroon ember gradient marks the single thing you should tap. Graphite cards, a white pill for the system action, geometric semibold type."
colors:
  primary: "#E8394A"
  accent: "#F28B7D"
  dark:
    canvas: "#0A0A0B"
    surface: "#1C1C1E"
    raised: "#27272B"
    hairline: "#FFFFFF14"
    ink: "#FFFFFF"
    secondary: "#A9A9B2"
    tertiary: "#6C6C75"
    ember-start: "#F28B7D"
    ember-mid: "#E8394A"
    ember-end: "#5E0A14"
    red-wash: "#E8394A29"
    scrim: "#000000B8"
  light:
    canvas: "#F6F4F2"
    surface: "#FFFFFF"
    raised: "#ECE9E6"
    hairline: "#0000001A"
    ink: "#0A0A0B"
    secondary: "#5F5F68"
    tertiary: "#9A9AA3"
    ember-start: "#F28B7D"
    ember-mid: "#E8394A"
    ember-end: "#8A1522"
    red-wash: "#E8394A1F"
    scrim: "#00000099"
typography:
  display: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 600, lineHeight: 1.12, letterSpacing: 0px }
  figure: { fontFamily: SF Pro, fontSize: 54px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0px }
  card-title: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 600, lineHeight: 1.15 }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 600, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  stamp: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.2px }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  badge: 6px
  thumb: 16px
  button: 18px
  row: 20px
  card: 24px
  hero: 28px
  tab-bar: 26px
  pill: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  grid-gap: 12px
  section-gap: 30px
  button-height: 56px
  tab-height: 68px
  mosaic-tilt: -13deg
---

# Design System: Coral Darkroom (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Coral Darkroom looks like a lightbox switched on in a dark room. The canvas is a near-black `#0A0A0B` that never turns blue or grey, and almost everything that carries colour is a photograph.

Three moves define it. **The tilted wall**: on the cover, four columns of 168×232 photo tiles with 28pt corners are rotated −13° and staggered, then dissolve into the black floor through a long vertical scrim, so the headline sits on pure dark. **The dashed seam**: every hero photo is split by a 1pt dashed white vertical line — desaturated raw frame on the left, developed frame on the right. **The ember**: a horizontal gradient from soft coral `#F28B7D` through signal red `#E8394A` into deep maroon `#5E0A14`. It fills exactly one primary action per screen, and reappears only as small proof of state (a toggle, a progress fill, the current week's bars).

**Key Characteristics:**
- Near-black canvas `#0A0A0B`; graphite cards `#1C1C1E`, no shadows on cards, no borders
- Photo tiles with 24–30pt continuous corners; a bottom black scrim carries white captions
- Tilted mosaic (−13°, 12pt gaps, staggered columns) fading into black at 60–70% height
- Dashed white seam (1pt, 4/4 dash) splitting raw vs developed; `RAW` stamp top-left, cam stamp top-right in a red block; where a caption sits on the photo the seam fades out above it (by 66% of the height) so it never strikes through text, and the EXIF pill sits bottom-right, clear of the seam
- Ember gradient button, 56pt tall, 18pt radius, white semibold label
- Selected state = 2pt `#E8394A` ring + filled red check circle; small red `Save 62%` badge, 6pt radius
- Floating graphite tab bar with a 52pt ember shutter button in the middle

## 2. Color Palette & Roles

### Dark field
- **Canvas** `#0A0A0B` — the only background, edge to edge.
- **Surface** `#1C1C1E` — cards, rows, circular icon buttons, tab bar.
- **Raised** `#27272B` — slider and progress tracks, previous-period bars.
- **Hairline** white 8% — only on the secondary button, the tab bar and row dividers.

### Text
- **Ink** `#FFFFFF` — headlines, values, labels on ember.
- **Secondary** `#A9A9B2` — supporting lines, units, legends.
- **Tertiary** `#6C6C75` — inactive tabs, axis ticks, unselected cam names.

### Ember
- **Coral** `#F28B7D` — gradient start; also the tint for positive deltas and small glyphs.
- **Red** `#E8394A` — gradient mid; flat fill for badges, selection ring, check circle.
- **Maroon** `#5E0A14` — gradient end; never used alone.

Rules: one ember-filled button per screen. Red text is allowed only for a delta or a single celebratory word. Photos may be any colour — the UI around them may not.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 32pt | 600 | 0 | Screen titles, cover headline (centred, 2 lines) |
| Figure | SF Pro | 54pt | 600 | 0 | Hero stat numeral, monospaced digits |
| Card Title | SF Pro | 24pt | 600 | 0 | Featured pack name over a photo |
| Section | SF Pro | 20pt | 600 | 0 | Group heads; trailing link 14pt 500 secondary |
| Button | SF Pro | 17pt | 600 | 0 | Ember, white and graphite buttons |
| Row Title | SF Pro | 16pt | 600 | 0 | Cam names, plan name, settings rows |
| Body | SF Pro | 15pt | 400 | 0 | Sub-headlines and descriptions |
| Meta | SF Pro | 12–14pt | 500 | 0 | Dates, counts, per-week price |
| Stamp | SF Pro | 11pt | 700 | +1.2 | `RAW`, `BURNT 64` — the only all-caps |
| Tab | SF Pro | 10.5pt | 600 | 0 | Tab labels |

Principles: semibold is the house weight — hierarchy comes from size and grey level, not from bold vs light. Sentence case everywhere except photo stamps. Numbers always use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Photo tile**: full-bleed image, 24pt radius (28–30pt for heroes), a clear→black 72% scrim over the lower half, white 16pt name plus 12pt meta at 14pt inset. Locked cams get a 28pt black-45% circle with `lock.fill` top-right.
- **Split hero**: the developed frame fills the tile; the raw copy (saturation 0.28, contrast 0.82, 22% black veil) is masked to the left 40–44%. Seam on top. In the editor a 34pt white circular handle with a double-arrow glyph rides the seam.
- **Ember button**: 56pt, 18pt radius, leading→trailing ember, no shadow, optional 16pt leading glyph.
- **White / graphite buttons**: same geometry; white fill with canvas-coloured label, or surface fill with hairline and white label.
- **Plan row**: 82pt, 20pt radius, surface fill, 2pt red ring; 24pt red check circle, name + badge, price right-aligned in two lines.
- **Toggle**: capsule filled with ember, white knob right — used as the tiny brand mark on the cover too.
- **Cam strip thumb**: 62pt square, 16pt radius; selected gets a 2pt red ring at 3pt offset and a white label.
- **Tab bar**: floating, 20pt side margins, 68pt tall, 26pt radius, opaque surface with hairline (no content bleeding through); four items plus the central ember shutter with a red glow (`red 45% / r14 / y6`).

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; cover content 24pt. Card padding 18–20pt. Grid gap 12pt; section gap 30pt.
- Feed grid is two masonry columns alternating 236pt and 188pt tiles, so no two neighbours align.
- Cover: wall occupies the top ~60%; headline, two buttons and legal copy stack in the bottom 40% with 12pt between buttons.
- Scrolling screens reserve 120pt at the bottom for the floating tab bar.

## 6. Data, Media & Interactive States

- **Bars**: 14 daily columns, 7pt gaps, 7pt top/bottom radius, max 118pt. Current week uses a vertical ember; previous week is Raised. The peak day wears a white capsule value label and a white axis tick.
- **Progress**: 5pt capsule, ember fill on a Raised track; lower-ranked rows fade the fill by 17% per step.
- **Sliders**: 4pt track, ember from the left edge to a 20pt white knob; value right-aligned in monospaced digits.
- **Deltas**: coral `arrow.up.right` + 13pt semibold text; no green anywhere.
- **Imagery**: photos are drawn locally — gradient skies, a glowing sun, water shimmer, palms, dunes, blooms, city lights — finished with fine grain and a soft vignette so they read as film.
- **Selected**: red ring. **Pressed**: scale 0.97, no colour change. **Locked**: lock circle, tile stays fully saturated.

## 7. Do's & Don'ts

**Do**
- Let photographs be the colour; keep the surrounding chrome black, graphite and white.
- Show the dashed seam whenever a before/after exists — it is the signature.
- Fade imagery into the canvas with a long scrim before placing any headline on it.
- Keep one ember action per screen and make it the widest element in its row.

**Don't**
- Don't tint cards, add coloured borders, or use the ember as a background wash.
- Don't mix in a second accent hue — no blue links, no green success.
- Don't use thin weights, all-caps headlines, or system grouped `List` styling.
- Don't place text on a photo without the bottom scrim.
