
# Ternary (5k ± 1)/4 Collatz-Type Map with Two Observed Attractors — V1

[![Research](https://img.shields.io/badge/Research-Number%20Theory-purple)](https://doi.org/10.5281/zenodo.22709065)
[![Verification](https://img.shields.io/badge/Verification-10%5E10-green)](https://doi.org/10.5281/zenodo.22709065)
[![Verified Starts](https://img.shields.io/badge/Verified%20Starts-5%20Billion-brightgreen)](https://doi.org/10.5281/zenodo.22709065)
[![Arithmetic](https://img.shields.io/badge/Arithmetic-2--Adic-blue)](https://doi.org/10.5281/zenodo.22709065)
[![Attractors](https://img.shields.io/badge/Observed%20Attractors-2-orange)](https://doi.org/10.5281/zenodo.22709065)
[![OEIS](https://img.shields.io/badge/OEIS-A400174-red)](https://oeis.org/A400174)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22709065.svg)](https://doi.org/10.5281/zenodo.22709065)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39?logo=orcid)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-181717?logo=github)](https://github.com/FarhadBanazadeh)

## Publication

**Ternary (5k ± 1)/4 Collatz-Type Map with Two Observed Attractors**

**Exhaustive Computational Verification up to 10¹⁰ — Algebraic Structure**

- **Author:** [Farhad Banazadeh](https://orcid.org/0009-0004-7023-0298)
- **Affiliation:** Independent Researcher
- **Manuscript date:** September 11, 2026
- **Version:** V1
- **Research field:** Number Theory, Computational Mathematics, and Discrete Dynamical Systems
- **Zenodo record:** [22709065](https://zenodo.org/records/22709065)
- **DOI:** [10.5281/zenodo.22709065](https://doi.org/10.5281/zenodo.22709065)
- **Related OEIS entry:** [A400174](https://oeis.org/A400174)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **LaTeX source:** [Research manuscript](Farhad_Banazadeh_Zenodo22709065_Ternary_5k_pm_1_over_4_Collatz_Type_Map_up_to_1e10.tex)

## 1. Research Overview

This research introduces and investigates a residue-dependent reduced Collatz-type arithmetic dynamical system based on

```math
\frac{5k\pm1}{4}.
```

The map operates on the positive odd integers.

At each iteration, the sign of the affine correction is determined by the current state modulo 4.

The resulting affine numerator is always divisible by 4, after which every remaining factor of 2 is removed.

The system exhibits two directly verified periodic attractors:

- The fixed point 1.
- The nontrivial three-cycle 7 → 9 → 11 → 7.

An exhaustive computational investigation evaluated every positive odd starting value strictly below 10¹⁰.

The total number of tested starting values was

```math
5{,}000{,}000{,}000.
```

Every tested trajectory entered one of the two observed attractors within the imposed computational safety bound.

The principal contributions include:

- Exact definition of a residue-dependent affine map.
- Complete two-adic reduction.
- Arithmetic closure on positive odd integers.
- Direct verification of two periodic attractors.
- Exact Diophantine identities for periodic orbits.
- Two-adic valuation-density analysis.
- Negative logarithmic drift heuristic.
- Arithmetic and geometric multiplier analysis.
- Critical valuation threshold.
- Exact inverse-branch formulas.
- Residue-controlled predecessor forests.
- Weighted inverse-branch analysis.
- Exhaustive verification through the 10¹⁰ cutoff.
- Independent computational cross-checking.
- Classification of five billion odd starting values.
- Stopping-time distributions.
- Reduced and raw affine peak records.
- Extreme valuation records.
- Normalized peak amplification records.
- Finite-range basin statistics.
- Reproducible computational methodology.

The exhaustive finite verification does not constitute a proof of unrestricted global convergence.

## 2. Definition of the Arithmetic Domain

Define the admissible state space by

```math
D=\{1,3,5,7,9,11,\ldots\}.
```

Equivalently,

```math
D=\{x\in\mathbb{Z}_{>0}:2\nmid x\}.
```

Every admissible state satisfies exactly one of the two residue conditions

```math
x\equiv1\pmod4
```

or

```math
x\equiv3\pmod4.
```

The map is defined directly on odd states.

Even integers may be reduced to their odd representatives by removing all initial factors of 2.

This initial reduction is distinct from an application of the reduced affine map.

## 3. Residue-Dependent Sign Function

Define the signed correction by the following rule:

| Current residue modulo 4 | Correction | Affine numerator |
|---:|---:|---|
| 1 | −1 | 5x − 1 |
| 3 | +1 | 5x + 1 |

The correction function satisfies

```math
\varepsilon(x)\in\{-1,+1\}.
```

The affine numerator is

```math
N(x)=5x+\varepsilon(x).
```

Since

```math
5\equiv1\pmod4,
```

the residue-dependent sign guarantees

```math
N(x)\equiv0\pmod4.
```

The sign is uniquely determined by the current odd state.

There is no random sign selection.

## 4. Complete Two-Adic Reduction

For a positive integer m, define the two-adic valuation by

```math
\nu_2(m)=\max\{a\geq0:2^a\mid m\}.
```

Define the odd-part reduction operator by

```math
R_2(m)=\frac{m}{2^{\nu_2(m)}}.
```

This operation removes every factor of 2 from its argument.

For example,

```math
R_2(36)=9.
```

```math
R_2(44)=11.
```

```math
R_2(56)=7.
```

```math
R_2(128)=1.
```

The complete valuation includes all mandatory and additional factors of 2 removed during a reduced iteration.

## 5. Definition of the Reduced Map

The central reduced arithmetic map is

```math
T(x)=\frac{5x+\varepsilon(x)}{2^{\nu_2(5x+\varepsilon(x))}}.
```

Equivalently,

```math
T(x)=R_2(N(x)).
```

An alternative formulation first computes the integer quotient

```math
G(x)=\frac{5x+\varepsilon(x)}4.
```

The remaining factors of 2 are then removed:

```math
T(x)=R_2(G(x)).
```

Both formulations define exactly the same odd-to-odd dynamical system.

Each reduced iteration consists of:

1. Determining the current residue modulo 4.
2. Selecting the corresponding sign.
3. Forming the affine numerator.
4. Removing every factor of 2.
5. Returning the resulting positive odd integer.

## 6. Arithmetic Closure

**Proposition — Closure of the odd domain.**

For every positive odd integer x,

```math
\nu_2(N(x))\geq2.
```

Consequently,

```math
T(x)\in D.
```

**Proof.**

If the current state has the form

```math
x=4m+1,
```

then

```math
5x-1=20m+4=4(5m+1).
```

If the current state has the form

```math
x=4m+3,
```

then

```math
5x+1=20m+16=4(5m+4).
```

Thus both affine branches produce positive integers divisible by 4.

Removing every factor of 2 leaves a positive odd integer.

Therefore,

```math
T(D)\subseteq D.
```

Every subsequent reduced iterate remains admissible.

## 7. Exact Counting of Admissible Starting Values

For a positive integer cutoff X, let A(X) denote the number of positive odd integers strictly below X.

Then

```math
A(X)=\left\lfloor\frac X2\right\rfloor.
```

For the even powers-of-ten cutoffs used in the research,

```math
A(10^m)=\frac{10^m}{2}.
```

The natural density of positive odd integers among all positive integers is

```math
\frac12.
```

Selected exact counts are:

| Exclusive upper bound | Positive odd starts |
|---:|---:|
| 10 | 5 |
| 100 | 50 |
| 1,000 | 500 |
| 10,000 | 5,000 |
| 100,000 | 50,000 |
| 10⁶ | 500,000 |
| 10⁷ | 5,000,000 |
| 10⁸ | 50,000,000 |
| 10⁹ | 500,000,000 |
| 10¹⁰ | 5,000,000,000 |

The full production computation therefore tested exactly five billion admissible starting values.

## 8. Elementary Numerical Examples

| Starting state | Correction | Affine numerator | Complete valuation | Reduced output |
|---:|---:|---:|---:|---:|
| 1 | −1 | 4 | 2 | 1 |
| 3 | +1 | 16 | 4 | 1 |
| 5 | −1 | 24 | 3 | 3 |
| 7 | +1 | 36 | 2 | 9 |
| 9 | −1 | 44 | 2 | 11 |
| 11 | +1 | 56 | 3 | 7 |
| 13 | −1 | 64 | 6 | 1 |
| 15 | +1 | 76 | 2 | 19 |
| 17 | −1 | 84 | 2 | 21 |
| 19 | +1 | 96 | 5 | 3 |
| 21 | −1 | 104 | 3 | 13 |
| 23 | +1 | 116 | 2 | 29 |
| 25 | −1 | 124 | 2 | 31 |
| 27 | +1 | 136 | 3 | 17 |
| 29 | −1 | 144 | 4 | 9 |
| 31 | +1 | 156 | 2 | 39 |

These examples demonstrate that the complete valuation can vary substantially between neighboring admissible states.

## 9. The Fixed Point

Direct calculation gives

```math
T(1)=\frac{5-1}{4}=1.
```

Thus the first observed attractor is

```math
C_1=\{1\}.
```

Its minimal period is one.

### Uniqueness of the positive fixed point

Suppose an admissible state satisfies

```math
T(x)=x.
```

For some integer a of at least two,

```math
2^ax=5x+\varepsilon(x).
```

Rearranging gives

```math
(2^a-5)x=\varepsilon(x).
```

The right-hand side has absolute value one.

Since x is a positive integer, it follows that

```math
x=1.
```

Therefore,

```math
T(x)=x\iff x=1.
```

The map has exactly one positive fixed point.

This elementary result does not exclude additional periodic orbits of greater length.

## 10. The Observed Three-Cycle

The second observed periodic attractor is

```math
C_3=\{7,9,11\}.
```

Its directed cycle is

```math
7\to9\to11\to7.
```

The exact transitions are:

| Current state | Correction | Affine numerator | Valuation | Next state |
|---:|---:|---:|---:|---:|
| 7 | +1 | 36 | 2 | 9 |
| 9 | −1 | 44 | 2 | 11 |
| 11 | +1 | 56 | 3 | 7 |

Indeed,

```math
5\cdot7+1=36=2^2\cdot9.
```

```math
5\cdot9-1=44=2^2\cdot11.
```

```math
5\cdot11+1=56=2^3\cdot7.
```

All three states are distinct.

The minimal period is exactly three.

The existence of this cycle is established by direct arithmetic, independently of the exhaustive computation.

## 11. Valuation and Correction Words

Starting at 7, the complete valuation word of the observed three-cycle is

```math
(2,2,3).
```

The corresponding signed correction word is

```math
(+1,-1,+1).
```

The accumulated valuation over one complete period is

```math
A=2+2+3=7.
```

The mean valuation is

```math
\frac AL=\frac73\approx2.3333333333.
```

The cycle contains two minimum-valuation steps and one stronger reduction.

The two expanding steps are balanced by the final contracting step.

## 12. Classification of the Observed Attractors

| Attractor | Minimal period | Number of states | Minimum state | Maximum state |
|---|---:|---:|---:|---:|
| Fixed point 1 | 1 | 1 | 1 | 1 |
| Three-cycle | 3 | 3 | 7 | 11 |

Define the combined observed attractor set by

```math
\mathcal{A}=\{1,7,9,11\}.
```

There are four states belonging to the two observed periodic attractors.

Both attractors are invariant under the reduced map.

The global absence of additional longer cycles remains unproved.

## 13. Explicit Numerical Trajectories

The following examples illustrate capture into the two observed basins.

### Capture by the fixed point

```math
5\to3\to1.
```

The transitions are

```math
T(5)=\frac{24}{8}=3.
```

```math
T(3)=\frac{16}{16}=1.
```

Another example is

```math
17\to21\to13\to1.
```

A trajectory containing initial expansion is

```math
15\to19\to3\to1.
```

### Capture by the three-cycle

Starting from 23,

```math
23\to29\to9.
```

The state 9 belongs to the observed three-cycle.

Subsequent iteration gives

```math
9\to11\to7\to9.
```

These elementary examples are derived directly from the map definition.

They illustrate the existence of two distinct forward basins.

## 14. General Orbit Recurrence

For an admissible starting state x, define

```math
x_0=x.
```

The forward orbit is generated by

```math
x_{i+1}=T(x_i).
```

At each iteration, define

```math
a_i=\nu_2(5x_i+\varepsilon_i).
```

The exact recurrence is

```math
2^{a_i}x_{i+1}=5x_i+\varepsilon_i.
```

Every complete valuation satisfies

```math
a_i\geq2.
```

For a finite segment of length m, define

```math
A_m=\sum_{i=0}^{m-1}a_i.
```

The accumulated valuation records the total number of factors of 2 removed along the segment.

The valuation and correction words are determined entirely by the starting state.

## 15. Exact Finite-Iteration Identity

Successive substitution of the affine recurrence yields

```math
2^{A_m}x_m=5^mx_0+\sum_{j=0}^{m-1}5^{m-1-j}\varepsilon_j2^{S_j}.
```

Here,

```math
S_j=\sum_{i=0}^{j-1}a_i.
```

The initial partial sum is

```math
S_0=0.
```

This identity is valid for every finite admissible trajectory segment.

It separates the principal multiplicative term from the accumulated signed affine corrections.

## 16. Exact Diophantine Identity for Periodic Orbits

Suppose an admissible periodic orbit has length L.

For each iteration,

```math
2^{a_i}x_{i+1}=5x_i+\varepsilon_i.
```

Define

```math
A=\sum_{i=0}^{L-1}a_i.
```

Also define

```math
S_j=\sum_{i=0}^{j-1}a_i.
```

Successive substitution gives

```math
2^Ax_L=5^Lx_0+\sum_{j=0}^{L-1}5^{L-1-j}\varepsilon_j2^{S_j}.
```

Since the orbit is periodic,

```math
x_L=x_0.
```

Therefore,

```math
(2^A-5^L)x_0=\sum_{j=0}^{L-1}5^{L-1-j}\varepsilon_j2^{S_j}.
```

Equivalently,

```math
x_0=\frac{\sum_{j=0}^{L-1}5^{L-1-j}\varepsilon_j2^{S_j}}{2^A-5^L}.
```

The denominator is nonzero because a positive power of 2 cannot equal a positive power of 5.

This is an exact necessary arithmetic condition for every periodic orbit.

A candidate solution must additionally satisfy:

- Positivity.
- Integrality.
- Odd-state admissibility.
- Correct residue-dependent signs.
- Exact two-adic valuations.
- Periodic closure.

The identity alone is not sufficient to establish or exclude every possible cycle.

## 17. Verification of the Fixed-Point Identity

For the fixed point,

```math
L=1,\qquad A=2,\qquad\varepsilon_0=-1.
```

The cycle identity becomes

```math
(2^2-5)x_0=-1.
```

Hence,

```math
-x_0=-1.
```

Therefore,

```math
x_0=1.
```

The fixed point satisfies the general Diophantine identity exactly.

## 18. Verification of the Three-Cycle Identity

For the observed three-cycle beginning at 7,

```math
L=3,\qquad A=7.
```

The partial valuation sums are

```math
S_0=0,\qquad S_1=2,\qquad S_2=4.
```

The signed correction sum is

```math
5^2-5\cdot2^2+2^4.
```

Evaluating gives

```math
25-20+16=21.
```

The left-hand side is

```math
(2^7-5^3)\cdot7.
```

Since

```math
2^7-5^3=128-125=3,
```

we obtain

```math
3\cdot7=21.
```

Thus both sides agree exactly.

The observed three-cycle satisfies the general periodic-orbit identity.

## 19. Signed Corrections and Cycle Restrictions

The correction sequence contains both positive and negative values.

Consequently, the signed correction sum in the cycle identity does not have a universally prescribed sign.

The fixed point gives

```math
2^2-5=-1.
```

The three-cycle gives

```math
2^7-5^3=3.
```

Thus both signs of the denominator occur among the directly verified periodic orbits.

A general inequality requiring the denominator to be positive cannot be inferred from the cycle identity alone.

Any global cycle-exclusion argument must incorporate the complete signed arithmetic structure.

## 20. Exact Two-Adic Valuation Distribution

The residue-dependent sign forces at least two factors of 2.

Among uniformly distributed odd residue classes, the natural valuation distribution is

```math
\Pr(a=k)=2^{-(k-1)},\qquad k\geq2.
```

The corresponding tail distribution is

```math
\Pr(a\geq k)=2^{-(k-2)}.
```

Each additional factor of 2 imposes one further binary congruence condition.

The first valuation probabilities are:

| Complete valuation | Exact probability | Percentage |
|---:|---:|---:|
| 2 | 1/2 | 50% |
| 3 | 1/4 | 25% |
| 4 | 1/8 | 12.5% |
| 5 | 1/16 | 6.25% |
| 6 | 1/32 | 3.125% |
| 7 | 1/64 | 1.5625% |
| 8 | 1/128 | 0.78125% |

The probabilities sum to one:

```math
\sum_{k=2}^{\infty}2^{-(k-1)}=1.
```

This is an exact residue-class distribution.

It does not establish independence of consecutive valuations along deterministic trajectories.

## 21. Expected Complete Valuation

The expected complete valuation under the natural residue model is

```math
\mathbb{E}[a]=\sum_{k=2}^{\infty}k2^{-(k-1)}.
```

Evaluating the series gives

```math
\mathbb{E}[a]=3.
```

Since two factors of 2 are mandatory, the expected additional valuation is

```math
\mathbb{E}[a-2]=1.
```

The residue model therefore predicts an average removal of three factors of 2 per reduced iteration.

This expectation is not an established universal time average along every arithmetic orbit.

## 22. Exact One-Step Expansion and Contraction

The exact one-step ratio is

```math
\frac{T(x)}x=\frac{5+\varepsilon(x)/x}{2^a}.
```

For large x, the signed correction becomes small relative to the principal affine term.

The approximate multiplier is

```math
M=\frac5{2^a}.
```

Selected multipliers are:

| Complete valuation | Approximate multiplier | Behavior |
|---:|---:|---|
| 2 | 1.25 | Expansion |
| 3 | 0.625 | Contraction |
| 4 | 0.3125 | Strong contraction |
| 5 | 0.15625 | Strong contraction |
| 6 | 0.078125 | Strong contraction |
| 7 | 0.0390625 | Strong contraction |

The minimum valuation is the only expanding regime for nonfixed admissible states.

Every step with valuation at least three produces strict contraction.

The fixed point 1 is the exceptional nonexpanding state with valuation two.

## 23. Negative Logarithmic Drift

For large states,

```math
\log\frac{T(x)}x\approx\log5-a\log2.
```

Using the residue-model expectation,

```math
\mathbb{E}[\Delta\log]\approx\log5-3\log2.
```

Equivalently,

```math
\mathbb{E}[\Delta\log]\approx\log\frac58.
```

Numerically,

```math
\log\frac58\approx-0.4700036292.
```

The corresponding geometric typical multiplier is

```math
\frac58=0.625.
```

The negative model logarithmic drift provides a quantitative heuristic for typical downward behavior.

However, arithmetic trajectories are deterministic and may exhibit correlated valuation patterns.

Negative expected logarithmic drift does not prove global convergence.

## 24. Arithmetic and Geometric Mean Multipliers

Define the idealized multiplier by

```math
M=\frac5{2^a}.
```

Its ordinary arithmetic expectation is

```math
\mathbb{E}[M]=\sum_{k=2}^{\infty}\frac5{2^k}2^{-(k-1)}.
```

Rearranging,

```math
\mathbb{E}[M]=10\sum_{k=2}^{\infty}4^{-k}.
```

Evaluating gives

```math
\mathbb{E}[M]=\frac56.
```

The geometric mean is instead

```math
\exp(\mathbb{E}[\log M])=\frac58.
```

The distinction is important:

| Quantity | Exact model value | Approximate value |
|---|---:|---:|
| Arithmetic mean multiplier | 5/6 | 0.8333333333 |
| Geometric mean multiplier | 5/8 | 0.625 |
| Mean logarithmic increment | log(5/8) | −0.4700036292 |

Both multipliers are below one.

Nevertheless, neither model expectation proves that every deterministic orbit eventually reaches an observed attractor.

## 25. Critical Average Valuation

For a finite segment containing m reduced iterations, the principal multiplicative factor is

```math
\frac{5^m}{2^{A_m}}.
```

Ignoring the bounded additive corrections, the segment contracts when

```math
2^{A_m}>5^m.
```

Equivalently,

```math
\frac{A_m}{m}>\log_2 5.
```

The critical average valuation is

```math
a_{\mathrm{crit}}=\log_2 5\approx2.3219280949.
```

The residue-model expectation is

```math
\mathbb{E}[a]=3.
```

The margin above the critical value is

```math
3-\log_2 5\approx0.6780719051.
```

This positive margin explains the negative logarithmic drift in the idealized model.

The critical threshold concerns the principal multiplicative factor, not an unconditional exact contraction criterion for every finite-state segment.

## 26. Exact Logarithmic Orbit Identity

For each reduced step,

```math
\frac{x_{i+1}}{x_i}=\frac5{2^{a_i}}\left(1+\frac{\varepsilon_i}{5x_i}\right).
```

Multiplying over a finite segment gives

```math
\frac{x_m}{x_0}=\frac{5^m}{2^{A_m}}\prod_{i=0}^{m-1}\left(1+\frac{\varepsilon_i}{5x_i}\right).
```

Taking logarithms yields

```math
\log\frac{x_m}{x_0}=m\log5-A_m\log2+\sum_{i=0}^{m-1}\log\left(1+\frac{\varepsilon_i}{5x_i}\right).
```

This identity is exact.

The final sum represents the finite-state correction to the large-scale multiplicative model.

The signed corrections may increase or decrease the principal multiplicative estimate.

## 27. Large Transient Excursions

In the independent-residue idealization, a run of r consecutive minimum-valuation steps has probability

```math
2^{-r}.
```

Its approximate growth multiplier is

```math
\left(\frac54\right)^r.
```

Such runs are increasingly uncommon in the model but are not forbidden.

More general excursions occur when the accumulated valuation temporarily falls below the critical balance

```math
A_m<m\log_2 5.
```

The principal multiplicative factor then exceeds one.

The production computation demonstrates that substantial transient growth can coexist with negative model logarithmic drift.

In particular, one tested trajectory reached a reduced peak more than 3,673 times its starting value.

The independent-run probability remains heuristic when applied to actual deterministic orbit segments.

## 28. Exact Periodic-Orbit Logarithmic Balance

For a periodic orbit of length L, the total logarithmic change is zero.

Therefore,

```math
0=L\log5-A\log2+\sum_{i=0}^{L-1}\log\left(1+\frac{\varepsilon_i}{5x_i}\right).
```

Rearranging gives

```math
\frac AL=\log_2 5+\frac1{L\log2}\sum_{i=0}^{L-1}\log\left(1+\frac{\varepsilon_i}{5x_i}\right).
```

This is an exact arithmetic balance condition.

For a hypothetical cycle consisting entirely of large states, the finite-state correction terms are small.

Its mean valuation must therefore lie close to

```math
\log_2 5\approx2.3219280949.
```

This is below the residue-model expectation of three.

A large periodic orbit would require a constrained valuation profile together with exact integrality and residue consistency.

This structural observation is not a proof excluding additional cycles.

## 29. Inverse-Branch Arithmetic

Suppose an admissible predecessor x satisfies

```math
T(x)=y.
```

For some complete valuation a,

```math
2^ay=5x+\varepsilon.
```

Solving for the predecessor gives

```math
x=\frac{2^ay-\varepsilon}{5}.
```

The two inverse expressions are:

| Forward correction | Candidate predecessor |
|---|---|
| −1 | (2ᵃy + 1)/5 |
| +1 | (2ᵃy − 1)/5 |

The candidate must be a positive odd integer.

It must also satisfy the appropriate residue-dependent sign condition.

Because y is odd, an admissible solution automatically has exact complete valuation a.

## 30. Modular Restrictions on Inverse Branches

Integrality requires

```math
2^ay\equiv\varepsilon\pmod5.
```

The powers of 2 modulo 5 repeat with period four:

| Exponent modulo 4 | Power of 2 modulo 5 |
|---:|---:|
| 0 | 1 |
| 1 | 2 |
| 2 | 4 |
| 3 | 3 |

The admissible inverse exponent classes are:

| Target residue modulo 5 | Correction −1: a mod 4 | Correction +1: a mod 4 |
|---:|---:|---:|
| 0 | None | None |
| 1 | 2 | 0 |
| 2 | 1 | 3 |
| 3 | 3 | 1 |
| 4 | 0 | 2 |

Only exponents of at least two are permitted.

Since the affine numerator is congruent to either −1 or +1 modulo 5, no reduced output can be divisible by 5.

Thus,

```math
5\nmid T(x).
```

Odd multiples of 5 remain valid initial states, but they have no predecessors under the reduced map.

## 31. Predecessor Forests and Functional Graph

The functional graph has the positive odd integers as its vertices.

Every vertex has exactly one outgoing edge,

```math
x\to T(x).
```

Define P(y) to be the set of all admissible predecessors of y:

```math
P(y)=\{x\in D:T(x)=y\}.
```

Repeated inverse iteration generates predecessor structures attached to the observed periodic attractors.

For the fixed point, one inverse chain is

```math
1\leftarrow3\leftarrow5.
```

Another predecessor of 1 is 13.

For the three-cycle, the periodic core is

```math
7\leftarrow11\leftarrow9\leftarrow7.
```

Additional predecessors feed into the cycle states.

For example,

```math
9\leftarrow29\leftarrow23.
```

The nonperiodic portions of the captured components form arithmetic predecessor trees attached to the periodic cores.

The inverse structures depend on target residues modulo 5 and admissible valuation classes modulo 4.

## 32. Weighted Inverse-Branch Model

The natural valuation law assigns the idealized weight

```math
w(a)=2^{-(a-1)},\qquad a\geq2.
```

For a fixed admissible exponent class, let r be its smallest representative of at least two.

The corresponding formal incoming weight is

```math
W_r=\sum_{m=0}^{\infty}2^{-(r+4m-1)}.
```

Evaluating the geometric series gives

```math
W_r=\frac{2^{-(r-1)}}{1-2^{-4}}.
```

The four possible class weights are:

| Smallest admissible exponent | Exponent modulo 4 | Exact weight |
|---:|---:|---:|
| 2 | 2 | 8/15 |
| 3 | 3 | 4/15 |
| 4 | 0 | 2/15 |
| 5 | 1 | 1/15 |

Different target residue classes receive different weighted collections of inverse branches.

This produces a natural transfer-of-mass interpretation of the predecessor forests.

The formal weights are model quantities.

They are not established exact natural densities of the infinite basins.

## 33. Definition of the Two Forward Basins

Let B1 denote the forward basin of the fixed point.

Let B3 denote the forward basin of the observed three-cycle.

Their definitions are

```math
B_1=\{x\in D:\exists j\geq0,\ T^j(x)=1\}.
```

```math
B_3=\{x\in D:\exists j\geq0,\ T^j(x)\in C_3\}.
```

Because the map is deterministic and the periodic attractors are disjoint,

```math
B_1\cap B_3=\varnothing.
```

The finite exhaustive computation establishes that every tested admissible starting value belongs to one of these two basins.

The unrestricted global statement

```math
D=B_1\cup B_3
```

remains conjectural.

## 34. Interpretation of the Unequal Basin Proportions

The observed basin proportions are approximately 72% and 28%.

The two periodic cores have different arithmetic predecessor structures.

The admissible inverse branches depend on:

- Target residues modulo 5.
- Complete valuation classes modulo 4.
- Positivity and integrality.
- Exact sign consistency.
- Residue configurations of subsequent inverse generations.

The weighted inverse-tree interpretation provides a structural explanation for why the two basins need not have equal density.

However, the observed proportions have not been derived exactly from first principles.

Neither the existence nor the exact values of limiting natural basin densities have been established.

In particular, the finite data do not prove limiting proportions of exactly 18/25 and 7/25.

## 35. Definition of Attractor-Entry Stopping Time

For a trajectory reaching the observed attractor set, define

```math
\tau(x)=\min\{j\geq0:T^j(x)\in\mathcal{A}\}.
```

The stopping time counts reduced applications of T before first attractor entry.

A starting state already belonging to an observed attractor has stopping time zero.

For example,

```math
\tau(1)=\tau(7)=\tau(9)=\tau(11)=0.
```

This stopping convention is distinct from:

- First descent below the starting value.
- First repeated state.
- Number of individual divisions by 2.
- Completion of a full terminal cycle.

The production C programs use first attractor entry as the stopping criterion.

## 36. Reduced and Raw Affine Peak Statistics

For a captured trajectory, define its reduced odd peak by

```math
P(x)=\max_{0\leq j\leq\tau(x)}T^j(x).
```

The reduced peak includes the starting state and the first attractor-entry state.

The raw affine peak records the largest unreduced affine numerator encountered during the transient.

For a nonempty transient,

```math
Q(x)=\max_{0\leq j<\tau(x)}N(T^j(x)).
```

The normalized reduced peak ratio is

```math
R(x)=\frac{P(x)}x.
```

These statistics measure different aspects of transient growth.

The largest absolute reduced peak need not correspond to the largest normalized peak ratio.

The raw affine peak is distinct from the reduced odd peak because it is measured before complete two-adic division.

## 37. Exhaustive Computational Methodology

Two C implementations were used in the research:

- `collatz5_scan_1e10.c`
- `collatz5_deep_scan.c`

The principal scanner records:

- Basin counts.
- Mean stopping time.
- Maximum stopping time.
- Maximum reduced odd peak.
- Maximum raw affine peak.

The independent deep scanner additionally records:

- Full stopping-time histogram.
- Maximum encountered complete valuation.
- Maximum reduced-peak/start ratio.
- Full trajectories of selected record holders.

Both scanners use unsigned 128-bit arithmetic for evolving odd states and raw affine numerators.

The safety limit is one million reduced iterations per starting value.

Every positive odd starting value below the stated cutoff is tested.

No random sampling is used.

## 38. Computational Environment

The recorded production environment was:

| Component | Configuration |
|---|---|
| Programming language | C |
| Compiler | Apple LLVM/Clang 10.0.0 |
| Architecture | x86_64 |
| Operating system | macOS |
| Orbit arithmetic | Unsigned 128-bit integers |
| Optimization | O3 and native architecture |
| Safety limit | 1,000,000 reduced iterations |

The use of unsigned 128-bit arithmetic provides substantial numerical headroom for the observed trajectories.

It does not imply that every possible trajectory from an unrestricted starting value fits within a fixed-width integer representation.

## 39. Exhaustive Finite-Range Results

The following table summarizes the exhaustive computations.

| Exclusive upper bound | Odd starts | Basin 1 | Basin 3-cycle | Mean steps | Maximum steps |
|---:|---:|---:|---:|---:|---:|
| 10⁶ | 500,000 | 72.246200% | 27.753800% | 24.220062 | 95 |
| 10⁸ | 50,000,000 | 71.837990% | 28.162010% | 33.982627 | 145 |
| 10⁹ | 500,000,000 | 71.898479% | 28.101521% | 38.874384 | 153 |
| 10¹⁰ | 5,000,000,000 | 71.988495% | 28.011505% | 43.775640 | 174 |

Each row is exhaustive for its corresponding finite starting interval.

The full computation extends the earlier 10⁶ cutoff by four orders of magnitude.

All five billion admissible starts below 10¹⁰ were resolved.

## 40. Exact Basin Counts at the Full Cutoff

The full production basin counts were:

| Observed attractor | Exact number of starts | Percentage |
|---|---:|---:|
| Fixed point 1 | 3,599,424,753 | 71.988495060% |
| Three-cycle | 1,400,575,247 | 28.011504940% |
| Total | 5,000,000,000 | 100% |

The exact count identity is

```math
3{,}599{,}424{,}753+1{,}400{,}575{,}247=5{,}000{,}000{,}000.
```

The finite basin-frequency vector is

```math
p_b(10^{10})=(0.71988495060,\ 0.28011504940).
```

These are exact finite empirical frequencies derived from exhaustive integer counts.

They are not statistical estimates based on a random sample.

The existence of limiting natural densities remains open.

## 41. Mean Stopping-Time Statistics

The reported mean stopping times at the four principal cutoffs are:

| Exclusive upper bound | Mean stopping time |
|---:|---:|
| 10⁶ | 24.220062 |
| 10⁸ | 33.982626840 |
| 10⁹ | 38.874384282 |
| 10¹⁰ | 43.775639881800 |

The observed mean increases across the tested cutoffs.

The finite data provide computational targets for future theoretical analysis.

No asymptotic stopping-time law is established by these observations.

## 42. Maximum Stopping-Time Record

The maximum observed stopping time in the full production scan was

```math
\tau_{\max}=174.
```

The corresponding starting value was

```math
x_0=8{,}793{,}787{,}045.
```

The cumulative maximum stopping times were:

| Exclusive upper bound | Maximum stopping time |
|---:|---:|
| 10⁶ | 95 |
| 10⁸ | 145 |
| 10⁹ | 153 |
| 10¹⁰ | 174 |

The record refers to the finite verified starting interval.

It is not a claimed maximum over the entire infinite odd domain.

## 43. Stopping-Time Histogram and Extreme Tail

The deep scan records the complete stopping-time histogram.

The observed stopping-time range extends from zero through 174.

The upper tail is sparse.

Exactly one starting value was observed at each of the following stopping times:

| Stopping time | Number of starting values |
|---:|---:|
| 170 | 1 |
| 171 | 1 |
| 172 | 1 |
| 173 | 1 |
| 174 | 1 |

The maximum stopping time of 174 was attained by the starting value 8,793,787,045.

These frequencies are reported finite computational results.

They do not establish an asymptotic distribution for unrestricted stopping times.

## 44. Largest Reduced Odd Peak

The largest reduced odd peak recorded in the complete scan was

```math
P_{\max}=11{,}134{,}926{,}214{,}451.
```

The corresponding starting value was

```math
x_0=9{,}250{,}534{,}785.
```

The peak exceeds 10¹³, although the starting-value cutoff was 10¹⁰.

The result demonstrates substantial transient growth before eventual capture.

The largest reduced peak and the largest stopping time occur on different starting trajectories.

## 45. Largest Raw Affine Peak

The largest raw affine numerator recorded in the complete computation was

```math
Q_{\max}=55{,}674{,}631{,}072{,}256.
```

The corresponding starting value was

```math
x_0=9{,}250{,}534{,}785.
```

This is the same starting value that produces the largest reduced odd peak.

The maximum reduced odd state satisfies

```math
11{,}134{,}926{,}214{,}451\equiv3\pmod4.
```

Its affine numerator is therefore

```math
5\cdot11{,}134{,}926{,}214{,}451+1.
```

Evaluating gives

```math
55{,}674{,}631{,}072{,}256.
```

The raw affine peak and the reduced peak are thus consistent with the exact branch rule.

## 46. Maximum Encountered Two-Adic Valuation

The deep scan recorded a maximum complete valuation of

```math
a_{\max}=34.
```

The corresponding trajectory began at

```math
x_0=2{,}814{,}749{,}767.
```

The extreme valuation occurred at the odd state

```math
x=3{,}435{,}973{,}837.
```

Since this state is congruent to one modulo four, its affine numerator is

```math
N(x)=5x-1.
```

Direct calculation gives

```math
5\cdot3{,}435{,}973{,}837-1=17{,}179{,}869{,}184.
```

Moreover,

```math
17{,}179{,}869{,}184=2^{34}.
```

Consequently,

```math
T(3{,}435{,}973{,}837)=1.
```

This extreme valuation removes 34 factors of 2 in a single reduced iteration.

The example demonstrates how a very large odd state can collapse directly to the fixed point.

## 47. Maximum Reduced-Peak/Start Ratio

The largest observed normalized reduced peak ratio was

```math
R_{\max}\approx3673.419845666274.
```

The corresponding starting value was

```math
x_0=2{,}750{,}717{,}625.
```

Its reduced odd peak was

```math
P(x_0)=10{,}104{,}540{,}713{,}499.
```

The exact normalized ratio is

```math
R(x_0)=\frac{10{,}104{,}540{,}713{,}499}{2{,}750{,}717{,}625}.
```

The trajectory therefore reached a reduced state more than 3,673 times its starting value.

The record demonstrates that strong transient expansion is compatible with eventual capture.

The largest normalized peak ratio and the largest absolute reduced peak occur on different trajectories.

## 48. Consolidated Computational Records

| Record | Reported value | Starting value |
|---|---:|---:|
| Maximum stopping time | 174 | 8,793,787,045 |
| Maximum reduced odd peak | 11,134,926,214,451 | 9,250,534,785 |
| Maximum raw affine peak | 55,674,631,072,256 | 9,250,534,785 |
| Maximum complete valuation | 34 | 2,814,749,767 |
| Maximum normalized peak ratio | 3673.419845666274 | 2,750,717,625 |

The record statistics describe the complete finite scan below 10¹⁰.

They do not establish universal upper bounds for the infinite domain.

## 49. Independent Computational Cross-Checking

The research uses two separate C implementations.

The statistics-rich deep scanner independently reproduced the principal production results.

The reported agreement includes:

- Exact basin counts.
- Mean stopping time.
- Maximum stopping time.
- Maximum reduced odd peak.
- Maximum raw affine peak.

The deep scanner additionally provides the stopping-time histogram, valuation records, normalized peak ratios, and record trajectories.

Agreement between the two implementations strengthens the internal computational cross-check.

It remains a finite computational verification rather than a global mathematical proof.

## 50. Exact Finite Computational Statement

Define the verified starting set by

```math
D_{10}=\{x\in D:1\leq x<10^{10}\}.
```

The set contains exactly

```math
5{,}000{,}000{,}000
```

positive odd integers.

The completed production computation reports that

```math
\forall x\in D_{10},\ \exists j\geq0:\ T^j(x)\in\mathcal{A}.
```

Every tested trajectory entered one of the two observed attractors within the imposed safety bound.

The unresolved count was zero.

No additional attractor was encountered.

The result is exact relative to the executed finite computation and its archived implementation.

## 51. Initial Reduction of Even Starting Values

For an arbitrary positive integer m, define its initial odd representative by

```math
x=R_2(m).
```

Then

```math
x=\frac{m}{2^{\nu_2(m)}}.
```

The resulting state belongs to D and satisfies

```math
x\leq m.
```

Consequently, every positive integer below 10¹⁰ has an initial odd representative within the verified starting interval.

After initial removal of factors of 2, its subsequent dynamics are governed by T.

The production count of five billion refers specifically to the distinct odd starting states.

It does not count even integers as additional independent reduced starting values.

## 52. Global Two-Attractor Conjecture

The finite computational and algebraic evidence motivates the following global conjecture.

**Conjecture — Global Two-Attractor Convergence.**

Every positive odd integer eventually enters exactly one of the two observed periodic attractors:

```math
\{1\}
```

or

```math
\{7,9,11\}.
```

Equivalently,

```math
\forall x\in D,\ \exists j\geq0:\ T^j(x)\in\mathcal{A}.
```

The conjecture asserts that the two observed attractors exhaust the positive periodic behavior and that every positive odd orbit is eventually captured.

The supporting evidence includes:

- Direct arithmetic verification of the observed attractors.
- Exhaustive testing of five billion odd starting states.
- Absence of unresolved trajectories in the tested interval.
- Independent computational agreement.
- Negative two-adic logarithmic drift.
- Exact periodic-orbit identities.
- Residue-controlled inverse structures.

These observations do not constitute a proof of the global conjecture.

Additional longer cycles and exceptional nonconvergent trajectories have not been excluded globally.

## 53. OEIS Registration — A400174

The arithmetic dynamical system studied in this research is associated with the following entry in the On-Line Encyclopedia of Integer Sequences:

[![OEIS](https://img.shields.io/badge/OEIS-A400174-red)](https://oeis.org/A400174)

**OEIS identifier:** A400174

**Direct sequence link:**

https://oeis.org/A400174

### OEIS Resources

| Resource | Link |
|---|---|
| Main sequence entry | [A400174](https://oeis.org/A400174) |
| Internal entry format | [Internal format](https://oeis.org/A400174/internal) |
| OEIS search | [Search A400174](https://oeis.org/search?q=id%3AA400174) |
| OEIS homepage | [The On-Line Encyclopedia of Integer Sequences](https://oeis.org/) |

The OEIS entry provides a sequence-level reference associated with the arithmetic domain.

The Zenodo publication provides the complete mathematical definition, algebraic analysis, finite computational results, and reproducibility methodology.

For the precise sequence definition, indexing convention, offset, and published terms, consult the official OEIS entry.

The OEIS registration does not establish global convergence of the underlying arithmetic dynamical system.

## 54. Python Reference Implementation

The following standalone Python implementation provides a transparent arbitrary-precision reference version of the reduced map.

It includes:

- Initial odd-part reduction.
- Exact residue-dependent signs.
- Complete valuation extraction.
- Reduced iteration.
- Attractor classification.
- Additional cycle detection.
- Stopping-time statistics.
- Reduced and raw affine peaks.
- Maximum encountered valuation.
- Normalized peak ratios.
- Selected production-record checks.
- Small exhaustive reference scans.

```python
from fractions import Fraction

CYCLE_3 = (7, 9, 11)
ATTRACTORS = {1, 7, 9, 11}


def admissible(x):
    return (
        isinstance(x, int)
        and x >= 1
        and x % 2 == 1
    )


def reduce2(n):
    if not isinstance(n, int) or n < 1:
        raise ValueError("positive integer required")

    a = 0

    while n % 2 == 0:
        n //= 2
        a += 1

    return n, a


def valuation2(n):
    return reduce2(n)[1]


def correction(x):
    if not admissible(x):
        raise ValueError("positive odd integer required")

    return -1 if x % 4 == 1 else 1


def numerator(x):
    return 5 * x + correction(x)


def step(x):
    return reduce2(numerator(x))


def T(x):
    return step(x)[0]


def classify_attractor(x):
    if x == 1:
        return "fixed_point_1"

    if x in CYCLE_3:
        return "cycle_3"

    return None


def orbit_statistics(start, cap=10**6):
    if not admissible(start):
        raise ValueError("inadmissible starting state")

    x = start

    orbit = [x]
    seen = {x}
    valuations = []

    peak = x
    peak_step = 0

    raw_peak = 0
    max_valuation = 0
    valuation_state = None
    total_valuation = 0

    for j in range(cap + 1):

        attractor = classify_attractor(x)

        if attractor is not None:

            return {
                "start": start,
                "attractor": attractor,
                "entry_state": x,
                "steps": j,
                "peak": peak,
                "peak_step": peak_step,
                "raw_peak": raw_peak,
                "peak_ratio": Fraction(peak, start),
                "max_valuation": max_valuation,
                "valuation_state": valuation_state,
                "total_valuation": total_valuation,
                "valuation_word": valuations,
                "orbit": orbit
            }

        if j == cap:
            break

        raw = numerator(x)

        raw_peak = max(raw_peak, raw)

        next_x, a = reduce2(raw)

        assert a >= 2
        assert admissible(next_x)

        valuations.append(a)
        total_valuation += a

        if a > max_valuation:
            max_valuation = a
            valuation_state = x

        x = next_x
        orbit.append(x)

        if x > peak:
            peak = x
            peak_step = j + 1

        if x in seen:
            raise RuntimeError(
                "additional cycle detected"
            )

        seen.add(x)

    raise RuntimeError("step limit reached")


def verify_attractors():
    assert T(1) == 1

    assert len(set(CYCLE_3)) == 3

    for i, x in enumerate(CYCLE_3):

        expected = CYCLE_3[
            (i + 1) % len(CYCLE_3)
        ]

        assert T(x) == expected

    valuations = [
        valuation2(numerator(x))
        for x in CYCLE_3
    ]

    assert valuations == [2, 2, 3]
    assert sum(valuations) == 7


def verify_cycle_identity(cycle):
    L = len(cycle)

    A = 0
    signed_sum = 0

    for j, x in enumerate(cycle):

        e = correction(x)
        a = valuation2(numerator(x))

        signed_sum += (
            5 ** (L - 1 - j)
            * e
            * 2 ** A
        )

        A += a

    left_side = (
        (2 ** A - 5 ** L)
        * cycle[0]
    )

    assert left_side == signed_sum

    return left_side


def verify_examples():
    examples = {
        5: [5, 3, 1],
        17: [17, 21, 13, 1],
        15: [15, 19, 3, 1],
        23: [23, 29, 9]
    }

    for start, expected in examples.items():

        result = orbit_statistics(start)

        assert result["orbit"] == expected


def predecessors(y, max_a=20):
    if not admissible(y):
        raise ValueError("odd target required")

    result = []

    for a in range(2, max_a + 1):

        for e in (-1, 1):

            m = (2 ** a) * y - e

            if m <= 0 or m % 5 != 0:
                continue

            x = m // 5

            if not admissible(x):
                continue

            if correction(x) != e:
                continue

            next_x, actual_a = step(x)

            if next_x == y and actual_a == a:
                result.append((x, a, e))

    return sorted(result)


def verify_record_trajectories():

    stopping = orbit_statistics(
        8793787045
    )

    assert stopping["steps"] == 174

    peak = orbit_statistics(
        9250534785
    )

    assert peak["peak"] == 11134926214451

    assert peak["raw_peak"] == 55674631072256

    valuation = orbit_statistics(
        2814749767
    )

    assert valuation["max_valuation"] == 34

    assert (
        valuation["valuation_state"]
        == 3435973837
    )

    assert numerator(3435973837) == 2**34

    assert T(3435973837) == 1

    ratio = orbit_statistics(
        2750717625
    )

    assert ratio["peak"] == 10104540713499

    assert ratio["peak_ratio"] == Fraction(
        10104540713499,
        2750717625
    )

    return stopping, peak, valuation, ratio


def finite_scan(limit):

    counts = {
        "fixed_point_1": 0,
        "cycle_3": 0
    }

    tested = 0
    total_steps = 0

    max_steps = -1
    max_peak = -1
    max_raw_peak = -1
    max_valuation = -1

    max_ratio = Fraction(0, 1)

    histogram = {}

    for x in range(1, limit, 2):

        result = orbit_statistics(x)

        tested += 1

        counts[result["attractor"]] += 1

        steps = result["steps"]

        total_steps += steps

        histogram[steps] = (
            histogram.get(steps, 0) + 1
        )

        max_steps = max(max_steps, steps)

        max_peak = max(
            max_peak,
            result["peak"]
        )

        max_raw_peak = max(
            max_raw_peak,
            result["raw_peak"]
        )

        max_valuation = max(
            max_valuation,
            result["max_valuation"]
        )

        max_ratio = max(
            max_ratio,
            result["peak_ratio"]
        )

    assert tested == limit // 2

    assert sum(counts.values()) == tested

    return {
        "limit": limit,
        "tested": tested,
        "basin_counts": counts,
        "mean_steps": (
            total_steps / tested
            if tested else 0
        ),
        "max_steps": max_steps,
        "max_peak": max_peak,
        "max_raw_peak": max_raw_peak,
        "max_valuation": max_valuation,
        "max_ratio": float(max_ratio),
        "histogram": histogram
    }


if __name__ == "__main__":

    verify_attractors()

    print("Fixed point and three-cycle verified")

    verify_examples()

    print("Example trajectories verified")

    assert verify_cycle_identity((1,)) == -1

    assert verify_cycle_identity(CYCLE_3) == 21

    print("Exact cycle identities verified")

    stopping, peak, valuation, ratio = (
        verify_record_trajectories()
    )

    print("Selected record trajectories verified")

    print(
        "Maximum stopping time:",
        stopping["steps"]
    )

    print(
        "Maximum reduced peak:",
        peak["peak"]
    )

    print(
        "Maximum raw affine peak:",
        peak["raw_peak"]
    )

    print(
        "Maximum complete valuation:",
        valuation["max_valuation"]
    )

    print(
        "Maximum peak/start ratio:",
        float(ratio["peak_ratio"])
    )

    result = finite_scan(10000)

    print("Small reference scan:")
    print(result)
```

### Expected Selected Record Output

```text
Fixed point and three-cycle verified
Example trajectories verified
Exact cycle identities verified
Selected record trajectories verified
Maximum stopping time: 174
Maximum reduced peak: 11134926214451
Maximum raw affine peak: 55674631072256
Maximum complete valuation: 34
Maximum peak/start ratio: 3673.419845666274
```

The Python implementation uses arbitrary-precision integer arithmetic.

It is intended for mathematical inspection, selected trajectory verification, and small exhaustive scans.

It is not the original optimized production scanner.

The expected output is not presented as a newly executed verification log.

Reproducing individual record trajectories does not independently establish their extremality over the complete five-billion-start interval.

## 55. Production C Compilation

The principal production source is

`collatz5_scan_1e10.c`

The original compilation command reported in the manuscript is:

```bash
clang -O3 -march=native collatz5_scan_1e10.c -o collatz5_scan_1e10
```

The independent deep scanner is

`collatz5_deep_scan.c`

It can be compiled analogously:

```bash
clang -O3 -march=native collatz5_deep_scan.c -o collatz5_deep_scan
```

A compatible compiler supporting unsigned 128-bit integers is required.

The exact production run commands are documented in the original archival README.

Platform-dependent executable binaries are intentionally omitted from the curated archive.

Reproduction should proceed from the included source code.

## 56. Reproducibility Archive

The publication describes an accompanying curated Zenodo archive containing:

| Archival component | Purpose |
|---|---|
| `collatz5_scan_1e10.c` | Principal exhaustive scanner |
| `collatz5_deep_scan.c` | Independent statistics-rich scanner |
| Saved 10⁸ output | Intermediate exhaustive results |
| Saved 10⁹ output | Intermediate exhaustive results |
| Saved 10¹⁰ output | Full production results |
| Deep-scan 10⁶ output | Earlier detailed verification |
| Deep-scan 10¹⁰ output | Full detailed verification |
| `scan_summary.csv` | Cumulative computational summary |
| `deep_scan_summary_1e10.json` | Detailed full-range statistics |
| LaTeX source | Mathematical manuscript source |
| Compiled PDF | Published research manuscript |
| Original README | Build and execution instructions |
| SHA-256 checksums | Archive integrity verification |

The complete original archive should be obtained from the Zenodo publication record.

Companion files are not assumed to be present in this GitHub directory unless separately uploaded.

### Research Resources

| Resource | Link |
|---|---|
| Original publication | [Zenodo 22709065](https://zenodo.org/records/22709065) |
| Persistent DOI | [10.5281/zenodo.22709065](https://doi.org/10.5281/zenodo.22709065) |
| OEIS registration | [A400174](https://oeis.org/A400174) |
| Author GitHub profile | [FarhadBanazadeh](https://github.com/FarhadBanazadeh) |
| Research repository | [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations) |

## 57. Mathematical Status and Logical Classification

| Mathematical statement | Status |
|---|---|
| Definition of the reduced map | Exact |
| Residue-dependent sign rule | Exact |
| Arithmetic closure on odd integers | Proved |
| Minimum complete valuation of two | Proved |
| Fixed point 1 | Proved |
| Uniqueness of the positive fixed point | Elementary consequence |
| Observed three-cycle | Proved |
| Minimal period of the known cycle | Proved |
| General finite-iteration identity | Proved |
| Diophantine cycle identity | Proved |
| Exact logarithmic orbit identity | Proved |
| Exact periodic-orbit balance | Proved |
| Inverse-branch formulas | Exact |
| Modular inverse-branch restrictions | Exact |
| Natural valuation-density distribution | Proved at residue-class level |
| Expected complete valuation | 3 in the residue model |
| Arithmetic mean multiplier | 5/6 in the idealized model |
| Geometric mean multiplier | 5/8 in the idealized model |
| Negative logarithmic drift | Heuristic orbit interpretation |
| Critical average valuation | log₂ 5 |
| Weighted inverse-branch interpretation | Formal residue model |
| Exhaustive verification below 10¹⁰ | Reported completed computation |
| Number of verified odd starts | 5,000,000,000 |
| Unresolved trajectories | 0 in the reported computation |
| Additional observed attractors | 0 in the reported computation |
| Maximum finite-range stopping time | 174 |
| Maximum reduced odd peak | 11,134,926,214,451 |
| Maximum raw affine peak | 55,674,631,072,256 |
| Maximum complete valuation | 34 |
| Maximum normalized peak ratio | Approximately 3673.419845666274 |
| Independent computational agreement | Reported |
| Exact limiting basin densities | Open |
| Global absence of additional longer cycles | Open |
| Global absence of exceptional nonconvergent orbits | Open |
| Universal two-attractor convergence | Conjectural |

The exact arithmetic results must be distinguished from finite computational observations and probabilistic interpretations.

Neither negative expected logarithmic drift nor exhaustive finite verification establishes unrestricted global convergence.

## 58. Conclusion

The residue-dependent reduced arithmetic map

```math
T(x)=\frac{5x+\varepsilon(x)}{2^{\nu_2(5x+\varepsilon(x))}}
```

defines a deterministic odd-to-odd Collatz-type dynamical system.

The affine correction is selected according to the current residue modulo four.

Every reduced iteration removes at least two factors of two.

The system has the directly verified fixed point

```math
1\to1
```

and the directly verified three-cycle

```math
7\to9\to11\to7.
```

The exhaustive computational investigation tested every positive odd starting value below 10¹⁰.

The total number of tested starts was

```math
5{,}000{,}000{,}000.
```

Every tested trajectory entered one of the two observed attractors.

The full-range basin proportions were approximately:

- 71.988495060% for the fixed point.
- 28.011504940% for the three-cycle.

The maximum stopping time was 174.

The largest reduced odd peak was 11,134,926,214,451.

The largest raw affine peak was 55,674,631,072,256.

The maximum encountered complete valuation was 34.

The maximum observed normalized peak ratio exceeded 3,673.

The two-adic residue model gives the expected complete valuation

```math
\mathbb{E}[a]=3.
```

The corresponding negative logarithmic increment is

```math
\log\frac58\approx-0.4700036292.
```

The exact cycle identity and logarithmic balance impose arithmetic restrictions on hypothetical additional cycles.

The inverse-branch structure provides a natural framework for investigating the unequal observed basin proportions.

The global convergence problem remains open.

A complete proof would require deterministic arithmetic control beyond the finite computation and probabilistic residue model developed in the present research.

## 59. Citation

Banazadeh, Farhad (2026). *Ternary (5k ± 1)/4 Collatz-Type Map with Two Observed Attractors: Exhaustive Computational Verification up to 10¹⁰ — Algebraic Structure*. Zenodo.

**DOI:** [10.5281/zenodo.22709065](https://doi.org/10.5281/zenodo.22709065)

**Related OEIS entry:** [A400174](https://oeis.org/A400174)

### BibTeX

```bibtex
@misc{Banazadeh2026Ternary5k,
  author = {Banazadeh, Farhad},
  title = {Ternary {$(5k\pm1)/4$} Collatz-Type Map
           with Two Observed Attractors:
           Exhaustive Computational Verification
           up to {$10^{10}$} and Algebraic Structure},
  year = {2026},
  month = sep,
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22709065},
  url = {https://zenodo.org/records/22709065}
}
```

## 60. References

1. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *The American Mathematical Monthly*, 92(1), 3–23. [DOI: 10.1080/00029890.1985.11971528](https://doi.org/10.1080/00029890.1985.11971528).

2. Matthews, K., and Watts, A. (1985). A Markov approach to the generalized Syracuse algorithm. *Acta Arithmetica*, 45(1), 29–42. [DOI: 10.4064/aa-45-1-29-42](https://doi.org/10.4064/aa-45-1-29-42).

3. Carnielli, W. (2015). Some natural generalizations of the Collatz problem. *Applied Mathematics E-Notes*, 15, 207–215.

4. Banazadeh, F. (2026). Ternary (5k ± 1)/4 Collatz-Type Map with Two Observed Attractors: Exhaustive Computational Verification up to 10¹⁰ — Algebraic Structure. Zenodo. [DOI: 10.5281/zenodo.22709065](https://doi.org/10.5281/zenodo.22709065).

5. The On-Line Encyclopedia of Integer Sequences. [OEIS A400174](https://oeis.org/A400174).

## 61. Researcher Profiles

**Author:** Farhad Banazadeh

- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)
- **DataCite Commons:** [Researcher Profile](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- **OEIS:** [A400174](https://oeis.org/A400174)
- **Original publication:** [Zenodo 22709065](https://zenodo.org/records/22709065)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)

## 62. Keywords

Collatz-type maps, generalized Collatz problem, Syracuse algorithm, ternary arithmetic domain, (5k ± 1)/4, residue-dependent affine maps, signed corrections, positive odd integers, complete two-adic reduction, two-adic valuation, modular arithmetic, arithmetic closure, fixed points, two observed attractors, three-cycle, periodic orbits, Diophantine cycle identity, logarithmic cycle balance, exact finite-iteration identity, inverse branches, predecessor forests, functional graphs, weighted residue trees, attractor basins, basin proportions, stopping times, stopping-time histogram, reduced odd peaks, raw affine peaks, normalized peak ratios, extreme valuations, critical valuation threshold, negative logarithmic drift, geometric mean multiplier, arithmetic mean multiplier, transient excursions, exhaustive finite verification, five billion odd starting states, 10¹⁰ verification, unsigned 128-bit arithmetic, independent computational cross-checking, computational number theory, discrete dynamical systems, global convergence conjecture, OEIS A400174, reproducible research.

---

Original mathematical research and computational methodology by Farhad Banazadeh.

**OEIS A400174 • Two observed attractors • Fixed point 1 • Three-cycle 7 → 9 → 11 → 7 • Complete two-adic reduction • 5,000,000,000 verified odd starting states • Exhaustive verification below 10¹⁰ • Computational reproducibility**
