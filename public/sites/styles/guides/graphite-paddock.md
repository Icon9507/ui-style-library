---
version: alpha
name: Graphite Paddock
description: "A dark, workshop-flat iOS style for a car-build studio: a single graphite canvas, wide heavy uppercase wordmarks as screen titles, studio-lit car tiles with centred captions, a flat four-item tab bar with shouting labels, and one ember-orange accent that marks the active tab, the PRO badge and the single call to action. Tiny orange play-triangles replace chevrons everywhere."
colors:
  primary: "#F26B1D"
  accent: "#E8371E"
  dark:
    canvas: "#242424"
    bar: "#2E2E2E"
    surface: "#303030"
    surface-hi: "#3A3A3A"
    well: "#1A1A1A"
    hairline: "#4A4A4A"
    ink: "#FFFFFF"
    text: "#E4E4E4"
    secondary: "#A6A6A6"
    tertiary: "#767676"
    ember: "#F26B1D"
    ember-deep: "#E8371E"
    on-ember: "#1A0D05"
    tail-red: "#FF2D2D"
typography:
  wordmark: { fontFamily: SF Pro Expanded, fontSize: 30px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.5px }
  build-title: { fontFamily: SF Pro Expanded, fontSize: 23px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -0.3px }
  figure: { fontFamily: SF Pro Expanded, fontSize: 26px, fontWeight: 800, lineHeight: 1.0 }
  section: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  card-head: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 700, lineHeight: 1.2 }
  hero-line: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  cta: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.0 }
  caption: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 500, lineHeight: 1.2 }
  body: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  badge: { fontFamily: SF Pro Expanded, fontSize: 10.5px, fontWeight: 800, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.2px }
rounded:
  badge: 3px
  chip: 4px
  segment: 6px
  segment-track: 8px
  tile: 10px
  pill: 9999px
spacing:
  margin: 16px
  tile-gap-row: 8px
  tile-gap-grid: 16px
  card-padding: 14px
  card-gap: 14px
  section-gap: 30px
  hero-height: 272px
  tile-height: 188px
  cta-height: 46px
---

# Design System: Graphite Paddock (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Graphite Paddock looks like the inside of a detailing bay with the lights on. The canvas is one flat mid-graphite (`#242424`) — deliberately not black, so that studio-lit car imagery glows against it instead of sinking into it. There is no glass, no blur, no elevation: surfaces are told apart only by a one-step lighter fill (`#303030`) and by imagery.

The signature is the **wordmark title**. Every tab opens with its name set in SF Pro Expanded Heavy, uppercase, 30pt, hard against the left margin — `STUDIO`, `FEED`, `STATS` — like lettering on a pit wall. Opposite it sits a small ember **PRO** plate. Under the title the screen is almost entirely pictures: a full-bleed hero bay, then rails and grids of **car tiles** — 10pt-radius rectangles holding a side-profile car in a lit scene, with a short caption centred over a bottom scrim.

Colour is rationed. **Ember orange** (`#F26B1D`, graded to `#E8371E` on fills) appears on the active tab, the PRO plate, the single CTA capsule, and the 7pt play-triangles that stand in for every chevron. Everything else is white, grey and paint.

**Key Characteristics:**
- Flat graphite canvas `#242424`; tab/CTA bar one step up at `#2E2E2E`; cards `#303030`; no shadows on chrome
- Screen titles in SF Pro Expanded 800, uppercase, 30pt, tracking −0.5
- Car tiles: 10pt continuous radius, scene + car drawn edge to edge, black 0→62% scrim on the lower half, 15pt medium white caption centred 14pt from the bottom
- Ember gradient `#F26B1D → #E8371E`, always left to right, always with near-black `#1A0D05` text on top
- Tiny solid play-triangle (7–9pt) as the universal "go" glyph: after `View All`, inside CTAs, at row ends
- Flat tab bar: 21pt filled SF Symbols, 10.5pt bold uppercase labels, white when idle, ember when active

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#242424` — the only page background.
- **Bar** `#2E2E2E` — tab bar and the sticky render bar; a 0.5pt white 6% line on its top edge.
- **Surface** `#303030` — stat cards, option list.
- **Surface-hi** `#3A3A3A` — segmented track, idle chart bars.
- **Well** `#1A1A1A` — selected segment, icon wells, progress tracks.

### Text
- **Ink** `#FFFFFF` — wordmarks, section heads, tile captions, figures, idle tab items.
- **Text** `#E4E4E4` — group labels (`Paint & Wrap`), row names.
- **Secondary** `#A6A6A6` — `View All`, subtitles, date ranges.
- **Tertiary** `#767676` — unselected segment labels, footnotes, idle axis letters.

