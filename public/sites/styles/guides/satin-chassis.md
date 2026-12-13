---
version: alpha
name: Satin Chassis
description: "A bench-instrument iOS style: a cool satin-silver faceplate machined edge to edge, with exactly one recessed black glass readout window per screen holding the number that matters. Controls are physical — convex knobs with concave dishes, square keys banked in a dark groove, tick-ringed dials and a spun-metal disc with three dark apertures. Silver, black and white only; a single signal-red lamp marks what is live."
colors:
  primary: "#0F1317"
  accent: "#E0352B"
  light:
    faceplate-top: "#E7EEF2"
    faceplate-bottom: "#D3DEE4"
    plate-top: "#F6F9FA"
    plate-bottom: "#DCE5EA"
    keyline-light: "#FFFFFF"
    keyline-dark: "#A9B9C2"
    groove: "#6F808A"
    glass: "#0F1317"
    glass-bezel-top: "#5B6870"
    ink: "#1F272C"
    secondary: "#5D6B74"
    tertiary: "#8C9AA3"
    engrave-drop: "#FFFFFF"
    on-glass: "#FFFFFF"
    on-glass-secondary: "#FFFFFFC7"
    segment-unlit: "#3A4146"
    signal: "#E0352B"
  dark:
    faceplate-top: "#2A3035"
    faceplate-bottom: "#1E2327"
    plate-top: "#3B4349"
    plate-bottom: "#343B41"
    keyline-light: "#4A535A"
    keyline-dark: "#15191C"
    groove: "#121619"
    glass: "#0F1317"
    glass-bezel-top: "#05070A"
    ink: "#E4EBEF"
    secondary: "#A3B0B8"
    tertiary: "#727F88"
    engrave-drop: "#00000066"
    on-glass: "#FFFFFF"
    on-glass-secondary: "#FFFFFFC7"
    segment-unlit: "#3A4146"
    signal: "#E0352B"
typography:
  readout: { fontFamily: SF Pro Display, fontSize: 48px, fontWeight: 500, lineHeight: 1.0, letterSpacing: -1.0px }
  readout-unit: { fontFamily: SF Pro Display, fontSize: 21px, fontWeight: 400, lineHeight: 1.0, letterSpacing: 0px }
  dial-value: { fontFamily: SF Pro Display, fontSize: 25px, fontWeight: 600, lineHeight: 1.1, letterSpacing: -0.3px }
  window-title: { fontFamily: SF Pro Display, fontSize: 22px, fontWeight: 600, lineHeight: 1.15, letterSpacing: -0.3px }
  knob-value: { fontFamily: SF Pro Text, fontSize: 19px, fontWeight: 600, lineHeight: 1.1, letterSpacing: 0px }
  plate-title: { fontFamily: SF Pro Text, fontSize: 17px, fontWeight: 600, lineHeight: 1.2, letterSpacing: -0.2px }
  segment-word: { fontFamily: SF Pro Text, fontSize: 14px, fontWeight: 800, lineHeight: 1.0, letterSpacing: 0.6px }
  key-glyph: { fontFamily: SF Pro Text, fontSize: 15px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0px }
  meta: { fontFamily: SF Pro Text, fontSize: 13px, fontWeight: 400, lineHeight: 1.3, letterSpacing: 0px }
  stamp: { fontFamily: SF Pro Text, fontSize: 11.5px, fontWeight: 500, lineHeight: 1.0, letterSpacing: 0.1px }
  section-stamp: { fontFamily: SF Pro Text, fontSize: 10.5px, fontWeight: 700, lineHeight: 1.0, letterSpacing: 1.15px }
  counter-digit: { fontFamily: SF Pro Rounded, fontSize: 24px, fontWeight: 600, lineHeight: 1.0, letterSpacing: 0px }
rounded:
  segment-box: 3px
  key: 5px
  icon-key: 6px
  plate: 8px
  glass: 9px
  counter: 4px
  knob: 9999px
  lamp: 9999px
spacing:
  margin: 14px
  glass-padding: 18px
  plate-padding: 14px
  plate-gap: 10px
  section-gap: 22px
  plate-height: 60px
  key-size: 58px
  knob-nav: 38px
---

# Design System: Satin Chassis (iOS)

All dimensions are iOS points (front matter writes `px`; 1px = 1pt). Reference device: iPhone 17 Pro, 402pt wide.

## 1. Visual Theme & Atmosphere

The phone becomes a bench instrument. The screen is a cool **satin-silver faceplate** (`#E7EEF2` → `#D3DEE4`, edge to edge); everything is machined into it or raised a hair off it, lit from straight above.

Near the top sits **one black glass readout window** (`#0F1317`, r9) in a bevel dark above, white below. It holds the one number that matters plus lamp-style data: LED ladders, segment boxes, a flip counter. Below: **section knobs** (navigation), raised **list plates**, **banked keys**, ticked **gauges**, and the hero **spun-metal disc** with three black wedges and a tick ring.

Mode: **light-led**; dark swaps the faceplate to graphite, glass unchanged. Colour is silver, black, white, and one **signal red** `#E0352B` that means *live*.

**Key Characteristics:**
- Faceplate gradient, never flat white
- Exactly one glass window per screen, r9, inset bevel
- Plates `#F6F9FA` → `#DCE5EA`, r8, 1pt keyline white → `#A9B9C2`, shadow `#000 14% / r2 / y1`
- 38pt section knobs replace a tab bar; current = darker pressed dish
- 58pt square keys, r5, joined in a `#6F808A` groove; stamp label beneath
- Stamped ink with a 1pt white drop (engraved)
- Red 1–3× per screen, only as live state
- Tabular figures everywhere; readout + 60% white unit

## 2. Color Palette & Roles

