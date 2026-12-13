---
version: alpha
name: Emerald Planter
description: "A friendly, illustrated plant-care iOS style: cool mist-grey canvas, borderless white cards, one saturated emerald used for every primary capsule, and flat vector potted plants sitting on soft mint blobs with gold sparkles. Rounded geometric type at medium weight, a floating white tab capsule with a detached emerald camera button, and small coral / blue tags that annotate the illustrations."
colors:
  primary: "#06BF8F"
  accent: "#F26D5F"
  light:
    canvas: "#EEF2F4"
    surface: "#FFFFFF"
    well: "#E3E8EB"
    emerald: "#06BF8F"
    emerald-deep: "#049A73"
    mint: "#BDE8DE"
    mint-soft: "#D9F2EC"
    ink: "#1F2328"
    slate: "#74819A"
    slate-soft: "#A9B3C4"
    tooltip: "#3A3F4B"
    coral: "#F26D5F"
    coral-soft: "#FDE3DF"
    blue: "#3D7FE0"
    blue-soft: "#DCE8FB"
    periwinkle: "#8FB0EE"
    sun: "#FFC83D"
    sun-soft: "#FFF1CC"
    peach: "#FFC09A"
    peach-soft: "#FFE9DB"
    leaf-deep: "#0A7D4F"
    leaf-teal: "#2A9D84"
    leaf-lime: "#A5C91B"
    leaf-dark: "#0B5F45"
    navy-line: "#1E2A5A"
  dark:
    canvas: "#111517"
    surface: "#1B2124"
    well: "#262D31"
    emerald: "#12CB9B"
    emerald-deep: "#5FE0BD"
    mint: "#1F4A41"
    mint-soft: "#183731"
    ink: "#F1F4F6"
    slate: "#96A2B8"
    tooltip: "#E9EDF2"
    coral: "#F58276"
    blue: "#6A9DEC"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 35px, fontWeight: 500, lineHeight: 1.12, letterSpacing: -0.4px }
  title: { fontFamily: SF Pro Rounded, fontSize: 33px, fontWeight: 500, lineHeight: 1.1, letterSpacing: -0.4px }
  detail-title: { fontFamily: SF Pro Rounded, fontSize: 29px, fontWeight: 500, lineHeight: 1.15, letterSpacing: -0.3px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 30px, fontWeight: 600, lineHeight: 1.0 }
  card-title: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 600, lineHeight: 1.2 }
  button: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 400, lineHeight: 1.4 }
  latin: { fontFamily: SF Pro Rounded, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3, fontStyle: italic }
  meta: { fontFamily: SF Pro Rounded, fontSize: 12.5px, fontWeight: 500, lineHeight: 1.2 }
  tag: { fontFamily: SF Pro Rounded, fontSize: 13px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro Rounded, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.0 }
rounded:
  tag: 11px
  tile: 20px
  card: 26px
  hero-card: 28px
  capsule: 9999px
spacing:
  margin: 18px
  card-padding: 16px
  card-gap: 12px
  section-gap: 18px
  cta-height: 60px
  tab-height: 64px
  camera-button: 64px
---

# Design System: Emerald Planter (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Demo product: **Fernwell**, a plant identifier and care companion.

## 1. Visual Theme & Atmosphere

Emerald Planter feels like a bright windowsill on a cool morning. The canvas is a faintly blue mist grey (`#EEF2F4`), cool enough that every green on top of it looks freshly watered. Cards are plain white with no border and almost no shadow; the page reads as air, not as chrome.

The personality comes from **flat vector plants on mint blobs**. Each hero is an organic mint shape (`#BDE8DE`) carrying a potted plant built from simple almond leaves in four greens, each with a single navy mid-vein, in a pastel pot with one wavy line. Gold four-point sparkles, a ten-ray sunburst and a periwinkle dot are scattered around it.

Against all that softness there is one firm voice: **emerald `#06BF8F`**. It fills every primary capsule, the camera button, the selected tab glyph, the active chart bar and text links. Nothing else on a screen is allowed to be that saturated at that size.

**Key Characteristics:**
- Cool mist canvas `#EEF2F4`; white cards, 24–28pt continuous radius, no hairline, shadow `navy 4% / r12 / y4`
- Full-width emerald capsule CTA, 60pt tall, white 18pt semibold label, coloured glow `emerald 30% / r14 / y8`
- Mint blob (8-point smoothed organic shape) behind every hero illustration
- Flat plants: almond leaves in deep / teal / lime / dark green, navy vein, pastel pot with a wavy line
- Floating tab bar: white capsule with four items plus a detached 64pt emerald camera circle
- Selected state is a grey well capsule (`#E3E8EB`) with emerald glyph and label

## 2. Color Palette & Roles

### Brand & action
- **Emerald** `#06BF8F`: primary capsules, camera button, selected tab, active bar, ring progress, text links.
- **Emerald Deep** `#049A73`: emerald-coloured text on mint fills (badges, "due" lines) for contrast.
- **Mint** `#BDE8DE` / **Mint Soft** `#D9F2EC`: blobs, inactive bars, hero card fill, positive badges.

