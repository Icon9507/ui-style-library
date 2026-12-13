---
version: alpha
name: Ultraviolet Crest
description: "A nightlife-first social iOS style: full-bleed ultraviolet night imagery, giant compressed white headlines, and one unmistakable structure — a near-black dome rising from the bottom edge whose rim is a glowing violet-cyan-lime-pink light arc. Friends, weekdays and reactors ride that arc as an orbit. A single fluorescent lime marks whatever is live, selected or actionable."
colors:
  primary: "#C8FF3D"
  accent: "#7B4DFF"
  dark:
    canvas: "#05020F"
    canvas-top: "#160A44"
    dome: "#07041A"
    surface: "#FFFFFF0F"
    surface-violet: "#2A1170"
    backing: "#07041ABD"
    hairline: "#FFFFFF24"
    ink: "#FFFFFF"
    secondary: "#FFFFFF94"
    tertiary: "#FFFFFF73"
    lime: "#C8FF3D"
    lime-ink: "#000000"
    violet: "#7B4DFF"
    cyan: "#4FE3FF"
    pink: "#FF4FA3"
    sky-indigo: "#1D0B55"
    sky-magenta: "#E0489C"
typography:
  wordmark: { fontFamily: SF Pro Expanded, fontSize: 25px, fontWeight: 900, lineHeight: 1.0 }
  figure: { fontFamily: SF Pro Compressed, fontSize: 108px, fontWeight: 900, lineHeight: 0.82 }
  display: { fontFamily: SF Pro Compressed, fontSize: 58px, fontWeight: 900, lineHeight: 0.92 }
  headline: { fontFamily: SF Pro Compressed, fontSize: 38px, fontWeight: 900, lineHeight: 0.94 }
  tile-figure: { fontFamily: SF Pro Compressed, fontSize: 44px, fontWeight: 900, lineHeight: 0.9 }
  eyebrow: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.4px }
  name: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 700, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.35 }
  chip: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 700, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 500, lineHeight: 1.25 }
  count: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 700, lineHeight: 1.0 }
  live: { fontFamily: SF Pro, fontSize: 10px, fontWeight: 900, lineHeight: 1.0, letterSpacing: 1px }
rounded:
  media-card: 30px
  tile: 26px
  chart-card: 28px
  bar: 9px
  pill: 9999px
  avatar: 9999px
spacing:
  margin: 18px
  top-inset: 62px
  card-gap: 10px
  block-gap: 14px
  chip-height: 34px
  glass-button: 40px
  dome-radius: 0.98w
  orbit-step: 11deg
  tab-row-from-bottom: 64px
  create-button: 52px
---

# Design System: Ultraviolet Crest (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Ultraviolet Crest is what a friend feed looks like at 2 AM. The screen is never a list of bordered posts on a flat background; it is **one night**, edge to edge — an indigo-to-magenta sky, a pale moon, lit windows, wet neon reflections — with type and controls floating on it.

The signature is **the Crest**. A near-black dome (`#07041A`), a circle of radius 0.98 × screen width, rises from the bottom edge so only its cap is visible. Its rim is a 2.5pt gradient line — violet → cyan → lime → pink → violet — doubled by a 9pt copy blurred 12pt, so it reads as a lit horizon. **Things ride the rim**: friends' avatars on the cover and feed, the seven nights of the week on stats, the people reacting on detail. The item at the apex is the largest and takes the lime ring and glow. Navigation lives inside the dome, under the arc.

Voice is loud but sparse. One **giant compressed black-weight white headline** per screen ("2:14 AM, STILL OUT.", "TONIGHT.", "823K") does the talking; everything else is small, quiet SF Pro. **Fluorescent lime** (`#C8FF3D`) is the only action colour: live tags, the create button, the selected bead, the peak bar.

**Key Characteristics:**
- Full-bleed procedural night imagery or an ultraviolet backdrop (`#160A44` → `#05020F`) with a blurred violet glow top-right
- Bottom black dome, radius 0.98w, with gradient rim + glow; always present, apex 146–218pt above the bottom edge
- Orbit of circular avatars on the rim at 11° steps; centre item 42–72pt with 3pt lime ring and 16pt lime glow
- Compressed 900-weight white display type, 38–108pt, tight leading, at most one per screen
- Lime `#C8FF3D` with black ink for every live / primary / selected mark
- Glass controls: `.ultraThinMaterial` capsules and 40pt circles with a 1pt white-16% stroke

## 2. Color Palette & Roles

### Night & surfaces
- **Canvas** `#05020F`: base of non-photo screens, also the fade colour at the foot of every photo.
- **Dome** `#07041A`: the Crest fill, avatar padding ring, silhouettes inside artwork.
- **Hairline** white 14% (1pt): card and chip outlines. Glass controls use white 16%.

### Light
- **Lime** `#C8FF3D`: live tag, create button, send button, primary pill, apex ring, selected tab dot, peak bar, eyebrow labels. Label ink on lime is pure black.
- **Violet** `#7B4DFF`: default data bars, dome inner glow, rim ends.
- **Pink** `#FF4FA3`: hearts and the reactor ring on detail. Nothing else.
- **Rim gradient**: violet 24% → cyan 38% → lime 50% → pink 62% → violet 76%, horizontal.

### Text
- **Ink** `#FFFFFF`: headlines, names, counts. **Secondary** white 58%: meta lines. **Tertiary** white 45%: timestamps, axis ticks.

