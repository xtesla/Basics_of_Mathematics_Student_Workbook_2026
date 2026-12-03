# Problem 9. A Logarithm and the Chain Rule

## Problem Statement

For

```math
f(x)=\ln(x^2+1)
```

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

## Theoretical Background and Concepts

For ln u, the derivative is u'/u on a domain where u>0. The sign of a fraction with positive denominator is the sign of its numerator.

## Step-by-Step Solution

Since x²+1>0 for all real x, the domain is ℝ. Apply the chain rule:

```math
f'(x)=\frac{1}{x^2+1}\cdot2x=\frac{2x}{x^2+1}.
```

For x<0 the derivative is negative; at x=0 it is zero; for x>0 it is positive. Thus the function decreases toward zero from the left and increases to the right, with a minimum f(0)=ln1=0.

## Verification and Consistency Checks

The original function is even and satisfies ln(x²+1)≥ln1=0, with equality only at x=0. These facts independently confirm symmetry and the minimum. The derivative formula is odd, as expected for the derivative of an even function.
