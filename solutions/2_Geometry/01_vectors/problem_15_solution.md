# Exercise 15 - Comparing Directions Using the Cosine of the Angle

## Problem Statement

Given
```math
a=(1,2,1),\qquad b=(2,4,2),\qquad c=(2,0,3).
```
For each pair, compute
```math
\frac{u\cdot v}{\|u\|\,\|v\|}.
```
Order the pairs by increasing angle between the vectors. Explain why for $a$ and $b$ the value is $1$ even though the vectors have different lengths.

## Theoretical Background and Concepts

The cosine of the angle is the normalized dot product. Larger cosine means smaller angle on the interval $[0,\pi]$.

## Step-by-Step Solution

The lengths are $\|a\|=\sqrt6$, $\|b\|=\sqrt{24}=2\sqrt6$, $\|c\|=\sqrt{13}$.

```math
a\cdot b=2+8+2=12,\quad a\cdot c=2+0+3=5,\quad b\cdot c=4+0+6=10.
```

```math
\cos(a,b)=\frac{12}{12}=1,\quad \cos(a,c)=\frac5{\sqrt{78}},\quad\cos(b,c)=\frac{10}{2\sqrt{78}}=\frac5{\sqrt{78}}.
```

So the increasing order is $(a,b)$ first, then $(a,c)$ and $(b,c)$ tied. The first angle is zero; the others are about $55.5^\circ$.

## Verification and Consistency Checks

Because $b=2a$ with positive multiplier, the direction and orientation are unchanged even though the length doubles. This also explains why the two angles with $c$ agree.
