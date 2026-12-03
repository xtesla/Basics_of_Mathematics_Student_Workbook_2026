# Problem 1. Antiderivative and Verification

## Problem Statement

For

```math
f(x)=3x^2-4x+5
```

find one antiderivative $F(x)$. Write the entire family of antiderivatives, verify the result by differentiation, and explain the meaning of the constant $C$.

## Theoretical Background and Concepts

An antiderivative F satisfies F'=f. The power rule for integration is ∫xⁿdx=x^{n+1}/(n+1)+C for n≠−1. Constants differentiate to zero.

## Step-by-Step Solution

Integrate term by term:

```math
\int(3x^2-4x+5)\,dx=3\frac{x^3}{3}-4\frac{x^2}{2}+5x+C=x^3-2x^2+5x+C.
```

One antiderivative is F(x)=x³−2x²+5x (choose C=0). The entire family is x³−2x²+5x+C for any real C. Adding C shifts the graph vertically but leaves the derivative unchanged.

## Verification and Consistency Checks

Differentiate the family:

```math
\frac d{dx}(x^3-2x^2+5x+C)=3x^2-4x+5.
```

If two antiderivatives have the same derivative on ℝ, their difference has derivative zero and is constant by the mean value theorem. Thus the stated family includes all antiderivatives.
