---
version: alpha
name: Sage Wire
description: "A photo-led briefing style: every story opens on a full-width photo graded toward dusty olive that fades into a dark sage band carrying a bold grotesk headline with pale-chartreuse key words. Underneath, a white reading sheet sets bullet points in a transitional serif where named people, places and products are inked sage-olive instead of underlined, with small lavender dots as bullets. A near-black audio pill floats over every screen; a frosted sage 'questions' chip hovers above it on reading pages."
colors:
  primary: "#6E8A2A"
  highlight: "#D9E27A"
  band: "#3B4228"
  bullet: "#C7B5E6"
  pill: "#121310"
  frost: "#A9B18A"
  light:
    paper: "#FFFFFF"
    well: "#F4F5EF"
    hairline: "#E9EAE3"
    ink: "#222222"
    text: "#3A3B36"
    secondary: "#74766D"
    tertiary: "#A6A89E"
    chip-tint: "#EEF2E0"
    bar-read: "#C9D39A"
  dark:
    paper: "#141611"
    well: "#1F221A"
    hairline: "#2C3025"
    ink: "#EDEEE6"
    text: "#D3D5CB"
    secondary: "#9A9D90"
    tertiary: "#6C6F64"
    entity: "#B5C76A"
    chip-tint: "#2A3120"
    bar-read: "#5E6A35"
  photo-grade:
    haze: "#DADCC0"
    o1: "#BFC39C"
    o2: "#9AA173"
    o3: "#737B4C"
    o4: "#4F5734"
    o5: "#323822"
typography:
  story-hero: { fontFamily: SF Pro, fontSize: 26px, fontWeight: 700, lineHeight: 1.15, letterSpacing: 0px }
  page-title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  card-headline: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 1.15 }
  hero-figure: { fontFamily: SF Pro, fontSize: 54px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.6px }
  section-head: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.2 }
  group-head: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 700, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 600, lineHeight: 1.25 }
  bullet: { fontFamily: New York, fontSize: 16.5px, fontWeight: 400, lineHeight: 1.45 }
  bullet-entity: { fontFamily: New York, fontSize: 16.5px, fontWeight: 600, lineHeight: 1.45 }
  gist: { fontFamily: New York, fontSize: 16px, fontWeight: 400, lineHeight: 1.4 }
  pill-title: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 600, lineHeight: 1.25 }
  meta: { fontFamily: SF Pro, fontSize: 13px, fontWeight: 500, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.2, letterSpacing: 1.6px }
  tag: { fontFamily: SF Pro, fontSize: 10.5px, fontWeight: 700, lineHeight: 1.2, letterSpacing: 1.3px }
rounded:
  none: 0px
  bar: 4px
  thumb-small: 9px
  thumb: 14px
  card: 20px
  full: 9999px
spacing:
  page-margin: 18px
  card-inset: 12px
  card-padding: 14px
  photo-text-inset: 16px
  bullet-gap: 14px
  section-gap: 22px
  feed-gap: 22px
  pill-height: 62px
  pill-inset: 12px
---

# Design System: Sage Wire (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Everything here describes the *style*; the example product (a morning AI briefing called Gist) is only a carrier — move the treatment to any reading-heavy product: news digests, research summaries, meeting recaps, course notes.

## 1. Visual Theme & Atmosphere

Sage Wire reads like a well-edited morning paper that happens to be printed on photographs. Two materials do all the work. The first is the **graded photo**: a full-width image pulled toward dusty olive (haze `#DADCC0` at the top, `#737B4C` mid-tones, `#323822` in the shadows) that dissolves into a **dark sage band** (`#3B4228`). The headline sits in that band in a heavy grotesk: most words in off-white, the one or two words that name the subject in pale chartreuse (`#D9E27A`). A tiny, letter-spaced caps timestamp ("UPDATED 2H AGO") sits just above it. The photo is the only place the product gets loud, and even there it is muted.

The second material is the **white reading sheet**. It is pure white, with no tint and no texture, and the copy on it is set in a readable transitional serif (New York) at 16.5pt in near-black ink (`#222222`). This is where the style's best idea lives: **entities are coloured, not underlined**. Names of people, places, organisations and products are set semibold in sage-olive (`#6E8A2A`). Scanning a bullet list, the eye jumps from sage word to sage word and gets the gist before reading a sentence. Bullets are small **lavender dots** (`#C7B5E6`), the only cool colour in the system, quiet enough to vanish once you are reading.

