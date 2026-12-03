# Problem 13. A Logarithm and an Asymptote

## Problem Statement

Perform a complete analysis of

```math
f(x)=\frac{\ln x}{x},\qquad x>0.
```

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

## Theoretical Background and Concepts

For ln x/x, begin with x>0, use the quotient rule, and analyze limits at both ends of that domain. A complete sketch also records sign and curvature.

## Step-by-Step Solution

The domain is (0,∞). Its zero is x=1, it is negative on (0,1), and positive on (1,∞). As x→0⁺, ln x/x→−∞: for 0<x<e^{−1}, ln x<−1, so ln x/x<−1/x→−∞. Thus x=0 is a vertical asymptote. At infinity ln x/x→0, giving horizontal asymptote y=0 approached from above.

Differentiate:

```math
f'(x)=\frac{1-\ln x}{x^2}.
```

The derivative is positive for x<e and negative for x>e. The global maximum is (e,1/e). For curvature:

```math
f''(x)=\frac{2\ln x-3}{x^3}.
```

The graph is concave on (0,e^{3/2}), convex on (e^{3/2},∞), with inflection point (e^{3/2},3/(2e^{3/2})). The range is (−∞,1/e]. There is no y-intercept because 0 is excluded.
```text
 y
            * (e,1/e)
           / \_____      -> y=0 from above
 0 -------*----------------------> x
         1
       /
      /   x=0 is the left boundary/asymptote
     v
```
The zero, asymptotes, peak, and curvature change together determine the sketch.

## Verification and Consistency Checks

To justify the right limit, for x≥1 use ln x=∫₁ˣ dt/t≤∫₁ˣ dt/√t=2(√x−1), so 0≤ln x/x≤2/√x→0. Also f'(1)=1>0, f'(e²)=−e^{−4}<0; f''(e)=−e^{−3}<0 and f''(e²)=e^{−6}>0, checking both sign charts.
