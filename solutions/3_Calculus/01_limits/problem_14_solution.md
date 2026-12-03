# Exercise 14. A $0/0$ Limit with Trigonometry

## Problem Statement

Compute

```math
\lim_{x\to0}\frac{1-\cos x}{x^2}.
```

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

## Theoretical Background and Concepts

The identity 1−cos x=2 sin²(x/2) converts the expression into the square of a fundamental sine ratio. No l'Hôpital rule is needed.

## Step-by-Step Solution

For x≠0:

```math
\frac{1-\cos x}{x^2}=\frac{2\sin^2(x/2)}{x^2}=\frac12\left(\frac{\sin(x/2)}{x/2}\right)^2.
```

As x→0 the ratio in parentheses tends to 1, so the limit is 1/2.

## Verification and Consistency Checks

A second identity gives

```math
\frac{1-\cos x}{x^2}=\frac{(\sin x/x)^2}{1+\cos x}\longrightarrow\frac{1}{2}.
```

This agrees with the first route. The expression is nonnegative on either side of zero, consistent with the positive limit.
