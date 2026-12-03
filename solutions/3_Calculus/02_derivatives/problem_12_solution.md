# Problem 12. Several Rules at Once

## Problem Statement

For

```math
f(x)=(x^2+1)^3e^x
```

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

## Theoretical Background and Concepts

Plan: use the product rule on the whole expression; use the chain rule on (x²+1)³. Factor only after both product-rule terms have been included.

## Step-by-Step Solution

Let u=(x²+1)³ and v=eˣ. The inner power gives

```math
u'=3(x^2+1)^2\cdot2x=6x(x^2+1)^2,\qquad v'=e^x.
```

Then

```math
f'(x)=6x(x^2+1)^2e^x+(x^2+1)^3e^x.
```

Factor the common eˣ(x²+1)²:

```math
f'(x)=e^x(x^2+1)^2(x^2+6x+1).
```


## Verification and Consistency Checks

Because f(x)>0 for every real x, a separate logarithmic check is available:

```math
\ln f=3\ln(x^2+1)+x,\quad\frac{f'}f=\frac{6x}{x^2+1}+1.
```

Multiplying by f gives eˣ(x²+1)²(x²+6x+1), the same result.
