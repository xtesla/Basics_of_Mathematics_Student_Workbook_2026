# Problem 4. Substitution as Reversing the Chain Rule

## Problem Statement

Compute

```math
\int 2x(x^2+1)^4\,dx.
```

Before calculating, identify a candidate for the new variable $u$ and show that its derivative appears in the integral. Finally, verify the result by differentiation.

## Theoretical Background and Concepts

Substitution reverses the chain rule: when u=g(x) and g'(x)dx is present, replace it by du.

## Step-by-Step Solution

Choose u=x²+1. Then du=2x dx, exactly the factor outside the fourth power. Thus

```math
\int2x(x^2+1)^4\,dx=\int u^4\,du=\frac{u^5}{5}+C=\frac{(x^2+1)^5}{5}+C.
```


## Verification and Consistency Checks

Differentiate the answer using the chain rule:

```math
\frac d{dx}\frac{(x^2+1)^5}{5}=\frac15\cdot5(x^2+1)^4\cdot2x=2x(x^2+1)^4.
```

This equality holds for all real x, including x=0.
