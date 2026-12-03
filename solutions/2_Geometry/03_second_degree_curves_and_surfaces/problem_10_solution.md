# Exercise 10. Paraboloids

## Problem Statement

Compare

```math
z=x^2+y^2
```

and

```math
z=x^2-y^2.
```

For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$, then make a qualitative sketch.

## Theoretical Background and Concepts

A surface can be understood from traces in coordinate planes. Positive sums of squares give circular horizontal sections; a difference of squares produces hyperbolic sections and opposite curvatures.

## Step-by-Step Solution

For z=x²+y², x=0 gives z=y² and y=0 gives z=x², both upward parabolas. At z=c, x²+y²=c: a circle of radius √c if c>0, the origin if c=0, and no points if c<0. This is an upward circular paraboloid.

For z=x²−y², x=0 gives z=−y² (downward); y=0 gives z=x² (upward). At z=c>0, x²−y²=c is a hyperbola opening along x. At c<0, y²−x²=−c opens along y. At c=0 the section is the two lines y=±x. This is a hyperbolic paraboloid, or saddle.
```text
 vertical traces through the origin
 z=x^2+y^2:     xz:  \_/      yz:  \_/
 z=x^2-y^2:     xz:  \_/      yz:  /\

 bowl: horizontal circles widen upward
 saddle: rises along +/-x, falls along +/-y
```
These perpendicular traces define the qualitative shapes.

## Verification and Consistency Checks

At (1,0), both heights are 1. At (0,1), the heights are 1 and −1, confirming the difference. On the saddle, y=x gives z=0 for every x. On the bowl, z≥0 everywhere and only the origin has z=0.
