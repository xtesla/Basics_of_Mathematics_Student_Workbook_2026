# Problem 13. A Multi-Layer Composition

## Problem Statement

For

```math
f(x)=e^{\sin(x^2)}
```

compute the derivative. First write the layers

```math
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
```

and explain why differentiation moves through them in the reverse order.

## Theoretical Background and Concepts

A nested composition is differentiated from the outside inward, multiplying each local derivative. Each factor is evaluated at the input of its own layer.

## Step-by-Step Solution

The layers are x→u=x²→v=sin u→eᵛ. Their derivatives are du/dx=2x, dv/du=cos u, and d(eᵛ)/dv=eᵛ. Starting with the outer exponential and then passing inward gives

```math
f'(x)=e^{\sin(x^2)}\cos(x^2)\,2x.
```

The order of recognition is reversed because the outermost operation acts on the result of all inner operations. Multiplication then combines their rates of change.

## Verification and Consistency Checks

Since f>0, ln f=sin(x²). Differentiating gives f'/f=2x cos(x²), and multiplying by f recovers the answer. Also f is even, and the formula gives f'(0)=0, consistent with symmetry.
