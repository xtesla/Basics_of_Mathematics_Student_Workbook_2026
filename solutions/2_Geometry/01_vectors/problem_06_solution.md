# Exercise 6 - Projection and Perpendicular Component

## Problem Statement

Find the projection of $u=(4,2)$ onto the direction $v=(1,1)$. Then compute
```math
r=u-\operatorname{proj}_v u
```
and verify that $r\cdot v=0$. Explain this result geometrically.

## Theoretical Background and Concepts

The vector projection onto a nonzero vector $v$ is $\operatorname{proj}_v u=\frac{u\cdot v}{v\cdot v}v$. Subtracting it leaves a perpendicular component.

## Step-by-Step Solution

```math
u\cdot v=4(1)+2(1)=6,\qquad v\cdot v=1^2+1^2=2.
```

```math
\operatorname{proj}_v u=3(1,1)=(3,3),\qquad r=(4,2)-(3,3)=(1,-1).
```

The projection is the component along the line in direction $v$; the remainder is perpendicular to that line.

## Verification and Consistency Checks

$r\cdot v=1(1)+(-1)(1)=0$, and $(3,3)+(1,-1)=(4,2)$.
