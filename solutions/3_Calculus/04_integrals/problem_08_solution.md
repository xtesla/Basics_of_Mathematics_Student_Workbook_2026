# Problem 8. Choosing the Factors in Integration by Parts

## Problem Statement

Compute

```math
\int x\cos x\,dx.
```

Before calculating, justify why it is convenient to differentiate $x$ and integrate $\cos x$, rather than the other way around.

## Theoretical Background and Concepts

Integration by parts is useful when differentiating one factor simplifies it and integrating the other remains easy. Differentiating x gives 1; integrating cos x gives sin x.

## Step-by-Step Solution

Choose u=x, du=dx, dv=cos x dx, v=sin x. Therefore

```math
\int x\cos x\,dx=x\sin x-\int\sin x\,dx=x\sin x+\cos x+C.
```

Choosing to integrate x instead would produce a factor x² and an integral involving x² sin x, which is more complicated. The chosen order removes the polynomial factor from the remaining integral.

## Verification and Consistency Checks

Differentiation gives

```math
\frac d{dx}(x\sin x+\cos x)=\sin x+x\cos x-\sin x=x\cos x.
```

This also checks the plus sign on the final cosine term.
