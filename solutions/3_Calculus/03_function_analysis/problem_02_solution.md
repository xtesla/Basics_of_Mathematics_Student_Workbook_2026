# Problem 2. A Parabola from the Perspective of the Derivative

## Problem Statement

For $f(x)=x^2-4x+1$, find the minimum using the derivative. Compare the result with the vertex form and explain why both approaches lead to the same point.

## Theoretical Background and Concepts

A quadratic with positive leading coefficient has a minimum where its derivative changes from negative to positive. Completing the square gives an independent geometric check.

## Step-by-Step Solution

Differentiate:

```math
f'(x)=2x-4=0\Longrightarrow x=2.
```

For x<2 the derivative is negative; for x>2 it is positive. Thus the global minimum is at x=2, with f(2)=4−8+1=−3. Completing the square gives

```math
f(x)=x^2-4x+4-3=(x-2)^2-3.
```

Both approaches identify the same vertex (2,−3): the derivative vanishes there, and the nonnegative square is smallest there.

## Verification and Consistency Checks

Since (x−2)²≥0 for every real x, f(x)≥−3, with equality only at 2. Also f''=2>0 confirms a strict minimum. The derivative sign change and the vertex form agree globally.
