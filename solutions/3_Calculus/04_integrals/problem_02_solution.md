# Problem 2. Powers, Roots, and the Domain

## Problem Statement

Compute

```math
\int\left(2\sqrt{x}+\frac{3}{x^2}-x^{1/3}\right)\,dx.
```

First rewrite the terms as powers, determine the domain of the original expression, and verify the result by differentiation.

## Theoretical Background and Concepts

Rewrite radicals and reciprocals as powers. The original integrand requires x≥0 for √x and x≠0 for 1/x², so its real domain is (0,∞).

## Step-by-Step Solution

On x>0 the integrand is 2x^{1/2}+3x^{−2}−x^{1/3}. Apply the power rule:

```math
\int(2x^{1/2}+3x^{-2}-x^{1/3})\,dx=\frac43x^{3/2}-3x^{-1}-\frac34x^{4/3}+C.
```

The formula is used on the connected interval (0,∞), matching the original domain.

## Verification and Consistency Checks

Differentiation gives

```math
\frac43\frac32x^{1/2}+3x^{-2}-\frac34\frac43x^{1/3}=2\sqrt x+\frac3{x^2}-x^{1/3}.
```

The negative coefficient of −3/x correctly differentiates to positive 3/x². The exclusion of x=0 remains necessary.
