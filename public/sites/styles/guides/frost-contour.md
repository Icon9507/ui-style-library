---
version: alpha
name: Frost Contour
description: "A light, map-first tracking style: a drawn frost-blue relief map runs edge to edge and one red stitched track ending in a blue live dot is the only loud line on it. Numbers ride on a frosted white sheet of r20 cards, bold rounded figures beside tiny Heavy capital units, while a five-step steepness ramp slices every profile and row bar so difficulty reads before any number does."
colors:
  primary: "#1A212F"
  accent: "#C8404A"
  light:
    map-valley: "#E6F2F3"
    map-low: "#D4EBED"
    map-high: "#A0B7C1"
    contour: "#7C9FAE"
    canvas: "#EEF5F6"
    surface: "#FFFFFF"
    slab: "#1A212F"
    hairline: "#E2E9EC"
    ink: "#1A212F"
    secondary: "#5E6672"
    tertiary: "#98A2AC"
    track: "#C8404A"
    interactive: "#3C82C6"
    interactive-tint: "#DDEBF7"
    live-dot: "#2F6FD6"
    hold: "#888890"
    bar-rest: "#B9CDD8"
    ramp: ["#6FAE8C", "#E3BE4A", "#E58E3F", "#C8404A", "#7A2634"]
  dark:
    map-valley: "#26394A"
    map-low: "#1C2A38"
    map-high: "#16202B"
    contour: "#3E5668"
    canvas: "#16202B"
    surface: "#232E3D"
    slab: "#0F151E"
    hairline: "#2E3A4A"
    ink: "#EEF3F5"
    secondary: "#A3ADB8"
    tertiary: "#6B7683"
    track: "#E0565F"
    interactive: "#6BA6E0"
    interactive-tint: "#22364C"
    live-dot: "#4C8CF0"
    hold: "#5C5F68"
    bar-rest: "#3A4E60"
    ramp: ["#7DBC9A", "#E8C75C", "#EC9A50", "#E0565F", "#A23A4A"]
typography:
  hero: { fontFamily: SF Pro Rounded, fontSize: 60px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1.2px }
  title: { fontFamily: SF Pro Rounded, fontSize: 32px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.5px }
  sheet-title: { fontFamily: SF Pro Rounded, fontSize: 24px, fontWeight: 800, lineHeight: 1.15, letterSpacing: -0.3px }
  stat-figure: { fontFamily: SF Pro Rounded, fontSize: 26px, fontWeight: 700, lineHeight: 1.05, letterSpacing: -0.4px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.2px }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 15px, fontWeight: 700, lineHeight: 1.2, letterSpacing: 0px }
  body: { fontFamily: SF Pro Rounded, fontSize: 14px, fontWeight: 500, lineHeight: 1.35, letterSpacing: 0px }
  meta: { fontFamily: SF Pro Rounded, fontSize: 12px, fontWeight: 500, lineHeight: 1.3, letterSpacing: 0px }
  caption: { fontFamily: SF Pro Rounded, fontSize: 11px, fontWeight: 500, lineHeight: 1.2, letterSpacing: 0px }
  unit: { fontFamily: SF Pro Rounded, fontSize: 10px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.6px }
  map-label: { fontFamily: SF Pro Rounded, fontSize: 9.5px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 1.5px }
rounded:
  facility: 2px
  strip: 4px
  tile: 16px
  card: 20px
  slab: 24px
  sheet: 30px
  capsule: 9999px
spacing:
  margin: 16px
  card-padding: 16px
  card-gap: 12px
  section-gap: 20px
  map-control: 42px
  row-height: 62px
  action-height: 48px
---

# Design System: Frost Contour (iOS)

