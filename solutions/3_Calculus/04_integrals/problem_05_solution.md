# Problem 5. The Same Substitution in a Different Context

## Problem Statement

Compute

```math
\int xe^{x^2}\,dx.
```

First compare the structure with Problem 4 and explain what is common despite the different appearance of the function.

## Theoretical Background and Concepts

As in Problem 4, the expression contains a function of x² and a factor proportional to the derivative 2x. The outer function being exponential rather than a power does not change the substitution mechanism.

## Step-by-Step Solution

Choose u=x². Then du=2x dx, so x dx=du/2. Substitute:

```math
\int xe^{x^2}\,dx=\frac12\int e^u\,du=\frac12e^u+C=\frac12e^{x^2}+C.
```

The factor 1/2 corrects the difference between the available x and the required 2x.

## Verification and Consistency Checks

Differentiating gives (1/2)e^{x²}·2x=xe^{x²}. Omitting 1/2 would yield twice the original integrand. The result is valid on all of ℝ.
