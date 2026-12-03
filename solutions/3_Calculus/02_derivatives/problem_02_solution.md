# Problem 2. Powers, Roots, and the Domain

## Problem Statement

For

```math
f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}
```

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

## Theoretical Background and Concepts

Rewrite roots and reciprocal powers before using the power rule. Real square roots require x≥0, and a denominator cannot vanish.

## Step-by-Step Solution

The power form is

```math
f(x)=2x^{1/2}-3x^{-2}+x^{3/2}.
```

The square root requires x≥0; the denominator x² excludes 0. Thus the domain is (0,∞). Differentiate term by term:

```math
f'(x)=2\cdot\frac12x^{-1/2}-3(-2)x^{-3}+\frac32x^{1/2}=\frac1{\sqrt x}+\frac6{x^3}+\frac32\sqrt x.
```

The derivative is defined for every x>0 and nowhere else in the original real domain. Both domains are (0,∞).

## Verification and Consistency Checks

Integrating the three derivative terms by the power rule reconstructs 2x^{1/2}−3x^{−2}+x^{3/2}+C. At x=1, f'(1)=1+6+3/2=17/2>0; every derivative term is positive for x>0. The domain exclusion at 0 remains necessary in both formulas.
