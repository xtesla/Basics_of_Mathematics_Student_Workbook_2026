# Exercise 8. Intersection Point of a Line and a Plane

## Problem Statement

Find the intersection point of

```math
(x,y,z)=(1,0,2)+t(1,2,-1)
```

with the plane $x+y+z=4$. Check the result by substituting it into both descriptions.

## Theoretical Background and Concepts

Substitute a parametric line into the plane equation to find the parameter at intersection. A nonzero coefficient of t gives exactly one intersection.

## Step-by-Step Solution

The line has coordinates x=1+t, y=2t, z=2−t. Substitute:

```math
(1+t)+2t+(2-t)=4\Longrightarrow3+2t=4\Longrightarrow t=\frac12.
```

Therefore the intersection point is

```math
H=\left(\frac32,1,\frac32\right).
```


## Verification and Consistency Checks

The sum 3/2+1+3/2=4 verifies the plane equation. Also H−(1,0,2)=(1/2,1,−1/2)=(1/2)(1,2,−1), verifying the line. The dot product (1,1,1)·(1,2,−1)=2≠0 guarantees uniqueness.
