---
version: alpha
name: Treeline Sundial
description: "A dusk-sky iOS style for sun and light tracking: a full-bleed sky that falls from soot brown through rust into an ember afterglow, cut off by a black treeline silhouette. Bold white SF Pro sits straight on the sky; data lives in smoky translucent umber cards; one amber capsule carries the action and a dashed sun arc carries the story."
colors:
  primary: "#FDB93A"
  accent: "#F58A1F"
  dark:
    canvas: "#0A0604"
    sky-top: "#140C07"
    sky-mid: "#2A1709"
    sky-rust: "#6A3410"
    sky-ember: "#C4601A"
    surface: "#1C110A"
    surface-stroke: "#FFFFFF17"
    well: "#FFFFFF12"
    amber: "#FDB93A"
    tangerine: "#F58A1F"
    butter: "#FFE08A"
    cream: "#FFF1CF"
    dusk-blue: "#8FA3D9"
    on-amber: "#2A1604"
    text: "#FFFFFF"
    secondary: "#FFFFFFA8"
    tertiary: "#FFFFFF66"
typography:
  display: { fontFamily: SF Pro, fontSize: 38px, fontWeight: 700, lineHeight: 1.08, letterSpacing: -0.8px }
  title: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro, fontSize: 56px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  figure-small: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -0.5px }
  card-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.2 }
  lead: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.3 }
  row: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  button: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  eyebrow: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 600, lineHeight: 1.2 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  hero-card: 30px
  card: 26px
  tile: 24px
  metric: 22px
  badge: 46px
  button: 9999px
  dock: 9999px
  chip: 9999px
spacing:
  margin: 20px
  button-margin: 28px
  card-padding: 18px
  tile-padding: 16px
  card-gap: 14px
  tile-gap: 12px
  row-height: 62px
  button-height: 56px
  dock-height: 64px
---

# Design System: Treeline Sundial (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only.

## 1. Visual Theme & Atmosphere

Every screen is built on one **dusk sky**: a vertical gradient from soot brown (`#140C07`) through umber and rust to an ember band (`#C4601A`), then an abrupt drop into near-black (`#0A0604`). That drop is a **treeline silhouette** — an irregular black canopy edge across the full width. On the cover a cream sun disc sits half behind the trees with a blurred tangerine halo.

Text sits directly on the sky in bold white SF Pro. Data is held in **smoked cards**: umber `#1C110A` at 74% so the afterglow still tints them, with a 1pt white 9% stroke and no shadow.

The one saturated object is **amber** (`#FDB93A`): the capsule button, the live state, the selected tab. Every warm colour belongs to one sunset ramp, and the only cool tone, dusk blue (`#8FA3D9`), is reserved for what happens after the sun is gone.

**Key Characteristics:**
- Full-bleed dusk gradient ending in a black treeline; horizon at 79% on the cover, 24–36% on content screens
- Bold white SF Pro on the sky, weights 600–700 only
- Amber capsule button, 56pt, label `#2A1604`, tangerine glow
- Smoked translucent cards, 22–30pt continuous radius, 1pt white 9% stroke
- Dashed sun arc with a solid butter→tangerine travelled stroke and a cream sun
- Floating dark dock; selected tab is amber on an amber 14% capsule
- Times always in 24-hour monospaced digits

## 2. Color Palette & Roles

### Sky
- **Soot** `#140C07` → **Umber** `#2A1709` → **Rust** `#6A3410` → **Ember** `#C4601A`, top to horizon.
- **Night** `#0A0604` — treeline, everything below it, the base behind cards.

### Surfaces
- **Smoked card** `#1C110A` at 74% — all cards and tiles.
- **Card stroke** white 9%, 1pt — the only edge treatment.
- **Well** white 7% — bar tracks, timeline track, icon discs at rest.
- **Dock** `#170E08`, opaque, with white 10% stroke; a night-black fade (clear → `#0A0604`, ~130pt) sits behind the dock and the floating button so scrolled content dissolves instead of colliding.

### Sunset ramp (meaning, not decoration)
- **Butter** `#FFE08A` — morning events, gradient starts.
- **Amber** `#FDB93A` — primary action, live state, selection, eyebrows.
- **Tangerine** `#F58A1F` — sunset, gradient ends, glows.
- **Cream** `#FFF1CF` — the sun disc and current markers.
- **Dusk blue** `#8FA3D9` — blue hour and last light only.
- **On-amber** `#2A1604` — text or glyphs on amber.

### Text
- White 100% for titles and figures; 66% for supporting copy; 40% for metadata and past events.

