---
version: alpha
name: Encore Haze
description: "A dark, stage-lit iOS style for an AI song maker: a near-black canvas with one violet spotlight falling from the top edge, faint light beams and star specks, graphite cards whose titles are set in lilac, and a single violet-to-pink gradient slab that always means 'make or send a song'. A small lime badge is the only cold accent, reserved for wins."
colors:
  primary: "#A95CFF"
  accent: "#B8F23E"
  dark:
    canvas: "#060509"
    surface: "#17161C"
    well: "#222128"
    chip: "#26252C"
    hairline: "#FFFFFF12"
    ink: "#FFFFFF"
    secondary: "#A9A6B4"
    tertiary: "#6D6A78"
    lilac: "#C8A9FF"
    violet: "#6A2CFF"
    orchid: "#A95CFF"
    pink: "#F792E8"
    stage: "#4A22B8"
    lime: "#B8F23E"
    lime-ink: "#1C2A00"
typography:
  display: { fontFamily: SF Pro, fontSize: 34px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro, fontSize: 50px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.4px }
  hero: { fontFamily: SF Pro, fontSize: 27px, fontWeight: 600, lineHeight: 1.18, letterSpacing: -0.4px }
  heading: { fontFamily: SF Pro, fontSize: 25px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.3px }
  card-title: { fontFamily: SF Pro, fontSize: 20px, fontWeight: 700, lineHeight: 1.2 }
  cta: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 600, lineHeight: 1.0 }
  lyric: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 400, lineHeight: 1.35 }
  row-title: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.4 }
  chip: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 600, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  badge: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 700, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  icon-button: 11px
  art-small: 12px
  inner-well: 14px
  cta: 18px
  card: 22px
  hero-card: 26px
  art-large: 30px
  tab-bar-top: 24px
  chip: 9999px
  fab: 9999px
spacing:
  margin: 20px
  card-padding: 16px
  card-gap: 14px
  row-gap: 12px
  section-gap: 30px
  cta-height: 62px
  chip-height: 34px
  fab-size: 60px
  tab-height: 64px
---

# Design System: Encore Haze (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The system is dark-only.

## 1. Visual Theme & Atmosphere

Encore Haze looks like the moment before a show starts. The room is almost black (`#060509`), and a single violet spotlight (`#4A22B8` fading through `#6A2CFF` to nothing) hangs from the top edge of every screen. Inside that glow sit six very faint white beams fanning down from one point above the status bar, and a scatter of star specks that thin out as they fall.

Two materials carry everything else. **Graphite cards** (`#17161C`, 22pt continuous radius, a 0.5pt white-7% hairline) hold lists, forms and lyrics, and their titles are always **lilac** (`#C8A9FF`), never white. The **gradient slab** (violet `#6A2CFF` → orchid `#A95CFF` → pink `#F792E8`, left to right) is the one loud object: it is the primary button, the raised centre tab button, the play button and the played part of a waveform. If something is filled with that gradient, tapping it makes, plays or sends a song.

Type is plain SF Pro, heavy and confident: white bold headings, grey supporting lines, no serif and no all-caps except tiny lyric section labels.

**Key Characteristics:**
- Near-black canvas `#060509` with a top-anchored violet radial glow, 6 faint beams and ~46 star specks
- Graphite cards `#17161C`, 22pt radius, 0.5pt hairline, lilac `#C8A9FF` bold 20pt titles
- One gradient slab per screen: violet → orchid → pink, 18pt radius, 62pt tall, top-lit 1pt inner stroke, orchid glow shadow
- Raised 60pt gradient circle in the centre of a graphite tab bar with 24pt top corners
- Lime `#B8F23E` capsule badge with dark-olive text, used for one "win" per screen
- Generative cover art: two-hue gradient, blurred orbs, groove rings, one white dot

## 2. Color Palette & Roles

### Stage
- **Canvas** `#060509`: the only background. Never grey, never tinted below the glow.
- **Stage** `#4A22B8`: centre of the top radial glow, 95% at the top edge, clear by 520–600pt.

### Surfaces
- **Surface** `#17161C`: cards, tab bar.
- **Well** `#222128`: inner text wells, ring track, empty bars, secondary button.
- **Chip** `#26252C`: filter chips. Icon buttons use white 10% so they pick up the glow behind them.
- **Hairline** white 7%, 0.5pt, on every card edge and row divider.

### Ink
- **Ink** `#FFFFFF`: headings, row titles, the active lyric line.
- **Secondary** `#A9A6B4`: subtitles, prompt text, inactive lyrics.
- **Tertiary** `#6D6A78`: ranks, play counts, axis labels, unselected tabs.
- **Lilac** `#C8A9FF`: card titles, rank #1, selected chip fill.

