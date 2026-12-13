---
version: alpha
name: Slate Marquee
description: "A dense, catalog-first social reading style: cool slate-charcoal canvas, a near-black chrome band with a centered bold wordmark over a four-segment pill bar, crisp 3-column cover walls, hairline-separated review rows — and emerald green reserved for ratings only."
colors:
  primary: "#00E054"
  light:
    chrome: "#F6F8FA"
    canvas: "#FFFFFF"
    surface: "#EEF1F4"
    pill: "#C9D3DD"
    hairline: "#DDE3E9"
    tab-bar: "#E4E9EE"
    ink: "#14181C"
    text: "#2C3440"
    secondary: "#556677"
    tertiary: "#8899AA"
    rating: "#00B545"
    selected-glyph: "#1A9BD6"
    badge: "#FF8000"
  dark:
    chrome: "#0B0E11"
    canvas: "#14181C"
    surface: "#1C2228"
    pill: "#445566"
    hairline: "#2C3440"
    tab-bar: "#3A4654"
    ink: "#FFFFFF"
    text: "#D8E0E8"
    secondary: "#99AABB"
    tertiary: "#678899"
    rating: "#00E054"
    selected-glyph: "#40BCF4"
    badge: "#FF8000"
typography:
  wordmark: { fontFamily: SF Pro, fontSize: 26px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.6px }
  reading-title: { fontFamily: SF Pro, fontSize: 28px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.4px }
  stat-figure: { fontFamily: SF Pro, fontSize: 24px, fontWeight: 700, lineHeight: 1.0 }
  section-head: { fontFamily: SF Pro, fontSize: 21px, fontWeight: 700, lineHeight: 1.2 }
  shelf-title: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 700, lineHeight: 1.2 }
  item-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.25 }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.45 }
  segment: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 600, lineHeight: 1.0 }
  handle: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 600, lineHeight: 1.2 }
  year: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 400, lineHeight: 1.2 }
  eyebrow: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 1.6px }
  meta: { fontFamily: SF Pro, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.2 }
rounded:
  cover: 4px
  cover-thumb: 3px
  meta-pill: 6px
  segment-pill: 7px
  segment-track: 10px
  full: 9999px
spacing:
  margin: 20px
  grid-inset: 14px
  grid-gap: 10px
  row-pad: 16px
  section-pad: 18px
  segment-height: 36px
---

# Design System: Slate Marquee (iOS)

All dimensions are iOS points (1px = 1pt) on a 402pt-wide iPhone. Example content (an indie-press reading club, "Pressroom") is illustrative; carry the treatment to any catalog-plus-community product.

## 1. Visual Theme & Atmosphere

Slate Marquee is a lit marquee over a dark room. The room is a cool slate-charcoal canvas (`#14181C`), slightly blue, never pure black. Above it hangs a thinner, darker **chrome band** (`#0B0E11`) that runs behind the status bar and holds two things only: a centred bold wordmark and a **four-segment pill bar** (Editions / Notes / Shelves / Journal). A 1pt hairline (`#2C3440`) closes the band. That's the whole header on every index screen. There's no large title, no search field, and no colour fill.

The content is the colour. Covers are dense, rectangular and nearly square-cornered (4pt). They sit three across with 10pt gutters, or edge to edge in horizontal strips. The UI around them stays grey-blue: steel secondary text (`#99AABB`), muted slate handles (`#678899`) and a slate pill (`#445566`) that marks the active segment.

There is **one signature colour: emerald `#00E054`**, and it means "rating", nothing else. It's used on star pips under a title, the star at either end of a histogram and the one current bar in a personal chart. A small orange dot (`#FF8000`) marks unread activity on the segment bar and a heart on a liked review. A sky-blue filled glyph marks the selected tab. Nothing else gets colour.

**Key Characteristics:**
- Near-black chrome band with a centred 26pt heavy wordmark and a 4-segment pill bar; the active segment is a filled `#445566` capsule inset 3pt into a `#1C2228` track, with 1pt dividers between inactive segments
- Cool slate canvas `#14181C`; hairlines `#2C3440`; nothing floats, no shadows except under the hero cover on detail
- 3-column cover wall, 2:3 aspect, 4pt corners, 0.75pt white-12% rim
- Review rows: bold title + regular steel year inline, handle + 26pt round avatar on the right, emerald star pips, a cover thumbnail beside a 3–4 line critique; hairline between rows
- Shelf strips: covers butted edge to edge with no gaps inside one rounded rim, then a curator description in steel
- Detail: a blurred cover-art backdrop that fades into the canvas, title block on the left, floating cover card on the right, a slate meta pill, and a slate histogram flanked by emerald stars with a light-weight average
- Bottom bar: flat `#3A4654` slab with three glyphs; the selected one is filled sky blue

## 2. Color Palette & Roles

