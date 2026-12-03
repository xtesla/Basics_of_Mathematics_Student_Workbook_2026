# Problem 9. Minimizing the Material Used for a Can

## Problem Statement

A closed cylinder has fixed volume $V$.

1. Write the volume constraint.
2. Eliminate one of the variables.
3. Express the surface area as a function of the radius $r$.
4. Find the relation between the height $h$ and the radius $r$ for which the material usage is minimal.

Interpret the obtained relation geometrically.

## Theoretical Background and Concepts

For a closed cylinder, the material area includes two circular ends and the curved side. Assume V>0 and eliminate height using the volume constraint.

## Step-by-Step Solution

The constraint is V=πr²h, with r>0,h>0. Thus h=V/(πr²). Surface area becomes

```math
S(r)=2\pi r^2+2\pi rh=2\pi r^2+\frac{2V}{r},\qquad r>0.
```

Differentiate:

```math
S'(r)=4\pi r-\frac{2V}{r^2}=\frac{4\pi r^3-2V}{r^2}.
```

Setting S'=0 gives r³=V/(2π), so

```math
r_* =\left(\frac{V}{2\pi}\right)^{1/3},\qquad h_* =\frac{V}{\pi r_*^2}=2r_*.
```

The minimum-material cylinder has height equal to its diameter.

## Verification and Consistency Checks

Since S''(r)=4π+4V/r³>0 for all r>0, the critical point is the unique global minimum. Also S→∞ as r→0⁺ or r→∞, ruling out better limiting shapes. Substituting h=2r into V=πr²h gives V=2πr³, exactly the critical-point equation. For example, V=2π gives r=1,h=2 and area 6π.
