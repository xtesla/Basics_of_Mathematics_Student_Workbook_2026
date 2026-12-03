# Problem 1. Derivative of a Polynomial and the Slope of a Tangent Line

## Problem Statement

For

```math
f(x)=3x^5-2x^3+7x-4
```

find $f'(x)$. Then compute $f'(0)$ and $f'(1)$, determine the signs of the obtained values, and explain what they say about the slope of the tangent line to the graph at these two points.

## Theoretical Background and Concepts

The power rule is d(xⁿ)/dx=nx^{n−1}. Differentiate a polynomial term by term. The derivative at a point is the tangent slope; a positive value means the tangent rises from left to right.

## Step-by-Step Solution

Apply the power rule and differentiate the constant as zero:

```math
f'(x)=3\cdot5x^4-2\cdot3x^2+7=15x^4-6x^2+7.
```

Evaluate:

```math
f'(0)=7>0,\qquad f'(1)=15-6+7=16>0.
```

Both tangents have positive slope. The tangent at x=1 is steeper than at x=0.

## Verification and Consistency Checks

At x=0, f(0)=−4 and the difference quotient is

```math
\frac{f(h)-f(0)}h=3h^4-2h^2+7\longrightarrow7.
```

At x=1, binomial expansion gives f(1+h)−f(1)=16h+24h²+28h³+15h⁴+3h⁵. Dividing by h and taking the limit gives 16, independently confirming both values.
