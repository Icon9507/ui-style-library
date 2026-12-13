---
version: alpha
name: Velvet Hum
description: "A late-night music-making iOS style: pure black canvas with one soft violet / magenta / indigo nebula glowing behind the hero, gradient cover art held inside a doubled hand-scribbled white frame, rounded geometric headlines, and solid white capsule actions with a right-pinned arrow. A red-to-orange sunset pill is the only warm accent; the selected thing is always outlined or filled in white."
colors:
  primary: "#FFFFFF"
  accent: "#EE2F55"
  dark:
    canvas: "#000000"
    surface: "#111114"
    tab: "#16161A"
    hairline: "#FFFFFF24"
    hairline-soft: "#FFFFFF14"
    ink: "#FFFFFF"
    secondary: "#B4B4BE"
    tertiary: "#74747F"
    nebula-indigo: "#3347C8"
    nebula-violet: "#6A3FE4"
    nebula-magenta: "#C2267E"
    periwinkle: "#8493EE"
    sunset-start: "#EE2F55"
    sunset-end: "#FF9A1F"
    record-red: "#E0243F"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 34px, fontWeight: 600, lineHeight: 1.12, letterSpacing: 0px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 54px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0px }
  title: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 600, lineHeight: 1.15 }
  section: { fontFamily: SF Pro Rounded, fontSize: 20px, fontWeight: 600, lineHeight: 1.2 }
  lead: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 400, lineHeight: 1.4 }
  lyric: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 700, lineHeight: 1.3 }
  capsule: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  pill: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  art-small: 13px
  plan-card: 18px
  tile: 22px
  composer: 26px
  hero-card: 28px
  capsule: 9999px
  pill: 9999px
spacing:
  margin: 20px
  card-padding: 18px
  card-gap: 12px
  section-gap: 26px
  capsule-height: 58px
  chip-height: 34px
  tab-height: 60px
  frame-outset: 13px
---

# Design System: Velvet Hum (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Velvet Hum looks like a studio at 3 a.m. with the monitors off and one coloured lamp left on. The canvas is **true black** (`#000000`) — not charcoal — so that the single **nebula** behind the hero can do all the atmospheric work: three heavily blurred ellipses (indigo left, violet centre, magenta right) that never have an edge and never fill the screen.

The signature object is the **scribble-framed cover**: a square of gradient cover art inside two slightly different hand-wobbled white outlines, as if circled twice with a paint pen. It is the only non-geometric thing in the system and appears once per screen.

Actions are blunt and bright: a **solid white capsule** with a centred black label and a right-pinned arrow. Selection speaks the same language — white fill or a 1.5pt white outline on black. Warmth comes from one place only: the **sunset pill**, a red-to-orange gradient capsule for a badge, a delta, or a single "now" bar.

**Key Characteristics:**
- Pure black canvas `#000000`; one blurred nebula (indigo `#3347C8`, violet `#6A3FE4`, magenta `#C2267E`, blur 70–80pt) per screen
- Gradient cover art inside a doubled wobbly white outline (1.3pt at 92% + 1.0pt at 55%), outset 13–15pt
- White capsule CTA, 58pt, centred label + right-pinned `arrow.right`
- Selected card = black fill + 1.5pt white stroke, with a sunset pill overlapping its top-right corner
- Floating dark tab capsule; the selected tab expands into a white pill with its label
- Lyrics in bold; sung lines dimmed to 30–46% white, current line full white

## 2. Color Palette & Roles

### Ink & action
- **Ink** `#FFFFFF`: headlines, capsule fills, selected outlines, played waveform bars.
- **Secondary** `#B4B4BE`: lead paragraphs, tile labels, inactive tab glyphs.
- **Tertiary** `#74747F`: row metadata, timestamps, axis letters, fine print.

### Surfaces
- **Canvas** `#000000` — the only page background.
- **Surface** `#111114` — stat tiles and the hero card base, always with a 1pt `white 14%` hairline.
- **Glass black** `black 62%` — the composer card over the nebula; it darkens, never blurs.

### Glow & accent discipline
- **Nebula trio**: indigo, violet, magenta at 55–62% opacity before blur.
- **Periwinkle** `#8493EE`: quiet links ("See all 42"), the sparkle glyph, and the top of chart bars (`#8493EE → #3347C8`).
- **Sunset** `#EE2F55 → #FF9A1F`: badge pills and exactly one data highlight per chart. Never a CTA fill.
- **Record red** `#E0243F`: only the square inside the capture ring.

