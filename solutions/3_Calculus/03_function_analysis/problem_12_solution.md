# Problem 12. A Function with an Absolute Value

## Problem Statement

Analyze

```math
f(x)=|x^2-4|.
```

First sketch $x^2-4$, then explain the effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

## Theoretical Background and Concepts

Absolute value reflects the negative part of a graph across the x-axis. At a simple zero of the inside function, this can create a corner where the derivative does not exist.

## Step-by-Step Solution

First sketch q(x)=x²−4: an upward parabola with vertex (0,−4) and zeros ±2. Reflect its part below the x-axis upward:

```math
f(x)=\begin{cases}x^2-4,&|x|\ge2,\\4-x^2,&|x|<2.\end{cases}
```

The domain is ℝ and the graph is even. For |x|>2, f'=2x; for |x|<2, f'=−2x. Hence f decreases on (−∞,−2), increases on (−2,0), decreases on (0,2), and increases on (2,∞). The points (±2,0) are global minima; (0,4) is a local maximum.

At −2 the left and right slopes are −4 and 4. At 2 they are −4 and 4. These unequal one-sided slopes prove that the derivative does not exist at either point. Geometrically, reflection creates sharp corners.
```text
 q(x):       \       /       f(x):      \    /\    /
              \_____/                    \__/  \__/
 vertex (0,-4), zeros +/-2         minima +/-2, peak (0,4)
```
The middle of f is concave down; its two outer parts are convex.

## Verification and Consistency Checks

At x=0, f=|−4|=4; at ±2, f=0; at ±3, f=5. These values check the reflection and turning points. At the corners the function is continuous because both pieces give 0, but the distinct slopes prevent differentiability.
