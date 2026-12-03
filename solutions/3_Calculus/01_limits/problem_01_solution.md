# Exercise 1. Dominant Terms in a Sequence

## Problem Statement

Compute

```math
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
```

Explain why the highest-degree terms determine the result.

## Theoretical Background and Concepts

Divide numerator and denominator by the highest power of n. Terms containing 1/n or 1/n² tend to zero; the leading coefficients determine the limit when the degrees match.

## Step-by-Step Solution

Divide by n²:

```math
\frac{4n^2-3n+1}{2n^2+5n-7}=\frac{4-3/n+1/n^2}{2+5/n-7/n^2}.
```

As n→∞, the numerator tends to 4 and the denominator to 2≠0. Therefore the limit is 4/2=2. The lower-degree terms vanish after normalization, explaining the dominance of the quadratic terms.

## Verification and Consistency Checks

Subtract the answer:

```math
\frac{4n^2-3n+1}{2n^2+5n-7}-2=\frac{-13n+15}{2n^2+5n-7}\longrightarrow0.
```

The denominator is positive for integers n>1. The original expression is undefined at n=1, but changing or omitting finitely many initial terms does not affect a limit at infinity.
