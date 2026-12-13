---
version: alpha
name: Orchid Bezel
description: "A showroom-dark iOS style for a lock-screen and theme studio: a near-black indigo canvas lit by plum, teal and ultramarine aurora glows, silver-bezel phone mockups carrying Canvas-painted wallpapers, indigo glass tiles with white line glyphs, and one glossy blush-to-magenta-to-violet pill that owns every primary action. Heavy white sans headlines, a champagne lock-screen clock as the only warm note."
colors:
  primary: "#EE5BF5"
  accent: "#8A4DFF"
  dark:
    canvas: "#07060F"
    glow-plum: "#4A1E5C"
    glow-teal: "#0F4A4A"
    glow-navy: "#1B2A5E"
    glow-ultra: "#2A1FB8"
    surface: "#1A1740"
    tile: "#241F66"
    tile-stroke: "#8C7BFF"
    dock: "#15141C"
    ink: "#FFFFFF"
    secondary: "#B9B4D0"
    tertiary: "#7E7A96"
    orchid: "#C77DFF"
    blush: "#FBD8FF"
    magenta: "#EE5BF5"
    violet: "#8A4DFF"
    champagne: "#F3D9A4"
    live-teal: "#3FD6B8"
typography:
  display: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.6px }
  title: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 800, lineHeight: 1.12, letterSpacing: -0.5px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 36px, fontWeight: 800, lineHeight: 1.0 }
  clock: { fontFamily: SF Pro Rounded, fontSize: 79px, fontWeight: 600, lineHeight: 1.0 }
  nav-title: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  section: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  cta: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 500, lineHeight: 1.3 }
  badge: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 800, lineHeight: 1.0 }
  eyebrow: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.8px }
  tab: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  badge: 9px
  tile: 20px
  shot: 22px
  dock: 22px
  cta: 24px
  card: 26px
  hero: 28px
  bezel: 17%
  chip: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  card-gap: 14px
  tile-gap: 10px
  section-gap: 22px
  cta-height: 62px
  dock-height: 66px
  dock-inset: 28px
---

# Design System: Orchid Bezel (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark mode only. Sample product: "Velour".

## 1. Visual Theme & Atmosphere

Orchid Bezel is a showroom at night. The canvas is a near-black indigo (`#07060F`) that is never flat: four large radial glows sit behind everything — plum at the left edge mid-height, deep teal at the right, a navy bloom near the top and an ultramarine wash rising from the bottom edge. No content ever sits on plain black.

Merchandise is shown as physical objects: **silver-bezel phone mockups** carrying Canvas-painted wallpapers, and **indigo glass tiles** with white line glyphs that drift off both screen edges. Every commitment funnels into the **gloss pill** — blush-white at the left, hot magenta, then violet, with a magenta glow beneath. Type is heavy white SF Pro with rounded numerals; champagne is the only warm colour.

**Key Characteristics:**
- Near-black indigo canvas `#07060F` with four fixed aurora glows
- One gloss pill per screen: blush → magenta → violet, 62pt tall, 24pt radius, trailing chevron
- Silver-bezel phone mockups with Canvas wallpapers; indigo glass tiles with white line glyphs
- Gradient count badges holding heavy rounded numerals (`48`, `6`, `4`)
- Floating charcoal dock; selected tab in orchid with a 2.5pt gradient underline
- Champagne `#F3D9A4` clock as the single warm accent

## 2. Color Palette & Roles

### Stage
- **Canvas** `#07060F` — the only base colour.
- **Glows** — plum `#4A1E5C`, teal `#0F4A4A`, navy `#1B2A5E`, ultramarine `#2A1FB8` at 55–75%; radial, 260–320pt, fixed positions on every screen.
- **Surface** `#1A1740` at 55% with a 1pt white 10% stroke — glass cards for stats and lists.
- **Tile** `#241F66` at 62% with `#8C7BFF` 28% stroke — widget tiles, icon chips, inactive chart bars.

### Ink
- **Ink** `#FFFFFF` — headlines, figures, glyphs.
- **Secondary** `#B9B4D0` — supporting copy, units.
- **Tertiary** `#7E7A96` — metadata, axis labels, legal footnotes.

### Accent discipline
- **Gloss gradient** (blush → magenta → violet) — the primary pill only.
- **Accent gradient** (magenta → violet) — selected chip, count badges, progress fills, dock underline.
- **Orchid** `#C77DFF` — selected tab glyph, "See all" links, small stat glyphs.
- **Champagne** `#F3D9A4` — lock clock, rating star, themed icon glyphs inside mockups.
- **Live teal** `#3FD6B8` — a live/charging status dot and its label; at most once per screen.

