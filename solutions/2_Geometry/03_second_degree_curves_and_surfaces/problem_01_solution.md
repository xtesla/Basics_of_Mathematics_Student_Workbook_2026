# Exercise 1. Recognizing Curves from Canonical Form

## Problem Statement

Recognize the curves

```math
x^2+y^2=9,
```


```math
\frac{x^2}{16}+\frac{y^2}{9}=1,
```


```math
y^2=8x,
```


```math
\frac{x^2}{9}-\frac{y^2}{4}=1.
```

For each one, identify the most important features and make a sketch. Explain which parts of the equation let you recognize the type of curve.

## Theoretical Background and Concepts

A circle has equal positive squared-coordinate coefficients; an ellipse has a sum of two positive squared ratios. A parabola has one squared coordinate; a hyperbola has a difference of squared ratios. Canonical forms reveal centers, axes and scale.

## Step-by-Step Solution

1. x²+y²=9 is a circle centered at (0,0), radius 3, with intercepts (±3,0),(0,±3).
2. x²/16+y²/9=1 is an ellipse centered at the origin, with horizontal semiaxis 4 and vertical semiaxis 3. Its intercepts are (±4,0),(0,±3).
3. y²=8x is a parabola with vertex (0,0), axis y=0, opening right. Since y²=4px, p=2, so the focus is (2,0), the directrix is x=−2, and sample points are (2,±4).
4. x²/9−y²/4=1 is a hyperbola centered at the origin, with vertices (±3,0), opening left and right. Its asymptotes are y=±(2/3)x.

Qualitative sketches (axes and scales are given above):
```text
 circle       ellipse      parabola       hyperbola
   y             y             y              y
 .---.        .-----.          |  /        \   |   /
(  +  )      (   +   )         +--)-->x     (   +   )-->x
 '---'        '-----'          |  \        /   |   \
   x             x          opens right   two branches
```

## Verification and Consistency Checks

Check the listed intercepts: 3²=9; 4²/16=1 and 3²/9=1; 4²=8·2; 3²/9−0=1. For the hyperbola, setting the quadratic part equal to zero gives y=±(2/3)x, confirming its asymptote slopes. The circle and ellipse are bounded; the other two curves are unbounded.
