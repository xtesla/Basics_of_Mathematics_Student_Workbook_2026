# Problem 7. Integration by Parts as Reversing the Product Rule

## Problem Statement

Compute

```math
\int xe^x\,dx.
```

First write the product differentiation rule and, on that basis, explain the meaning of the integration-by-parts formula. Verify the result by differentiation.

## Theoretical Background and Concepts

The product rule is (uv)'=u'v+uv'. Integrating and rearranging gives ∫u v' dx=uv−∫u'v dx, or ∫u dv=uv−∫v du.

## Step-by-Step Solution

Choose u=x, du=dx, dv=eˣdx and v=eˣ. Then

```math
\int xe^x\,dx=xe^x-\int e^x\,dx=xe^x-e^x+C=e^x(x-1)+C.
```

Differentiating x reduces it to 1, so the remaining integral is simpler. The formula transfers one differentiation from v to u while preserving the original product identity.

## Verification and Consistency Checks

Differentiate the unsimplified answer:

```math
\frac d{dx}(xe^x-e^x)=e^x+xe^x-e^x=xe^x.
```

The two extra exponential terms cancel, checking the sign in the integration-by-parts formula.