| Role | Dark | Light | Use |
|---|---|---|---|
| Chrome | `#0B0E11` | `#F6F8FA` | Header band behind status bar, wordmark, segment bar |
| Canvas | `#14181C` | `#FFFFFF` | Every scrolling surface |
| Surface | `#1C2228` | `#EEF1F4` | Segment track |
| Pill | `#445566` | `#C9D3DD` | Active segment, meta pill, histogram bars, avatar fallback |
| Hairline | `#2C3440` | `#DDE3E9` | Row and section separators, segment dividers |
| Tab bar | `#3A4654` | `#E4E9EE` | Bottom bar slab |
| Ink | `#FFFFFF` | `#14181C` | Wordmark, section heads, stat figures, reading title |
| Text | `#D8E0E8` | `#2C3440` | Item titles, author names, shelf titles |
| Secondary (steel) | `#99AABB` | `#556677` | Body prose, inactive segments, years, handles |
| Tertiary | `#678899` | `#8899AA` | Counts, captions, curator names |
| **Rating emerald** | `#00E054` | `#00B545` | Stars and the one current chart bar, nothing else |
| Selected glyph | `#40BCF4` | `#1A9BD6` | Selected bottom-bar glyph only |
| Badge | `#FF8000` | `#FF8000` | Activity dot, liked heart |

Cover art is content: flat, editorial and geometric (squares, concentric rings, ruled lines, sun discs, grids), with confident print colours like paper cream, harbor teal, signal orange and oxblood. Use no photographs and no gradients inside covers.

## 3. Typography Rules

One family, SF Pro. Bold carries titles; regular steel carries prose.

| Role | Size | Weight | Colour | Notes |
|---|---|---|---|---|
| Wordmark | 26 | 800 | Ink | Centred, −0.6 tracking |
| Reading title | 28 | 700 | Ink | Detail page, max 2 lines |
| Stat figure | 24 | 700 | Ink | Tabular digits; 12pt label below in Tertiary |
| Section head | 21 | 700 | Ink | "Popular this week" |
| Shelf title | 18 | 700 | Text | One line |
| Item title | 17 | 700 | Text | Year follows inline at 14/400 Secondary |
| Body | 15.5 | 400 | Secondary | +4pt leading, 3–4 line clamp |
| Segment | 15 | 600 | Ink active / Secondary rest | |
| Handle | 14 | 600 | Secondary | Right-aligned before avatar |
| Eyebrow | 12.5 | 600 | Secondary | ALL CAPS, +1.6 tracking. **Only** on detail ("2025 · ESSAYS BY", "RATINGS", "EXCERPT") |
| Meta | 12.5 | 500 | Tertiary | Counts ("3,417 members") |

Use sentence case everywhere except the detail-page eyebrows.

## 4. Component Stylings

**Segment pill bar**: a 36pt track, `Surface` fill, 10pt radius and 12pt screen inset. The active capsule is `Pill` with a 7pt radius, inset 3pt. Inactive segments are separated by 1pt × 16pt `Hairline` dividers, which are hidden next to the active capsule. An optional 9pt orange activity dot sits on the top-right corner.

**Cover**: aspect 2:3, 4pt continuous radius (3pt for thumbnails), with a 0.75pt `white @ 12%` inner rim. Grid: 3 columns, 14pt inset, 10pt gutters.

**Review row**: 16pt vertical padding and a 20pt margin. Line 1 is the title with the year inline, then the handle and a 26pt avatar on the right. Line 2 is 12pt emerald stars (½ glyph for half), with an optional orange heart. Line 3 is a 62×93 thumbnail with 14pt spacing, then the critique. A 1pt hairline is inset 20pt from the leading edge.

**Shelf strip**: 6 covers at 60×90, butted together inside one 3pt-radius rim, full content width. A title row with the curator and avatar sits above, and a 15pt steel description below.

**Rating histogram**: 10 slate bars with 2pt gaps, height ∝ share and a 2pt minimum stub. A single emerald star sits at the left, and a 26pt *light* average over five 10pt emerald stars sits at the right. Use an "RATINGS" eyebrow and a members count.

**Meta pill**: 28pt tall, 6pt radius, `Pill` fill, a small filled glyph plus a caps label in Text.

**Glass controls**: on the detail backdrop, the back and more buttons are 40pt circles with `.glassEffect`.

**Bottom bar**: a flat slab with three 22pt glyphs (profile, library, search). The selected glyph is filled `Selected glyph`; the others are Secondary.

## 5. Layout Principles

- 20pt content margin; 14pt for the cover grid.
- Screens are information-dense: three covers per row, four reviews per viewport.
- Sections are separated by full-width hairlines, never by cards or background changes.
- The detail backdrop is ~380pt tall and fades to the canvas. The title block overlaps its bottom 110pt.

## 6. Depth & Elevation

The design is flat. The only shadow is under the floating detail cover (black 50%, r14, y8). Separation comes from the chrome band, the hairlines and the cover rims.

## 7. Do's and Don'ts

- **Do** keep emerald for ratings only. **Don't** use it on buttons, links or tabs.
- **Do** let cover art carry the colour. **Don't** tint headers or rows.
- **Don't** add large titles, cards, gradients on chrome or purple.
- **Don't** use caps eyebrows outside the detail page.

## 8. Responsive Behavior

On 375pt phones, keep 3 grid columns and shrink the gutters to 8pt. Shelf strips show 5 covers. The detail cover card drops to 104×156.

## 9. Agent Prompt Guide

"Cool slate #14181C canvas, near-black chrome band with a centred heavy wordmark and a 4-segment pill bar (active #445566 capsule), dense 3-column 2:3 cover grid with 4pt corners, hairline-separated rows, steel #99AABB prose, emerald #00E054 used only for star ratings and the histogram's flanking stars, flat #3A4654 bottom bar with a sky-blue selected glyph."
