# Problem 3. A Rational Function

## Problem Statement

Analyze the domain, zeros, asymptotes, and monotonicity of

```math
f(x)=\frac{x+1}{x-2}.
```

Finally, sketch a graph consistent with all the information obtained.

## Theoretical Background and Concepts

Polynomial division separates a rational function into its asymptote and a remainder. A derivative sign chart must respect excluded domain points.

## Step-by-Step Solution

The domain is ℝ\{2}; the only zero is x=−1. Write

```math
f(x)=1+\frac3{x-2}.
```

The vertical asymptote is x=2, with f→−∞ from the left and +∞ from the right. As x→±∞ the remainder tends to zero, so y=1 is a horizontal asymptote, approached from below on the left and above on the right.

Differentiate:

```math
f'(x)=\frac{(x-2)-(x+1)}{(x-2)^2}=-\frac3{(x-2)^2}<0.
```

The function decreases separately on (−∞,2) and (2,∞). It has no critical points or local extrema. The y-intercept is f(0)=−1/2.
```text
 y                 : x=2
                   :\
 1 - - - - - - - - : \____  y=1
       ____        :
 0 ---*----\-------:-------------> x
     -1     \      :
             \     :
```

## Verification and Consistency Checks

At x=−1, the numerator is zero and denominator is −3≠0. At x=0, 1+3/(−2)=−1/2. For each domain point f−1=3/(x−2), proving both the asymptote and its side of approach. Decreasing on each component does not imply decreasing across the gap: f(1)=−2<f(3)=4.
