# Problem 6. Average Value of a Function

## Problem Statement

Compute the average value of the function

```math
f(x)=x^2
```

on the interval $[0,3]$.

Find a point $c\in[0,3]$ for which $f(c)$ is equal to this average value, and interpret the result geometrically.

## Theoretical Background and Concepts

The average value on [a,b] is (1/(b−a))∫ₐᵇ f(x)dx. Geometrically it is the height of a rectangle with the same width and area as the region under the graph.

## Step-by-Step Solution

Calculate the integral and divide by the interval length:

```math
f_{\mathrm{avg}}=\frac13\int_0^3x^2\,dx=\frac13\left[\frac{x^3}{3}\right]_0^3=\frac13\cdot9=3.
```

Solve f(c)=3:

```math
c^2=3\Longrightarrow c=\sqrt3,
```

because only the nonnegative root lies in [0,3]. The rectangle of width 3 and height 3 has area 9, equal to the area under the parabola.

## Verification and Consistency Checks

Substitution gives f(√3)=3, and 0≤√3≤3. The average 3 lies between the minimum f(0)=0 and maximum f(3)=9. The integral mean value theorem guarantees at least one such c; strict increase of x² on [0,3] makes it unique.
