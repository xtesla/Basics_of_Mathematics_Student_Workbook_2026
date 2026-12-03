# Problem 2. Maximum Area of a Rectangle

## Problem Statement

A rectangle has perimeter $40$.

1. Write its area as a function of the length of one side.
2. Determine the domain of this function resulting from the geometry of the problem.
3. Find the dimensions that give the maximum area.
4. Justify that the point found actually gives a maximum.

## Theoretical Background and Concepts

Use the perimeter constraint to express the second side in terms of the first. A physical rectangle has two positive side lengths; a maximum must be checked over this domain.

## Step-by-Step Solution

Let the side lengths be x and y. From 2x+2y=40, y=20−x. Thus

```math
A(x)=x(20-x)=20x-x^2,\qquad0<x<20.
```

Differentiate:

```math
A'(x)=20-2x=0\Longrightarrow x=10.
```

Then y=10 and A=100 square units. For x<10 the derivative is positive; for x>10 it is negative. Hence the square 10 by 10 gives the unique global maximum.

## Verification and Consistency Checks

Completing the square gives A(x)=100−(x−10)²≤100, confirming the global bound and equality condition. Its perimeter is 2·10+2·10=40. As x approaches either endpoint 0 or 20, area tends to zero, consistent with a degenerate rectangle.
