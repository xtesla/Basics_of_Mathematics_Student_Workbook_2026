# Exercise 6. Angle Between Planes

## Problem Statement

Given

```math
\Pi_1:x+y+z=1,\qquad \Pi_2:x-y=2.
```

First use the normal vectors to decide whether the planes are parallel. If not, compute the angle between them and explain why the normal vectors alone are enough for this calculation.

## Theoretical Background and Concepts

The smaller angle between planes equals the smaller angle between their normal directions: cos θ=|n₁·n₂|/(‖n₁‖‖n₂‖). Parallel planes have proportional normals.

## Step-by-Step Solution

The normals are n₁=(1,1,1) and n₂=(1,−1,0). They are not proportional. Compute

```math
n_1\cdot n_2=1-1+0=0,\qquad\|n_1\|=\sqrt3,\quad\|n_2\|=\sqrt2.
```

Hence cos θ=0/√6=0 and θ=90°. The planes are perpendicular. A plane's orientation is fixed by its normal; changing the constant only moves the plane, so no particular points are needed for the angle.

## Verification and Consistency Checks

As a geometric check, (2,−1,0) belongs to Π₁ and (2,−1,0)+λ(1,−1,0) stays in Π₁ because its coordinate sum remains 1. Thus Π₁ contains a line in the normal direction of Π₂, consistent with perpendicular planes.
