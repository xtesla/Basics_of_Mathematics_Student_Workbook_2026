# Problem 3. A Box Made from Cardboard

## Problem Statement

From a $30\text{ cm}\times40\text{ cm}$ sheet, squares of side length $x$ are cut from the corners and the edges are folded up to form an open box.

Write the volume as a function of $x$, determine the physically meaningful domain, and find the value of $x$ for which the volume is greatest.

## Theoretical Background and Concepts

After corner cuts, the box height is x and the base dimensions are 30−2x and 40−2x. All dimensions must be positive. Compare all critical points with the physical domain.

## Step-by-Step Solution

The volume in cm³ is

```math
V(x)=x(30-2x)(40-2x)=1200x-140x^2+4x^3.
```

The physical domain is 0<x<15 cm. Differentiate and solve:

```math
V'(x)=1200-280x+12x^2=4(3x^2-70x+300),
```


```math
x=\frac{70\pm\sqrt{4900-3600}}6=\frac{35\pm5\sqrt{13}}3.
```

The smaller root is x*=(35−5√13)/3≈5.657415 cm. The larger root is approximately 17.675919 cm, outside the domain. Since V' is positive before x* and negative from x* to 15, the smaller root gives the global maximum.

The optimal base dimensions are approximately 18.685171 cm by 28.685171 cm, and the maximum volume is approximately 3032.302466 cm³.

## Verification and Consistency Checks

The endpoint limits V(0)=V(15)=0 for the extended polynomial cannot beat the positive interior volume. Also V''(x)=24x−280, so V''(x*)=−40√13<0. Nearby feasible cuts x=5 and x=6 give volumes 3000 and 3024 cm³, respectively, both below the optimum.
