# Exercise 8 - Linear Combination and Checking the Result

## Problem Statement

Check whether $w=(5,1)$ can be written as
```math
w=au+bv,
```
where $u=(1,1)$ and $v=(2,-1)$. If so, find $a,b$, reconstruct $w$ from them, and explain the geometric meaning of the existence of such coefficients.

## Theoretical Background and Concepts

A linear combination $au+bv=w$ gives one equation for each component.

## Step-by-Step Solution

```math
a(1,1)+b(2,-1)=(a+2b,a-b)=(5,1).
```

From $a-b=1$, $a=1+b$. Substituting into $a+2b=5$ gives $1+3b=5$, so $b=4/3$ and $a=7/3$.

Geometrically, $w$ can be reached by adding scaled displacements in the directions of $u$ and $v$.

## Verification and Consistency Checks

```math
\frac73(1,1)+\frac43(2,-1)=(7/3+8/3,7/3-4/3)=(5,1).
```
