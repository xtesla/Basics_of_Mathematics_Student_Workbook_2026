# Exercise 12. Recognizing a Surface from Cross-Sections

## Problem Statement

A certain surface has the following properties:
- the cross-section $z=0$ is a point,
- for $z>0$, the cross-sections $z=\text{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Theoretical Background and Concepts

To propose an equation from sections, choose one whose fixed-height traces and vertical traces have the required forms. One valid example is sufficient; the conditions need not determine a unique surface.

## Step-by-Step Solution

Choose z=x²+y². At z=0, x²+y²=0 forces x=y=0, so the section is one point. At z=c>0, x²+y²=c is a circle of radius √c, which increases with c.

Any vertical plane through the z-axis can be parameterized by x=u cos θ, y=u sin θ. Substituting gives

```math
z=u^2\cos^2\theta+u^2\sin^2\theta=u^2.
```

Thus every such vertical trace is a parabola. The proposed surface is a circular paraboloid.

## Verification and Consistency Checks

At heights 1,4,9, the radii are 1,2,3, confirming growth. The formula z=u² works for all θ, not only the two coordinate planes. More generally z=a(x²+y²) with a>0 would also satisfy the stated properties.
