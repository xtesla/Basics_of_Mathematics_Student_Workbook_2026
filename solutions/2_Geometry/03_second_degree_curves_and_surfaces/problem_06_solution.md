# Exercise 6. Shifted Ellipse

## Problem Statement

Reduce

```math
4x^2+9y^2-16x+18y-11=0
```

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Theoretical Background and Concepts

Complete each square first, then divide by the positive constant on the right to obtain the ellipse's canonical equation. The center lies inside the ellipse, not on it.

## Step-by-Step Solution

Group and complete squares:

```math
4(x^2-4x)+9(y^2+2y)-11=0,
```


```math
4[(x-2)^2-4]+9[(y+1)^2-1]-11=0,
```


```math
4(x-2)^2+9(y+1)^2=36.
```

Divide by 36:

```math
\frac{(x-2)^2}{9}+\frac{(y+1)^2}{4}=1.
```

The center is (2,−1); the horizontal and vertical semiaxis lengths are 3 and 2.

## Verification and Consistency Checks

The original left side at the center is 4·4+9·1−16·2+18(−1)−11=16+9−32−18−11=−36. This agrees with the completed expression 4(x−2)²+9(y+1)²−36, which is −36 at the center. At the endpoint (5,−1), the original value is 100+9−80−18−11=0.
