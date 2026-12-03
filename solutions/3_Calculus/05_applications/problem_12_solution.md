# Problem 12. Complete Model and Computer Verification

## Problem Statement

A museum wants to create a rectangular exhibition room next to an existing straight wall. The side along the wall does not need to be built. The remaining three sides are to be constructed to two different standards: the two sides perpendicular to the wall cost $300\ \mathrm{PLN/m}$ each, while the side parallel to the wall costs $500\ \mathrm{PLN/m}$. The budget is $30\,000\ \mathrm{PLN}$.

Build a model that maximizes the area of the room and prepare a complete analysis containing:

- definition of variables and units,
- mathematical model,
- domain resulting from the problem statement,
- computation of the derivative,
- determination and verification of the optimum,
- interpretation of the result,
- graph of the objective function,
- numerical verification of several values near the optimum found.

Finally, indicate which part of the solution required modeling the problem and which part was only the execution of the calculation. Produce the graph and computer calculations only after completing the mathematical solution, and treat them as verification.

## Theoretical Background and Concepts

Choose dimensions and units before differentiating. Increasing a positive dimension increases area, so an optimum with a fixed maximum budget uses the full budget. The graph and computer table below are prepared only after the mathematical optimum is established.

## Step-by-Step Solution

Let x meters be the length of each perpendicular side, and y meters the length of the constructed parallel side. The existing wall supplies the fourth side. The cost constraint is

```math
2(300)x+500y=30000\quad\Longrightarrow\quad y=60-\frac65x.
```

The geometry requires x>0 and y>0, hence 0<x<50. The area model is

```math
A(x)=xy=60x-\frac65x^2\quad[\mathrm m^2].
```

Differentiate and solve:

```math
A'(x)=60-\frac{12}{5}x=0\Longrightarrow x=25.
```

For x<25 the derivative is positive, and for x>25 it is negative. Since A''=−12/5<0, the critical point is a strict maximum. More strongly,

```math
A(x)=750-\frac65(x-25)^2\le750.
```

Therefore the unique global optimum is x=25 m and y=30 m, with maximum area 750 m². Two 25 m perpendicular sides and one 30 m parallel side use the entire budget. Their unequal lengths reflect the unequal costs per meter.

The mathematical solution is now complete. The following graph and computer calculations verify it.

![Area of the exhibition room as a function of perpendicular side length](problem_12_area.svg)

| x (m) | y=60−1.2x (m) | Area (m²) | Cost (PLN) |
|---:|---:|---:|---:|
| 23 | 32.4 | 745.2 | 30000 |
| 24 | 31.2 | 748.8 | 30000 |
| 24.5 | 30.6 | 749.7 | 30000 |
| 25 | 30 | 750 | 30000 |
| 25.5 | 29.4 | 749.7 | 30000 |
| 26 | 28.8 | 748.8 | 30000 |
| 27 | 27.6 | 745.2 | 30000 |

Defining the two dimensions, translating the three side costs, and choosing 0<x<50 were the modeling steps. Differentiating the resulting quadratic, solving A'=0, and evaluating the area were the calculation steps.

## Verification and Consistency Checks

At the proposed dimensions, 2·300·25+500·30=15000+15000=30000 PLN and area=25·30=750 m². Every nearby table value respects the same budget and has smaller area. The identity A(25+h)=750−1.2h² proves this for all feasible h, not only the sample values. The graph has open endpoints at x=0 and 50 because those dimensions would give degenerate rooms; the maximum is at the interior vertex (25,750).
