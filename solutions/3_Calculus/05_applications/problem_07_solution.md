# Problem 7. Exponential Growth

## Problem Statement

Assume the model

```math
N(t)=N_0e^{kt},\qquad k>0.
```


1. Verify by differentiation that the model satisfies the relation $N'(t)=kN(t)$.
2. Find the population doubling time.
3. Explain why the doubling time does not depend on $N_0$.

## Theoretical Background and Concepts

A population model assumes N₀>0. The exponential's derivative is proportional to itself. Doubling time is the duration T required to multiply the population by 2.

## Step-by-Step Solution

Differentiate:

```math
N'(t)=N_0e^{kt}\cdot k=kN(t).
```

For doubling from the initial population, solve

```math
N(T)=2N_0\Longrightarrow N_0e^{kT}=2N_0\Longrightarrow e^{kT}=2.
```

Take logarithms:

```math
kT=\ln2\Longrightarrow T=\frac{\ln2}{k}.
```

The positive N₀ cancels, so the doubling time depends only on k. If time is measured in a chosen unit, k has reciprocal-time units and T has that time unit.

## Verification and Consistency Checks

For every starting time t,

```math
\frac{N(t+T)}{N(t)}=e^{kT}=e^{\ln2}=2.
```

Thus the same duration doubles any current population, not only N₀. If N₀=0 the population remains zero and a positive-population doubling time is not meaningful; this is why N₀>0 is stated.
