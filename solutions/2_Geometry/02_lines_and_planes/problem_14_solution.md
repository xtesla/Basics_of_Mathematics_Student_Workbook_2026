# Exercise 14. Contrast: Intersection and Parallelism

## Problem Statement

From the point $P=(0,0,1)$, two lines are drawn with direction vectors

```math
v_1=(2,1,-1),\qquad v_2=(2,1,0).
```

For each line, analyze its position relative to the plane $z=0$.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

## Theoretical Background and Concepts

The normal of z=0 is (0,0,1). Its dot product with a direction is the rate of change of z along that line.

## Step-by-Step Solution

The first line is (2t,t,1−t). Its direction has normal dot product −1≠0, so it crosses the plane once:

```math
1-t=0\Longrightarrow t=1\Longrightarrow H=(2,1,0).
```

The second line is (2s,s,1). Its normal dot product is 0, and its starting point has z=1. Therefore it is parallel to the plane with no common points; the constant z-coordinate already proves this without solving an equation.

## Verification and Consistency Checks

H has z=0 and H−P=(2,1,−1)=v₁. Every point on the second line has z=1, which never equals 0. Its direction is nonzero and tangent to the horizontal plane.
