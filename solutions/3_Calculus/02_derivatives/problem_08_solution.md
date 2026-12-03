# Problem 8. Two Exponential Functions

## Problem Statement

For

```math
f(x)=e^{2x-3}+5^x
```

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln5$ appears in the second.

## Theoretical Background and Concepts

For a composition e^{u(x)}, the derivative is e^{u(x)}u'(x). For a constant base a>0, aˣ=e^{x ln a}, giving derivative aˣ ln a.

## Step-by-Step Solution

The first term has inner function 2x−3, whose derivative is 2:

```math
\frac d{dx}e^{2x-3}=2e^{2x-3}.
```

For the second, write 5ˣ=e^{x ln5}; the inner derivative is ln5. Therefore

```math
f'(x)=2e^{2x-3}+5^x\ln5.
```

The factor 2 comes from the linear inner function, while ln5 converts the constant base 5 into the natural exponential base.

## Verification and Consistency Checks

At x=0, the definition gives

```math
\frac{f(h)-f(0)}h=e^{-3}\frac{e^{2h}-1}h+\frac{e^{h\ln5}-1}h\longrightarrow2e^{-3}+\ln5,
```

using (eᵗ−1)/t→1. This agrees with the derivative formula at zero.
