# Problem 10. Complete Function Analysis

## Problem Statement

Perform a complete analysis of

```math
f(x)=\frac{x}{x^2+1}.
```

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

## Theoretical Background and Concepts

A complete analysis combines domain, symmetry, zeros, limits, derivative signs and curvature. Use positive denominators to simplify sign charts, and verify curvature changes before naming inflection points.

## Step-by-Step Solution

The domain is ℝ because x²+1>0. The function is odd, f(−x)=−f(x), and its only zero is (0,0). Its sign is the sign of x. At both infinities, divide by x² to obtain f=(1/x)/(1+1/x²)→0. Thus y=0 is a horizontal asymptote; there are no vertical asymptotes.

The first derivative is

```math
f'(x)=\frac{(x^2+1)-2x^2}{(x^2+1)^2}=\frac{1-x^2}{(x^2+1)^2}.
```

It is negative for |x|>1 and positive for |x|<1. So f decreases on (−∞,−1), increases on (−1,1), then decreases on (1,∞). It has a global minimum (−1,−1/2) and global maximum (1,1/2).

Differentiate again:

```math
f''(x)=\frac{-2x(x^2+1)-4x(1-x^2)}{(x^2+1)^3}=\frac{2x(x^2-3)}{(x^2+1)^3}.
```

Its signs on intervals cut by −√3,0,√3 are −,+,−,+. Thus f is concave on (−∞,−√3) and (0,√3), and convex on (−√3,0) and (√3,∞). Inflection points are (−√3,−√3/4),(0,0),(√3,√3/4).
```text
 y                    max (1,1/2)
                      .--*--.
 0  --..-----------o-/-------'....----> x
        '--*----' (0,0)
        min (-1,-1/2)
 tails tend to y=0; inflections at x=-sqrt(3),0,sqrt(3)
```
The range is [−1/2,1/2].

## Verification and Consistency Checks

The inequalities (x−1)²≥0 and (x+1)²≥0 imply −1/2≤x/(x²+1)≤1/2, confirming both global extrema. Substituting x=−2,−1/2,1/2,2 in f'' gives signs −,+,−,+, confirming the four curvature intervals. The derivative is even and f'' odd, consistent with f being odd.
