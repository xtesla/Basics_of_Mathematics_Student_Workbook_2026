# Problem 7. A Trigonometric Function

## Problem Statement

On $[0,2\pi]$, find the intervals of monotonicity and the extrema of

```math
f(x)=\sin x+\cos x.
```

Include the endpoints of the interval and compare the function values at the critical points and at the endpoints.

## Theoretical Background and Concepts

On a closed interval, compare critical points and endpoints to find absolute extrema. A trigonometric identity can also reveal the range.

## Step-by-Step Solution

Differentiate:

```math
f'(x)=\cos x-\sin x=\sqrt2\cos(x+\pi/4).
```

Its zeros in [0,2π] are π/4 and 5π/4. The derivative signs are positive on (0,π/4), negative on (π/4,5π/4), and positive on (5π/4,2π). Thus the corresponding monotonicity is increasing, decreasing, increasing.

Compare all candidates:

```math
f(0)=1,\quad f(\pi/4)=\sqrt2,\quad f(5\pi/4)=-\sqrt2,\quad f(2\pi)=1.
```

The absolute maximum is √2 at π/4; the absolute minimum is −√2 at 5π/4. Under a one-sided local-extremum convention on the restricted interval, 0 is also a local minimum and 2π a local maximum; neither is absolute.

## Verification and Consistency Checks

The identity f(x)=√2 sin(x+π/4) bounds all values between −√2 and √2, confirming the absolute extrema. At test points 0,π,3π/2, f' equals 1,−1,1, consistent with the three intervals.
