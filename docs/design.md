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

## Findings for the redesign

- **Long expressions are mostly hidden.** Expression rows are single-line
  inputs that scroll sideways. In the supply-and-demand example the two
  inequality rows are about 480 and 500 px wide in a 281 px field, so the
  restriction in braces can't be seen. The row component needs to show the
  whole expression, for example by wrapping.
- **The slider doesn't capture.** The native range input comes through as a
  plain bar, so the slider is drawn fresh in Figma.
