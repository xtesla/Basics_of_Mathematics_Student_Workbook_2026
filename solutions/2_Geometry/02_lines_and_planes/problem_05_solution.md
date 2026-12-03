# Exercise 5. Relative Position of Two Lines

## Problem Statement

Analyze the position of

```math
L_1:(x,y,z)=(1,1,0)+t(1,2,1),
```


```math
L_2:(x,y,z)=(2,0,1)+s(0,1,-1).
```

If they intersect, give the intersection point. If not, determine whether they are parallel or skew. Justify the classification.

## Theoretical Background and Concepts

Distinct lines in space are parallel when their directions are proportional. Nonparallel lines either intersect or are skew; solve all three coordinate equations to distinguish them.

## Step-by-Step Solution

The directions (1,2,1) and (0,1,−1) are not proportional: a multiple of the second always has first coordinate zero. Equating points on the lines gives

```math
1+t=2,\qquad1+2t=s,\qquad t=1-s.
```

The first equation forces t=1. The second then forces s=3. But the third would require 1=1−3=−2, a contradiction. Therefore the lines do not intersect and are skew.

## Verification and Consistency Checks

For t=1, L₁ gives (2,3,1); for s=3, L₂ gives (2,3,−2), confirming the unmatched z-coordinate. A separate coplanarity check uses

```math
v_1\times v_2=(-3,1,1),\quad (p_2-p_1)\cdot(v_1\times v_2)=(1,-1,1)\cdot(-3,1,1)=-3\ne0.
```

The nonzero triple product also proves the lines are skew.
