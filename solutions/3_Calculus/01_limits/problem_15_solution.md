# Exercise 15. Observation Versus Proof

## Problem Statement

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

## Theoretical Background and Concepts

Tables and sketches suggest limits but do not control all sufficiently close or sufficiently large arguments. Pair the observations with an analytical argument.

## Step-by-Step Solution

Choose the sequence aₙ=(4n²−3n+1)/(2n²+5n−7) from Exercise 1, and the function g(x)=(x²−4x+3)/(x−3) from Exercise 7.

| n | aₙ |
|---:|---:|
| 10 | 1.526749 |
| 100 | 1.937296 |
| 1000 | 1.993524 |
| 10000 | 1.999350 |

| x from left | g(x) | x from right | g(x) |
|---:|---:|---:|---:|
| 2.9 | 1.9 | 3.1 | 2.1 |
| 2.99 | 1.99 | 3.01 | 2.01 |
| 2.999 | 1.999 | 3.001 | 2.001 |

Qualitative sketches:
```text
 a_n                         g(x)
 2  - - - - - - - -         2.1 |       /
          . . .              2  |     o  hole at (3,2)
       .                    1.9 |   /
    .                           +----------> x
 +-----------------> n                3
```
The sequence samples rise toward 2. The function is the line y=x−1 with a hole at (3,2), approaching 2 from both sides.

## Verification and Consistency Checks

Analytically, aₙ−2=(−13n+15)/(2n²+5n−7)→0 after division by n². Also g(x)=x−1 for x≠3, so |g(x)−2|=|x−3|→0. These arguments apply to all sufficiently large n and all sufficiently close domain points. A finite table or sketch alone cannot establish that universal behavior.
