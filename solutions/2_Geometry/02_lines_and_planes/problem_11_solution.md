# Exercise 11. Plane Containing a Line and a Point

## Problem Statement

Find the equation of the plane containing

```math
(x,y,z)=(1,0,2)+t(1,1,-1)
```

and the point $P=(0,2,1)$. Check that both the entire line and the point lie in the plane you obtain.

## Theoretical Background and Concepts

A line and a point off it give two independent directions of a plane: the line direction v and the displacement from a point on the line to the extra point.

## Step-by-Step Solution

Use A=(1,0,2), v=(1,1,−1) and w=P−A=(−1,2,−1). Then

```math
v\times w=(1(-1)-(-1)2,\ (-1)(-1)-1(-1),\ 1\cdot2-1(-1))=(1,2,3).
```

The cross product is nonzero, so the directions are independent and the plane is unique. Its equation is

```math
(x-1)+2y+3(z-2)=0\quad\Longrightarrow\quad x+2y+3z=7.
```


## Verification and Consistency Checks

At P, 0+2·2+3·1=7. A general line point is (1+t,t,2−t), giving 1+t+2t+6−3t=7 for every t. The normal is perpendicular to both directions: 1+2−3=0 and −1+4−3=0.
