# Exercise 9. Ellipsoid and Its Cross-Sections

## Problem Statement

Consider

```math
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1.
```

Give the semiaxis lengths, describe the cross-section $z=0$, and explain how the cross-sections $z=c$ change for $|c|<4$.

## Theoretical Background and Concepts

An ellipsoid's denominators are the squares of its semiaxis lengths. A horizontal section is found by fixing z and examining whether the remaining positive sum can equal the right side.

## Step-by-Step Solution

The semiaxis lengths along x,y,z are 3,2,4. At z=0 the section is the ellipse x²/9+y²/4=1. For z=c:

```math
\frac{x^2}{9}+\frac{y^2}{4}=1-\frac{c^2}{16}=k.
```

For |c|<4, k>0. Divide by k:

```math
\frac{x^2}{9k}+\frac{y^2}{4k}=1.
```

The semiaxes are 3√k and 2√k. They shrink as |c| increases from 0 to 4, with fixed ratio 3:2. At c=±4 the section is one point; for |c|>4 it is empty.

## Verification and Consistency Checks

At c=0, k=1 and the original semiaxes return. At c=2, k=3/4; a section endpoint is (3√3/2,0,2), giving (27/4)/9+4/16=3/4+1/4=1. At c=±4 only x=y=0 is possible.
