# Problem 4. Area Between Curves

## Problem Statement

Find the area of the region bounded by the graphs

```math
y=x
```

and

```math
y=x^2.
```


First find the intersection points and justify which function is greater on the relevant interval.

## Theoretical Background and Concepts

Area between curves is the integral of upper minus lower, after locating their intersection points and checking which graph is on top.

## Step-by-Step Solution

Solve x=x²:

```math
x(x-1)=0\Longrightarrow x=0\text{ or }1.
```

The intersections are (0,0) and (1,1). On 0≤x≤1,

```math
x-x^2=x(1-x)\ge0,
```

so y=x is the upper graph and y=x² the lower. Therefore

```math
A=\int_0^1(x-x^2)\,dx=\left[\frac{x^2}{2}-\frac{x^3}{3}\right]_0^1=\frac12-\frac13=\frac16.
```

The area is 1/6 square units.

## Verification and Consistency Checks

As a separate check, the area under y=x is 1/2, and the area under y=x² is 1/3; their difference is 1/6. The gap is nonnegative and at most 1/4 on an interval of width 1, so 0≤A≤1/4, consistent with the exact result.
