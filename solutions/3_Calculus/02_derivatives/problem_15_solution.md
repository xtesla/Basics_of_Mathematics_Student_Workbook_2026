# Problem 15. The Difference Quotient as a Check of the Derivative

## Problem Statement

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

```math
\frac{f(x_0+h)-f(x_0)}h
```

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

## Theoretical Background and Concepts

A finite difference quotient is an average slope. To verify a derivative, show analytically that the quotient converges as h→0, then compare numerical values.

## Step-by-Step Solution

Choose f(x)=x² from Problem 11 and x₀=1. The derivative is f'(x)=2x, so f'(1)=2. For h≠0:

```math
\frac{f(1+h)-f(1)}h=\frac{(1+h)^2-1}h=2+h.
```


| h | Difference quotient |
|---:|---:|
| 1 | 3 |
| 0.1 | 2.1 |
| 0.01 | 2.01 |

These slopes approach the exact value 2 as h decreases.

## Verification and Consistency Checks

The exact error is |(2+h)−2|=|h|, which tends to zero from both signs of h. Thus the limit proof covers all sufficiently small nonzero h. The three positive sample values agree with that proof but alone would not prove the two-sided limit.
