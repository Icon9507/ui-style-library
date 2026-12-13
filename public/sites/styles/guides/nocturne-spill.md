---
version: alpha
name: Nocturne Spill
description: "A cinematic, dark-only iOS video style: a near-black violet canvas that is lit by whatever picture is on screen. The current frame is enlarged, blurred and allowed to bleed down the page, so every screen takes its hue from its own content. Titles shout in compressed heavy caps, data whispers in small monospaced caps, and one acid lime is reserved for progress and the single primary action."
colors:
  primary: "#CDFF4A"
  accent: "#F0417F"
  dark:
    canvas: "#05040A"
    panel: "#FFFFFF12"
    hairline: "#FFFFFF21"
    hairline-strong: "#FFFFFF29"
    track: "#FFFFFF29"
    scrim: "#00000080"
    ink: "#FFFFFF"
    text: "#FFFFFFE0"
    secondary: "#FFFFFFA6"
    dim: "#9A96B2"
    lime: "#CDFF4A"
    on-lime: "#000000"
    light-pink: "#F0417F"
    light-blue: "#2F6BFF"
    light-cyan: "#52E0FF"
    light-amber: "#E8A23A"
    light-orange: "#E58A5A"
    light-teal: "#2FD6C3"
    light-violet: "#8A5BFF"
