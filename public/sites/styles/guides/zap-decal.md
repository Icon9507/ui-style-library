---
version: alpha
name: Zap Decal
description: "A loud, comic-book iOS style for a prank sticker app: one flat electric indigo canvas, heavy condensed italic caps with a black die-cut outline, chunky orange slab buttons that sit on a hard black drop, die-cut sticker glyphs with white borders, and a floating midnight dock whose selected tab inflates into an orange pill. Nothing is blurred, nothing is subtle — depth is drawn with offset black, never with soft shadow."
colors:
  primary: "#FF9414"
  accent: "#3DE27A"
  dark:
    canvas: "#4406BE"
    canvas-lift: "#5415DC"
    canvas-deep: "#3503A0"
    panel: "#5519D6"
    well: "#3A08A8"
    dock: "#1D0560"
    keyline: "#0C0518"
    ink: "#FFFFFF"
    secondary: "#CDBDFF"
    tertiary: "#9A84E6"
    orange: "#FF9414"
    orange-deep: "#F27A00"
    lime: "#3DE27A"
    pink: "#FF4FA6"
    lemon: "#FFE14A"
    cyan: "#3BD9FF"
    blue: "#1F80FF"
    red: "#FF4B3A"
    bubble-grey: "#ECECF2"
    bubble-green: "#34C759"
typography:
  display: { fontFamily: SF Pro Condensed, fontSize: 36px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -0.3px }
  figure: { fontFamily: SF Pro Condensed, fontSize: 58px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -0.3px }
  headline: { fontFamily: SF Pro Condensed, fontSize: 33px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -0.3px }
  button: { fontFamily: SF Pro Condensed, fontSize: 27px, fontWeight: 900, lineHeight: 1.0, letterSpacing: -0.2px }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 17.5px, fontWeight: 800, lineHeight: 1.2 }
  body: { fontFamily: SF Pro Rounded, fontSize: 16.5px, fontWeight: 500, lineHeight: 1.3 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 600, lineHeight: 1.3 }
  eyebrow: { fontFamily: SF Pro Rounded, fontSize: 12px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 1.2px }
  tag: { fontFamily: SF Pro Rounded, fontSize: 10.5px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.6px }
  dock: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.2px }
  chat: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.2 }
rounded:
  slab: 14px
  panel: 16px
  row: 18px
  tile: 16px
  bar: 8px
  bubble: 18px
  dock: 9999px
  tag: 9999px
spacing:
  margin: 20px
  panel-padding: 18px
  row-gap: 10px
  tile-gap: 10px
  section-gap: 24px
  slab-height: 60px
  slab-drop: 5px
  keyline: 2px
  dock-height: 62px
---

# Design System: Zap Decal (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark appearance only.

## 1. Visual Theme & Atmosphere

Zap Decal looks like a sticker sheet printed on electric indigo card. The canvas is one saturated blue-violet (`#4406BE`) edge to edge, with a barely-there lift behind the hero (`#5415DC`), a deeper foot (`#3503A0`) and a faint halftone dot fade in the top-right corner. It is a *colour* dark mode, not a black one: the screen glows.

Everything on top is drawn the way a comic is inked. **Headlines are heavy condensed italic caps in white with a black die-cut outline** and a hard down-right drop, so they read as stickers themselves. **Actions are orange slabs** (`#FF9414`): a flat rounded block with a 2pt black keyline, sitting on a solid black copy pushed 5pt down. **Stickers are die-cut glyphs** — a gradient fill, a fat white border, a hard dark drop, always tilted a few degrees.

The cover hero is a loose pile of real-looking message bubbles inside a translucent violet panel. Navigation is a floating midnight capsule (`#1D0560`); the current tab inflates into an orange pill with icon and caps label.

**Key Characteristics:**
- Flat electric indigo canvas `#4406BE`; no black, no grey, no blur materials
- Comic caps: SF Pro Condensed Black Italic, white fill, ~2.8pt black outline, hard drop (x≈2, y≈3.5)
- Orange slab button: 14pt radius, 2pt black keyline, 5pt solid black drop, thin white gloss sliver
- Die-cut sticker glyphs: gradient fill + white ring (8.5% of size) + hard drop, tilted ±4–12°
- Floating midnight dock, selected tab = orange pill with black icon + caps label
- Lime `#3DE27A` is the only "good news" colour: peak bar, added check, uptick tag

## 2. Color Palette & Roles

### Ground
- **Canvas** `#4406BE`: the only background. Lift `#5415DC` (radial, behind hero) and Deep `#3503A0` (bottom fade, sticky footer).
- **Panel** `#5519D6` @ 62%: content cards, pack rows, sticker tiles; always with a white-14–16% 1pt border.
- **Well** `#3A08A8`: segmented control track, pack thumbnail, metric strip, trending tray.
- **Dock** `#1D0560`: tab capsule, circular icon buttons, progress tracks.

