---
version: alpha
name: Pink Noise
description: "A stage-lit offline music player for iOS: an aubergine-black canvas, one saturated magenta used as light rather than paint, a translucent spotlight cone that falls on whatever is playing, and broken concentric arcs that orbit discs like sound made visible. Type is heavy, white and tightly tracked; every container is a capsule or a soft 24–28pt card; there are no borders, only tonal steps and glow."
colors:
  primary: "#E6059E"
  accent: "#FF5CC8"
  dark:
    canvas: "#1B1922"
    surface: "#26242E"
    raised: "#33313C"
    plum: "#43213F"
    hairline: "#FFFFFF12"
    magenta: "#E6059E"
    magenta-hi: "#FF5CC8"
    magenta-lo: "#9A0A70"
    magenta-pale: "#FFB8E6"
    ink: "#FFFFFF"
    secondary: "#A29FAE"
    tertiary: "#6B6878"
    vinyl: "#100E15"
  light:
    canvas: "#F7F4F8"
    surface: "#FFFFFF"
    raised: "#EEE9F0"
    plum: "#FBDDF1"
    hairline: "#1B19221A"
    magenta: "#D4048F"
    magenta-hi: "#E6059E"
    magenta-lo: "#9A0A70"
    magenta-pale: "#F7A9DC"
    ink: "#1B1922"
    secondary: "#625F6E"
    tertiary: "#9C99A8"
    vinyl: "#1B1922"
typography:
  display: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 800, lineHeight: 1.12, letterSpacing: -0.8px }
  figure: { fontFamily: SF Pro, fontSize: 50px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -1.8px }
  screen-title: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 800, lineHeight: 1.1, letterSpacing: -0.9px }
  track-title: { fontFamily: SF Pro, fontSize: 27px, fontWeight: 800, lineHeight: 1.15, letterSpacing: -0.7px }
  wordmark: { fontFamily: SF Pro, fontSize: 25px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.6px }
  section: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 800, lineHeight: 1.2, letterSpacing: -0.3px }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  cta: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.9px }
  eyebrow: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 1.1px }
  tag: { fontFamily: SF Pro, fontSize: 10px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0.4px }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  tag: 5px
  thumb: 12px
  art: 18px
  tile: 24px
  card: 28px
  pill: 9999px
  tab-capsule: 9999px
spacing:
  margin: 20px
  card-padding: 20px
  card-gap: 14px
  row-height: 64px
  section-gap: 26px
  search-height: 46px
  cta-height: 50px
  tab-height: 64px
  play-button: 76px
---

# Design System: Pink Noise (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The system is dark-first; the light token set exists for completeness but the showcase renders dark.

## 1. Visual Theme & Atmosphere

Pink Noise looks like a small club stage seen from the back of the room: everything is dark aubergine (`#1B1922`) until a single magenta spotlight is switched on. That light is the whole brand. It is never a flat fill behind content — it arrives as a **beam**: a trapezoid cone that fades from fully transparent at its wide end to about 30% magenta at its narrow end, edged with a 1pt lighter stroke. On the cover it falls from the ceiling onto a glowing floor pad; on Now Playing it falls onto the spinning record; on Listening it rises inside the hero card.

The second signature is the **broken arc**: concentric rings that are deliberately incomplete, each trimmed to one or two segments of different weight (5 / 3 / 1.5pt) and opacity. Around a disc they read as vibration; flattened to 30% height they become ripples on the stage floor. Genre rings and progress tracks inherit the same vocabulary, so data feels like part of the illustration.

Surfaces are borderless and tonal. Three steps of the same aubergine — canvas, surface `#26242E`, raised `#33313C` — separate layers; shadows are black and wide, and only magenta objects are allowed to glow. Typography is loud and simple: SF Pro at weight 800, white, tightly tracked, centred on the cover and left-aligned everywhere else. Album artwork is the only place other hues (violet, tangerine, teal) appear.

