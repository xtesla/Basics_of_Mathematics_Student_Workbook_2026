# Problem 11. A Parameter and the Number of Extrema

## Problem Statement

For

```math
f_a(x)=x^3-3ax
```

depending on $a$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

## Theoretical Background and Concepts

Critical points solve f'_a=0. Their existence depends on the parameter; a zero derivative without a sign change is not an extremum.

## Step-by-Step Solution

Differentiate:

```math
f'_a(x)=3x^2-3a=3(x^2-a).
```

If a<0, x²−a>0 everywhere: there are no critical points, the function is strictly increasing, and there are no local extrema.

If a=0, the only critical point is x=0. Since f'=3x² is positive on both sides, the function remains increasing; (0,0) is a stationary inflection point, not an extremum.

If a>0, the critical points are x=±√a. The signs of f' are + outside them and − between them. Therefore (−√a,2a^{3/2}) is a local maximum and (√a,−2a^{3/2}) is a local minimum. As a passes through zero, the equation x²=a changes from having no real roots to one repeated root to two distinct roots.

## Verification and Consistency Checks

For a>0, f''=6x is negative at −√a and positive at √a, checking their character. Direct substitution yields f_a(−√a)=−a^{3/2}+3a^{3/2}=2a^{3/2}, and the positive root gives its negative. At a=0 the cubic changes curvature at 0 despite having no extremum.
