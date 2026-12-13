---
version: alpha
name: Solstice Wheel
description: "A night-sky instrument style for iOS: deep navy canvas, one large glowing 24-hour wheel whose rings turn amber for daylight, electric blue for twilight and dark teal for night, a dotted sun path, frosted glass capsules, bold white SF Pro under tracked uppercase eyebrows, one coral upsell pill, and a dusk gradient with a white capsule CTA for sheets."
colors:
  primary: "#F4B63F"
  accent: "#F0483E"
  dark:
    canvas-top: "#121B2E"
    canvas: "#0E1626"
    canvas-deep: "#0A101C"
    glass: "#FFFFFF17"
    glass-stroke: "#FFFFFF24"
    hairline: "#FFFFFF1F"
    ink: "#FFFFFF"
    secondary: "#FFFFFF9E"
    tertiary: "#FFFFFF61"
    day: "#F4B63F"
    day-deep: "#D3982C"
    day-core: "#E39A34"
    sun: "#FFD95A"
    twilight: "#2389CF"
    night: "#123A40"
    night-deep: "#0B282C"
    night-core: "#0F3136"
    coral: "#F0483E"
    dusk-indigo: "#0A1230"
    dusk-violet: "#5E4585"
    dusk-cobalt: "#0B55C4"
    cta-fill: "#FFFFFF"
    cta-ink: "#0B3A8F"
typography:
  title: { fontFamily: SF Pro, fontSize: 30px, fontWeight: 700, lineHeight: 1.1, letterSpacing: -0.3px }
  hero: { fontFamily: SF Pro, fontSize: 31px, fontWeight: 700, lineHeight: 1.12, letterSpacing: -0.4px }
  eyebrow: { fontFamily: SF Pro, fontSize: 14px, fontWeight: 600, lineHeight: 1.2, letterSpacing: 1.6px }
  dial-major: { fontFamily: SF Pro, fontSize: 16px, fontWeight: 700, lineHeight: 1.0 }
  dial-value: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 700, lineHeight: 1.0 }
  row-title: { fontFamily: SF Pro, fontSize: 17px, fontWeight: 700, lineHeight: 1.2 }
  row-body: { fontFamily: SF Pro, fontSize: 15px, fontWeight: 400, lineHeight: 1.3 }
  figure: { fontFamily: SF Pro, fontSize: 22px, fontWeight: 700, lineHeight: 1.0 }
  caption: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0.9px }
  cta: { fontFamily: SF Pro, fontSize: 19px, fontWeight: 600, lineHeight: 1.0 }
  tab: { fontFamily: SF Pro, fontSize: 11px, fontWeight: 700, lineHeight: 1.0 }
rounded:
  tile: 18px
  card: 24px
  capsule: 9999px
  dial: 9999px
spacing:
  margin: 16px
  sheet-margin: 28px
  card-padding: 16px
  row-height: 56px
  control-height: 46px
  cta-height: 54px
  pill-height: 36px
  dial-diameter: 366px
  card-gap: 12px
---

# Design System: Solstice Wheel (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide. Dark only.

## 1. Visual Theme & Atmosphere

Solstice Wheel looks like a brass-and-enamel instrument left out under a night sky. The canvas is a deep navy that falls from `#121B2E` at the top to `#0A101C` at the bottom, with no texture and no cards on the main screen. Everything else is either light (white type, white rims, white dots) or one of three sky colours that only ever appear together: **amber** for daylight, **electric blue** for twilight, **dark teal** for night.

The signature object is **the wheel**: a 366pt disc that nearly spans the screen, built from two concentric 24-hour rings around a solid core. The rings are angular gradients, so day bleeds into twilight into night exactly where sunrise and sunset fall; the wheel rotates so the current time always sits under a glowing white pointer at twelve o'clock. A 3pt white rim with a soft white bloom makes the disc look lit from inside. Labels inside the core follow its curve.

Above the wheel a **dotted sun path** arcs over a faint ridge line. Sheets and onboarding swap navy for a **dusk gradient** (indigo, violet, cobalt) and end in one solid white capsule button.

**Key Characteristics:**
- Navy vertical canvas `#121B2E → #0E1626 → #0A101C`; no surface cards on the hero screen
- One oversized wheel: outer ring `#F4B63F / #2389CF / #123A40`, inner ring one step darker, core `#E39A34` by day or `#0F3136` by night
- Frosted controls: white 9% fill, full capsule, 46pt tall, no visible border
- Tracked uppercase eyebrow over a 30pt bold title, both centred
- Exactly one coral `#F0483E` pill per screen; exactly one white capsule CTA on gradient screens

## 2. Color Palette & Roles

