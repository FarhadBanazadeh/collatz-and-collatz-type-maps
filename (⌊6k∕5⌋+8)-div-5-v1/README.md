# The Reduced (⌊6k / 5⌋ + 8)/5 Collatz-Type Domain with Convergence to 2 for Every Starting Value up to 10¹⁰

### Complete Power-of-5 Reduction, Residue Algebra, Critical Multiplicative Statistics, Cycle Constraints, and Exhaustive Convergence Verification

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24577617.svg)](https://doi.org/10.5281/zenodo.24577617)
![Version](https://img.shields.io/badge/Version-V1-blue)
![Domain](https://img.shields.io/badge/Domain-Collatz--Type-orange)
![Verification](https://img.shields.io/badge/Reported_Verification-10%5E10-green)
![Attractor](https://img.shields.io/badge/Fixed_Point-2-purple)
![Conjecture](https://img.shields.io/badge/Global_Convergence-Open-red)

## 1. Research information

- **Author:** Farhad Banazadeh
- **Version:** V1
- **Date:** November 27, 2026
- **DOI:** [10.5281/zenodo.24577617](https://doi.org/10.5281/zenodo.24577617)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **Research areas:** Number theory, arithmetic dynamics, generalized Collatz problems, computational mathematics, valuation theory, and discrete dynamical systems.
- **Research status:** Research preprint with reported exhaustive finite computational verification and an open global convergence conjecture.

## 2. Overview

This research introduces and investigates a reduced Collatz-type dynamical system constructed from a floor-based affine transformation followed by complete removal of powers of 5.

The map has exactly one positive fixed point, namely 2.

The reported exhaustive computational investigation establishes arrival at 2 for every positive starting integer through ten billion.

The theoretical framework includes:

- Exact residue algebra.
- Complete power-of-5 reduction.
- Exact spatial exponent densities.
- Conditional output-residue laws.
- Algebraic inverse branches.
- Periodic-orbit identities.
- Finite-period cycle bounds.
- Critical arithmetic multiplier moments.
- Negative logarithmic spatial drift.
- Stopping-time distributions.
- Historical trajectory records.
- Computational reproducibility.

Global convergence over all positive integers remains conjectural.

## 3. Definition of the dynamical system

Define the raw transformation by

```math
G(n)=\left\lfloor\frac{6n}{5}\right\rfloor+8.
```

Equivalently,

```math
G(n)=n+\left\lfloor\frac{n}{5}\right\rfloor+8.
```

For a positive integer x, define the complete power-of-5 reduction operator

```math
Q(x)=\frac{x}{5^{v_5(x)}}.
```

Here, the 5-adic valuation is

```math
v_5(x)=\max\left\{j\geq0:5^j\mid x\right\}.
```

The reduced map is

```math
T(n)=Q(G(n)).
```

Therefore,

```math
\boxed{
T(n)=
\frac{\left\lfloor6n/5\right\rfloor+8}
{5^{v_5(\left\lfloor6n/5\right\rfloor+8)}}
}
```

The reduced state space is

```math
D=\left\{n\in\mathbb Z_{>0}:5\nmid n\right\}.
```

Every output belongs to D.

## 4. Three input conventions

The manuscript distinguishes three natural conventions:

| Convention | Definition |
|---|---|
| I | T applied directly to every positive integer |
| II | T composed with initial normalization Q |
| III | T restricted to D |

The three conventions coincide on the reduced state space.

They have equivalent global convergence and periodic-orbit questions, although individual stopping times may differ.

The production computation uses Convention I.

## 5. Complete reduction versus single division

The map removes every factor of 5 from the raw value.

It is not the same as a rule that divides by 5 at most once.

For example,

```math
G(56)=75=3\cdot5^2,
\qquad T(56)=3.
```

Similarly,

```math
G(98)=125=5^3,
\qquad T(98)=1.
```

Under a single-division convention, these outputs would instead be 15 and 25.

The corresponding single-division map is therefore a distinct mathematical problem.

## 6. Exact residue algebra

Write

```math
n=5q+r,\qquad r\in\{0,1,2,3,4\}.
```

Then

```math
G(n)=6q+r+8.
```

Define

```math
e=v_5(G(n)),\qquad a=1+e,\qquad c_r=40-r.
```

The exact affine identity is

```math
\boxed{5^aT(n)=6n+c_r.}
```

The residue-dependent constants are:

| Input residue modulo 5 | Additive constant |
|---:|---:|
| 0 | 40 |
| 1 | 39 |
| 2 | 38 |
| 3 | 37 |
| 4 | 36 |

Equivalently,

```math
T(n)=\frac{6n+40-r}{5^{1+e}}.
```

This identity provides the basis for the inverse-branch, cycle, and logarithmic-balance analyses.

## 7. Unique positive fixed point

Suppose that

```math
T(m)=m.
```

A fixed point requires at least one explicit division by 5.

Consequently,

```math
(5^e-1)m=\left\lfloor\frac m5\right\rfloor+8.
```

Since e is at least 1,

```math
4m\leq\frac m5+8.
```

Therefore,

```math
m\leq\frac{40}{19}.
```

The only possible positive integer candidates are 1 and 2.

Direct evaluation gives

```math
T(1)=9,\qquad T(2)=2.
```

Hence,

```math
\boxed{2\text{ is the unique positive fixed point.}}
```

This result does not by itself exclude longer periodic orbits.

## 8. Initial stopping times

The first-arrival times at 2 for the first ten positive integers are:

| Starting integer | Reduced steps to 2 |
|---:|---:|
| 1 | 63 |
| 2 | 0 |
| 3 | 35 |
| 4 | 56 |
| 5 | 67 |
| 6 | 36 |
| 7 | 49 |
| 8 | 46 |
| 9 | 62 |
| 10 | 57 |

Each reduced step includes the raw transformation and all subsequent divisions by 5.

## 9. Complete example trajectories

### Starting value 1

```text
1 → 9 → 18 → 29 → 42 → 58 → 77 → 4
→ 12 → 22 → 34 → 48 → 13 → 23 → 7
→ 16 → 27 → 8 → 17 → 28 → 41 → 57
→ 76 → 99 → 126 → 159 → 198 → 49
→ 66 → 87 → 112 → 142 → 178 → 221
→ 273 → 67 → 88 → 113 → 143 → 179
→ 222 → 274 → 336 → 411 → 501 → 609
→ 738 → 893 → 1079 → 1302 → 314
→ 384 → 468 → 569 → 138 → 173 → 43
→ 59 → 78 → 101 → 129 → 162 → 202 → 2
```

Total reduced steps: 63.

### Starting value 3

```text
3 → 11 → 21 → 33 → 47 → 64 → 84
→ 108 → 137 → 172 → 214 → 264
→ 324 → 396 → 483 → 587 → 712
→ 862 → 1042 → 1258 → 1517 → 1828
→ 2201 → 2649 → 3186 → 3831 → 921
→ 1113 → 1343 → 1619 → 78 → 101
→ 129 → 162 → 202 → 2
```

Total reduced steps: 35.

The manuscript provides complete trajectories for starting integers 1 through 10.

## 10. Exact brake residue classes

A brake event occurs when

```math
e=v_5(G(n))\geq1.
```

Using the residue representation,

```math
q+r+8\equiv0\pmod5.
```

Equivalently,

```math
n\equiv r-5(r+8)\pmod{25}.
```

The five brake classes modulo 25 are

```math
\boxed{3,\ 7,\ 11,\ 15,\ 24.}
```

Thus the exact spatial brake density is

```math
\Pr(e\geq1)=\frac15.
```

## 11. Exact exponent distribution

For each fixed input residue, the congruence

```math
6q+r+8\equiv0\pmod{5^j}
```

has exactly one solution modulo the corresponding power of 5.

Consequently, in natural spatial density,

```math
\Pr(e\geq j)=5^{-j},
\qquad j\geq0.
```

The exact exponent law is

```math
\boxed{\Pr(e=j)=\frac4{5^{j+1}},\qquad j\geq0.}
```

Its first two moments are

```math
\mathbb E[e]=\frac14,
\qquad
\mathrm{Var}(e)=\frac5{16}.
```

The conditional mean exponent at a brake event is

```math
\mathbb E[e\mid e\geq1]=\frac54.
```

## 12. Conditional output-residue distribution

Let the output residue be

```math
s\in\{1,2,3,4\}.
```

For fixed input residue r and exponent j, the relevant congruence is

```math
6q+r+8\equiv5^js\pmod{5^{j+1}}.
```

It has exactly one solution for q modulo the corresponding modulus.

Hence,

```math
\Pr(e=j,\ T(n)\equiv s\pmod5\mid n\equiv r\pmod5)
=
5^{-(j+1)}.
```

Summing over j gives

```math
\Pr(T(n)\equiv s\pmod5\mid n\equiv r\pmod5)
=\frac14.
```

These are exact spatial density laws, not assertions of independent sampling along deterministic trajectories.

## 13. Deterministic growth and contraction

When e equals zero,

```math
T(n)=G(n)>n.
```

When e is positive,

```math
T(n)\leq\frac{6n+40}{25}.
```

For every n at least 3,

```math
\frac{6n+40}{25}\lt n.
```

Therefore every brake event strictly decreases the current state whenever that state is at least 3.

At the fixed point 2, equality occurs.

## 14. Consecutive non-brake steps

During a non-brake step,

```math
T(n)\leq\frac65n+8.
```

After h consecutive non-brake steps,

```math
\boxed{
n_h\leq
\left(\frac65\right)^h(n_0+40)-40.
}
```

Congruence conditions permit arbitrarily long finite non-brake itineraries.

This is one reason that negative average logarithmic drift cannot establish deterministic global convergence.

## 15. Algebraic inverse branches

For a reduced target y and integer a at least 1, the possible predecessors have the form

```math
x=\frac{5^ay-c}{6}.
```

Here,

```math
c\in\{36,37,38,39,40\}.
```

Admissibility requires

```math
c\equiv5^ay\pmod6,
\qquad x\geq1.
```

The input residue is

```math
x\equiv40-c\pmod5.
```

Since y is not divisible by 5, the exponent of reduction is exact.

For predecessors restricted to D, exclude c equal to 40.

Moreover,

```math
5\equiv-1\pmod6.
```

Thus the admissible inverse branches depend on the parity of a and the target residue modulo 6.

## 16. Exact periodic-orbit identity

Consider a periodic orbit of length L:

```math
x_0\to x_1\to\cdots\to x_L=x_0.
```

Write

```math
5^{a_i}x_{i+1}=6x_i+c_i.
```

Define

```math
A_0=0,\qquad
A_j=\sum_{i=0}^{j-1}a_i,\qquad
A=A_L.
```

Repeated substitution yields

```math
\boxed{
(5^A-6^L)x_0
=
\sum_{j=0}^{L-1}
6^{L-1-j}5^{A_j}c_j.
}
```

The right-hand side is positive.

Consequently,

```math
5^A>6^L.
```

Equivalently,

```math
\boxed{\frac AL>\log_5 6.}
```

For the fixed point 2, the parameters are a = 2 and c = 38, giving

```math
(25-6)\cdot2=38.
```

## 17. Logarithmic cycle balance

Multiplying the exact step ratios around a periodic orbit gives

```math
\frac AL=
\log_5 6+
\frac1{L\log5}
\sum_{i=0}^{L-1}
\log\left(1+\frac{c_i}{6x_i}\right).
```

This identity incorporates the positive additive correction that is absent from a purely multiplicative approximation.

## 18. Finite-period cycle bounds

Let m denote the minimum state of a periodic orbit.

All periodic states belong to D, so the additive constants do not exceed 39.

The logarithmic balance implies

```math
\boxed{
m\leq\frac{39}{5^{A/L}-6}.
}
```

For a fixed period L, define

```math
A_{\min}=\left\lfloor L\log_5 6\right\rfloor+1.
```

Then

```math
m\leq\frac{39}{5^{A_{\min}/L}-6}.
```

This provides a finite search bound for each prescribed period.

It does not provide a uniform bound over all possible periods.

## 19. Critical multiplicative statistics

Define the multiplicative component

```math
M_e=\frac6{5^{e+1}}.
```

Using the exact spatial exponent law,

```math
\mathbb E[M_e^s]
=
\sum_{j=0}^{\infty}
\frac4{5^{j+1}}
\left(\frac6{5^{j+1}}\right)^s.
```

For s greater than -1,

```math
\boxed{
\mathbb E[M_e^s]
=
\frac{4\cdot6^s}{5^{s+1}-1}.
}
```

In particular,

```math
\boxed{\mathbb E[M_e]=1.}
```

The second moment is

```math
\mathbb E[M_e^2]=\frac{144}{124}=\frac{36}{31}.
```

The multiplicative model is therefore critical in its arithmetic mean.

## 20. Negative logarithmic drift

The exact spatial logarithmic expectation is

```math
\boxed{
\mathbb E[\log M_e]
=
\log6-\frac54\log5\lt0.
}
```

The logarithmic variance is

```math
\mathrm{Var}(\log M_e)
=
\frac5{16}(\log5)^2.
```

Thus the arithmetic multiplier mean is exactly one, while its geometric mean is strictly below one.

This distinction provides a heuristic explanation of typical contraction together with potentially large excursions.

It is not a proof of convergence for every deterministic orbit.

## 21. Exact trajectory logarithmic identity

For a trajectory

```math
x_{i+1}=T(x_i),
```

the exact logarithmic evolution is

```math
\boxed{
\log\frac{x_t}{x_0}
=
t\log\frac65
-
(\log5)\sum_{i=0}^{t-1}e_i
+
\sum_{i=0}^{t-1}
\log\left(1+\frac{c_i}{6x_i}\right).
}
```

The final sum is a positive additive correction.

Its contribution is particularly important near the fixed point.

## 22. Stopping-time definitions

The first-arrival time at 2 is

```math
\tau(n)=\min\left\{t\geq0:T^t(n)=2\right\}.
```

The first strict descent time, when defined, is

```math
\sigma(n)=\min\left\{t\geq1:T^t(n)\lt n\right\}.
```

Seeds 1 and 2 have no strict descent before arrival at 2 and are assigned the sentinel value zero in the reported statistics.

For trajectories verified to reach 2, the first-repeat time is

```math
R(n)=\tau(n)+1.
```

The elementary operation count is

```math
E(n)=\tau(n)+\sum_{i=0}^{\tau(n)-1}e_i.
```

## 23. Trajectory measurement conventions

The production analysis records:

- First strict descent.
- First arrival at 2.
- First repeated state.
- Maximum reduced state.
- Maximum raw value.
- Maximum pre-descent state.
- Earliest step attaining the reduced peak.
- Number of brake events.
- Total explicit divisions by 5.
- Maximum reduction exponent.
- Longest consecutive non-brake run.
- Longest consecutive brake run.
- First lower state.
- Reduced peak divided by starting value.
- Pre-descent peak divided by starting value.

The reduced peak includes the initial and terminal states.

The raw peak excludes any iteration after first arrival at 2 and is zero for seed 2.

The pre-descent peak includes the first lower state, or the full path when no descent occurs.

The first peak step is the earliest attainment of the maximum.

The first lower value is zero when absent.

## 24. Finite convergence and strong induction

For a finite interval of positive starting integers, convergence can be established by strong induction if:

- The base seeds 1 and 2 reach 2.
- Every larger seed in the interval eventually reaches a strictly smaller positive integer.

The reported production computation uses the stronger direct approach of verifying first arrival at 2 for every tested seed.

It consequently excludes any nontrivial periodic orbit intersecting the tested interval, subject to the correctness of the reported computation.

## 25. Exhaustive computational verification

The reported tested interval is

```math
1\leq n\leq10^{10}.
```

| Computational result | Reported value |
|---|---:|
| Starting integers tested | 10,000,000,000 |
| Starting integers reaching 2 | 10,000,000,000 |
| Unresolved starting integers | 0 |
| 128-bit overflow events | 0 |
| Required 256-bit recovery events | 0 |
| Total reduced steps | 1,310,100,659,956 |
| Total explicit divisions | 312,112,839,450 |
| Total elementary operations | 1,622,213,499,406 |
| Maximum raw-value bit length | 63 |

The reported finite convergence statement is

```math
\boxed{
\forall n\in\{1,\ldots,10^{10}\},
\quad
\exists t\geq0:T^t(n)=2.
}
```

This statement concerns the finite tested interval and does not establish unrestricted global convergence.

## 26. Complete table of extremal records

| Metric | Maximum | First starting integer |
|---|---:|---:|
| First descent | 442 | 3,266,655,400 |
| Time to 2 | 636 | 6,595,022,240 |
| First repeat | 637 | 6,595,022,240 |
| Reduced peak | 4,040,550,242,031,169,419 | 7,829,200,759 |
| Raw peak | 4,848,660,290,437,403,310 | 7,829,200,759 |
| Pre-descent peak | 4,040,550,242,031,169,419 | 7,829,200,759 |
| First peak step | 346 | 8,293,271,275 |
| Brake events | 78 | 6,595,022,240 |
| Explicit divisions | 91 | 6,595,022,240 |
| Maximum exponent | 13 | 588,687,830 |
| Longest non-brake run | 106 | 6,015,661,261 |
| Longest brake run | 13 | 3,668,958,215 |
| First lower value | 9,934,178,938 | 9,991,924,115 |
| Peak/start ratio | 766,914,215.6 | 2,751,036,340 |
| Pre-descent peak/start ratio | 766,914,215.6 | 2,751,036,340 |

The exact maximum peak ratio is

```math
\boxed{
\frac{1054904438407152197}{1375518170}.
}
```

## 27. Empirical means and population standard deviations

| Metric | Mean | Population SD |
|---|---:|---:|
| First descent | 6.18072557 | 8.39063359 |
| Time to 2 | 131.010066 | 44.0044447 |
| First repeat | 132.010066 | 44.0044447 |
| Reduced peak | 9.21156957e+10 | 1.52818227e+14 |
| Raw peak | 1.10538835e+11 | 1.83381872e+14 |
| Pre-descent peak | 6.44880949e+10 | 1.28324089e+14 |
| First peak step | 8.27512482 | 12.1694364 |
| Brake events | 24.3178856 | 6.23094594 |
| Explicit divisions | 31.2112839 | 6.37093845 |
| Maximum exponent | 3.14829609 | 0.441474505 |
| Longest non-brake run | 17.8689984 | 5.57267642 |
| Longest brake run | 2.5087195 | 0.746850692 |
| First lower value | 1.74179089e+09 | 1.60424106e+09 |
| Peak/start ratio (floor) | 17.7275076 | 27443.5107 |
| Pre-descent peak/start ratio (floor) | 12.5311098 | 24463.4168 |

Ratio maxima are maintained as exact fractions, whereas the reported ratio moments use integer floors.

## 28. Stopping-time percentiles

| Percentile | First descent | Time to 2 | First repeat |
|---:|---:|---:|---:|
| 50% | 4 | 126 | 127 |
| 75% | 7 | 156 | 157 |
| 90% | 14 | 189 | 190 |
| 95% | 22 | 211 | 212 |
| 99% | 42 | 255 | 256 |
| 99.9% | 81 | 317 | 318 |
| 99.99% | 126 | 377 | 378 |
| 99.999% | 174 | 427 | 428 |
| 99.9999% | 224 | 474 | 475 |

## 29. Empirical survival counts

| Threshold | First descent count | Time to 2 count |
|---:|---:|---:|
| 10 | 1,610,612,730 | 9,999,978,536 |
| 20 | 582,225,668 | 9,998,508,935 |
| 50 | 63,424,825 | 9,865,668,310 |
| 100 | 3,724,067 | 7,584,927,044 |
| 150 | 297,517 | 2,989,936,915 |
| 200 | 29,958 | 719,669,974 |
| 300 | 380 | 18,747,873 |
| 400 | 14 | 343,109 |
| 500 | 0 | 3,280 |
| 600 | 0 | 67 |

The empirical survival functions are illustrated in Figure 1 of the manuscript.

## 30. Observed exponent distribution

The following counts aggregate all reduced steps in the reported production computation.

| Exponent | Observed count | Observed fraction | Exact spatial fraction |
|---:|---:|---:|---:|
| 0 | 1,066,921,804,328 | 0.814381549 | 0.8 |
| 1 | 192,567,767,255 | 0.146987001 | 0.16 |
| 2 | 33,814,239,553 | 0.0258104133 | 0.032 |
| 3 | 15,549,332,672 | 0.0118688076 | 0.0064 |
| 4 | 1,019,629,254 | 0.000778283139 | 0.00128 |
| 5 | 189,860,360 | 0.000144920437 | 0.000256 |
| 6 | 27,173,457 | 2.07415032e-05 | 5.12e-05 |
| 7 | 9,385,032 | 7.16359612e-06 | 1.024e-05 |
| 8 | 1,207,834 | 9.21939845e-07 | 2.048e-06 |
| 9 | 232,774 | 1.77676424e-07 | 4.096e-07 |
| 10 | 19,843 | 1.51461644e-08 | 8.192e-08 |
| 11 | 7,013 | 5.35302379e-09 | 1.6384e-08 |
| 12 | 473 | 3.6104096e-10 | 3.2768e-09 |
| 13 | 108 | 8.24364137e-11 | 6.5536e-10 |

The maximum observed exponent is 13.

## 31. Spatial versus trajectory-weighted statistics

| Statistic | Exact spatial prediction | Observed trajectory value |
|---|---:|---:|
| Brake frequency | 0.2 | 0.1856184514 |
| Mean exponent | 0.25 | 0.2382357700 |

The observed orbit-weighted exponent distribution differs from the exact spatial distribution.

In particular, deterministic orbit visits are not uniform independent samples from the positive integers.

Figure 2 of the manuscript compares the observed and spatial exponent distributions on a logarithmic scale.

## 32. Observed residue-transition matrix

The reported transition counts between input residues modulo 5 and reduced output residues modulo 5 are:

| Input residue | Output 1 | Output 2 | Output 3 | Output 4 |
|---:|---:|---:|---:|---:|
| 0 | 499,999,999 | 500,000,000 | 499,999,999 | 500,000,002 |
| 1 | 73,322,477,856 | 68,769,886,049 | 66,939,909,124 | 86,797,128,094 |
| 2 | 65,207,944,214 | 96,443,634,915 | 85,373,842,945 | 80,446,537,780 |
| 3 | 77,387,337,168 | 82,767,599,584 | 99,557,824,104 | 94,033,661,333 |
| 4 | 77,411,641,886 | 86,990,839,306 | 99,374,846,017 | 67,275,549,581 |

No reduced output has residue zero modulo 5.

The matrix describes observed trajectory transitions rather than independent spatial samples.

## 33. First-descent record trajectory

The maximum reported first-descent time is

```math
\boxed{\sigma(3266655400)=442.}
```

This starting integer exhibits the longest first-descent delay among the ten billion tested seeds.

Its trajectory is included in Figure 3 of the manuscript.

## 34. Arrival-time record trajectory

The maximum reported arrival time is

```math
\boxed{\tau(6595022240)=636.}
```

The same seed also establishes the following records:

| Metric | Value |
|---|---:|
| First repeat | 637 |
| Brake events | 78 |
| Explicit divisions | 91 |
| Elementary operation count for this seed | 727 |

Its trajectory is included in Figure 3 of the manuscript.

## 35. Maximum reduced and raw peaks

The starting integer

```math
n=7829200759
```

establishes the maximum reduced peak, raw peak, and pre-descent peak.

The maximum reduced state is

```math
\boxed{4040550242031169419.}
```

The maximum raw value is

```math
\boxed{4848660290437403310.}
```

The maximum raw value requires 63 binary bits.

This record trajectory is also illustrated in Figure 3 of the manuscript.

## 36. Additional extremal trajectories

| Record category | First seed | Record |
|---|---:|---:|
| Latest first peak | 8,293,271,275 | 346 steps |
| Maximum exponent | 588,687,830 | 13 |
| Longest non-brake run | 6,015,661,261 | 106 steps |
| Longest brake run | 3,668,958,215 | 13 steps |
| Maximum first lower value | 9,991,924,115 | 9,934,178,938 |
| Maximum peak/start ratio | 2,751,036,340 | 766,914,215.6 |

The historical records and orbit archive provide further information about these exceptional trajectories.

## 37. Computational environment

The reported production computation used the following environment:

| Component | Configuration |
|---|---|
| Computer | MacBookPro9,2 |
| Processor | Intel Core i5-3210M |
| Clock frequency | 2.50 GHz |
| Physical cores | 2 |
| Computational threads | 4 |
| RAM | 8 GiB |
| Operating system | macOS 10.13.6 |
| Compiler | Apple LLVM 10.0.0 |
| Python | 2.7.16 |
| Primary arithmetic | Checked 128-bit integers |
| Recovery arithmetic | Checked 256-bit integers |
| Total blocks | 10,000 |
| Starting integers per block | 1,000,000 |
| Reused pilot blocks | 100 |
| Maximum blocks per manager batch | 16 |
| Trajectory step cap | 1,000,000 |

## 38. Computational running times

| Computational stage | Reported elapsed time |
|---|---|
| Pilot computation | 8 min 50.877 s |
| Continuation computation | 17 h 5 min 48.868 s |
| Final analysis | 1 h 12 min 5.685 s |
| Total | 18 h 26 min 45.430 s |

The continuation computation incorporates the previously completed pilot blocks.

## 39. Integer safety and aggregate integrity

Before evaluating the raw transformation in 128-bit arithmetic, the engine checks

```math
n\leq2^{128}-1-\left\lfloor\frac n5\right\rfloor-8.
```

The reported computational framework includes:

- Checked integer arithmetic.
- Overflow detection.
- Checked 256-bit recovery.
- Cycle detection.
- Trajectory step limits.
- Configuration validation.
- Executable hash validation.
- Sealing of completed computational blocks.
- Wide integer accumulators.
- Exact sums and sums of squares.
- Exact fractional comparisons for ratio maxima.
- Histogram consistency checks.
- Joint-table marginal checks.

The manuscript reports no overflow events requiring recovery.

## 40. Aggregate verification and provenance

The manuscript reports agreement between aggregate versions in:

- Sums.
- Sums of squares.
- Maximum values.
- Histograms.
- Edge counts.
- Nine histogram counts and moments.
- Both joint-table marginals.

The raw computational blocks remain with the author.

The manuscript's audit does not independently authenticate all original raw block hashes or rerun all ten billion trajectories.

The numerical results in this README reproduce the reported computational findings.

## 41. Computational reproducibility

The manuscript specifies the following reproduction procedure.

### Compile the computational engine

```bash
clang++ -O3 -std=c++11 -pthread collatz658_v3_managed.cpp -o collatz658_v3_managed
```

### Execute the exhaustive computation

```bash
python run658_fast.py ./collatz658_v3_managed 10000000000 1000000 4 fresh658
```

### Finalize the aggregate results

```bash
python finalize658.py fresh658
```

### Test the compressed record-orbit archive

```bash
gzip -t fresh658/final_record_orbits.csv.gz
```

The supplied executable is specific to macOS x86-64.

A newly compiled executable with a different hash cannot resume the original sealed computation.

Independent reproduction should therefore use a fresh computational directory and compare the resulting aggregate values and historical records.

## 42. Historical record archive

The manuscript reports:

- 9,514 historical record events.
- 9,238 distinct record seeds.
- Initial bookkeeping records included.
- Electronic retention of the first-lower-value staircase.

The orbit archive records the following information:

| Field | Description |
|---|---|
| Seed | Starting integer |
| Step | Reduced iteration index |
| Input | Current state |
| Raw value | Value before complete reduction |
| Exponent | Number of factors of 5 removed |
| Output | Reduced successor state |

The manuscript contains fourteen historical-record appendices.

| Appendix | Record category |
|---|---|
| A | First descent |
| B | Time to 2 |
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

## 43. Complete historical first-descent records

| Starting integer | Record |
|---:|---:|
| 1 | 0 |
| 3 | 35 |
| 4 | 56 |
| 340 | 60 |
| 730 | 75 |
| 890 | 79 |
| 1,639 | 82 |
| 4,095 | 117 |
| 17,275 | 121 |
| 23,605 | 131 |
| 52,305 | 135 |
| 87,590 | 140 |
| 231,255 | 167 |
| 540,355 | 180 |
| 771,420 | 237 |
| 6,065,090 | 245 |
| 14,698,651 | 304 |
| 209,150,220 | 307 |
| 279,277,240 | 330 |
| 411,045,067 | 357 |
| 1,677,647,671 | 428 |
| 3,266,655,400 | 442 |

The initial zero is the bookkeeping sentinel specified by the manuscript.

## 44. Complete historical arrival-time records

| Starting integer | Record time to 2 |
|---:|---:|
| 1 | 63 |
| 5 | 67 |
| 15 | 71 |
| 20 | 83 |
| 80 | 86 |
| 121 | 87 |
| 157 | 91 |
| 220 | 98 |
| 340 | 136 |
| 455 | 143 |
| 890 | 151 |
| 1,507 | 154 |
| 1,687 | 171 |
| 4,095 | 188 |
| 6,841 | 194 |
| 11,430 | 200 |
| 13,651 | 204 |
| 15,845 | 212 |
| 26,563 | 218 |
| 33,515 | 305 |
| 67,333 | 310 |
| 93,930 | 317 |
| 188,730 | 322 |
| 455,257 | 326 |
| 497,083 | 352 |
| 781,590 | 376 |
| 2,261,305 | 379 |
| 5,591,653 | 427 |
| 11,235,795 | 432 |
| 18,814,261 | 438 |
| 30,555,980 | 453 |
| 73,678,597 | 457 |
| 83,940,355 | 469 |
| 88,054,861 | 500 |
| 176,936,365 | 505 |
| 279,277,240 | 513 |
| 407,114,647 | 519 |
| 411,045,067 | 529 |
| 812,002,880 | 536 |
| 905,330,500 | 558 |
| 1,042,100,225 | 570 |
| 1,326,687,937 | 584 |
| 1,606,292,401 | 594 |
| 1,685,582,170 | 617 |
| 4,726,231,417 | 629 |
| 6,595,022,240 | 636 |

The corresponding first-repeat records are obtained by adding one to each arrival-time record.

## 45. Banazadeh's Global Convergence Conjecture

The author conjectures that every positive integer eventually reaches the fixed point 2 under complete power-of-5 reduction.

Formally,

```math
\boxed{
\forall n\in\mathbb Z_{>0},
\quad
\exists t\in\mathbb Z_{\geq0}
:
T^t(n)=2.
}
```

Since

```math
T(2)=2,
```

every trajectory is conjectured to remain at 2 after its first arrival.

Equivalently, the singleton orbit consisting of 2 is conjectured to be the unique periodic orbit and the global attractor of the positive integer domain.

The conjecture excludes:

- Nontrivial periodic cycles.
- Divergent trajectories.
- Any other trajectories that never reach 2.

**Status: Open.**

## 46. Relationship with the classical Collatz problem

The proposed domain exhibits a qualitative analogy with the classical Collatz conjecture.

The classical fully reduced Collatz map is conjectured to reach 1 from every positive starting integer.

The present map is conjectured to reach 2 from every positive starting integer.

This analogy concerns the proposed global dynamical outcome only.

No conjugacy, mathematical equivalence, or logical implication between the two conjectures is established.

## 47. Companion research domains

### Reduced floor-6/5 map with additive constant 1

- Author: Farhad Banazadeh
- Year: 2026
- DOI: [10.5281/zenodo.22856438](https://doi.org/10.5281/zenodo.22856438)

### Reduced (⌊7k/6⌋ + 5)/6 domain

- Author: Farhad Banazadeh
- Year: 2026
- DOI: [10.5281/zenodo.24550398](https://doi.org/10.5281/zenodo.24550398)
- Reported verification through 10¹⁰.
- Distinguished fixed point: 1.

These companion studies provide theoretical and methodological context.

Their numerical data are distinct from the results of the present domain.

## 48. Scope and limitations

The research establishes exact arithmetic identities, spatial residue laws, inverse-branch descriptions, and periodic-orbit constraints.

The reported exhaustive computation supplies finite evidence through ten billion positive starting integers.

The following distinctions are essential:

- Finite verification is not unrestricted mathematical proof.
- A unique positive fixed point does not exclude longer cycles.
- Negative spatial logarithmic drift is not a deterministic orbit theorem.
- Exact spatial exponent densities do not establish independence along integer trajectories.
- Fixed-period cycle bounds do not exclude cycles of arbitrary length.
- Complete reduction and single division define different dynamical systems.
- Aggregate consistency checks do not constitute independent authentication of every original raw computational block.

## 49. Research materials and archive access

The research materials associated with this version are:

- Research manuscript in PDF format.
- Original Zenodo research and computational ZIP archive.
- Revised LaTeX source.
- Computational engine and management scripts.
- Aggregate analysis and historical record data.
- Compressed record-orbit archive.

The canonical research record is available at:

https://doi.org/10.5281/zenodo.24577617

Large computational archives may be distributed through GitHub Releases rather than directly through the article directory.

See the repository's [Releases section](https://github.com/FarhadBanazadeh/collatz-and-collatz-type-maps/releases) for separately published archive assets.

## 50. Citation

If this research is used in subsequent mathematical or computational work, please cite the corresponding version and DOI.

Banazadeh, F. (2026). *The Reduced (⌊6k/5⌋ + 8)/5 Collatz-Type Domain with Convergence to 2 for Every Starting Value up to 10¹⁰: Complete Power-of-5 Reduction, Residue Algebra, Critical Multiplicative Statistics, Cycle Constraints, and Exhaustive Convergence Verification*. Version 1. Zenodo.

https://doi.org/10.5281/zenodo.24577617

### BibTeX

```bibtex
@misc{banazadeh2026reducedfloor658v1,
  author       = {Banazadeh, Farhad},
  title        = {The Reduced
                  ({$\lfloor 6k/5\rfloor$} + 8)/5
                  Collatz-Type Domain with Convergence
                  to 2 for Every Starting Value up to
                  {$10^{10}$}},
  year         = {2026},
  month        = nov,
  version      = {V1},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24577617},
  url          = {https://doi.org/10.5281/zenodo.24577617}
}
```

## 51. References

1. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *American Mathematical Monthly*, 92, 3–23.

2. Lagarias, J. C. (Ed.). (2010). *The Ultimate Challenge: The 3x + 1 Problem*. American Mathematical Society.

3. Banazadeh, F. (2026). Reduced floor-6/5 Collatz-type map with additive constant 1. Zenodo. https://doi.org/10.5281/zenodo.22856438

4. Banazadeh, F. (2026). The Reduced (⌊7k/6⌋ + 5)/6 Collatz-Type Domain with Convergence to 1 for Every Starting Value up to 10¹⁰. Zenodo. https://doi.org/10.5281/zenodo.24550398

## 52. Researcher profiles

- **ORCID:** https://orcid.org/0009-0004-7023-0298
- **DataCite Commons:** https://commons.datacite.org/orcid.org/0009-0004-7023-0298
- **GitHub:** https://github.com/FarhadBanazadeh
- **OEIS:** https://oeis.org/wiki/User:Farhad_Banazadeh
- **Main research repository:** https://github.com/FarhadBanazadeh/collatz-and-collatz-type-maps

## 53. Keywords

Collatz conjecture; generalized Collatz maps; Collatz-type domains; reduced floor maps; floor function; complete power-of-5 reduction; 5-adic valuation; arithmetic dynamics; discrete dynamical systems; residue classes; exact residue densities; geometric exponent distribution; inverse branches; inverse trees; periodic orbits; cycle constraints; logarithmic drift; critical multiplicative statistics; first descent; stopping time; trajectory records; exhaustive computational verification; fixed point 2; computational number theory; checked integer arithmetic; global convergence conjecture; Banazadeh's Global Convergence Conjecture.

---

**Farhad Banazadeh — Independent Mathematical Research**

**Version 1 — November 27, 2026**

**DOI: 10.5281/zenodo.24577617**
