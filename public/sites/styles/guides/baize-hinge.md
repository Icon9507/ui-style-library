---
version: alpha
name: Baize Hinge
description: "A collector's-desk iOS style: every screen opens on deep green baize strewn with ghosted stamps and cancellation rings, then hands over to a clean white sheet with 30pt top corners. White viewfinder brackets frame a perforated, drawn stamp; a cyan beam sweeps it; a white tag with cinnabar numerals states the value. Sage floods the one selected thing, a black capsule is the one action, amber ticks the list."
colors:
  primary: "#0D1412"
  accent: "#58AE99"
  light:
    canvas: "#F5F6F3"
    surface: "#FFFFFF"
    sage: "#58AE99"
    sage-deep: "#2E7F6C"
    sage-wash: "#E4F2EE"
    hairline: "#DFE3E0"
    ink: "#0D1412"
    text: "#27302D"
    secondary: "#6B7673"
    tertiary: "#A2ABA8"
    amber: "#F0A23B"
    cinnabar: "#D3362D"
    paper: "#F3EDDC"
  dark:
    baize: "#0F2A25"
    baize-deep: "#091B18"
    baize-lift: "#1C4038"
    beam: "#6FE8DA"
    glass: "#FFFFFF24"
    glass-line: "#FFFFFF2E"
    ink: "#FFFFFF"
    secondary: "#FFFFFFA8"
    tertiary: "#FFFFFF80"
    ghost-stamp: "#58AE9933"
    cancel-ring: "#FFFFFF29"
typography:
  display: { fontFamily: SF Pro Rounded, fontSize: 31px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.6px }
  figure: { fontFamily: SF Pro Rounded, fontSize: 46px, fontWeight: 700, lineHeight: 1.0, letterSpacing: -1.2px }
  item-title: { fontFamily: SF Pro Rounded, fontSize: 27px, fontWeight: 700, lineHeight: 1.15, letterSpacing: -0.5px }
  section: { fontFamily: SF Pro Rounded, fontSize: 21px, fontWeight: 700, lineHeight: 1.2 }
  row-title: { fontFamily: SF Pro Rounded, fontSize: 16px, fontWeight: 600, lineHeight: 1.25 }
  button: { fontFamily: SF Pro Rounded, fontSize: 17.5px, fontWeight: 600, lineHeight: 1.0 }
  body: { fontFamily: SF Pro, fontSize: 15.5px, fontWeight: 400, lineHeight: 1.35 }
  meta: { fontFamily: SF Pro, fontSize: 13.5px, fontWeight: 400, lineHeight: 1.3 }
  stamp-denom: { fontFamily: New York, fontSize: 15% of stamp width, fontWeight: 700, lineHeight: 1.0 }
rounded:
  sheet: 30px
  hero-foot: 28px
  card: 18px
  banner: 16px
  split-choice: 14px
  thumb: 12px
  price-tag: 11px
  bracket: 16px
  button: 9999px
  search: 9999px
spacing:
  margin: 20px
  card-margin: 18px
  card-padding: 16px
  card-gap: 14px
  section-top: 22px
  button-height: 56px
  search-height: 48px
  scan-fab: 64px
  scan-fab-ring: 78px
  tab-height: 58px
---

# Design System: Baize Hinge (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. The app runs with `.preferredColorScheme(.dark)` so the status bar is white over the baize hero; every sheet and card below it is hard-coded light.

## 1. Visual Theme & Atmosphere

Baize Hinge looks like a dealer's desk at night. The top of every screen is the **baize hero**: a green gradient (`#1C4038` → `#0F2A25` → `#091B18`) with a Canvas layer of tilted ghost stamps (sage 20%, dashed white edges) and faint cancellation rings, pushed back by a radial vignette. It stands in for a photograph and never competes with content.

Against that sits the **specimen**: a stamp drawn entirely in code — cream perforated paper (`#F3EDDC`), a two-tone engraved field, a white keyline, an SF Symbol vignette on a pale medallion, serif origin and denomination. Four **white viewfinder brackets** (4.5pt stroke, 16pt corner radius, round caps) frame it, a **cyan beam** (`#6FE8DA`, 2pt line with a 34pt fading trail) crosses it, and a white **price tag** with cinnabar rounded numerals hangs off the lower-right corner.

Below, the mood flips to daylight. A **white sheet** with 30pt top corners (or a `#F5F6F3` canvas under a hero with 28pt bottom corners) carries rounded-geometric headlines in near-black ink, amber check marks, sage fills and one black capsule button. The contrast between dark desk and clean sheet is the whole personality.

## 2. Color Palette & Roles

### Desk (dark)
- **Baize** `#0F2A25`, **Baize Deep** `#091B18`, **Baize Lift** `#1C4038`: hero gradient, also the tile behind stamp thumbnails in "Recent finds".
- **Beam** `#6FE8DA`: scan line, chart stroke, growth pill fill, verification seal. It lives only on baize.
- **Glass** white 14% with a white 18% 0.5pt line: search capsule, circular nav buttons, period picker.

### Sheet (light)
- **Canvas** `#F5F6F3`: scroll background on feed and stats. **Surface** `#FFFFFF`: sheets, cards, tab bar.
- **Ink** `#0D1412`: headlines, CTA fill, values. **Text** `#27302D`: list copy. **Secondary** `#6B7673`: blurbs. **Tertiary** `#A2ABA8`: metadata, unselected tabs.
- **Hairline** `#DFE3E0`: 0.5pt card borders and row dividers; 1pt on the split choice.

