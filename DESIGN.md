---
version: alpha
name: Ink and Teal
description: >-
  The shared theme of Kontext Machine: the brand site and the km-agent console.
  White paper, near-black ink and one deep teal, set in a strict Swiss style.
colors:
  primary: "#00594e"
  light:
    background: "#ffffff"
    surface: "#ffffff"
    sidebar: "#f2f4f3"
    tile: "#f2f4f3"
    track: "#e4e8e6"
    active: "#dfe9e6"
    rule: "#0a0a0a"
    hairline: "#d0d6d4"
    field-border: "#5c6663"
    axis: "#5c6663"
    text: "#0a0a0a"
    text-muted: "#4a5250"
    primary: "#00594e"
    on-primary: "#ffffff"
    danger: "#b3261e"
    on-danger: "#ffffff"
    series-1: "#00332d"
    series-2: "#d9480f"
    series-3: "#6b4f00"
    chip-consult-bg: "#00594e"
    chip-consult-text: "#ffffff"
    chip-development-bg: "#0a0a0a"
    chip-development-text: "#ffffff"
  dark:
    background: "#0a0f0f"
    surface: "#111818"
    sidebar: "#050808"
    tile: "#151d1d"
    track: "#050808"
    active: "#1c2a29"
    rule: "#f5f7f6"
    hairline: "#2a3433"
    field-border: "#8a9895"
    axis: "#8a9895"
    text: "#f5f7f6"
    text-muted: "#b4c0bd"
    primary: "#3fd4b8"
    on-primary: "#0a0f0f"
    danger: "#ff8a7a"
    on-danger: "#0a0f0f"
    series-1: "#3fd4b8"
    series-2: "#e8590c"
    series-3: "#f5f7f6"
    chip-consult-bg: "#3fd4b8"
    chip-consult-text: "#0a0f0f"
    chip-development-bg: "#f5f7f6"
    chip-development-text: "#0a0f0f"
typography:
  display:
    fontFamily: "Inter Tight, Pretendard, Noto Sans KR, sans-serif"
    fontSize: 88px
    fontWeight: 800
    lineHeight: 1
    letterSpacing: -0.03em
  title:
    fontFamily: "Inter Tight, Pretendard, Noto Sans KR, sans-serif"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 1.1
    letterSpacing: -0.02em
  heading:
    fontFamily: "Inter, Pretendard, Noto Sans KR, system-ui, sans-serif"
    fontSize: 17px
    fontWeight: 600
    lineHeight: 1.4
  list-item:
    fontFamily: "Inter, Pretendard, Noto Sans KR, system-ui, sans-serif"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: -0.01em
  metric:
    fontFamily: "Inter Tight, Pretendard, Noto Sans KR, sans-serif"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 1.1
    fontFeature: "tnum"
  body:
    fontFamily: "Inter, Pretendard, Noto Sans KR, system-ui, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
  body-small:
    fontFamily: "Inter, Pretendard, Noto Sans KR, system-ui, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.45
  label:
    fontFamily: "Inter, Pretendard, Noto Sans KR, system-ui, sans-serif"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.3
rounded:
  none: 0px
  sm: 2px
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  xxl: 32px
  xxxl: 48px