### Accent
- **Ember** `#F26B1D` and **Ember-deep** `#E8371E` — one gradient, one job: "this is live / this is the action". Solid ember (no gradient) is used for glyphs and 2pt selection rings.
- **On-ember** `#1A0D05` — all text and glyphs placed on the gradient. Never white on ember.

Contrast: Ink on Canvas 15.6:1; Secondary on Canvas 6.5:1; On-ember on Ember 6.3:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro Expanded | 30pt | 800 | −0.5 | Tab titles, uppercase |
| Build Title | SF Pro Expanded | 23pt | 800 | −0.3 | Name of a build on detail |
| Figure | SF Pro Expanded | 26pt | 800 | 0 | Headline numerals on stat cards |
| Section | SF Pro | 19pt | 700 | 0 | Uppercase rail heads (`HOT THIS WEEK`) |
| CTA | SF Pro | 17pt | 700 | 0 | Capsule labels |
| Caption | SF Pro | 15pt | 500 | 0 | Tile captions, title case |
| Body | SF Pro | 16pt | 400 | 0 | Group labels, `View All` |
| Badge | SF Pro Expanded | 10.5pt | 800 | 0 | `NEW`, `4K`, view chips |
| Tab | SF Pro | 10.5pt | 700 | +0.2 | Uppercase tab labels |

Principles: expanded width is reserved for names and numbers — wordmarks, build titles, figures, badges. Running text stays in standard-width SF Pro. Uppercase belongs to titles, section heads, segments and tabs; captions and sentences are title or sentence case. Numerals in rows and charts use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Title bar**: wordmark left, 6pt below the safe area, 14pt above content; trailing slot holds the PRO plate (15pt black expanded, 8×3pt padding, 3pt radius, ember gradient) or a single 20pt line glyph.
- **Hero bay**: full width, 272pt tall, square corners. Scene: wall gradient, lighter floor, a soft radial spot behind the car — no ceiling light bars here or in the detail hero (they would collide with the bay chip / status bar); the three bars appear only on studio tiles. A 4pt-radius black 45% chip top-left carries an ember dot and the bay label. Bottom 20pt: hero line + `Start ▸` capsule (36pt tall).
- **Car tile**: 142×188 in rails, flexible × 184 in two-up grids. Horizon at 58% of height, car 84% of width. Optional badge top-left, 8pt inset.
- **Segmented control**: 36pt overall, 2pt inner padding, 8pt track radius, 6pt segment radius, 15pt bold uppercase labels.
- **Option row**: 58pt; 34pt well square (6pt radius) with ember glyph, 16pt semibold name, 13.5pt secondary detail, trailing 8pt tertiary triangle.
- **Swatch**: 34pt circle with a top-light/bottom-dark gloss overlay; selected adds a 44pt, 2pt ember ring.
- **Render bar**: bar-coloured strip pinned to the bottom; cost on the left, 46pt ember capsule on the right.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt. Heroes and rails bleed to the screen edge; rails start at the margin and run off the right side showing roughly 2.6 tiles.
- Rail tiles are tight (8pt gap); grid tiles breathe (16pt gap).
- Section head → rail 12pt; rail → next section 30pt.
- Stat cards: 14pt padding, 14pt between cards, three figure cards share a row with 10pt gaps.

## 6. Data, Media & Interactive States

- **Imagery**: every picture is a lit scene plus a side-profile vehicle — studio, spray booth, neon bay, coast road, snow, dunes. Cars are always grounded by a blurred contact shadow and carry a top sheen and a darker sill. Scene details (road dashes, light bars) stay clear of the caption and any chip.
- **Week bars**: 22pt wide, 3pt radius, max 96pt tall; idle bars `#3A3A3A`, the peak day alone takes the ember gradient with its value and weekday in ember/white. Values sit above every bar.
- **Finish mix**: one 12pt stacked strip with 2pt gaps; ember for the leading share, three descending greys for the rest; legend below with 8pt keys and bold percentages.
- **Mod usage**: 4pt capsule meters on a well track; the top row is ember, the rest `#8A8D92`.
- **Selected**: ember (tab, ring, chip) or the dark outlined plate (segment). Never a lighter fill.

## 7. Do's & Don'ts

**Do**
- Open every tab with its uppercase expanded wordmark; let it be the largest text on screen.
- Let pictures carry the colour; keep chrome graphite, white and one orange.
- Put near-black text on ember fills.
- Use the small play-triangle wherever a chevron would normally go.

**Don't**
- Don't use pure black backgrounds, blur materials or drop shadows on UI surfaces.
- Don't add a second accent hue, and don't run the ember gradient vertically.
- Don't round tiles beyond 10pt or turn the hero into an inset card.
- Don't highlight more than one bar, one meter and one CTA per screen in ember.
