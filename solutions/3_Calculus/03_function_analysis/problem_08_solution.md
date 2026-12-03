# Problem 8. The Second Derivative

## Problem Statement

For

```math
f(x)=x^4-4x^2
```

find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

## Theoretical Background and Concepts

Use f' for extrema and f'' for curvature. Here convex means f''>0 (bending upward), and concave means f''<0 (bending downward). An inflection point requires a curvature sign change.

## Step-by-Step Solution

Differentiate:

```math
f'(x)=4x^3-8x=4x(x^2-2),\quad f''(x)=12x^2-8.
```

Critical points are −√2,0,√2. The signs of f' on the four successive intervals are −,+,−,+. Thus the minima are (±√2,−4), and the local maximum is (0,0). The minima are global because f=(x²−2)²−4≥−4.

For curvature, f''=0 gives x=±a, where a=√(2/3). The graph is convex on (−∞,−a) and (a,∞), concave on (−a,a). At either x=±a,

```math
f(x)=\frac49-\frac83=-\frac{20}9.
```

The inflection points are (±a,−20/9). Zeros are x=−2,0,2, and both tails rise to +∞.
```text
 y
      \                 /
 0 ----\------M--------/------> x
        \   /   \    /
         I /     \ I      I: inflection points
          m       m        m: (+/-sqrt(2),-4)
 M=(0,0); I=(+/-sqrt(2/3),-20/9)
```

## Verification and Consistency Checks

At x=−2,−1,1,2, f' has signs −,+,−,+. At x=0, f''=−8; at x=±1, f''=4>0, checking the curvature transitions. The even symmetry of f agrees with the paired minima and inflection points.