Contrast: white on card ≈ 17:1; on-amber on amber ≈ 9.6:1. Tertiary is metadata only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 38pt | 700 | −0.8 | Cover headline, two centred lines |
| Title | SF Pro | 32pt | 700 | −0.6 | Screen and spot titles |
| Figure | SF Pro | 56pt | 700 | −1.5 | Countdown minutes |
| Figure M | SF Pro | 44 / 34pt | 700 | −1.2 | Day length, stat tiles |
| Figure S | SF Pro | 26–28pt | 700 | −0.5 | Tile and metric values |
| Card title | SF Pro | 17pt | 700 | 0 | Card headings |
| Row | SF Pro | 16pt | 600 | 0 | Event names |
| Button | SF Pro | 18pt | 600 | 0 | Capsule label |
| Eyebrow | SF Pro | 14pt | 600 | 0 | Amber location / context line above titles |
| Meta | SF Pro | 12–13pt | 500 | 0 | Notes, footers, legends |
| Tab | SF Pro | 11pt | 600 | 0 | Dock labels |

Principles: one family, heavy weights, sentence case. Every time, angle and percentage uses `.monospacedDigit()`; units are smaller and dimmer than their number.

## 4. Component & Surface Craft

- **Amber button**: capsule, 56pt tall, 28pt side margins, fill `#FDB93A`, label `#2A1604`, shadow `tangerine 35% / r18 / y8`. One per screen at most; optional leading SF Symbol.
- **Smoked card**: fill `#1C110A` 74%, 1pt white 9% stroke, continuous corners — 30pt for hero cards, 26pt for lists, 24pt for tiles, 22pt for metrics. Padding 18 / 16 / 14pt.
- **Hero badge** (cover): 204×112 pill, 46pt radius, orange → yellow gradient, a white dotted arc and sun inside, an amber disc behind one corner, white clouds overlapping the edges.
- **Circle button**: 42pt, white 10% fill and stroke, 16pt semibold glyph.
- **Event row**: 62pt; 38pt icon disc (tint 14%, or solid amber when live), title + note, bold time on the right. Past rows dim to 75%. Separators are 1pt white 7% from the text edge.
- **Chips**: 34pt capsules, black 32% fill, white 14% stroke, amber glyph + white time.
- **Segmented control**: black 35% capsule track; selected segment is solid amber with dark label.
- **Dock**: floating capsule, 20pt side margins, 6pt inner padding, four 52pt items; selected is amber on amber 14%, others white 40%.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; the amber button and cover copy use 28pt.
- Card gap 14pt, tile gap 12pt, metric gap 10pt.
- Header: amber eyebrow → 3pt → 32pt title, circle button trailing.
- Cover stack: badge → amber product name → headline → lead → time chips → open horizon band → page dots → button → footnote.
- Content screens raise the horizon to 24–36% so the glow backs the header; lower cards rest on night black.
- Scroll content keeps ≥ 120pt bottom inset for the dock or the floating button.
- The sun-arc glow is a 44pt radial tangerine fade (no blur) that stays inside the card padding.

## 6. Data, Media & Interactive States

- **Sun arc**: semi-ellipse from sunrise to sunset. Full path white 22%, 2pt, dash `2/7`; travelled path 4pt gradient butter → tangerine; sun = 24pt cream disc in a 38pt amber halo; times sit under the horizon line.
- **Day-length curve**: 3pt smooth tangerine/butter stroke over a tangerine 42% → 0% fill; dashed white 8% gridlines; the current month gets a cream dot, a drop line and an amber axis letter.
- **Quality bars**: 96pt capsule tracks in the well colour; fills amber → ember at half strength; today's bar is full butter → tangerine.
- **Compass dial**: hairline ring, 72 ticks, amber N; daylight sector in a radial tangerine wash; sunrise bearing dashed butter, sunset bearing solid tangerine; cream sun, white viewer dot.
- **Light timeline**: 12pt well track, golden segment butter → tangerine, blue-hour segment dusk blue, 18pt white knob for now.
- **Live state**: 7pt amber dot + amber label.
- **Deltas**: butter text on an amber 16% capsule; no red or green.
- **Pressed**: button scales to 0.98 and loses half its glow.

## 7. Do's & Don'ts

**Do**
- Keep the sky and the treeline on every screen; move the horizon rather than removing it.
- Use amber for exactly one action and for whatever is live right now.
- Let cards stay translucent so the glow shows through the top of the stack.

**Don't**
- Don't use pure grey or blue-black surfaces; darkness here is always brown.
- Don't use light or regular weights on the sky — 600 minimum.
- Don't introduce green, red or purple status colours; dusk blue is the only cool tone.
- Don't add shadows to cards; only the amber button glows.
- Don't use photos or network images; sky, sun and trees are drawn in code.
- Don't put text across the horizon band on the cover.
