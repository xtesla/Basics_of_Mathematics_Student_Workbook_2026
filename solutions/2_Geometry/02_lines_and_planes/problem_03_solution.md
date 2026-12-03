# Exercise 3. Plane Through a Point with a Given Normal Vector

## Problem Statement

Find the equation of the plane through $P=(1,-2,3)$ and perpendicular to $n=(2,1,-1)$. Check the result by substituting the point $P$ and explain the role of the normal vector.

## Theoretical Background and Concepts

A plane through P with nonzero normal n consists of all points X for which n·(X−P)=0. Its normal is perpendicular to every direction lying in the plane.

## Step-by-Step Solution

Insert the given point and normal:

```math
2(x-1)+(y+2)-(z-3)=0.
```

Expand and collect constants:

```math
2x-2+y+2-z+3=0\quad\Longrightarrow\quad 2x+y-z+3=0.
```

The coefficients (2,1,−1) are exactly the normal vector.

## Verification and Consistency Checks

At P the left side is 2·1−2−3+3=0. For two points X,Y on the plane, subtracting their equations gives 2(X_x−Y_x)+(X_y−Y_y)−(X_z−Y_z)=0. Thus every displacement in the plane is perpendicular to n.
