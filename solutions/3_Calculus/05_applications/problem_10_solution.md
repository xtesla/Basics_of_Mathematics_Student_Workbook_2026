# Problem 10. A Cable Through Water and Land

## Problem Statement

Point $A$ lies on one bank of a river of width $100$ m, and point $B$ lies on the other bank, $500$ m along the bank from the point directly opposite $A$.

The cost per meter of cable underwater is twice the cost per meter of cable on land.

Build a cost function depending on the point where the cable comes out of the water, determine the domain, and find the solution that minimizes the cost.

## Theoretical Background and Concepts

Use the standard model of straight parallel banks and a route with one straight underwater segment from A to an exit E on the opposite bank, then a straight land segment to B. Let the land cost be c>0 per meter, so underwater cost is 2c per meter.

## Step-by-Step Solution

Let O be directly opposite A. Measure x along the far bank from O toward B, where OB=500 m. The river width is AO=100 m. Pythagoras gives AE=√(10000+x²). For an exit between O and B the land length is EB=500−x, so

```math
C(x)=c\left(2\sqrt{10000+x^2}+500-x\right),\quad0\le x\le500.
```

If exits anywhere on the straight bank are allowed, the full formula is c[2√(10000+x²)+|500−x|] for x∈ℝ. For x<0 its derivative is negative, so moving toward 0 reduces cost; for x>500 its derivative is positive, so moving toward 500 reduces cost. Thus restricting the search to [0,500] loses no optimum.

On the interior,

```math
\frac{C'(x)}c=\frac{2x}{\sqrt{10000+x^2}}-1.
```

Set this to zero. Since x≥0, squaring introduces no negative solution:

```math
2x=\sqrt{10000+x^2}\Longrightarrow3x^2=10000\Longrightarrow x_* =\frac{100}{\sqrt3}\approx57.735027\ \mathrm m.
```

The underwater length is 200/√3≈115.470054 m; the land length is 500−100/√3≈442.264973 m. The minimum cost is c(500+100√3)≈673.205081c.

## Verification and Consistency Checks

The second derivative is C''(x)/c=20000/(10000+x²)^{3/2}>0 on [0,500], so this is the unique minimum. Endpoint costs are C(0)=700c and C(500)=200√26·c≈1019.803903c, both larger. At x*, 2x*/√(10000+x*²)=1, checking the unsquared derivative equation.
