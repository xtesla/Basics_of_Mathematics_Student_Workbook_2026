# Problem 4. A Quotient and Domain Control

## Problem Statement

For

```math
f(x)=\frac{x^2+1}{x-1}
```

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq1$ remains important.

## Theoretical Background and Concepts

For u/v, the quotient rule gives (u'v−uv')/v² where v≠0. Algebraic simplification does not add points to the original domain.

## Step-by-Step Solution

The denominator vanishes at x=1, so the domain is ℝ\{1}. Set u=x²+1 and v=x−1. Then

```math
f'(x)=\frac{2x(x-1)-(x^2+1)\cdot1}{(x-1)^2}=\frac{x^2-2x-1}{(x-1)^2},\quad x\ne1.
```

The exclusion remains essential because f itself is undefined there, and its numerator is 2 at x=1, so there is no removable cancellation.

## Verification and Consistency Checks

Polynomial division gives f(x)=x+1+2/(x−1). Differentiating this equivalent form gives

```math
1-\frac2{(x-1)^2}=\frac{(x-1)^2-2}{(x-1)^2}=\frac{x^2-2x-1}{(x-1)^2},
```

which agrees with the quotient rule.
