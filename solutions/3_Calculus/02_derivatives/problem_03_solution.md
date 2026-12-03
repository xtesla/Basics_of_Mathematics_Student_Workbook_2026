# Problem 3. The Product Rule — Why Is It Needed?

## Problem Statement

For

```math
f(x)=(x^2+1)e^x
```

compute the derivative. Then compare the correct result with the incorrect idea

```math
f'(x)\stackrel{?}{=}(2x)e^x
```

and explain which term is missing.

## Theoretical Background and Concepts

For a product uv, (uv)'=u'v+uv'. Both factors vary with x, so both contributions must be included.

## Step-by-Step Solution

Take u=x²+1, u'=2x, v=eˣ, v'=eˣ. Then

```math
f'(x)=2xe^x+(x^2+1)e^x=e^x(x^2+2x+1)=e^x(x+1)^2.
```

The proposed 2xeˣ includes only u'v. It misses uv'=(x²+1)eˣ, the contribution from the changing exponential.

## Verification and Consistency Checks

At x=0 the correct derivative is 1, but the proposed derivative is 0. Directly,

```math
\frac{(h^2+1)e^h-1}{h}=\frac{e^h-1}h+he^h\longrightarrow1+0=1.
```

This checks the missing term using the definition at a simple point.
