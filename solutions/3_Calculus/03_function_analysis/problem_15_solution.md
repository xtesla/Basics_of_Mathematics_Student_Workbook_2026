# Problem 15. Find the Error in the Monotonicity Analysis

## Problem Statement

For the function

```math
f(x)=x^3-3x
```

the derivative was correctly computed as

```math
f'(x)=3(x-1)(x+1).
```


However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty,-1)\cup(1,\infty)$, increasing on $(-1,1)$, has a local minimum at $x=-1$, and a local maximum at $x=1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

## Theoretical Background and Concepts

Zeros of a derivative only locate possible sign changes; they do not tell which side is positive. Determine each factor's sign or test one point in every interval.

## Step-by-Step Solution

The student's sign chart is reversed. For x<−1, both x−1 and x+1 are negative, so their product is positive. For −1<x<1, the first is negative and the second positive, so the product is negative. For x>1 both are positive.

| Interval | x−1 | x+1 | f' | Behavior |
|---|---|---|---|---|
| (−∞,−1) | − | − | + | increasing |
| (−1,1) | − | + | − | decreasing |
| (1,∞) | + | + | + | increasing |

Therefore (−1,f(−1))=(−1,2) is a local maximum, and (1,f(1))=(1,−2) is a local minimum. Merely marking the two zeros does not justify either the student's chart or the correct one; the factor signs supply the missing reasoning.

## Verification and Consistency Checks

Choose −2,0,2 as test points:

```math
f'(-2)=3(-3)(-1)=9>0,\quad f'(0)=3(-1)(1)=-3<0,\quad f'(2)=3(1)(3)=9>0.
```

These checks confirm the sign in each interval without differentiating again. Direct values f(−1)=−1+3=2 and f(1)=1−3=−2 confirm the extrema coordinates.