### Accents
- **Sage** `#58AE99` / **Sage Deep** `#2E7F6C`: selected cell, scan button gradient, bars, value card, links. **Sage Wash** `#E4F2EE`: bar tracks, tag fill.
- **Cinnabar** `#D3362D`: prices on the white tag and in find cards, the marker dot on the value range, negative deltas. Never a background.
- **Amber** `#F0A23B`: feature check marks, the banner's small button, the "Faulty" grade segment.
- **Paper** `#F3EDDC`: stamp margins only.

Contrast: Ink on Surface 18.4:1; Secondary on Surface 4.7:1; white on Sage Deep 4.9:1.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Figure | SF Pro Rounded | 46pt | 700 | −1.2 | Album value on baize |
| Display | SF Pro Rounded | 31pt | 700 | −0.6 | Cover headline, centred, two lines |
| Item Title | SF Pro Rounded | 27pt | 700 | −0.5 | Stamp name on detail |
| Section | SF Pro Rounded | 21pt | 700 | 0 | "Recent finds", "Field notes" |
| Row Title | SF Pro Rounded | 16pt | 600 | 0 | Article and holding titles |
| Body | SF Pro | 15.5pt | 400 | 0 | Feature lines |
| Meta | SF Pro | 13.5pt | 400–500 | 0 | Blurbs, sub-labels |
| Stamp lettering | New York | 7–15% of width | 700 | +0.8% | Origin, denomination, year inside artwork |

Principles: rounded for anything named or counted, plain sans for anything explained, serif only inside the stamp. Sentence case throughout.

## 4. Component & Surface Craft

- **Stamp**: aspect 1 : 1.2. Paper `PerforatedRect` with tooth = width / 11 and hole radius 27% of tooth; colour field inset 8.5%; white 55% keyline inset 11.5%; medallion 56% of width at white 13%; symbol 30% of width. Shadow black 28%, radius 6% of width, y 3.5%.
- **Scan stage**: square frame (244pt cover, 196pt detail), stamp at 60% of frame, brackets with 34pt arms, beam 86% of frame wide. Price tag offset +46% x, +22% y, so it hangs off the stamp edge without covering the year.
- **Sheet**: white, 30pt continuous top corners, 20pt side padding, extends under the home indicator. No shadow, no grabber.
- **Split choice**: two equal cells in one 14pt-radius outline. Selected cell is solid Sage with white text and a white-on-Sage-Deep check; the other is white with a 1.5pt tertiary ring. Each cell: title, sub-line, 1pt rule, foot line.
- **Ink button**: 56pt capsule, `#0D1412`, centred white label, trailing glyph pinned 22pt from the right edge.
- **Cards**: white, 18pt radius, 0.5pt hairline, 16pt padding, no shadow. Head row: rounded title left, tertiary note right.
- **Tab bar**: white with a top hairline, fill continuing under the home indicator, two tabs (Home, Album) 48pt tall; selected = Sage Deep, others Tertiary. Centre scan button as described above with a Sage Deep 28% shadow.

## 5. Layout, Spacing & Rhythm

- Side margin 20pt for text, 18pt for cards and rows; card gap 14pt; section heads sit 22pt above and 12pt below.
- Cover and detail: top chrome → scan stage centred in the remaining baize → sheet hugging its content at the bottom. The stage should own at least 36% of screen height.
- Feed and stats: the hero scrolls with content, starts 66pt from the top edge (under the status bar) and ends in 28pt bottom corners; the first card follows 14–16pt later.
- Leave 110–120pt of bottom inset so the raised scan button never covers a row's text.

## 6. Data, Media & Interactive States

- **Value chart** (on baize): 2.5pt Beam line with horizontal-tangent cubic smoothing, Beam 34% → 0% area fill, three dashed white 12% gridlines, white 10pt end point with an 18pt Beam halo. Month labels white 50%.
- **Origin bars**: 10pt capsules on Sage Wash tracks; the leader is Sage Deep, the rest Sage; values right-aligned in rounded semibold.
- **Condition strip**: one 14pt segmented bar (Ink, Sage Deep, Sage, pale sage, Amber) with 3pt gaps and a five-column legend beneath.
- **Value range**: Sage gradient card; 6pt white 26% track, solid white band for this grade's range, 16pt white marker with a cinnabar core.
- **Selected**: flood with Sage (cells) or tint to Sage Deep (tabs). **Pressed**: scale 0.98, no colour change. **Scanning**: beam travels top to bottom over 1.6s, ease-in-out, and the price tag springs in when it lands.

## 7. Do's & Don'ts

**Do**
- Start every screen on baize and end it on white; the hand-off is the brand.
- Draw every stamp with `PerforatedRect`; vary colour, symbol and denomination, never the construction.
- Keep one Sage flood and one black capsule per screen.
- Put money in Cinnabar on white, or in white on baize — nowhere else.

**Don't**
- Don't use photographs, remote images or placeholder picture tiles.
- Don't put Beam cyan on white surfaces or Amber on baize.
- Don't add shadows to cards or sheets; only stamps, the price tag and the scan button cast one.
- Don't square off the brackets or thin them below 4pt — they must read from across the room.
- Don't use system `List`, grouped forms or a large navigation bar.
