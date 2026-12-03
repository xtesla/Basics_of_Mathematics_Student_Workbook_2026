# Problem 7. A Trigonometric Composition

## Problem Statement

For

```math
f(x)=\sin(x^2+1)
```

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

## Theoretical Background and Concepts

The derivative of sin u is cos u times the derivative of u. A derivative can be zero, so its sign need not be positive or negative.

## Step-by-Step Solution

The outer function is g(u)=sin u with g'(u)=cos u. The inner function is u(x)=x²+1 with u'(x)=2x. Thus

```math
f'(x)=\cos(x^2+1)\cdot2x.
```

At x=0, f'(0)=2·0·cos1=0. Its sign is zero; the tangent is horizontal.

## Verification and Consistency Checks

At zero, by the mean value theorem for sine, sin(1+h²)−sin1=h² cos ξ for a ξ between 1 and 1+h². Hence the difference quotient has magnitude at most |h| and tends to zero, confirming f'(0)=0.
