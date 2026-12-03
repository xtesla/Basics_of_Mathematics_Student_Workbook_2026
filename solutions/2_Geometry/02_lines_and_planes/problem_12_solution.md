# Exercise 12. Intersection Line of Two Planes

## Problem Statement

Find a parametric equation of the line that is the intersection of

```math
x+y+z=3,\qquad x-y+z=1.
```

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Theoretical Background and Concepts

Solve the two plane equations using one free coordinate. The intersection direction is perpendicular to both normals, hence parallel to their cross product.

## Step-by-Step Solution

Subtract the second equation from the first:

```math
2y=2\Longrightarrow y=1.
```

Then x+z=2. Set z=t to obtain

```math
(x,y,z)=(2-t,1,t)=(2,1,0)+t(-1,0,1).
```

This gives the direction (−1,0,1). Independently, the normals are n₁=(1,1,1), n₂=(1,−1,1), and

```math
n_1\times n_2=(1\cdot1-1(-1),\ 1\cdot1-1\cdot1,\ 1(-1)-1\cdot1)=(2,0,-2).
```

It is −2 times our direction, so the two methods give the same line.

## Verification and Consistency Checks

Substitute the general point: (2−t)+1+t=3 and (2−t)−1+t=1. Also (−1,0,1) has zero dot product with both normals. The nonparallel normals guarantee that the common set is a line.
