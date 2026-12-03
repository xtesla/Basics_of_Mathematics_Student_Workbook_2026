# Exercise 4. Plane Through Three Points

## Problem Statement

Find the equation of the plane through

```math
A=(1,0,0),\quad B=(0,1,0),\quad C=(0,0,1).
```

First construct two vectors lying in the plane, and then use the cross product. Check the resulting equation on all three points.

## Theoretical Background and Concepts

Two independent vectors in a plane give a normal by their cross product. Then use the point-normal equation.

## Step-by-Step Solution

Construct the directions:

```math
u=B-A=(-1,1,0),\qquad v=C-A=(-1,0,1).
```

Their cross product is

```math
u\times v=(1\cdot1-0\cdot0,\ 0\cdot(-1)-(-1)\cdot1,\ (-1)\cdot0-1\cdot(-1))=(1,1,1).
```

This is nonzero, so the three points determine a plane. Through A its equation is

```math
(x-1)+y+z=0\quad\Longrightarrow\quad x+y+z=1.
```


## Verification and Consistency Checks

The coordinate sums at A, B and C are respectively 1+0+0=1, 0+1+0=1, and 0+0+1=1. Also n·u=−1+1=0 and n·v=−1+1=0.
