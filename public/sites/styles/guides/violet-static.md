---
version: alpha
name: Violet Static
description: "A night-first iOS audio style: near-black charcoal canvas, one large rounded charcoal card holding a plain list, and a library of small generative sound tiles — chevrons, scattered dashes, a sunset, a fan — that carry all the colour. A single electric violet marks what is selected, playing or actionable. A floating mini player sits above a quiet five-item tab bar."
colors:
  primary: "#8F6CFF"
  accent: "#5FE0A8"
  dark:
    canvas: "#0F1013"
    surface: "#1B1C20"
    raised: "#25262B"
    well: "#2E2F35"
    hairline: "#FFFFFF14"
    text: "#F5F5F7"
    secondary: "#9D9EA6"
    tertiary: "#63646C"
    violet: "#8F6CFF"
    violet-soft: "#B9A5FF"
    violet-deep: "#4B36A8"
    mint: "#5FE0A8"
    amber: "#F5A04C"
typography:
  display: { fontFamily: SF Pro, fontSize: 46px, fontWeight: 700, lineHeight: 1.02, letterSpacing: -1.4px }
  figure: { fontFamily: SF Pro, fontSize: 52px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.5px }
  title: { fontFamily: SF Pro, fontSize: 32px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  track: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.5px }
  section: { fontFamily: SF Pro, fontSize: 21px, fontWeight: 700, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 500, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 16.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 400, lineHeight: 1.3 }
  time: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  tile: 22%
  tile-hero: 44px
  search: 12px
  mini-player: 16px
  stat-tile: 22px
  panel: 24px
  card: 28px
  bar: 8px
  pill: 9999px
spacing:
  margin: 14px
  margin-wide: 20px
  card-padding: 18px
  row-height: 62px
  tile: 48px
  tile-gap: 14px
  card-gap: 12px
  section-gap: 26px
  cta-height: 56px
  mini-player-height: 58px
---

# Design System: Violet Static (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Violet Static is a sound library you open with the lights already off. The canvas is a cool near-black (`#0F1013`) that never glares, and almost everything on it is neutral: one big charcoal card (`#1B1C20`, 28pt radius) holding a plain list, white SF Pro text, grey metadata.

The first signature is **the sound tile**. Every sound has a 48pt rounded-square thumbnail drawn in code, and the tiles alternate between two families: *graphic* tiles on pure black (a 3×3 grid of orange chevrons for brown noise, scattered white dashes for white noise, a pink dot matrix for pink noise) and *scenic* tiles built from gradients (a sunset over water, a wing at dusk, a grey fan, a blue-magenta tone horizon). In a column they read like a shelf of tiny record sleeves; as a 3×3 mosaic on the cover they are the brand.

The second is **electric violet** (`#8F6CFF`). It is the only interface colour: selected tab, playing row, primary pill, played portion of the spectrum, the highlighted bar. If something is violet, it is live or tappable. A mint-to-violet gradient appears exactly once, on the Sleep Pass offer tile.

**Key Characteristics:**
- Cool charcoal canvas `#0F1013`; one large surface card `#1B1C20` with 28pt continuous radius and a 0.5pt white-8% hairline
- Generative sound tiles, 48pt, radius = 22% of side, 0.5pt white-10% inner stroke; black-graphic and gradient-scenic tiles alternate
- Electric violet `#8F6CFF` as the single interactive/live colour; soft violet `#B9A5FF` for violet text on dark
- Floating mini player (`#25262B`, 16pt radius, deep shadow) above a flat five-item tab bar

## 2. Color Palette & Roles

### Surfaces
- **Canvas** `#0F1013` — the only background; cool, not pure black.
- **Surface** `#1B1C20` — list card, search field, stat tiles, segmented track.
- **Raised** `#25262B` — the mini player only; the one thing that floats.
- **Well** `#2E2F35` — inactive bars, slider tracks, selected segment.
- **Hairline** white 8% (0.5pt) — card borders and row separators.

### Text
- **Text** `#F5F5F7`: titles, row names, figures.
- **Secondary** `#9D9EA6`: row detail lines, units, timestamps, placeholder text.
- **Tertiary** `#63646C`: unselected tabs, axis labels, overflow glyphs, footnotes.

### Accent discipline
- **Violet** `#8F6CFF`: primary pill fill, play button, selected tab, equaliser glyph, progress, lead data bar, "See all" links.
- **Violet Soft** `#B9A5FF`: violet-coloured *text* and small icons (playing row title, timer note) for contrast on dark.
- **Mint** `#5FE0A8`: positive delta chip (mint text on mint 14%), and the lower stop of the Sleep Pass gradient. Nothing else.
- Tile artwork may use any colour; interface chrome may not.

