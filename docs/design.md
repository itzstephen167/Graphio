# Design notes

Working notes for the frontend refresh on the `frontend-refresh` branch. The
design lives in Figma; this file records what is there and what was learned.

Figma file: [Graphio](https://www.figma.com/design/dur8TSUd3EpwGqawSH4r6v)

## Captures of the current UI (6 Dec 2026)

The page "Captures (Dec 6)" holds the app as it stood at `fcbc691`, captured
from the running page. Dark is the top row and light the bottom row.

| State | Size |
|---|---|
| Graph tab, default curves | 1024 × 768 |
| Calculator tab | 1024 × 768 |
| Supply-and-demand example | 1024 × 768 |
| Phone layout, default curves | 375 × 812 |

These frames are references for the redesign, not components.

## Capturing the page

Figma's capture script adds a toolbar element,
`#__figma_capture_toolbar_host__`, to `body`. Because `body` is a grid, in the
phone layout (720 px and below) that element takes the second grid row and
pushes the expression list off the bottom of the screen. Hide it before
capturing:

```js
document.getElementById('__figma_capture_toolbar_host__').style.display = 'none';
```

This only happens during capture. The app's own phone layout is fine.

## Variables (6 Dec 2026)

The CSS values in `index.html` are Figma variables in two collections, 51 in
all. Each has a scope, so it only appears in the property pickers where it
applies.

**Color** (28):

- `light/…` and `dark/…` hold the 11 theme colours from `:root` and its
  `prefers-color-scheme: dark` block, grouped as `surface/` (bg, panel,
  paper), `text/` (ink, muted), `border/line`, `chart/` (grid-minor,
  grid-major, axis), `accent` and `error`. Each one's code syntax is its CSS
  variable, such as `var(--bg)`.
- `curve/1` to `curve/6` are the `COLORS` array used for expression rows. They
  are the same in both themes and have no CSS variable yet.

**Size** (23):

| Group | Values |
|---|---|
| `font/family/` | `sans` = SF Pro, `mono` = Roboto Mono |
| `font/size/` | 12, 12_5 (12.5), 13, 14, 15, 16, 17, 18 |
| `font/weight/` | regular 400, semibold 600, bold 700 |
| `space/` | 2, 4, 6, 8, 10, 12, 16 |
| `radius/` | sm 5, md 6, full 9999 |

Things to know:

- **Themes are two groups, not two modes.** The Starter plan allows one mode
  per collection, so a frame can't be switched from light to dark by changing
  its mode. Light frames use `light/…` variables and dark frames use
  `dark/…`. On a paid plan these can become one set of variables with Light
  and Dark modes.
- **Roboto Mono stands in for SF Mono.** The CSS asks for `ui-monospace`,
  which is SF Mono on a Mac, but Figma can't use SF Mono or Menlo. SF Pro
  matches the sans stack (`system-ui`) on a Mac.
- **Line heights are not variables.** The CSS uses ratios (1.3 and 1.4),
  while Figma variables for line height are in pixels. Line heights will be
  set in text styles instead.
- **Variable names can't contain a dot**, so 12.5 px is `font/size/12_5`.

## Findings for the redesign

- **Long expressions are mostly hidden.** Expression rows are single-line
  inputs that scroll sideways. In the supply-and-demand example the two
  inequality rows are about 480 and 500 px wide in a 281 px field, so the
  restriction in braces can't be seen. The row component needs to show the
  whole expression, for example by wrapping.
- **The slider doesn't capture.** The native range input comes through as a
  plain bar, so the slider is drawn fresh in Figma.