Over everything floats the **audio pill**, a near-black (`#121310`) 62pt capsule with a tiny graded thumbnail, a two-line title (its key words again in chartreuse), and bare white pause and skip glyphs. It is the one object with a shadow, and it is always there, so the product reads as "this can also be listened to". On reading pages a **frosted sage chip** ("5 questions") hovers above the pill and invites follow-up.

The mood is calm, informed and adult. Nothing is purple, no surface has a gradient for decoration's sake, and nothing in the chrome is coloured except the sage ink of entities and the chartreuse of headline key words.

**Key Characteristics:**
- Full-width photos graded into dusty olive, fading into a dark sage band `#3B4228` that holds the headline
- Bold grotesk headlines in off-white with subject words in pale chartreuse `#D9E27A`
- Tiny caps timestamp (11.5pt, +1.6 tracking, 68% white) above every photo headline
- White reading sheet; body in New York serif 16.5pt `#222222`, line spacing +4.5pt
- Entities tinted sage-olive `#6E8A2A` semibold instead of underlined or linked
- 7pt lavender `#C7B5E6` dot bullets, 13pt gap to text
- Section heads: 17pt semibold grotesk with a sage `chevron.up.chevron.down` collapse glyph on the left, optional grey info glyph on the right
- Floating near-black audio pill (62pt, capsule) on every screen; frosted sage "questions" chip above it on reading pages
- Source stacks: 20pt overlapping initial marks + "5 sources · 3 min" in 13pt medium grey
- Plain bottom tab bar: white, 1pt hairline on top, ink-filled active glyph, pale-grey resting glyphs, no pill

## 2. Color Palette & Roles

### Accent family (same in light and dark unless noted)
- **Sage Ink** (`#6E8A2A`; dark `#B5C76A`): entity words in serif copy, the collapse chevron, small text actions ("Full story", "View sources"), caps topic tags on white, the reading-progress fill, large topic chips. It is used for text and small glyphs, never as a big fill behind text except in topic chips.
- **Chartreuse** (`#D9E27A`): subject words in photo headlines and in the audio pill title, the topic-tag capsule on photos, the progress hairline inside the pill, lit windows and glows inside the drawn photos. It only appears on dark grounds (band, pill, photo).
- **Sage Band** (`#3B4228`): where every photo ends. Also the "listened" series in charts and the text colour of chartreuse tag capsules.
- **Lavender** (`#C7B5E6`): bullet dots only.
- **Pill Black** (`#121310`): the audio pill. A warm near-black, not `#000`.
- **Frost Sage** (`#A9B18A` at 88% over `.ultraThinMaterial`): the questions chip.

### Canvas & Surfaces (Light)
- **Paper** (`#FFFFFF`): every screen and every card body.
- **Well** (`#F4F5EF`): resting filter chips, round top-bar buttons, segmented track, the highlighted thread card.
- **Hairline** (`#E9EAE3`): card outlines (1pt), feed separators, the rule above source stacks, the tab bar top edge.
- **Chip Tint** (`#EEF2E0`): small topic chips.
- **Bar Read** (`#C9D39A`): the secondary chart series.

### Canvas & Surfaces (Dark)
- **Paper** (`#141611`): warm olive-black, never pure black.
- **Well** (`#1F221A`), **Hairline** (`#2C3025`), **Chip Tint** (`#2A3120`), **Bar Read** (`#5E6A35`).
- Photos and the sage band stay identical; the audio pill lifts to `#22251C` with a 1pt `#2C3025` ring so it separates from the page.

### Text
- **Ink** (`#222222` / dark `#EDEEE6`): serif body, titles, row titles, values.
- **Text** (`#3A3B36` / dark `#D3D5CB`): unselected chip labels, top-bar glyphs.
- **Secondary** (`#74766D` / dark `#9A9D90`): source stacks, subtitles, one-line gists in compact rows.
- **Tertiary** (`#A6A89E` / dark `#6C6F64`): caps date eyebrows on white, chart values, resting tab glyphs, footers.
- **On Photo**: headline `#F7F8F0`, timestamp white 68%, source text white 70%.