### Sky triad (data colours, never decoration)
- **Day amber** `#F4B63F`: daylight arc on the outer ring, daylight band in charts, progress bars. Inner ring uses `#D3982C`; daytime core uses `#E39A34`.
- **Twilight blue** `#2389CF`: the short transition between day and night on every ring, strip and chart. Deeper `#1B6FAE` on the inner ring and the outer twilight band.
- **Night teal** `#123A40`: night arc; `#0B282C` on the inner ring and chart ground; `#0F3136` for the night core.
- **Sun yellow** `#FFD95A`: sun glyphs, the live sun on the path, the single "now" value in a list.

### Canvas & glass
- **Navy** `#0E1626` is the only flat background. Ridge silhouettes use `#070B14` at 85% fading to clear.
- **Glass** white 9% with a 0.8pt white 14% stroke for cards; controls drop the stroke.
- **Hairline** white 12%, 0.8pt, inset to the text edge.

### Type colours
- **Ink** `#FFFFFF` for titles, numerals, selected tab.
- **Secondary** white 62% for captions and units; **Tertiary** white 38% for inactive axis letters. Unselected tabs sit at 55%.

### Accent discipline
- **Coral** `#F0483E` is reserved for the upsell pill. It never marks data, errors or selection.
- **CTA** is white fill with cobalt ink `#0B3A8F`, used only on dusk-gradient screens.
- Selection on navy is a white capsule or circle with navy ink — never amber.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Title | SF Pro | 30pt | 700 | −0.3 | Current phase or screen name, centred |
| Hero | SF Pro | 31pt | 700 | −0.4 | Two-line onboarding and sheet headline |
| Eyebrow | SF Pro | 14pt | 600 | +1.6 | `LISBON · 4:48 PM · CLEAR`, uppercase with middle dots |
| Dial major | SF Pro | 16pt | 700 | 0 | 12, 3, 6, 9 on the outer ring |
| Row title | SF Pro | 17pt | 700 | 0 | Feature and phase rows |
| Figure | SF Pro | 22pt | 700 | 0 | Stat tile numerals, monospaced digits |
| CTA | SF Pro | 19pt | 600 | 0 | White capsule label |

Principles: one family, weight does the work. Uppercase is for eyebrows, captions and anything printed on the wheel; sentence case elsewhere. Numerals in rows and tiles use `.monospacedDigit()`.

## 4. Component & Surface Craft

- **Wheel**: outer disc at full diameter, inner ring at 80%, core at 58.5% with a 1.2pt white 55% stroke and a soft drop shadow. Numerals sit at 87.5% of the radius and rotate with the disc; sun and moon glyphs sit at 69%. Curved uppercase captions with bold values fill the core.
- **Sun path**: sine arc 50pt tall between two 9pt ringed horizon markers; time labels in 14pt semibold beside each marker; live sun is a 17pt yellow disc with amber glow.
- **Glass card**: 24pt continuous radius, 16pt padding, rows 52–56pt (52pt in the phase list so all six phases clear the CTA, 61pt on onboarding) with a 32pt glyph column.
- **Upsell pill**: 36pt coral capsule, 20pt white disc with a coral glyph, 15pt semibold white label, coral 35% shadow.
- **CTA**: 54pt white capsule, 28pt side margins, black 18% shadow radius 14.

## 5. Layout, Spacing & Rhythm

- Main screen stack, top to bottom: eyebrow, title (8pt gap), page dots (10pt), sun path (128pt), control row, wheel, status line with pill, tab bar. Nothing scrolls.
- The wheel is 366pt on a 402pt screen: 18pt of canvas per side.

## 6. Data, Media & Interactive States

- **Year chart**: teal rounded plot (14pt radius). Three stacked bands share one shape at different paddings: twilight-deep at 55%, twilight blue, then amber. Dashed white 28% gridlines at 6 AM, 12 PM, 6 PM. Today is a 1.6pt white vertical line with two 10pt ringed dots where it meets sunrise and sunset.
- **Day strip**: 26pt capsule filled with the same sky stops laid out linearly, 1.6pt white 85% stroke; a 4×40pt white bar with a white `NOW` tag marks the time.
- **Now state**: row gets a white 7% wash, sun-yellow glyph and time, and an amber `NOW` tag with dark brown text.

## 7. Do's & Don'ts

**Do**
- Let the wheel dominate: one per screen, as large as the width allows on the main screen.
- Always show twilight blue between amber and teal, even if only a sliver.
- Rotate the wheel so the present sits under the pointer; move the disc, not the pointer.

**Don't**
- Don't use amber, blue or teal for buttons, tabs or decoration — they mean day, twilight and night.
- Don't put the dusk gradient behind the wheel screen or navy behind onboarding.
- Don't add a second coral element, and never use coral for warnings.
- Don't use serif or rounded faces, opaque cards, or drop shadows on glass.
