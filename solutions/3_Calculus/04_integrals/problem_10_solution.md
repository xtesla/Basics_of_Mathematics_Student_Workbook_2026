# Problem 10. Definite Integral and Checking the Result

## Problem Statement

Before carrying out the exact calculation, estimate the possible range of values of the integral

```math
\int_0^2(x^2+1)\,dx,
```

using

```math
1\le x^2+1\le5
```

on $[0,2]$. Only then compute the integral exactly, compare the result with the earlier estimate, and explain what type of computational error such a check can detect.

## Theoretical Background and Concepts

If m≤f≤M on an interval of length L, then mL≤∫f≤ML. This supplies a useful range before using an antiderivative.

## Step-by-Step Solution

First estimate using the given bounds and interval length 2:

```math
2=1\cdot2\le\int_0^2(x^2+1)\,dx\le5\cdot2=10.
```

Now calculate exactly:

```math
\int_0^2(x^2+1)\,dx=\left[\frac{x^3}{3}+x\right]_0^2=\frac83+2=\frac{14}3\approx4.666667.
```

This lies inside the predicted range. A negative result, a result below 2, or a result above 10 would expose an error such as a sign mistake or a missing factor. Passing the range check alone does not prove exact correctness.

## Verification and Consistency Checks

Differentiating x³/3+x recovers x²+1. Separately, ∫₀²1 dx=2 and ∫₀²x²dx=8/3, whose sum is 14/3. Both the exact decomposition and the initial bounds agree.
