# Exercise 1. Line Through Two Points

## Problem Statement

Find the equation of the line through $A=(1,2)$ and $B=(4,-1)$ in parametric and general form. Identify a direction vector and an example of a normal vector. Check that both points satisfy the equation you obtain.

## Theoretical Background and Concepts

A line through A with nonzero direction v has form A+tv. In the plane, a normal n is perpendicular to v; its equation is n·(x−A)=0.

## Step-by-Step Solution

Subtract the points to obtain the direction:

```math
v=B-A=(4-1,-1-2)=(3,-3).
```

Thus the parametric equations are

```math
(x,y)=(1,2)+t(3,-3),\quad x=1+3t,\quad y=2-3t,\quad t\in\mathbb R.
```

Choose n=(1,1), since its dot product with v is 3−3=0. The general equation follows:

```math
1(x-1)+1(y-2)=0\quad\Longrightarrow\quad x+y-3=0.
```


## Verification and Consistency Checks

At A, 1+2−3=0; at B, 4−1−3=0. The parametric form gives A at t=0 and B at t=1. For arbitrary t, (1+3t)+(2−3t)−3=0, so both forms describe the same line.
