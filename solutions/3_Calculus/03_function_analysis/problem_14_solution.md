# Problem 14. Reconstructing Information from the Derivative

## Problem Statement

It is known that

```math
f'(x)=(x-1)(x+2).
```

Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function. Then, for

```math
g(x)=\frac{x^3}{3}+\frac{x^2}{2}-2x
```

verify that $g'(x)=(x-1)(x+2)$, and compare the specific graph with the earlier qualitative sketch.

## Theoretical Background and Concepts

The derivative determines increasing and decreasing intervals but leaves an arbitrary additive constant in the function. Every function with this derivative has the same qualitative shape shifted vertically.

## Step-by-Step Solution

The derivative zeros are −2 and 1. On (−∞,−2) both factors are negative, so f'>0. On (−2,1) the factors have opposite signs, so f'<0. On (1,∞) both are positive. Thus f increases, decreases, then increases; it has a local maximum at x=−2 and a local minimum at x=1.

For the proposed g:

```math
g'(x)=x^2+x-2=(x-1)(x+2).
```

Its extrema are

```math
g(-2)=-\frac83+2+4=\frac{10}3,\qquad g(1)=\frac13+\frac12-2=-\frac76.
```

A possible qualitative sketch is therefore:
```text
 y
       * local max, x=-2
      / \
     /   \           /
----/-----\---------/----------> x
           \       /
            \__*__/ local min, x=1
```
The specific g fixes the maximum height at 10/3 and minimum height at −7/6. Any other such f on ℝ equals g+C and translates this sketch vertically.

## Verification and Consistency Checks

At test points −3,0,2, the given derivative is 4,−2,4, confirming the intervals. The second derivative g''=2x+1 is −3 at −2 and 3 at 1, independently checking maximum and minimum. The difference (f−g)'=0 implies a constant difference on ℝ.
