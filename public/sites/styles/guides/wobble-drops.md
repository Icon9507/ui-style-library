---
version: alpha
name: Wobble Drops
description: "A playful, flat mood-diary iOS style: warm oat-paper canvas, hand-cut candy-coloured blobs with tiny ink faces, a chunky black rounded wordmark whose letters tilt a few degrees each, and pale paper cards with a 1pt hairline and no shadow. Colour belongs only to the blobs; everything else is ink on oat."
colors:
  primary: "#1E1D1A"
  accent: "#FFD45C"
  light:
    canvas: "#F0EEE4"
    surface: "#F8F7F0"
    well: "#E6E3D6"
    hairline: "#E0DDCF"
    ink: "#1E1D1A"
    secondary: "#74726A"
    tertiary: "#A9A69B"
    mood-sunny: "#FFD45C"
    mood-calm: "#3FCF7C"
    mood-tender: "#FFA9A8"
    mood-zesty: "#FF9A3D"
    mood-meh: "#C5AACF"
    mood-blue: "#86AEDB"
    mood-heavy: "#4666A6"
    mood-stormy: "#FF5266"
    mood-foggy: "#BAC5C1"
    tear: "#DCEBFA"
    cheek: "#FF7C86"
  dark:
    canvas: "#1A1916"
    surface: "#24231F"
    well: "#302E29"
    hairline: "#3A3832"
    ink: "#F4F2E8"
    secondary: "#A5A298"
    tertiary: "#6F6C64"
    mood-sunny: "#F5C84C"
    mood-calm: "#38BF70"
    mood-tender: "#F29C9B"
    mood-zesty: "#F58E35"
    mood-meh: "#B79CC2"
    mood-blue: "#7BA2CF"
    mood-heavy: "#5273B5"
    mood-stormy: "#F04A5E"
    mood-foggy: "#A7B2AE"
    tear: "#DCEBFA"
    cheek: "#E86E78"
