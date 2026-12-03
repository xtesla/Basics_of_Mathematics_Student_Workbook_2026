# Exercise 10 - Triangle Area from Vectors

## Problem Statement

The points $A=(0,0,0)$, $B=(2,1,0)$, and $C=(1,3,2)$ form a triangle. Construct $\overrightarrow{AB}$ and $\overrightarrow{AC}$, compute the area of the parallelogram using the cross product, and then find the area of the triangle. Explain the factor $\frac12$.

## Theoretical Background and Concepts

The cross product of two side vectors has length equal to the parallelogram area. A diagonal divides that parallelogram into two equal triangles.

## Step-by-Step Solution

```math
\overrightarrow{AB}=(2,1,0),\quad \overrightarrow{AC}=(1,3,2).
```

```math
\overrightarrow{AB}\times\overrightarrow{AC}=(1(2)-0(3),0(1)-2(2),2(3)-1(1))=(2,-4,5).
```

The parallelogram area is $\sqrt{4+16+25}=\sqrt{45}=3\sqrt5$. The triangle area is $3\sqrt5/2$.

## Verification and Consistency Checks

The cross product is perpendicular to both sides: $2(2)-4(1)+5(0)=0$ and $2(1)-4(3)+5(2)=0$.
