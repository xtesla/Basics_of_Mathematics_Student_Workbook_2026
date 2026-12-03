# Exercise 2. Different Growth Rates

## Problem Statement

Compute

```math
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
```

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Theoretical Background and Concepts

For positive large arguments, compare polynomial degrees by dividing by the largest relevant power. A larger denominator degree gives zero; a larger numerator degree gives unbounded magnitude, with sign determined by leading coefficients.

## Step-by-Step Solution

For the first sequence, divide by n²:

```math
\frac{3n+1}{n^2+4}=\frac{3/n+1/n^2}{1+4/n^2}\longrightarrow0.
```

For the second, separate one factor n:

```math
\frac{2n^3-n}{5n^2+1}=n\frac{2-1/n^2}{5+1/n^2}.
```

The second factor tends to 2/5>0, while n→∞, so this sequence tends to +∞. Equal numerator and denominator degrees would instead give the ratio of leading coefficients.

## Verification and Consistency Checks

The first sequence satisfies 0<(3n+1)/(n²+4)≤4/n for n≥1, so squeezing confirms zero. For the second, when n≥1, 2n³−n≥n³ and 5n²+1≤6n². Hence the quotient is at least n/6→∞, confirming divergence to +∞.
