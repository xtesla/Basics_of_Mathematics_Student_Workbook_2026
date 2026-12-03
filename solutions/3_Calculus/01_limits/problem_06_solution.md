# Exercise 6. From a Sequence to a Function — Limit at Infinity

## Problem Statement

Compute

```math
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
```

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

## Theoretical Background and Concepts

The normalization method for polynomial quotients applies to real variables as well as integer indices. A nonzero limiting denominator permits the quotient limit rule.

## Step-by-Step Solution

Divide numerator and denominator by x²:

```math
\frac{3x^2-x+1}{5x^2+4x-2}=\frac{3-1/x+1/x^2}{5+4/x-2/x^2}\longrightarrow\frac35.
```

This is the same method as Exercise 1. A sequence uses integer n, whereas this function is evaluated at all real x in its domain. In both cases, the reciprocal powers tend to zero as the positive argument grows.

## Verification and Consistency Checks

Subtract 3/5 directly:

```math
\frac{3x^2-x+1}{5x^2+4x-2}-\frac35=\frac{-17x+11}{5(5x^2+4x-2)}\longrightarrow0.
```

For x≥1 the denominator is nonzero and positive, so isolated domain restrictions at smaller x do not affect the limit.
