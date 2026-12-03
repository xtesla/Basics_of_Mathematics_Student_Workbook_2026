# Problem 4. A Function with Two Vertical Asymptotes

## Problem Statement

Analyze

```math
f(x)=\frac1{x^2-1}.
```

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

## Theoretical Background and Concepts

Domain breaks must be handled separately because derivative-based monotonicity applies on intervals where the function is defined. Analyze numerator and denominator signs before constructing the chart.

## Step-by-Step Solution

The domain excludes x=±1. The numerator is always 1, so there are no zeros. Vertical asymptotes are x=−1 and x=1; y=0 is the horizontal asymptote at both infinities. The function is positive for |x|>1 and negative for |x|<1.

Differentiate:

```math
f'(x)=-\frac{2x}{(x^2-1)^2}.
```

The denominator is positive wherever defined. Thus f increases on (−∞,−1) and (−1,0), and decreases on (0,1) and (1,∞). It has a local maximum at (0,−1).

The limits are f(−1⁻)=+∞, f(−1⁺)=−∞, f(1⁻)=−∞, f(1⁺)=+∞. At ±∞ the function tends to 0 from above. Each interval must remain separate because the graph does not exist at ±1.

## Verification and Consistency Checks

Test points −2,−1/2,1/2,2 give derivative signs +,+,−,−, confirming all four intervals. At 0, f=−1; on (−1,1), x²−1 lies in [−1,0), so f≤−1, independently confirming the local maximum. The original function is even, consistent with the symmetric limits and monotonicity.