Contrast: Text on Canvas 17.6:1; Secondary on Surface 6.4:1; Violet Soft on Surface 8.1:1. Violet `#8F6CFF` carries white labels at 17pt semibold or larger only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Display | SF Pro | 46pt | 700 | −1.4 | Cover headline, two lines |
| Figure | SF Pro | 52pt | 700 | −1.5 | Hero stat; unit at 22pt/600 secondary |
| Title | SF Pro | 32pt | 700 | −0.6 | Screen title (Sounds, Insights) |
| Track | SF Pro | 28pt | 700 | −0.5 | Sound name on the player |
| Section | SF Pro | 21pt | 700 | 0 | Card and group headings |
| Row Title | SF Pro | 18pt | 500 | 0 | Sound names in lists |
| Button | SF Pro | 17pt | 600 | 0 | Pill labels |
| Meta | SF Pro | 13pt | 400 | 0 | Row detail, captions |
| Tab | SF Pro | 10.5pt | 500 | 0 | Tab labels |

Principles: one family, two weights doing the work (700 for anything that names a place, 500 for anything that names a sound). Sentence or title case only. Detail lines use a middle dot as separator: `Deep · 20–200 Hz`. All running numbers use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **List card**: Surface fill, 28pt radius, 18pt padding. Section head 21pt bold with an optional violet "See all" right-aligned; rows follow with 6pt gap.
- **Sound row**: 48pt tile · 14pt gap · name (18/500) over detail (13 secondary) · trailing ellipsis in tertiary. Playing state: name turns Violet Soft and the ellipsis becomes a four-bar violet equaliser glyph (3pt bars, heights 9/16/11/6).
- **Sound tile**: `Canvas` drawing clipped to a continuous rounded square. Sizes 34 / 40 / 44 / 48 / mosaic (~113) / hero 252; radius scales at 22% except hero (44pt) and mini-player (10pt).
- **Primary pill**: Violet capsule, 56pt tall, white 17/600 label with a leading `play.fill`. One per screen.
- **Mini player**: Raised fill, 58pt, 16pt radius, 10pt side inset, shadow `black 50% / r18 / y8`; 40pt tile, name + timer line, AirPlay and pause glyphs in white.
- **Tab bar**: flat on canvas, five SF Symbols at 21pt with 10.5pt labels; selected is violet and semibold, the rest tertiary. Content fades out through a 36pt canvas gradient above the mini player; behind the mini player and tab bar the canvas is solid, so nothing shows through.
- **Play button**: 72pt violet circle, white 28pt glyph, violet 45% glow `r20 / y8`.

## 5. Layout, Spacing & Rhythm

- List screens use a tight 14pt outer margin so the big card feels nearly full-bleed; headings outside a card indent a further 6pt to align with card content. Cover and player use 20pt.
- Row height 62pt; card gap 12pt; section gap 26–28pt.
- Cover: 3×3 tile mosaic with 12pt gutters, masked to fade out over its last third; the display headline overlaps the fade by 56pt.

## 6. Data, Media & Interactive States

- **Week bars**: 26pt wide, 8pt radius, Well fill. The best night is a Violet Soft → Violet vertical gradient with its value above in 11.5pt bold Violet Soft and a bold day letter. A dashed tertiary goal line with an `8 h` label crosses the chart on a 0–10 h scale; bar heights are true to value, so nights over 8 h rise above the line and the value label sits clear of it.
- **Most-played rows**: 44pt tile, name and hours on one line, a 5pt capsule bar beneath scaled to the leader; leader is full violet, others violet 45%.
- **Spectrum**: 56 capsule bars whose envelope follows the noise colour (brown tilts steeply downward); played portion violet, remainder white 16%. It doubles as the timer scrubber, with elapsed, fade-out time and remaining beneath.
- **Ambient glow**: on the player only, a radial wash of the artwork's dominant hue at 22% falling to clear by 420pt.

## 7. Do's & Don'ts

**Do**
- Let tiles carry the colour; keep every surface neutral charcoal.
- Alternate black-graphic and gradient-scenic tiles in any list of three or more.
- Reserve violet for what is selected, playing or the single primary action.
- Start hairlines at the text edge and drop the last one in a card.

**Don't**
- Don't use pure `#000000` as a background, or tint cards with violet.
- Don't add a second accent to chrome; mint and amber are data-only and appear once each.
- Don't use photographs or remote images for tiles — they are drawn, so they stay crisp at 34pt and 252pt.
