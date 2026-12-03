# Exercise 4. Powers and Oscillation

## Problem Statement

Analyze

```math
\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.
```

For each sequence, describe the type of behavior and justify your answer.

## Theoretical Background and Concepts

For 0<q<1, qⁿ→0; for q>1, qⁿ→+∞. A convergent sequence must give the same limit along every subsequence. A shrinking bound can force convergence despite oscillation.

## Step-by-Step Solution

(2/3)ⁿ is positive, decreasing, and tends to zero. (3/2)ⁿ is positive, increasing, and tends to +∞. The sequence (−1)ⁿ alternates between 1 at even indices and −1 at odd indices, so it has no limit.

For the last sequence, its sign alternates but its magnitude shrinks:

```math
-\frac1n\le\frac{(-1)^n}{n}\le\frac1n.
```

Both bounds tend to zero, so (−1)ⁿ/n→0 by the squeeze theorem.

## Verification and Consistency Checks

For the growing sequence, Bernoulli's inequality gives (1+1/2)ⁿ≥1+n/2→∞; taking reciprocals proves (2/3)ⁿ→0. For the last sequence, |(−1)ⁿ/n−0|=1/n: given ε>0, n>1/ε ensures the error is below ε. The two constant subsequence limits ±1 verify nonconvergence of (−1)ⁿ.
