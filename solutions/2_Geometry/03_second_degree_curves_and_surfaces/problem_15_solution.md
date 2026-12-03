# Exercise 15. Recognition and Sketch Without a Given Name

## Problem Statement

Consider the two equations:


```math
4x^2+9y^2-8x+36y+4=0,
```



```math
4x^2+y^2=z^2.
```


For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z=c$ and the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

## Theoretical Background and Concepts

Complete squares for the plane curve. For the surface, first analyze traces without relying on a name, then infer the shape from their scales.

## Step-by-Step Solution

For the first equation:

```math
4(x^2-2x)+9(y^2+4y)+4=0,
```


```math
4[(x-1)^2-1]+9[(y+2)^2-4]+4=0,
```


```math
4(x-1)^2+9(y+2)^2=36\Longrightarrow\frac{(x-1)^2}{9}+\frac{(y+2)^2}{4}=1.
```

This is an ellipse centered at (1,−2), semiaxes 3 horizontally and 2 vertically. Its axis endpoints are (−2,−2),(4,−2),(1,0),(1,−4).
```text
                 (1,0)
               .---|---.
 (-2,-2)------(--- C ---)------(4,-2)
               '---|---'
                 (1,-4)       C=(1,-2)
```
For 4x²+y²=z², set z=c. For c≠0:

```math
\frac{x^2}{c^2/4}+\frac{y^2}{c^2}=1.
```

The traces are ellipses with semiaxes |c|/2 along x and |c| along y. At c=0 only the origin remains. At x=0, y=±z; at y=0, x=±z/2. Thus the surface opens in both z directions and is twice as wide in y as in x: an elliptic double cone.
```text
 vertical profiles (z vertical)
 xz: narrow cone       yz: wider cone
    \ /                  \   /
     +                    \ /
    / \                    +
                          / \
```
Both profiles have the same vertex; the stated slopes determine their exact scale.

## Verification and Consistency Checks

At ellipse endpoint (4,−2), the original expression is 64+36−32−72+4=0; at the center it is −36, consistent with the completed form. For the surface at z=2, the endpoints (±1,0,2),(0,±2,2) give 4x²+y²=4=z², verifying both semiaxis lengths.
