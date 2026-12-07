
# Ternary (7k ± 1)/6 Collatz-Type Map with a Single Observed Attractor — V1

[![Research](https://img.shields.io/badge/Research-Number%20Theory-purple)](https://doi.org/10.5281/zenodo.22829703)
[![Verification](https://img.shields.io/badge/Verification-10%5E11-green)](https://doi.org/10.5281/zenodo.22829703)
[![Arithmetic](https://img.shields.io/badge/Arithmetic-(2%2C3)--Adic-blue)](https://doi.org/10.5281/zenodo.22829703)
[![Attractor](https://img.shields.io/badge/Observed%20Attractor-1-orange)](https://doi.org/10.5281/zenodo.22829703)
[![OEIS](https://img.shields.io/badge/OEIS-A397904-red)](https://oeis.org/A397904)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22829703.svg)](https://doi.org/10.5281/zenodo.22829703)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39?logo=orcid)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-181717?logo=github)](https://github.com/FarhadBanazadeh)

## Publication

**Ternary (7k ± 1)/6 Collatz-Type Map with a Single Observed Attractor**

*Complete (2, 3)-Adic Reduction, Algebraic Cycle Analysis, and Exhaustive Computational Verification up to 10¹¹*

- **Author:** [Farhad Banazadeh](https://orcid.org/0009-0004-7023-0298)
- **Affiliation:** Independent Researcher
- **Manuscript date:** September 12, 2026
- **Version:** V1
- **Research field:** Number Theory and Discrete Dynamical Systems
- **Zenodo record:** [22829703](https://zenodo.org/records/22829703)
- **DOI:** [10.5281/zenodo.22829703](https://doi.org/10.5281/zenodo.22829703)
- **OEIS:** [A397904](https://oeis.org/A397904)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Published manuscript:** [PDF](Farhad_Banazadeh_Zenodo22829703_Ternary_7k_pm_1_over_6_Collatz_Type_Map_up_to_1e11.pdf)

## 1. Research Overview

This research introduces and investigates a residue-dependent reduced Collatz-type dynamical system based on the affine branches

```math
\frac{7k-1}{6},\qquad \frac{7k+1}{6}.
```

The branch is determined by the current state modulo 6. Every affine operation is followed by complete removal of all remaining factors of 2 and 3.

The resulting map is a closed deterministic dynamical system on the positive integers coprime to 6.

The principal contributions include:

- Definition of a closed reduced arithmetic domain.
- Residue-dependent affine branch selection.
- Complete 2-adic and 3-adic reduction.
- Exact fixed-point analysis.
- Exact Diophantine cycle identities.
- Necessary and sufficient inverse-branch conditions.
- Periodic inverse-exponent arithmetic modulo 7.
- Natural residue-density laws for prime-adic valuations.
- Joint valuation distributions derived from congruence counting.
- Arithmetic and geometric multiplier analysis.
- Negative logarithmic drift in the natural residue model.
- Exact critical-balance identities for hypothetical cycles.
- Exhaustive computational verification below 10¹¹.
- Verification of 33,333,333,333 admissible starting integers.
- First-descent stopping-time records.
- Total stopping-time records.
- Reduced trajectory peak records.
- Complete top-ten computational tables.
- Connection to OEIS sequence A397904.
- Computational reproducibility and archival documentation.
- A foundation for the infinite 7ʳ-scaled family.

Every tested admissible starting integer reached the fixed point 1.

No nontrivial cycle and no unresolved trajectory were encountered in the completed finite scan.

The unrestricted global convergence conjecture remains open.

## 2. Definition of the Arithmetic Domain

Define the reduced state space

```math
D=\{n\in\mathbb{Z}_{>0}:\gcd(n,6)=1\}.
```

Equivalently,

```math
D=\{n\in\mathbb{Z}_{>0}:n\equiv1\text{ or }5\pmod{6}\}.
```

The admissible states are precisely the positive integers divisible by neither 2 nor 3.

The first admissible states are

```math
1,5,7,11,13,17,19,23,25,29,31,35,37,41,43,47,\ldots
```

The natural density of this arithmetic domain is

```math
\frac{\varphi(6)}{6}=\frac13.
```

The domain restriction is an essential part of the mathematical definition.

The reduced map is not an unrestricted map on all positive integers.

## 3. Residue-Dependent Affine Branches

For every admissible state n, define the sign selector

```math
\varepsilon(n)=\begin{cases}-1,&n\equiv1\pmod{6},\\+1,&n\equiv5\pmod{6}.\end{cases}
```

The affine numerator is

```math
N(n)=7n+\varepsilon(n).
```

The initial quotient is

```math
G(n)=\frac{7n+\varepsilon(n)}{6}.
```

The two admissible branches are:

| Residue modulo 6 | Sign | Affine numerator | Initial quotient |
|---:|---:|---|---|
| 1 | −1 | 7n − 1 | (7n − 1)/6 |
| 5 | +1 | 7n + 1 | (7n + 1)/6 |

Since

```math
7\equiv1\pmod{6},
```

both branches guarantee exact divisibility by 6.

For the negative branch,

```math
7n-1\equiv0\pmod{6}.
```

For the positive branch,

```math
7n+1\equiv0\pmod{6}.
```

Thus every admissible affine numerator contains at least one factor of 2 and one factor of 3.

## 4. Complete (2, 3)-Adic Reduction

For a positive integer m, define

```math
\nu_2(m)=\max\{a\geq0:2^a\mid m\},
```

and

```math
\nu_3(m)=\max\{b\geq0:3^b\mid m\}.
```

The complete reduction operator is

```math
R_{2,3}(m)=\frac{m}{2^{\nu_2(m)}3^{\nu_3(m)}}.
```

For every admissible state, define

```math
a(n)=\nu_2(N(n)),\qquad b(n)=\nu_3(N(n)).
```

The fully reduced dynamical map is

```math
\boxed{T(n)=\frac{7n+\varepsilon(n)}{2^{a(n)}3^{b(n)}}}
```

Equivalently,

```math
T(n)=R_{2,3}\left(\frac{7n+\varepsilon(n)}{6}\right).
```

Each reduced iteration consists of:

1. Selecting the affine branch according to the residue modulo 6.
2. Forming the corresponding affine numerator.
3. Removing every factor of 2.
4. Removing every factor of 3.

The order of complete prime-factor removal does not change the final reduced state.

The valuations a and b include the mandatory factors contained in the initial denominator 6.

## 5. Arithmetic Closure

**Proposition — Closure.**

For every admissible state,

```math
a(n)\geq1,\qquad b(n)\geq1.
```

After complete reduction,

```math
\gcd(T(n),6)=1.
```

Consequently,

```math
\boxed{T(D)\subseteq D}
```

**Proof.**

The residue-dependent sign guarantees divisibility of the affine numerator by both 2 and 3.

Complete removal of these prime factors leaves a positive integer divisible by neither.

Therefore, the reduced output belongs to the original arithmetic domain.

Every subsequent iterate remains in D.

This establishes a closed discrete dynamical system.

## 6. Elementary Map Examples

The following examples illustrate the complete reduction mechanism.

| Starting state | Affine numerator | 2-adic valuation | 3-adic valuation | Reduced output |
|---:|---:|---:|---:|---:|
| 1 | 6 | 1 | 1 | 1 |
| 5 | 36 | 2 | 2 | 1 |
| 7 | 48 | 4 | 1 | 1 |
| 11 | 78 | 1 | 1 | 13 |
| 13 | 90 | 1 | 2 | 5 |
| 17 | 120 | 3 | 1 | 5 |
| 19 | 132 | 2 | 1 | 11 |
| 23 | 162 | 1 | 4 | 1 |
| 25 | 174 | 1 | 1 | 29 |
| 29 | 204 | 2 | 1 | 17 |
| 31 | 216 | 3 | 3 | 1 |

For example,

```math
7\cdot19-1=132=2^2\cdot3\cdot11.
```

Therefore,

```math
T(19)=11.
```

The resulting trajectory is

```math
19\longrightarrow11\longrightarrow13\longrightarrow5\longrightarrow1.
```

Every arrow represents one complete reduced iteration.

## 7. Exact Fixed Point and Fixed-Point Uniqueness

The smallest admissible state is an exact fixed point.

```math
T(1)=\frac{7-1}{2\cdot3}=1.
```

Therefore,

```math
\boxed{T(1)=1}
```

A further elementary consequence of the map definition establishes uniqueness among fixed points.

Suppose

```math
T(n)=n.
```

Then

```math
7n+\varepsilon(n)=2^a3^bn.
```

Rearranging gives

```math
(2^a3^b-7)n=\varepsilon(n).
```

Since the right-hand side is either −1 or +1, the positive integer n must divide 1.

Hence,

```math
n=1.
```

Consequently,

```math
\boxed{T(n)=n\iff n=1}
```

Thus 1 is the unique fixed point in the reduced arithmetic domain.

This statement concerns periodic orbits of minimal period one.

It does not exclude hypothetical periodic orbits of greater length.

## 8. Exact Diophantine Cycle Identity

Suppose a periodic orbit has length L.

Write its successive states as

```math
x_0,x_1,\ldots,x_{L-1},x_L=x_0.
```

For each iteration, define

```math
q_i=2^{a_i}3^{b_i},\qquad a_i,b_i\geq1.
```

The reduced recurrence is

```math
q_ix_{i+1}=7x_i+\varepsilon_i.
```

Define the partial products

```math
Q_j=\prod_{i=0}^{j-1}q_i,\qquad Q_0=1,\qquad Q=Q_L.
```

Successive substitution gives

```math
Qx_L=7^Lx_0+\sum_{j=0}^{L-1}7^{L-1-j}\varepsilon_jQ_j.
```

Since the orbit is periodic,

```math
x_L=x_0.
```

Therefore, every periodic orbit satisfies

```math
\boxed{(Q-7^L)x_0=\sum_{j=0}^{L-1}7^{L-1-j}\varepsilon_jQ_j}
```

By unique prime factorization,

```math
Q=2^{\sum_i a_i}3^{\sum_i b_i}\neq7^L
```

for every positive cycle length L.

Hence,

```math
x_0=\frac{\sum_{j=0}^{L-1}7^{L-1-j}\varepsilon_jQ_j}{Q-7^L}.
```

This is an exact Diophantine constraint for every hypothetical periodic orbit.

## 9. Cycle Admissibility Conditions

The cycle identity is necessary but is not sufficient by itself.

Every candidate periodic orbit must simultaneously satisfy:

- Positivity of every state.
- Integrality of every state.
- Membership in the reduced arithmetic domain.
- Correct residue-dependent signs.
- Exact 2-adic valuations.
- Exact 3-adic valuations.
- Closure of the complete periodic orbit.
- Consistency of the numerator and denominator signs in the cycle identity.

For the known fixed point,

```math
L=1,\qquad q_0=6,\qquad \varepsilon_0=-1.
```

The cycle identity becomes

```math
(6-7)\cdot1=-1.
```

This agrees exactly with the known fixed point.

The signed correction sum is not automatically positive.

Its sign must be consistent with the positivity of the resulting cycle state.

## 10. Natural 2-Adic Valuation Distribution

The affine branch rule forces at least one factor of 2 in every numerator.

Successive binary divisibility conditions give the exact natural residue-density law

```math
\boxed{\Pr(a=k)=2^{-k},\qquad k\geq1}
```

The corresponding tail distribution is

```math
\Pr(a\geq k)=2^{1-k}.
```

Selected probabilities are:

| 2-adic valuation | Relative density |
|---:|---:|
| 1 | 1/2 |
| 2 | 1/4 |
| 3 | 1/8 |
| 4 | 1/16 |
| 5 | 1/32 |
| 6 | 1/64 |

The expected valuation is

```math
\mathbb{E}[a]=\sum_{k=1}^{\infty}\frac{k}{2^k}=2.
```

Thus,

```math
\boxed{\mathbb{E}[a]=2}
```

These probabilities describe natural residue densities over the admissible arithmetic domain.

They do not automatically imply independence between successive trajectory states.

## 11. Natural 3-Adic Valuation Distribution

The affine branch rule also forces at least one factor of 3.

Each additional ternary divisibility condition has conditional density 1/3.

The exact natural residue-density law is

```math
\boxed{\Pr(b=\ell)=\frac{2}{3^\ell},\qquad \ell\geq1}
```

The tail distribution is

```math
\Pr(b\geq\ell)=3^{1-\ell}.
```

Selected probabilities are:

| 3-adic valuation | Relative density |
|---:|---:|
| 1 | 2/3 |
| 2 | 2/9 |
| 3 | 2/27 |
| 4 | 2/81 |
| 5 | 2/243 |
| 6 | 2/729 |

The expected valuation is

```math
\mathbb{E}[b]=\sum_{\ell=1}^{\infty}\frac{2\ell}{3^\ell}=\frac32.
```

Consequently,

```math
\boxed{\mathbb{E}[b]=\frac32}
```

## 12. Joint Valuation Distribution

The Chinese remainder theorem separates the corresponding binary and ternary congruence conditions.

At fixed finite valuation resolution, the joint natural residue-density law is

```math
\boxed{\Pr(a=k,b=\ell)=\frac{2}{2^k3^\ell}}
```

for positive integers k and ℓ.

Selected valuation pairs are:

| Valuation pair | Relative density | Approximate multiplier |
|---|---:|---:|
| (1, 1) | 1/3 | 7/6 |
| (1, 2) | 1/9 | 7/18 |
| (2, 1) | 1/6 | 7/12 |
| (2, 2) | 1/18 | 7/36 |
| (3, 1) | 1/12 | 7/24 |
| (1, 3) | 1/27 | 7/54 |
| (3, 2) | 1/36 | 7/72 |
| (2, 3) | 1/54 | 7/108 |

The expected valuation pair is

```math
\boxed{(\mathbb{E}[a],\mathbb{E}[b])=(2,3/2)}
```

The joint density law is exact at fixed finite residue resolution.

Treating successive states along a deterministic trajectory as independently sampled residue states is a separate heuristic assumption.

## 13. Exact One-Step Multiplier

From the reduced map definition,

```math
\frac{T(n)}{n}=\frac{7+\varepsilon(n)/n}{2^{a(n)}3^{b(n)}}.
```

For large admissible states, the relative additive correction becomes small.

The idealized multiplicative factor is therefore

```math
M=\frac{7}{2^a3^b}.
```

The minimum possible denominator is

```math
2^1 3^1=6.
```

The only asymptotically expanding valuation pair is

```math
(a,b)=(1,1).
```

Its idealized multiplier is

```math
M=\frac76>1.
```

Every other valuation pair has denominator at least 12.

Therefore, every other valuation pair is asymptotically contracting.

The fixed point 1 is a special boundary case: its valuation pair is (1, 1), but its exact multiplier is 1.

## 14. Expansion and Contraction Densities

The residue-model weight of the minimally divisible valuation pair is

```math
\Pr(a=1,b=1)=\frac13.
```

Hence the asymptotic expansion probability is

```math
\boxed{P_{\mathrm{exp}}=\frac13}
```

The complementary contraction probability is

```math
\boxed{P_{\mathrm{con}}=\frac23}
```

| Dynamical event | Relative residue density |
|---|---:|
| Asymptotic expansion | 1/3 |
| Asymptotic contraction | 2/3 |
| Minimum denominator | 6 |
| Next possible denominator | 12 |
| Largest idealized multiplier | 7/6 |
| Largest contracting idealized multiplier | 7/12 |

The system combines relatively weak expanding steps with stronger contracting division events.

These density statements do not guarantee that every deterministic orbit samples the residue classes with their natural frequencies.

## 15. Expected Arithmetic Multiplier

Under the joint natural residue model,

```math
\mathbb{E}[2^{-a}]=\sum_{k=1}^{\infty}4^{-k}=\frac13.
```

Similarly,

```math
\mathbb{E}[3^{-b}]=\sum_{\ell=1}^{\infty}\frac{2}{9^\ell}=\frac14.
```

Consequently,

```math
\mathbb{E}[M]=7\mathbb{E}[2^{-a}]\mathbb{E}[3^{-b}].
```

Therefore,

```math
\boxed{\mathbb{E}[M]=\frac7{12}}
```

Numerically,

```math
\mathbb{E}[M]\approx0.5833333333.
```

The expected idealized arithmetic multiplier is strictly below one.

This provides a probabilistic indication of contraction.

It is not a deterministic global convergence theorem.

## 16. Logarithmic Drift and Geometric Multiplier

For large admissible states, the idealized logarithmic increment is

```math
\Delta\log\approx\log7-a\log2-b\log3.
```

Using the natural residue-model means,

```math
\mathbb{E}[\Delta\log]=\log7-2\log2-\frac32\log3.
```

Numerically,

```math
\boxed{\mathbb{E}[\Delta\log]\approx-1.0883026451}
```

The corresponding geometric typical multiplier is

```math
\exp(\mathbb{E}[\Delta\log])=\frac{7}{4\cdot3^{3/2}}.
```

Hence,

```math
\boxed{\exp(\mathbb{E}[\Delta\log])\approx0.3367876570}
```

The natural residue model therefore predicts a strong negative logarithmic drift.

| Residue-model quantity | Value |
|---|---:|
| Expected 2-adic valuation | 2 |
| Expected 3-adic valuation | 1.5 |
| Asymptotic expansion probability | 0.3333333333 |
| Asymptotic contraction probability | 0.6666666667 |
| Arithmetic mean multiplier | 0.5833333333 |
| Mean logarithmic increment | −1.0883026451 |
| Geometric typical multiplier | 0.3367876570 |

Both arithmetic and geometric idealized multipliers favor contraction.

The probabilistic interpretation must remain distinct from an unconditional proof about all trajectories.

## 17. Exact Critical-Balance Identity

For a finite trajectory,

```math
x_0,x_1,\ldots,x_L,
```

the exact one-step logarithmic relation is

```math
\log\frac{x_{i+1}}{x_i}=\log7-a_i\log2-b_i\log3+\log\left(1+\frac{\varepsilon_i}{7x_i}\right).
```

Summing over all iterations gives

```math
\log\frac{x_L}{x_0}=\sum_{i=0}^{L-1}\left[\log7-a_i\log2-b_i\log3+\log\left(1+\frac{\varepsilon_i}{7x_i}\right)\right].
```

For a periodic orbit,

```math
x_L=x_0.
```

Therefore, every period-L cycle must satisfy

```math
\boxed{\frac1L\sum_{i=0}^{L-1}(a_i\log2+b_i\log3)=\log7+\frac1L\sum_{i=0}^{L-1}\log\left(1+\frac{\varepsilon_i}{7x_i}\right)}
```

For a hypothetical cycle whose states are all large, the additive correction becomes small.

Its average logarithmic removal weight must therefore be close to

```math
\log7\approx1.9459101491.
```

By contrast, the natural residue-model mean removal weight is

```math
2\log2+\frac32\log3\approx3.0342127941.
```

The difference is approximately

```math
1.0883026451.
```

A large hypothetical cycle must therefore sustain an unusually small average prime-adic removal weight.

The critical-balance equation is exact.

The statistical rarity of such a valuation profile does not establish its absolute impossibility.

## 18. Exact Inverse Branches

Let y be an admissible reduced output.

Suppose

```math
T(x)=y.
```

For positive integers a and b, define

```math
q=2^a3^b.
```

The inverse relation is

```math
qy=7x+\varepsilon.
```

Solving for the predecessor gives

```math
x=\frac{qy-\varepsilon}{7}.
```

For the negative-sign branch,

```math
\boxed{x=\frac{2^a3^by+1}{7}}
```

with

```math
x\equiv1\pmod{6}.
```

For the positive-sign branch,

```math
\boxed{x=\frac{2^a3^by-1}{7}}
```

with

```math
x\equiv5\pmod{6}.
```

Because qy is divisible by 6, the required branch residue follows automatically whenever the quotient is integral.

Since y is coprime to 6, the resulting affine numerator has exactly the specified valuation pair.

## 19. Necessary and Sufficient Inverse Congruences

For the negative-sign branch, integrality requires

```math
2^a3^by\equiv-1\pmod{7}.
```

For the positive-sign branch, integrality requires

```math
2^a3^by\equiv+1\pmod{7}.
```

These conditions are necessary and sufficient for the corresponding inverse candidates when y belongs to D and both exponents are positive.

An immediate consequence is that an admissible state divisible by 7 has no predecessor in D.

Indeed, if

```math
y\equiv0\pmod{7},
```

then

```math
2^a3^by\equiv0\pmod{7}.
```

Neither inverse congruence can be satisfied.

Conversely, when y is not divisible by 7, the multiplicative group modulo 7 provides admissible exponent pairs.

This gives an exact arithmetic distinction between states with predecessors and states without predecessors.

## 20. Periodic Inverse-Exponent Arithmetic

The multiplicative orders of 2 and 3 modulo 7 are

```math
\mathrm{ord}_7(2)=3,\qquad \mathrm{ord}_7(3)=6.
```

Consequently, the inverse congruences depend periodically on

```math
a\bmod 3,\qquad b\bmod 6.
```

The complete residue table is:

| a mod 3 / b mod 6 | 0 | 1 | 2 | 3 | 4 | 5 |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 1 | 3 | 2 | 6 | 4 | 5 |
| 1 | 2 | 6 | 4 | 5 | 1 | 3 |
| 2 | 4 | 5 | 1 | 3 | 2 | 6 |

Each entry represents

```math
2^a3^b\bmod 7.
```

For a given output y, multiply the corresponding table entry by y modulo 7.

An inverse branch is admissible precisely when the resulting residue equals the required sign residue.

This periodic structure provides an exact method for organizing all inverse exponent pairs.

## 21. Predecessor Structure and the Basin of 1

Define the predecessor set of an admissible state y by

```math
\mathrm{Pred}(y)=\{x\in D:T(x)=y\}.
```

The exact inverse formulas generate every predecessor.

Recursively applying these formulas constructs the predecessor structure rooted at the fixed point 1.

Selected immediate predecessors of 1 include

```math
1,5,7,23,31,41,\ldots
```

For example,

```math
T(5)=T(7)=T(23)=T(31)=T(41)=1.
```

Define the basin of the fixed point by

```math
B(1)=\{n\in D:\text{there exists }j\geq0\text{ with }T^j(n)=1\}.
```

After removing the fixed-point self-loop, the basin has a rooted predecessor-tree structure.

The completed finite computation establishes that every tested admissible starting integer belongs to this basin.

Whether the basin covers the entire infinite arithmetic domain remains an open question.

## 22. First-Descent Stopping Time

For an admissible starting state n, define the first-descent stopping time by

```math
\sigma(n)=\min\{j\geq1:T^j(n)\lt n\}.
```

This quantity is defined whenever a strict descent occurs.

The corresponding first lower value is

```math
m(n)=T^{\sigma(n)}(n).
```

The first-descent stopping time measures the number of reduced iterations required to reach a state strictly smaller than the initial state.

It does not measure the total number of iterations required to reach 1.

For example,

```math
11\longrightarrow13\longrightarrow5\longrightarrow1.
```

The first lower state is 5.

Therefore,

```math
\sigma(11)=2,\qquad m(11)=5.
```

The fixed point 1 has no strict first descent.

## 23. Total Stopping Time

Define the total reduced stopping time by

```math
\tau(n)=\min\{j\geq0:T^j(n)=1\}.
```

This quantity is defined whenever the trajectory reaches the fixed point.

For the trajectory

```math
11\longrightarrow13\longrightarrow5\longrightarrow1,
```

one obtains

```math
\tau(11)=3.
```

For the fixed point itself,

```math
\tau(1)=0.
```

First-descent stopping time and total stopping time are distinct dynamical statistics.

Both are measured in complete reduced iterations.

## 24. Reduced Peak and Trajectory Geometry

For a trajectory that reaches the fixed point, define the reduced peak by

```math
P(n)=\max_{0\leq j\leq\tau(n)}T^j(n).
```

The first peak position is

```math
j_P(n)=\min\{j\geq0:T^j(n)=P(n)\}.
```

The normalized peak-to-start ratio is

```math
\rho(n)=\frac{P(n)}{n}.
```

These quantities describe the absolute and relative magnitudes of trajectory excursions.

The reduced peak includes the initial state and all subsequent reduced states.

It does not include unreduced affine numerators or intermediate prime-factor divisions.

A trajectory may exhibit substantial temporary growth even when it eventually reaches 1.

## 25. Explicit Example Trajectory

Consider the starting value 71.

Its complete reduced trajectory is

```math
71\longrightarrow83\longrightarrow97\longrightarrow113\longrightarrow11\longrightarrow13\longrightarrow5\longrightarrow1.
```

The complete valuation data are:

| Step | State | Sign | 2-adic valuation | 3-adic valuation | Reduced output |
|---:|---:|---:|---:|---:|---:|
| 0 | 71 | +1 | 1 | 1 | 83 |
| 1 | 83 | +1 | 1 | 1 | 97 |
| 2 | 97 | −1 | 1 | 1 | 113 |
| 3 | 113 | +1 | 3 | 2 | 11 |
| 4 | 11 | +1 | 1 | 1 | 13 |
| 5 | 13 | −1 | 1 | 2 | 5 |
| 6 | 5 | +1 | 2 | 2 | 1 |

The corresponding orbit statistics are:

| Statistic | Value |
|---|---:|
| Starting state | 71 |
| First-descent stopping time | 4 |
| First lower value | 11 |
| Total stopping time | 7 |
| Reduced peak | 113 |
| First peak position | 3 |
| Terminal fixed point | 1 |

The first three reduced iterations are expanding steps.

The fourth iteration removes a larger combination of prime powers and produces a substantial contraction.

This illustrates the competition between weak expansion and stronger reduction.

## 26. Computational Methodology

The production computation exhaustively enumerated every admissible starting integer satisfying

```math
1\leq n\lt10^{11},\qquad\gcd(n,6)=1.
```

The production scanner used:

- C programming language.
- Unsigned 128-bit arithmetic for evolving states and arithmetic intermediates.
- Complete removal of factors of 2 and 3.
- Brent-style cycle detection.
- A safety cap of 1,000,000 reduced iterations.
- Chunk-based exhaustive enumeration.
- Progress logs.
- Checkpoint data.
- Historical stopping records.
- Cycle and unresolved-trajectory logs.
- Separate top-ten computational record tables.

Every trajectory was followed until one of the following conditions occurred:

1. The fixed point 1 was reached.
2. A nontrivial cycle was detected.
3. The safety cap was reached.

The completed production run was divided into 3,334 chunks.

The final chunk covered the interval

```math
[99{,}990{,}000{,}001,\ 99{,}999{,}999{,}997].
```

The complete scan processed exactly 33,333,333,333 admissible starting integers.

## 27. Exact Counting of the Verified Domain

For a positive cutoff X, define

```math
A(X)=|\{n\in D:n\lt X\}|.
```

The admissible integers occupy two residue classes modulo 6.

For the strict upper cutoff,

```math
X=10^{11},
```

the exact number of admissible starting states is

```math
\boxed{A(10^{11})=33{,}333{,}333{,}333}
```

The largest admissible starting integer below the cutoff is

```math
99{,}999{,}999{,}997.
```

The finite verification concerns every admissible integer below the stated cutoff, rather than a random sample.

The trajectories themselves are allowed to exceed the initial cutoff during their evolution.

## 28. Exhaustive Finite Verification Results

The completed production computation reported:

| Verification quantity | Result |
|---|---:|
| Strict upper cutoff | 100,000,000,000 |
| Admissible starts tested | 33,333,333,333 |
| Starts reaching 1 | 33,333,333,333 |
| Detected nontrivial cycles | 0 |
| Unresolved trajectories | 0 |
| Safety cap | 1,000,000 reduced steps |
| Production chunks | 3,334 |
| Observed terminal fixed point | 1 |

For every tested admissible starting integer, there exists a reduced iteration index j satisfying

```math
T^j(n)=1.
```

The maximum observed total stopping time was 77.

Thus every tested trajectory reached 1 well within the prescribed safety cap.

This is an exhaustive finite computational result.

It is not a claim of unrestricted global convergence.

## 29. Principal Computational Records

The main extremal records from the completed production scan are:

| Statistic | Starting value | Record |
|---|---:|---:|
| Maximum first-descent time | 7,449,779,881 | 35 |
| Corresponding first lower value | 7,449,779,881 | 237,507,511 |
| Maximum total stopping time | 62,073,713,149 | 77 |
| Largest reduced peak | 97,860,819,035 | 1,830,618,509,383 |
| First position of largest peak | 97,860,819,035 | 19 |

The maximum first-descent stopping time is

```math
\boxed{\sigma_{\max}=35}
```

The maximum total stopping time is

```math
\boxed{\tau_{\max}=77}
```

The largest observed reduced peak is

```math
\boxed{P_{\max}=1{,}830{,}618{,}509{,}383}
```

All records refer to the explicitly verified finite starting domain.

## 30. Top-Ten First-Descent Stopping Times

The following table reproduces the first-descent records reported in the publication.

| Rank | Starting value | First-descent time | First lower value |
|---:|---:|---:|---:|
| 1 | 7,449,779,881 | 35 | 237,507,511 |
| 2 | 8,691,409,861 | 34 | 237,507,511 |
| 3 | 10,139,978,171 | 33 | 237,507,511 |
| 4 | 6,230,614,679 | 31 | 3,859,936,355 |
| 5 | 9,513,522,709 | 31 | 3,929,156,705 |
| 6 | 36,542,777,617 | 30 | 2,156,063,293 |
| 7 | 46,837,960,621 | 30 | 11,053,960,777 |
| 8 | 66,177,594,361 | 30 | 35,140,944,995 |
| 9 | 4,740,497,065 | 29 | 2,157,642,821 |
| 10 | 13,127,221,081 | 29 | 7,966,493,509 |

The principal record satisfies

```math
\sigma(7{,}449{,}779{,}881)=35.
```

Its first lower state is

```math
T^{35}(7{,}449{,}779{,}881)=237{,}507{,}511.
```

The historical staircase of first-descent records is preserved in the accompanying computational archive.

## 31. Top-Ten Total Stopping Times

The following table reproduces the largest total reduced stopping times reported in the completed scan.

| Rank | Starting value | Total reduced steps to 1 |
|---:|---:|---:|
| 1 | 62,073,713,149 | 77 |
| 2 | 72,419,332,007 | 76 |
| 3 | 81,452,110,031 | 76 |
| 4 | 96,238,245,817 | 76 |
| 5 | 56,326,147,045 | 75 |
| 6 | 56,326,147,075 | 75 |
| 7 | 56,326,147,117 | 75 |
| 8 | 71,390,734,667 | 75 |
| 9 | 84,489,220,667 | 75 |
| 10 | 84,489,220,675 | 75 |

The principal record is

```math
\tau(62{,}073{,}713{,}149)=77.
```

Consequently,

```math
T^{77}(62{,}073{,}713{,}149)=1.
```

No earlier reduced iterate of this trajectory reaches 1.

The maximum total stopping time is distinct from the maximum first-descent stopping time.

## 32. Top-Ten Reduced Peaks

The following table reproduces the largest reduced trajectory peaks reported in the completed scan.

| Rank | Starting value | Reduced peak | Peak step |
|---:|---:|---:|---:|
| 1 | 97,860,819,035 | 1,830,618,509,383 | 19 |
| 2 | 71,545,403,027 | 1,821,647,393,467 | 21 |
| 3 | 83,469,636,865 | 1,821,647,393,467 | 20 |
| 4 | 97,381,243,009 | 1,821,647,393,467 | 19 |
| 5 | 85,951,943,053 | 1,737,595,384,783 | 24 |
| 6 | 87,259,995,793 | 1,632,315,823,655 | 19 |
| 7 | 99,142,968,755 | 1,589,659,583,891 | 18 |
| 8 | 98,873,504,063 | 1,585,338,983,705 | 18 |
| 9 | 98,372,066,051 | 1,577,298,920,429 | 18 |
| 10 | 97,915,095,145 | 1,569,971,843,285 | 18 |

The largest reduced peak satisfies

```math
T^{19}(97{,}860{,}819{,}035)=1{,}830{,}618{,}509{,}383.
```

The corresponding normalized peak ratio is

```math
\rho=\frac{1{,}830{,}618{,}509{,}383}{97{,}860{,}819{,}035}.
```

The peak exceeds the starting-domain cutoff by a substantial margin.

This illustrates why the computational implementation must support arithmetic beyond the initial enumeration range.

## 33. Finite Exclusion of Nontrivial Cycles

The exhaustive computation establishes that every tested admissible starting state reaches 1.

Consequently, no nontrivial periodic orbit can contain an admissible state below the verified cutoff.

If a nontrivial periodic orbit contained such a state, beginning the iteration from that state would reveal periodic behavior rather than convergence to 1.

Therefore, any hypothetical nontrivial cycle must satisfy

```math
\min_i x_i\geq10^{11}.
```

This is a finite computational exclusion.

It does not exclude nontrivial cycles whose states all lie beyond the verified range.

Any hypothetical nontrivial cycle must additionally satisfy:

- The exact Diophantine cycle identity.
- Correct residue-dependent signs.
- Exact prime-adic valuations.
- Exact integrality conditions.
- Critical logarithmic balance.
- Avoidance of the basin of the fixed point.

These conditions strongly constrain hypothetical cycles but do not establish their absolute nonexistence.

## 34. Why the Dynamics Exhibit Strong Contraction

The observed behavior is supported by several complementary mathematical mechanisms.

First, every reduced step removes at least one factor of 2 and one factor of 3.

Second, the only asymptotically expanding valuation pair is the minimally divisible pair (1, 1).

Third, its idealized expansion factor is only 7/6.

Fourth, every other valuation pair produces a substantially stronger contraction.

Fifth, the natural residue model gives an expected arithmetic multiplier of 7/12 and a strongly negative mean logarithmic increment.

Sixth, the inverse arithmetic organizes the basin of 1 through exact predecessor relations.

Finally, every one of the 33,333,333,333 tested admissible starting states reached 1.

Long blocks of minimally divisible iterations can nevertheless produce substantial temporary growth.

An idealized block of j such iterations has multiplier

```math
\left(\frac76\right)^j.
```

This explains how large reduced peaks can coexist with negative average logarithmic drift.

The argument remains probabilistic when extrapolated beyond the verified finite range.

## 35. OEIS Registration — A397904

The present research is associated with the following entry in the On-Line Encyclopedia of Integer Sequences:

[![OEIS](https://img.shields.io/badge/OEIS-A397904-red)](https://oeis.org/A397904)

- **OEIS identifier:** A397904
- **Official sequence page:** [https://oeis.org/A397904](https://oeis.org/A397904)
- **Research system:** Reduced ternary (7k ± 1)/6 Collatz-type dynamics.
- **Arithmetic domain:** Positive integers coprime to 6.
- **Reduction mechanism:** Complete removal of factors of 2 and 3.
- **Associated publication:** [Zenodo 22829703](https://zenodo.org/records/22829703)

### OEIS Resources

- [Official sequence entry](https://oeis.org/A397904)
- [Internal sequence format](https://oeis.org/A397904/internal)
- [OEIS search by identifier](https://oeis.org/search?q=id%3AA397904)

The official OEIS entry provides the authoritative sequence definition, indexing convention, available terms, and associated references.

The OEIS registration connects the present arithmetic dynamical system with the wider study of integer sequences and computational number theory.

The existence of an OEIS entry does not by itself establish global convergence or exclude hypothetical nontrivial cycles.

The finite verification and mathematical conclusions remain governed by the explicit results of the associated research publication.

## 36. Python Reference Implementation

The following standalone Python implementation provides a transparent reference version of the reduced map.

It uses arbitrary-precision integers and includes:

- Arithmetic-domain validation.
- Residue-dependent sign selection.
- Complete prime-adic reduction.
- Exact valuation extraction.
- Trajectory generation.
- Cycle detection.
- First-descent stopping times.
- Total stopping times.
- Reduced peak statistics.
- Exact inverse-branch generation.
- Finite-range verification.
- Selected computational record checks.

```python
from math import gcd


def admissible(n):
    """Return membership in the reduced arithmetic domain."""
    return n >= 1 and gcd(n, 6) == 1


def sign(n):
    """Return the residue-dependent affine sign."""
    if not admissible(n):
        raise ValueError("n must be positive and coprime to 6")

    return -1 if n % 6 == 1 else 1


def reduce23(m):
    """Remove every factor of 2 and 3."""
    if m < 1:
        raise ValueError("m must be positive")

    a = 0
    b = 0

    while m % 2 == 0:
        m //= 2
        a += 1

    while m % 3 == 0:
        m //= 3
        b += 1

    return m, a, b


def numerator(n):
    """Return the affine numerator."""
    return 7 * n + sign(n)


def T(n):
    """Perform one complete reduced iteration."""
    return reduce23(numerator(n))[0]


def valuation_pair(n):
    """Return the full 2-adic and 3-adic valuations."""
    _, a, b = reduce23(numerator(n))

    return a, b


def trajectory(start, cap=1000000):
    """Generate the reduced trajectory until it reaches 1."""
    if not admissible(start):
        raise ValueError("invalid starting state")

    if cap < 0:
        raise ValueError("cap must be nonnegative")

    n = start
    orbit = [n]
    seen = {n}

    if n == 1:
        return orbit

    for _ in range(cap):
        n = T(n)
        orbit.append(n)

        if n == 1:
            return orbit

        if n in seen:
            raise RuntimeError("nontrivial cycle detected")

        seen.add(n)

    raise RuntimeError("safety cap reached")


def first_descent(start, cap=1000000):
    """Return first-descent time and first lower state."""
    if not admissible(start):
        raise ValueError("invalid starting state")

    if start == 1:
        return None

    n = start
    seen = {n}

    for j in range(1, cap + 1):
        n = T(n)

        if n < start:
            return j, n

        if n in seen:
            raise RuntimeError("cycle before first descent")

        seen.add(n)

    raise RuntimeError("first-descent safety cap reached")


def total_stopping_time(n):
    """Return the number of reduced steps to 1."""
    return len(trajectory(n)) - 1


def orbit_statistics(n):
    """Return principal reduced orbit statistics."""
    orbit = trajectory(n)

    peak = max(orbit)
    descent = first_descent(n)

    return {
        "start": n,
        "first_descent": (
            descent[0] if descent else None
        ),
        "first_lower": (
            descent[1] if descent else None
        ),
        "total_steps": len(orbit) - 1,
        "peak": peak,
        "peak_step": orbit.index(peak),
        "terminal": orbit[-1],
    }


def inverse_branch(y, a, b, epsilon):
    """Return an exact predecessor when admissible."""
    if not admissible(y):
        raise ValueError("invalid output state")

    if a < 1 or b < 1:
        raise ValueError("valuations must be positive")

    if epsilon not in (-1, 1):
        raise ValueError("invalid sign")

    q = (2 ** a) * (3 ** b)
    candidate = q * y - epsilon

    if candidate % 7 != 0:
        return None

    x = candidate // 7

    if not admissible(x):
        return None

    if sign(x) != epsilon:
        return None

    if valuation_pair(x) != (a, b):
        return None

    if T(x) != y:
        return None

    return x


def predecessors(y, max_a=10, max_b=10):
    """Generate predecessors within finite exponent bounds."""
    result = set()

    for a in range(1, max_a + 1):
        for b in range(1, max_b + 1):
            for epsilon in (-1, 1):
                x = inverse_branch(y, a, b, epsilon)

                if x is not None:
                    result.add(x)

    return sorted(result)


def verify_range(limit=10000):
    """Perform a lightweight finite verification."""
    tested = 0
    reached = 0

    for n in range(1, limit + 1):
        if not admissible(n):
            continue

        tested += 1

        output, a, b = reduce23(numerator(n))

        assert a >= 1
        assert b >= 1
        assert admissible(output)

        assert (
            output * (2 ** a) * (3 ** b)
            == numerator(n)
        )

        orbit = trajectory(n)

        assert orbit[-1] == 1

        reached += 1

    return tested, reached


def verify_selected_records():
    """Check selected published record trajectories."""
    first_start = 7449779881
    total_start = 62073713149
    peak_start = 97860819035

    assert first_descent(first_start) == (
        35,
        237507511,
    )

    assert total_stopping_time(total_start) == 77

    peak_stats = orbit_statistics(peak_start)

    assert peak_stats["peak"] == 1830618509383
    assert peak_stats["peak_step"] == 19

    assert trajectory(71) == [
        71, 83, 97, 113, 11, 13, 5, 1
    ]

    assert T(1) == 1


if __name__ == "__main__":
    tested, reached = verify_range(10000)

    verify_selected_records()

    print(f"Admissible starts tested: {tested:,}")
    print(f"Reached 1: {reached:,}")
    print("Selected record checks passed")
    print("Example trajectory checks passed")
```

### Expected Reference Output

```text
Admissible starts tested: 3,333
Reached 1: 3,333
Selected record checks passed
Example trajectory checks passed
```

This output describes the expected result of the lightweight reference implementation.

The reference Python code is not the original production scanner.

It does not independently reproduce the full 33-billion-start exhaustive computation.

Selected record checks verify individual trajectories, not the global extremality of the reported records.

## 37. Computational Reproducibility and Archival Materials

The accompanying research archive described in the publication preserves the completed production scan materials.

These include:

- Production C source code.
- Platform-specific source variants.
- Portable source variants.
- Original executable binary.
- Final computational summary.
- Progress logs.
- Checkpoint data.
- Chunk-history data.
- Cycle-detection logs.
- Unresolved-trajectory logs.
- Historical first-descent records.
- Top-ten first-descent CSV tables.
- Top-ten total-time CSV tables.
- Top-ten reduced-peak CSV tables.
- Mathematical manuscript source.
- Compiled PDF publication.

The original executable is retained as part of the completed-run archival record.

Independent reproduction should preferably compile the supplied C source on the target platform.

### Research Resources

| Resource | Purpose |
|---|---|
| [Published PDF](Farhad_Banazadeh_Zenodo22829703_Ternary_7k_pm_1_over_6_Collatz_Type_Map_up_to_1e11.pdf) | Complete mathematical manuscript |
| README.md | Scientific overview and reference implementation |
| [Zenodo 22829703](https://zenodo.org/records/22829703) | Primary archival publication |
| [OEIS A397904](https://oeis.org/A397904) | Associated integer sequence |
| [Research repository](https://github.com/FarhadBanazadeh/sequence-computations) | Research and reproducibility resources |

The companion computational files described by the publication are not assumed to be present in this GitHub directory unless separately uploaded.

The Zenodo record provides the primary archival reference.

## 38. Relationship to the Infinite 7ʳ-Scaled Family

The present base system provides the foundation for the related infinite family

```math
\frac{7k\pm7^r}{6},\qquad r\geq0.
```

The corresponding scaled arithmetic domain is

```math
D_r=7^rD.
```

The scaled affine numerator is

```math
N_r(x)=7x+7^r\varepsilon(x).
```

Because

```math
7^r\equiv1\pmod{6},
```

the residue-dependent sign is preserved.

Since

```math
\gcd(7^r,6)=1,
```

the complete 2-adic and 3-adic valuations are also preserved under corresponding scaling.

The related scaled-family publication establishes the exact conjugacy

```math
\boxed{T_r(7^rn)=7^rT(n)}
```

and the all-iterate identity

```math
\boxed{T_r^j(7^rn)=7^rT^j(n)}
```

Consequently:

- The base fixed point 1 becomes the scaled fixed point 7ʳ.
- First-descent stopping times remain invariant.
- Total stopping times remain invariant.
- Minimal cycle periods remain invariant.
- Valuation words remain invariant.
- Absolute trajectory magnitudes scale by 7ʳ.
- The complete predecessor structure is transported.
- The finite base verification transfers to every corresponding scale.

The corresponding scaled publication is:

**A Ternary (7k ± 1)/6 Collatz-Type Map and Its (7k ± 7ʳ)/6 Scaled Family**

- **Author:** Farhad Banazadeh
- **Year:** 2026
- **DOI:** [10.5281/zenodo.22845484](https://doi.org/10.5281/zenodo.22845484)
- **Zenodo:** [Record 22845484](https://zenodo.org/records/22845484)

The present publication is the original base computation from which the scaled finite verification is inherited.

## 39. Global Convergence Conjecture

The unrestricted convergence conjecture for the reduced ternary system is

```math
\boxed{\forall n\in D,\ \exists j\geq0:T^j(n)=1}
```

The completed finite computation establishes this statement for every admissible starting integer below 10¹¹.

The unrestricted statement remains open.

Possible counterexamples would include:

- A nontrivial periodic orbit.
- An infinite nonperiodic trajectory that never reaches 1.

The exact algebraic identities and the natural residue model strongly constrain the possible behavior of such trajectories.

However, no unrestricted convergence theorem is claimed.

## 40. Mathematical Status and Logical Classification

The research distinguishes exact algebraic results, exhaustive finite computations, and probabilistic interpretations.

| Mathematical statement | Status |
|---|---|
| Residue-dependent branch integrality | Proved |
| Arithmetic-domain closure | Proved |
| Complete prime-adic reduction | Exact |
| Fixed point 1 | Proved |
| Fixed-point uniqueness | Elementary algebraic consequence |
| Diophantine cycle identity | Proved |
| Exact inverse formulas | Proved |
| Inverse congruence conditions | Proved |
| Periodic inverse-exponent arithmetic | Proved |
| Marginal valuation-density laws | Exact residue-density result |
| Joint valuation-density law | Exact fixed-resolution result |
| Exact one-step multiplier | Proved |
| Critical cycle-balance identity | Proved |
| Exhaustive verification below 10¹¹ | Completed finite computation |
| Admissible starts reaching 1 | 33,333,333,333 |
| Nontrivial cycles in the tested region | None detected |
| Unresolved tested trajectories | None |
| Maximum first-descent time | 35 |
| Maximum total stopping time | 77 |
| Largest reduced peak | 1,830,618,509,383 |
| Negative logarithmic drift | Natural residue-model result |
| Independent successive orbit residues | Not established |
| Universal convergence to 1 | Open |
| Absolute nonexistence of longer cycles | Open |

The finite computational result must not be confused with a proof over the entire infinite arithmetic domain.

The negative logarithmic drift must not be confused with a deterministic convergence theorem.

The uniqueness of the fixed point must not be confused with the uniqueness of all periodic orbits.

## 41. Conclusion

The reduced ternary map

```math
\frac{7k\pm1}{6}
```

with complete removal of all remaining factors of 2 and 3 defines a closed arithmetic dynamical system on positive integers coprime to 6.

Its fully reduced form is

```math
\boxed{T(n)=\frac{7n+\varepsilon(n)}{2^{a(n)}3^{b(n)}}}
```

The fixed point 1 is exact and unique among fixed points.

The completed exhaustive computation examined

```math
33{,}333{,}333{,}333
```

admissible starting integers below 10¹¹.

Every tested trajectory reached 1.

No nontrivial cycle and no unresolved trajectory were encountered.

The maximum first-descent stopping time was 35.

The maximum total stopping time was 77.

The largest reduced state observed was 1,830,618,509,383.

The natural residue model gives

```math
\mathbb{E}[a]=2,\qquad\mathbb{E}[b]=\frac32.
```

The expected idealized arithmetic multiplier is

```math
\mathbb{E}[M]=\frac7{12}.
```

The geometric typical multiplier is approximately

```math
0.3367876570.
```

The exact Diophantine cycle identity, inverse arithmetic, valuation distributions, and critical-balance conditions provide a detailed mathematical framework for understanding the observed behavior.

The present base publication also supports the exact transfer of its finite computational results to the infinite 7ʳ-scaled family.

The associated OEIS entry is A397904.

Universal convergence and the absolute nonexistence of nontrivial cycles remain open global questions.

## 42. Citation

Banazadeh, Farhad (2026). *Ternary (7k ± 1)/6 Collatz-Type Map with a Single Observed Attractor: Complete (2, 3)-Adic Reduction, Algebraic Cycle Analysis, and Exhaustive Computational Verification up to 10¹¹*. Zenodo.

**DOI:** [10.5281/zenodo.22829703](https://doi.org/10.5281/zenodo.22829703)

### BibTeX

```bibtex
@misc{Banazadeh2026TernarySevenCollatz,
  author = {Banazadeh, Farhad},
  title = {Ternary {$(7k \pm 1)/6$}
           Collatz-Type Map with a Single
           Observed Attractor:
           Complete {$(2,3)$}-Adic Reduction,
           Algebraic Cycle Analysis,
           and Exhaustive Computational
           Verification up to {$10^{11}$}},
  year = {2026},
  month = sep,
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22829703},
  url = {https://zenodo.org/records/22829703}
}
```

### OEIS Reference

The On-Line Encyclopedia of Integer Sequences, sequence A397904.

[https://oeis.org/A397904](https://oeis.org/A397904)

## 43. References and Related Research

1. Banazadeh, F. (2026). Ternary (7k ± 1)/6 Collatz-Type Map with a Single Observed Attractor: Complete (2, 3)-Adic Reduction, Algebraic Cycle Analysis, and Exhaustive Computational Verification up to 10¹¹. Zenodo. [DOI: 10.5281/zenodo.22829703](https://doi.org/10.5281/zenodo.22829703).

2. The On-Line Encyclopedia of Integer Sequences. [A397904](https://oeis.org/A397904).

3. Banazadeh, F. (2026). A Ternary (7k ± 1)/6 Collatz-Type Map and Its (7k ± 7ʳ)/6 Scaled Family. Zenodo. [DOI: 10.5281/zenodo.22845484](https://doi.org/10.5281/zenodo.22845484).

4. Banazadeh, F. (2026). Sequence Computations: Research articles, source code, computational packages, and reproducibility materials. [GitHub repository](https://github.com/FarhadBanazadeh/sequence-computations).

## 44. Researcher Profiles

**Author:** Farhad Banazadeh

- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [Sequence Computations](https://github.com/FarhadBanazadeh/sequence-computations)
- **DataCite Commons:** [Researcher Profile](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- **OEIS:** [A397904](https://oeis.org/A397904)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)

## 45. Keywords

Collatz-type maps, generalized Collatz dynamics, Syracuse-type maps, ternary dynamical systems, 7k ± 1, reduced affine maps, residue-dependent dynamics, arithmetic closure, 2-adic valuation, 3-adic valuation, complete prime-adic reduction, (2, 3)-adic reduction, integer sequences, OEIS A397904, discrete dynamical systems, fixed-point uniqueness, periodic orbits, Diophantine cycle identities, inverse branches, inverse congruences, predecessor trees, basin of attraction, modular arithmetic, multiplicative orders, Chinese remainder theorem, natural residue density, joint valuation distribution, arithmetic multiplier, geometric multiplier, logarithmic drift, critical cycle balance, first-descent stopping time, total stopping time, reduced peaks, exhaustive computational verification, computational number theory, 128-bit arithmetic, Brent cycle detection, scaled dynamical systems, exact algebraic conjugacy, reproducible research.

---

Original mathematical research and computational methodology by Farhad Banazadeh.

**Complete (2, 3)-adic reduction • OEIS A397904 • Exact cycle identities • Inverse-branch arithmetic • 33,333,333,333 verified starting states • Computational reproducibility**
