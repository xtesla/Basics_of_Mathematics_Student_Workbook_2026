# Problem 11. Choose the Method First

## Problem Statement

For each integral, first write which method you choose and how you recognize it, and then compute:
1. $\int\sin(3x)\,dx$,
2. $\int x\ln x\,dx$,
3. $\int\frac{x}{\sqrt{x^2+1}}\,dx$.

## Theoretical Background and Concepts

Choose substitution for a composition with its inner derivative present, and integration by parts for x ln x because differentiating the logarithm simplifies it.

## Step-by-Step Solution

1. For ∫sin(3x)dx, choose u=3x, du=3dx. Then

```math
\int\sin(3x)\,dx=\frac13\int\sin u\,du=-\frac13\cos(3x)+C.
```

2. For ∫x ln x dx, the domain is x>0. Choose u=ln x, du=dx/x, dv=x dx and v=x²/2:

```math
\int x\ln x\,dx=\frac{x^2}{2}\ln x-\frac12\int x\,dx=\frac{x^2}{2}\ln x-\frac{x^2}{4}+C.
```

3. For ∫x/√(x²+1)dx, use u=x²+1, du=2x dx:

```math
\int\frac{x}{\sqrt{x^2+1}}\,dx=\frac12\int u^{-1/2}\,du=\sqrt{x^2+1}+C.
```


## Verification and Consistency Checks

The derivatives are, respectively, (−1/3)(−sin3x)·3=sin3x; x ln x+x/2−x/2=x ln x; and (1/2)(x²+1)^{−1/2}·2x=x/√(x²+1). The first and third formulas hold on ℝ; the logarithmic one is used on x>0.
