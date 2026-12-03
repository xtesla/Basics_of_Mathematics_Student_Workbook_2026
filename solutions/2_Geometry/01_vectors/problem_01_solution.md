# Exercise 1 - Vector Operations and Their Meaning

## Problem Statement

For $u=(2,-1,3)$ and $v=(-1,4,2)$ compute
```math
u+v,\qquad u-v,\qquad 3u-2v.
```
Then verify that $(u+v)-v=u$, and explain geometrically what adding two vectors means.

## Theoretical Background and Concepts

Vector addition, subtraction and scalar multiplication are performed component by component.

## Step-by-Step Solution

First, add and subtract matching components:

```math
u+v=(2-1,-1+4,3+2)=(1,3,5),\quad u-v=(2+1,-1-4,3-2)=(3,-5,1).
```

Then multiply each component by its scalar:

```math
3u=(6,-3,9),\quad 2v=(-2,8,4),\quad 3u-2v=(8,-11,5).
```

Geometrically, adding vectors means following the first displacement and then the second. The sum is the displacement from the starting point to the final point.

## Verification and Consistency Checks

```math
(u+v)-v=(1+1,3-4,5-2)=(2,-1,3)=u.
```