### Ink
- **Ink** `#1F272C` (13:1 on faceplate): titles, values, current knob label.
- **Secondary** `#5D6B74` (4.9:1): stamps, metadata, section stamps.
- **Tertiary** `#8C9AA3`: ticks, dial numerals.
- **On glass**: white; captions white 78%; unit white 60%; unlit `#3A4146`; unselected box `#23292E` / `#6B767D`.

### Surfaces
- **Faceplate** gradient (dark: `#2A3035` → `#1E2327`) — the only background.
- **Plate** gradient — rows, keys, icon keys, action bar.
- **Glass** `#0F1317` — readout window and black time chips.
- **Groove** `#6F808A` — channel joining banked keys.

### Accent discipline
- **Signal red** `#E0352B`: 10pt lamp by the live reading, active segment word, meter peak tick, start-key dot, running-row lamp. Never a fill, never destructive, never a chart series.
- Idle row lamp: 7pt `#5D6B74` with inner shadow.

## 3. Typography & Hierarchy

| Role | Font | Size | Weight | Tracking | Use |
|---|---|---|---|---|---|
| Readout | SF Pro Display | 48 | 500 | −1.0 | Live number on glass (46–50) |
| Readout unit | SF Pro Display | 21 | 400 | 0 | White 60%, baseline-aligned |
| Window title | SF Pro Display | 22 | 600 | −0.3 | Name on detail glass |
| Dial value | SF Pro Display | 25 | 600 | −0.3 | Under gauges (19–27) |
| Knob value | SF Pro Text | 19 | 600 | 0 | Under parameter knobs |
| Plate title | SF Pro Text | 17 | 600 | −0.2 | List-plate line 1 |
| Segment word | SF Pro Text | 14 | 800 | +0.6 | Caps stage words on glass |
| Key glyph | SF Pro Text | 15 | 600 | 0 | Keys, time chips |
| Meta | SF Pro Text | 13 | 400 | 0 | Subtitles, captions |
| Stamp | SF Pro Text | 11.5 | 500 | +0.1 | Knob / key labels |
| Section stamp | SF Pro Text | 10.5 | 700 | +11% | `TODAY`, `STAGE`, axis words |
| Counter digit | SF Pro Rounded | 24 | 600 | 0 | Flip-counter wheels |

All numerals `.monospacedDigit()`. Caps only for stamps and segment words. Metadata separator ` · `. **Chinese:** PingFang SC Medium for labels, Semibold for titles; no tracking on CJK; figures stay Latin.

## 4. Component & Surface Craft

- **Glass window**: width − 28pt, r9, 18pt padding; 1pt inner top shadow `#000 60%`, bottom keyline white 70%. 120–175pt tall; ~340pt with a chart.
- **Lamp**: 10pt red circle, 4pt glow at 45%, 10pt right of readout.
- **Segment boxes**: 18×16pt, r3, 3pt gap; selected = white fill, glass label.
- **Section knobs**: 38pt, 3 left + 2 right, stamp 8pt above; 26pt concave dish; current dish `#AEBBC3`, label Ink 600. Below the glass, never at the bottom.
- **List plate**: 60pt, r8, 14pt padding: 7pt lamp · title/meta · glass time chip (54×30, r4, white 15/600).
- **Key bank**: 58×52pt keys, r5, butted in a 2pt groove (outer r7); label 8pt below; banks 16pt apart.
- **Signature disc**: ~300pt, brushed conic silver, three black wedges at 120°, 48pt hub with two screws, engraved stamp; 60-tick ring + black pointer at 12 o'clock.
- **Detail top bar**: 40×30pt icon plates (r6), centred section-stamp title. No system nav bar.
- **Action bar**: plate, 52pt, r8, red dot + Ink label.

## 5. Layout, Spacing & Rhythm

- Margin 14pt; glass 12pt below status bar; knobs 18pt below glass.
- Section stamp 22pt below knobs, 8pt above first plate; plate gap 10pt.
- Key bank or action bar 24pt above the home indicator.
- Parameter knobs: 4 equal columns, 52pt cap + tick arc, stamp above, value 10pt below.
- Leave ≥ 20pt bare metal around the hero; one glass, one hero, one bank per screen; 2pt grid.

## 6. Data, Media & Interactive States

- **LED ladder**: twin columns of 7×3pt dashes, r1.5, 3pt gap; lit white, unlit `#3A4146`; red 10×3pt peak tick.
- **Bar chart**: 7 dash-stacked columns; current day label white 700; red 22×3pt bar over the peak.
- **Profile chart**: 2pt white step line, fill white 12% → 0%, dashed `#3A4146` phase dividers, labels white 12/600, phase stamps below.
- **Gauge**: 136pt plate face, 6pt bezel, ticks 8/4pt, 2.5pt black needle, 12pt hub, value below.
- **Flip counter**: glass tray r4, 26×34pt wheels; last wheel inverted (plate, Ink) as live digit.
- **Pressed**: inverted gradient + 1pt inset, no scale; `.rigid` haptic. **Selected**: darker dish / white box, never tint. **Disabled**: Ink 35%, flat plate. **Empty**: `0` in unlit segments + `NO DATA` stamp.

## 7. Do's & Don'ts

**Do**
- Put the one number that matters in the single glass window.
- Reserve red for live state.
- Engrave labels; keep shadows ≤ 3pt, lit from above.
- Use tabular figures.
- Build controls as physical objects with keylines.

**Don't**
- Never use red as decoration or for destructive actions.
- Never place a second window on one screen.
- Never use coloured keys, flat borderless buttons or pill-shaped buttons.
- Never use pastel fills or shadows deeper than 3pt.
- Never use wood, leather or photographic textures.
- Don't use system tab bars, large titles or grouped lists.
