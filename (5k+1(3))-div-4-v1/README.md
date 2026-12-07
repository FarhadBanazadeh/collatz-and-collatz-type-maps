
# The Reduced (5k + 1(3))/4 Collatz-Type Domain with Four Observed Attractors — V1

[![Research](https://img.shields.io/badge/Research-Number%20Theory-purple)](https://doi.org/10.5281/zenodo.22726453)
[![Dynamics](https://img.shields.io/badge/Dynamics-Collatz--Type-blue)](https://doi.org/10.5281/zenodo.22726453)
[![Reduction](https://img.shields.io/badge/Reduction-Complete%202--Adic-blue)](https://doi.org/10.5281/zenodo.22726453)
[![Attractors](https://img.shields.io/badge/Observed%20Attractors-4-orange)](https://doi.org/10.5281/zenodo.22726453)
[![Fixed Point](https://img.shields.io/badge/Fixed%20Points-1-brightgreen)](https://doi.org/10.5281/zenodo.22726453)
[![Cycles](https://img.shields.io/badge/Observed%203--Cycles-3-orange)](https://doi.org/10.5281/zenodo.22726453)
[![Verification](https://img.shields.io/badge/Exhaustive%20Verification-10%5E10-brightgreen)](https://doi.org/10.5281/zenodo.22726453)
[![Verified Starts](https://img.shields.io/badge/Verified%20Starts-5%20Billion-brightgreen)](https://doi.org/10.5281/zenodo.22726453)
[![Unresolved](https://img.shields.io/badge/Unresolved%20Starts-0-brightgreen)](https://doi.org/10.5281/zenodo.22726453)
[![Arithmetic](https://img.shields.io/badge/Production%20Arithmetic-128--bit-blue)](https://doi.org/10.5281/zenodo.22726453)
[![Global Convergence](https://img.shields.io/badge/Global%20Convergence-Open-yellow)](https://doi.org/10.5281/zenodo.22726453)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22726453.svg)](https://doi.org/10.5281/zenodo.22726453)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39?logo=orcid)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-181717?logo=github)](https://github.com/FarhadBanazadeh)

## Publication

**The Reduced 5k + 1(3)/4 Collatz-Type Domain with Four Observed Attractors**

**Algebraic Structure, Basin Statistics, Probabilistic Contraction, and Exhaustive Verification up to 10¹⁰**

- **Author:** [Farhad Banazadeh](https://orcid.org/0009-0004-7023-0298)
- **Affiliation:** Independent Researcher
- **Manuscript date:** September 10, 2026
- **Version:** V1
- **Research fields:** Number Theory, Arithmetic Dynamics, Computational Mathematics, and Discrete Dynamical Systems
- **Zenodo record:** [22726453](https://zenodo.org/records/22726453)
- **DOI:** [10.5281/zenodo.22726453](https://doi.org/10.5281/zenodo.22726453)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)

---

## 1. Research Overview

This research investigates a residue-dependent additive Collatz-type transformation on the positive odd integers, designated as the reduced (5k + 1(3))/4 domain.

Unlike the classical 3x + 1 transformation, the present system uses a multiplier of five and two strictly positive affine corrections.

The correction is selected deterministically from the set consisting of one and three according to the residue of the current state modulo four.

Every affine numerator is divisible by at least four. All remaining powers of two are then removed, producing a closed odd-to-odd arithmetic dynamical system.

The principal distinguishing feature of this domain is its four explicitly verified periodic attractors:

- One fixed point.
- Three distinct periodic orbits of minimal period three.

The original production computation exhaustively examined five billion positive odd starting values below 10¹⁰.

Every tested trajectory entered one of the four displayed attractors.

The principal contributions of the research include:

- Exact formulation of the residue-dependent affine branches.
- Proof of arithmetic closure.
- Explicit verification of four periodic attractors.
- Exact Diophantine identities for arbitrary periodic orbits.
- Strict necessary inequalities for positive cycles.
- Complete two-adic valuation distribution.
- Negative logarithmic drift in the natural residue model.
- Exact inverse-branch formulas.
- Modular classification of inverse exponents.
- Arithmetic inverse-forest structure.
- Weighted inverse-branch interpretation of unequal basin frequencies.
- Exhaustive deterministic verification of five billion starts.
- Analysis of stopping-time and transient-growth records.
- Formulation of the global Four-Attractor Conjecture.

The finite computational verification, exact algebraic results, probabilistic interpretations, and unresolved global conjectures are kept logically distinct throughout this research.

## 2. Definition of the Arithmetic Domain

Let the reduced arithmetic domain be the set of positive odd integers:

$$
D=\{1,3,5,7,9,11,\ldots\}.
$$

Every admissible state belongs to exactly one of two residue classes:

$$
x\equiv1\pmod4
$$

or

$$
x\equiv3\pmod4.
$$

The natural density of D among all positive integers is

$$
d(D)=\frac12.
$$

The reduced map is defined directly on D.

Even integers are not independent states of the reduced dynamical system.

## 3. Residue-Dependent Additive Correction

Define the correction function c by the following deterministic rule:

| Residue of x modulo 4 | Correction c(x) | Affine numerator |
|---:|---:|---|
| 1 | 3 | 5x + 3 |
| 3 | 1 | 5x + 1 |

Equivalently,

$$
c(x)=4-(x\bmod4).
$$

For every admissible state,

$$
c(x)\in\{1,3\}.
$$

Both corrections are strictly positive.

The correction is uniquely determined by the current state.

There is no arbitrary sign selection or random branch choice.

This positivity is particularly important in the algebraic analysis of periodic orbits.

## 4. Affine Numerator

Define the affine numerator by

$$
\boxed{N(x)=5x+c(x)}
$$

The two initial compression branches are

$$
\frac{5x+3}{4}
$$

for states congruent to one modulo four, and

$$
\frac{5x+1}{4}
$$

for states congruent to three modulo four.

These expressions describe the mandatory first division by four.

The complete reduced map additionally removes every remaining factor of two.

## 5. Complete Two-Adic Valuation

For a positive integer n, define its two-adic valuation by

$$
\nu_2(n)=\max\{a\geq0:2^a\mid n\}.
$$

Equivalently, if

$$
n=2^a m
$$

with m odd, then

$$
\nu_2(n)=a.
$$

For the present arithmetic map, define

$$
a(x)=\nu_2(5x+c(x)).
$$

The valuation counts all factors of two in the affine numerator, including the two factors removed by the mandatory division by four.

The additional valuation after that first division is

$$
b(x)=a(x)-2.
$$

## 6. Definition of the Complete Reduced Map

The reduced transformation is

$$
\boxed{T(x)=\frac{5x+c(x)}{2^{\nu_2(5x+c(x))}}}
$$

Equivalently,

$$
T(x)=\frac{N(x)}{2^{a(x)}}.
$$

Every application of T is counted as one reduced or accelerated iteration.

Individual divisions by two are not counted as separate reduced-map steps.

This convention is essential when comparing stopping-time records with other Collatz-type implementations.

## 7. Proof of Arithmetic Closure

**Proposition.**

For every positive odd integer x,

$$
\nu_2(N(x))\geq2.
$$

Consequently,

$$
T(D)\subseteq D.
$$

**Proof.**

If x belongs to the residue class one modulo four, write

$$
x=4m+1.
$$

Then

$$
5x+3=5(4m+1)+3.
$$

Therefore,

$$
5x+3=20m+8=4(5m+2).
$$

If x belongs to the residue class three modulo four, write

$$
x=4m+3.
$$

Then

$$
5x+1=5(4m+3)+1.
$$

Consequently,

$$
5x+1=20m+16=4(5m+4).
$$

Thus every affine numerator is divisible by four.

$$
4\mid N(x).
$$

The numerator is strictly positive.

Removing every factor of two leaves a positive odd integer.

Hence the reduced map is closed on D.

## 8. Elementary Numerical Examples

| State x | Correction | Numerator | Complete valuation | Next state |
|---:|---:|---:|---:|---:|
| 1 | 3 | 8 | 3 | 1 |
| 3 | 1 | 16 | 4 | 1 |
| 5 | 3 | 28 | 2 | 7 |
| 7 | 1 | 36 | 2 | 9 |
| 9 | 3 | 48 | 4 | 3 |
| 11 | 1 | 56 | 3 | 7 |
| 13 | 3 | 68 | 2 | 17 |
| 15 | 1 | 76 | 2 | 19 |
| 17 | 3 | 88 | 3 | 11 |
| 19 | 1 | 96 | 5 | 3 |
| 21 | 3 | 108 | 2 | 27 |
| 23 | 1 | 116 | 2 | 29 |
| 25 | 3 | 128 | 7 | 1 |
| 27 | 1 | 136 | 3 | 17 |
| 29 | 3 | 148 | 2 | 37 |
| 31 | 1 | 156 | 2 | 39 |

These examples demonstrate that the map contains both expanding and contracting transitions.

The complete two-adic valuation is the principal determinant of the multiplicative behavior of a reduced step.

## 9. Exact Counting of Admissible Starting Values

For a positive integer cutoff X, the number of positive odd integers strictly below X is

$$
A(X)=\left\lfloor\frac X2\right\rfloor.
$$

For the full production cutoff,

$$
X=10^{10}.
$$

Therefore,

$$
A(10^{10})=\frac{10^{10}}2.
$$

Hence

$$
\boxed{A(10^{10})=5{,}000{,}000{,}000}
$$

The corresponding finite domain contains exactly five billion admissible starting values.

| Exclusive cutoff | Positive odd starts |
|---:|---:|
| 10 | 5 |
| 100 | 50 |
| 1,000 | 500 |
| 10,000 | 5,000 |
| 100,000 | 50,000 |
| 1,000,000 | 500,000 |
| 10,000,000 | 5,000,000 |
| 100,000,000 | 50,000,000 |
| 1,000,000,000 | 500,000,000 |
| 10,000,000,000 | 5,000,000,000 |

The production computation exhaustively enumerates the admissible odd starts rather than sampling them.

## 10. The Fixed-Point Attractor

The first periodic attractor is the fixed point

$$
\boxed{1\to1}
$$

Direct calculation gives

$$
N(1)=5+3=8.
$$

Since

$$
8=2^3,
$$

the reduced map satisfies

$$
T(1)=\frac8{2^3}=1.
$$

The complete valuation of this fixed-point transition is three.

Its minimal period is one.

## 11. Uniqueness of the Positive Fixed Point

The following elementary consequence strengthens the fixed-point classification.

Suppose x is a positive odd fixed point.

Then

$$
T(x)=x.
$$

For some complete valuation a of at least two,

$$
2^a x=5x+c(x).
$$

Rearranging gives

$$
(2^a-5)x=c(x).
$$

Because x and c(x) are positive,

$$
2^a>5.
$$

Consequently,

$$
a\geq3.
$$

If a equals three, then

$$
3x=c(x).
$$

Since c(x) is either one or three, the only positive integer solution is

$$
x=1.
$$

For a of at least four,

$$
2^a-5\geq11.
$$

This is incompatible with a positive integer x and a correction no greater than three.

Therefore,

$$
\boxed{x=1}
$$

is the unique positive fixed point.

This result does not exclude periodic orbits of greater length.

## 12. The First Observed Three-Cycle

The first observed nontrivial periodic attractor is

$$
\boxed{31\to39\to49\to31}
$$

The transitions are verified exactly:

$$
5(31)+1=156=2^2\cdot39.
$$

$$
5(39)+1=196=2^2\cdot49.
$$

$$
5(49)+3=248=2^3\cdot31.
$$

| State | Correction | Numerator | Valuation | Next state |
|---:|---:|---:|---:|---:|
| 31 | 1 | 156 | 2 | 39 |
| 39 | 1 | 196 | 2 | 49 |
| 49 | 3 | 248 | 3 | 31 |

The complete valuation word is

$$
(2,2,3).
$$

The correction word is

$$
(1,1,3).
$$

The total valuation over one period is

$$
A=7.
$$

The minimal period is three.

## 13. The Second Observed Three-Cycle

The second observed nontrivial periodic attractor is

$$
\boxed{37\to47\to59\to37}
$$

The transitions are

$$
5(37)+3=188=2^2\cdot47.
$$

$$
5(47)+1=236=2^2\cdot59.
$$

$$
5(59)+1=296=2^3\cdot37.
$$

| State | Correction | Numerator | Valuation | Next state |
|---:|---:|---:|---:|---:|
| 37 | 3 | 188 | 2 | 47 |
| 47 | 1 | 236 | 2 | 59 |
| 59 | 1 | 296 | 3 | 37 |

The complete valuation word is

$$
(2,2,3).
$$

The correction word is

$$
(3,1,1).
$$

The total valuation is seven.

The minimal period is three.

## 14. The Third Observed Three-Cycle

The third observed nontrivial periodic attractor is

$$
\boxed{61\to77\to97\to61}
$$

The transitions are

$$
5(61)+3=308=2^2\cdot77.
$$

$$
5(77)+3=388=2^2\cdot97.
$$

$$
5(97)+3=488=2^3\cdot61.
$$

| State | Correction | Numerator | Valuation | Next state |
|---:|---:|---:|---:|---:|
| 61 | 3 | 308 | 2 | 77 |
| 77 | 3 | 388 | 2 | 97 |
| 97 | 3 | 488 | 3 | 61 |

The complete valuation word is

$$
(2,2,3).
$$

The correction word is

$$
(3,3,3).
$$

The total valuation is seven.

The minimal period is three.

## 15. Classification of the Four Observed Attractors

Define the four observed periodic attractors by

$$
C_1=\{1\}.
$$

$$
C_{31}=\{31,39,49\}.
$$

$$
C_{37}=\{37,47,59\}.
$$

$$
C_{61}=\{61,77,97\}.
$$

The complete displayed attractor set is

$$
\mathcal{A}=C_1\cup C_{31}\cup C_{37}\cup C_{61}.
$$

It contains ten distinct periodic states.

| Attractor label | Periodic states | Minimal period | Total valuation | Mean valuation |
|---:|---|---:|---:|---:|
| 1 | 1 | 1 | 3 | 3 |
| 31 | 31, 39, 49 | 3 | 7 | 7/3 |
| 37 | 37, 47, 59 | 3 | 7 | 7/3 |
| 61 | 61, 77, 97 | 3 | 7 | 7/3 |

All three observed nontrivial cycles share the same complete valuation word.

Their correction words differ.

This demonstrates that a valuation word alone does not uniquely determine a periodic orbit in the present residue-dependent system.

## 16. Numerical Trajectory Examples

### Example A — Capture by the fixed point

Consider the starting value five.

Its reduced trajectory is

$$
5\to7\to9\to3\to1.
$$

The complete valuation sequence is

$$
(2,2,4,4).
$$

The capture time is four.

The reduced odd peak is nine.

### Example B — Capture by the 37-cycle

Consider the starting value 23.

Its trajectory is

$$
23\to29\to37.
$$

The orbit then follows the periodic cycle

$$
37\to47\to59\to37.
$$

The capture time is two.

The complete transient valuation sequence is

$$
(2,2).
$$

### Example C — Capture by the 31-cycle

Consider the starting value 99.

Since

$$
5(99)+1=496=2^4\cdot31,
$$

we obtain

$$
99\to31.
$$

The capture time is one.

### Example D — Capture by the 61-cycle

Consider the starting value 195.

Since

$$
5(195)+1=976=2^4\cdot61,
$$

we obtain

$$
195\to61.
$$

The capture time is one.

These examples illustrate deterministic entry into all four displayed periodic components.

## 17. General Affine Orbit Recurrence

Let a reduced trajectory be

$$
x_0,x_1,\ldots,x_m.
$$

Define

$$
c_i=c(x_i)
$$

and

$$
a_i=\nu_2(5x_i+c_i).
$$

The exact recurrence is

$$
\boxed{2^{a_i}x_{i+1}=5x_i+c_i}
$$

Every complete valuation satisfies

$$
a_i\geq2.
$$

Every correction satisfies

$$
c_i\in\{1,3\}.
$$

Define the accumulated valuation by

$$
A_m=\sum_{i=0}^{m-1}a_i.
$$

Define the partial valuation sums by

$$
S_j=\sum_{i=0}^{j-1}a_i,\qquad S_0=0.
$$

Successive substitution gives the exact finite-orbit identity

$$
2^{A_m}x_m=5^m x_0+\sum_{j=0}^{m-1}5^{m-1-j}c_j2^{S_j}.
$$

This identity applies to every finite reduced trajectory.

## 18. Exact Diophantine Cycle Identity

**Proposition — Periodic-orbit identity.**

Suppose a positive periodic orbit has length L.

Then

$$
x_L=x_0.
$$

Let

$$
A=\sum_{i=0}^{L-1}a_i.
$$

Applying the finite-orbit identity over one period gives

$$
2^A x_0=5^L x_0+\sum_{j=0}^{L-1}5^{L-1-j}c_j2^{S_j}.
$$

Rearranging yields

$$
\boxed{(2^A-5^L)x_0=\sum_{j=0}^{L-1}5^{L-1-j}c_j2^{S_j}}
$$

Equivalently,

$$
x_0=\frac{\sum_{j=0}^{L-1}5^{L-1-j}c_j2^{S_j}}{2^A-5^L}.
$$

Every positive periodic orbit must satisfy this exact Diophantine identity.

The expression provides necessary arithmetic conditions on the valuation word, correction word, period, and initial state.

Integrality, positivity, branch consistency, and exact valuation consistency must also be satisfied.

## 19. Strict Necessary Periodic-Orbit Inequality

Every term on the right-hand side of the cycle identity is strictly positive.

Since the initial state is also positive,

$$
2^A-5^L>0.
$$

Consequently,

$$
\boxed{2^A>5^L}
$$

Taking logarithms gives

$$
A\log2>L\log5.
$$

Therefore,

$$
\boxed{\frac AL>\log_2 5}
$$

Numerically,

$$
\log_2 5\approx2.3219280949.
$$

This strict inequality is necessary for every positive periodic orbit in the domain.

The positivity of both affine corrections determines the direction of the inequality.

The condition is not sufficient for the existence of a periodic orbit.

## 20. Verification of the Fixed-Point Cycle Identity

For the fixed point one,

$$
L=1,\qquad A=3,\qquad c_0=3.
$$

The exact cycle equation becomes

$$
(2^3-5)\cdot1=3.
$$

Thus

$$
(8-5)\cdot1=3.
$$

The fixed point satisfies the general Diophantine identity exactly.

Its mean complete valuation is

$$
\frac AL=3.
$$

## 21. Verification of the 31-Cycle Identity

For the cycle beginning at 31,

$$
L=3,\qquad A=7.
$$

The valuation word is

$$
(2,2,3).
$$

The correction word is

$$
(1,1,3).
$$

The partial valuation sums are

$$
S_0=0,\qquad S_1=2,\qquad S_2=4.
$$

The cycle denominator is

$$
2^7-5^3=128-125=3.
$$

The correction sum is

$$
5^2\cdot1+5\cdot1\cdot2^2+3\cdot2^4.
$$

Therefore,

$$
25+20+48=93.
$$

Consequently,

$$
3x_0=93.
$$

Hence

$$
\boxed{x_0=31}
$$

## 22. Verification of the 37-Cycle Identity

For the cycle beginning at 37, the correction word is

$$
(3,1,1).
$$

The valuation word remains

$$
(2,2,3).
$$

The cycle equation gives

$$
(128-125)x_0=75+20+16.
$$

Thus

$$
3x_0=111.
$$

Consequently,

$$
\boxed{x_0=37}
$$

## 23. Verification of the 61-Cycle Identity

For the cycle beginning at 61, the correction word is

$$
(3,3,3).
$$

The valuation word remains

$$
(2,2,3).
$$

The cycle equation gives

$$
(128-125)x_0=75+60+48.
$$

Therefore,

$$
3x_0=183.
$$

Hence

$$
\boxed{x_0=61}
$$

All four displayed periodic attractors satisfy the general cycle identity exactly.

## 24. Arithmetic Restrictions on Hypothetical Additional Cycles

Every positive periodic orbit must simultaneously satisfy:

- The exact Diophantine cycle identity.
- The strict inequality between the accumulated powers of two and five.
- Positivity of every state.
- Oddness of every reduced state.
- Integrality of the reconstructed initial state.
- Correct residue-dependent correction selection.
- Exact complete two-adic valuations.
- Closure after one full period.

The accumulated valuation satisfies

$$
A>L\log_2 5.
$$

Writing

$$
a_i=2+b_i
$$

gives

$$
A=2L+\sum_{i=0}^{L-1}b_i.
$$

Consequently,

$$
\frac1L\sum_{i=0}^{L-1}b_i>\log_2 5-2.
$$

Numerically,

$$
\log_2 5-2\approx0.3219280949.
$$

Thus every positive periodic orbit must have an average additional valuation exceeding this threshold.

These restrictions constrain possible periodic orbits but do not globally exclude additional cycles.

## 25. Natural Two-Adic Valuation Distribution

The residue-dependent branch rule guarantees that every complete valuation is at least two.

On each of the two odd residue classes modulo four, every additional factor of two imposes one further binary congruence condition.

In the natural uniform two-adic residue model,

$$
\boxed{P(a=k)=2^{-(k-1)},\qquad k\geq2}
$$

The corresponding tail distribution is

$$
P(a\geq k)=2^{-(k-2)}.
$$

The first valuation probabilities are:

| Complete valuation | Probability | Percentage |
|---:|---:|---:|
| 2 | 1/2 | 50% |
| 3 | 1/4 | 25% |
| 4 | 1/8 | 12.5% |
| 5 | 1/16 | 6.25% |
| 6 | 1/32 | 3.125% |
| 7 | 1/64 | 1.5625% |
| 8 | 1/128 | 0.78125% |
| 9 | 1/256 | 0.390625% |
| 10 | 1/512 | 0.1953125% |

The distribution is normalized:

$$
\sum_{k=2}^{\infty}2^{-(k-1)}=1.
$$

This exact residue distribution does not establish independence of successive valuations along deterministic trajectories.

## 26. Expected Complete Valuation

The expected complete valuation under the natural residue model is

$$
E[a]=\sum_{k=2}^{\infty}k2^{-(k-1)}.
$$

Evaluating the series gives

$$
\boxed{E[a]=3}
$$

The expected additional valuation after the mandatory division by four is

$$
E[a-2]=1.
$$

The complete valuation mean exceeds the critical logarithmic threshold associated with the multiplier five.

This difference provides the principal statistical basis for the contraction heuristic.

## 27. Exact One-Step Multiplier

For every admissible state,

$$
T(x)=\frac{5x+c(x)}{2^a}.
$$

Dividing by x gives

$$
\boxed{\frac{T(x)}x=\frac{5+c(x)/x}{2^a}}
$$

For large x, the additive correction becomes relatively small.

Therefore,

$$
\frac{T(x)}x\approx\frac5{2^a}.
$$

Unlike a signed affine rule, the finite-state correction is always positive.

The exact multiplier is therefore strictly greater than its principal approximation:

$$
\frac{T(x)}x>\frac5{2^a}.
$$

The approximation becomes increasingly accurate as the current state grows.

## 28. Expansion and Contraction at a Reduced Step

When the complete valuation equals two,

$$
\frac{T(x)}x=\frac{5+c(x)/x}{4}.
$$

Since the correction is positive,

$$
\frac{T(x)}x>\frac54>1.
$$

Thus every valuation-two transition is strictly expanding.

For complete valuations of at least three, every admissible state greater than one is strictly contracted.

The fixed point one is the exceptional equality case.

| Complete valuation | Principal multiplier | Behavior |
|---:|---:|---|
| 2 | 1.25 | Expansion |
| 3 | 0.625 | Contraction, except the fixed point |
| 4 | 0.3125 | Contraction |
| 5 | 0.15625 | Stronger contraction |
| 6 | 0.078125 | Stronger contraction |
| 7 | 0.0390625 | Stronger contraction |

Under the natural residue model, the valuation-two class has density one half.

The remaining valuation classes collectively have density one half.

This does not imply that individual trajectories alternate independently between expanding and contracting steps.

## 29. Negative Logarithmic Drift

The exact logarithmic increment is

$$
\log\frac{T(x)}x=\log5-a\log2+\log\left(1+\frac{c(x)}{5x}\right).
$$

For large states, the final correction term is small.

The principal logarithmic increment is approximately

$$
\log5-a\log2.
$$

Using the residue-model expectation,

$$
E[a]=3,
$$

gives

$$
E[\Delta\log]\approx\log5-3\log2.
$$

Therefore,

$$
\boxed{E[\Delta\log]\approx\log(5/8)}
$$

Numerically,

$$
\log(5/8)\approx-0.4700036292.
$$

The negative logarithmic drift suggests typical large-scale contraction under the probabilistic residue model.

It is not a proof of deterministic global convergence.

## 30. Arithmetic and Geometric Mean Multipliers

Define the idealized principal multiplier by

$$
M=\frac5{2^a}.
$$

Its arithmetic expectation is

$$
E[M]=\sum_{k=2}^{\infty}\frac5{2^k}2^{-(k-1)}.
$$

Evaluating the geometric series gives

$$
\boxed{E[M]=\frac56}
$$

The geometric mean multiplier is

$$
\exp(E[\log M])=\frac58.
$$

These are distinct statistical quantities.

| Quantity | Exact value | Approximate value |
|---|---:|---:|
| Mean complete valuation | 3 | 3.0000000000 |
| Mean additional valuation | 1 | 1.0000000000 |
| Arithmetic mean multiplier | 5/6 | 0.8333333333 |
| Geometric mean multiplier | 5/8 | 0.6250000000 |
| Mean logarithmic increment | log(5/8) | −0.4700036292 |

Both principal mean multipliers are below one.

The geometric mean is the quantity directly associated with the mean logarithmic increment.

Neither statistic alone establishes universal capture.

## 31. Critical Average Valuation

Ignoring the small positive finite-state correction at large scales, contraction over a block of n reduced steps requires

$$
\frac1n\sum_{i=0}^{n-1}a_i>\log_2 5.
$$

The critical average valuation is

$$
a_{\mathrm{crit}}=\log_2 5.
$$

Numerically,

$$
a_{\mathrm{crit}}\approx2.3219280949.
$$

The residue-model expectation exceeds this threshold by

$$
3-\log_2 5\approx0.6780719051.
$$

This gap represents the principal statistical contraction margin.

However, the exact finite-orbit contraction condition also includes the accumulated positive correction terms.

## 32. Exact Logarithmic Orbit Identity

For a reduced trajectory of length n,

$$
x_0,x_1,\ldots,x_n,
$$

the exact one-step logarithmic increments telescope.

Consequently,

$$
\log\frac{x_n}{x_0}=\sum_{i=0}^{n-1}\left[\log5-a_i\log2+\log\left(1+\frac{c_i}{5x_i}\right)\right].
$$

Using the accumulated valuation,

$$
A_n=\sum_{i=0}^{n-1}a_i,
$$

this becomes

$$
\log\frac{x_n}{x_0}=n\log5-A_n\log2+\sum_{i=0}^{n-1}\log\left(1+\frac{c_i}{5x_i}\right).
$$

Every finite-state correction term is positive.

This identity distinguishes the exact deterministic orbit behavior from the simplified principal multiplier model.

## 33. Why Large Transient Excursions Remain Possible

A block of r consecutive valuation-two steps has approximate multiplier

$$
\left(\frac54\right)^r.
$$

Under an idealized independent residue model, its approximate probability is

$$
2^{-r}.
$$

Such blocks can produce substantial temporary growth.

More general expanding blocks arise when the accumulated valuation is temporarily too small relative to the logarithmic growth threshold.

The exact finite-state corrections increase the multiplier further.

Consequently, a negative typical logarithmic drift is compatible with very large individual trajectory peaks.

The observed production maximum,

$$
17{,}570{,}609{,}003{,}297,
$$

provides a concrete finite example of strong transient expansion followed by eventual capture.

The independence assumption used in the block-probability estimate is heuristic.

## 34. Exact Periodic-Orbit Logarithmic Balance

For a periodic orbit of length L,

$$
x_L=x_0.
$$

Therefore,

$$
\log\frac{x_L}{x_0}=0.
$$

The exact logarithmic identity becomes

$$
0=L\log5-A\log2+\sum_{i=0}^{L-1}\log\left(1+\frac{c_i}{5x_i}\right).
$$

Rearranging yields

$$
\boxed{\frac AL=\log_2 5+\frac1{L\log2}\sum_{i=0}^{L-1}\log\left(1+\frac{c_i}{5x_i}\right)}
$$

Since every correction term is positive,

$$
\frac AL>\log_2 5.
$$

This agrees exactly with the necessary inequality obtained from the Diophantine cycle identity.

For a hypothetical cycle consisting entirely of large states, the correction terms would be small.

Its mean valuation would therefore need to lie only slightly above the critical value.

Such a valuation profile would differ substantially from the natural residue-model mean of three.

This is a necessary arithmetic and statistical signature, not a global exclusion proof.

## 35. Critical Balance of the Three Observed Nontrivial Cycles

All three observed three-cycles have

$$
L=3,\qquad A=7.
$$

Their common mean complete valuation is

$$
\frac AL=\frac73.
$$

Numerically,

$$
\frac73\approx2.3333333333.
$$

The difference from the critical value is

$$
\frac73-\log_2 5\approx0.0114052384.
$$

Thus all three observed nontrivial cycles lie close to the critical logarithmic balance.

Their positive finite-state corrections account exactly for this difference.

The fixed point has mean valuation three, where the finite-state correction is not negligible.

## 36. Exact Inverse Branches

Let y be a positive odd target.

Suppose

$$
T(x)=y.
$$

Then, for some complete valuation a of at least two,

$$
2^a y=5x+c(x).
$$

Solving for the predecessor gives

$$
x=\frac{2^a y-c(x)}5.
$$

The two possible inverse formulas are

$$
\boxed{x=\frac{2^a y-3}{5}}
$$

and

$$
\boxed{x=\frac{2^a y-1}{5}}
$$

The corresponding integrality conditions are

$$
2^a y\equiv3\pmod5
$$

and

$$
2^a y\equiv1\pmod5.
$$

Whenever the first inverse expression is integral, it automatically belongs to the residue class one modulo four.

Whenever the second inverse expression is integral, it automatically belongs to the residue class three modulo four.

Since y is odd, the reconstructed affine numerator has complete valuation exactly a.

Thus the inverse congruences provide exact predecessor conditions.

## 37. Modular Classification of Inverse Exponents

The multiplicative order of two modulo five is four.

$$
\mathrm{ord}_5(2)=4.
$$

The powers of two modulo five repeat periodically.

| Exponent a modulo 4 | Residue of 2ᵃ modulo 5 |
|---:|---:|
| 0 | 1 |
| 1 | 2 |
| 2 | 4 |
| 3 | 3 |

The admissible inverse exponent classes depend on the target residue.

| Target y modulo 5 | Correction 3: a modulo 4 | Correction 1: a modulo 4 |
|---:|---:|---:|
| 0 | None | None |
| 1 | 3 | 0 |
| 2 | 2 | 3 |
| 3 | 0 | 1 |
| 4 | 1 | 2 |

Only complete valuations of at least two are permitted.

The admissible exponents within each permitted residue class form an arithmetic progression with common difference four.

## 38. Exact Image of the Reduced Map

The affine numerator satisfies

$$
N(x)=5x+c(x).
$$

Since the correction is either one or three,

$$
5\nmid N(x).
$$

Removing powers of two cannot introduce a factor of five.

Consequently,

$$
5\nmid T(x).
$$

Conversely, the inverse congruences show that every positive odd target not divisible by five has admissible predecessors.

Therefore, the exact image of the reduced map is

$$
\boxed{T(D)=\{y\in D:5\nmid y\}}
$$

Every positive odd multiple of five is an admissible initial state.

However, such a state cannot occur as the output of a reduced transition.

In particular, no positive periodic orbit can contain a multiple of five.

This is an additional elementary consequence of the exact inverse arithmetic.

## 39. Predecessor Sets and Functional Graph

Define the predecessor set of a target y by

$$
P(y)=\{x\in D:T(x)=y\}.
$$

Every admissible state has exactly one outgoing edge in the functional graph.

A target not divisible by five has infinitely many immediate predecessors because its admissible inverse exponent classes extend indefinitely.

A target divisible by five has no predecessor.

The directed functional graph therefore contains:

- Periodic root components.
- Transient paths.
- Merging forward trajectories.
- Infinite families of inverse branches.
- States without incoming edges.

Recursive inverse iteration from the ten displayed periodic states generates the four observed arithmetic basin forests.

The periodic root edges may be removed when representing these components as rooted inverse forests.

## 40. Examples of Immediate Predecessors

Some immediate predecessors of the fixed point one are:

| Predecessor x | Correction | Complete valuation | Target |
|---:|---:|---:|---:|
| 1 | 3 | 3 | 1 |
| 3 | 1 | 4 | 1 |
| 25 | 3 | 7 | 1 |
| 51 | 1 | 8 | 1 |
| 409 | 3 | 11 | 1 |
| 819 | 1 | 12 | 1 |

The first row is the fixed-point self-loop.

Examples of predecessors entering the three nontrivial cycles include:

| Predecessor | Correction | Complete valuation | Target |
|---:|---:|---:|---:|
| 99 | 1 | 4 | 31 |
| 29 | 3 | 2 | 37 |
| 195 | 1 | 4 | 61 |

Each predecessor belongs to the basin of the periodic component containing its target.

## 41. Definition of the Four Attractor Basins

Let B₁ denote the basin of the fixed point one.

Let B₃₁, B₃₇, and B₆₁ denote the basins of the three displayed nontrivial cycles.

A state belongs to a basin if its forward orbit eventually enters the corresponding periodic component.

For an observed cycle C, write

$$
B(C)=\{x\in D:\exists j\geq0,\ T^j(x)\in C\}.
$$

The four observed basins are pairwise disjoint because the map is deterministic and the periodic components are distinct.

Within the exhaustively verified interval, every admissible starting state belongs to exactly one of these four basins.

The assertion that these basins cover the entire infinite domain remains conjectural.

## 42. Weighted Inverse-Branch Model

The natural residue-model valuation weight is

$$
w(a)=2^{-(a-1)},\qquad a\geq2.
$$

For a fixed target, admissible inverse exponents belong to particular residue classes modulo four.

Let r denote the first admissible exponent in one such class, with r at least two.

The corresponding formal incoming weight is

$$
W_r=\sum_{m=0}^{\infty}2^{-(r+4m-1)}.
$$

Evaluating the geometric series gives

$$
\boxed{W_r=\frac{2^{-(r-1)}}{1-2^{-4}}}
$$

The four possible first exponents and their formal weights are:

| First exponent r | Exact incoming weight | Approximate weight |
|---:|---:|---:|
| 2 | 8/15 | 0.5333333333 |
| 3 | 4/15 | 0.2666666667 |
| 4 | 2/15 | 0.1333333333 |
| 5 | 1/15 | 0.0666666667 |

Different inverse exponent classes therefore carry different formal valuation weights.

The model provides an arithmetic mechanism for unequal weighted mass in the four inverse forests.

These formal incoming weights are not independently established limiting basin probabilities.

## 43. Interpretation of Unequal Basin Frequencies

The four periodic components occupy different arithmetic configurations.

Their immediate predecessor structures differ according to the residues of their periodic states modulo five.

Recursive inversion generates further differences in the distribution of admissible exponent classes.

Consequently, the four inverse forests need not accumulate equal weighted mass.

The weighted inverse-branch model provides a qualitative explanation for the strongly asymmetric finite basin split.

However, it does not determine the exact limiting natural densities of the four basins.

Such a determination would require additional control of arithmetic correlations and the infinite inverse structure.

## 44. Definition of Attractor-Entry Stopping Time

For a captured starting state x, define its stopping time as the number of reduced-map applications before first entry into the displayed attractor set.

$$
\tau(x)=\min\{j\geq0:T^j(x)\in\mathcal{A}\}.
$$

A state already belonging to an observed attractor has stopping time zero.

For example,

$$
\tau(1)=0.
$$

$$
\tau(31)=0.
$$

$$
\tau(37)=0.
$$

$$
\tau(61)=0.
$$

The sample trajectories give

$$
\tau(5)=4.
$$

$$
\tau(23)=2.
$$

$$
\tau(99)=1.
$$

$$
\tau(195)=1.
$$

The stopping-time convention does not count the subsequent traversal of a periodic attractor.

It also differs from the first-descent stopping time used in some other Collatz-type studies.

## 45. Definition of the Reduced Odd Peak

For a captured trajectory, define its reduced odd peak by

$$
P(x)=\max_{0\leq j\leq\tau(x)}T^j(x).
$$

The peak includes the initial state and all reduced states through first entry into an observed attractor.

The reduced odd peak is distinct from the raw affine numerator.

For example, the trajectory

$$
5\to7\to9\to3\to1
$$

has reduced odd peak

$$
P(5)=9.
$$

Its largest transient affine numerator is 48.

The production peak record reported in this research refers to reduced odd states.

## 46. Exhaustive Computational Methodology

The original production computation used a POSIX-threaded C implementation.

The principal computational characteristics were:

| Computational feature | Configuration |
|---|---|
| Programming language | C |
| Arithmetic representation | Unsigned 128-bit integers |
| Integer type | unsigned __int128 |
| Parallelization | POSIX threads |
| Reported processors | 4 |
| Production worker threads | 4 |
| Production compiler | Apple LLVM/Clang 10.0.0 |
| Recorded platform | Intel macOS |
| Sampling method | None |
| Enumeration | Exhaustive positive odd starts |
| Terminal classification | Four known attractors |
| Production cutoff | 10¹⁰ |
| Production elapsed time | 968 seconds |
| Interrupted | False |

The scanner records basin counts, unknown-cycle hits, stopping-time records, and reduced odd peak records.

Every admissible starting value below the selected cutoff is examined.

The production elapsed time is specific to the recorded hardware and implementation.

It is not a universal performance benchmark.

## 47. Exhaustive Finite Verification Results

The full production run examined every positive odd integer strictly below

$$
10^{10}.
$$

The total number of admissible starts was

$$
5{,}000{,}000{,}000.
$$

Every tested trajectory entered one of the four displayed periodic attractors.

| Computational result | Value |
|---|---:|
| Exclusive upper bound | 10,000,000,000 |
| Verified positive odd starts | 5,000,000,000 |
| Resolved trajectories | 5,000,000,000 |
| Unknown or unresolved starts | 0 |
| Additional cycles encountered | 0 |
| Observed terminal attractors | 4 |
| Maximum stopping time | 194 |
| Maximum reduced odd peak | 17,570,609,003,297 |
| Production elapsed time | 968 seconds |

The full finite computation completed without interruption.

These are reported results of the archived production implementation.

## 48. Exact Basin Counts at the Full Cutoff

The four exact basin counts are:

| Attractor | Basin count | Percentage |
|---|---:|---:|
| Fixed point 1 | 3,151,484,732 | 63.02969464% |
| Cycle 31, 39, 49 | 663,199,586 | 13.26399172% |
| Cycle 37, 47, 59 | 990,204,968 | 19.80409936% |
| Cycle 61, 77, 97 | 195,110,714 | 3.90221428% |
| **Total** | **5,000,000,000** | **100%** |

The exact count identity is

$$
3{,}151{,}484{,}732+663{,}199{,}586+990{,}204{,}968+195{,}110{,}714=5{,}000{,}000{,}000.
$$

The four basin counts account for every admissible starting value in the verified interval.

No unresolved category remains.

## 49. Empirical Basin Vector

At the full cutoff, the empirical basin vector is

$$
b(10^{10})=(0.6302969464,\ 0.1326399172,\ 0.1980409936,\ 0.0390221428).
$$

The components correspond respectively to the attractors rooted at one, 31, 37, and 61.

The finite basin ordering is

$$
b_1>b_{37}>b_{31}>b_{61}.
$$

The fixed-point basin contains the majority of verified starts.

The basin rooted at 61 is substantially smaller than the other three.

The three nontrivial periodic components collectively account for

$$
36.97030536\%
$$

of all verified starting values.

Their combined basin count is

$$
1{,}848{,}515{,}268.
$$

These are exact finite frequencies, not proved limiting densities.

## 50. Basin Statistics Across Four Exhaustive Cutoffs

The research reports four deterministic exhaustive computations.

| Exclusive cutoff | Odd starts | Basin 1 | Basin 31 | Basin 37 | Basin 61 |
|---:|---:|---:|---:|---:|---:|
| 10⁶ | 500,000 | 62.707000% | 13.626800% | 19.690800% | 3.975400% |
| 10⁸ | 50,000,000 | 62.722880% | 13.342974% | 20.003046% | 3.931100% |
| 10⁹ | 500,000,000 | 62.9509674% | 13.2430068% | 19.8970338% | 3.9089920% |
| 10¹⁰ | 5,000,000,000 | 63.02969464% | 13.26399172% | 19.80409936% | 3.90221428% |

The computations at 10⁸ and 10⁹ were recomputed from the archived source.

They supplement the 10⁶ validation and the original user-executed 10¹⁰ production run.

The ordering of the four basin frequencies remains unchanged across all displayed cutoffs.

The frequencies vary modestly with increasing cutoff.

The data are compatible with positive limiting basin densities, but they do not prove their existence.

## 51. Maximum Stopping-Time Record

The largest recorded stopping time over the full verified interval is

$$
\boxed{\tau_{\max}=194}
$$

The corresponding starting value is

$$
x_0=9{,}614{,}632{,}545.
$$

The largest reduced odd state on this record-length trajectory is

$$
44{,}771{,}621{,}699.
$$

| Record quantity | Value |
|---|---:|
| Starting value | 9,614,632,545 |
| Attractor-entry stopping time | 194 |
| Reduced odd peak | 44,771,621,699 |
| Terminal attractor | Fixed point 1 |

The terminal attractor classification can also be reproduced by direct exact-integer iteration of this starting value.

The stopping-time record is specific to the reduced-map convention used in this research.

It is a finite maximum, not a global upper bound on stopping times.

## 52. Historical Stopping-Time Record Progression

The archived record-breaker log documents successive increases in the maximum observed stopping time.

The upper portion of the record history includes:

| Record starting value | New stopping-time record |
|---:|---:|
| 5,337,189,215 | 178 |
| 6,009,145,341 | 193 |
| 9,614,632,545 | 194 |

The final record exceeds the preceding displayed record by one reduced step.

These record-breaker entries describe the evolution of the observed maximum during the finite search.

They do not establish an asymptotic stopping-time law.

## 53. Maximum Stopping Times Across Cutoffs

| Exclusive cutoff | Maximum stopping time |
|---:|---:|
| 10⁶ | 102 |
| 10⁸ | 153 |
| 10⁹ | 167 |
| 10¹⁰ | 194 |

The maximum observed stopping time increases with the size of the verified interval.

However, these four finite observations are insufficient to establish a universal growth rate.

In particular, they do not prove a logarithmic upper bound or any other asymptotic stopping-time estimate.

## 54. Largest Reduced Odd Peak Record

The largest reduced odd state encountered over all five billion verified starts is

$$
\boxed{P_{\max}=17{,}570{,}609{,}003{,}297}
$$

The corresponding starting value is

$$
x_0=9{,}123{,}181{,}791.
$$

The stopping time of this trajectory is

$$
\tau(x_0)=77.
$$

| Record quantity | Value |
|---|---:|
| Starting value | 9,123,181,791 |
| Maximum reduced odd peak | 17,570,609,003,297 |
| Attractor-entry stopping time | 77 |
| Terminal attractor | Fixed point 1 |

The terminal attractor classification can be reproduced by direct exact-integer iteration.

This trajectory exhibits substantial temporary expansion despite eventual capture.

The peak-record trajectory and the stopping-time-record trajectory are different trajectories.

## 55. Consolidated Computational Records

| Record category | Starting value | Record value |
|---|---:|---:|
| Maximum stopping time | 9,614,632,545 | 194 |
| Peak on maximum-time trajectory | 9,614,632,545 | 44,771,621,699 |
| Maximum reduced odd peak | 9,123,181,791 | 17,570,609,003,297 |
| Stopping time of peak-record trajectory | 9,123,181,791 | 77 |

Both record trajectories eventually enter the fixed point one.

These records illustrate that trajectory duration and absolute transient growth measure different dynamical properties.

A trajectory producing the largest observed peak need not also have the largest observed stopping time.

## 56. Exact Scope of the Finite Computational Statement

Let

$$
D_{10}=\{x\in D:x\lt10^{10}\}.
$$

The reported exhaustive computation establishes capture of every starting value in this finite set by one of the four displayed periodic components.

The finite statement can be expressed as

$$
\forall x\in D_{10},\ \exists j\geq0:\ T^j(x)\in\mathcal{A}.
$$

Equivalently,

$$
D_{10}\subseteq B_1\cup B_{31}\cup B_{37}\cup B_{61}.
$$

This statement concerns exactly five billion admissible starting values.

The trajectories are not required to remain below the initial search cutoff.

Indeed, the observed peak record is substantially greater than that cutoff.

The search bound applies to initial states, not to all intermediate trajectory states.

## 57. Finite Exclusion of Additional Periodic Orbits

Assuming the correctness of the reported exhaustive computation, no additional positive periodic orbit can contain a state strictly below 10¹⁰.

If such a cycle contained a state in the verified interval, its trajectory could not enter a distinct displayed periodic component.

This would contradict the reported finite capture result.

Consequently, any hypothetical additional positive cycle must have all its states outside the verified interval.

The finite computation does not exclude remote additional cycles.

It also does not exclude exceptional unbounded trajectories beginning outside the verified set.

## 58. Conditional Capture Interpretation

The contraction model and inverse-forest structure provide complementary descriptions of the observed dynamics.

At large scales, the natural residue model predicts negative typical logarithmic drift.

Repeated returns toward smaller scales may create opportunities for trajectories to enter one of the four observed inverse forests.

Once a trajectory enters a basin, deterministic forward iteration carries it to the corresponding periodic root.

Different inverse residue configurations provide a mechanism for unequal basin frequencies.

This interpretation is consistent with the exhaustive finite observations.

It remains probabilistic and conditional rather than a proof that every trajectory must eventually enter one of the four basins.

## 59. Global Four-Attractor Conjecture

**Conjecture — Four-Attractor Conjecture for the reduced (5k + 1(3))/4 domain.**

Every positive odd integer under T eventually enters exactly one of the four periodic attractors:

$$
\{1\}
$$

$$
\{31,39,49\}
$$

$$
\{37,47,59\}
$$

$$
\{61,77,97\}.
$$

Formally,

$$
\forall x\in D,\ \exists j\geq0:\ T^j(x)\in\mathcal{A}.
$$

If true, the conjecture would imply:

- The four displayed periodic components are the only positive periodic attractors.
- Every admissible trajectory is eventually periodic.
- No additional positive cycle exists.
- No divergent positive trajectory exists.
- No unbounded noncaptured trajectory exists.
- The four observed basins cover the complete infinite arithmetic domain.

The conjecture remains open.

The exhaustive finite computation is substantial evidence but is not a global proof.

## 60. Limiting Natural Basin Density Problem

For a positive integer cutoff X, let the relative finite frequency of basin i be denoted by

$$
b_i(X).
$$

The observed basin frequencies are obtained by dividing the number of admissible starts belonging to basin i by the total number of admissible starts below X.

A separate mathematical question is whether the limits

$$
\beta_i=\lim_{X\to\infty}b_i(X)
$$

exist for all four observed basins.

The finite data suggest positive and asymmetric basin frequencies.

However, the existence and exact values of the limiting densities remain unresolved.

If the global Four-Attractor Conjecture holds and all four limiting relative densities exist, then

$$
\beta_1+\beta_{31}+\beta_{37}+\beta_{61}=1.
$$

No exact limiting fractions are asserted by the present research.

## 61. Python Reference Implementation

The following standalone implementation provides an arbitrary-precision reference model of the reduced arithmetic map.

It supports:

- Validation of positive odd states.
- Residue-dependent correction.
- Complete two-adic reduction.
- Exact forward iteration.
- Classification of the four observed attractors.
- Capture-time computation.
- Reduced and raw affine peak tracking.
- Complete valuation and correction words.
- Additional-cycle detection.
- Exact inverse-branch enumeration.
- Verification of the displayed cycle identities.
- Reproduction of the selected published record trajectories.
- Smaller exhaustive finite scans.

```python
from fractions import Fraction


CYCLES = {
    1: (1,),
    31: (31, 39, 49),
    37: (37, 47, 59),
    61: (61, 77, 97),
}

ATTRACTOR_LABEL = {
    state: label
    for label, cycle in CYCLES.items()
    for state in cycle
}

ATTRACTOR_STATES = set(ATTRACTOR_LABEL)


def admissible(x):
    return (
        isinstance(x, int)
        and x > 0
        and x % 2 == 1
    )


def correction(x):
    if not admissible(x):
        raise ValueError(
            "Positive odd integer required"
        )

    return 4 - x % 4


def numerator(x):
    return 5 * x + correction(x)


def valuation2(n):
    if not isinstance(n, int) or n == 0:
        raise ValueError(
            "Nonzero integer required"
        )

    n = abs(n)

    return (n & -n).bit_length() - 1


def reduce2(n):
    if not isinstance(n, int) or n < 1:
        raise ValueError(
            "Positive integer required"
        )

    a = valuation2(n)

    return n >> a, a


def step(x):
    c = correction(x)

    raw = 5 * x + c

    y, a = reduce2(raw)

    assert a >= 2
    assert admissible(y)

    return y, a, c, raw


def T(x):
    return step(x)[0]


def classify_attractor(x):
    return ATTRACTOR_LABEL.get(x)


def orbit_statistics(start, cap=10**6):

    if not admissible(start):
        raise ValueError(
            "Inadmissible starting state"
        )

    x = start

    orbit = [x]
    seen = {x}

    valuations = []
    corrections = []

    peak = x
    peak_step = 0

    raw_peak = None
    raw_peak_step = None

    for j in range(cap + 1):

        label = classify_attractor(x)

        if label is not None:

            return {
                "start": start,
                "status": "captured",
                "attractor": label,
                "entry_state": x,
                "stopping_time": j,
                "peak": peak,
                "peak_step": peak_step,
                "raw_peak": raw_peak,
                "raw_peak_step": raw_peak_step,
                "peak_ratio": Fraction(
                    peak, start
                ),
                "total_valuation": sum(
                    valuations
                ),
                "valuation_word": valuations,
                "correction_word": corrections,
                "orbit": orbit,
            }

        if j == cap:
            break

        x, a, c, raw = step(x)

        valuations.append(a)
        corrections.append(c)

        orbit.append(x)

        if raw_peak is None or raw > raw_peak:

            raw_peak = raw
            raw_peak_step = j + 1

        if x > peak:

            peak = x
            peak_step = j + 1

        if (
            x in seen
            and x not in ATTRACTOR_STATES
        ):

            return {
                "start": start,
                "status": "additional_cycle",
                "repeated_state": x,
                "orbit": orbit,
            }

        seen.add(x)

    return {
        "start": start,
        "status": "step_limit",
        "orbit": orbit,
    }


def verify_attractors():

    for label, cycle in CYCLES.items():

        L = len(cycle)

        for i, x in enumerate(cycle):

            expected = cycle[(i + 1) % L]

            assert T(x) == expected

        print(
            "Attractor verified:",
            label,
            cycle
        )


def verify_cycle_identity(cycle):

    L = len(cycle)

    total_a = 0
    partial_a = 0
    rhs = 0

    for j, x in enumerate(cycle):

        y, a, c, raw = step(x)

        assert y == cycle[(j + 1) % L]

        rhs += (
            5**(L - 1 - j)
            * c
            * 2**partial_a
        )

        partial_a += a
        total_a += a

    denominator = 2**total_a - 5**L

    lhs = denominator * cycle[0]

    assert denominator > 0
    assert lhs == rhs

    return {
        "period": L,
        "total_valuation": total_a,
        "denominator": denominator,
        "lhs": lhs,
        "rhs": rhs,
    }


def verify_all_cycle_identities():

    for label, cycle in CYCLES.items():

        result = verify_cycle_identity(
            cycle
        )

        print(
            "Cycle identity verified:",
            label,
            result
        )


def predecessors(y, max_a=20):

    if not admissible(y):
        raise ValueError(
            "Positive odd target required"
        )

    result = []

    for a in range(2, max_a + 1):

        for c in (1, 3):

            raw = 2**a * y - c

            if raw <= 0:
                continue

            if raw % 5 != 0:
                continue

            x = raw // 5

            if not admissible(x):
                continue

            if correction(x) != c:
                continue

            assert T(x) == y

            assert valuation2(
                numerator(x)
            ) == a

            result.append((x, a, c))

    return sorted(result)


def verify_inverse_branches(
    limit=1000,
    max_a=20
):

    for y in range(1, limit, 2):

        result = predecessors(
            y,
            max_a
        )

        if y % 5 == 0:

            assert result == []

        else:

            assert len(result) > 0

        for x, a, c in result:

            assert T(x) == y
            assert correction(x) == c

            assert valuation2(
                numerator(x)
            ) == a

    print(
        "Selected inverse branches verified"
    )


def verify_examples():

    examples = {
        5: (
            [5, 7, 9, 3, 1],
            1
        ),
        23: (
            [23, 29, 37],
            37
        ),
        99: (
            [99, 31],
            31
        ),
        195: (
            [195, 61],
            61
        ),
    }

    for start, data in examples.items():

        expected_orbit, expected_label = data

        result = orbit_statistics(start)

        assert result["status"] == (
            "captured"
        )

        assert result["orbit"] == (
            expected_orbit
        )

        assert result["attractor"] == (
            expected_label
        )

    print(
        "All four example trajectories verified"
    )


def verify_published_records():

    time_record = orbit_statistics(
        9614632545
    )

    peak_record = orbit_statistics(
        9123181791
    )

    assert time_record["status"] == (
        "captured"
    )

    assert peak_record["status"] == (
        "captured"
    )

    assert time_record["stopping_time"] == 194

    assert time_record["peak"] == (
        44771621699
    )

    assert time_record["attractor"] == 1

    assert peak_record["peak"] == (
        17570609003297
    )

    assert peak_record["stopping_time"] == 77

    assert peak_record["attractor"] == 1

    print(
        "Published stopping-time trajectory verified"
    )

    print(
        "Published peak-record trajectory verified"
    )


def finite_scan(limit=10**4, cap=10**6):

    if not isinstance(limit, int) or limit < 2:
        raise ValueError(
            "Integer cutoff of at least two required"
        )

    basin_counts = {
        label: 0
        for label in CYCLES
    }

    unresolved = 0

    max_time = -1
    max_time_start = None

    max_peak = 0
    max_peak_start = None

    for start in range(1, limit, 2):

        result = orbit_statistics(
            start,
            cap
        )

        if result["status"] != "captured":

            unresolved += 1
            continue

        label = result["attractor"]

        basin_counts[label] += 1

        tau = result["stopping_time"]

        if tau > max_time:

            max_time = tau
            max_time_start = start

        peak = result["peak"]

        if peak > max_peak:

            max_peak = peak
            max_peak_start = start

    total = limit // 2

    assert (
        sum(basin_counts.values())
        + unresolved
        == total
    )

    percentages = {
        label: 100 * count / total
        for label, count in basin_counts.items()
    }

    return {
        "exclusive_limit": limit,
        "verified_starts": total,
        "basin_counts": basin_counts,
        "basin_percentages": percentages,
        "unresolved": unresolved,
        "maximum_stopping_time": max_time,
        "maximum_stopping_time_start": (
            max_time_start
        ),
        "maximum_reduced_peak": max_peak,
        "maximum_reduced_peak_start": (
            max_peak_start
        ),
    }


if __name__ == "__main__":

    verify_attractors()

    verify_all_cycle_identities()

    verify_inverse_branches()

    verify_examples()

    verify_published_records()

    result = finite_scan(
        limit=10**4
    )

    print()

    print("Finite reference scan:")

    for key, value in result.items():

        print(key, "=", value)
```

The reference implementation uses Python arbitrary-precision integers.

It is intended for mathematical consistency checks, individual trajectory reproduction, and smaller finite computations.

It is not the original optimized POSIX-threaded production scanner.

Verifying the two selected record trajectories reproduces their reported individual statistics.

It does not independently establish that those trajectories attain the global maxima over the entire five-billion-start verified interval.

## 62. Expected Reference Verification Results

The four cycle-identity checks should produce the following exact arithmetic values:

| Attractor | Period | Total valuation | Cycle denominator | Both sides of cycle identity |
|---:|---:|---:|---:|---:|
| 1 | 1 | 3 | 3 | 3 |
| 31 | 3 | 7 | 3 | 93 |
| 37 | 3 | 7 | 3 | 111 |
| 61 | 3 | 7 | 3 | 183 |

The selected record-trajectory checks should reproduce:

| Starting value | Stopping time | Reduced peak | Terminal attractor |
|---:|---:|---:|---:|
| 9,614,632,545 | 194 | 44,771,621,699 | 1 |
| 9,123,181,791 | 77 | 17,570,609,003,297 | 1 |

The default smaller finite reference scan examines

$$
\frac{10^4}{2}=5000
$$

positive odd starting values.

The full Python implementation should additionally report the basin counts, percentages, unresolved count, and finite record values for this smaller interval.

These checks are distinct from the original production computation.

## 63. Original Production C Implementation

The original production source described in the publication is

`seq5_scan_pthread.c`

The implementation uses unsigned 128-bit arithmetic and POSIX threads.

A representative compilation command from the publication is:

```bash
clang -O3 -march=native -std=c11 -Wall -Wextra -DNDEBUG -pthread \
  seq5_scan_pthread.c -o seq5_scan_pthread
```

The full production invocation is documented in the original archive README.

The recorded production environment used Apple LLVM/Clang 10.0.0 on an Intel macOS system.

Four worker threads were used.

The full production run completed in 968 seconds.

The use of unsigned 128-bit arithmetic substantially increases the representable range compared with ordinary 64-bit arithmetic.

Nevertheless, fixed-width arithmetic is not an unrestricted mathematical representation of arbitrary integer trajectories.

## 64. Computational Reproducibility Archive

The accompanying Zenodo archive is described as containing the following materials:

| Archive component | Purpose |
|---|---|
| Compiled scientific PDF | Published research manuscript |
| LaTeX source | Reproduction of the manuscript |
| POSIX-threaded C source | Original production computation |
| Single-thread reference source | Independent reference computation |
| JSON summaries | Machine-readable computational results |
| CSV summaries | Tabular computational results |
| Full production record-breaker log | Historical stopping-time records |
| Empty unknown-cycle file | Documentation of the zero-unknown result |
| README | Compilation and execution instructions |
| Zenodo-oriented metadata | Research archival information |
| SHA-256 checksums | Archive integrity verification |

Platform-dependent executable binaries are intentionally omitted from the curated archive.

Reproduction therefore proceeds from the supplied source code.

The original publication and associated archive are available at:

https://zenodo.org/records/22726453

Files described in the original archive are not assumed to be present in this GitHub directory unless separately uploaded.

## 65. Distinction from Subtractive and Signed Collatz-Type Maps

The present domain uses the strictly positive correction set

$$
\{1,3\}.
$$

The correction is three on the residue class one modulo four and one on the residue class three modulo four.

The exact affine recurrence is

$$
2^{a_i}x_{i+1}=5x_i+c_i.
$$

Consequently, the periodic-orbit identity has a strictly positive correction sum.

This forces

$$
2^A>5^L.
$$

For comparison, a strictly subtractive affine system with positive correction magnitudes has recurrence

$$
2^{a_i}x_{i+1}=5x_i-c_i.
$$

Its corresponding positive-cycle inequality is reversed:

$$
2^A\lt5^L.
$$

Thus additive, subtractive, and mixed-sign systems must not be treated as interchangeable.

Even when their principal valuation distributions and large-scale drift models coincide, their finite-state corrections, cycle equations, inverse congruences, and attractor structures may differ substantially.

## 66. Mathematical Status and Logical Classification

| Mathematical statement | Status |
|---|---|
| Definition of the residue-dependent map | Exact |
| Deterministic correction selection | Exact |
| Divisibility of every numerator by four | Proved |
| Arithmetic closure on positive odd integers | Proved |
| Fixed point one | Directly verified |
| Uniqueness among positive fixed points | Elementary consequence |
| Three displayed period-three cycles | Directly verified |
| Exact finite-orbit identity | Proved by substitution |
| Exact Diophantine cycle identity | Proved |
| Strict necessary periodic-orbit inequality | Proved |
| Exact inverse formulas | Proved |
| Modular inverse-exponent classification | Exact |
| Exact image of the reduced map | Elementary consequence |
| Natural two-adic valuation distribution | Proved in the residue model |
| Expected complete valuation | Exact within the residue model |
| Principal arithmetic mean multiplier | Exact within the residue model |
| Principal geometric mean multiplier | Exact within the residue model |
| Negative typical logarithmic drift | Probabilistic interpretation |
| Independence of successive orbit valuations | Not established |
| Weighted inverse-forest interpretation | Heuristic model |
| Exhaustive verification below 10¹⁰ | Reported completed computation |
| Five billion resolved starts | Reported computational result |
| Exact finite basin counts | Reported computational result |
| Zero unknown starts | Reported computational result |
| Maximum finite stopping time | Reported computational record |
| Maximum finite reduced odd peak | Reported computational record |
| Global absence of additional cycles | Open |
| Global absence of divergent trajectories | Open |
| Existence of limiting natural basin densities | Open |
| Exact limiting basin proportions | Open |
| Universal four-attractor capture | Conjectural |

The distinction between algebraic proof, finite computational verification, probabilistic interpretation, and global conjecture is fundamental to the scientific conclusions of this work.

## 67. Conclusion

The reduced (5k + 1(3))/4 Collatz-type domain is a residue-dependent additive arithmetic dynamical system on the positive odd integers.

Its correction function is

$$
c(x)=4-(x\bmod4).
$$

Its complete reduced map is

$$
\boxed{T(x)=\frac{5x+c(x)}{2^{\nu_2(5x+c(x))}}}
$$

Every affine numerator is divisible by at least four.

The map is arithmetically closed on the positive odd integers.

The four explicitly verified periodic attractors are

$$
1\to1,
$$

$$
31\to39\to49\to31,
$$

$$
37\to47\to59\to37,
$$

and

$$
61\to77\to97\to61.
$$

Every positive periodic orbit satisfies the exact Diophantine identity

$$
(2^A-5^L)x_0=\sum_{j=0}^{L-1}5^{L-1-j}c_j2^{S_j}.
$$

Because every additive correction is positive, every positive periodic orbit must satisfy

$$
\boxed{\frac AL>\log_2 5}
$$

The natural two-adic residue model has mean complete valuation three and principal logarithmic drift

$$
\log(5/8)\approx-0.4700036292.
$$

The exhaustive production computation examined

$$
5{,}000{,}000{,}000
$$

positive odd starting values below 10¹⁰.

Every tested trajectory entered one of the four displayed periodic components.

The unknown or unresolved count was zero.

The four exact finite basin counts were

$$
3{,}151{,}484{,}732,
$$

$$
663{,}199{,}586,
$$

$$
990{,}204{,}968,
$$

and

$$
195{,}110{,}714.
$$

The maximum recorded stopping time was 194.

The largest recorded reduced odd peak was

$$
17{,}570{,}609{,}003{,}297.
$$

The finite basin split is strongly asymmetric.

The observed trajectories demonstrate that substantial temporary growth can coexist with eventual capture.

The exact cycle restrictions, natural valuation distribution, negative logarithmic drift, arithmetic inverse forests, and exhaustive finite verification provide mutually consistent evidence supporting the Four-Attractor Conjecture.

However, they do not establish universal capture over the complete infinite domain.

A global proof would require additional arguments controlling arithmetic correlations, excluding exceptional trajectories, or establishing a universal descent or capture principle.

The Four-Attractor Conjecture remains an open mathematical research problem.

## 68. Citation

Banazadeh, Farhad (2026). *The Reduced 5k + 1(3)/4 Collatz-Type Domain with Four Observed Attractors: Algebraic Structure, Basin Statistics, Probabilistic Contraction, and Exhaustive Verification up to 10¹⁰*. Zenodo.

**DOI:** [10.5281/zenodo.22726453](https://doi.org/10.5281/zenodo.22726453)

### BibTeX

```bibtex
@misc{Banazadeh2026Reduced5kPlus13,
  author = {Banazadeh, Farhad},
  title = {The Reduced 5k+1(3)/4 Collatz-Type
           Domain with Four Observed Attractors:
           Algebraic Structure, Basin Statistics,
           Probabilistic Contraction, and
           Exhaustive Verification up to
           {$10^{10}$}},
  year = {2026},
  month = sep,
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22726453},
  url = {https://zenodo.org/records/22726453}
}
```

## 69. References

1. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *The American Mathematical Monthly*, 92(1), 3–23. [DOI: 10.1080/00029890.1985.11971528](https://doi.org/10.1080/00029890.1985.11971528).

2. Matthews, K., and Watts, A. (1985). A Markov approach to the generalized Syracuse algorithm. *Acta Arithmetica*, 45(1), 29–42. [DOI: 10.4064/aa-45-1-29-42](https://doi.org/10.4064/aa-45-1-29-42).

3. Carnielli, W. (2015). Some natural generalizations of the Collatz problem. *Applied Mathematics E-Notes*, 15, 207–215.

4. Banazadeh, F. (2026). The Reduced 5k + 1(3)/4 Collatz-Type Domain with Four Observed Attractors. Zenodo. [DOI: 10.5281/zenodo.22726453](https://doi.org/10.5281/zenodo.22726453).

## 70. Researcher Profiles and Resources

**Author:** Farhad Banazadeh

- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)
- **DataCite Commons:** [Researcher Profile](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- **Publication:** [Zenodo 22726453](https://zenodo.org/records/22726453)
- **DOI:** [10.5281/zenodo.22726453](https://doi.org/10.5281/zenodo.22726453)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)

## 71. Keywords

Collatz-type maps, generalized Collatz problem, Syracuse algorithm, reduced arithmetic maps, additive Collatz-type transformations, (5k + 1(3))/4 domain, residue-dependent affine corrections, positive odd integers, arithmetic closure, modular arithmetic, complete two-adic reduction, two-adic valuations, valuation distribution, valuation words, correction words, fixed-point attractors, period-three cycles, four-attractor systems, periodic-orbit identities, Diophantine cycle equations, strict cycle inequalities, critical average valuation, exact logarithmic balance, negative logarithmic drift, probabilistic contraction, arithmetic mean multiplier, geometric mean multiplier, transient expansion, reduced odd peaks, stopping-time records, attractor-entry stopping times, inverse branches, inverse congruences, predecessor sets, arithmetic inverse forests, functional graphs, weighted inverse-branch models, basin membership, basin statistics, empirical basin frequencies, limiting natural densities, exhaustive deterministic computation, unsigned 128-bit arithmetic, POSIX threads, five billion starting values, 10¹⁰ finite verification, computational number theory, arithmetic dynamics, discrete dynamical systems, Four-Attractor Conjecture, global convergence, reproducible mathematical research.

---

Original mathematical research and computational methodology by Farhad Banazadeh.

**Four observed attractors • One unique positive fixed point • Three verified period-three cycles • Exact Diophantine cycle identities • Complete two-adic reduction • Arithmetic inverse forests • Exhaustive verification of 5,000,000,000 starting values • Zero unresolved starts • Global Four-Attractor Conjecture**
