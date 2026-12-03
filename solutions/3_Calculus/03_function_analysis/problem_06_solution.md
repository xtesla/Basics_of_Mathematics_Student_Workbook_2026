# Problem 6. A Logarithmic Function

## Problem Statement

Analyze the domain, zero, and monotonicity of

```math
f(x)=\ln x-x+1.
```

Explain why the analysis must begin with the domain.

## Theoretical Background and Concepts

The logarithm is real only for x>0, so domain restrictions must come before differentiation or solving equations. Use the maximum to determine all zeros when direct algebra is difficult.

## Step-by-Step Solution

The domain is (0,∞). Differentiate:

```math
f'(x)=\frac1x-1=\frac{1-x}{x}.
```

It is positive on (0,1), zero at 1, and negative on (1,∞). Thus f increases then decreases, with a unique global maximum f(1)=ln1−1+1=0. Consequently its only zero is x=1, and f(x)<0 elsewhere in its domain.

At x→0⁺, ln x→−∞ while −x+1 remains bounded, so f→−∞. At infinity, ln x/x→0 and f(x)/x→−1, so f→−∞. The graph rises from −∞ to touch the axis at (1,0), then falls.

## Verification and Consistency Checks

The second derivative is −1/x²<0, so the graph is strictly concave everywhere in its domain. The standard inequality ln x≤x−1, with equality only at 1, independently confirms f≤0 and its unique zero. No negative x-values can be introduced into the analysis.