### Neutrals
- **Canvas** `#EEF2F4`, **Surface** `#FFFFFF`, **Well** `#E3E8EB` (selected tab, chrome buttons, segmented thumb).
- **Ink** `#1F2328`: titles and values. **Slate** `#74819A`: body, labels, unselected tabs — noticeably blue-grey, never neutral grey. **Slate Soft** `#A9B3C4`: axis labels, chevrons.
- **Tooltip** `#3A3F4B`: the only dark surface.

### Annotation colours
- **Coral** `#F26D5F` (soft `#FDE3DF`): warnings, "thirsty", streak flame.
- **Blue** `#3D7FE0` (soft `#DCE8FB`): water, chrome glyphs, location tags. **Periwinkle** `#8FB0EE`: slider line, small sparkles.
- **Sun** `#FFC83D` (soft `#FFF1CC`): sparkles, light. **Peach** `#FFC09A`: pots.

Illustration greens (Leaf Deep `#0A7D4F`, Teal `#2A9D84`, Lime `#A5C91B`, Dark `#0B5F45`, Navy line `#1E2A5A`) never appear in UI chrome.

Contrast: Ink on Canvas 14.6:1; Slate on Surface 3.9:1 (labels 12.5pt+ medium only); white on Emerald is reserved for 14pt+ semibold labels.

## 3. Typography & Hierarchy

One family throughout: SF Pro Rounded, standing in for a geometric sans. Headlines are **medium**, not bold — the friendliness comes from round letterforms and open spacing, not weight.

| Role | Size | Weight | Tracking | Use |
|---|---|---|---|---|
| Display | 35pt | 500 | −0.4 | Cover headline, centred, 2 lines |
| Title | 33pt | 500 | −0.4 | Screen titles, left aligned |
| Detail Title | 29pt | 500 | −0.3 | Plant common name |
| Figure | 30–32pt | 600 | 0 | Chart total, ring score |
| Card Title | 17–18pt | 600 | 0 | Plant nickname, card headers |
| Button | 18pt | 600 | 0 | Capsule labels |
| Body | 15–16pt | 400 | 0 | Subtitles in Slate, line spacing +3 |
| Tag / Meta | 12.5–13pt | 500–600 | 0 | Tags, due lines, axis labels |
| Tab | 11.5pt | 500 / 600 | 0 | Tab labels |

Sentence case everywhere. No all-caps, no letter-spaced eyebrows. Botanical names are always italic Slate.

## 4. Component & Surface Craft

- **Primary capsule**: full width, 60pt, emerald, white label with optional 18pt bold glyph, emerald glow shadow. One per screen.
- **Chrome button**: 48×36 Well capsule, 17pt semibold blue glyph (back, share, calendar).
- **Tab bar**: white capsule, 5pt inner padding, four 54pt items; selected item gets a Well capsule. 12pt gap, then the 64pt emerald camera circle with its own glow.
- **Plant card**: white, 26pt radius, 12pt padding. 76pt tinted tile (20pt radius, soft pastel per plant) holding a 66pt illustration; nickname, italic latin, due line; trailing emerald "Water" capsule (36pt) when due, otherwise a canvas-coloured chevron circle. The due line stays on one line: keep it short when the "Water" capsule is present ("Today · Living room"), never ellipsised. Care-tile values follow the same rule ("Indirect sun", not a truncated phrase). Decorative blobs inside a card sit in an overlay clipped to the card, so they never grow its bounds or eat the 12–14pt gap to neighbouring cards. On the cover, the slider handle sits on the clear upper stretch of the periwinkle line, above the "Droopy Monday" pill, not behind the leaves.
- **Tag pill**: 30pt tall, 11pt radius. Solid coral / blue with white text on illustrations; soft fill with coloured text in content.
- **Tooltip**: Tooltip-colour 9pt-radius bubble, 13pt semibold white, 12×7 pointer.

## 5. Layout, Spacing & Rhythm

- Screen margin 18pt (24pt for the cover CTA); card gap 10–12pt; section gap 14–18pt.
- Hero illustrations take 300–400pt of height and sit directly on the canvas, never inside a card.
- Cover is fully centred: illustration, headline, subtitle, page dots (active dot is a 22×8 capsule), CTA, link.

## 6. Data, Media & Interactive States

- **Ring**: 11pt emerald stroke, round cap, on a 70% white track over Mint Soft; score in 32pt semibold with "of 100" beneath.
- **Bars**: 26pt-wide capsules, Mint for the week, Emerald for the selected day with a tooltip above it; day labels Slate Soft, selected label Ink.
- **Illustrations**: drawn locally with shapes; leaves rotate from the pot rim, back leaves first; no gradients, no outlines, no photos.

## 7. Do's & Don'ts

**Do**
- Put every hero plant on a mint blob and scatter a few gold sparkles around it.
- Keep headlines medium weight and let the rounded letterforms carry the warmth.
- Use emerald for exactly one large action per screen, plus small state markers.

**Don't**
- Don't add borders or heavy shadows to cards; white on mist grey is enough.
- Don't use neutral grey text — secondary copy is always blue-grey Slate.
- Don't use gradients, glass blur or photographs; everything is flat fills.
- Don't bold headlines or set anything in all caps.
