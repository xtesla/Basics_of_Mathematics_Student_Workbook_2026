# Problem 5. An Exponential Function with a Maximum

## Problem Statement

Analyze the monotonicity and extrema of

```math
f(x)=xe^{-x}.
```

Also examine the behavior as $x\to\infty$ and explain how the limit affects the shape of the graph on the right-hand side.

## Theoretical Background and Concepts

Use the product and chain rules, then factor out the strictly positive exponential. For a finite number of extrema, compare derivative signs and endpoint behavior.

## Step-by-Step Solution

The domain is ℝ. Differentiate:

```math
f'(x)=e^{-x}-xe^{-x}=e^{-x}(1-x).
```

Since e^{−x}>0, f'>0 for x<1 and f'<0 for x>1. The function increases on (−∞,1) and decreases on (1,∞), with a global maximum at (1,1/e).

For x→∞, the exponential dominates the linear factor. For example eˣ≥x²/2 for x>0, so

```math
0\le xe^{-x}=\frac{x}{e^x}\le\frac2x\longrightarrow0.
```

The right tail approaches the horizontal asymptote y=0 from above. On the left, x<0 and e^{−x}≥1 imply xe^{−x}≤x→−∞. The graph crosses the origin, rises to its maximum, and then falls toward zero.

## Verification and Consistency Checks

f'(0)=1>0 and f'(2)=−e^{−2}<0 check the sign change. Also f''(x)=e^{−x}(x−2), so f''(1)=−1/e<0 confirms the maximum. The bound above proves the right-hand limit without relying on a plot.
