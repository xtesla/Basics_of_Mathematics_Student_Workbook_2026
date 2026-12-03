# Exercise 15. Complete Classification of a Line Relative to a Plane

## Problem Statement

Let

```math
L:p+tv,\qquad \Pi:n\cdot x=d.
```

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

## Theoretical Background and Concepts

Assume v≠0 and n≠0 so that L is a line and Π is a plane. Substitution gives n·p+t(n·v)=d, a single linear equation in t.

## Step-by-Step Solution

If n·v≠0, exactly one parameter works:

```math
t=\frac{d-n\cdot p}{n\cdot v}.
```

If n·v=0 and n·p≠d, no parameter works and the line is parallel with no common points. If n·v=0 and n·p=d, every parameter works and the line is contained in the plane.

Use Π:z=0 for three examples. A crossing line is (0,0,1)+t(0,0,1), meeting the plane at t=−1. A disjoint parallel line is (0,0,1)+t(1,0,0). A contained line is (0,0,0)+t(1,0,0).

## Verification and Consistency Checks

For the three examples, n=(0,0,1) and d=0. The pairs (n·v,n·p) are (1,1), (0,1), and (0,0), respectively. Their z-coordinates are 1+t, 1, and 0, verifying exactly one, zero, and infinitely many common points. These cases exhaust whether the coefficient of t vanishes and whether the remaining constant equation is true.