Contrast: white on Dome 19.6:1; lime on Dome 16.4:1; black on lime 17.1:1; secondary on Canvas 7.9:1. Lime eyebrow text on imagery must use the backing chip.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro Expanded | 25pt | 900 | 0 | Lowercase brand, top-left |
| Figure | SF Pro Compressed | 108pt | 900 | 0 | The one hero number on stats |
| Display | SF Pro Compressed | 50–60pt | 900 | 0 | Screen headline, 2 lines max, all caps |
| Headline | SF Pro Compressed | 26–38pt | 900 | 0 | Card captions on media |
| Tile figure | SF Pro Compressed | 44pt | 900 | 0 | Stat tile numerals; unit in SF 14 bold secondary |
| Eyebrow | SF Pro | 11pt | 700 | +1.4 | All-caps lime labels: place, date range, section |
| Name | SF Pro | 13–15.5pt | 700 | 0 | Handles, card titles |
| Body | SF Pro | 14pt | 400 | 0 | Replies, white 88% |
| Meta | SF Pro | 12pt | 500 | 0 | Secondary lines |
| Live | SF Pro | 10pt | 900 | +1 | Black on lime capsule |

Principles: compressed shouts, regular whispers — no mid-size headings in between. Display copy is all caps and ends with a full stop. Handles are lowercase. Numbers are abbreviated (`823K`, `4.2K`).

## 4. Component & Surface Craft

- **Crest dome**: circle, diameter 1.96w, centred horizontally, top at the apex. Layers: Dome fill; radial violet 45% glow from the apex, 190pt; 9pt rim blurred 12pt; crisp 2.5pt rim.
- **Orbit avatar**: circular portrait, 3pt Dome padding, 1.5pt white ring (90% unseen, 25% seen). Sizes fall off from the centre (cover 72/50/44/38; compact 46/36/32/28). Apex: 4pt padding, 3pt lime ring, lime 65% glow r16, optional `LIVE` capsule overlapping its base by 8pt. Outer items may bleed off the screen edge, but an item with less than 6pt visible is hidden — no slivers.
- **Dome tab row**: five slots, centre 64pt above the bottom edge. Glyphs 21pt semibold, white 100% active / 50% idle, 4pt lime dot under the active one. Centre slot is the 52pt lime create circle with black `plus` and a lime glow r14.
- **Glass segment**: material capsule, 4pt inset, selected segment is a solid white capsule with black bold label.
- **Place tag**: 24pt capsule, Dome 74% fill, lime 28% stroke, 9pt glyph + eyebrow text in lime. This is the mandatory backing for small text over photos.
- **Media card**: 30pt continuous radius, hairline, bottom scrim to Canvas 88%, chip top-left, compressed caption bottom-left, vertical glass count pill bottom-right.
- **Small media card**: 26pt radius; scrim reaches Canvas 86% by 70% of the height so the compressed caption sits on a clean dark band — artwork detail (moon reflections, pier) stays above the caption.
- **More-replies row** (detail): 22×1.5pt white-28% rule + 12pt semibold secondary label, indented 42pt to the reply text column, 16pt under the last reply.
- **Composer** (detail): 48pt white-8% capsule with the viewer's avatar, plus a 48pt lime send circle, inside the dome in place of tabs.

## 5. Layout, Spacing & Rhythm

- Content starts 62pt from the top; side margin 18pt (captions 20pt).
- Order on every screen: chrome row (40pt) → eyebrow + display → content → Crest. Gaps: 14–20pt between blocks, 10pt between sibling cards.
- The Crest owns the last ~190pt (compact) or ~260pt (cover). Scrolling content ends above the apex item; nothing but orbit items may touch the rim.
- Compact apex sits 146–152pt above the bottom edge; cover apex 218pt, leaving room for a name and status line inside the dome.

## 6. Data, Media & Interactive States

- **Bars**: seven equal columns, 10pt gap, 9pt continuous radius, violet → violet 30% vertical fill. The peak bar is solid lime with a lime glow and its value in 11pt heavy lime above; its weekday letter turns lime.
- **Crest gauge**: a half-circle arc, 6pt round-capped stroke; track white 12%, progress in the rim gradient; compressed figure seated on the baseline.
- **Week beads** (stats dome): seven dots on the rim at 8° steps — white 12pt for nights out, hollow for nights in, 18pt lime with glow for the peak; letters 20pt below.
- **Media**: procedural night scenes only — skyline with moon, basement light beams over a crowd, moonlit pier. Always violet/magenta dominant so chrome colours stay legible.
- **States**: selected = solid white capsule or lime dot; live = lime; liked = pink filled heart; seen = ring at 25%; pressed = scale 0.96, glow radius +4.

## 7. Do's & Don'ts

**Do**
- Keep the dome and its glowing rim on every screen, and put something meaningful on the arc.
- Let exactly one item sit at the apex with the lime treatment.
- Give every small label over imagery a dark backing chip.
- Reserve lime for live, primary and selected; reserve pink for hearts.

**Don't**
- Don't flatten the dome into a rectangular tab bar or straighten the arc.
- Don't use lime for body text or large fills beyond buttons and the peak bar.
- Don't add grey drop shadows; depth comes from glow and scrims.
- Don't place daylight, warm or white-background imagery in the feed.
- Don't use system `List`, navigation bars or grouped forms.