**Key Characteristics:**
- Aubergine-black canvas `#1B1922`; no pure black, no grey
- One hue: magenta `#E6059E`, with highlight `#FF5CC8` and shade `#9A0A70`
- Spotlight beam (gradient trapezoid, 0 → 30% magenta, 1pt lit edge) on every hero
- Broken concentric arcs at 5 / 3 / 1.5pt around discs and on the floor
- Capsule everything: search, CTA, mini player, tab bar, scrubber, bars
- Heavy white headlines (800), tracking −0.3 to −1.8
- Magenta CTAs carry their own glow: `magenta 45% / r22 / y10`
- Scrubber knob is a magenta circle holding a tiny waveform glyph
- Floating tab capsule, selected = magenta glyph + white bold label

## 2. Color Palette & Roles

### Light source
- **Magenta** `#E6059E`: CTA fill, active bar, play button, selected tab glyph, arcs, beam tint, the first half of the wordmark.
- **Magenta Hi** `#FF5CC8`: text-sized accents on dark (links, now-playing title, deltas), gradient top stop, beam edge.
- **Magenta Lo** `#9A0A70`: extrusion side of floating tiles, gradient bottom stop on the hero disc.
- **Magenta Pale** `#FFB8E6`: third series in ring charts only.
- **Plum** `#43213F`: the "unlit" version of magenta — scrubber track, delta chip, heart button well.

### Stage
- **Canvas** `#1B1922` — the only screen background.
- **Surface** `#26242E` — cards, tab capsule, circular icon buttons.
- **Raised** `#33313C` — search pill, mini player, neutral tags, ring tracks.
- **Vinyl** `#100E15` — record body only; the darkest value in the system.
- **Hairline** white 7%, 0.5pt — only on floating capsules that overlap scrolling content.

### Text
- **Ink** `#FFFFFF` titles and values · **Secondary** `#A29FAE` artists, captions, units · **Tertiary** `#6B6878` durations, placeholders, inactive tabs.

Contrast: Ink on Canvas 16.6:1; Secondary on Canvas 6.6:1; Magenta Hi on Canvas 6.4:1; white on Magenta 4.6:1 (CTA labels are 15pt/800 or larger). Tertiary is never used for interactive labels.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro | 50pt | 800 | −1.8 | Hero stat numerals; units at 20pt/700 secondary |
| Screen Title | SF Pro | 32pt | 800 | −0.9 | "Listening" |
| Display | SF Pro | 31pt | 800 | −0.8 | Cover headline, centred, 2 lines |
| Track Title | SF Pro | 27pt | 800 | −0.7 | Now Playing |
| Wordmark | SF Pro | 25pt | 800 | −0.6 | "Pink" magenta + "Noise" white, no gap |
| Section | SF Pro | 20pt | 800 | −0.3 | "Jump back in", "All songs" |
| Row Title | SF Pro | 16pt | 600 | 0 | Song rows; turns Magenta Hi when playing |
| Body | SF Pro | 15pt | 400 | 0 | Cover subcopy, line spacing +3 |
| Meta | SF Pro | 12.5–13pt | 400/500 | 0 | Artists, durations (monospaced digits) |
| CTA | SF Pro | 15pt | 800 | +0.9 | Uppercase pill labels |
| Eyebrow | SF Pro | 10.5pt | 800 | +1.1 | "PLAYING FROM ALBUM", "UP NEXT" |
| Tag | SF Pro | 10pt | 700 | +0.4 | FLAC / ALAC / OFFLINE |
| Tab | SF Pro | 11pt | 700/500 | 0 | Tab capsule labels |

