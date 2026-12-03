# Exercise 7. A Line Relative to a Plane

## Problem Statement

For

```math
L:(x,y,z)=(1,1,0)+t(1,-1,0),\qquad \Pi:x+y+z=2,
```

determine whether the line intersects the plane at one point, is parallel to it, or lies in it. Explain the role of the dot product of the direction vector and the normal vector.

## Theoretical Background and Concepts

Substituting p+tv into n·X=d gives n·p+t(n·v)=d. If n·v=0, membership is constant along the line; check its starting point.

## Step-by-Step Solution

Here n=(1,1,1), v=(1,−1,0), and p=(1,1,0). We obtain

```math
n\cdot v=1-1+0=0,\qquad n\cdot p=1+1+0=2.
```

The starting point is on the plane and motion along v does not change the normal coordinate. Therefore the entire line lies in Π.

## Verification and Consistency Checks

For any real t the point on L is (1+t,1−t,0). Substitution gives (1+t)+(1−t)+0=2. This verifies containment for every parameter, rather than at only one point.