components:
  sidebar:
    backgroundColor: "{colors.light.sidebar}"
    textColor: "{colors.light.text}"
    padding: 20px
  sidebar-link-active:
    backgroundColor: "{colors.light.active}"
    textColor: "{colors.light.text}"
    rounded: "{rounded.none}"
  tile:
    backgroundColor: "{colors.light.tile}"
    textColor: "{colors.light.text}"
    rounded: "{rounded.none}"
    padding: 16px
  tile-label:
    textColor: "{colors.light.text-muted}"
    typography: "{typography.label}"
  tile-value:
    textColor: "{colors.light.text}"
    typography: "{typography.metric}"
  panel:
    backgroundColor: "{colors.light.surface}"
    rounded: "{rounded.none}"
    padding: 16px
  button-primary:
    backgroundColor: "{colors.light.primary}"
    textColor: "{colors.light.on-primary}"
    rounded: "{rounded.sm}"
    height: 44px
    padding: 0 18px
  button-danger:
    backgroundColor: "{colors.light.danger}"
    textColor: "{colors.light.on-danger}"
    rounded: "{rounded.sm}"
    height: 44px
  button-secondary:
    backgroundColor: "{colors.light.track}"
    textColor: "{colors.light.primary}"
    rounded: "{rounded.sm}"
    height: 44px
  text-field:
    backgroundColor: "{colors.light.background}"
    textColor: "{colors.light.text}"
    rounded: "{rounded.sm}"
    height: 44px
    padding: 0 12px
  segmented-control:
    backgroundColor: "{colors.light.track}"
    rounded: "{rounded.sm}"
  segmented-control-selected:
    backgroundColor: "{colors.light.primary}"
    textColor: "{colors.light.on-primary}"
    rounded: "{rounded.sm}"
  chip-consult:
    backgroundColor: "{colors.light.chip-consult-bg}"
    textColor: "{colors.light.chip-consult-text}"
    rounded: "{rounded.sm}"
    typography: "{typography.label}"
  chip-development:
    backgroundColor: "{colors.light.chip-development-bg}"
    textColor: "{colors.light.chip-development-text}"
    rounded: "{rounded.sm}"
    typography: "{typography.label}"
  table:
    textColor: "{colors.light.text}"
    rounded: "{rounded.none}"
    typography: "{typography.body}"
  ruled-list:
    textColor: "{colors.light.text}"
    typography: "{typography.list-item}"
  ruled-list-rule:
    backgroundColor: "{colors.light.rule}"
    height: 2px
  ruled-list-row-hover:
    backgroundColor: "{colors.light.primary}"
    textColor: "{colors.light.on-primary}"
  divider:
    backgroundColor: "{colors.light.rule}"
    height: 2px
  hairline:
    backgroundColor: "{colors.light.hairline}"
    height: 1px
  field-outline:
    backgroundColor: "{colors.light.field-border}"
    height: 1px
  chart-axis:
    backgroundColor: "{colors.light.axis}"
    height: 1px
  chart-series-1:
    backgroundColor: "{colors.light.series-1}"
  chart-series-2:
    backgroundColor: "{colors.light.series-2}"
  chart-series-3:
    backgroundColor: "{colors.light.series-3}"
  page:
    backgroundColor: "{colors.light.background}"
    textColor: "{colors.light.text}"
    typography: "{typography.body}"
  sidebar-dark:
    backgroundColor: "{colors.dark.sidebar}"
    textColor: "{colors.dark.text}"
    padding: 20px
  sidebar-link-active-dark:
    backgroundColor: "{colors.dark.active}"
    textColor: "{colors.dark.text}"
    rounded: "{rounded.none}"
  tile-dark:
    backgroundColor: "{colors.dark.tile}"
    textColor: "{colors.dark.text}"
    rounded: "{rounded.none}"
    padding: 16px
  tile-label-dark:
    textColor: "{colors.dark.text-muted}"
    typography: "{typography.label}"
  tile-value-dark:
    textColor: "{colors.dark.text}"
    typography: "{typography.metric}"
  panel-dark:
    backgroundColor: "{colors.dark.surface}"
    rounded: "{rounded.none}"
    padding: 16px
  button-primary-dark:
    backgroundColor: "{colors.dark.primary}"
    textColor: "{colors.dark.on-primary}"
    rounded: "{rounded.sm}"
    height: 44px
    padding: 0 18px
  button-danger-dark:
    backgroundColor: "{colors.dark.danger}"
    textColor: "{colors.dark.on-danger}"
    rounded: "{rounded.sm}"
    height: 44px
  button-secondary-dark:
    backgroundColor: "{colors.dark.track}"
    textColor: "{colors.dark.primary}"
    rounded: "{rounded.sm}"
    height: 44px
  text-field-dark:
    backgroundColor: "{colors.dark.background}"
    textColor: "{colors.dark.text}"
    rounded: "{rounded.sm}"
    height: 44px
    padding: 0 12px
  segmented-control-dark:
    backgroundColor: "{colors.dark.track}"
    rounded: "{rounded.sm}"
  segmented-control-selected-dark:
    backgroundColor: "{colors.dark.primary}"
    textColor: "{colors.dark.on-primary}"
    rounded: "{rounded.sm}"
  chip-consult-dark:
    backgroundColor: "{colors.dark.chip-consult-bg}"
    textColor: "{colors.dark.chip-consult-text}"
    rounded: "{rounded.sm}"
    typography: "{typography.label}"
  chip-development-dark:
    backgroundColor: "{colors.dark.chip-development-bg}"
    textColor: "{colors.dark.chip-development-text}"
    rounded: "{rounded.sm}"
    typography: "{typography.label}"
  table-dark:
    textColor: "{colors.dark.text}"
    rounded: "{rounded.none}"
    typography: "{typography.body}"
  ruled-list-dark:
    textColor: "{colors.dark.text}"
    typography: "{typography.list-item}"
  ruled-list-rule-dark:
    backgroundColor: "{colors.dark.rule}"
    height: 2px
  ruled-list-row-hover-dark:
    backgroundColor: "{colors.dark.primary}"
    textColor: "{colors.dark.on-primary}"
  divider-dark:
    backgroundColor: "{colors.dark.rule}"
    height: 2px
  hairline-dark:
    backgroundColor: "{colors.dark.hairline}"
    height: 1px
  field-outline-dark:
    backgroundColor: "{colors.dark.field-border}"
    height: 1px
  chart-axis-dark:
    backgroundColor: "{colors.dark.axis}"
    height: 1px
  chart-series-1-dark:
    backgroundColor: "{colors.dark.series-1}"
  chart-series-2-dark:
    backgroundColor: "{colors.dark.series-2}"
  chart-series-3-dark:
    backgroundColor: "{colors.dark.series-3}"
  page-dark:
    backgroundColor: "{colors.dark.background}"
    textColor: "{colors.dark.text}"
    typography: "{typography.body}"
---

# Ink and Teal

## Overview