### Ink
- **Keyline** `#0C0518`: every outline, every hard drop, labels on orange and lime.
- **White** `#FFFFFF`: comic headline fill, primary copy, sticker die-cut ring.
- **Lilac** `#CDBDFF`: secondary copy, eyebrows. **Lilac dim** `#9A84E6`: metadata, idle dock glyphs.

### Action & signal
- **Orange** `#FF9414` → `#F27A00`: slab buttons, selected dock pill, hero card ground, default chart bars, the key figure.
- **Lime** `#3DE27A`: success and peak only.
- **Pink** `#FF4FA6`: favourite heart, "New" tag.
- **Sticker inks**: lemon `#FFE14A`, cyan `#3BD9FF`, blue `#1F80FF`, red `#FF4B3A` — used as two-stop vertical gradients inside sticker glyphs only, never for UI chrome.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Figure | SF Pro Condensed Italic | 58pt | 900 | The one hero number, orange fill, outlined |
| Display | SF Pro Condensed Italic | 36pt | 900 | Screen titles, outlined, left aligned |
| Headline | SF Pro Condensed Italic | 30–33pt | 900 | Card headlines, outlined, centred |
| Button | SF Pro Condensed Italic | 23–27pt | 900 | Slab labels, solid (no outline) |
| Row title | SF Pro Rounded | 17.5pt | 800 | Pack names |
| Body | SF Pro Rounded | 15–16.5pt | 500–700 | Supporting copy |
| Meta | SF Pro Rounded | 12.5–13.5pt | 600 | Counts, makers, captions |
| Eyebrow | SF Pro Rounded | 12pt | 800, +1.2 | Caps section heads in lilac |

Principles: anything shouted is condensed italic caps with an outline; anything explained is SF Rounded in sentence case. Outlined type is reserved for one or two lines per card — never paragraphs. Numbers in rows use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Comic text**: 16 black copies on a ring of radius = stroke, white (or orange) fill on top, then one hard shadow at (0.7×, 1.25×) stroke. Stroke 2.6–3.2pt by size.
- **Slab button**: 60pt tall (52pt compact), 14pt continuous radius, 2pt keyline, black twin offset 5pt down, 5pt white-22% gloss sliver near the top. Orange with black label on indigo; indigo with white label on orange.
- **Panel**: 16pt radius, panel fill, 1pt white-16% border, 18pt padding. No shadow.
- **Hero card**: orange gradient, 2pt keyline, 5pt black drop — a giant slab that holds a sticker cluster, an outlined headline and a bold black subline.
- **Sticker glyph**: SF Symbol at weight black; white ring; two-stop gradient; hard drop at 55% keyline; optional radial glow in its top colour for "illuminated" stickers.
- **Pack row**: 18pt radius panel, 76pt well thumbnail with a 1-big-2-small sticker cluster, title + tag, maker, counts, trailing ADD pill or lime check disc.
- **Dock**: 62pt capsule, 6pt inset, 20pt side margins, soft shadow (the single soft shadow in the system); the selected pill hugs its icon + one-line caps label and never wraps, idle tabs share the rest.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; panel padding 16–20pt; row and tile gap 10pt; section gap 24pt.
- One orange hero block per screen at most; everything else stays violet.
- Leave 5pt beneath every slab or hero for its drop — the drop is part of the footprint.
- Dock floats in the bottom safe-area inset; the detail screen swaps it for a sticky slab with a one-line caption over a canvas-deep fade that turns opaque within its first 16%, so scrolled content never shows through the caption.

## 6. Data, Media & Interactive States

- **Bars**: 8pt radius columns with 2pt keyline, a (2, 3) hard drop and a thin white highlight stripe; orange by default, the peak day in lime with its value in lime. Values sit above each bar, weekday initials below.
- **Selected tile**: dock fill, 2.5pt orange border, sticker glow on.
- **Added**: 40pt lime disc with black check replaces the ADD pill.
- **Empty**: a single crying sticker, an outlined headline, one line of bold white copy, one orange slab.

## 7. Do's & Don'ts

**Do**
- Keep the canvas one flat indigo and let orange be the only large warm area.
- Give every outlined headline and every slab its hard black drop.
- Tilt stickers; nothing die-cut should sit perfectly upright.

**Don't**
- Don't use blur materials, glassy translucency or soft elevation shadows on cards.
- Don't set body copy in outlined comic caps, or run a headline past two lines.
- Don't introduce black or grey backgrounds; dark surfaces are always indigo-tinted.
- Don't use sticker inks (lemon, cyan, red) for buttons, text or chart chrome.