Contrast: Ink on Canvas 21:1; Secondary on Canvas 10.2:1; Tertiary on Canvas 4.6:1 (metadata only); black on white capsule 21:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Display | SF Pro Rounded | 34pt | 600 | Cover headline, two centred lines |
| Figure | SF Pro Rounded | 54pt | 600 | Hero stat numeral; unit in SF Pro 17 at 70% white |
| Title | SF Pro Rounded | 30–31pt | 600 | Screen titles, song title |
| Section | SF Pro Rounded | 20pt | 600 | Group heads ("Recent sessions") |
| Lyric | SF Pro | 18pt | 700 | Lyric lines; opacity carries the timing |
| Capsule | SF Pro | 17pt | 600 | White capsule labels |
| Body / Meta | SF Pro | 15 / 13.5pt | 400 | Descriptions, `style · length · date` lines |
| Pill | SF Pro | 10–12.5pt | 600 | Sunset pills; caps only for 1–2 word badges |

Principles: rounded for anything you would say out loud, plain SF for anything you would read. Sentence case throughout; all-caps is reserved for tiny badges (`NEW`, `PRIORITY QUEUE`). Durations, counts and percentages use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Scribble frame**: two closed polylines sampled every 6pt around a rectangle, each point jittered ±3pt by summed sines with different seeds. Strokes: 1.3pt white 92% and 1.0pt white 55%. The art inside has a 14% corner radius and a violet shadow (`#6A3FE4` 55%, r30, y12).
- **White capsule**: 58pt tall, full capsule, white; label centred in black, `arrow.right` 17pt semibold with 24pt trailing inset. One per screen.
- **Composer card**: 26pt radius, black 62% fill, 1.5pt white 85% stroke, 18pt padding. Footer row: capture ring (white ring, red rounded square), hint, compact white capsule.
- **Selected plan card**: 72pt tall, 18pt radius, black fill, 1.6pt white stroke, filled white check circle at left; a sunset pill overlaps the top-right corner by 14pt.
- **Tab capsule**: 60pt, `#16161A`, hairline, 28pt side margins, shadow `black 60% / r20 / y10`. Selected item stretches into a white pill with glyph + label; the rest are 58pt glyph-only.
- **Rows**: 56pt art tile, title + meta, 38pt circular play button; 1pt `white 8%` separators from the text edge.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (24pt for the cover CTA); card padding 16–20pt; tile gap 12pt; section gap 26pt.
- Hero screens are centre-aligned and split in two: the glowing object owns the upper 55%, words and the capsule own the black lower 45%.
- Working screens are left-aligned; the nebula is pushed up behind the header at 75% intensity so cards stay legible.
- On scrolling lists a 150pt black fade sits under the floating tab capsule so rows dissolve instead of clipping; fixed dashboards skip the fade and simply end 16pt above the capsule.
- Rows of chips that outgrow the 362pt column scroll horizontally with a trailing fade mask; nothing may widen the column.

## 6. Data, Media & Interactive States

- **Bars**: 18pt-wide capsules, vertical periwinkle → indigo gradient. The peak day swaps to the sunset gradient and shows its value above; days after the peak run at 45% opacity.
- **Waveform**: 58 rounded bars, 2.6pt gap, centred vertically; played portion white, remainder 24% white.
- **Mix legend**: a 2 × 2 grid under the segmented bar (dot, name in white, share in Secondary) — never one squeezed row.
- **Deltas**: always a sunset pill with a full phrase (`+23% vs last week`), never a bare green/red number.
- **Playing state**: the row's play button inverts to a white disc with a black pause glyph; a `NEW` sunset pill follows the title.

## 7. Do's & Don'ts

**Do**
- Keep the canvas true black and let one nebula carry all the colour atmosphere.
- Use white — filled or outlined — as the only way to say "selected" or "primary".
- Show the scribble frame once per screen, around the thing that matters most.

**Don't**
- Don't fill a CTA with the sunset or indigo gradient; the capsule is white.
- Don't put a hard edge on the glow or let it sit behind small text without a darkening layer.
- Don't use system `List`/`Form` styles, large nav bars, grey charcoal backgrounds, or drop shadows on text.
- Don't draw real third-party service logos; orbit tiles carry generic instrument glyphs only.
