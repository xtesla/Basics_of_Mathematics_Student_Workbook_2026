# Problem 5. Distance from Velocity

## Problem Statement

The velocity of a car during the first five seconds is described by the function

```math
v(t)=4t+2\quad [\mathrm{m/s}].
```


Compute the distance traveled and explain why the integral of velocity gives the change in position.

Then answer what would have to be changed in the reasoning if the velocity also took negative values.

## Theoretical Background and Concepts

Since velocity is the rate of position change, its integral accumulates displacement. Distance is ∫|v|dt and equals displacement when velocity is nonnegative throughout the interval.

## Step-by-Step Solution

On 0≤t≤5, v(t)=4t+2≥2>0, so no direction reversal occurs. Thus distance and displacement agree:

```math
D=\int_0^5(4t+2)\,dt=\left[2t^2+2t\right]_0^5=50+10=60\ \mathrm m.
```

The units are (m/s)·s=m. The integral gives s(5)−s(0) by the fundamental theorem because s'=v.

If velocity took negative values, ∫v dt would still give displacement. To obtain distance, locate sign changes, split the interval there, and integrate |v|, counting each traveled segment positively.

## Verification and Consistency Checks

Velocity increases linearly from 2 to 22 m/s, so its average is (2+22)/2=12 m/s. Over five seconds the trapezoid area is 12·5=60 m, independently checking the result. Negative velocity would invalidate this identification of signed area with distance unless absolute values were used.