Principles: two weights do the work — 800 for anything that names something, 400 for anything that describes it. Uppercase is reserved for CTAs, eyebrows and format tags. All times and counts use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Beam**: `Beam(top:bottom:)` trapezoid; fill linear gradient magenta 0% → 26–34%; stroke gradient Magenta Hi 0% → 55% at 1pt. Wide end is always the far end of the light.
- **Orbit arcs**: six trimmed circles on three diameters (d, d−26, d−48), weights 5 / 3 / 1.5pt, round caps, opacities 100–25%, each diameter rotated differently so gaps never align.
- **Floor rings**: the same arcs with butt caps drawn in Canvas under a `scaleY 0.30` transform, plus four stacked ellipses for the glowing pad. The outermost ring radius is 48% of the canvas width so its 9pt stroke never clips at the edges.
- **Floating tile**: 46–60pt rounded square (9pt radius), pink-to-magenta diagonal gradient, 1pt white 35% rim, a Magenta Lo copy offset (9, −7) behind for fake extrusion, tilted ±5–8°.
- **CTA pill**: 50pt capsule, vertical gradient `#FF4FC3 → #E6059E`, uppercase label, magenta glow. One per screen.
- **Search pill**: 46pt capsule in Raised; white magnifier, tertiary placeholder, no border.
- **Segments**: plain text tabs; selected is 800 white with an 18×3.5pt magenta capsule beneath — no container.
- **Song row**: 64pt; 48pt artwork (12pt radius) · title + format tag + artist · duration · ellipsis. No separators; rhythm comes from the thumbnails. Playing row dims its art 55% and overlays a waveform glyph.
- **Format tag**: 17pt high, 5pt radius. Lossless = Plum fill + Magenta Hi text; lossy = Raised + Secondary.
- **Mini player**: 58pt Raised capsule, circular art with spindle hole, 38pt magenta pause, a 2.5pt progress line inset along its bottom edge.
- **Tab capsule**: 64pt Surface capsule, 20pt side margins, hairline, shadow `black 35% / r20 / y10`; content fades into canvas behind it, and the fade runs solid through the home-indicator area so nothing peeks out below the capsule.
- **Record**: 232pt vinyl radial gradient, five 1pt groove rings at white 5.5%, a 13% arc sheen, 128pt circular label art, 14pt canvas spindle.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt (24pt for Now Playing text blocks); card padding 20pt; card gap 14pt; section gap 22–26pt.
- Cover: hero illustration occupies the top 430pt, headline 14pt below, CTA inset 76pt per side so it reads as a compact pill, page dots 22pt under it.
- Home: wordmark row → search (16pt) → segments (22pt) → carousel of 136pt covers with 14pt gutters → list. Bottom inset ≥ 170pt for mini player + tab capsule.
- Now Playing is a single non-scrolling column: top bar, 308pt disc stage, title, scrubber, transport, then an "Up next" card pinned above the home indicator.
- Vertical rhythm on multiples of 2; heroes are always horizontally centred under the beam.

## 6. Data, Media & Interactive States

- **Week bars**: 22pt-wide capsules, max height 104pt. Inactive = Magenta at 30% (so they stay legible inside the beam); today = magenta gradient with glow and its value in 11pt/800 Magenta Hi above. No axes, no gridlines — day initials only.
- **Genre rings**: three concentric 10pt rings (118 / 88 / 58pt) on Raised tracks, round caps, starting at 12 o'clock; series order Magenta → Magenta Hi → Magenta Pale, legend dots match.
- **Rank bars**: 4pt capsules under each artist; #1 is solid magenta, the rest 45%.
- **Storage / count tiles**: 28pt figure + unit, 5pt gradient meter, one tertiary note line.
- **Delta chip**: 26pt Plum capsule, up-right arrow + value in Magenta Hi. No red/green anywhere.
- **Scrubber**: 8pt track (Plum) with gradient fill; 22pt knob with waveform glyph and glow; elapsed left, remaining (with −) right.
- **Artwork**: generated in Canvas from six motifs (rings, striped sun, diagonal bars, dot grid, waves, crescent) over two-stop gradients; corner radius 18pt for albums, 12pt for rows, full circle on discs.
- **Toggled on** (shuffle, heart): Magenta Hi glyph, heart sits in a Plum well. **Off**: Tertiary glyph. **Pressed**: scale 0.97, glow radius halves.
- **Empty library**: beam + floor pad with a dimmed folder tile and "Nothing on this iPhone yet" in 17pt/800.

## 7. Do's & Don'ts

**Do**
- Treat magenta as light: let it fade, glow and fall off into the canvas.
- Keep arcs broken — at least one gap per ring, different rotation per diameter.
- Put exactly one beam and one glowing CTA or play button on a screen.
- Use tonal steps (canvas → surface → raised) instead of outlines.
- Let album art carry the only non-magenta colour.

**Don't**
- Don't introduce a second accent hue for states, charts or tags.
- Don't draw complete rings around a disc, or square-cornered containers.
- Don't use pure black `#000000` backgrounds or pure grey surfaces; everything leans aubergine.
- Don't add row separators, grouped `List` styling or large navigation bars.
- Don't set headlines below weight 700 or let uppercase spread beyond CTAs, eyebrows and tags.
- Don't glow neutral surfaces — only magenta objects emit light.