All dimensions are iOS points (front matter writes px; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Primary mode: **light**; dark is a night mirror.

## 1. Visual Theme & Atmosphere

The page *is* the map: a drawn relief from valley `#E6F2F3` through `#D4EBED`, `#B0CDD2` to high ground `#A0B7C1`, soft hill-shading, 0.5pt `#7C9FAE` contours (every fifth 1pt), steel capital place names haloed white.

One **frosted sheet** floats over it (blurred map under 60–80% white, r30) holding white r20 cards. Map-free pages sit on frost `#EEF5F6` with at most one navy slab `#1A212F`. Two signature anchors: the **stitched track** (3pt red, pale casing, dashed strands, numbered waypoints, blue live dot) and the **gradient strip** — profiles and bars sliced into sage / straw / amber / red / wine by steepness.

**Key Characteristics:**
- Full-bleed drawn relief map; no photos, no satellite
- One translucent sheet per screen; white r20 cards inside, no card shadows
- Red `#C8404A` only for the track, ramp step 4 and one First Aid tile
- Blue `#3C82C6` on `#DDEBF7` for tappable tiles/links; live dot `#2F6FD6` ringed white
- Figures loudest: Bold rounded numeral + 10pt Heavy capital unit + 11pt grey caption with glyph
- At most one navy slab per screen, text white / 62% / 38% white
- 42pt frosted map discs with white rim; 11pt black facility squares, white glyphs

## 2. Color Palette & Roles

### Ink
- **Ink** `#1A212F` — titles, figures, CAT badge, current-week bar. Never `#000`.
- **Secondary** `#5E6672` — row meta, subtitles. **Tertiary** `#98A2AC` — captions, axes, averages.
- **Hairline** `#E2E9EC` 0.5pt. **On slab**: white, 62% white, 38% white.

### Surfaces
- **Map** ramp above; linework steel `#6890A8`, moss `#5F9A80`, ink, maroon `#6E2F38`, all ≤1pt.
- **Canvas** `#EEF5F6`; **Sheet** `.ultraThinMaterial` + white 70%; **Surface** `#FFFFFF`; **Slab** `#1A212F` with 6%-white contour texture.

### Accent discipline
- **Track red** `#C8404A`: track, ramp, First Aid tile (tint `#F6DADC`). Nothing else.
- **Interface blue**: action tiles, `+ Add` capsule, underlined links.
- **Ramp** `#6FAE8C` 0–3% · `#E3BE4A` 3–6% · `#E58E3F` 6–9% · `#C8404A` 9–12% · `#7A2634` 12%+ — content only.
- **Rest bars** `#B9CDD8`; GPS chip moss on white.

Contrast: Ink 16.1:1, Secondary 5.9:1 on white; Tertiary never interactive.

## 3. Typography & Hierarchy

| Role | Size | Weight | Tracking | Use |
|---|---|---|---|---|
| Hero | 60 | 800 | −1.2 | Slab figure; unit 18pt 800 at 62% white |
| Title | 32 | 800 | −0.5 | Page title |
| Sheet Title | 24 | 800 | −0.3 | Detail head; sheet header 18pt |
| Stat Figure | 26 | 700 | −0.4 | Bento card figures |
| Figure | 18 | 700 | −0.2 | Stat rows, list trailing values |
| Row Title | 15 | 700 | 0 | Rides, sectors, card titles |
| Body | 14 | 500 | 0 | Search, subtitles |
| Meta | 12 | 500 | 0 | Row meta, axis labels |
| Caption | 11 | 500 | 0 | Under-figure captions, 9pt glyph |
| Unit | 10 | 800 | +0.6 | `KM` `M` `%` caps, same baseline |
| Map Label | 9.5 | 800 | +1.5 (16%) | Steel, 1.5pt white halo |

All SF Pro Rounded (stand-in for a rounded geometric sans). Figures outrank titles; units never wrap below. `.monospacedDigit()` for timers and trailing values. Caps eyebrow only on the slab (11pt 800, +1.2). **Chinese:** PingFang SC Semibold titles, Regular meta; digits stay DIN-style Latin; CJK map labels tracking +0.5.

## 4. Component & Surface Craft

- **Stitched track**: 3pt `#C8404A`, round caps, 1.5pt white casing 70%; dashed strands 1.5pt, dash 4/3, 3pt offset. Waypoints 20pt discs, steel or ink fill, white rim, 11pt 800 numeral; detail view: white disc, red ring.
- **Live dot**: 14pt `#2F6FD6`, 3pt white ring, 24pt halo 20%.
- **Facilities**: 11pt black squares r2, white glyphs, 1pt gap; one red max.
- **Map controls**: 42pt frosted discs, 1pt white rim; stacked pairs share one capsule (layers / `3D`). Timer capsule 36pt: red 6pt dot + 15pt mono digits.
- **Search field**: white 44pt capsule, tertiary placeholder.
- **Action tiles**: 76pt, r16, blue tint, 22pt glyph over 12pt 600 label; First Aid red tint; `···` overflow 40pt wide.
- **Primary action**: full-width 48pt capsule, `#888890`, white 16pt 700 label + glyph.
- **Sheet header**: 32pt white close/more discs, centred 18pt 800 title, grabber 36×4 `#C9D3D8`.
- **Ride row**: 62pt; 44pt map thumb r10 with mini red track; title + meta; trailing figure over 52×4 ramp bar; tertiary chevron; hairline inset to text.
- **Slab**: r24, 20pt padding, 0.5pt 38% rule, three stat columns.
- **Bento / CAT**: white r20 card pair, 12pt gap; navy 26pt CAT capsule.
- **Sector row**: 36pt; 20pt ink numeral disc; name + km meta; 70×5 ramp bar on `#E8EEF1`; trailing 15pt figure + `%`.
- **Depth**: sheet shadow `#1A212F 10% / r24 / y−4` only.

## 5. Layout, Spacing & Rhythm

- Margin 16pt; card padding 16pt; card gap 12pt; section gap 20pt; floating sheet inset 12pt.
- Sheet covers 35–60% height; ≥260pt of map stays visible.
- Stat row: four equal columns, caption 4pt below figure.
- Primary action 12pt above the 34pt home-indicator inset; scroll inset ≥96pt.
- 4pt grid; one sheet, one slab, one action per screen. No tab bar: tiles + map discs navigate.

## 6. Data, Media & Interactive States

- **Distribution strip**: 14pt, r7, ramp segments, 2pt white gaps; legend 20pt figure + `%` + 6pt ramp dot + range caption.
- **Weekly bars**: 30pt wide, r6 top, rest `#B9CDD8`, current ink with bold label; values 11pt 700; average 1pt dashed tertiary.
- **Elevation profile**: per-sector ramp fills at 85%, 1.5pt ink outline, 6pt end rings, 6pt ramp ribbon.
- **Status**: GPS chip 24pt capsule, moss glyph + 11pt 700. Recording = red 6pt dot.
- **Empty**: sheet with one ink line + blue `+ Add` capsule.
- **Selected** = ink fill, never red. **Pressed** = scale 0.97, tint −6%. **Disabled** = 40%.

## 7. Do's & Don'ts

**Do**
- Run the map edge to edge under a translucent sheet.
- Encode steepness with the five-step ramp everywhere.
- Pair every figure with a Heavy capital unit on one baseline.
- Keep linework thin: ≤1pt contours, 3pt track.
- Use blue tint for taps; navy for one slab or start action.

**Don't**
- Never use photographs or satellite tiles.
- Never put red on buttons, badges or charts outside the steepness ramp (First Aid excepted).
- Never use opaque sheets that hide the map.
- Never black text.
- Never put shadows under cards.
- Never draw thick or coloured contour lines.
