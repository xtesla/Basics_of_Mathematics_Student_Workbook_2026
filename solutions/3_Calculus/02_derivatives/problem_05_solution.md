# Problem 5. The Chain Rule as Working Through Layers

## Problem Statement

For

```math
f(x)=(3x^2-2x+1)^5
```

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

## Theoretical Background and Concepts

For f=g∘u, the chain rule is f'(x)=g'(u(x))u'(x). The inner derivative accounts for how fast the input to the outer function changes.

## Step-by-Step Solution

The inner function is u(x)=3x²−2x+1 with u'(x)=6x−2. The outer function is g(u)=u⁵ with g'(u)=5u⁴. Combine them:

```math
f'(x)=5(3x^2-2x+1)^4(6x-2).
```

The extra factor 6x−2 is the derivative of the inner quadratic. Omitting it would treat the quadratic input as if it changed at unit rate.

## Verification and Consistency Checks

At x=0, u=1 and u'=−2, giving f'(0)=−10. Since u(h)=1−2h+3h², the binomial expansion of u(h)⁵ has first-order term −10h, so (f(h)−f(0))/h→−10, independently checking the chain-rule factor.
