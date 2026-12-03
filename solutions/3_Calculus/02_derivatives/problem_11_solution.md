# Problem 11. Derivative from the Definition

## Problem Statement

Using only

```math
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
```

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

## Theoretical Background and Concepts

The derivative is the limit of the difference quotient for h≠0. Algebraic cancellation simplifies the quotient before taking the limit.

## Step-by-Step Solution

Using only the definition:

```math
f'(x)=\lim_{h\to0}\frac{(x+h)^2-x^2}{h}=\lim_{h\to0}\frac{2xh+h^2}{h}=\lim_{h\to0}(2x+h)=2x.
```

The cancellation is valid because h≠0 in the quotient. The limit is used in the final step when h tends to zero. This agrees with the power rule d(x²)/dx=2x.

## Verification and Consistency Checks

The exact difference between the quotient and the proposed derivative is (2x+h)−2x=h. Its absolute value tends to zero, proving the result at every real x.
