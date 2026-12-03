# Exercise 3. A Square Root and Removing an Indeterminate Form

## Problem Statement

Compute

```math
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
```

Use the conjugate expression and explain why this transformation removes the difficulty.

## Theoretical Background and Concepts

Multiplying a difference of square roots by its conjugate uses (a−b)(a+b)=a²−b² and removes cancellation between two large terms.

## Step-by-Step Solution

Direct substitution suggests ∞−∞, which does not determine a limit. Rationalize:

```math
\sqrt{n^2+5n}-n=\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n}=\frac{5n}{\sqrt{n^2+5n}+n}.
```

Since n>0, divide by n:

```math
\frac5{\sqrt{1+5/n}+1}\longrightarrow\frac5{1+1}=\frac52.
```

The transformed denominator has a finite nonzero limit, so the indeterminate subtraction is gone.

## Verification and Consistency Checks

Let a=√(1+5/n). The difference from 5/2 is

```math
\frac5{a+1}-\frac52=\frac{5(1-a)}{2(a+1)}=-\frac{25}{2n(a+1)^2}\longrightarrow0.
```

The negative sign also shows the sequence approaches 5/2 from below.