typography:
  wordmark: { fontFamily: SF Pro Rounded, fontSize: 66px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -1px }
  mood-hero: { fontFamily: SF Pro Rounded, fontSize: 54px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -1.2px }
  display: { fontFamily: SF Pro Rounded, fontSize: 36px, fontWeight: 900, lineHeight: 1.05, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 900, lineHeight: 1.0 }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 22px, fontWeight: 900, lineHeight: 1.15 }
  section: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 800, lineHeight: 1.2 }
  button: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  note: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 500, lineHeight: 1.4 }
  body: { fontFamily: SF Pro Rounded, fontSize: 14.5px, fontWeight: 500, lineHeight: 1.35 }
  eyebrow: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 600, lineHeight: 1.2 }
  chip: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 600, lineHeight: 1.0 }
  micro: { fontFamily: SF Pro Rounded, fontSize: 10.5px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  chip: 9999px
  button: 20px
  row-card: 22px
  card: 28px
  day-cell: 18px
  tab-capsule: 9999px
  blob: organic
spacing:
  margin: 20px
  card-padding: 18px
  card-gap: 12px
  section-gap: 28px
  chip-gap: 7px
  chip-height: 28px
  button-height: 60px
  tab-height: 60px
  icon-button: 44px
---

# Design System: Wobble Drops (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Wobble Drops looks like a sheet of oat-coloured paper with gummy paper cut-outs scattered across it. The canvas is a warm, slightly greenish off-white (`#F0EEE4`) — never pure white. On it sit **blobs**: lumpy, hand-cut circles in nine flat candy colours, each carrying a face made of two ink dots and one short stroke. The faces are deliberately small and centred, so a blob reads as a soft body with a tiny expression rather than an emoji.

The signature move is **the scatter**: on the cover, eleven blobs (46–102pt) drift around a chunky black wordmark, some cropped by the screen edge. Inside the product the same blobs become the data — one per day in the week strip, thirty in the month grid, one giant one on an entry.

Everything else is quiet: barely-lighter paper cards with a hairline and **no shadow**, SF Pro Rounded in near-black ink, and one solid ink action per screen. No gradients, no glass, no photographs.

**Key Characteristics:**
- Oat-paper canvas `#F0EEE4`; flat paper cards `#F8F7F0` with a 1pt `#E0DDCF` hairline
- Hand-cut blobs: seeded 9-point silhouettes, flat fill, rotated ±15°, tiny ink faces
- Chunky wordmark: SF Pro Rounded Black, thickened, each letter tilted ±3–5°
- Nine mood colours used only as blob fills and the month-mix bar
- Ink `#1E1D1A` for all text and the single solid action per screen
- 60pt slab buttons (radius 20); floating paper tab capsule plus a sunny blob "+"

## 2. Color Palette & Roles

### Ink & neutrals
- **Ink** `#1E1D1A`: headlines, face strokes, primary button fill, selected tab pill.
- **Secondary** `#74726A`: eyebrows, note previews, card labels.
- **Tertiary** `#A9A69B`: timestamps, weekday letters, calendar day numbers, ghost-day dashes.
- **Canvas** `#F0EEE4`, **Surface** `#F8F7F0`, **Well** `#E6E3D6` (chips, empty strength step), **Hairline** `#E0DDCF`.

### Mood colours
| Mood | Hex | Face |
|---|---|---|
| Sunny | `#FFD45C` | dot eyes, wide smile |
| Calm | `#3FCF7C` | dot eyes, nose tick, soft smile |
| Tender | `#FFA9A8` | cheeks `#FF7C86`, small smile |
| Zesty | `#FF9A3D` | wink, wide smile |
| Meh | `#C5AACF` | nose tick, flat mouth |
| Blue | `#86AEDB` | frown, one tear `#DCEBFA` |
| Heavy | `#4666A6` | flat mouth, one tear |
| Stormy | `#FF5266` | slanted brows, frown |
| Foggy | `#BAC5C1` | closed eyes, small "o" |

### Accent discipline
Mood colours never tint text, borders, buttons or cards; the only exceptions are the Sunny "+" blob and the Zesty streak flame. Faces are always ink, even on Heavy navy.

Contrast: Ink on Canvas 14.6:1; Secondary on Surface 4.6:1; Tertiary is metadata only.

## 3. Typography & Hierarchy

One family throughout: **SF Pro Rounded**. Hierarchy comes from weight, not from switching typefaces.

| Role | Size | Weight | Tracking | Use |
|---|---|---|---|---|
| Wordmark | 66pt | Black + 1.4pt thickening | −1 | Cover only, per-letter tilt |
| Mood Hero | 54pt | Black | −1.2 | Mood name on an entry |
| Display | 36–40pt | Black | −0.6 | Screen titles, today's mood |
| Card Title | 22pt | Black | 0 | Card headlines |
| Section | 18pt | Heavy | 0 | Group heads, row mood names |
| Button | 18pt | Bold | 0 | Slab buttons |
| Note | 16–17pt | Medium | 0 | Diary text, line spacing +3–4 |
| Eyebrow | 15pt | Semibold | 0 | Date lines, card labels |
| Micro | 10.5–12pt | Bold | 0 | Day numbers, weekday letters |

Principles: sentence case everywhere; no all-caps, no italics.

## 4. Component & Surface Craft

- **Blob**: 9 points around a circle, angle jitter ±0.14 rad, radius 82–104% of half-size, joined by quadratic curves through midpoints. Seeded so a given day always has the same silhouette. Sizes: 24 (legend), 35 (calendar), 54 (row), 104 (today), 196 (entry hero).
- **Face**: stroke = max(1.2pt, 3% of size), round caps; eye dot radius 3.3% of size; eyes at 38%/62% across, 45% down; mouth around 58–68% down.
- **Paper card**: Surface fill, continuous radius 28 (hero) or 22 (rows), 1pt hairline, 14–20pt padding. Never a shadow.
- **Slab button**: 60pt tall, radius 20. Primary = Ink fill with paper label and a trailing arrow; secondary = paper + hairline with a leading 20pt glyph and centred label.
- **Chip**: 28pt capsule, Well fill, Ink label, optional 11pt bold SF Symbol; labels stay on one line and never truncate (keep them to ~10 characters). One chip per group may be Ink-filled to mark the main cause.
- **Tab capsule**: floating paper capsule with hairline and the system's only shadow (`ink 7% / r18 / y8`). Selected item expands into an Ink pill with icon + single-line label; others are icon-only in Secondary. A 62pt Sunny blob "+" sits to its right.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card gap 10–14pt; section gap 28pt.
- **Cover**: wordmark at 38% of screen height; blobs occupy 10–70%; button stack pinned 44pt above the bottom.
- **Feed**: eyebrow date → two-line greeting → week strip (today in a paper cell, radius 18) → today card → entry rows.
- **Stats**: title + month pager → 7-column blob calendar → mix card → two stat tiles.
- **Detail**: 44pt icon buttons → 232pt hero (giant blob, four satellites) → centred mood name → cards → pinned action bar.
- Bottom content inset ≥ 120pt so nothing hides behind floating chrome.

## 6. Data, Media & Interactive States

- **Month grid**: one 35pt blob per day with a 10.5pt tertiary day number beneath; row gap 7pt. Colour is the data — no legend needed on the grid itself.
- **Mix bar**: a single 20pt-tall row of capsules, one per mood, width proportional to day count, 3pt gaps, ordered by frequency. A 3-column legend of 24pt blobs with name and count follows.
- **Strength scale**: five faceless blobs growing 20→48pt; filled steps use the mood colour at rising opacity (35%→95%), unfilled steps use Well.
- **Selected**: Ink fill with paper text (tab, main-cause chip) or a paper cell with hairline (today). Never a coloured tint.
- **Empty / future day**: a dashed 1.2pt tertiary blob outline, no fill, no face.

## 7. Do's & Don'ts

**Do**
- Let blobs vary: different seeds, sizes and tilts so no two look stamped.
- Keep faces small and centred; leave plenty of flat colour around them.
- Use exactly one Ink-filled action per screen.

**Don't**
- Don't use perfect circles, emoji or SF Symbol faces in place of blobs.
- Don't add shadows, gradients or blur to cards or blobs.
- Don't colour text, borders or buttons with mood colours.
- Don't use pure white `#FFFFFF` or pure black `#000000` anywhere.
