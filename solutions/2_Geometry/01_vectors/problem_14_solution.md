# Exercise 14 - Closest Point on a Line

## Problem Statement

Given a point $P=(4,1)$ and a line through the origin with direction $v=(1,2)$. Using projection, find the closest point on the line, the distance from $P$ to the line, and verify that the appropriate vector is perpendicular to the direction of the line.

## Theoretical Background and Concepts

The closest point on a line through the origin is the orthogonal projection of the point's position vector onto the line direction.

## Step-by-Step Solution

```math
P\cdot v=4(1)+1(2)=6,\quad v\cdot v=1+4=5.
```

```math
Q=\frac65v=(6/5,12/5),\quad P-Q=(14/5,-7/5).
```

The distance is

```math
d=\sqrt{(14/5)^2+(-7/5)^2}=\frac{\sqrt{245}}5=\frac{7\sqrt5}5.
```

## Verification and Consistency Checks

Since $(P-Q)\cdot v=14/5-14/5=0$, the displacement is perpendicular. Also $Q$ is a scalar multiple of $v$, so it is on the line.
