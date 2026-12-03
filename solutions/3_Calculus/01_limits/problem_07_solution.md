# Exercise 7. Limit at a Point and Canceling a Factor

## Problem Statement

Compute

```math
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
```

Explain why the value of the function at $x=3$ is not needed to compute the limit.

## Theoretical Background and Concepts

A limit depends on values near a point, not at the point itself. Canceling a factor is valid on a punctured neighborhood where that factor is nonzero.

## Step-by-Step Solution

Factor the numerator:

```math
x^2-4x+3=(x-1)(x-3).
```

For x≠3,

```math
\frac{x^2-4x+3}{x-3}=x-1.
```

Thus the limit as x→3 is 3−1=2. The original function is undefined at 3, but nearby it agrees exactly with the continuous function x−1.

## Verification and Consistency Checks

The exact error from the limit is |(x−1)−2|=|x−3|. Given ε>0, taking 0<|x−3|<ε ensures the error is less than ε. This proves the limit without assigning any value at x=3.
