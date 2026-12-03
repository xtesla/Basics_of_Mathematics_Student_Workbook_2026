# Exercise 2. A Line in Space

## Problem Statement

Given

```math
L:(x,y,z)=(2,-1,3)+t(1,2,-2).
```

State a point on the line and its direction vector, check whether $P=(4,3,-1)$ lies on $L$, and find the point corresponding to $t=-1$.

## Theoretical Background and Concepts

In a parametric line p+tv, p is a starting point and v is a direction. A point belongs to the line only if one common parameter satisfies all three coordinates.

## Step-by-Step Solution

Read p=(2,−1,3) and v=(1,2,−2). For P=(4,3,−1), solve the x-coordinate first:

```math
2+t=4\Longrightarrow t=2.
```

At this value, y=−1+2·2=3 and z=3−2·2=−1, so P lies on L. For t=−1:

```math
(x,y,z)=(2-1,-1-2,3+2)=(1,-3,5).
```


## Verification and Consistency Checks

The displacement P−p=(2,4,−4)=2v confirms membership independently. The displacement (1,−3,5)−p=(−1,−2,2)=−v confirms the point for t=−1.
