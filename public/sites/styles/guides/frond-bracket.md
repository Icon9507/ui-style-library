---
version: alpha
name: Frond Bracket
description: "A fresh, friendly nature-utility iOS style: a mint mist that fades from the status bar into a near-white canvas, deep forest-green ink set in a rounded geometric sans, white low-radius cards with a soft green-tinted shadow, and one leaf green for everything that is active. The signature is the viewfinder bracket — four rounded corner strokes that frame an icon or a whole plant — paired with a floating frosted tab capsule and a detached round camera button."
colors:
  primary: "#35A862"
  accent: "#E2474F"
  light:
    mist-top: "#E4F0EA"
    canvas: "#F5F8F6"
    surface: "#FFFFFF"
    well: "#E8EEEA"
    hairline: "#DFE6E1"
    ink: "#2E4A3B"
    secondary: "#74857B"
    tertiary: "#A9B5AE"
    green: "#35A862"
    green-deep: "#1F7A47"
    green-soft: "#DDF1E4"
    leaf-dark: "#2F7D4C"
    leaf-light: "#58B978"
    coral: "#E2474F"
    amber: "#EFB03A"
    sky: "#5AA9D6"
    clay: "#D98A5F"
    pot: "#F1EDE4"
  dark:
    mist-top: "#16241D"
    canvas: "#0F1612"
    surface: "#18221C"
    well: "#202C25"
    hairline: "#2A382F"
    ink: "#E6F0EA"
    secondary: "#93A59A"
    tertiary: "#5F7066"
    green: "#4CC47A"
    green-soft: "#1D3A2A"
    coral: "#F0666D"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 29px, fontWeight: 700, lineHeight: 1.12, letterSpacing: 0px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 34px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 0px }
  nav-title: { fontFamily: SF Pro Rounded, fontSize: 21px, fontWeight: 600, lineHeight: 1.2 }
  section: { fontFamily: SF Pro Rounded, fontSize: 18px, fontWeight: 600, lineHeight: 1.2 }
  body: { fontFamily: SF Pro Rounded, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.4 }
  meta: { fontFamily: SF Pro Rounded, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  button: { fontFamily: SF Pro Rounded, fontSize: 17px, fontWeight: 600, lineHeight: 1.0 }
  tag: { fontFamily: SF Pro Rounded, fontSize: 12px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro Rounded, fontSize: 10.5px, fontWeight: 600, lineHeight: 1.0 }
rounded:
  tag: 7px
  media: 10px
  field: 10px
  card: 12px
  panel: 14px
  bracket-corner: 5px
  tab-capsule: 9999px
  button: 9999px
spacing:
  margin: 20px
  card-padding: 16px
  grid-gap: 10px
  card-gap: 14px
  section-gap: 24px
  tile-height: 86px
  row-height: 68px
  cta-height: 56px
  tab-height: 64px
  camera-button: 64px
---

# Design System: Frond Bracket (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

Frond Bracket feels like a bright greenhouse on an overcast morning. The top third of every screen is washed in a pale mint mist (`#E4F0EA`) that dissolves into a near-white canvas (`#F5F8F6`). Below it sit plain white cards with a low 12pt radius and a soft, green-tinted shadow.

Type is a single rounded geometric sans (SF Pro Rounded) in **deep forest ink** (`#2E4A3B`), never black. Section heads are grey-green and quieter than the content. One **leaf green** (`#35A862`) marks everything live: the selected tab, the highlighted tile label, tags, the CTA.

The signature motif is the **viewfinder bracket**: four short rounded corner strokes that frame a glyph (on the identify tiles) or an entire plant (on the result screen), sometimes with a thin scan line or a translucent green square. The second signature is the bottom chrome: a **frosted tab capsule** with a white pill riding under the selected item, and a **separate round camera button** to its right, both floating over scrolling content.

**Key Characteristics:**
- Mint mist `#E4F0EA` → canvas `#F5F8F6` wash; header has no background of its own
- Forest ink `#2E4A3B` for all text, rounded sans, semibold by default
- White cards, 12–14pt radius, shadow `ink 7% / r10 / y3`, no border
- Viewfinder bracket: 2pt round-cap corner strokes framing an icon or plant
- Illustrated scene cards with a bottom scrim and a green corner tag
- Floating frosted tab capsule (64pt) + detached 64pt camera circle

## 2. Color Palette & Roles

### Ink
- **Ink** `#2E4A3B`: titles, tile labels, body copy, bracket strokes, camera glyph.
- **Secondary** `#74857B`: section heads, subtitles, chevrons, unselected tab items.
- **Tertiary** `#A9B5AE`: placeholders, timestamps, inactive strip tabs, empty checkboxes.

### Surfaces
- **Mist top** `#E4F0EA` → **Canvas** `#F5F8F6`: the only background, as a gradient from top to mid-screen.
- **Surface** `#FFFFFF`: cards, selected tab pill, round icon buttons.
- **Well** `#E8EEEA`: search field, ring track, bar tracks.
- **Hairline** `#DFE6E1` (0.5pt): header rule, row separators, icon-button rings.

### Greens
- **Green** `#35A862`: selected state, tags, CTA, ring and bar fills, links.
- **Green deep** `#1F7A47` on **Green soft** `#DDF1E4`: streak capsules, avatar initials, plant thumbnails.
- **Leaf dark / light** `#2F7D4C` / `#58B978`: illustration only, always as a base-to-tip gradient.

### Category tints (icon + 14% tint disc only)
- **Coral** `#E2474F`: "New" tag, favourite heart, caution chip.
- **Amber** `#EFB03A`: sun and light. **Sky** `#5AA9D6`: water and humidity. **Clay** `#D98A5F`: décor and temperature.

Green fills carry only ≥12pt semibold white labels; Secondary is for supporting text only.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Use |
|---|---|---|---|---|
| Display | SF Pro Rounded | 29pt | 700 | Species name on the result screen |
| Figure | SF Pro Rounded | 34 / 24pt | 700 | Ring score, mini-stat values |
| Nav Title | SF Pro Rounded | 21pt | 600 | Centred screen title |
| Section | SF Pro Rounded | 18pt | 600 | Group heads, in Secondary |
| Tile Title | SF Pro Rounded | 17pt | 600 | Two-line "Identify / Plants" labels, article titles |
| Row / Button | SF Pro Rounded | 15–17pt | 600 | Tool rows, task names, CTA label |
| Body / Meta | SF Pro Rounded | 15.5 / 13.5pt | 400 | Copy (+3pt line spacing), subtitles, timestamps |
| Tag / Tab | SF Pro Rounded | 12 / 10.5pt | 600 | Corner tags, tab labels |
| Latin | SF Pro Rounded Italic | 12.5–15pt | 400 | Botanical names, always italic |

Principles: Title Case for headings and tile labels; sentence case for descriptions. Section heads are greyer than the things they introduce. No all-caps, no tracking tricks, no serif.

## 4. Component & Surface Craft

- **Identify tile**: white card, 86pt tall, 12pt radius. Left: 40pt bracket (2pt ink stroke, 8pt arms, 5pt corner radius) around an 18pt tinted glyph with a 1.5pt scan line through it. Right: two-line label.
- **Tool row**: white card, 68pt tall; 42pt tinted disc icon, title + subtitle, optional coral "New" tag, chevron.
- **Story / article card**: illustrated scene, 10pt radius, no shadow. Bottom scrim (black 0 → 60%, starting just above mid-height), white semibold title bottom-left, Green tag top-left 10pt in. Story cards are 172pt squares in a horizontal rail; article cards are full width × 232pt.
- **Tab capsule**: frosted material + 55% white, white 0.8pt rim, shadow `ink 12% / r18 / y8`; four 56pt items; selected item sits on a white capsule and turns Green. The camera button is a matching 64pt circle, 10pt to the right.
- **Underline tab strip**: Tertiary text tabs; active is Green with a 2pt underline.
- **CTA**: Green full capsule, 56pt, white label + leading glyph, shadow `green 38% / r12 / y6`.

## 5. Layout, Spacing & Rhythm

- Screen margin 20pt; grid and row gaps 10pt; stacked cards 14pt; section gap 24pt with the title 12pt above its content. On the detail screen the gap before the below-the-fold section is 36pt, so its heading starts fully under the pinned CTA rather than ghosting through the fade. Sparklines inset their end dot 4pt so it is never clipped.
- Home order: weather line → search → story rail → 2×2 identify grid → tool rows.
- Scrolling content runs underneath the floating tab capsule; keep 130pt of bottom padding.

## 6. Data, Media & Interactive States

- **Health ring**: 11pt stroke, Well track, leaf-light → green gradient, round cap; bold figure plus a small lowercase state word in the centre.
- **Week bars**: 22pt capsule columns on Well tracks; past days Green 38%, today full gradient with a white drop glyph and a Green bold weekday letter.
- **Illustration**: plants are drawn in Canvas — gradient leaves with a pale midrib, a cream pot with a rim, an ellipse ground shadow. No photography, no emoji.

## 7. Do's & Don'ts

**Do**
- Frame the subject: use the bracket wherever identification is the action or the result.
- Keep text forest green and section heads quieter than content.
- Let the tab capsule and camera button float over content with a visible soft shadow.

**Don't**
- Don't use pure black text, grey canvases, or a solid navigation bar.
- Don't spread Green across large panels; it is for state, tags and one CTA.
- Don't add borders to cards or heavy drop shadows; the shadow stays at 7% ink.
- Don't merge the camera button into the tab capsule.
