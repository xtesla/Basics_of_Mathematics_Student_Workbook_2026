# Exercise 14. Cone and Cylinder

## Problem Statement

Compare

```math
x^2+y^2=z^2
```

and

```math
x^2+y^2=4.
```

For each surface, describe the cross-sections $z=c$, $x=0$, and $y=0$, make a sketch, and explain why the radius of the cross-section depends on $z$ in the first case but is constant in the second.

## Theoretical Background and Concepts

A horizontal section fixes z; vertical coordinate sections set x or y to zero. A radius proportional to |z| gives a double cone, while a radius independent of z gives a cylinder.

## Step-by-Step Solution

For x²+y²=z², a horizontal section z=c is a circle of radius |c|, reduced to the origin at c=0. At x=0, y²=z² gives the two lines y=±z in the yz-plane. At y=0, x=±z gives two lines in the xz-plane. This is a circular double cone with vertex at the origin.

For x²+y²=4, every horizontal section has radius 2. At x=0, y=±2 gives two lines parallel to the z-axis. At y=0, x=±2 gives two more vertical lines. This is a circular cylinder around the z-axis.
```text
 radial profile, with z vertical
 cone                 cylinder
 \     /               |     |
  \   /                |     |
   \ /                 |     |
    +                  |     |
   / \                 |     |
  /   \                |     |
```
Rotating these profiles around the z-axis produces the surfaces. The cone's section equation contains c²; the cylinder's does not.

## Verification and Consistency Checks

For the cone, (3,4,5) gives 9+16=25 and the radius at z=5 is 5. For the cylinder, (2,0,c) satisfies 4=4 for every real c. At z=0 the cone has only one point but the cylinder still has a full circle.