### Accents
- **Gradient** `#6A2CFF → #A95CFF → #F792E8`: action and playback only. Vertical version (pink on top) for circles.
- **Pink** `#F792E8`: liked heart, tag glyphs, the live point on a chart.
- **Lime** `#B8F23E` on `#1C2A00`: one badge per screen (`#1 this week`, `+32%`) and the now-playing mini bars.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 34pt | 700 | −0.6 | Screen titles (Trending, Your Studio) |
| Figure | SF Pro | 50pt | 700 | −1.4 | The one hero number, monospaced digits |
| Hero | SF Pro | 27pt | 600 | −0.4 | Centred two-line cover headline |
| Heading | SF Pro | 25pt | 700 | −0.3 | Section heads on canvas, song title |
| Card Title | SF Pro | 20pt | 700 | 0 | Lilac title inside a graphite card |
| CTA | SF Pro | 19pt | 600 | 0 | Gradient slab label with a glyph |
| Lyric | SF Pro | 17pt | 400 / 600 | 0 | Lyrics; the sung line is 600 white |
| Row Title | SF Pro | 16pt | 600 | 0 | Song rows |
| Badge | SF Pro | 12pt | 700 | 0 | Lime badge, lyric labels (+0.6) |

Principles: titles are Title Case and bold; body is sentence case. Centre text only in the cover hero and the player head. All counts and times use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Gradient slab**: 62pt tall (58pt beside a secondary button), 18pt continuous radius, horizontal gradient, 1pt stroke from white 45% (top) to white 5% (bottom), shadow `orchid 45% / r22 / y10`. Label is white 19pt 600 with a leading glyph (`sparkles`, `paperplane.fill`).
- **Graphite card**: 16pt padding, 22pt radius, hairline. Title row is lilac left and tertiary meta right; a 14pt gap leads into the content. Inner wells are `#222128` with a 14pt radius.
- **Song row**: rank (17pt bold, 20pt column) · 52pt art (12pt radius) · title + style · trailing play glyph or lime mini bars over a play count. Dividers start at the text edge.
- **Featured card**: 212pt tall art, 24pt radius, black scrim on the lower half, lime badge top-left, play-count capsule top-right, white 50pt play circle bottom-right, coloured shadow in the art's first hue.
- **Tab bar**: graphite with 24pt top corners, four items, a 92pt gap in the middle. The 60pt gradient circle rises 20pt above the bar and wears a 5pt canvas-colour ring so it looks cut out.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; card padding 16pt; card gap 14pt; row gap 12pt; section gap 30pt.
- The glow owns the top 360–600pt. Put the hero, title or artwork there, and let lists begin where it has faded.
- Keep ≥ 120pt of bottom inset under scrolling content so nothing hides behind the tab bar.
- The tab bar surface runs to the physical bottom edge (no content showing under the home indicator), and a canvas-colour scrim (transparent → canvas, ~70pt above the bar; on the feed it starts just above the mini player) fades scrolled content out so rows never collide with the raised button or mini player.
- Side-by-side stat tiles always share one height and top edge.
- One slab, one lime badge and one hero figure per screen.

## 6. Data, Media & Interactive States

- **Hero figure card**: 26pt radius, deep violet gradient (`#3B1FA0 → #231250 → #17161C`), top-lit stroke, violet glow shadow. A 3pt lilac→pink curve sits over a pink-to-clear area fill, with a white 11pt point ringed in pink on the latest value. Day labels are 11.5pt; today is white.
- **Ring**: 10pt stroke, Well track, angular violet→pink fill with round caps, bold count in the centre and `of 20` beneath.
- **Waveform**: 58 rounded bars, 52pt tall; played bars take the gradient, the rest white 20%. Times sit below in tertiary.
- **Playing**: three lime mini bars replace the play glyph. **Liked**: pink heart. **Selected tab**: white glyph and label; others tertiary.

## 7. Do's & Don'ts

**Do**
- Keep the spotlight at the top of every screen, even when it is dimmed for data-heavy views.
- Give graphite cards lilac titles so they read as one family.
- Reserve the gradient for making, playing and sending.

**Don't**
- Don't put two gradient slabs on one screen or use the gradient as a card background.
- Don't use lime for buttons or body text; it is a badge and a playing indicator.
- Don't use pure grey backgrounds, system `List` styles or large navigation bars.
- Don't add glow shadows to graphite cards; only gradient objects and artwork glow.
