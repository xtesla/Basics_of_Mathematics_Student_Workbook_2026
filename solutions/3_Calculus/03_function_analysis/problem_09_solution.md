# Problem 9. An Oblique Asymptote

## Problem Statement

Analyze the asymptotes of

```math
f(x)=\frac{x^2+1}{x-1}.
```

Perform polynomial division and explain why the remainder term vanishes for large $|x|$.

## Theoretical Background and Concepts

Polynomial division expresses an improper rational function as a polynomial plus a smaller remainder. An oblique asymptote y=mx+b requires f(x)−(mx+b)→0 at infinity.

## Step-by-Step Solution

Divide x²+1 by x−1:

```math
x^2+1=(x-1)(x+1)+2,
```


```math
f(x)=x+1+\frac2{x-1},\quad x\ne1.
```

The domain excludes 1. Since 2/(x−1)→0 as x→±∞, the oblique asymptote is y=x+1. As x→1⁻, the remainder tends to −∞; as x→1⁺, it tends to +∞. Thus x=1 is a vertical asymptote. There is no horizontal asymptote because f grows like x+1.

## Verification and Consistency Checks

Multiplying the quotient and adding the remainder gives (x−1)(x+1)+2=x²−1+2=x²+1, checking the division. Also x=1 has numerator 2≠0, so the vertical asymptote cannot be canceled. The error from the oblique line has exact magnitude 2/|x−1|→0.
