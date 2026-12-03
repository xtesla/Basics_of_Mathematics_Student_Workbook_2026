# Exercise 9. Distances

## Problem Statement

Compute:
1. the distance from $P=(2,3)$ to the line $3x+4y-10=0$,
2. the distance from $Q=(2,-1,3)$ to the plane $2x-2y+z-4=0$.

Compare the two formulas and explain their common connection with the normal direction.

## Theoretical Background and Concepts

For a line or plane written n·X+c=0, the distance from P is |n·P+c|/‖n‖. The numerator measures the normal displacement multiplied by the normal's length.

## Step-by-Step Solution

For the line the normal is (3,4), of length 5:

```math
d_1=\frac{|3\cdot2+4\cdot3-10|}{\sqrt{3^2+4^2}}=\frac{|6+12-10|}{5}=\frac85.
```

For the plane the normal is (2,−2,1), of length 3:

```math
d_2=\frac{|2\cdot2-2(-1)+3-4|}{\sqrt{2^2+(-2)^2+1^2}}=\frac{|4+2+3-4|}{3}=\frac53.
```

Both formulas take the absolute value of the component in the unit normal direction; only the number of coordinates differs.

## Verification and Consistency Checks

Construct feet by removing the normal component. For the line,

```math
H_1=(2,3)-\frac8{25}(3,4)=\left(\frac{26}{25},\frac{43}{25}\right),\quad3H_{1x}+4H_{1y}-10=\frac{78+172-250}{25}=0.
```

Its distance from P is (8/25)·5=8/5. For the plane,

```math
H_2=(2,-1,3)-\frac59(2,-2,1)=\left(\frac89,\frac19,\frac{22}9\right).
```

The plane expression is (16−2+22−36)/9=0, and ‖Q−H₂‖=(5/9)·3=5/3.
