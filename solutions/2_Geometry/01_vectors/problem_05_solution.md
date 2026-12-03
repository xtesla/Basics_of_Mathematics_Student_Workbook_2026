# Exercise 5 - Angle Between Vectors

## Problem Statement

Given $u=(1,1,0)$ and $v=(1,0,1)$:

1. Use the sign of $u\cdot v$ to predict the type of angle.
2. Compute the angle.
3. Compare the result with the prediction.

## Theoretical Background and Concepts

For nonzero vectors, $\cos\theta=(u\cdot v)/(\|u\|\|v\|)$. A positive dot product means an acute angle.

## Step-by-Step Solution

```math
u\cdot v=1(1)+1(0)+0(1)=1>0.
```

The lengths are $\sqrt{1+1+0}=\sqrt2$ and $\sqrt{1+0+1}=\sqrt2$.

```math
\cos\theta=\frac1{\sqrt2\sqrt2}=\frac12,\qquad\theta=60^\circ.
```

## Verification and Consistency Checks

Since $60^\circ$ is between $0^\circ$ and $90^\circ$, the result agrees with the positive dot product.
