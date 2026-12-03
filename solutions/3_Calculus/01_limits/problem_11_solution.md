# Exercise 11. An n-th Root

## Problem Statement

Compute

```math
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
```

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

## Theoretical Background and Concepts

For sums of exponentials under an n-th root, factor out the largest exponential. A bounded positive factor raised to 1/n tends to 1.

## Step-by-Step Solution

Factor out 5ⁿ:

```math
\sqrt[n]{5^n+2^n}=5\left(1+\left(\frac25\right)^n\right)^{1/n}.
```

Since 0<(2/5)ⁿ≤1,

```math
1\le\left(1+(2/5)^n\right)^{1/n}\le2^{1/n}.
```

The upper bound tends to 1 because 2^{1/n}=e^{(ln2)/n}→1. Therefore the limit is 5. We factor an exponential inside a root, rather than divide a quotient by a power of n, because the structure is different.

## Verification and Consistency Checks

The exact bounds 5≤(5ⁿ+2ⁿ)^{1/n}≤5·2^{1/n} squeeze to 5. The ratio 2ⁿ/5ⁿ=(2/5)ⁿ→0 explains why the base 5 determines the result.