Contrast: Ink on Canvas 20.1:1; Secondary on Canvas 10.0:1; pill labels stay 20pt bold or larger.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 34pt | 800 | −0.6 | Onboarding headline, centred, 2 lines |
| Title | SF Pro | 28pt | 800 | −0.5 | Pack name on detail and featured card |
| Clock | SF Pro Rounded | 30% of mockup width | 600 | 0 | Lock-screen time, champagne gradient |
| Figure | SF Pro Rounded | 26–36pt | 800 | 0 | Ring percentage, stat tiles, time-to-full |
| Section | SF Pro | 19pt | 700 | 0 | Group heads with an orchid trailing link |
| CTA | SF Pro | 20pt | 700 | 0 | Gloss pill label |
| Body | SF Pro | 16.5pt | 400 | 0 | Onboarding subcopy in Secondary |

Principles: Title Case heavy headlines; rounded numerals; all-caps only inside a filled capsule. Everything inside a mockup scales with mockup width.

## 4. Component & Surface Craft

- **Gloss pill**: 62pt tall, 24pt continuous radius, horizontal 4-stop gradient, a white 30% → 0% sheen over the top half, 0.75pt white 35% inner stroke, shadow `magenta 45% / r24 / y10`. Label centred; `chevron.right` pinned 28pt from the trailing edge.
- **Phone mockup**: height = 2.05 × width, radius 17% of width. Bezel is a diagonal silver gradient (`#F4F2FF → #8D89A8 → #E2DEF5 → #6B6785`), 1.4% of width, with a black inner lip and a black island capsule 30% wide. Shadow `black 55%`.
- **Lock / Home face**: champagne clock over three frosted capsules (white 18%); or a frosted widget, a 4-column grid of indigo icons with champagne glyphs, and a frosted dock.
- **Glyph tile**: square or double-wide, radius 30% of height, one white SF Symbol at 42% of height, regular weight.
- **Glass card**: 26–28pt radius, 16–18pt padding, never nested.
- **Chips**: 36pt capsules; selected = accent gradient with white label; idle = white 7% with a white 10% stroke and Secondary label.
- **Dock**: floats 28pt from each side, 66pt tall; five items; idle glyphs at white 34%.
- **Nav**: no system bar; bare 24pt glyphs flank a centred 20pt bold title, pushed screens use 40pt frosted circles.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (22pt on full-bleed commerce screens); card gap 14pt; section gap 22pt; tile gap 10pt.
- **Cover**: brand / Skip row, then a tile wall from 104pt with rows offset −18/+26/−34/+12pt; a 264pt mockup starting at 232pt, swallowed by a canvas fade from 52% height; headline, subcopy, page dots and pill stack up from the bottom.
- **Feed**: nav → chip rail → 172pt featured card → three 196pt lock-screen shots → a row of 52pt widget tiles above the dock; nothing widens the screen.
- **Stats**: ring hero → three stat tiles → 7-day bars → ranked scene list.
- **Detail**: two 168pt mockups side by side, title block, count badges, palette row, pill anchored at the bottom.

## 6. Data, Media & Interactive States

- **Charge ring**: 13pt stroke, round cap, angular gradient violet → magenta → blush over a white 8% track, magenta glow.
- **Bars**: 26pt wide, 9pt radius. Default fill is tile-stroke 75% → tile; only the peak bar takes the blush → magenta → violet fill and glow. Ranked rows use a 6pt accent-gradient progress capsule.
- **Wallpapers**: Canvas-painted from a `WallStyle` (sky stops, orb, ridges, stars, seed); the orb sits below the clock and capsules; presets Orchard, Dune, Tide, Ember, Glacier, Graphite.
- **Pressed / selected**: pill scales to 0.98; selection is a gradient fill (chips) or orchid tint plus underline (dock), never a white fill.
- **Loading / offline**: a 28pt accent-gradient ring spinner on the bare canvas; a centred glass card with one orchid text action.

## 7. Do's & Don'ts

**Do**
- Keep the aurora glows on every screen, in the same positions.
- Show merchandise inside a bezel or a tile; a wallpaper should never appear as a bare rectangle without a stroke.
- Use exactly one gloss pill per screen and put a short reassurance line under it.

**Don't**
- Don't use the gloss gradient for anything but the primary action; secondary accents use the two-stop magenta → violet.
- Don't introduce red, green or orange status colours; live state is teal, emphasis is magenta.
- Don't use system `List`, grouped forms, large-title nav bars or opaque white surfaces.
