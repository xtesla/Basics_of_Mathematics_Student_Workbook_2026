# Problem 15. Recovering a Function from Its Derivative and a Condition

## Problem Statement

The function $F$ satisfies

```math
F'(x)=2xe^{x^2}
```

and

```math
F(0)=3.
```


1. Recognize the method needed to find the function $F$.
2. Determine the entire family of functions with the given derivative.
3. Use the condition $F(0)=3$ to determine the correct constant.
4. Verify the final result by differentiation and substitution of $x=0$.

## Theoretical Background and Concepts

The factor 2x is the derivative of the exponent x², so substitution reverses the chain rule. An initial condition selects one constant from the antiderivative family.

## Step-by-Step Solution

Let u=x², du=2x dx. Then

```math
F(x)=\int2xe^{x^2}\,dx=\int e^u\,du=e^{x^2}+C.
```

Apply F(0)=3:

```math
e^0+C=3\Longrightarrow1+C=3\Longrightarrow C=2.
```

Thus the required function is F(x)=e^{x²}+2 for all real x.

## Verification and Consistency Checks

Differentiating gives F'(x)=e^{x²}·2x, the required derivative. Also F(0)=1+2=3. Any two functions with this derivative differ by a constant on ℝ, so the initial condition determines this solution uniquely.
