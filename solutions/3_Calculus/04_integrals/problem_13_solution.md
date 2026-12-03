# Problem 13. An Integral Depending on the Upper Limit

## Problem Statement

Let

```math
F(x)=\int_0^x(t^2+1)\,dt.
```

Determine $F(x)$, compute $F'(x)$, and compare the result with the integrand. Explain in your own words why the height of the function describes the local rate of increase of the accumulated area.

## Theoretical Background and Concepts

The fundamental theorem of calculus states that the derivative of an accumulation function ∫ₐˣ f(t)dt is f(x) when f is continuous. The integration variable t is a dummy variable.

## Step-by-Step Solution

Compute the integral first:

```math
F(x)=\left[\frac{t^3}{3}+t\right]_0^x=\frac{x^3}{3}+x.
```

Now differentiate:

```math
F'(x)=x^2+1.
```

This is the integrand evaluated at the moving endpoint x. When the endpoint increases by a small h, the added signed area is approximately a thin rectangle of width h and height x²+1. Dividing by h gives the local rate of accumulation. This reasoning also works for negative x using oriented integrals.

## Verification and Consistency Checks

F(0)=0, as required by equal integration limits. Directly,

```math
\frac{F(x+h)-F(x)}h=x^2+xh+\frac{h^2}{3}+1\longrightarrow x^2+1.
```

This confirms the theorem by calculation. The derivative is always positive, so F increases on ℝ, even though F itself is negative for x<0.
