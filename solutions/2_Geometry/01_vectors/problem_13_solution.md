# Exercise 13 - Do Four Points Lie in One Plane?

## Problem Statement

Given
```math
A=(0,0,0),\qquad B=(1,2,0),\qquad C=(0,1,1),\qquad D=(2,5,1).
```

1. Construct $\overrightarrow{AB}$ and $\overrightarrow{AC}$.
2. Find $n=\overrightarrow{AB}\times\overrightarrow{AC}$.
3. Construct $\overrightarrow{AD}$ and check whether $\overrightarrow{AD}\cdot n=0$.
4. Based on this, decide whether $D$ lies in the plane determined by $A,B,C$, and justify the criterion.

## Theoretical Background and Concepts

A point lies in the plane through $A,B,C$ if its displacement from $A$ is perpendicular to a nonzero normal of that plane.

## Step-by-Step Solution

```math
\overrightarrow{AB}=(1,2,0),\quad \overrightarrow{AC}=(0,1,1),\quad n=(2(1)-0(1),0(0)-1(1),1(1)-2(0))=(2,-1,1).
```

```math
\overrightarrow{AD}=(2,5,1),\quad \overrightarrow{AD}\cdot n=2(2)+5(-1)+1(1)=0.
```

Thus $D$ lies in the plane.

## Verification and Consistency Checks

A second check is $2AB+AC=(2,4,0)+(0,1,1)=(2,5,1)=AD$. This expresses $AD$ directly in terms of the two plane directions.
