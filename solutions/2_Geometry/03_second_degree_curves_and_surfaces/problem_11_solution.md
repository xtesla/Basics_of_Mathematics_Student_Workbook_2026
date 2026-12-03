# Exercise 11. Two Similar Surfaces

## Problem Statement

Compare

```math
x^2+y^2-z^2=1
```

and

```math
x^2+y^2-z^2=-1.
```

For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Theoretical Background and Concepts

For a horizontal section z=c, isolate x²+y². A positive value gives a circle, zero gives a point, and a negative value gives no real points.

## Step-by-Step Solution

For x²+y²−z²=1, the section equation is x²+y²=1+c². Its radius is √(1+c²), so every horizontal section exists. At c=0,±1,±2 the radii are 1,√2,√5. The narrowest circle occurs at z=0; the connected surface is a hyperboloid of one sheet.

For x²+y²−z²=−1, the section equation is x²+y²=c²−1. At c=0 there is no section; at c=±1 there is one point; at c=±2 the radius is √3. Real sections require |c|≥1. The two separated parts form a hyperboloid of two sheets along the z-axis.
```text
 radial profile (rotate around vertical z-axis)
 one sheet                 two sheets
  \     /                   \     /
   )   (                     \___/  z>=1
   )   (  waist at z=0         gap   -1<z<1
  /     \                    /---\  z<=-1
```
The first has a continuous waist, while the second has two tips separated by a gap.

## Verification and Consistency Checks

At z=0 the first equation admits (1,0,0), while the second would require x²+y²=−1. The second includes (0,0,±1), where 0+0−1=−1. Substituting x=√3,y=0,z=2 gives 3−4=−1, checking the radius at z=2.
