# Exercise 5. The Classical Limit Leading to the Number $e$

## Problem Statement

Compute

```math
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
```

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

## Theoretical Background and Concepts

The classical sequence (1+1/n)ⁿ converges to e. One can justify this using logarithms and bounds, rather than relying only on numerical values.

## Step-by-Step Solution

Some values are:

| n | (1+1/n)ⁿ |
|---:|---:|
| 1 | 2.000000 |
| 2 | 2.250000 |
| 10 | 2.593742 |
| 100 | 2.704814 |
| 1000 | 2.716924 |

They suggest e≈2.718282. For a proof, use t/(1+t)≤ln(1+t)≤t for t>0. These bounds follow by bounding 1/(1+s) between 1/(1+t) and 1 while integrating from 0 to t. At t=1/n:

```math
\frac{n}{n+1}\le n\ln(1+1/n)\le1.
```

Both bounds tend to 1. Exponentiating gives the required limit e.

## Verification and Consistency Checks

The logarithm bounds also give e^{n/(n+1)}≤(1+1/n)ⁿ≤e. The interval squeezes to e, supporting the table and providing an argument for every sufficiently large n. A finite table cannot exclude a change in behavior after its last entry.
