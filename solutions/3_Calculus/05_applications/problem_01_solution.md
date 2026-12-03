# Problem 1. Motion — from Position to Velocity

## Problem Statement

The position of a point is described by

```math
s(t)=t^3-6t^2+9t+2,\qquad t\ge0.
```


1. Determine the velocity and acceleration.
2. Find the times at which the point stops.
3. Determine on which intervals the point moves in the positive direction of the axis and on which intervals it moves in the negative direction.

## Theoretical Background and Concepts

Velocity is the derivative of position, and acceleration is the derivative of velocity. The sign of velocity indicates direction; a stop occurs when velocity is zero.

## Step-by-Step Solution

Differentiate the position:

```math
v(t)=s'(t)=3t^2-12t+9=3(t-1)(t-3),\quad a(t)=v'(t)=6t-12.
```

Set v=0: the point stops at t=1 and t=3. For 0≤t<1, both factors are negative and v>0. For 1<t<3 their signs differ and v<0. For t>3 both are positive and v>0. Thus motion is in the positive direction on [0,1) and (3,∞), and in the negative direction on (1,3). At the stopping instants the velocity is zero, so neither direction is assigned.

## Verification and Consistency Checks

Test v(0)=9>0, v(2)=−3<0 and v(4)=9>0. The positions s(0)=2, s(1)=6 and s(3)=2 agree with increasing position, then decreasing position. Acceleration is −6 at t=1 and 6 at t=3, consistent with the direction reversals.
