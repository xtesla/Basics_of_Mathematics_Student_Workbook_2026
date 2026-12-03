# Exercise 12. Exponential Function Limit

## Problem Statement

Compute

```math
\lim_{x\to0}(1+3x)^{1/x}.
```

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

## Theoretical Background and Concepts

The real-variable classical limit is (1+u)^{1/u}→e as u→0 with 1+u>0. Logarithms justify its use from both sides.

## Step-by-Step Solution

For x near 0, 1+3x>0. Set u=3x; then 1/x=3/u and

```math
(1+3x)^{1/x}=\left[(1+u)^{1/u}\right]^3\longrightarrow e^3.
```

The real-variable limit is the same pattern as Exercise 5. To see the two-sided argument, take logarithms:

```math
\ln\left((1+3x)^{1/x}\right)=3\frac{\ln(1+u)}u\longrightarrow3.
```

Exponentiating gives e³.

## Verification and Consistency Checks

By the mean value theorem applied to ln between 1 and 1+u, ln(1+u)/u=1/(1+ξ) for some ξ between 0 and u. It tends to 1 from either side. Thus the transformation is valid for both x→0⁻ and x→0⁺, not only positive x.