Ink and Teal is the theme of Kontext Machine. The brand site and the km-agent
console both use it. The theme looks like a Swiss printed page: white paper,
near-black ink and one deep teal. Strong contrast and strict alignment give the
page its character. Colour marks only the action and the data.

Each page follows `prefers-color-scheme`. The light theme is white paper with black
ink. The dark theme is near-black with light ink and a bright teal.

## Colors

`primary` is the deep teal. It marks links, the main action and the selected state.
The light theme uses `#00594e`. The dark theme uses `#3fd4b8`.

- The light ground is pure white (`#ffffff`). The dark ground is near-black
  (`#0a0f0f`).
- Text is near-black (`#0a0a0a`) on white. Text is near-white (`#f5f7f6`) on
  near-black.
- `rule` has the same colour as the text. Thick rules divide the page.
- `hairline` is a quiet line between table rows. It is decoration only.
- `danger` is a strong red. Use it only for Stop and Delete.
- Do not use a pastel colour. A tint is a neutral grey, not a soft hue.

Each text pair passes 4.5:1 in both themes, and most pass 7:1. Chart marks pass
3:1 against the ground and on a tile. The three series also differ in lightness
by at least 1.6:1. So a reader who cannot see hue can still tell them apart.

| Pair | Light | Dark |
| --- | --- | --- |
| `text` on `background` | 19.8:1 | 17.9:1 |
| `text-muted` on `background` | 8.0:1 | 10.3:1 |
| `primary` on `background` | 8.3:1 | 10.4:1 |
| `on-primary` on `primary` | 8.3:1 | 10.4:1 |
| `on-danger` on `danger` | 6.5:1 | 8.4:1 |
| `field-border` on `background` | 5.9:1 | 6.4:1 |

| Series | Use | Light | Dark |
| --- | --- | --- | --- |
| 1 | Consult, or the first series of a chart | darkest: deep teal | middle: bright teal |
| 2 | Development, or the second series | lightest: signal orange | darkest: signal orange |
| 3 | a third series | middle: dark ochre | lightest: near-white |

## Typography

The brand name, page titles and metrics use Inter Tight at weight 800. Set them
large, tight and in one colour. Body text, labels, tables and controls use Inter.
Pretendard and Noto Sans KR are the fallbacks for Korean text.

Use sentence case for labels. Do not use all capitals or wide letter spacing.

Numbers use tabular figures, so columns of hours line up.

## Layout

Put the content on a strict left edge. Content is 960px wide or less on the brand
site. The console has a sidebar of 14rem and a fluid content area with 32px side
padding. At phone width, the sidebar moves above the content, and the side padding
becomes 16px.

Groups use flex or grid with a `gap` from the spacing scale. The tile row is an
`auto-fill` grid of columns of 12rem or more.

## Elevation & Depth

The theme is flat. Do not use a shadow or a gradient. Rules and tone separate the
surfaces.

## Shapes

Tiles, panels, tables and the sidebar link have square corners. Buttons, text
fields, chips and segmented controls use 2px corners.

## Motion & Micro-interaction

Motion is short and exact. Use 120ms `ease-out` for a hover and a press. Use 240ms
`ease-in-out` for a panel that opens. Never animate a number that a person reads,
such as the timer. Turn motion off under `prefers-reduced-motion`.

## Voice & Content Strategy

Labels are short and plain. Durations show as `H:MM`. Each day is an Asia/Seoul
day, and a page that shows days says so once. Messages state what happened and
what to do next, in ASD-STE100 style.

## Components

- **Ruled list**: a list of links between `ruled-list-rule` lines of 2px. Each row
  holds a name and a short detail in `primary`. A row can also hold a one-line
  description under the name, in `text-muted`. On hover or focus, the row takes
  the `primary` fill and the `on-primary` text. The brand site lists its services
  this way.
- **Language link**: the language choice at the top right of each brand site page.
  It shows `English` and `한국어`. The current language is in `text` at weight
  600. The other language is a link in `primary`. Each link is at least 44px high.
- **Sidebar**: the service list of the console. The current page uses
  `sidebar-link-active`.
- **Tile**: one metric, with `tile-label` above `tile-value`.
- **Panel**: the timer bar. It holds the note field, the project select, the task
  control, the billable check box, the clock and the Start or Stop button.
- **Buttons**: `button-primary` for Start and Save, `button-danger` for Stop and
  Delete, and `button-secondary` for Cancel and Add entry. Each button is at least
  44px high.
- **Segmented control**: the task choice and the report range. The selected
  segment uses `segmented-control-selected`.
- **Chip**: the task of an entry. Consult and Development each have a chip.
- **Table**: the entries and the report rows. A `hairline` divides the rows. A
  wide table scrolls inside its box.

Each component has a `-dark` variant with the `dark` colours, for example `tile-dark`.

## Do's and Don'ts

- Do keep text near-black on white, or near-white on near-black.
- Do use teal only for links, the main action, the selected state and data.
- Do divide the page with thick rules in the ink colour.
- Do tell series apart by lightness as well as hue.
- Do not use a pastel colour, a gradient, a texture or a shadow.
- Do not use all capitals or wide letter spacing in a label.
- Do not use an emoji as an icon.
