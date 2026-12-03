# Exercise 10. Continuity of a Piecewise Function

## Problem Statement

Find $a$ so that

```math
f(x)=\begin{cases}ax+1,&x<2,\\x^2-1,&x\ge2\end{cases}
```

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

## Theoretical Background and Concepts

Continuity at x=2 requires the left limit, right limit, and actual value f(2) to agree. Each polynomial branch is continuous on its own side.

## Step-by-Step Solution

The left limit is 2a+1. The right branch gives both the right limit and the value:

```math
\lim_{x\to2^+}f(x)=f(2)=2^2-1=3.
```

Equate the two limits:

```math
2a+1=3\Longrightarrow2a=2\Longrightarrow a=1.
```

For this value the left limit, right limit and f(2) are all 3.

## Verification and Consistency Checks

For a=1 and h>0, f(2−h)=3−h→3, and f(2+h)=3+4h+h²→3. Both agree with f(2)=3. If a≠1, the jump between the right and left limits is 3−(2a+1)=2−2a≠0, so no other value works.