typography:
  hero-title: { fontFamily: SF Pro Compressed, fontSize: 47px, fontWeight: 800, lineHeight: 0.96, letterSpacing: 0px }
  figure: { fontFamily: SF Pro Compressed, fontSize: 108px, fontWeight: 900, lineHeight: 0.9, letterSpacing: 0px }
  detail-title: { fontFamily: SF Pro Compressed, fontSize: 40px, fontWeight: 800, lineHeight: 0.98 }
  card-title: { fontFamily: SF Pro Compressed, fontSize: 27px, fontWeight: 800, lineHeight: 1.0 }
  section: { fontFamily: SF Pro Compressed, fontSize: 24px, fontWeight: 800, lineHeight: 1.0 }
  wordmark: { fontFamily: SF Pro Compressed, fontSize: 28px, fontWeight: 900, lineHeight: 1.0 }
  button: { fontFamily: SF Pro Compressed, fontSize: 18px, fontWeight: 800, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 14.5px, fontWeight: 600, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Mono, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 0px }
  index: { fontFamily: SF Mono, fontSize: 12px, fontWeight: 700, lineHeight: 1.0 }
  tag: { fontFamily: SF Mono, fontSize: 9.5px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  tag: 5px
  thumb: 12px
  row: 14px
  tile: 18px
  panel: 22px
  frame: 26px
  pill: 9999px
spacing:
  margin: 18px
  frame-margin: 14px
  row-gap: 14px
  section-gap: 26px
  chapter-gap: 4px
  button-height: 50px
  tab-height: 62px
  tab-side-inset: 44px
  bottom-inset: 120px
---

# Design System: Nocturne Spill (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Nocturne Spill is a cinema with the house lights off. The canvas is a violet-tinged black (`#05040A`) and it owns no colour of its own. Colour arrives only from the picture: the frame that matters most on a screen is drawn a second time behind everything, scaled 1.3×, blurred 70pt and masked to fade out about 520pt down. That is **the spill** — the signature move. Neon alley footage floods the top of the cover magenta; a basement gig turns the feed electric blue; an alpine dawn makes the player teal over ember. Nobody picks a theme; the content does.

Three voices sit on that light: **compressed heavy caps** (SF Pro compressed, 800–900) for titles, heads, figures and the primary button; **small monospaced caps** (SF Mono 10.5pt) for every fact; plain SF Pro for list titles and viewer prose.

**Lime (`#CDFF4A`) is rationed.** It marks progress (chapter segments, resume bars, kept goals, the current timecode) and fills exactly one primary action per screen. Selection, chips and navigation are white; everything else is frosted white at 7%.

## 2. Color Palette & Roles

### Ground
- **Canvas** `#05040A`: the only background. Never grey, never pure `#000`.
- **Panel** white 7%: glass circles, action pills, note and goal panels.
- **Hairline** white 13% (16% on media frames, 22% on the follow pill), always 1pt.
- **Scrim** black 50%: badges sitting on a picture; black 70% for duration tags.

### Text
- **Ink** `#FFFFFF`: titles, figures, active labels.
- **Secondary** white 60–75%: supporting mono lines on the spill.
- **Dim** `#9A96B2`: indices, metadata, inactive day labels. A lavender grey, so it belongs to the violet black.

### Lime discipline
- **Lime** `#CDFF4A` with black `#000000` content on top.
- Allowed: chapter and resume progress, elapsed timecode, goal segments and their count, the now-playing waveform glyph, the single primary action (Resume on cover, Skip-to-next on detail).
- Never: tab selection, chips, section heads, borders, charts of content.

### Light sources (content colour only)
Pink `#F0417F`, Blue `#2F6BFF`, Cyan `#52E0FF`, Amber `#E8A23A`, Orange `#E58A5A`, Teal `#2FD6C3`, Violet `#8A5BFF`. Each belongs to a picture or genre and appears only as that picture's glow, avatar gradient, stat bar or spectrum segment. They are never used for controls.

Contrast: Ink on Canvas 20.3:1; Dim on Canvas 7.2:1; black on Lime 17.6:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Case | Use |
|---|---|---|---|---|---|
| Figure | SF Pro Compressed | 108pt | 900 | caps | Weekly total; units at 46pt, white 60% |
| Hero Title | SF Pro Compressed | 47pt | 800 | caps | Cover title, 2 lines, line spacing −4 |
| Detail Title | SF Pro Compressed | 40pt | 800 | caps | Now-playing title, 2 lines |
| Card Title | SF Pro Compressed | 27pt | 800 | caps | Feed cards, 2 lines max |
| Section / Wordmark | SF Pro Compressed | 24 / 28pt | 800 / 900 | caps | Section heads, screen titles |
| Row Title | SF Pro | 14.5–15pt | 600 | sentence | Queue rows, chapters, channels |
| Body | SF Pro | 14pt | 400 | sentence | Viewer notes only |
| Meta | SF Mono | 10.5–11pt | 600 | caps | Channel, views, dates, counts |
| Tag | SF Mono | 9.5–10pt | 700 | caps | Duration, LIVE, 4K · HDR, chips |

Principles: compressed shouts, mono whispers. Every section head pairs a 24pt compressed word with a dim mono fact on one baseline. Separator is ` · `; counts are zero-padded (`06 QUEUED`).

## 4. Component & Surface Craft

- **Media frame**: 26pt radius, picture, top/bottom black scrim gradient (35% → 0 → 45%), 1pt white-16% stroke, glow shadow in the picture's key hue. Height 196–212pt at 14pt side margin, so it is 8pt wider than the text column.
- **Badges on picture**: black-50% capsules, mono 10pt bold, 12pt from the frame edge. `CONTINUE` carries a lime waveform glyph; `LIVE` carries a white dot, never red.
- **Chapter bar**: capsule segments proportional to chapter length, 4pt gaps; watched = lime, current = lime to the playhead and 8pt tall, rest = white 16% at 5pt. Mono line beneath: lime elapsed, white-75% chapter label, dim total.
- **Primary button**: lime capsule, 50pt tall, black glyph + compressed label, fills the row. Beside it, 50pt glass circles (panel + hairline).
- **Quick-cut tile**: 112×158 at 18pt radius; a black scrim (0 at 38% → 80% at 72% → 90%) sits under the 2-line title so it stays legible over bright art; titles are written to fit two lines untruncated.
- **Queue row**: mono index (20pt column) · 108×62 thumb at 12pt radius with duration tag · row title + mono meta · vertical ellipsis in Dim.
- **Chapter list row**: 42pt tall; current row gets a white-9% 14pt-radius plate, lime timecode, waveform glyph and `5:14 LEFT`; watched rows drop to 50% with a small check.
- **Tab capsule**: ultra-thin material, 62pt tall, white-14% stroke, five glyphs; selected = white 54×42 lozenge with a black glyph.

## 5. Layout, Spacing & Rhythm

- Text margin 18pt; media frames 14pt; chapter rows hang 10pt outside the text edge so their plate aligns with the frames.
- Section gap 26–28pt; row gap 14pt; head-to-content 12–14pt.
- Bottom content inset ≥ 120pt, plus the 130pt canvas fade under the floating capsule; the fade reaches 92% canvas by its midpoint and continues solid through the home-indicator zone, so no row re-emerges below the capsule.
- One spill per screen. Secondary pictures get only their own local glow shadow.

## 6. Data, Media & Interactive States

- **Night bars**: seven 10pt-radius columns in a 176pt plot (tall enough that no value label touches the average rule), each filled top-down from that night's light-source colour to 28% and glowing in it (`55% / r16`). Mono value above, mono day below; the peak value and today's label are white, the rest muted. A 1pt white-22% average rule carries a dim `AVG` label at its right end.
- **Goal strip**: seven 6pt capsules; kept nights lime, missed nights white 16%; count in lime mono.
- **Light spectrum**: one 12pt segmented strip, widths by share, each segment glowing; legend is a compressed 30pt percentage over a dot + mono label.
- **Pressed**: scale 0.97 and panel rises to white 12%. **Disabled**: 35% opacity.

## 7. Do's & Don'ts

**Do**
- Derive the spill from the picture in focus and let it change from screen to screen.
- Pair every compressed title with a mono fact line.
- Keep lime to progress plus one primary action per screen.
- Give each media frame a glow in its own key hue.

**Don't**
- Don't tint the canvas with a fixed brand gradient; without a picture it stays black.
- Don't use lime for tabs, chips, headings, outlines or content charts.
- Don't set titles in regular-width, serif or rounded faces, or in sentence case.
- Don't use opaque grey cards, system `List`/`Form` styles or large navigation bars.
