# Exercise 13. Fundamental Trigonometric Limit

## Problem Statement

Using

```math
\lim_{x\to0}\frac{\sin x}{x}=1,
```

compute

```math
\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.
```

In each case, show how you reduce the expression to the fundamental limit.

## Theoretical Background and Concepts

Angles are measured in radians. To use sin u/u→1, rewrite each sine with its full argument in the denominator.

## Step-by-Step Solution

For the first limit:

```math
\frac{\sin5x}{x}=5\frac{\sin5x}{5x}\longrightarrow5.
```

For the second:

```math
\frac{\sin2x}{\sin3x}=\frac{\sin2x}{2x}\frac{3x}{\sin3x}\frac23\longrightarrow1\cdot1\cdot\frac23=\frac23.
```

Near zero and away from zero, sin 3x is nonzero, so the rearrangement is legitimate.

## Verification and Consistency Checks

Both normalizations reduce to the given fundamental limit because 5x, 2x and 3x all tend to zero. The small-angle behavior sin(kx)≈kx predicts 5 and 2/3 as a consistency check; the displayed limit products supply the proof.
