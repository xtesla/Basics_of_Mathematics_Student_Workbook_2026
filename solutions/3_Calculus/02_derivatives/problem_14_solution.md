# Problem 14. Continuity and Differentiability of a Piecewise Function

## Problem Statement

Investigate the behavior at $x=0$ of

```math
f(x)=\begin{cases}x^2,&x\ge0,\\ax,&x<0.\end{cases}
```

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

## Theoretical Background and Concepts

Continuity requires equal one-sided limits and the value. Differentiability requires equal finite one-sided difference-quotient limits, a stronger condition.

## Step-by-Step Solution

At zero, f(0)=0. The left limit of ax is 0 for every real a, and the right limit of x² is 0. Thus the function is continuous at 0 for all a.

Compute derivatives at zero from the definition:

```math
f'_-(0)=\lim_{h\to0^-}\frac{ah-0}{h}=a,\qquad f'_+(0)=\lim_{h\to0^+}\frac{h^2-0}{h}=0.
```

Both one-sided derivatives exist for every a, but they agree only when a=0. Therefore f is differentiable at 0 exactly for a=0, with f'(0)=0.

## Verification and Consistency Checks

For a=1 the function is continuous but the slopes are 1 and 0, producing a corner. This disproves the idea that continuity alone is enough. For a=0 the quotient equals 0 on the left and h on the right, so the two-sided limit is indeed zero.
