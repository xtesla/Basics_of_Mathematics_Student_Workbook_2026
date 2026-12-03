# Exercise 13. Intersection of a Sphere and a Plane

## Problem Statement

Given the sphere

```math
x^2+y^2+z^2=25
```

and the plane $z=3$, find the equation of the intersection curve and its radius. Then describe what happens for $z=c$ depending on $c$.

## Theoretical Background and Concepts

Fixing the plane height in a sphere equation leaves the equation of a circle when the remaining squared radius is positive.

## Step-by-Step Solution

At z=3:

```math
x^2+y^2+9=25\Longrightarrow x^2+y^2=16,\quad z=3.
```

The intersection is a circle centered at (0,0,3) with radius 4. For z=c the equation is

```math
x^2+y^2=25-c^2,\quad z=c.
```

If |c|<5, it is a circle of radius √(25−c²). If |c|=5, it is the single point (0,0,c). If |c|>5, there is no intersection.

## Verification and Consistency Checks

At (4,0,3), 16+0+9=25 and z=3. The center-to-plane distance is 3, so the right triangle from the sphere center to a circle point gives r²+3²=5², independently recovering r=4.
