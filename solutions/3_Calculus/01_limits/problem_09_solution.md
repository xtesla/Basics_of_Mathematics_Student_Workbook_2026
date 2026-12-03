# Exercise 9. One-Sided Limits and an Asymptote

## Problem Statement

Analyze the left-hand and right-hand limits of

```math
f(x)=\frac1{x-2}
```

as $x\to2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Theoretical Background and Concepts

For 1/(x−a), the denominator approaches zero with a different sign on each side. A two-sided limit requires agreement of the two one-sided limits.

## Step-by-Step Solution

To the left of 2 the denominator is negative and arbitrarily small in magnitude, so the left limit is −∞. To the right it is positive and small, so the right limit is +∞:

```math
\lim_{x\to2^-}\frac1{x-2}=-\infty,\qquad\lim_{x\to2^+}\frac1{x-2}=+\infty.
```

There is no two-sided limit, even as a single extended-real value, because the two sides disagree. The vertical asymptote is x=2; the horizontal asymptote is y=0.
```text
      y         : x=2
      ^         :\
      |         : \
------+---------:--\------> x
   \  |         :
    \ |         :
     \|         :
      \_________:  left branch falls to -infinity
```
The right branch rises to +∞ near x=2 and approaches 0 from above far to the right; the left branch approaches 0 from below far to the left.

## Verification and Consistency Checks

At x=2−1/k, f(x)=−k; at x=2+1/k, f(x)=k. These two paths explicitly demonstrate opposite unbounded behavior. At x=1.9 and 2.1 the values are −10 and 10; at 1.99 and 2.01 they are −100 and 100.
