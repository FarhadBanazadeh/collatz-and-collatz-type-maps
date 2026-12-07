
# The Reduced (6k ± {1, 2})/5 Collatz-Type Domain with Three Observed Attractors up to 10¹¹ — V1

[![Research](https://img.shields.io/badge/Research-Number%20Theory-purple)](https://doi.org/10.5281/zenodo.22786203)
[![Verification](https://img.shields.io/badge/Verification-10%5E11-green)](https://doi.org/10.5281/zenodo.22786203)
[![Arithmetic](https://img.shields.io/badge/Arithmetic-5--Adic-blue)](https://doi.org/10.5281/zenodo.22786203)
[![Attractors](https://img.shields.io/badge/Observed%20Attractors-3-orange)](https://doi.org/10.5281/zenodo.22786203)
[![Verified Starts](https://img.shields.io/badge/Verified%20Starts-80%20Billion-brightgreen)](https://doi.org/10.5281/zenodo.22786203)
[![OEIS](https://img.shields.io/badge/OEIS-A400182-red)](https://oeis.org/A400182)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22786203.svg)](https://doi.org/10.5281/zenodo.22786203)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39?logo=orcid)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-181717?logo=github)](https://github.com/FarhadBanazadeh)

## Publication

**The Reduced 6k ± {1, 2}/5 Collatz-Type Domain with Three Observed Attractors up to 10¹¹**

- **Author:** [Farhad Banazadeh](https://orcid.org/0009-0004-7023-0298)
- **Affiliation:** Independent Researcher
- **Manuscript date:** September 16, 2026
- **Version:** V1
- **Research field:** Number Theory, Computational Mathematics, and Discrete Dynamical Systems
- **Zenodo record:** [22786203](https://zenodo.org/records/22786203)
- **DOI:** [10.5281/zenodo.22786203](https://doi.org/10.5281/zenodo.22786203)
- **Related OEIS entry:** [A400182](https://oeis.org/A400182)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Published manuscript:** [PDF](Farhad_Banazadeh_Zenodo22786203_Reduced_6k_pm_1_2_over_5_Collatz_Type_Map_up_to_1e11.pdf)

## 1. Research Overview

This research introduces and investigates a residue-dependent reduced Collatz-type arithmetic dynamical system based on

```math
\frac{6k\pm\{1,2\}}{5}.
```

The map operates on positive integers not divisible by 5.

At each iteration, a correction from the set of four signed integers is selected according to the current residue modulo 5.

The resulting affine numerator is divisible by 5, after which every factor of 5 is removed.

The system exhibits three directly verified periodic attractors:

- Fixed point 1.
- Fixed point 2.
- A nontrivial periodic orbit of minimal length 9.

An exhaustive production computation tested every admissible starting value through 10¹¹.

The total number of tested reduced starting values was

```math
80{,}000{,}000{,}000.
```

Every tested trajectory entered one of the three observed attractors.

The principal contributions of this research include:

- Exact definition of a four-branch residue-dependent map.
- Complete 5-adic reduction.
- Arithmetic closure of the reduced domain.
- Direct verification of two fixed points.
- Direct verification of a period-nine cycle.
- Exact Diophantine identities for periodic orbits.
- Analysis of signed affine corrections.
- Five-adic valuation-density analysis.
- Negative logarithmic drift heuristic.
- Quantitative expansion and contraction analysis.
- Inverse-branch arithmetic.
- Three-basin interpretation.
- Exhaustive verification through 10¹¹.
- Classification of 80 billion admissible starting states.
- Exact finite-range basin statistics.
- Stopping-time and trajectory-peak records.
- Reproducible computational methodology.
- Formulation of the Three-Attractor Conjecture.

The exhaustive finite verification provides computational evidence for the conjecture but does not constitute a proof of unrestricted global convergence.

## 2. Definition of the Reduced Arithmetic Domain

Define the admissible state space by

```math
D=\{n\in\mathbb{Z}_{>0}:5\nmid n\}.
```

Equivalently, every admissible state satisfies one of the four residue conditions

```math
n\equiv1,2,3,4\pmod{5}.
```

The first admissible positive integers are

```math
1,2,3,4,6,7,8,9,11,12,13,14,16,17,18,19,\ldots
```

Multiples of 5 are excluded because their initial factors of 5 can be removed before the reduced dynamics begin.

Unlike parity-restricted Collatz systems, the present domain includes both even and odd integers.

Multiples of 2 and 3 are admissible whenever they are not divisible by 5.

The only excluded residue class is zero modulo 5.

## 3. Residue-Dependent Correction Function

For every admissible state n, define the correction function c(n) by the following rule:

| Residue modulo 5 | Correction c(n) | Affine numerator |
|---:|---:|---|
| 1 | −1 | 6n − 1 |
| 2 | −2 | 6n − 2 |
| 3 | +2 | 6n + 2 |
| 4 | +1 | 6n + 1 |

The correction function takes values in

```math
c(n)\in\{-2,-1,1,2\}.
```

Define the affine numerator by

```math
N(n)=6n+c(n).
```

Since

```math
6\equiv1\pmod{5},
```

the correction rule guarantees

```math
n+c(n)\equiv0\pmod{5}.
```

Consequently,

```math
N(n)\equiv0\pmod{5}.
```

Every admissible affine numerator is therefore divisible by 5.

The correction is uniquely determined by the current residue class.

The presence of both positive and negative corrections distinguishes this system from affine Collatz-type domains in which all correction constants have the same sign.

## 4. Complete 5-Adic Reduction

For a positive integer m, define the 5-adic valuation by

```math
\nu_5(m)=\max\{a\geq0:5^a\mid m\}.
```

The complete 5-adic reduction operator is

```math
R_5(m)=\frac{m}{5^{\nu_5(m)}}.
```

This operator removes every factor of 5 from its argument.

For example,

```math
R_5(125)=1.
```

```math
R_5(250)=2.
```

```math
R_5(550)=22.
```

```math
R_5(875)=7.
```

The reduced map always removes at least one factor of 5 because the correction rule makes the affine numerator divisible by 5.

The complete valuation includes the mandatory first factor and all additional factors.

## 5. Definition of the Reduced Map

The central arithmetic map is

```math
\boxed{T(n)=\frac{6n+c(n)}{5^{\nu_5(6n+c(n))}}}
```

Equivalently,

```math
T(n)=R_5(N(n)).
```

An alternative computational description first forms the integer quotient

```math
G(n)=\frac{6n+c(n)}{5}.
```

The remaining factors of 5 are then removed:

```math
T(n)=R_5(G(n)).
```

Both formulations define exactly the same reduced map.

Each reduced iteration consists of:

1. Determining the residue modulo 5.
2. Selecting the corresponding signed correction.
3. Forming the affine numerator.
4. Removing every factor of 5.
5. Returning the reduced positive integer.

The iteration is deterministic.

No random branch selection is involved.

## 6. Arithmetic Closure

**Proposition — Closure of the reduced domain.**

For every admissible state n,

```math
\nu_5(N(n))\geq1.
```

Furthermore,

```math
T(n)\in D.
```

Therefore,

```math
\boxed{T(D)\subseteq D}
```

**Proof.**

The correction rule ensures that the affine numerator is a positive multiple of 5.

Complete removal of its factors of 5 leaves a positive integer not divisible by 5.

Thus the output belongs to the original reduced domain.

Every subsequent iterate remains admissible.

This establishes a closed arithmetic dynamical system on D.

## 7. Exact Counting of Admissible Starting Values

For a nonnegative integer cutoff X, define

```math
A(X)=|\{n\in D:n\leq X\}|.
```

The excluded positive integers are precisely the multiples of 5.

Consequently,

```math
\boxed{A(X)=X-\lfloor X/5\rfloor}
```

The natural density of the admissible domain is

```math
\lim_{X\to\infty}\frac{A(X)}{X}=\frac45.
```

Selected exact counts are:

| Inclusive cutoff | Admissible starts |
|---:|---:|
| 10 | 8 |
| 100 | 80 |
| 1,000 | 800 |
| 10,000 | 8,000 |
| 100,000 | 80,000 |
| 1,000,000 | 800,000 |
| 10⁷ | 8,000,000 |
| 10⁸ | 80,000,000 |
| 10⁹ | 800,000,000 |
| 10¹⁰ | 8,000,000,000 |
| 10¹¹ | 80,000,000,000 |

At the full production cutoff,

```math
A(10^{11})=10^{11}-2\cdot10^{10}.
```

Hence,

```math
\boxed{A(10^{11})=80{,}000{,}000{,}000}
```

This is the exact number of admissible starting values tested in the production computation.

## 8. Elementary Numerical Examples

The following table illustrates the four branches and the complete 5-adic reduction.

| Starting state | Correction | Affine numerator | Complete valuation | Reduced output |
|---:|---:|---:|---:|---:|
| 1 | −1 | 5 | 1 | 1 |
| 2 | −2 | 10 | 1 | 2 |
| 3 | +2 | 20 | 1 | 4 |
| 4 | +1 | 25 | 2 | 1 |
| 6 | −1 | 35 | 1 | 7 |
| 7 | −2 | 40 | 1 | 8 |
| 8 | +2 | 50 | 2 | 2 |
| 9 | +1 | 55 | 1 | 11 |
| 11 | −1 | 65 | 1 | 13 |
| 12 | −2 | 70 | 1 | 14 |
| 13 | +2 | 80 | 1 | 16 |
| 14 | +1 | 85 | 1 | 17 |
| 16 | −1 | 95 | 1 | 19 |
| 17 | −2 | 100 | 2 | 4 |
| 18 | +2 | 110 | 1 | 22 |
| 19 | +1 | 115 | 1 | 23 |

For example,

```math
T(17)=\frac{6\cdot17-2}{25}=4.
```

Similarly,

```math
T(18)=\frac{6\cdot18+2}{5}=22.
```

These examples demonstrate that ordinary reduced states can enter different attractor basins.

## 9. The Two Fixed Points

Direct calculation gives

```math
T(1)=\frac{6-1}{5}=1.
```

Similarly,

```math
T(2)=\frac{12-2}{5}=2.
```

Therefore,

```math
\boxed{T(1)=1,\qquad T(2)=2}
```

The first two periodic attractors are the singleton sets

```math
C_1=\{1\},\qquad C_2=\{2\}.
```

Both have minimal period 1.

An elementary consequence of the map definition also establishes fixed-point uniqueness.

Suppose that

```math
T(n)=n.
```

For some integer a of at least one,

```math
6n+c(n)=5^an.
```

Rearranging gives

```math
(5^a-6)n=c(n).
```

Since the correction is nonzero and has absolute value at most 2, the positive integer n must divide either 1 or 2.

Thus,

```math
n\in\{1,2\}.
```

Both candidates satisfy the fixed-point equation.

Consequently,

```math
\boxed{T(n)=n\iff n\in\{1,2\}}
```

The system has exactly two positive fixed points within the reduced domain.

This does not exclude additional periodic orbits of greater length.

## 10. The Observed Period-Nine Attractor

The third observed attractor is

```math
C_9=\{22,26,31,37,44,53,64,77,92\}.
```

Its directed cycle is

```math
22\to26\to31\to37\to44\to53\to64\to77\to92\to22.
```

The exact transitions are:

| Current state | Correction | Affine numerator | Valuation | Next state |
|---:|---:|---:|---:|---:|
| 22 | −2 | 130 | 1 | 26 |
| 26 | −1 | 155 | 1 | 31 |
| 31 | −1 | 185 | 1 | 37 |
| 37 | −2 | 220 | 1 | 44 |
| 44 | +1 | 265 | 1 | 53 |
| 53 | +2 | 320 | 1 | 64 |
| 64 | +1 | 385 | 1 | 77 |
| 77 | −2 | 460 | 1 | 92 |
| 92 | −2 | 550 | 2 | 22 |

The final transition is particularly important:

```math
6\cdot92-2=550=5^2\cdot22.
```

Therefore,

```math
T(92)=22.
```

All nine states are distinct.

The minimal period is exactly 9.

The cycle is established by direct arithmetic rather than statistical observation alone.

## 11. Complete Valuation and Correction Words of the 9-Cycle

Starting at 22, the complete valuation word is

```math
(1,1,1,1,1,1,1,1,2).
```

The corresponding correction word is

```math
(-2,-1,-1,-2,1,2,1,-2,-2).
```

The accumulated valuation over one complete period is

```math
A=8+2=10.
```

The mean valuation along the cycle is

```math
\frac{A}{L}=\frac{10}{9}.
```

Numerically,

```math
\frac{10}{9}\approx1.1111111111.
```

The cycle contains eight steps removing exactly one factor of 5 and one step removing exactly two factors of 5.

Its arithmetic structure illustrates the balance between repeated mild expansion and occasional stronger reduction.

## 12. Classification of the Three Observed Attractors

The directly verified periodic attractors are summarized below.

| Attractor | Minimal period | Number of states | Minimum state | Maximum state |
|---|---:|---:|---:|---:|
| Fixed point 1 | 1 | 1 | 1 | 1 |
| Fixed point 2 | 1 | 1 | 2 | 2 |
| Period-nine cycle | 9 | 9 | 22 | 92 |

The combined observed attractor set is

```math
\mathcal{A}=\{1,2\}\cup C_9.
```

Explicitly,

```math
\mathcal{A}=\{1,2,22,26,31,37,44,53,64,77,92\}.
```

The total number of states belonging to the three observed periodic attractors is 11.

Each attractor is invariant under the map.

The global absence of additional longer cycles remains unproved.

## 13. Numerical Example A — Capture by Fixed Point 1

Starting from 9, the reduced trajectory is

```math
9\to11\to13\to16\to19\to23\to28\to34\to41\to49\to59\to71\to17\to4\to1.
```

The complete trajectory is:

| Step | Reduced state |
|---:|---:|
| 0 | 9 |
| 1 | 11 |
| 2 | 13 |
| 3 | 16 |
| 4 | 19 |
| 5 | 23 |
| 6 | 28 |
| 7 | 34 |
| 8 | 41 |
| 9 | 49 |
| 10 | 59 |
| 11 | 71 |
| 12 | 17 |
| 13 | 4 |
| 14 | 1 |

The first iteration is

```math
T(9)=\frac{6\cdot9+1}{5}=11.
```

Near the end of the trajectory,

```math
T(71)=\frac{6\cdot71-1}{25}=17.
```

The next two iterations are

```math
T(17)=\frac{100}{25}=4.
```

```math
T(4)=\frac{25}{25}=1.
```

The attractor-entry stopping time is 14.

The largest reduced state along this transient is 71.

The example demonstrates that several expanding iterations may precede a sequence of strong reductions.

## 14. Numerical Example B — Capture by Fixed Point 2

Starting from 24, the reduced trajectory is

```math
24\to29\to7\to8\to2.
```

The individual transitions are:

| Current state | Affine numerator | Valuation | Next state |
|---:|---:|---:|---:|
| 24 | 145 | 1 | 29 |
| 29 | 175 | 2 | 7 |
| 7 | 40 | 1 | 8 |
| 8 | 50 | 2 | 2 |

The complete valuation word is

```math
(1,2,1,2).
```

The accumulated number of removed factors of 5 is

```math
1+2+1+2=6.
```

The attractor-entry stopping time is

```math
\tau(24)=4.
```

The reduced trajectory peak is 29.

The terminal attractor is fixed point 2.

## 15. Numerical Example C — Capture by the 9-Cycle

Starting from 36, the reduced transient is

```math
36\to43\to52\to62\to74\to89\to107\to128\to154\to37.
```

The individual states are:

| Step | Reduced state |
|---:|---:|
| 0 | 36 |
| 1 | 43 |
| 2 | 52 |
| 3 | 62 |
| 4 | 74 |
| 5 | 89 |
| 6 | 107 |
| 7 | 128 |
| 8 | 154 |
| 9 | 37 |

The first iteration is

```math
T(36)=\frac{216-1}{5}=43.
```

The final transient iteration is

```math
T(154)=\frac{924+1}{25}=37.
```

The state 37 belongs to the observed 9-cycle.

The trajectory subsequently follows

```math
37\to44\to53\to64\to77\to92\to22\to26\to31\to37.
```

The attractor-entry stopping time is 9.

The largest reduced state before and including attractor entry is 154.

The three numerical examples establish explicit capture into each of the three observed basins.

## 16. General Orbit Recurrence

For an admissible starting value n, define

```math
x_0=n.
```

The forward orbit is generated by

```math
x_{j+1}=T(x_j).
```

At each iteration, define

```math
a_j=\nu_5(6x_j+c(x_j)).
```

Then

```math
a_j\geq1.
```

The exact arithmetic recurrence is

```math
\boxed{5^{a_j}x_{j+1}=6x_j+c(x_j)}
```

For a finite segment of length m, define the accumulated valuation

```math
A_m=\sum_{j=0}^{m-1}a_j.
```

The sequence of exponents records the complete prime-adic reduction history of the trajectory.

The correction sequence records its residue-dependent affine branches.

Both sequences are determined by the starting state.

## 17. Exact Diophantine Identity for Periodic Orbits

Suppose a periodic orbit has length L.

For each iteration,

```math
5^{a_i}x_{i+1}=6x_i+c_i.
```

Here,

```math
a_i\geq1,\qquad c_i\in\{-2,-1,1,2\}.
```

Define the accumulated valuation by

```math
A=\sum_{i=0}^{L-1}a_i.
```

Define the partial valuation sums by

```math
S_j=\sum_{i=0}^{j-1}a_i,\qquad S_0=0.
```

Successive substitution gives

```math
5^Ax_L=6^Lx_0+\sum_{j=0}^{L-1}6^{L-1-j}c_j5^{S_j}.
```

For a periodic orbit,

```math
x_L=x_0.
```

Consequently,

```math
\boxed{(5^A-6^L)x_0=\sum_{j=0}^{L-1}6^{L-1-j}c_j5^{S_j}}
```

This is an exact Diophantine constraint on every positive periodic orbit of the reduced map.

Every hypothetical additional cycle must satisfy this identity together with:

- Positivity of every state.
- Integrality of every state.
- Membership in the reduced domain.
- Correct residue-dependent branch selection.
- Exact 5-adic valuations.
- Periodic closure.

The cycle identity alone does not establish that a candidate arithmetic solution is an admissible periodic orbit.

## 18. The Importance of Signed Corrections

The correction coefficients may be positive or negative.

Consequently, the signed sum

```math
\sum_{j=0}^{L-1}6^{L-1-j}c_j5^{S_j}
```

does not have a universally prescribed sign.

In particular, the inequality

```math
5^A>6^L
```

cannot be deduced from the cycle identity alone.

This is an important distinction from arithmetic domains whose affine corrections are exclusively positive.

The known 9-cycle provides an explicit example.

For this cycle,

```math
L=9,\qquad A=10.
```

Therefore,

```math
5^{10}-6^9=-312071.
```

In particular,

```math
5^{10}\lt6^9.
```

Nevertheless, the cycle exists and satisfies every arithmetic branch condition.

Any global cycle-exclusion argument must account for the signed correction structure.

## 19. Verification of the Diophantine Identity for the 9-Cycle

For the known cycle beginning at 22,

```math
x_0=22,\qquad L=9,\qquad A=10.
```

The left side of the exact cycle identity is

```math
(5^{10}-6^9)\cdot22=-6865562.
```

Using the known correction and valuation words, the signed correction sum is

```math
\sum_{j=0}^{8}6^{8-j}c_j5^{S_j}=-6865562.
```

Thus,

```math
(5^{10}-6^9)\cdot22=\sum_{j=0}^{8}6^{8-j}c_j5^{S_j}.
```

The observed 9-cycle satisfies the exact Diophantine cycle identity.

This provides an algebraic consistency check independent of the full production scan.

## 20. Natural Five-Adic Valuation Distribution

The residue-dependent correction guarantees at least one factor of 5.

Under the natural uniform five-adic residue model, each additional factor of 5 imposes one further congruence condition.

The resulting valuation-density law is

```math
\boxed{\Pr(a=k)=\frac4{5^k},\qquad k\geq1}
```

The corresponding tail distribution is

```math
\Pr(a\geq k)=5^{1-k}.
```

The first valuation probabilities are:

| Complete valuation | Exact residue-model probability | Percentage |
|---:|---:|---:|
| 1 | 4/5 | 80% |
| 2 | 4/25 | 16% |
| 3 | 4/125 | 3.2% |
| 4 | 4/625 | 0.64% |
| 5 | 4/3,125 | 0.128% |
| 6 | 4/15,625 | 0.0256% |

The probabilities sum to one:

```math
\sum_{k=1}^{\infty}\frac4{5^k}=1.
```

These probabilities describe the natural distribution of valuations across admissible residue classes.

They do not establish independence of successive valuations along an actual deterministic trajectory.

## 21. Expected Complete Valuation

The expected complete valuation in the natural residue model is

```math
\mathbb{E}[a]=\sum_{k=1}^{\infty}\frac{4k}{5^k}.
```

Evaluating the series gives

```math
\boxed{\mathbb{E}[a]=\frac54}
```

Thus,

```math
\mathbb{E}[a]=1.25.
```

The expected number of additional factors removed after the mandatory initial factor is

```math
\mathbb{E}[a-1]=\frac14.
```

The residue-model mean therefore predicts an average of 1.25 removed factors of 5 per reduced iteration.

This is a residue-model expectation, not an established universal time average along every orbit.

## 22. Exact One-Step Expansion and Contraction

The exact one-step ratio is

```math
\boxed{\frac{T(n)}{n}=\frac{6+c(n)/n}{5^a}}
```

where

```math
a=\nu_5(6n+c(n)).
```

For large n, the relative correction term becomes small.

The asymptotic multiplier is therefore

```math
M=\frac6{5^a}.
```

When a equals one,

```math
M=\frac65=1.2.
```

When a equals two,

```math
M=\frac6{25}=0.24.
```

When a equals three,

```math
M=\frac6{125}=0.048.
```

Selected asymptotic multipliers are:

| Complete valuation | Asymptotic multiplier | Behavior |
|---:|---:|---|
| 1 | 1.2 | Expansion |
| 2 | 0.24 | Contraction |
| 3 | 0.048 | Strong contraction |
| 4 | 0.0096 | Strong contraction |
| 5 | 0.00192 | Strong contraction |

Approximately 80% of admissible residue classes correspond to the minimum valuation.

The remaining 20% correspond to stronger reductions.

For actual states, the two fixed points are exceptions to strict expansion at valuation one.

Every valuation of at least two produces strict contraction.

## 23. Logarithmic Drift Heuristic

For large states,

```math
\log\frac{T(n)}{n}\approx\log6-a\log5.
```

Using the residue-model valuation mean,

```math
\mathbb{E}[\Delta\log]\approx\log6-\frac54\log5.
```

Numerically,

```math
\boxed{\mathbb{E}[\Delta\log]\approx-0.2200379213}
```

The corresponding geometric typical multiplier is

```math
\frac6{5^{5/4}}.
```

Therefore,

```math
\boxed{\frac6{5^{5/4}}\approx0.802488366}
```

The negative model logarithmic drift provides a quantitative heuristic for typical downward behavior.

However, actual orbit residues are arithmetically correlated.

The residue model cannot be used directly as a proof of universal convergence.

## 24. Arithmetic Mean and Geometric Mean Multipliers

An additional consequence of the residue model is obtained by considering the idealized multiplier

```math
M=\frac6{5^a}.
```

Its arithmetic expectation is

```math
\mathbb{E}[M]=\sum_{k=1}^{\infty}\frac4{5^k}\frac6{5^k}.
```

Equivalently,

```math
\mathbb{E}[M]=24\sum_{k=1}^{\infty}\frac1{25^k}.
```

Evaluating the geometric series gives

```math
\boxed{\mathbb{E}[M]=1}
```

By contrast, its geometric mean is

```math
\exp(\mathbb{E}[\log M])=\frac6{5^{5/4}}.
```

Hence,

```math
\exp(\mathbb{E}[\log M])\approx0.802488366.
```

The idealized arithmetic mean multiplier equals one, while the geometric mean is strictly below one.

This distinction illustrates the multiplicative nature of the negative logarithmic drift.

Neither mean establishes global deterministic convergence.

## 25. Critical Valuation Threshold

Ignoring bounded additive corrections at large scale, a block of m reduced iterations has approximate multiplier

```math
\frac{6^m}{5^{A_m}}.
```

where

```math
A_m=\sum_{i=0}^{m-1}a_i.
```

The idealized block contracts when

```math
5^{A_m}>6^m.
```

Equivalently,

```math
\frac{A_m}{m}>\frac{\log6}{\log5}.
```

The critical mean valuation is

```math
a_{\mathrm{crit}}=\log_5 6.
```

Numerically,

```math
\boxed{a_{\mathrm{crit}}\approx1.1132827526}
```

The residue-model mean is

```math
\mathbb{E}[a]=1.25.
```

The margin above the critical value is approximately

```math
1.25-1.1132827526=0.1367172474.
```

The residue model therefore predicts an average valuation above the idealized contraction threshold.

This explains why frequent mild expansion can coexist with negative logarithmic drift.

The threshold is an asymptotic model condition rather than an unconditional finite-state contraction theorem.

## 26. Large Transient Excursions

In the independent residue model, a run of r consecutive minimum-valuation steps has probability

```math
\left(\frac45\right)^r.
```

The corresponding approximate growth multiplier is

```math
\left(\frac65\right)^r.
```

Such runs can produce substantial transient growth.

The exact finite-block ratio is

```math
\frac{x_m}{x_0}=\frac{6^m}{5^{A_m}}\prod_{i=0}^{m-1}\left(1+\frac{c_i}{6x_i}\right).
```

The product includes the signed finite-state corrections.

Large excursions occur when the accumulated valuation is temporarily insufficient to compensate for repeated affine growth.

The production computation provides a concrete example through its largest recorded reduced peak, which exceeds 1.8 × 10²².

Negative model drift is therefore compatible with extremely large finite trajectory excursions.

The independent-run probability is heuristic and is not an established probability law for deterministic orbit segments.

## 27. Exact Logarithmic Balance of Periodic Orbits

For a periodic orbit,

```math
5^{a_i}x_{i+1}=6x_i+c_i.
```

Dividing by the current state gives

```math
\frac{x_{i+1}}{x_i}=\frac6{5^{a_i}}\left(1+\frac{c_i}{6x_i}\right).
```

Multiplying around a complete period gives

```math
1=\frac{6^L}{5^A}\prod_{i=0}^{L-1}\left(1+\frac{c_i}{6x_i}\right).
```

Taking logarithms yields

```math
0=L\log6-A\log5+\sum_{i=0}^{L-1}\log\left(1+\frac{c_i}{6x_i}\right).
```

Consequently,

```math
\boxed{\frac AL=\log_5 6+\frac1{L\log5}\sum_{i=0}^{L-1}\log\left(1+\frac{c_i}{6x_i}\right)}
```

This is an exact periodic-orbit balance identity.

Because the corrections have both signs, the finite-state correction term may be positive or negative.

For a hypothetical cycle consisting entirely of very large states, the correction terms become small.

Its mean valuation must then lie close to the critical value

```math
\log_5 6\approx1.1132827526.
```

This is below the residue-model mean of 1.25.

The comparison provides a structural heuristic concerning hypothetical large cycles.

It does not exclude their existence.

## 28. Inverse-Branch Arithmetic

Suppose that an admissible predecessor x satisfies

```math
T(x)=y.
```

For some complete valuation a,

```math
5^ay=6x+c.
```

Solving for the predecessor gives

```math
\boxed{x=\frac{5^ay-c}{6}}
```

where

```math
a\geq1,\qquad c\in\{-2,-1,1,2\}.
```

The four possible inverse expressions are:

| Correction | Candidate predecessor |
|---:|---|
| −1 | (5ᵃy + 1)/6 |
| −2 | (5ᵃy + 2)/6 |
| +2 | (5ᵃy − 2)/6 |
| +1 | (5ᵃy − 1)/6 |

A valid predecessor must satisfy:

- Positivity.
- Integrality.
- Membership in D.
- Correct residue-dependent correction selection.
- Exact valuation consistency.

Since the target y is not divisible by 5, an admissible solution of the inverse equation automatically has complete valuation a.

The inverse arithmetic provides a systematic method for exploring predecessor structures.

## 29. Modular Restrictions on Inverse Branches

Integrality of a candidate predecessor requires

```math
5^ay\equiv c\pmod{6}.
```

Since

```math
5\equiv-1\pmod{6},
```

we obtain

```math
5^a\equiv(-1)^a\pmod{6}.
```

Therefore,

```math
\boxed{(-1)^ay\equiv c\pmod{6}}
```

The admissible correction depends on the parity of the valuation and the target residue modulo 6.

| Target residue modulo 6 | Odd valuation a | Even valuation a |
|---:|---:|---:|
| 0 | None | None |
| 1 | −1 | +1 |
| 2 | −2 | +2 |
| 3 | None | None |
| 4 | +2 | −2 |
| 5 | +1 | −1 |

These are the integrality conditions.

The resulting candidate must also satisfy the positivity and domain conditions.

An elementary consequence is that a reduced output cannot be divisible by 3.

Indeed,

```math
N(n)=6n+c(n)\not\equiv0\pmod{3}.
```

Removal of factors of 5 does not introduce a factor of 3.

Consequently,

```math
3\nmid T(n).
```

The original starting domain nevertheless includes multiples of 3.

Such states can occur as initial states, but not as outputs of the reduced map.

## 30. Predecessor Structures and Functional Graph

Define the predecessor set of an admissible state y by

```math
\mathrm{Pred}(y)=\{x\in D:T(x)=y\}.
```

Repeated inverse iteration generates the predecessor structures attached to the observed attractors.

The directed functional graph has vertex set D and directed edges

```math
n\to T(n).
```

Every vertex has exactly one outgoing edge.

A vertex may have multiple incoming edges or no incoming edges.

The three observed periodic cores are:

- The self-loop at 1.
- The self-loop at 2.
- The directed cycle containing nine states.

Their associated basins contain the states whose forward trajectories eventually reach the corresponding periodic core.

The nonperiodic portions of these basins can be interpreted as predecessor trees attached to the periodic states.

The inverse-branch conditions determine the admissible arithmetic structure of these trees.

## 31. Definition of the Three Attractor Basins

For an observed periodic attractor C, define its forward basin by

```math
B(C)=\{n\in D:\exists j\geq0,\ T^j(n)\in C\}.
```

The three observed basins are

```math
B_1=B(C_1).
```

```math
B_2=B(C_2).
```

```math
B_9=B(C_9).
```

Because the map is deterministic and the attractors are disjoint, these three basins are pairwise disjoint.

In particular,

```math
B_1\cap B_2=\varnothing.
```

```math
B_1\cap B_9=\varnothing.
```

```math
B_2\cap B_9=\varnothing.
```

The exhaustive finite computation establishes that every tested admissible starting value belongs to one of these three basins.

The unrestricted global statement

```math
D=B_1\cup B_2\cup B_9
```

remains conjectural.

## 32. Definition of Attractor-Entry Stopping Time

For a trajectory that reaches the observed attractor set, define its stopping time by

```math
\tau(n)=\min\{j\geq0:T^j(n)\in\mathcal{A}\}.
```

This is the number of reduced iterations before first entry into one of the three observed attractors.

A starting value already belonging to an observed attractor has stopping time zero.

For example,

```math
\tau(1)=0,\qquad\tau(2)=0,\qquad\tau(22)=0.
```

The numerical examples give

```math
\tau(9)=14.
```

```math
\tau(24)=4.
```

```math
\tau(36)=9.
```

This stopping-time definition is distinct from:

- First descent below the starting value.
- First repeated state.
- Number of individual prime divisions.
- Number of iterations required to complete a full terminal cycle.

The production computation uses first attractor entry as its stopping criterion.

## 33. Reduced Trajectory Peaks and Accumulated Valuations

For a trajectory reaching an observed attractor, define its reduced peak by

```math
P(n)=\max_{0\leq j\leq\tau(n)}T^j(n).
```

The starting state and the first attractor-entry state are included.

Intermediate unreduced affine numerators are not included.

Define the accumulated complete valuation by

```math
V(n)=\sum_{j=0}^{\tau(n)-1}a_j.
```

This counts every removed factor of 5 along the transient.

The number of additional factors removed after the mandatory initial divisions is

```math
V(n)-\tau(n).
```

These statistics distinguish three aspects of orbit behavior:

- Transient duration.
- Maximum reduced magnitude.
- Total prime-adic reduction.

A trajectory with a very large peak need not have the largest stopping time.

## 34. Exhaustive Computational Methodology

The production computation used the accompanying C implementation:

`scan_6n_over5_128_v2.c`

The scanner exhaustively evaluated every starting value satisfying

```math
1\leq n\leq10^{11},\qquad5\nmid n.
```

No random sampling was used.

The computational methodology included:

- Four POSIX worker threads.
- A fast unsigned 64-bit arithmetic path.
- Automatic unsigned 128-bit fallback.
- Explicit checks for arithmetic overflow.
- Brent cycle detection.
- Shared caching of small states.
- Recognition of both fixed points.
- Recognition of all nine states of the known cycle.
- A hard safety limit of 10⁷ reduced steps.
- Durable chunk-based production output.
- Per-chunk outcome and record statistics.

The normal arithmetic path used unsigned 64-bit integers.

When an affine operation could exceed the 64-bit range, the implementation automatically switched to unsigned 128-bit arithmetic.

The full production run recorded zero unsigned 128-bit overflow events.

## 35. Chunk-Based Verification Architecture

The full raw interval through 10¹¹ was divided into 1,000 chunks.

Each raw chunk contained

```math
10^8
```

consecutive integers.

After excluding multiples of 5, each chunk contained

```math
80{,}000{,}000
```

admissible starting values.

The full number of tested reduced starts was therefore

```math
1000\cdot80{,}000{,}000=80{,}000{,}000{,}000.
```

The chunk-based architecture allowed the production results to be aggregated from durable intermediate records.

The archived production tables record the outcome counts and stopping-time and peak records associated with the completed chunks.

The paper reports that all 1,000 chunks were completed.

The cumulative totals reproduce the final full-range verification statistics.

## 36. Exhaustive Finite-Range Verification Results

The full production computation tested all admissible starting values through 10¹¹.

Every tested trajectory entered one of the three observed attractors.

The principal verification results are:

| Verification quantity | Reported result |
|---|---:|
| Inclusive starting-value cutoff | 100,000,000,000 |
| Admissible starts tested | 80,000,000,000 |
| Completed production chunks | 1,000 |
| Admissible starts per chunk | 80,000,000 |
| Worker threads | 4 |
| Observed attractors | 3 |
| Observed fixed points | 2 |
| Observed nontrivial cycle | Period 9 |
| Additional detected cycles | 0 |
| Unsigned 128-bit overflow events | 0 |
| Step-limit events | 0 |
| Maximum stopping time | 755 |

These results represent exhaustive finite verification, not a statistical sample.

The result applies to the complete admissible starting domain within the stated cutoff.

It does not establish the behavior of every admissible starting value beyond that cutoff.

## 37. Exact Basin Counts at the Full Cutoff

The full production basin counts were:

| Observed attractor | Exact number of starts | Percentage |
|---|---:|---:|
| Fixed point 1 | 41,199,583,259 | 51.49947907% |
| Fixed point 2 | 11,613,268,146 | 14.51658518% |
| Observed 9-cycle | 27,187,148,595 | 33.98393574% |
| Total | 80,000,000,000 | 100% |

The exact count identity is

```math
41{,}199{,}583{,}259+11{,}613{,}268{,}146+27{,}187{,}148{,}595=80{,}000{,}000{,}000.
```

The finite basin-frequency vector is

```math
p_b(10^{11})=(0.5149947907,\ 0.1451658518,\ 0.3398393574).
```

The displayed decimal values are rounded.

The underlying basin counts are exact integer totals reported by the production computation.

The first fixed point attracts the largest proportion of tested starting states.

The observed 9-cycle attracts approximately one-third of the tested domain.

The second fixed point attracts approximately one-seventh of the tested domain.

These proportions are finite empirical frequencies.

They are not proved limiting natural densities.

## 38. Cumulative Basin Statistics Across Four Cutoffs

The production chunks provide the following cumulative exhaustive basin statistics:

| Upper bound | Reduced starts | Basin 1 | Basin 2 | Basin 9-cycle |
|---:|---:|---:|---:|---:|
| 10⁸ | 80,000,000 | 51.43893125% | 14.55363750% | 34.00743125% |
| 10⁹ | 800,000,000 | 51.48676050% | 14.53485688% | 33.97838262% |
| 10¹⁰ | 8,000,000,000 | 51.50542750% | 14.48127021% | 34.01330229% |
| 10¹¹ | 80,000,000,000 | 51.49947907% | 14.51658518% | 33.98393574% |

Each row is exhaustive for its corresponding reduced interval.

The basin proportions remain numerically close across the four displayed cutoffs.

The finite data suggest a persistent three-way basin split.

However, the observed numerical stability does not establish convergence to limiting natural densities.

The basin percentages are not derived from first principles in the present research.

## 39. Interpretation of the Unequal Basin Proportions

The three observed attractors have different residue-controlled predecessor structures.

Their inverse branches are constrained by:

- Target residues modulo 6.
- Valuation parity.
- Integrality.
- Positivity.
- Admissibility modulo 5.
- Exact branch consistency.

The unequal basin proportions are compatible with these predecessor structures collecting different amounts of admissible starting-state mass.

The inverse-branch interpretation provides a possible arithmetic mechanism for the observed three-way split.

Nevertheless, the research does not establish an exact formula for the limiting basin proportions.

It also does not establish that such limits exist.

The full-range percentages must therefore be interpreted as finite empirical basin frequencies.

## 40. Maximum Stopping-Time Record

The maximum observed attractor-entry stopping time in the complete production scan was

```math
\boxed{\tau_{\max}=755}
```

The corresponding starting value was

```math
n=63{,}909{,}268{,}656.
```

The largest reduced state on this trajectory was

```math
303{,}105{,}476{,}921{,}832{,}704.
```

The accumulated number of removed factors of 5 was

```math
V(n)=856.
```

The number of additional factors beyond the mandatory initial divisions was therefore

```math
856-755=101.
```

The trajectory entered fixed point 1.

The record is summarized below.

| Statistic | Reported value |
|---|---:|
| Starting value | 63,909,268,656 |
| Attractor-entry stopping time | 755 |
| Largest reduced state | 303,105,476,921,832,704 |
| Total removed factors of 5 | 856 |
| Additional removed factors | 101 |
| Terminal attractor | Fixed point 1 |

The manuscript reports that independent direct iteration reproduces these trajectory statistics.

The maximum refers to the finite verified starting interval.

It is not a claimed maximum over the entire infinite domain.

## 41. Largest Reduced Peak Record

The largest reduced peak recorded over all 80 billion admissible starts was

```math
\boxed{P_{\max}=18{,}774{,}256{,}269{,}070{,}896{,}812{,}821}
```

The corresponding starting value was

```math
n=73{,}433{,}001{,}822.
```

The peak was attained at reduced step 250.

The complete attractor-entry stopping time was 445.

The trajectory entered fixed point 1.

| Statistic | Reported value |
|---|---:|
| Starting value | 73,433,001,822 |
| Largest reduced peak | 18,774,256,269,070,896,812,821 |
| Peak step | 250 |
| Attractor-entry stopping time | 445 |
| Terminal attractor | Fixed point 1 |

The recorded peak is approximately

```math
1.8774256269\times10^{22}.
```

This is substantially larger than the starting-value verification cutoff of 10¹¹.

The example demonstrates that finite capture can coexist with extremely large transient growth.

It also illustrates the importance of arithmetic overflow protection in exhaustive computational studies.

## 42. Cumulative Maximum Stopping Times

The cumulative maximum stopping times reported at the four principal verification cutoffs were:

| Starting-value cutoff | Maximum stopping time |
|---:|---:|
| 10⁸ | 449 |
| 10⁹ | 536 |
| 10¹⁰ | 565 |
| 10¹¹ | 755 |

The observed maximum increases as the verified interval expands.

However, these four finite observations do not establish an asymptotic growth law.

In particular, the data do not establish:

- A universal stopping-time bound.
- A logarithmic stopping-time law.
- A polynomial stopping-time law.
- A limiting maximum-to-cutoff ratio.

Further theoretical and computational investigation is required to characterize the growth of extreme stopping times.

## 43. Arithmetic Precision and Computational Safety

The largest recorded reduced peak exceeds the maximum representable unsigned 64-bit integer.

The unsigned 64-bit upper bound is

```math
2^{64}-1=18{,}446{,}744{,}073{,}709{,}551{,}615.
```

The unsigned 128-bit upper bound is

```math
2^{128}-1.
```

The production implementation uses a fast 64-bit path and automatically switches to unsigned 128-bit arithmetic when necessary.

The scanner also checks for overflow in the wider arithmetic path.

The reported full-run safety results were:

| Safety event | Recorded count |
|---|---:|
| Unsigned 128-bit overflow | 0 |
| Step-limit event | 0 |
| Additional detected cycle | 0 |

The absence of recorded unsigned 128-bit overflow events applies to the completed finite production computation.

It does not imply that every possible trajectory from an arbitrary larger starting state can be represented within 128-bit arithmetic.

## 44. Exact Finite Computational Statement

Define the verified starting set by

```math
D_{11}=\{n\in D:1\leq n\leq10^{11}\}.
```

Its cardinality is

```math
|D_{11}|=80{,}000{,}000{,}000.
```

The completed production computation reports that

```math
\forall n\in D_{11},\ \exists j\geq0:\ T^j(n)\in\mathcal{A}.
```

Equivalently, within the verified starting interval,

```math
D_{11}\subseteq B_1\cup B_2\cup B_9.
```

This is the finite computational result of the research.

It is exact relative to the archived implementation and production output.

Every admissible starting value in the stated interval was classified.

No random sampling or probabilistic extrapolation was used to obtain the reported finite result.

The finite statement must not be extended to arbitrary starting values without additional proof.

## 45. Initial Reduction of Multiples of 5

The reduced starting domain excludes multiples of 5.

For an arbitrary positive integer m, define its initial reduced state by

```math
n=R_5(m).
```

Equivalently,

```math
n=\frac{m}{5^{\nu_5(m)}}.
```

Then

```math
n\in D.
```

Furthermore,

```math
n\leq m.
```

Consequently, every positive integer not exceeding 10¹¹ has an initial reduced representative within the verified starting interval.

After this initial reduction, its subsequent dynamics are governed by the map T.

Thus the reduced-domain verification also determines the eventual observed attractor of every positive starting integer through 10¹¹ when initial removal of factors of 5 is included.

The production count of 80 billion refers specifically to distinct admissible reduced starting states.

It does not count excluded multiples of 5 as independent reduced starts.

## 46. The Three-Attractor Conjecture

**Conjecture — Global Three-Attractor Convergence.**

Every positive integer, after removal of its initial factors of 5, eventually enters exactly one of the three observed attractors:

```math
\{1\},\qquad\{2\},\qquad C_9.
```

Equivalently, for the reduced domain,

```math
\forall n\in D,\ \exists j\geq0:\ T^j(n)\in\mathcal{A}.
```

The conjecture asserts that the two fixed points and the observed 9-cycle exhaust all terminal positive periodic behavior.

It also asserts that no admissible orbit remains forever outside these three attractors.

The conjecture is motivated by:

- Exhaustive verification of 80 billion reduced starts.
- Absence of additional detected cycles in the tested interval.
- Negative five-adic logarithmic drift.
- Exact periodic-orbit identities.
- Residue-dependent inverse-branch restrictions.
- Persistence of the observed finite basin proportions.

These observations do not constitute a proof of the global conjecture.

A remote exceptional orbit or an additional longer cycle outside the verified interval has not been excluded.

## 47. OEIS Registration — A400182

The arithmetic dynamical system studied in this research is associated with the following entry in the On-Line Encyclopedia of Integer Sequences:

[![OEIS](https://img.shields.io/badge/OEIS-A400182-red)](https://oeis.org/A400182)

**OEIS identifier:** A400182

**Direct sequence link:**

https://oeis.org/A400182

### OEIS Resources

| Resource | Link |
|---|---|
| Main sequence entry | [A400182](https://oeis.org/A400182) |
| Sequence data | [b400182.txt](https://oeis.org/A400182/b400182.txt) |
| Internal entry format | [Internal format](https://oeis.org/A400182/internal) |
| OEIS search | [Search A400182](https://oeis.org/search?q=id%3AA400182) |
| OEIS homepage | [The On-Line Encyclopedia of Integer Sequences](https://oeis.org/) |

The OEIS entry provides a sequence-level reference associated with the arithmetic domain.

The Zenodo publication provides the complete mathematical definition, periodic-orbit analysis, exhaustive computational results, and reproducibility methodology.

For the precise sequence definition, indexing convention, offset, and published terms, consult the official OEIS entry.

The OEIS registration does not constitute a proof of the global Three-Attractor Conjecture.

## 48. Relationship to the Infinite 6ʳ-Scaled Family

A subsequent publication extends the present base domain to an infinite family of exactly conjugate scaled systems:

**A 6ʳ-Scaled Family of the Reduced 6k ± {1, 2}/5 Collatz-Type Map with Three Observed Attractors**

- **Author:** Farhad Banazadeh
- **Zenodo record:** [22809470](https://zenodo.org/records/22809470)
- **DOI:** [10.5281/zenodo.22809470](https://doi.org/10.5281/zenodo.22809470)

For every nonnegative integer r, the corresponding scaled domain is

```math
D_r=6^rD.
```

The scaled affine numerator is

```math
M_r(x)=6x+6^rc(x).
```

The scaled reduced map is

```math
T_r(x)=\frac{M_r(x)}{5^{\nu_5(M_r(x))}}.
```

The subsequent publication establishes the exact conjugacy identity

```math
\boxed{T_r(6^rn)=6^rT(n)}
```

For all nonnegative iteration indices j,

```math
T_r^j(6^rn)=6^rT^j(n).
```

The base fixed points become

```math
6^r,\qquad2\cdot6^r.
```

The observed 9-cycle becomes

```math
6^rC_9.
```

The exact conjugacy transfers:

- Complete trajectories.
- Valuation sequences.
- Attractor-entry stopping times.
- Minimal cycle periods.
- Basin membership.
- Absolute trajectory peaks.
- Normalized peak ratios.
- The complete finite verification through 10¹¹.

The corresponding scaled verification cutoff is

```math
6^r10^{11}.
```

Every corresponding scaled verified set contains exactly 80 billion starting states.

The subsequent scaled-family publication does not repeat the full production computation independently at each scale.

The finite results are transferred through exact algebraic conjugacy.

The present publication is the original computational foundation of that scaled family.

## 49. Python Reference Implementation

The following standalone Python implementation provides a transparent reference version of the reduced map.

It uses arbitrary-precision integers and includes:

- Initial prime-adic reduction.
- Exact residue-dependent corrections.
- Complete valuation extraction.
- Reduced iteration.
- Attractor classification.
- Additional cycle detection.
- Stopping-time calculation.
- Reduced peak calculation.
- Peak-position calculation.
- Accumulated valuation statistics.
- Verification of the observed attractors.
- Verification of the three numerical examples.
- Selected production-record trajectory checks.

```python
CORRECTIONS = {
    1: -1,
    2: -2,
    3: 2,
    4: 1
}

CYCLE_9 = (
    22, 26, 31, 37, 44,
    53, 64, 77, 92
)

ATTRACTORS = {
    1, 2, *CYCLE_9
}


def reduce5(n):
    """Remove every factor of 5."""
    if not isinstance(n, int) or n < 1:
        raise ValueError(
            "n must be a positive integer"
        )

    a = 0

    while n % 5 == 0:
        n //= 5
        a += 1

    return n, a


def valuation5(n):
    """Return the complete 5-adic valuation."""
    return reduce5(n)[1]


def admissible(n):
    """Check membership in the reduced domain."""
    return (
        isinstance(n, int)
        and n >= 1
        and n % 5 != 0
    )


def correction(n):
    """Return the residue-dependent correction."""
    if not admissible(n):
        raise ValueError("inadmissible state")

    return CORRECTIONS[n % 5]


def numerator(n):
    """Return the affine numerator."""
    return 6 * n + correction(n)


def step(n):
    """Return the next reduced state and valuation."""
    return reduce5(numerator(n))


def T(n):
    """Perform one reduced iteration."""
    return step(n)[0]


def classify_attractor(n):
    """Identify an observed attractor state."""
    if n == 1:
        return "fixed_point_1"

    if n == 2:
        return "fixed_point_2"

    if n in CYCLE_9:
        return "cycle_9"

    return None


def orbit_statistics(start, cap=10**7):
    """Follow an admissible start to an attractor."""
    if not admissible(start):
        raise ValueError(
            "start must belong to the reduced domain"
        )

    n = start
    orbit = [n]
    valuations = []
    seen = {n}

    peak = n
    peak_step = 0
    total_valuation = 0

    for j in range(cap + 1):

        attractor = classify_attractor(n)

        if attractor is not None:

            return {
                "start": start,
                "attractor": attractor,
                "entry_state": n,
                "steps": j,
                "peak": peak,
                "peak_step": peak_step,
                "total_valuation": total_valuation,
                "additional_factors": (
                    total_valuation - j
                ),
                "valuation_word": valuations,
                "orbit": orbit
            }

        if j == cap:
            break

        n, a = step(n)

        total_valuation += a
        valuations.append(a)
        orbit.append(n)

        if n > peak:
            peak = n
            peak_step = j + 1

        if n in seen:
            raise RuntimeError(
                "additional cycle detected"
            )

        seen.add(n)

    raise RuntimeError("step limit reached")


def verify_attractors():
    """Verify the two fixed points and 9-cycle."""
    assert T(1) == 1
    assert T(2) == 2

    assert len(set(CYCLE_9)) == 9

    for i, n in enumerate(CYCLE_9):

        expected = CYCLE_9[
            (i + 1) % len(CYCLE_9)
        ]

        assert T(n) == expected

    valuations = [
        valuation5(numerator(n))
        for n in CYCLE_9
    ]

    assert valuations == [
        1, 1, 1, 1, 1, 1, 1, 1, 2
    ]

    assert sum(valuations) == 10


def verify_examples():
    """Verify trajectories from all three basins."""
    examples = {
        9: [
            9, 11, 13, 16, 19, 23,
            28, 34, 41, 49, 59, 71,
            17, 4, 1
        ],
        24: [
            24, 29, 7, 8, 2
        ],
        36: [
            36, 43, 52, 62, 74,
            89, 107, 128, 154, 37
        ]
    }

    for start, expected in examples.items():

        result = orbit_statistics(start)

        assert result["orbit"] == expected

    assert orbit_statistics(9)["steps"] == 14

    assert orbit_statistics(24)["steps"] == 4

    assert orbit_statistics(36)["steps"] == 9


def verify_cycle_identity():
    """Check the exact Diophantine cycle identity."""
    L = len(CYCLE_9)

    A = 0
    signed_sum = 0

    for j, n in enumerate(CYCLE_9):

        c = correction(n)
        a = valuation5(numerator(n))

        signed_sum += (
            6 ** (L - 1 - j)
            * c
            * 5 ** A
        )

        A += a

    left_side = (
        (5 ** A - 6 ** L)
        * CYCLE_9[0]
    )

    assert A == 10
    assert left_side == signed_sum
    assert signed_sum == -6865562


def verify_record_trajectories():
    """Check the two selected published records."""
    stopping = orbit_statistics(
        63909268656
    )

    assert stopping["steps"] == 755

    assert (
        stopping["peak"]
        == 303105476921832704
    )

    assert stopping["total_valuation"] == 856

    assert (
        stopping["attractor"]
        == "fixed_point_1"
    )

    peak = orbit_statistics(
        73433001822
    )

    assert peak["steps"] == 445

    assert (
        peak["peak"]
        == 18774256269070896812821
    )

    assert peak["peak_step"] == 250

    assert (
        peak["attractor"]
        == "fixed_point_1"
    )

    return stopping, peak


def finite_scan(limit):
    """Perform a small reference exhaustive scan."""
    counts = {
        "fixed_point_1": 0,
        "fixed_point_2": 0,
        "cycle_9": 0
    }

    tested = 0
    max_steps = -1
    max_peak = -1

    stopping_record = None
    peak_record = None

    for n in range(1, limit + 1):

        if not admissible(n):
            continue

        result = orbit_statistics(n)

        tested += 1
        counts[result["attractor"]] += 1

        if result["steps"] > max_steps:

            max_steps = result["steps"]
            stopping_record = n

        if result["peak"] > max_peak:

            max_peak = result["peak"]
            peak_record = n

    assert tested == limit - limit // 5

    assert sum(counts.values()) == tested

    return {
        "limit": limit,
        "tested": tested,
        "basin_counts": counts,
        "max_steps": max_steps,
        "stopping_record_start": stopping_record,
        "max_peak": max_peak,
        "peak_record_start": peak_record
    }


if __name__ == "__main__":

    verify_attractors()

    print("Fixed points and 9-cycle verified")

    verify_examples()

    print("Three example trajectories verified")

    verify_cycle_identity()

    print("Exact cycle identity verified")

    stopping, peak = verify_record_trajectories()

    print("Selected record trajectories verified")

    print(
        "Maximum stopping-time record:",
        stopping["steps"]
    )

    print(
        "Stopping-time record start:",
        stopping["start"]
    )

    print(
        "Largest reduced peak:",
        peak["peak"]
    )

    print(
        "Largest peak start:",
        peak["start"]
    )

    print(
        "Largest peak step:",
        peak["peak_step"]
    )

    result = finite_scan(10000)

    print("Small reference scan:")
    print(result)
```

### Expected Selected Record Output

```text
Fixed points and 9-cycle verified
Three example trajectories verified
Exact cycle identity verified
Selected record trajectories verified
Maximum stopping-time record: 755
Stopping-time record start: 63909268656
Largest reduced peak: 18774256269070896812821
Largest peak start: 73433001822
Largest peak step: 250
```

The Python reference implementation is intended for transparent mathematical inspection, small exhaustive scans, and selected trajectory verification.

It is not the original optimized production scanner.

It is not intended to reproduce the complete 80-billion-start computation efficiently.

The displayed output describes the expected successful checks rather than a new execution log.

Verification of individual record trajectories does not independently establish their extremality over the complete production interval.

## 50. Production C Implementation and Compilation

The original production computation used:

`scan_6n_over5_128_v2.c`

According to the publication, the production source can be compiled on a compatible Clang/POSIX system using:

```bash
clang -O3 -march=native -pthread -std=c11 -Wall -Wextra \
  scan_6n_over5_128_v2.c -o scan_6n_over5_128_v2
```

The production implementation uses unsigned 128-bit arithmetic support.

The exact full-range invocation is documented in the original archival README.

The production output prefix is

```text
scan_1e11
```

The archived output files retain this prefix.

Platform-dependent executable binaries are omitted from the curated archive so that reproduction proceeds from source.

The obsolete pre-v2 implementation and validation outputs using the earlier cycle classification are intentionally excluded from the curated research archive.

## 51. Reproducibility Archive

The publication describes an accompanying curated archive containing:

| Archival component | Purpose |
|---|---|
| Production C source | Original exhaustive computational implementation |
| Complete 1,000-row chunk table | Durable production outcome records |
| Per-chunk stopping and peak table | Reconstruction of finite-range extreme records |
| Cycle-detection log | Record of additional detected cycles |
| Final production summary | Full-range aggregated statistics |
| LaTeX source | Reproduction of the mathematical manuscript |
| Compiled PDF | Published research document |
| Original README | Computational instructions and file descriptions |
| SHA-256 checksums | Archival integrity verification |

The additional-cycle detection log is reported to contain only its header, consistent with zero additional detected cycles.

The production chunk totals reproduce the final basin counts.

The archived record tables reproduce the reported maximum stopping time and largest reduced peak.

The complete original archive should be obtained from the Zenodo publication record.

Companion files are not assumed to be present in this GitHub directory unless separately uploaded.

### Research Resources

| Resource | Link |
|---|---|
| Published manuscript | [PDF](Farhad_Banazadeh_Zenodo22786203_Reduced_6k_pm_1_2_over_5_Collatz_Type_Map_up_to_1e11.pdf) |
| Original archival publication | [Zenodo 22786203](https://zenodo.org/records/22786203) |
| Persistent DOI | [10.5281/zenodo.22786203](https://doi.org/10.5281/zenodo.22786203) |
| OEIS registration | [A400182](https://oeis.org/A400182) |
| Scaled-family extension | [Zenodo 22809470](https://zenodo.org/records/22809470) |
| Author GitHub profile | [FarhadBanazadeh](https://github.com/FarhadBanazadeh) |

## 52. Mathematical Status and Logical Classification

The research distinguishes exact arithmetic results, finite computational results, residue-model expectations, and unresolved global conjectures.

| Mathematical statement | Status |
|---|---|
| Definition of the reduced map | Exact |
| Four-branch correction rule | Exact |
| Arithmetic closure | Proved |
| Natural density of the reduced domain | Exact |
| Fixed point 1 | Proved |
| Fixed point 2 | Proved |
| Absence of additional positive fixed points | Elementary consequence |
| Observed period-nine cycle | Proved |
| Minimal period of the known cycle | Proved |
| General Diophantine cycle identity | Proved |
| Signed correction structure | Exact |
| Exact logarithmic cycle balance | Proved |
| Inverse-branch equation | Exact |
| Modular inverse-branch restrictions | Elementary consequence |
| Natural valuation-density model | Residue-model result |
| Expected complete valuation | 5/4 in the residue model |
| Arithmetic mean multiplier | 1 in the idealized model |
| Negative logarithmic drift | Heuristic orbit interpretation |
| Geometric typical multiplier | Approximately 0.802488366 |
| Exhaustive verification through 10¹¹ | Reported completed computation |
| Number of verified admissible starts | 80,000,000,000 |
| Additional detected cycles | 0 within the production computation |
| Unsigned 128-bit overflow events | 0 within the production computation |
| Step-limit events | 0 within the production computation |
| Maximum finite-range stopping time | 755 |
| Largest finite-range reduced peak | Reported computational record |
| Full-range basin counts | Exact reported finite totals |
| Limiting natural basin densities | Unproved |
| Global absence of additional longer cycles | Open |
| Global absence of nonconvergent trajectories | Open |
| Universal three-attractor convergence | Conjectural |
| Exact conjugacy of the scaled family | Established in the subsequent publication |

The finite computational result is not a proof of universal convergence.

The negative drift heuristic is not a substitute for deterministic arithmetic control.

The existence of the three displayed attractors is established directly.

Their global exhaustiveness remains conjectural.

## 53. Conclusion

The reduced arithmetic map

```math
\boxed{T(n)=\frac{6n+c(n)}{5^{\nu_5(6n+c(n))}}}
```

defines a deterministic residue-dependent Collatz-type dynamical system on positive integers not divisible by 5.

Its four signed affine corrections are

```math
c(n)\in\{-2,-1,1,2\}.
```

The system has two directly verified fixed points:

```math
1\to1,\qquad2\to2.
```

It also has the directly verified periodic orbit

```math
22\to26\to31\to37\to44\to53\to64\to77\to92\to22.
```

The exhaustive production computation tested

```math
80{,}000{,}000{,}000
```

admissible starting values through 10¹¹.

Every tested trajectory entered one of the three observed attractors.

The production run recorded:

- Zero additional detected cycles.
- Zero unsigned 128-bit overflow events.
- Zero step-limit events.

The full-range basin proportions were approximately:

- 51.50% for fixed point 1.
- 14.52% for fixed point 2.
- 33.98% for the observed 9-cycle.

The maximum observed stopping time was 755.

The largest observed reduced peak was

```math
18{,}774{,}256{,}269{,}070{,}896{,}812{,}821.
```

The exact periodic-orbit identities provide arithmetic constraints on hypothetical additional cycles.

The five-adic residue model predicts negative logarithmic drift, while allowing substantial transient excursions.

The subsequent scaled-family publication establishes that these base dynamics and finite verification results transfer exactly to every corresponding 6ʳ-scaled domain.

The global Three-Attractor Conjecture remains open.

A complete proof would require new deterministic arithmetic arguments beyond the finite computation and residue-model heuristic.

## 54. Citation

Banazadeh, Farhad (2026). *The Reduced 6k ± {1, 2}/5 Collatz-Type Domain with Three Observed Attractors up to 10¹¹*. Zenodo.

**DOI:** [10.5281/zenodo.22786203](https://doi.org/10.5281/zenodo.22786203)

**Related OEIS entry:** [A400182](https://oeis.org/A400182)

### BibTeX

```bibtex
@misc{Banazadeh2026ReducedThreeAttractors,
  author = {Banazadeh, Farhad},
  title = {The Reduced {$6k \pm \{1,2\}/5$}
           Collatz-Type Domain with Three
           Observed Attractors up to {$10^{11}$}},
  year = {2026},
  month = sep,
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22786203},
  url = {https://zenodo.org/records/22786203}
}
```

### Related Scaled-Family Citation

Banazadeh, Farhad (2026). *A 6ʳ-Scaled Family of the Reduced 6k ± {1, 2}/5 Collatz-Type Map with Three Observed Attractors: Exact Algebraic Conjugacy, Three-Attractor Transport, Orbit-Statistic Invariance, and Transfer of the 10¹¹ Finite Verification*. Zenodo.

**DOI:** [10.5281/zenodo.22809470](https://doi.org/10.5281/zenodo.22809470)

## 55. References

1. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *The American Mathematical Monthly*, 92(1), 3–23. [DOI: 10.1080/00029890.1985.11971528](https://doi.org/10.1080/00029890.1985.11971528).

2. Matthews, K., and Watts, A. (1985). A Markov approach to the generalized Syracuse algorithm. *Acta Arithmetica*, 45(1), 29–42. [DOI: 10.4064/aa-45-1-29-42](https://doi.org/10.4064/aa-45-1-29-42).

3. Carnielli, W. (2015). Some natural generalizations of the Collatz problem. *Applied Mathematics E-Notes*, 15, 207–215.

4. Banazadeh, F. (2026). The Reduced 6k ± {1, 2}/5 Collatz-Type Domain with Three Observed Attractors up to 10¹¹. Zenodo. [DOI: 10.5281/zenodo.22786203](https://doi.org/10.5281/zenodo.22786203).

5. Banazadeh, F. (2026). A 6ʳ-Scaled Family of the Reduced 6k ± {1, 2}/5 Collatz-Type Map with Three Observed Attractors. Zenodo. [DOI: 10.5281/zenodo.22809470](https://doi.org/10.5281/zenodo.22809470).

6. The On-Line Encyclopedia of Integer Sequences. [OEIS A400182](https://oeis.org/A400182).

## 56. Researcher Profiles

**Author:** Farhad Banazadeh

- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **DataCite Commons:** [Researcher Profile](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- **OEIS:** [A400182](https://oeis.org/A400182)
- **Original publication:** [Zenodo 22786203](https://zenodo.org/records/22786203)
- **Scaled-family extension:** [Zenodo 22809470](https://zenodo.org/records/22809470)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)

## 57. Keywords

Collatz-type maps, generalized Collatz problem, Syracuse algorithm, reduced arithmetic dynamics, 6k ± {1, 2}, residue-dependent affine maps, signed corrections, complete 5-adic reduction, 5-adic valuation, modular arithmetic, arithmetic closure, fixed points, three observed attractors, period-nine cycle, periodic orbits, Diophantine cycle identity, logarithmic cycle balance, inverse branches, predecessor trees, functional graphs, attractor basins, basin proportions, stopping times, accumulated valuations, reduced trajectory peaks, critical valuation threshold, negative logarithmic drift, geometric multiplier, arithmetic mean multiplier, transient excursions, exhaustive finite verification, 80 billion admissible starts, 10¹¹ verification, Brent cycle detection, unsigned 128-bit arithmetic, parallel computation, computational number theory, discrete dynamical systems, Three-Attractor Conjecture, scaled arithmetic families, exact algebraic conjugacy, OEIS A400182, reproducible research.

---

Original mathematical research and computational methodology by Farhad Banazadeh.

**OEIS A400182 • Three observed attractors • Two fixed points • Period-nine cycle • Complete 5-adic reduction • 80,000,000,000 verified starting states • Exhaustive verification through 10¹¹ • Computational reproducibility**
