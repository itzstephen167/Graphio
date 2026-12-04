# Graphio

A small graphing calculator in a single HTML file, with no dependencies and no build step.

A web worker turns each expression into polylines that are accurate to a quarter of a pixel. The page only projects those polylines to the screen and strokes them on one canvas.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## What it does

**Graph**

- Explicit curves: `y = sin(x^2)`, `x = y^2`, or just `tan(x)`
- Parametric curves: `(4cos(3t), 4sin(2t))`, with `t` from 0 to 2π
- Implicit curves: `x^3 + y^3 = 6xy`
- Points: `(4, 6)`
- Shaded inequalities: `y < 10 - x`, `2 <= y <= 10 - x`, `x > 3`. A dashed edge means the edge is not included (`<`), a solid one that it is (`<=`)
- Restrictions at the end of any line: `y = 10 - x {0 <= x <= 10}`, `y > x^2 {x < 2} {x > -1}`
- Sliders: any other letter is a parameter. `a = 3` makes a slider, and a line that uses an undefined letter offers to add one
- Zeros, extrema and the intersections of curves are marked; hover a dot for its coordinates
- Drag to pan, scroll to zoom
- "Sample points" draws every vertex the sampler kept

**Economics**

- `Q` and `P` (capitals) can be written for `x` and `y`: `P = 10 - Q`
- The axes can be renamed, for example to Quantity and Price
- Examples → Supply and demand loads a market with a demand-shift slider, shaded consumer and producer surplus, and the equilibrium point:

```
a = 10
P = a - Q {0 <= Q <= a}
P = 2 + 0.5Q {Q >= 0}
2 + (a - 2)/3 <= P <= a - Q {0 <= Q <= (a - 2)/1.5}
2 + 0.5Q <= P <= 2 + (a - 2)/3 {0 <= Q <= (a - 2)/1.5}
((a - 2)/1.5, 2 + (a - 2)/3)
```

**Calculator**

- Evaluates expressions with the same parser as the grapher
- Keypad, result history, and `ans` for the last result
- An expression that contains `x`, `y` or `t` can be sent to the graph
- Slider values can be used in calculations

Supported functions: `sin cos tan asin acos atan sinh cosh tanh sqrt cbrt abs ln log exp floor ceil round sign min max mod atan2`. Constants: `pi`, `tau`, `e`. Implied multiplication works (`2x`, `x(x+1)`, `6xy`). Trigonometry is in radians.

## How the sampling works

- **Explicit:** four samples per pixel. Between neighbours, a midpoint that disagrees with the straight line triggers a bisection search for a jump, and the curve is broken there. Domain edges are found the same way. Points that lie on a straight run are dropped.
- **Parametric:** 300 starting samples, then recursive midpoint subdivision until each piece is flat on screen.
- **Implicit:** a quadtree over the view. A coarse uniform pass finds cells the curve passes through, and only those are split down to a few pixels and contoured. Sign changes caused by a pole rather than a zero are rejected.
- **Inequalities:** one sample per pixel along the axis gives the shaded band; its ends are found by bisection, and each edge is drawn with the explicit sampler.
- **Restrictions** make a function undefined outside the allowed range, so the samplers' own edge search finds the exact end points.
- **Intersections:** for each pair of explicit curves, sign changes in their difference are refined by bisection and kept only where the curves really meet (a pole also flips the sign).

## Tests

```bash
node test-engine.mjs index.html
```

The script pulls the engine out of `index.html` and checks the parser, the samplers and the calculator.

## Not implemented

Shading for inequalities that can't be written with y (or x) alone, such as `x^2 + y^2 < 9`; intersections involving implicit or parametric curves; polar curves; degrees mode; and pinch-to-zoom.

Angles are in radians.
