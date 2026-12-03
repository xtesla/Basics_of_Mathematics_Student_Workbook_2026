# Exercise 7 - Linear Dependence Without Heavy Computation

## Problem Statement

Given
```math
u=(1,2,3),\qquad v=(2,4,6),\qquad w=(0,1,1).
```
Identify a specific relation between $u$ and $v$, decide whether the three vectors can be linearly independent, and explain why no long calculation is needed.

## Theoretical Background and Concepts

Vectors are linearly dependent if a nontrivial linear combination of them equals zero.

## Step-by-Step Solution

Here $v=2u$ because $(2,4,6)=2(1,2,3)$. Therefore

```math
2u-v+0w=(0,0,0).
```

The coefficients $2,-1,0$ are not all zero, so the three vectors are dependent. No determinant is needed because two vectors already point along the same line.

## Verification and Consistency Checks

All three components of $2u-v$ are zero: $2-2=0$, $4-4=0$, $6-6=0$.
