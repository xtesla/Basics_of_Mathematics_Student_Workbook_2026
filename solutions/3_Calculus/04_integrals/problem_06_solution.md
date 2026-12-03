# Problem 6. When Does a Logarithm Appear from an Integral?

## Problem Statement

Compute

```math
\int\frac{2x}{x^2+5}\,dx.
```

Identify the denominator as a candidate for substitution, compare the numerator with its derivative, and explain the source of the logarithm in the result.

## Theoretical Background and Concepts

The pattern g'/g integrates to ln|g| where g≠0, since the derivative of ln|g| is g'/g. Check the sign of the inside before dropping absolute values.

## Step-by-Step Solution

The denominator suggests u=x²+5; its derivative du=2x dx matches the numerator. Thus

```math
\int\frac{2x}{x^2+5}\,dx=\int\frac1u\,du=\ln|u|+C=\ln(x^2+5)+C.
```

The absolute value can be removed because x²+5>0 for every real x. The logarithm appears because 1/u has logarithmic, rather than power-rule, antiderivative.

## Verification and Consistency Checks

By the chain rule, d[ln(x²+5)]/dx=(1/(x²+5))·2x, the original integrand. The denominator never vanishes, so both the integrand and this family are defined on ℝ.
