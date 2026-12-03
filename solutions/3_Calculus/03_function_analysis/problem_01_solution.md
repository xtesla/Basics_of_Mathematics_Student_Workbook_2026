# Problem 1. A Cubic Polynomial

## Problem Statement

Analyze the monotonicity and extrema of

```math
f(x)=x^3-3x^2+2.
```

Sketch the graph based on the results and mark the critical points.

## Theoretical Background and Concepts

The sign of f' determines monotonicity on each interval. A change from + to − gives a local maximum; − to + gives a local minimum.

## Step-by-Step Solution

The domain is ℝ. Differentiate and factor:

```math
f'(x)=3x^2-6x=3x(x-2).
```

The critical x-values are 0 and 2. For x<0 both factors are negative, so f'>0. For 0<x<2 only x−2 is negative, so f'<0. For x>2 both are positive. Therefore f increases on (−∞,0), decreases on (0,2), and increases on (2,∞). The local maximum is (0,2); the local minimum is (2,−2).

To locate the graph, f(1)=0 and

```math
f(x)=(x-1)(x^2-2x-2),
```

so its zeros are 1−√3,1,1+√3. Also f''=6x−6 changes sign at (1,0).
```text
 y
 2           * max (0,2)
            / \
 0 --------/---\----/--------------> x
                 \ /
-2                * min (2,-2)
 left tail -> -infinity; right tail -> +infinity
```

## Verification and Consistency Checks

The derivative at test points −1,1,3 is 9,−3,9, confirming the chart. The second derivative gives f''(0)=−6<0 and f''(2)=6>0, agreeing with the maximum and minimum. Evaluating f(0)=2 and f(2)=8−12+2=−2 checks the plotted coordinates.
