---
version: alpha
name: Marmalade Reel
description: "A night-studio iOS style for an AI short-film maker: near-black canvas, graphite bubbles and cards with one-point white hairlines, and a single marmalade-amber gradient that marks everything the creator owns — their chat bubble, the active tab, the credit coin, today's bar, the render button. Content is cinematic poster art with tall rounded corners and a bottom caption shade. A faint ember glow rises behind the composer; one cyan sparkle marks the machine thinking."
colors:
  primary: "#FFA63A"
  accent: "#56D9E8"
  dark:
    canvas: "#0B0C0F"
    surface: "#17181C"
    bubble: "#232429"
    raised: "#2C2D33"
    hairline: "#FFFFFF17"
    ink: "#F5F4F1"
    text: "#D9D9DE"
    secondary: "#9C9DA5"
    tertiary: "#5E5F68"
    amber-light: "#FFCB6B"
    amber: "#FFA63A"
    amber-deep: "#FF8A1E"
    amber-ink: "#2A1700"
    amber-wash: "#FFA63A24"
    spark: "#56D9E8"
    maroon: "#7C2B2A"
typography:
  wordmark: { fontFamily: SF Pro Rounded, fontSize: 21px, fontWeight: 800, lineHeight: 1.0, letterSpacing: -0.6px }
  hero: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 44px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1px }
  section: { fontFamily: SF Pro, fontSize: 18px, fontWeight: 700, lineHeight: 1.2 }
  tab-track: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.2 }
  bubble: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.45 }
  bubble-user: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 500, lineHeight: 1.3 }
  card-title: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 600, lineHeight: 1.2 }
  button: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.0 }
  meta: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 500, lineHeight: 1.2 }
  tag: { fontFamily: SF Pro, fontSize: 12px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  thumb: 12px
  icon-button: 13px
  tile: 18px
  card: 20px
  poster: 20px
  hero: 28px
  bubble-tail: 6px
  pill: 9999px
spacing:
  margin: 16px
  hero-margin: 18px
  card-padding: 16px
  grid-gap: 10px
  bubble-gap: 14px
  section-gap: 18px
  icon-button: 40px
  composer-height: 58px
  cta-height: 54px
---

# Design System: Marmalade Reel (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Marmalade Reel looks like an edit bay after hours. The canvas is a near-black with a trace of blue (`#0B0C0F`), and almost everything on it is graphite: bubbles, cards and icon buttons sit one or two steps lighter and are held by a 1pt white hairline at 9% rather than by shadows. The room is dark so the footage can glow.

The one colour that speaks is **marmalade amber**, always as a three-stop diagonal gradient (`#FFCB6B → #FFA63A → #FF8A1E`) with dark brown ink (`#2A1700`) on top. It means *yours*: the creator's own chat bubble, the tab they are on, the credit coin, today's bar, the render and remix buttons. Nothing the system says is ever amber.

Content is **poster art** — tall, 20pt-cornered frames of dusk skies, lamp glow and silhouettes, each with a bottom shade so white captions stay legible; painted detail (e.g. VU meters) stays above the bottom 26% caption zone. Posters appear at four scales (hero, grid card, storyboard frame, list thumb) and are the only place saturated colour other than amber is allowed.

Two quiet atmospherics finish it: a low **ember glow** (amber-deep at 13–16%, 380pt radial) behind the composer or the top of the library, and one **cyan sparkle** (`#56D9E8`) beside the "thinking" line.

**Key Characteristics:**
- Near-black canvas `#0B0C0F`; graphite surfaces `#17181C` / `#232429` with 1pt white 9% hairlines, no drop shadows on cards
- One amber gradient for everything the user owns; dark-brown ink on it, never white
- Asymmetric user bubble: 20pt corners with a 6pt bottom-trailing "tail" corner
- Poster cards 20pt radius with a caption shade (black 0 → 78%) over the lower half
- Full-bleed hero and player with only the bottom corners rounded to 28pt
- Composer with a gradient hairline that warms to amber at two corners, white circular send button

## 2. Color Palette & Roles

### Canvas & surfaces
- **Canvas** `#0B0C0F` — every screen background and the tab bar.
- **Surface** `#17181C` — cards, tiles, icon buttons, coin pill, composer.
- **Bubble** `#232429` — assistant messages and the prompt block; no border.
- **Hairline** white 9% — 1pt outline on all surfaces; 14% when over artwork.

### Text
- **Ink** `#F5F4F1` — titles, figures, wordmark, the send button fill.
- **Secondary** `#9C9DA5` — metadata, inactive track tabs, labels.
- **Tertiary** `#5E5F68` — placeholders, axis labels, inactive tab-bar items.

### Amber (ownership)
- **Amber gradient** `#FFCB6B → #FFA63A → #FF8A1E`, top-leading to bottom-trailing — user bubble, primary CTA, coin, active markers, today's bar (vertical variant).
- **Amber Light** `#FFCB6B` — amber text on dark (credit count, deltas, Pro tag).
- **Amber Wash** amber 14% — tag backgrounds; with a 0.5pt amber 40% outline for the Pro badge.
- **Amber Ink** `#2A1700` — all text and glyphs on amber fills.

### Supporting
- **Spark** `#56D9E8` — the thinking sparkle and the prompt-label sparkle only.
- **Maroon** `#7C2B2A` — middle stop of the membership banner gradient (`#1D1E23 → #4A2224 → #7C2B2A → #B86A3A`), nowhere else.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Wordmark | SF Pro Rounded | 19–23pt | 800 | −0.6 | Brand, followed by an amber dot |
| Hero | SF Pro | 30pt | 700 | −0.6 | Hero and detail titles |
| Figure | SF Pro Rounded | 44pt | 700 | −1.0 | Headline stat; 19–21pt for tiles |
| Section | SF Pro | 18pt | 700 | 0 | "Storyboard", library tabs |
| Bubble | SF Pro | 15.5pt | 400 | 0 | Assistant copy, +3.5pt line spacing |
| Card Title | SF Pro | 15.5pt | 600 | 0 | Poster captions, one line |
| Button | SF Pro | 17pt | 700 | 0 | Primary CTA |
| Meta / Tag | SF Pro | 12pt | 500 / 600 | 0 | Plays, durations, capsules |
| Tab | SF Pro | 11.5pt | 500 / 700 | 0 | Tab bar labels |

Principles: rounded design only for the wordmark and numerals; everything else is plain SF Pro. Sentence case throughout, no all-caps. All counts and timecodes use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Header**: 40pt icon button · wordmark · spacer · coin pill · 40pt icon button (amber glyph for "new"). No navigation bar, no large title.
- **Coin pill**: 40pt capsule, Surface fill + hairline (ultra-thin material over artwork); 20pt amber coin with an inset ring and a sparkle glyph; amber-light rounded numerals.
- **Assistant bubble**: Bubble fill, 20pt continuous radius, 16pt padding, full width. May embed stat chips (28pt capsule, white 7%, amber glyph) and a four-up storyboard row.
- **User bubble**: amber gradient, 16×12pt padding, 20pt corners except 6pt bottom-trailing, right aligned with ≥60pt leading gap.
- **Poster card**: 238pt tall in a two-column grid; track capsule top-left (black 38%, 22pt); title + plays/length bottom-left.
- **Composer**: 58pt, 20pt radius, Surface 92%, gradient hairline (amber 55% → white 8% → amber 25%), 36pt Ink send circle with a canvas-coloured arrow.
- **Primary CTA**: 54pt, 18pt radius, amber gradient, amber-ink label, cost chip at trailing edge, glow `amber-deep 35% / r18 / y8`. Paired with a 54pt square Surface secondary button.
- **Membership banner**: 132pt, 20pt radius, four-stop graphite→maroon→copper gradient, concentric ring motif at right, cream-white 36pt button.
- **Tab bar**: flat Canvas, 0.5pt top hairline, 20pt glyph over 11.5pt label, amber when active, Tertiary otherwise.

## 5. Layout, Spacing & Rhythm

- Screen margin 16pt (18pt for text laid over hero artwork); grid and thumbnail gap 10pt and 8pt.
- Bubbles stack at 14pt; library sections at 18pt; card padding 16–18pt.
- Hero 356pt and player 430pt, both bleeding under the status bar with a black 55% → 0 top shade for chrome.
- Bottom inset ≥ 110pt on scrolling screens so content clears the tab bar or the sticky CTA; the CTA sits on a canvas fade, not a bar.

## 6. Data, Media & Interactive States

- **Bars**: 26pt wide, 8pt radius, max 92pt tall; Raised fill for past days, vertical amber gradient for today; value above (11pt), weekday below; no axes or gridlines.
- **Headline stat**: 44pt rounded figure + "of 1,200" in Secondary + amber-light delta with an up-right arrow. Deltas are never red or green.
- **Scrubber**: 4pt track (white 22%), amber gradient progress, 12pt Ink thumb, timecodes below in white 72%.
- **Play controls**: 72pt ultra-thin-material circle over artwork; 52pt amber circle on the hero. Hero copy keeps an 84pt trailing inset so it never runs under that button.
- **Thinking**: cyan sparkle + 16pt label fading from Ink to Tertiary left to right.
- **Empty state**: centred Tertiary 14pt line ("No clips yet") on bare canvas — no illustration.

## 7. Do's & Don'ts

**Do**
- Reserve the amber gradient for what the user owns or is about to trigger.
- Put dark-brown ink on amber; keep white for text on graphite and artwork.
- Outline every surface with the 1pt hairline and let artwork supply the depth.
- Keep the 6pt tail corner on user bubbles and the 28pt bottom-only radius on full-bleed media.

**Don't**
- Don't use amber for assistant text, body links or more than one bar in a chart.
- Don't add drop shadows to cards; only amber buttons may glow.
- Don't use pure black `#000000` or cool blue-greys for surfaces.
- Don't introduce a second accent beyond the single cyan sparkle.
- Don't use system `List`, grouped forms, large navigation titles or all-caps eyebrows.
