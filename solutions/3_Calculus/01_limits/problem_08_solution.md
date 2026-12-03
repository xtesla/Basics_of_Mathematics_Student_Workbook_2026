# Exercise 8. A Square Root in a Function Limit

## Problem Statement

Compute

```math
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
```

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

## Theoretical Background and Concepts

Use the conjugate to replace a square-root difference by a polynomial difference. The resulting cancellation is valid away from the limit point.

## Step-by-Step Solution

For x≥0 and x≠4:

```math
\frac{\sqrt x-2}{x-4}\frac{\sqrt x+2}{\sqrt x+2}=\frac{x-4}{(x-4)(\sqrt x+2)}=\frac1{\sqrt x+2}.
```

The limit is 1/(2+2)=1/4. As in Exercise 3, conjugation removes the troublesome subtraction; here it removes the 0/0 form at a finite point instead of an ∞−∞ form.

## Verification and Consistency Checks

Put x=(2+h)² with h→0 and h≠0. The original ratio becomes h/(4h+h²)=1/(4+h)→1/4. This independent change of variable gives the same answer.
