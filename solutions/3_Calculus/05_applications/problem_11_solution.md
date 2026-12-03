# Problem 11. Volume of a Solid of Revolution

## Problem Statement

The region under the graph

```math
y=\sqrt{x},\qquad x\in[0,4],
```

is rotated about the $x$-axis.

1. Construct the integral describing the volume using the disk method.
2. Compute the volume.
3. Explain where the factor $\pi y^2$ in the integral comes from.

## Theoretical Background and Concepts

Rotating a vertical segment from y=0 to y=f(x) around the x-axis produces a disk of radius f(x). Its area is π[f(x)]²; integrating these areas times thickness dx gives volume.

## Step-by-Step Solution

Here the disk radius is y=√x on 0≤x≤4. Therefore

```math
V=\int_0^4\pi(\sqrt x)^2\,dx=\pi\int_0^4 x\,dx=\pi\left[\frac{x^2}{2}\right]_0^4=8\pi.
```

The volume is 8π cubic units. The factor πy² is the circular cross-section area, not an extra coefficient to memorize: each thin slice is approximately a disk of area πy² and thickness dx.

## Verification and Consistency Checks

The area of a slice grows linearly from 0 at x=0 to 4π at x=4. Its average is 2π, and multiplying by length 4 yields 8π. Units also check: a squared radius contributes square units and dx contributes one more length unit.
