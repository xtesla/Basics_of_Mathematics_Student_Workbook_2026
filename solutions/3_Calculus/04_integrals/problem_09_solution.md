# Problem 9. Definite Integral and Geometric Area

## Problem Statement

Compute

```math
\int_{-1}^{2}x\,dx.
```

Then separately compute the areas of the parts of the graph below and above the $x$-axis and explain the difference between the definite integral and geometric area.

## Theoretical Background and Concepts

A definite integral is signed accumulation: below-axis contributions are negative. Geometric area adds all pieces positively.

## Step-by-Step Solution

An antiderivative of x is x²/2. Thus

```math
\int_{-1}^{2}x\,dx=\left[\frac{x^2}{2}\right]_{-1}^{2}=2-\frac12=\frac32.
```

Below the axis, on [−1,0], the geometric area is a triangle of base 1 and height 1, hence 1/2. Above the axis, on [0,2], the triangle has base 2 and height 2, hence area 2. Total geometric area is 1/2+2=5/2, while the signed integral is 2−1/2=3/2.

## Verification and Consistency Checks

Splitting the integral gives ∫_{−1}^0 x dx=−1/2 and ∫₀² x dx=2. Their sum is 3/2. Integrating |x| instead yields the positive sum 5/2, verifying the distinction.
