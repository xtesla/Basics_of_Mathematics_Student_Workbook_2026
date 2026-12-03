# Exercise 3 - Vector Normalization

## Problem Statement

For $v=(3,4)$ find a unit vector $e$ with the same direction and orientation. Check that $\|e\|=1$, reconstruct $v$ in the form $v=\|v\|e$, and explain what changes during normalization and what remains unchanged.

## Theoretical Background and Concepts

A unit vector has length 1. Dividing a nonzero vector by its positive length preserves its direction and orientation.

## Step-by-Step Solution

```math
\|v\|=\sqrt{3^2+4^2}=5,\qquad e=\frac v{\|v\|}=(3/5,4/5).
```

Normalization changes the length to one but not the direction.

## Verification and Consistency Checks

```math
\|e\|=\sqrt{9/25+16/25}=1,\qquad 5e=(3,4)=v.
```
