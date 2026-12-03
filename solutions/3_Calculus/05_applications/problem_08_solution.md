# Problem 8. Number of Requests Handled by a Server

## Problem Statement

The rate at which requests arrive at a server during the first 5 minutes is described by the function

```math
r(t)=100+20t\quad [\text{requests/min}],\qquad 0\le t\le5.
```


1. Compute the total number of requests that arrived during this time.
2. Compute the average rate of incoming requests over this interval.
3. Compare the average rate with the values $r(0)$ and $r(5)$.

## Theoretical Background and Concepts

Integrating a rate over time gives the accumulated quantity. Divide that quantity by elapsed time to obtain the average rate. Units distinguish the two answers.

## Step-by-Step Solution

The total arrivals over five minutes are

```math
R=\int_0^5(100+20t)\,dt=\left[100t+10t^2\right]_0^5=500+250=750\text{ requests}.
```

The average rate is

```math
r_{\mathrm{avg}}=\frac{750}{5}=150\text{ requests/min}.
```

The endpoint rates are r(0)=100 and r(5)=200 requests/min; the average lies halfway between them because the rate changes linearly.

## Verification and Consistency Checks

The trapezoid area is [(100+200)/2]·5=750 requests, agreeing with the integral. The bounds 100·5≤R≤200·5 give 500≤750≤1000. These are arrivals; the problem gives no separate service rate from which to infer completions or waiting time.
