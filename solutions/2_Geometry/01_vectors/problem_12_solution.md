# Exercise 12 - A Normal Vector to a Plane

## Problem Statement

Given $A=(1,0,2)$, $B=(2,1,0)$, and $C=(0,3,1)$. Construct two vectors lying in the plane, find a vector perpendicular to both, and check the perpendicularity using dot products.

## Theoretical Background and Concepts

Two nonparallel vectors in a plane define its directions. Their nonzero cross product is a normal vector.

## Step-by-Step Solution

```math
\overrightarrow{AB}=(2-1,1-0,0-2)=(1,1,-2),\quad\overrightarrow{AC}=(-1,3,-1).
```

```math
n=\overrightarrow{AB}\times\overrightarrow{AC}=(1(-1)-(-2)3,(-2)(-1)-1(-1),1(3)-1(-1))=(5,3,4).
```

## Verification and Consistency Checks

The checks are $n\cdot AB=5+3-8=0$ and $n\cdot AC=-5+9-4=0$. Since $n\ne0$, it is a valid normal.
