# Exercise 9 - Cross Product as a Perpendicular Direction

## Problem Statement

For $u=(1,2,0)$ and $v=(0,1,3)$ compute $u\times v$. Use dot products to check perpendicularity to both vectors, compute $v\times u$, and compare the results.

## Theoretical Background and Concepts

For vectors in three dimensions, the cross product has components $(u_2v_3-u_3v_2,u_3v_1-u_1v_3,u_1v_2-u_2v_1)$. It is perpendicular to both vectors.

## Step-by-Step Solution

```math
u\times v=(2(3)-0(1),0(0)-1(3),1(1)-2(0))=(6,-3,1).
```

Reversing the order:

```math
v\times u=(1(0)-3(2),3(1)-0(0),0(2)-1(1))=(-6,3,-1).
```

The direction reverses, but the length stays the same.

## Verification and Consistency Checks

```math
(6,-3,1)\cdot u=6-6+0=0,\qquad(6,-3,1)\cdot v=0-3+3=0.
```