### Photo Grade
Photos (real or drawn) are pushed into a single olive register. Highlights go to haze `#DADCC0`, mid-tones to `#9AA173`/`#737B4C`, shadows to `#4F5734`/`#323822`. Add an 18% `#5D6536` wash over the whole image, then a vertical gradient: clear to 25%, band at 78% opacity by 62%, solid band by 86%. Accents inside photos (screens, windows, signals) may glow chartreuse.

### Identity Marks (source stacks)
| Mark | Fill | Initial |
|------|------|---------|
| Night | `#2B2F22` | `#D9E27A` |
| Bone | `#E4E0CC` | `#5B5A3E` |
| Moss | `#8C9A6A` | `#FFFFFF` |
| Lilac | `#C9B8E2` | `#4B3D66` |
| Slate | `#6E7A80` | `#FFFFFF` |

### Semantic
- Errors: Ink sentence plus a red glyph only if unavoidable (`#B4442E`). No red text blocks.
- Success: sage ink check glyph. No green fills.

## 3. Typography Rules

### Font Family
- **Grotesk**: SF Pro (`Font.system(size:weight:)`) for headlines, titles, heads, meta and chrome.
- **Serif**: New York (`Font.system(size:weight:design: .serif)`) for anything that is *the content*: bullets, gists, topic chips sized by time.
- **Numbers**: `.monospacedDigit()` on source counts, chart values and fact numbers.
- **Chinese**: grotesk roles use PingFang SC; serif roles use Songti SC (Regular / Bold for entities), line height 1.65.

### Hierarchy

| Role | Font | Size | Weight | Colour | Line height | Tracking | Notes |
|------|------|------|--------|--------|-------------|----------|-------|
| Story hero headline | SF Pro | 26pt | 700 | `#F7F8F0` + chartreuse subject | 1.15 | 0 | Inside the sage band on reading pages |
| Page title | SF Pro | 30pt | 700 | Ink | 1.1 | −0.6 | Under a caps eyebrow on tab screens |
| Card headline | SF Pro | 22pt | 700 | off-white + chartreuse | 1.15 | 0 | Expanded / large cards; 19pt when collapsed |
| Hero figure | SF Pro | 54pt | 700 | Ink | 1.0 | −1.6 | One per screen, with 16pt grey unit phrase on its baseline |
| Group head | SF Pro | 19pt | 700 | Ink | 1.2 | 0 | "Where your time went" |
| Section head | SF Pro | 17pt | 600 | Ink | 1.2 | 0 | With sage collapse chevron |
| Row title | SF Pro | 17pt | 600 | Ink | 1.25 | 0 | Compact feed rows, max 3 lines |
| Bullet | New York | 16.5pt | 400 | Ink | +4.5pt | 0 | Entities 600 Sage |
| Gist | New York | 16pt (14.5 compact) | 400 | Ink / Secondary | +4pt | 0 | One line under a card, max 2 lines |
| Pill title | SF Pro | 13.5pt | 600 | white + chartreuse | 1.25 | 0 | Max 2 lines |
| Meta / sources | SF Pro | 13pt | 500 | Secondary | 1.3 | 0 | "5 sources · 3 min" |
| Eyebrow | SF Pro | 11.5pt | 500–600 | white 68% / Tertiary | 1.2 | +1.6 | ALL CAPS — timestamps and page dates only |
| Tag | SF Pro | 10.5pt | 700 | Sage / Band on chartreuse | 1.2 | +1.3 | ALL CAPS topic tags |

### Principles
- **Grotesk frames, serif informs**: headlines, chrome and numbers are SF Pro; the sentences a reader learns from are New York.
- **Colour marks meaning, not importance**: sage = a named thing, chartreuse = the subject of a headline. Never colour a whole sentence.
- **Caps are tiny**: uppercase only at 10.5–11.5pt with positive tracking, for timestamps, dates and topic tags.
- **Headlines are title case**, everything else sentence case.
- **Two to four entity words per bullet** at most; if more, the bullet is too long.

## 4. Component Stylings

