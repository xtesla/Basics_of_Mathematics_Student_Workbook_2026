# Exercise 10. Projection of a Point onto a Plane

## Problem Statement

Find the orthogonal projection of $P=(2,1,3)$ onto the plane $x+y+z=3$, and then find the reflection of $P$ across this plane. Check that the midpoint of the segment joining the point and its reflection lies on the plane.

## Theoretical Background and Concepts

For n·X=d, the orthogonal projection is H=P−[(n·P−d)/‖n‖²]n. Reflection is R=2H−P because the plane bisects the normal segment.

## Step-by-Step Solution

Here n=(1,1,1), n·P=6 and ‖n‖²=3. Thus

```math
H=(2,1,3)-\frac{6-3}{3}(1,1,1)=(1,0,2).
```

Reflect by continuing the same normal displacement:

```math
R=2(1,0,2)-(2,1,3)=(0,-1,1).
```


## Verification and Consistency Checks

The midpoint is (P+R)/2=(1,0,2)=H, whose coordinate sum is 3. P−H=(1,1,1) is normal to the plane. The signed plane values at P and R are 6−3=3 and 0−1+1−3=−3, so their distances from the plane agree and they lie on opposite sides.
