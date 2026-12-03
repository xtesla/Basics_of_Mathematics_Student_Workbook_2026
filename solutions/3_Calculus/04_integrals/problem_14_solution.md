# Problem 14. A Piecewise-Defined Function

## Problem Statement

Let

```math
f(x)=\begin{cases}x+1,&-1\le x<1,\\2,&1\le x\le3.\end{cases}
```

Sketch the graph, decide where to split the integral, compute

```math
\int_{-1}^{3}f(x)\,dx
```

and verify the result geometrically.

## Theoretical Background and Concepts

Split a definite integral where the defining formula changes. Changing a function at a single point does not change its integral, but the stated endpoint values should still match the graph.

## Step-by-Step Solution

The split point is x=1. The first graph segment rises from (−1,0) toward (1,2); the second is horizontal at height 2 from x=1 to x=3. Since f(1)=2, the meeting point is included.
```text
 y
 2          *-------------* (3,2)
           / (1,2)
 1        /
 0  *----/----------------------> x
  (-1,0)
```
Compute:

```math
\int_{-1}^{3}f(x)\,dx=\int_{-1}^{1}(x+1)\,dx+\int_1^3 2\,dx.
```

The first piece is [x²/2+x]_{−1}¹=(1/2+1)−(1/2−1)=2. The second is [2x]₁³=6−2=4. The total is 6.

## Verification and Consistency Checks

Geometrically, the first piece is a triangle of base 2 and height 2, area 2. The second is a rectangle of width 2 and height 2, area 4. All values are nonnegative, so signed integral and geometric area agree at 6.
