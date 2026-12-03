# Problem 3. Recognizing Basic Antiderivatives

## Problem Statement

Compute

```math
\int\left(2e^x+3\cos x-4\sin x\right)\,dx.
```

Match each term with a known derivative and verify the entire result with one differentiation.

## Theoretical Background and Concepts

Use the known derivatives (eˣ)'=eˣ, (sin x)'=cos x, and (cos x)'=−sin x. Integration is linear.

## Step-by-Step Solution

Match each term with an antiderivative:

```math
\int2e^x\,dx=2e^x,\quad\int3\cos x\,dx=3\sin x,\quad\int(-4\sin x)\,dx=4\cos x.
```

Therefore the full family is

```math
2e^x+3\sin x+4\cos x+C,\qquad x\in\mathbb R.
```


## Verification and Consistency Checks

One differentiation of the full answer gives 2eˣ+3 cos x−4 sin x. The cosine term has a positive coefficient in the antiderivative because its derivative contributes the required negative sine term.