### Buttons
- **Text action**: SF Pro 14pt semibold Sage, optional 12pt bold `arrow.right`. No background.
- **Round utility button (top bar)**: 38pt circle in Well with a 19pt regular glyph in Text.
- **Photo overlay button**: 40pt circle, black 28%, white 15–16pt semibold glyph. On reading pages: back on the left; a waveform+pause capsule, bookmark, share and more on the right.
- **Filter chip**: 34pt capsule, 14pt semibold; selected = Ink fill, white label; resting = Well, Text label.
- **Segmented control**: Well capsule track, white thumb with a 3pt soft shadow, 13.5pt semibold labels.

### Story Photo Header
- Full-bleed on reading pages (400pt incl. status bar), inset cards 228–232pt expanded, 148pt collapsed
- Gradient stops: clear 0.25 → band 78% 0.62 → band 0.86
- Content at bottom-left, 16pt inset: caps timestamp, 7pt gap, headline, optional source stack (on-dark variant)
- Collapsed cards show a 30pt black-22% chevron button top-right

### Brief Card
- White, 20pt continuous radius, 1pt Hairline outline, no shadow, 12pt from screen edges
- Photo header on top; expanded body 14pt padding: section head, bullets, hairline, source stack + "Full story →"
- Cards stack with 14pt gaps; exactly one expanded at a time

### Bullet List
- `HStack(alignment: .firstTextBaseline, spacing: 13)`; 7pt lavender dot, centre 5pt above the baseline
- 14pt between bullets; serif 16.5pt, line spacing 4.5

### Feed Items
- **Large**: 20pt-radius photo header (228pt) with a chartreuse caps tag capsule top-left; serif gist (2 lines) and a source stack + bookmark glyph below, 14pt side inset
- **Compact**: text column (sage caps tag, 17pt semibold title, 1-line secondary serif gist, source stack) + a 96×104 graded thumbnail at 14pt radius on the right
- Rhythm: large, compact, compact, large… separated by full-width 1pt hairlines with 22pt above and below

### Audio Pill
- 62pt capsule, Pill Black, 12pt from screen edges, shadow black 18% radius 14 y 6
- 40pt graded thumbnail at 9pt radius, two-line title, optional 12pt white-55% subtitle
- 22pt `pause.fill` / `play.fill` and 21pt `forward.fill` in white, 36×44 hit areas
- 2pt chartreuse progress hairline 5pt above the bottom edge, inset 32pt

### Questions Chip
- 40pt capsule, `.ultraThinMaterial` under Frost Sage 88%, white 15pt semibold label with `questionmark.bubble`; centred 10pt above the pill

### Data
- **Hero figure**: 54pt bold, baseline-paired with a 16pt grey phrase; a rich subline where the figures are Ink semibold
- **Stacked day bars**: 22pt wide, 4pt radius, listened (Band) below read (Bar Read), 2pt gap; value above, day letter below; today's labels bold Ink. Inside a 20pt hairline-outlined frame
- **Topic cloud**: flow layout of capsules sized by minutes (height 32–52pt, serif 13–22pt); top half Sage fill with white text, the rest Chip Tint with sage text
- **Fact strip**: three 22pt bold figures with 12.5pt grey labels, no boxes

### Navigation
- **Tab screens**: caps date eyebrow + 30pt title at 18pt margin; round utility buttons at the right
- **Tab bar**: white, 1pt hairline top; filled glyph + 10.5pt label in Ink when active, outline glyph in Tertiary when resting
- **Reading page**: no bar; photo runs under the status bar with overlay buttons

## 5. Layout Principles

### Spacing
- Page margin 18pt for text; 12pt for cards and the pill; 14pt inner card padding; 16pt text inset on photos
- Vertical: 14pt between stacked cards and between bullets, 22pt between sections, 28pt above group heads
- Scroll content ends with 170–180pt bottom padding so the pill and tab bar never cover the last line

### Screen Archetypes
- **Brief (home)**: eyebrow + title, thin progress line, stack of graded cards (first expanded), footer line
- **Stream**: title, horizontal filter chips, alternating large / compact items
- **Week**: title, segmented control, hero figure, stacked bar frame, topic cloud, thread card, fact strip
- **Reading**: full-bleed hero, collapsible serif sections, sources row, chip + pill docked

### Border Radius Scale
| Token | Value | Use |
|-------|-------|-----|
| bar | 4pt | chart bars |
| thumb-small | 9pt | pill thumbnail |
| thumb | 14pt | feed and thread thumbnails |
| card | 20pt | brief cards, large feed photos, chart frame, thread card |
| full | capsule | pill, chips, tags, segmented control, round buttons |

