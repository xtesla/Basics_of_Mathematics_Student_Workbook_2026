# Exercise 5. Hyperbola and Asymptotes

## Problem Statement

For

```math
\frac{x^2}{16}-\frac{y^2}{9}=1,
```

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

## Theoretical Background and Concepts

For x²/a²−y²/b²=1 the vertices are (±a,0), and the asymptotes are y=±(b/a)x. They arise by neglecting the constant compared with the growing quadratic terms.

## Step-by-Step Solution

Here a=4 and b=3. Set y=0 to get x²=16, so the x-axis intercepts are (−4,0) and (4,0). The asymptotes are y=±3x/4. Solving for y gives

```math
y=\pm\frac34\sqrt{x^2-16},\qquad |x|\ge4.
```

Thus there are two branches opening left and right:
```text
       y
 \     |     /    asymptotes: y = +/-3x/4
  \ (  |  ) /
---*---+---*-----> x
  -4   0   4
  / (  |  ) \
 /     |     \
```
The vertical distance to the appropriate asymptote tends to zero as |x| grows.

## Verification and Consistency Checks

At (±4,0), 16/16=1. To justify the asymptotic claim rather than only naming lines, compare positive magnitudes:

```math
\frac34\left(|x|-\sqrt{x^2-16}\right)=\frac{12}{|x|+\sqrt{x^2-16}}\longrightarrow0.
```

There is no y-axis intercept because −y²/9 cannot equal 1.
