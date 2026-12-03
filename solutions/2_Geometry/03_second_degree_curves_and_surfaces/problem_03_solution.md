# Exercise 3. Ellipse

## Problem Statement

For

```math
\frac{x^2}{25}+\frac{y^2}{9}=1,
```

find the semiaxis lengths, the intercepts with the coordinate axes, and make a sketch. Explain along which axis the ellipse is more stretched and how this is visible in the equation.

## Theoretical Background and Concepts

In x²/a²+y²/b²=1 the semiaxis lengths are a and b. Set one coordinate to zero to find the axis intercepts.

## Step-by-Step Solution

Here a=√25=5 and b=√9=3. With y=0, x²/25=1, so x=±5. With x=0, y²/9=1, so y=±3. The intercepts are (±5,0) and (0,±3). The ellipse is stretched along the x-axis because 25>9, allowing a larger horizontal displacement.
```text
                 y
              (0,3)
           .----|----.
 (-5,0)---(-----+-----)---(5,0)   x
           '----|----'
              (0,-3)
```
The center is (0,0), and the drawing is symmetric in both axes.

## Verification and Consistency Checks

At (5,0) and (−5,0), 25/25+0=1; at (0,±3), 0+9/9=1. A full parametrization (5 cos t,3 sin t) gives cos²t+sin²t=1, confirming the closed oval and both scales.
