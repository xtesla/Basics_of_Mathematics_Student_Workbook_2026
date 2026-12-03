# Problem 12. Symmetry, Sign, and Absolute Value

## Problem Statement

Compare

```math
\int_{-2}^{2}x\,dx
```

and

```math
\int_{-2}^{2}|x|\,dx.
```

Before calculating, predict the results from symmetry and a sketch, then carry out the calculation and explain the difference.

## Theoretical Background and Concepts

An odd function on a symmetric interval has integral zero when integrable. Absolute value turns the negative part positive; |x| is even.

## Step-by-Step Solution

Before calculation, the graph of y=x is a line through the origin: its two triangular signed areas cancel. The graph of y=|x| is V-shaped: both triangles lie above the axis.
```text
 y=x                 y=|x|
 y    /               y  \   /
 |   /                |   \ /
 +--/----> x          +----V----> x
   /                       0
 intervals in both sketches: -2 <= x <= 2
```
Calculate:

```math
\int_{-2}^{2}x\,dx=\left[\frac{x^2}{2}\right]_{-2}^{2}=2-2=0.
```

For the absolute value:

```math
\int_{-2}^{2}|x|\,dx=2\int_0^2x\,dx=2\cdot2=4.
```

The first integral measures net signed accumulation; the second measures geometric area.

## Verification and Consistency Checks

Each triangular region has base 2, height 2 and area (1/2)·2·2=2. They cancel in the first integral and add in the second, independently checking 0 and 4.
