# Exercise 11 - Decomposition into Parallel and Perpendicular Components

## Problem Statement

Decompose $u=(3,4)$ into components parallel and perpendicular to $v=(1,2)$. Check
```math
u=u_{\parallel}+u_{\perp},\qquad u_{\perp}\cdot v=0.
```
Explain why these are two independent checks of correctness.

## Theoretical Background and Concepts

Use the projection formula to find the parallel component. The perpendicular component is the original vector minus that projection.

## Step-by-Step Solution

```math
u\cdot v=3(1)+4(2)=11,\qquad v\cdot v=1+4=5.
```

```math
u_\parallel=\frac{11}{5}(1,2)=(11/5,22/5),\qquad u_\perp=(3,4)-u_\parallel=(4/5,-2/5).
```

## Verification and Consistency Checks

Reconstruction gives $(11/5+4/5,22/5-2/5)=(3,4)$. Orthogonality gives $(4/5)(1)+(-2/5)(2)=0$. The first check verifies the sum; the second verifies the direction of the remainder. One does not imply the other.
