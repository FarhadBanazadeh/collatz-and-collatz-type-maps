# The Reduced (⌊7k/6⌋ + 5)/6 Collatz-Type Domain — V1

![Research](https://img.shields.io/badge/Research-Number%20Theory-blue)
![Version](https://img.shields.io/badge/Version-V1-orange)
![Verification](https://img.shields.io/badge/Verification-10%5E10-green)
![Convergence](https://img.shields.io/badge/Finite%20Convergence-100%25-green)
![Arithmetic](https://img.shields.io/badge/Arithmetic-128--bit-blue)
![Fixed Point](https://img.shields.io/badge/Positive%20Fixed%20Point-1-purple)
![Status](https://img.shields.io/badge/Global%20Convergence-Conjecture-orange)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24550398.svg)](https://doi.org/10.5281/zenodo.24550398)

## 1. Research Overview

**The Reduced (⌊7k/6⌋ + 5)/6 Collatz-Type Domain with Convergence to 1 for Every Starting Value up to 10¹⁰**

*Complete Power-of-6 Reduction, Residue Algebra, Critical Multiplicative Statistics, Cycle Constraints, and Exhaustive Convergence Verification*

**Author:** Farhad Banazadeh  
**Affiliation:** Independent Mathematical Researcher  
**Version:** V1  
**Date:** November 26, 2026  
**Manuscript length:** 21 pages  
**DOI:** [10.5281/zenodo.24550398](https://doi.org/10.5281/zenodo.24550398)

This manuscript investigates a generalized Collatz-type dynamical system based on a floor transformation followed by complete removal of all powers of the composite base 6.

The research combines exact residue algebra, composite-base valuation densities, deterministic growth estimates, inverse-branch classification, periodic-orbit identities, critical multiplicative statistics, and extensive computational verification.

The reported production computation follows every positive starting integer through 10¹⁰ to its first arrival at 1.

All ten billion starting values were successfully classified, with no unresolved cases and no reported arithmetic overflow exceptions.

Universal convergence remains a conjecture.

## 2. Definition of the Reduced Map

Let

```math
\mathbb N_+=\{1,2,3,\ldots\}.
```

Define the floor transformation

```math
G(n)=\left\lfloor\frac{7n}{6}\right\rfloor+5.
```

Equivalently,

```math
G(n)=n+\left\lfloor\frac n6\right\rfloor+5.
```

For a positive integer x, define the composite-base valuation

```math
v_6(x)=\max\{j\geq0:6^j\mid x\}.
```

The complete reduction operator is

```math
Q(x)=\frac{x}{6^{v_6(x)}}.
```

The investigated dynamical map is

```math
\boxed{T(n)=Q(G(n))=\frac{G(n)}{6^{v_6(G(n))}}}.
```

Every output belongs to the reduced state space

```math
D=\{n\in\mathbb N_+:6\nmid n\}.
```

The division notation in the manuscript title denotes complete power-of-6 reduction, not unconditional division by 6.

## 3. Composite-Base Valuation

Unlike a prime-adic valuation, the composite-base valuation satisfies

```math
v_6(x)=\min\{v_2(x),v_3(x)\}.
```

It is not additive in general.

For example,

```math
v_6(2)=v_6(3)=0,
```

while

```math
v_6(6)=1.
```

Consequently, the reduced state space D is not the multiplicative group of units modulo 6.

Both 2 and 3 belong to D.

This distinction is essential when interpreting the residue algebra and inverse branches of the map.

## 4. Three Input Conventions

The manuscript distinguishes three input conventions.

| Convention | Definition | Input domain |
|---|---|---|
| I | T = Q composed with G | All positive integers |
| II | T composed with Q | All positive integers, initially normalized |
| III | Restriction of T to D | Reduced positive integers |

All three conventions agree on D and have the same periodic cycles.

Global convergence to 1 is equivalent for these three conventions, although individual stopping times may differ.

The reported production computation uses **Convention I**, without initial normalization.

In particular, starting integers divisible by 6 are included in the exhaustive computation.

## 5. Distinction from Single-Division Dynamics

A different map removes at most one factor of 6 during each iteration:

```math
S(n)=\begin{cases}
G(n)/6,&6\mid G(n),\\
G(n),&6\nmid G(n).
\end{cases}
```

This is a distinct dynamical system.

For example,

```math
G(27)=36,
```

so that

```math
T(27)=1,\qquad S(27)=6.
```

The reported exhaustive convergence verification applies to complete reduction T, not to the single-division map S.

## 6. Exact Residue Algebra

Write

```math
n=6q+r,\qquad 0\leq r\leq5.
```

Then

```math
G(n)=7q+r+5.
```

Equivalently,

```math
6G(n)=7n+30-r.
```

Define

```math
e(n)=v_6(G(n)),
```

```math
a(n)=1+e(n),
```

and

```math
c_r=30-r.
```

The exact affine representation is

```math
\boxed{6^{a(n)}T(n)=7n+c_r}.
```

The residue-dependent constants are:

| Initial residue modulo 6 | Affine constant |
|---:|---:|
| 0 | 30 |
| 1 | 29 |
| 2 | 28 |
| 3 | 27 |
| 4 | 26 |
| 5 | 25 |

The exponent e counts explicit removable powers of 6.

The exponent a includes the additional denominator arising from the affine representation of the floor transformation.

## 7. Unique Positive Fixed Point

The map satisfies

```math
T(1)=1.
```

Indeed,

```math
G(1)=6.
```

Suppose m is a positive fixed point.

Since

```math
G(m)>m,
```

a fixed point must satisfy

```math
e(m)\geq1.
```

The fixed-point equation gives

```math
(6^{e(m)}-1)m=\left\lfloor\frac m6\right\rfloor+5.
```

Therefore,

```math
5m\leq\frac m6+5,
```

which implies

```math
m\leq\frac{30}{29}.
```

Since m is a positive integer,

```math
\boxed{m=1}.
```

Thus 1 is the unique positive fixed point of the map.

This theorem does not exclude nontrivial cycles of greater period globally.

## 8. Principal Research Contributions

- Exact definition of complete power-of-6 reduction.
- Distinction between three input conventions.
- Separation of complete reduction from single-division dynamics.
- Exact residue-dependent affine representation.
- Proof of uniqueness of the positive fixed point.
- Exact natural-density laws for removable powers of 6.
- Conditional exponent laws within initial residue classes.
- Joint exponent and output-residue densities.
- Exact increasing and decreasing step dichotomy.
- Deterministic bounds for consecutive non-brake steps.
- Complete inverse-branch classification.
- Exact periodic-orbit identities.
- Necessary logarithmic constraints on cycles.
- Finite search bounds for prescribed cycle periods.
- Critical arithmetic-mean multiplicative statistics.
- Negative logarithmic drift in the spatial density model.
- Exact orbit logarithmic balance.
- Exhaustive convergence verification through 10¹⁰.
- Extensive stopping-time and peak statistics.
- Complete historical record tables.
- Checked wide-integer computational methodology.
- Reproducible source and aggregate documentation.
- Formulation of a global convergence conjecture.

## 9. Numerical Examples

Each arrow denotes one complete reduced iteration.

### Starting Value 2

```math
2\to7\to13\to20\to28\to37\to8\to14\to21
```

```math
\to29\to38\to49\to62\to77\to94\to19\to27\to1.
```

The first arrival at 1 occurs after 17 reduced steps.

### Starting Value 3

```math
3\to8\to14\to21\to29\to38\to49
```

```math
\to62\to77\to94\to19\to27\to1.
```

The first arrival at 1 occurs after 12 reduced steps.

### Starting Value 12

```math
12\to19\to27\to1.
```

### Immediate Predecessors of 1

```math
27\to1,\qquad181\to1,\qquad1107\to1.
```

These follow from

```math
G(27)=36=6^2,
```

```math
G(181)=216=6^3,
```

```math
G(1107)=1296=6^4.
```

Selected stopping times reported in the manuscript are:

| Starting value | Reduced steps to 1 |
|---:|---:|
| 1 | 0 |
| 2 | 17 |
| 3 | 12 |
| 4 | 41 |
| 5 | 37 |
| 6 | 18 |
| 7 | 16 |
| 8 | 11 |
| 9 | 40 |
| 10 | 36 |
| 12 | 3 |
| 27 | 1 |
| 181 | 1 |
| 1107 | 1 |

## 10. Exact Power-of-6 Densities

A brake event occurs whenever

```math
e(n)\geq1.
```

Equivalently,

```math
q+r+5\equiv0\pmod6.
```

The six brake residue classes modulo 36 are

```math
n\equiv1,6,17,22,27,32\pmod{36}.
```

For every fixed initial residue r and every positive integer j, the congruence

```math
7q+r+5\equiv0\pmod{6^j}
```

has exactly one solution class for q modulo the indicated modulus.

Consequently, the exact natural-density tail law is

```math
\boxed{\Pr(e\geq j)=6^{-j}}.
```

The corresponding exponent distribution is

```math
\boxed{\Pr(e=j)=\frac{5}{6^{j+1}},\qquad j\geq0}.
```

Its moments satisfy

```math
\mathbb E[e]=\frac15,
```

```math
\mathrm{Var}(e)=\frac6{25}.
```

The brake probability is

```math
\Pr(e\geq1)=\frac16.
```

The conditional mean exponent at a brake is

```math
\mathbb E[e\mid e\geq1]=\frac65.
```

These are exact spatial natural-density laws.

They are not assertions of independent exponent symbols along individual deterministic trajectories.

## 11. Conditional Residue and Exponent Laws

The same exponent distribution holds conditional on every fixed initial residue modulo 6.

For a prescribed output residue

```math
s\in\{1,2,3,4,5\}
```

and exponent j, the corresponding congruence is

```math
7q+r+5\equiv6^js\pmod{6^{j+1}}.
```

There is exactly one solution class for q.

The joint conditional density is therefore

```math
\boxed{\Pr(e=j,\ T(n)\equiv s\pmod6\mid n\equiv r\pmod6)=6^{-(j+1)}}.
```

Summing over the five possible output residues recovers the exponent distribution.

Summing over all nonnegative exponents gives the uniform spatial output-residue law on the five nonzero residue classes modulo 6.

## 12. Deterministic Growth and Brake Events

If no power of 6 is removed, then

```math
e(n)=0\quad\Longrightarrow\quad T(n)>n.
```

If a brake occurs, then

```math
T(n)\leq\frac{7n+30}{36}.
```

For every n at least 2,

```math
\frac{7n+30}{36}\lt n.
```

Thus every brake strictly decreases the current state, except at the fixed point 1.

After h consecutive non-brake steps, the manuscript establishes

```math
\boxed{n_h\leq\left(\frac76\right)^h(n_0+30)-30}.
```

A brake event need not produce a state below the original starting value.

This distinction separates local contraction from first descent relative to the seed.

## 13. Complete Inverse-Branch Classification

Let y belong to D.

Every direct predecessor x satisfies

```math
\boxed{x=\frac{6^ay-c}{7}},
```

where

```math
a\geq1,\qquad c\in\{25,26,27,28,29,30\}.
```

The necessary congruence condition is

```math
c\equiv6^ay\pmod7.
```

The reconstructed predecessor must satisfy

```math
x\geq1.
```

Its initial residue is automatically determined by

```math
x\equiv30-c\pmod6.
```

Since y is not divisible by 6, the reconstructed branch has exactly the prescribed full exponent a.

For predecessors restricted to D, the value c = 30 is excluded.

Because

```math
6\equiv-1\pmod7,
```

inverse-branch admissibility depends on the parity of a, the residue of y modulo 7, and the positivity condition.

This criterion enumerates all direct inverse branches, including predecessors divisible by 6 when the full positive-integer domain is used.

## 14. Exact Periodic-Orbit Identity

For a periodic orbit of length L, write

```math
6^{a_i}x_{i+1}=7x_i+c_i.
```

Define cumulative exponents by

```math
A_j=\sum_{i=0}^{j-1}a_i,
```

and

```math
A=A_L.
```

Successive substitution yields the exact cycle identity

```math
\boxed{(6^A-7^L)x_0=\sum_{j=0}^{L-1}7^{L-1-j}6^{A_j}c_j}.
```

Every term on the right-hand side is positive.

Consequently,

```math
6^A>7^L,
```

and hence

```math
\boxed{\frac AL>\log_6 7}.
```

For the fixed point 1, the parameters are

```math
a=2,\qquad c=29,
```

which satisfy

```math
36-7=29.
```

## 15. Logarithmic Cycle Balance and Finite Search Bounds

Multiplying the exact step ratios around a periodic orbit gives

```math
\boxed{\frac AL=\log_6 7+\frac{1}{L\log6}\sum_{i=0}^{L-1}\log\left(1+\frac{c_i}{7x_i}\right)}.
```

Let m be the minimum state of a periodic orbit.

Since every periodic state belongs to D, its affine correction is at most 29.

The manuscript obtains

```math
\boxed{m\leq\frac{29}{6^{A/L}-7}}.
```

For a prescribed period L, define

```math
A_{\min}(L)=\lfloor L\log_6 7\rfloor+1.
```

Then a finite cycle-minimum search bound is

```math
m\leq\frac{29}{6^{A_{\min}(L)/L}-7}.
```

This gives a finite search region for every fixed period.

It does not establish a uniform finite bound over all possible periods.

## 16. Critical Multiplicative Statistics

The large-state asymptotic multiplier is

```math
M_e=\frac{7}{6^{e+1}}.
```

Using the exact spatial exponent law, the moment identity is

```math
\boxed{\mathbb E[M_e^s]=\frac{5\cdot7^s}{6^{s+1}-1},\qquad s>-1}.
```

In particular,

```math
\boxed{\mathbb E[M_e]=1}.
```

Thus the asymptotic multiplicative model is critical in arithmetic mean.

The second moment is

```math
\mathbb E[M_e^2]=\frac{245}{215}>1.
```

The multiplier variance is therefore positive.

These statements concern the asymptotic multiplier, not the exact finite-state ratio including the positive affine correction.

## 17. Negative Logarithmic Drift

The logarithmic mean is

```math
\boxed{\mathbb E[\log M_e]=\log7-\frac65\log6\lt0}.
```

The logarithmic variance is

```math
\mathrm{Var}(\log M_e)=\frac6{25}(\log6)^2.
```

The coexistence of arithmetic mean one and negative logarithmic mean provides a natural probabilistic interpretation of typical contraction accompanied by occasional extreme excursions.

The spatial density model does not establish the required exponent frequencies along every individual orbit.

In particular, negative logarithmic drift is not a proof of universal convergence.

## 18. Exact Orbit Logarithmic Identity

For an orbit

```math
x_{i+1}=T(x_i),
```

the exact logarithmic balance is

```math
\log\frac{x_t}{x_0}
=t\log\frac76
-(\log6)\sum_{i=0}^{t-1}e_i
+\sum_{i=0}^{t-1}\log\left(1+\frac{c_i}{7x_i}\right).
```

The identity separates three contributions:

- Deterministic multiplicative growth.
- Contraction from explicit power-of-6 reductions.
- Positive residue-dependent affine corrections.

It is an exact deterministic identity and does not require a probabilistic independence assumption.

## 19. Stopping Times and Computational Conventions

The time to first arrival at 1 is

```math
\tau(n)=\min\{t\geq0:T^t(n)=1\}.
```

For n greater than 1, define the first strict descent time by

```math
\sigma(n)=\min\{t\geq1:T^t(n)\lt n\}.
```

If the relevant event never occurs, the corresponding stopping time is infinite.

The stored first-descent sentinel for seed 1 is zero.

For a convergent trajectory, the first-repeat time is

```math
R(n)=\tau(n)+1.
```

The reduced peak includes the starting value and the final state.

The raw peak is the maximum unreduced value G encountered before arrival at 1.

The pre-descent peak includes the seed and the first lower state.

The first peak step is the earliest step attaining the reduced maximum.

The elementary operation count is

```math
\tau(n)+\sum_{i=0}^{\tau(n)-1}e_i.
```

This differs from the stored reduced-step count.

## 20. Finite Convergence and Strong Induction

If every integer in the interval from 2 through N has a finite strict descent time, then every positive integer through N converges to 1 by strong induction.

The production computation establishes the stronger direct-arrival condition: every tested starting integer is followed to its first arrival at 1.

Consequently, the reported finite result excludes every nontrivial positive cycle whose minimum state is at most 10¹⁰.

It does not exclude cycles lying entirely above the verified starting interval.

## 21. Exhaustive Computational Verification

The reported exhaustive computation covers

```math
1\leq n\leq10^{10}.
```

Every positive starting integer is included, without initial normalization.

### Aggregate Results

| Quantity | Reported result |
|---|---:|
| Upper verification bound | 10,000,000,000 |
| Total starting values | 10,000,000,000 |
| Starts reaching 1 | 10,000,000,000 |
| Finite convergence percentage | 100% |
| Unresolved starting values | 0 |
| Reported overflow exceptions | 0 |
| 256-bit recoveries | 0 |
| Total reduced steps | 1,111,754,393,632 |
| Total explicit divisions by 6 | 230,116,116,597 |
| Total elementary operations | 1,341,870,510,229 |
| Maximum raw-value bit length | 66 |

The computation uses checked 128-bit arithmetic.

These results are exhaustive within the stated finite starting interval.

They are not a proof of convergence for all positive integers.

## 22. Complete Extremal Record Summary

| Metric | Maximum | First attaining seed |
|---|---:|---:|
| First descent | 431 | 8,650,975,572 |
| Time to 1 | 651 | 3,376,286,280 |
| First repeat | 652 | 3,376,286,280 |
| Reduced peak | 33,442,769,767,863,706,165 | 6,304,490,126 |
| Raw peak | 39,016,564,729,174,323,864 | 6,304,490,126 |
| Pre-descent peak | 33,442,769,767,863,706,165 | 6,304,490,126 |
| First peak step | 420 | 7,182,515,868 |
| Brake events | 62 | 9,591,367,412 |
| Explicit divisions | 70 | 3,376,286,280 |
| Maximum exponent | 13 | 6,042,717,702 |
| Longest non-brake run | 126 | 8,409,062,754 |
| Longest brake run | 12 | 5,569,617,981 |
| First lower value | 9,851,538,872 | 9,992,258,454 |
| Peak/start ratio | 5.30459547e+09 | 6,304,490,126 |
| Pre-descent peak/start ratio | 5.30459547e+09 | 6,304,490,126 |

The exact maximum peak-to-start ratio is

```math
\boxed{\frac{33442769767863706165}{6304490126}}.
```

Its approximate value is

```math
5.30459547\times10^9.
```

## 23. Empirical Means and Population Standard Deviations

| Metric | Mean | Population SD |
|---|---:|---:|
| First descent | 7.1084726 | 9.3830277 |
| Time to 1 | 111.17544 | 43.289947 |
| First repeat | 112.17544 | 43.289947 |
| Reduced peak | 1.0393629e+11 | 6.039058e+14 |
| Raw peak | 1.2125901e+11 | 7.0455677e+14 |
| Pre-descent peak | 8.0189224e+10 | 6.021763e+14 |
| First peak step | 9.2458775 | 13.449172 |
| Brake events | 18.790632 | 4.2632629 |
| Explicit divisions | 23.011612 | 4.0967503 |
| Maximum exponent | 2.4276428 | 0.63543524 |
| Longest non-brake run | 17.677881 | 6.5591215 |
| Longest brake run | 2.2903753 | 0.64135029 |
| First lower value | 1.6071661e+09 | 1.5441698e+09 |
| Peak/start ratio, floored | 19.444059 | 83668.503 |
| Pre-descent peak/start ratio, floored | 14.693251 | 83491.012 |

Ratio maxima are computed using exact fractions.

The reported ratio moments use integer-floored ratios.

The large standard deviations of peak-related statistics reflect the influence of rare extreme trajectories.

## 24. Empirical Stopping-Time Percentiles

| Percentile | First descent | Time to 1 | First repeat |
|---:|---:|---:|---:|
| 50% | 4 | 105 | 106 |
| 75% | 8 | 136 | 137 |
| 90% | 16 | 169 | 170 |
| 95% | 23 | 191 | 192 |
| 99% | 46 | 238 | 239 |
| 99.9% | 90 | 299 | 300 |
| 99.99% | 138 | 359 | 360 |
| 99.999% | 192 | 419 | 420 |
| 99.9999% | 245 | 472 | 473 |

The median first-descent time is four reduced steps.

The median time to first arrival at 1 is 105 reduced steps.

These are empirical statistics over the complete verified starting interval.

## 25. Empirical Survival Counts

The manuscript reports the following stopping-time survival counts.

| Threshold | First-descent count | Time-to-1 count |
|---:|---:|---:|
| 10 | 1,938,067,013 | 9,999,961,842 |
| 20 | 730,354,359 | 9,997,336,389 |
| 50 | 90,665,152 | 9,560,101,234 |
| 100 | 6,587,481 | 5,584,931,820 |
| 150 | 613,574 | 1,755,536,922 |
| 200 | 70,958 | 369,308,406 |
| 300 | 990 | 9,741,462 |
| 400 | 15 | 216,937 |
| 500 | 0 | 2,036 |
| 600 | 0 | 23 |

The manuscript includes a logarithmic-scale comparison of the empirical first-descent and time-to-1 survival functions.

These finite empirical distributions do not establish an asymptotic stopping-time distribution theorem.

## 26. Observed Exponent Frequencies

The pooled full-trajectory brake fraction is

```math
0.169017831609.
```

The pooled mean exponent is

```math
0.206984670279.
```

The corresponding spatial predictions are

```math
\frac16,\qquad\frac15.
```

The observed exponent counts are:

| Exponent e | Observed count | Observed fraction |
|---:|---:|---:|
| 0 | 923,848,076,738 | 0.830982168 |
| 1 | 150,509,288,946 | 0.135379981 |
| 2 | 33,261,578,291 | 0.0299180993 |
| 3 | 3,558,303,374 | 0.00320062002 |
| 4 | 497,685,052 | 0.000447657374 |
| 5 | 62,877,038 | 0.0000565565905 |
| 6 | 12,780,380 | 0.0000114956865 |
| 7 | 3,536,492 | 0.00000318100115 |
| 8 | 215,124 | 0.000000193499573 |
| 9 | 45,739 | 0.0000000411412811 |
| 10 | 5,954 | 0.00000000535549941 |
| 11 | 410 | 0.000000000368786489 |
| 12 | 90 | 0.0000000000809531318 |
| 13 | 4 | 0.00000000000359791697 |

The manuscript compares these frequencies with the exact spatial law

```math
\Pr(e=j)=\frac5{6^{j+1}}.
```

Pooled trajectory observations are correlated.

Repeated visits to common low states may substantially influence the observed frequencies.

They must not be treated as independent statistical trials.

## 27. Observed Residue Transition Matrix

The following matrix pools all starting residue groups.

Entries are expressed in billions of transitions and rounded to four decimal places.

| Current residue | Output 1 | Output 2 | Output 3 | Output 4 | Output 5 |
|---:|---:|---:|---:|---:|---:|
| 0 | 0.3333 | 0.3333 | 0.3333 | 0.3333 | 0.3333 |
| 1 | 42.0348 | 53.1679 | 50.4839 | 38.4618 | 37.3247 |
| 2 | 49.3336 | 49.2855 | 46.3186 | 45.0545 | 48.6283 |
| 3 | 49.7474 | 44.6212 | 38.5057 | 40.1927 | 46.1376 |
| 4 | 50.2621 | 42.1578 | 40.9292 | 39.7910 | 42.4028 |
| 5 | 38.0951 | 47.3882 | 40.9672 | 50.0429 | 38.7532 |

Output residue zero is absent by definition.

The exact transition counts are retained in the computational aggregate.

These are pooled transition counts, not a normalized stochastic transition matrix or a proof of Markov independence.

## 28. Extremal Trajectory: Longest First Descent

**Starting value:** 8,650,975,572

| Quantity | Result |
|---|---:|
| First descent | 431 |
| Time to 1 | 514 |
| First lower value | 1,664,883,713 |
| Reduced peak | 3,179,307,343,037,679 |
| First peak step | 118 |
| Raw peak | 3,709,191,900,210,630 |
| Explicit divisions | 57 |
| Maximum exponent | 4 |

The deepest brake first occurs at input 1,107, with raw value 1,296.

This trajectory illustrates that a positive orbit can remain above its original seed for hundreds of reduced iterations despite eventually reaching 1.

## 29. Extremal Trajectory: Longest Time to 1

**Starting value:** 3,376,286,280

| Quantity | Result |
|---|---:|
| Time to 1 | 651 |
| First repeat | 652 |
| First descent | 205 |
| First lower value | 1,761,199,847 |
| Reduced peak | 11,715,927,211,467 |
| First peak step | 111 |
| Raw peak | 13,668,581,746,716 |
| Explicit divisions | 70 |
| Maximum exponent | 3 |

The deepest brake first occurs at input 1,183,746,495,843, with raw value 1,381,037,578,488.

This seed attains both the maximum time to 1 and the maximum total number of explicit divisions in the verified interval.

## 30. Extremal Trajectory: Largest Reduced and Raw Peaks

**Starting value:** 6,304,490,126

| Quantity | Result |
|---|---:|
| Time to 1 | 349 |
| First descent | 306 |
| First lower value | 1,884,880,570 |
| Reduced peak | 33,442,769,767,863,706,165 |
| First peak step | 215 |
| Raw peak | 39,016,564,729,174,323,864 |
| Explicit divisions | 44 |
| Maximum exponent | 4 |

This trajectory also attains the maximum pre-descent peak and maximum peak-to-start ratio.

Its deepest brake first occurs at input 924,187,594, with raw value 1,078,218,864.

The maximum raw state exceeds the unsigned 64-bit integer range.

This illustrates the importance of checked wider-integer arithmetic in exhaustive trajectory computations.

## 31. Extremal Trajectory: Maximum Reduction Exponent

**Starting value:** 6,042,717,702

The trajectory reaches 1 in five reduced steps.

Its first strict descent also occurs at step five.

The reduced peak is

```math
11194880581.
```

The corresponding raw value is

```math
13060694016=6^{13}.
```

Thus the final reduction removes thirteen powers of 6 simultaneously:

```math
\boxed{T(11194880581)=1}.
```

This is the largest observed explicit reduction exponent in the verified starting interval.

## 32. Extremal Consecutive Brake and Non-Brake Runs

### Longest Non-Brake Run

**Starting value:** 8,409,062,754

| Quantity | Result |
|---|---:|
| Longest non-brake run | 126 |
| Time to 1 | 302 |
| First descent | 228 |
| First lower value | 4,222,703,840 |
| Reduced peak | 5,893,967,164,492,951,505 |
| First peak step | 167 |
| Raw peak | 6,876,295,025,241,776,760 |
| Explicit divisions | 39 |
| Maximum exponent | 3 |

### Longest Brake Run

**Starting value:** 5,569,617,981

| Quantity | Result |
|---|---:|
| Longest brake run | 12 |
| Time to 1 | 54 |
| First descent | 22 |
| First lower value | 4,595,706,459 |
| Reduced peak | 104,187,211,109 |
| First peak step | 19 |
| Raw peak | 121,551,746,298 |
| Explicit divisions | 18 |
| Maximum exponent | 2 |

These examples illustrate the substantial variation in local growth and contraction patterns within the verified finite interval.

## 33. Computational Environment

The reported production computation used the following environment.

| Component | Configuration |
|---|---|
| Computer | MacBook Pro, 2012 |
| Memory | 8 GB RAM |
| Threads | 4 |
| Compiler | Apple LLVM 10.0.0 |
| Python | 2.7.16 |
| Primary arithmetic | Checked unsigned 128-bit |
| Exception replay | Checked 256-bit bound |
| Block size | 1,000,000 seeds |
| Total blocks | 10,000 |
| Reused initial blocks | 100 |
| Maximum blocks per manager invocation | 16 |
| Step cap | 1,000,000 |

The first 100 blocks were reused from the earlier 100-million-start computation.

The remaining production continuation extended the verified interval to ten billion starting integers.

### Reported Execution Times

| Computational stage | Elapsed time |
|---|---|
| Main continuation | 13 h 53 min 15.161 s |
| Final analysis | 1 h 29 min 15.710 s |

These times exclude the initial 100-million-start computation.

## 34. Checked Arithmetic and Computational Integrity

Before evaluating

```math
G(n)=n+\left\lfloor\frac n6\right\rfloor+5,
```

the production engine checks the unsigned 128-bit safety condition

```math
n\leq2^{128}-1-\left\lfloor\frac n6\right\rfloor-5.
```

The computational methodology includes:

- Checked wide-integer arithmetic.
- Complete removal of powers of 6.
- Cycle tracking.
- Explicit step limits.
- Separate overflow-exception replay.
- Exact integer sums and squared sums.
- Wide aggregate accumulators.
- Exact fractional comparison of ratio maxima.
- Block-level checkpoint management.
- Configuration consistency checks.
- SHA-256 engine and block-file checks.
- Validation of completed block files.
- Sealed computational manifests.

No overflow exceptions or 256-bit recoveries were reported.

## 35. Aggregate Consistency and Provenance

The manuscript reports several aggregate consistency checks.

| Verification component | Reported result |
|---|---|
| Aggregate and final aggregate | Agreement |
| Exact sums and squared sums | Agreement |
| Recorded maxima | Agreement |
| Histogram consistency | Nine histograms checked |
| Transition edge families | Three families agree in total count |
| Exponent totals | Agreement with aggregate |
| Manifest interval coverage | No gaps in block names |
| Unresolved starts | Zero |

The manuscript explicitly states that the underlying 10,000 individual block files and original production executable were not supplied for its drafting audit.

Their original hashes therefore could not be independently authenticated during that audit.

The reported production computation is not an independent rerun of ten billion starting values.

This distinction is retained to preserve the scientific scope and provenance of the computational result.

## 36. Computational Reproducibility

The manuscript provides commands for a fresh computational run.

### Build the Computational Engine

```bash
clang++ -O3 -std=c++11 -pthread collatz765_v3_managed.cpp \
  -o collatz765_v3_managed
```

### Run the Exhaustive Computation

```bash
python run765_fast.py ./collatz765_v3_managed \
  10000000000 1000000 4 fresh765
```

### Finalize the Computational Results

```bash
python finalize765.py fresh765
```

### Check the Compressed Record-Orbit Archive

```bash
gzip -t fresh765/final_record_orbits.csv.gz
```

The finalizer imports the supporting module

```text
records765.py
```

which must accompany the primary computational programs.

The build command is a proposed reproducible build rather than an independently authenticated record of the original compiler invocation.

A newly compiled executable with a different SHA-256 hash cannot resume the original sealed computation.

A fresh run should be performed in a separate directory.

Aggregate values and record histories provide comparison targets for independent reproduction.

The computational engine's internal version designation is distinct from the manuscript's public V1 designation.

## 37. Historical Record Archive

The reported historical archive contains:

| Quantity | Count |
|---|---:|
| Strict record events | 79,150 |
| Distinct record-setting seeds | 78,869 |

These counts include initial bookkeeping records.

The first-lower-value record staircase dominates the record-event count and is retained electronically rather than reproduced in full in the manuscript.

The record-orbit archive stores:

- Starting seed.
- Reduced iteration step.
- Input state.
- Raw unreduced value.
- Removed exponent.
- Reduced output state.

The manuscript contains fourteen historical record appendices.

| Appendix | Record category |
|---|---|
| A | First descent |
| B | Time to 1 |
| C | First repeat |
| D | Reduced peak |
| E | Raw peak |
| F | Pre-descent peak |
| G | First peak step |
| H | Brake events |
| I | Explicit divisions |
| J | Maximum exponent |
| K | Longest non-brake run |
| L | Longest brake run |
| M | Peak/start ratio |
| N | Pre-descent peak/start ratio |

## 38. Historical First-Descent Records

The complete first-descent record table reported in Appendix A is:

| First attaining seed | Record first descent |
|---:|---:|
| 1 | 0 |
| 2 | 17 |
| 4 | 41 |
| 158 | 49 |
| 192 | 66 |
| 540 | 103 |
| 7,935 | 133 |
| 15,246 | 203 |
| 1,238,556 | 220 |
| 3,293,294 | 232 |
| 5,249,040 | 276 |
| 21,744,660 | 324 |
| 172,797,876 | 346 |
| 356,024,436 | 353 |
| 1,670,711,244 | 399 |
| 5,457,677,089 | 402 |
| 5,695,710,726 | 403 |
| 6,948,855,216 | 405 |
| 8,534,499,705 | 412 |
| 8,650,975,572 | 431 |

These are strict historical records within the verified finite interval.

## 39. Historical Time-to-1 Records

The complete time-to-1 record table reported in Appendix B is:

| First attaining seed | Record time to 1 |
|---:|---:|
| 1 | 0 |
| 2 | 17 |
| 4 | 41 |
| 11 | 43 |
| 48 | 45 |
| 88 | 56 |
| 158 | 66 |
| 192 | 85 |
| 456 | 91 |
| 540 | 125 |
| 1,494 | 130 |
| 2,923 | 149 |
| 7,935 | 174 |
| 8,068 | 177 |
| 15,246 | 225 |
| 42,318 | 230 |
| 99,614 | 243 |
| 221,652 | 252 |
| 274,980 | 259 |
| 375,064 | 280 |
| 409,020 | 333 |
| 834,204 | 340 |
| 978,408 | 341 |
| 3,152,088 | 343 |
| 3,696,864 | 344 |
| 5,249,040 | 394 |
| 5,870,772 | 425 |
| 8,796,798 | 434 |
| 12,437,807 | 455 |
| 25,366,890 | 462 |
| 60,358,505 | 468 |
| 126,850,658 | 476 |
| 145,630,566 | 497 |
| 381,369,186 | 507 |
| 440,284,500 | 514 |
| 861,876,480 | 532 |
| 1,079,093,142 | 553 |
| 2,537,576,402 | 584 |
| 2,791,156,626 | 598 |
| 3,376,286,280 | 651 |

The corresponding first-repeat records have the same attaining seeds and record values increased by one.

The remaining historical record tables are retained in the research manuscript and associated computational materials.

## 40. Banazadeh's Global Convergence Conjecture

The manuscript formulates the following conjecture.

**Every positive integer eventually reaches 1 under the complete power-of-6 reduced map.**

Formally,

```math
\boxed{\forall n\in\mathbb N_+,\ \exists t\geq0:\ T^t(n)=1}.
```

Since

```math
T(1)=1,
```

every convergent trajectory remains at 1 after its first arrival.

The conjecture proposes that 1 is the unique periodic attractor and that every positive orbit reaches it.

The reported exhaustive computation supports the conjecture for all starting integers through 10¹⁰.

The conjecture remains open beyond the finite verified range.

## 41. Relationship to the Classical Collatz Problem

The proposed qualitative outcome resembles the classical Collatz conjecture: every positive starting integer is conjectured to reach a distinguished terminal attractor.

However, the present map is a mathematically distinct dynamical system.

It uses:

- A floor-based transformation.
- A positive additive offset.
- Complete reduction by powers of a composite base.
- A different residue structure.
- Different multiplicative statistics.
- A unique fixed point as its conjectured universal attractor.

No conjugacy with the classical Collatz map is established.

Neither conjecture is claimed to imply the other.

## 42. Related Research

A related manuscript by the author is:

*The Reduced (⌊6k/5⌋ + 1)/5 Collatz-Type Domain with One Observed Attractor up to 10¹¹.*

[DOI: 10.5281/zenodo.22856438](https://doi.org/10.5281/zenodo.22856438)

The earlier floor-6/5 study provides an organizational precedent for the present research.

The current floor-7/6 study concerns a different map and independent numerical data.

In particular, the present production computation follows complete trajectories to 1 rather than terminating at first strict descent.

## 43. Scientific Scope and Limitations

The manuscript distinguishes between the following categories.

| Research component | Scientific status |
|---|---|
| Residue algebra | Exact identities |
| Positive fixed-point uniqueness | Proven theorem |
| Composite-base exponent densities | Exact natural-density laws |
| Inverse-branch classification | Exact arithmetic characterization |
| Cycle identities | Necessary algebraic constraints |
| Fixed-period search bounds | Exact finite bounds |
| Critical multiplier moments | Exact spatial-model identities |
| Negative logarithmic drift | Exact spatial-model identity |
| Trajectory exponent frequencies | Finite empirical statistics |
| Convergence through 10¹⁰ | Reported exhaustive computation |
| Historical record maxima | Finite computational records |
| Universal convergence | Open conjecture |

The manuscript does not establish:

- Universal convergence for every positive integer.
- Absence of all nontrivial cycles globally.
- Absence of divergent trajectories beyond the verified range.
- Independent exponent symbols along deterministic orbits.
- A universal orbit-frequency theorem.
- A uniform finite cycle-minimum bound over all periods.
- An asymptotic stopping-time distribution.
- Universal convergence of the single-division variant.
- Equivalence with the classical Collatz conjecture.
- Independent authentication of every original production block.
- An independent rerun of the entire ten-billion-start computation.

The exact analytical results, finite computational evidence, probabilistic interpretation, and global conjecture must remain distinct.

## 44. Research Materials and Computational Archive

The Version 1 research materials are preserved through GitHub and the original Zenodo publication.

### Research Manuscript and LaTeX Source

The following materials are maintained in this research directory:

- Original Version 1 research manuscript (PDF).
- Revised LaTeX source.
- Comprehensive mathematical and computational documentation (README.md).

### Original Zenodo Computational Archive

The original computational ZIP archive associated with Version 1 is distributed as a GitHub Release asset because its size exceeds the standard browser-based repository upload limit.

**[Download the Original Computational Archive (ZIP)](https://github.com/FarhadBanazadeh/collatz-and-collatz-type-maps/releases/download/floor-7k-6-plus-5-div-6-v1/Farhad_Banazadeh_Zenodo24550398_Reduced_Floor_7k_over_6_plus_5_over_6_Collatz_Type_up_to_1e10_Computational_Pack.zip)**

**[GitHub Release — Version 1](https://github.com/FarhadBanazadeh/collatz-and-collatz-type-maps/releases/tag/floor-7k-6-plus-5-div-6-v1)**

### Original Archival Publication

- Publication platform: Zenodo
- Version: V1
- Publication date: November 26, 2026
- DOI: 10.5281/zenodo.24550398

**[Original Zenodo Publication](https://doi.org/10.5281/zenodo.24550398)**

The Zenodo DOI remains the canonical archival reference for this research version.

The GitHub Release provides an additional distribution channel for the original computational archive, supporting research accessibility, long-term preservation, and computational reproducibility.

## 45. Publication and Citation

**Banazadeh, Farhad (2026).**

*The Reduced (⌊7k/6⌋ + 5)/6 Collatz-Type Domain with Convergence to 1 for Every Starting Value up to 10¹⁰.*

*Complete Power-of-6 Reduction, Residue Algebra, Critical Multiplicative Statistics, Cycle Constraints, and Exhaustive Convergence Verification.*

Version V1. November 26, 2026. Zenodo.

https://doi.org/10.5281/zenodo.24550398

### BibTeX

```bibtex
@misc{banazadeh2026reducedfloor765v1,
  author = {Banazadeh, Farhad},
  title = {The Reduced Floor-Based (7k/6 + 5)/6
           Collatz-Type Domain with Convergence to 1
           for Every Starting Value up to 10^10},
  year = {2026},
  month = {nov},
  publisher = {Zenodo},
  version = {V1},
  doi = {10.5281/zenodo.24550398},
  url = {https://doi.org/10.5281/zenodo.24550398}
}
```

## 46. Foundational References

1. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *American Mathematical Monthly*, 92, 3–23.

2. Lagarias, J. C. (Ed.). (2010). *The Ultimate Challenge: The 3x + 1 Problem*. American Mathematical Society.

3. Banazadeh, F. (2026). *The Reduced (⌊6k/5⌋ + 1)/5 Collatz-Type Domain with One Observed Attractor up to 10¹¹*. [Zenodo](https://doi.org/10.5281/zenodo.22856438).

## 47. Author and Research Profiles

**Farhad Banazadeh**  
Independent Mathematical Researcher

- [ORCID — 0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- [DataCite Commons](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- [OEIS Research Profile](https://oeis.org/wiki/User:Farhad_Banazadeh)
- [GitHub Research Profile](https://github.com/FarhadBanazadeh)
- [Main Collatz Research Repository](../)

## 48. Research Keywords

Collatz-Type Maps · Generalized Collatz Dynamics · Floor Functions · Composite-Base Reduction · Power-of-6 Reduction · Residue Algebra · Composite Valuations · Natural Density · Fixed-Point Uniqueness · Inverse Branches · Diophantine Cycle Identities · Logarithmic Cycle Balance · Critical Multiplicative Statistics · Negative Logarithmic Drift · First Descent · Total Stopping Time · First Repeat · Extreme Trajectories · Historical Records · Exhaustive Convergence Verification · Checked 128-Bit Arithmetic · Computational Number Theory · Reproducible Research · Global Convergence Conjecture

---

**Farhad Banazadeh | Independent Mathematical Research | V1 | November 2026**
