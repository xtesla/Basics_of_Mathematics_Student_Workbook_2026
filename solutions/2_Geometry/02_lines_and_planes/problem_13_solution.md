# Exercise 13. Closest Point on a Plane

## Problem Statement

Find the point on the plane $x+2y+2z=4$ closest to $P=(3,0,0)$. Give the distance and check that the segment joining the two points is perpendicular to the plane.

## Theoretical Background and Concepts

The shortest segment to a plane follows its normal. If H=P−αn, enforce the plane equation to find α.

## Step-by-Step Solution

Here n=(1,2,2), ‖n‖²=1+4+4=9 and n·P=3. Substitute H=P−αn into n·H=4:

```math
3-9\alpha=4\Longrightarrow\alpha=-\frac19.
```

Thus

```math
H=(3,0,0)+\frac19(1,2,2)=\left(\frac{28}9,\frac29,\frac29\right).
```

The distance is

```math
d=\|H-P\|=\frac19\sqrt{1+4+4}=\frac13.
```


## Verification and Consistency Checks

At H, x+2y+2z=(28+4+4)/9=4. The joining vector H−P=(1/9)n is perpendicular to the plane. For any other plane point X, H−P is perpendicular to X−H, so ‖X−P‖²=‖H−P‖²+‖X−H‖²≥1/9. This also proves minimality.
