---
version: alpha
name: Limelit Loom
description: "A night-studio iOS style for an AI video editor: green-tinted near-black canvas, a soft forest glow bleeding from the top, charcoal cards with barely-there hairlines, and one unmistakable 'beam' — a lime-to-mint-to-azure gradient reserved for the primary action. Section heads carry a tiny hand-drawn squiggle, top navigation is a folder tab cut out of a lighter strip, and every piece of media is a locally drawn sunset-and-hills scene."
colors:
  primary: "#C9F53D"
  accent: "#4BE3B1"
  dark:
    canvas: "#0A0D0C"
    surface: "#151A19"
    raised: "#1D2322"
    well: "#252C2A"
    tabbar: "#111514"
    hairline: "#FFFFFF14"
    ink: "#F5F7F6"
    secondary: "#9BA5A2"
    tertiary: "#5E6866"
    lime: "#C9F53D"
    mint: "#4BE3B1"
    azure: "#2F86F2"
    on-lime: "#0B0F0A"
    violet: "#A24BFF"
    coral: "#FF6B5E"
    glow-forest: "#1F6B3E"
    plan-top: "#24382B"
    plan-bottom: "#18201D"
typography:
  hero: { fontFamily: SF Pro, fontSize: 36px, fontWeight: 800, lineHeight: 1.05, letterSpacing: -0.8px, fontStyle: italic }
  figure: { fontFamily: SF Pro, fontSize: 40px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1px }
  title: { fontFamily: SF Pro, fontSize: 25px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.5px }
  section: { fontFamily: SF Pro, fontSize: 21px, fontWeight: 700, lineHeight: 1.2 }
  tab-selected: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 700, lineHeight: 1.0 }
  cta: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 700, lineHeight: 1.0 }
  row: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 500, lineHeight: 1.25 }
  card-title: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 600, lineHeight: 1.2 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  caption: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 500, lineHeight: 1.25 }
  badge: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 700, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  badge: 7px
  thumb: 12px
  feature: 14px
  tool: 16px
  tile: 18px
  cta: 22px
  card: 22px
  preview: 24px
  pill: 9999px
spacing:
  margin: 16px
  grid-margin: 10px
  card-padding: 18px
  card-gap: 14px
  tile-gap: 10px
  column-gap: 8px
  section-gap: 26px
  cta-height: 64px
  folder-height: 48px
  row-height: 52px
---

# Design System: Limelit Loom (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Limelit Loom is an editing bay after dark. The canvas is a near-black with a green cast (`#0A0D0C`) — never neutral grey, never pure black — and the home screen lets a blurred forest glow (`#1F6B3E`, 90pt blur) spill down from the top right, as if a monitor were lit just off-frame. Everything else is quiet charcoal: `#151A19` cards, `#1D2322` raised controls, 0.5pt white-8% hairlines instead of shadows.

Into that darkness goes exactly one loud thing: **the beam**. It is a horizontal gradient that holds lime (`#C9F53D`) for the first third, melts to mint (`#4BE3B1`) and lands on azure (`#2F86F2`) at the far right edge. It fills the one primary action per screen (New Project, Use Template), the playback progress, and today's bar in a chart. Its two-stop sibling (lime → mint) colours tool glyphs, the selected-tab underline and the section squiggle. Labels on the beam are near-black, never white.

**Key Characteristics:**
- Green-black canvas `#0A0D0C` with a forest glow at the top of the home screen only
- The beam: lime → mint → azure, one primary action per screen, `#0B0F0A` label, mint 28% glow shadow
- Italic extra-bold hero title in white fading to pale mint, with a spaced italic sub-line framed by ✦ marks
- Folder-tab header: a `#1D2322` strip with the selected tab cut out in canvas colour, flared at its bottom-right
- 3pt gradient squiggle under the selected section title instead of a straight underline
- Trending thumbnails tilted ±2–5° like prints tossed on a table
- `✦ AI` badge: black 45% rounded tag, white 11pt bold, top-left on every generated thumbnail

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#0A0D0C` — the only page background; also the fill of the selected folder tab.
- **Surface** `#151A19` — list cards, chart card, stat tiles, timeline tray.
- **Raised** `#1D2322` — tool cards, selected chip, circular nav buttons, folder strip.
- **Well** `#252C2A` — inactive chart bars, ring tracks.
- **Tab bar** `#111514` with a 0.5pt hairline on top.
- **Hairline** white 8% at 0.5pt; media edges use white 10–14%.

### Text
- **Ink** `#F5F7F6`: titles, row labels, values, selected tab.
- **Secondary** `#9BA5A2`: authors, counts, captions, unselected header tabs.
- **Tertiary** `#5E6866`: unselected tab bar items, chevrons, axis labels.