### Whitespace Philosophy
The photo is dense and dark; the sheet below is airy and white. Keep that contrast: never put a second photo directly against a section's bullets, and always give bullets at least 14pt of air.

## 6. Depth & Elevation
- Flat: paper, cards (hairline only), chips, chart frame
- Elevated: the audio pill (shadow 18%/14/6) and the questions chip (8%/8/3)
- Photo overlay buttons use translucency (black 28%), not shadows
- **Motion**: `.snappy` springs for expand/collapse, tab switches and pushing a story; collapsing sections fade and slide upward

## 7. Do's and Don'ts

### Do
- Grade every image toward olive and end it in the sage band
- Tint entity names sage in serif copy and the subject words chartreuse in headlines
- Keep the audio pill docked on every screen
- Use small caps only for timestamps, dates and tags
- Use lavender only for bullet dots

### Don't
- Don't underline or link-blue entities
- Don't put chartreuse on white (it fails contrast) or sage text on the dark band
- Don't use purple gradients, glassy colored headers, or tinted page backgrounds
- Don't box bullets inside tinted panels; the white sheet is the panel
- Don't stack two pills or add a floating action button
- Don't use serif for chrome, numbers or headlines

## 8. Responsive Behavior

| Device | Width | Changes |
|--------|-------|---------|
| iPhone SE / mini | 375pt | Story hero 340pt, headline 23pt, bullets 15.5pt |
| iPhone 17 / 17 Pro | 393–402pt | Reference |
| Pro Max | 430–440pt | Hero 440pt, cards 248pt expanded |
| iPad | 768pt+ | Reading column max 600pt centred; photo full width; pill max 520pt centred |

- Dynamic Type: serif bullets, gists, titles scale; chart labels, tags and pill text stay fixed
- Touch: overlay buttons 40pt drawn / 44pt hit; chips 34pt; pill controls 36×44
- Status bar: dark text; photo tops are kept light (haze) so it stays legible over images

## 9. Agent Prompt Guide

### Quick Color Reference
- Paper `#FFFFFF` (dark `#141611`) · Well `#F4F5EF` · Hairline `#E9EAE3`
- Ink `#222222` · Secondary `#74766D` · Tertiary `#A6A89E`
- Sage ink `#6E8A2A` · Chartreuse `#D9E27A` · Band `#3B4228` · Lavender `#C7B5E6` · Pill `#121310` · Frost `#A9B18A`

### Example Component Prompts
- "Build a Sage Wire photo header: a 232pt full-width image graded olive, overlaid with a vertical gradient clear→`#3B4228` (78% at 0.62, solid at 0.86). Bottom-left at 16pt: `UPDATED 2H AGO` in 11.5pt medium white 68% with 1.6 tracking, then a 22pt bold headline in `#F7F8F0` whose subject words are `#D9E27A`."
- "Create a Sage Wire bullet list: lavender `#C7B5E6` 7pt dots baseline-aligned 13pt left of New York 16.5pt `#222222` text with 4.5pt line spacing; names of people, places and products are semibold `#6E8A2A`. 14pt between bullets. Head it with a 17pt semibold 'Overview' preceded by a sage `chevron.up.chevron.down`."
- "Add a Sage Wire audio pill: 62pt capsule `#121310`, 12pt from the edges, shadow black 18% radius 14; 40pt 9pt-radius thumbnail, a two-line 13.5pt semibold white title with chartreuse key words, white `pause.fill` and `forward.fill`, and a 2pt chartreuse progress hairline near the bottom."
- "Make a Sage Wire stream: alternate a large card (228pt photo, chartreuse caps tag capsule, serif gist, source stack) with two compact rows (sage caps tag, 17pt semibold title, grey serif gist, 96×104 graded thumbnail), divided by 1pt `#E9EAE3` hairlines with 22pt air."

### Iteration Guide
1. Is every image olive-graded and ending in the sage band?
2. Are entities sage and headline subjects chartreuse, and nothing else coloured?
3. Is reading copy serif and everything else grotesk?
4. Is the audio pill visible and the questions chip only on reading pages?
5. Are caps limited to tiny timestamps, dates and tags?
6. Is the sheet pure white with hairline-only cards and no tinted panels?