### Beam & accents
- **Lime** `#C9F53D`: solid small buttons (Manage), positive deltas, the selected clip outline, numerals that sell (`18+`).
- **Mint** `#4BE3B1`: secondary deltas, waveform, drive/favourite glyphs.
- **Azure** `#2F86F2`: only ever the tail of the beam; never used alone.
- **On-lime** `#0B0F0A`: all text and glyphs sitting on lime or the beam.
- **Violet** `#A24BFF`: the "Omni"-style new-feature flag and promo art. **Coral** `#FF6B5E`: notification dot, gift/task glyph, flame gradient.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Hero | SF Pro italic | 36pt | 800 | −0.8 | Home feature title, one per app |
| Figure | SF Pro | 40pt | 700 | −1.0 | Headline stat, monospaced digits |
| Title | SF Pro | 25–26pt | 700 | −0.5 | Template name, plan name |
| Section | SF Pro | 21pt | 700 | 0 | Section heads with squiggle or sparkle |
| Tab selected | SF Pro | 19pt | 700 | 0 | Folder-tab label; siblings 16pt 500 |
| CTA | SF Pro | 18pt | 700 | 0 | Beam button label |
| Card title | SF Pro | 14pt | 600–700 | 0 | Template titles, feature tiles |
| Meta | SF Pro | 13pt | 400 | 0 | Author, use counts |
| Badge / Tab | SF Pro | 11pt | 700 / 500 | 0 | AI badge, durations, tab bar |

Principles: one typeface, weight does the work. Italic is reserved for the hero and its sub-line. Title Case for actions and tabs, sentence case for content titles. Every number uses `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Beam button**: 64pt tall (58pt in a bottom bar), 20–22pt continuous radius, beam fill, shadow `mint 28% / r18 / y8`. Leading glyph is a 22pt near-black rounded square with a lime `+`.
- **Tool card**: 72pt tall, Raised fill, 16pt radius, hairline; gradient glyph above a 13pt semibold label. Optional violet flag overhangs the top-right corner by 5pt.
- **Folder header**: 48pt strip in Raised that runs under the status bar. Selected tab = canvas-coloured shape, 16pt top radii and a 14pt concave flare; label over a 22×3.5pt gradient capsule.
- **Template card**: scene art with 12pt radius, AI badge top-left, duration capsule bottom-right; below it a 14pt title, then a 16pt avatar, author, scissors glyph and use count.
- **Plan card**: diagonal `#24382B` → `#18201D` gradient, faint lime ring watermark, five benefit glyphs, and a black-28% footer row for credits with a 28pt progress ring.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt; the wide action rows and the masonry grid tighten to 10–12pt so they feel edge-hungry.
- Masonry: two columns, 8pt gutter, 14pt between cards; heights vary 180–262pt so columns never align.
- Bottom content inset ≥ 120pt for the tab bar or the floating action bar, which fades into the canvas rather than sitting on a plate.

## 6. Data, Media & Interactive States

- **Scene art**: three-stop vertical sky, a sun disc at 34% of the short side with a blurred halo, three layered sine-hill silhouettes at 45/75/100% opacity. Drawn with shapes — no bitmaps.
- **Bars**: seven columns, 9pt radius, Well fill; today uses the beam rotated vertical, with its value and weekday label lifted to lime/ink.
- **Player**: 64pt ultra-thin-material play disc, 4pt beam progress with an 11pt white knob, timecodes at 11pt.
- **Timeline**: 46pt clip thumbnails with per-clip durations, the active slot outlined 2pt lime, a mint waveform track, and a white playhead with a 9pt cap. The strip runs off the right edge on purpose — it is clipped by the tray, never widening the page (same rule for the home Trending row, which peeks its 4th card at the screen edge).
- **Selected**: white text + gradient underline (header), Raised capsule (chips), white glyph (tab bar). Pressed: scale 0.97, no colour shift.

## 7. Do's & Don'ts

**Do**
- Keep one beam-filled action per screen and put near-black text on it.
- Let media be the colour; keep chrome charcoal and hairlined.
- Tilt loose thumbnails a few degrees; keep grid thumbnails square to the axis.
- Use the squiggle or gradient capsule to mark selection in headers.

**Don't**
- Don't use azure, violet or coral as button fills — azure exists only inside the beam.
- Don't add drop shadows to neutral cards; only the beam glows.
- Don't put white text on lime, or lime text on light surfaces.
- Don't use neutral grey or pure black backgrounds; the canvas always leans green.
