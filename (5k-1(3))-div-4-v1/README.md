
# The Reduced (5k − 1(3))/4 Collatz-Type Domain with Two Observed Attractors — V1

[![Research](https://img.shields.io/badge/Research-Number%20Theory-purple)](https://doi.org/10.5281/zenodo.22752810)
[![Domain](https://img.shields.io/badge/Domain-Positive%20Odd%20Integers-blue)](https://doi.org/10.5281/zenodo.22752810)
[![Verification](https://img.shields.io/badge/Verification-10%5E11-brightgreen)](https://doi.org/10.5281/zenodo.22752810)
[![Verified Starts](https://img.shields.io/badge/Verified%20Starts-50%20Billion-brightgreen)](https://doi.org/10.5281/zenodo.22752810)
[![Attractors](https://img.shields.io/badge/Observed%20Attractors-2-orange)](https://doi.org/10.5281/zenodo.22752810)
[![Additional Cycles](https://img.shields.io/badge/Additional%20Observed%20Cycles-0-green)](https://doi.org/10.5281/zenodo.22752810)
[![Overflow Events](https://img.shields.io/badge/128--bit%20Overflow%20Events-0-green)](https://doi.org/10.5281/zenodo.22752810)
[![Global Convergence](https://img.shields.io/badge/Global%20Convergence-Open-yellow)](https://doi.org/10.5281/zenodo.22752810)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22752810.svg)](https://doi.org/10.5281/zenodo.22752810)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39?logo=orcid)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-181717?logo=github)](https://github.com/FarhadBanazadeh)

## Publication

**The Reduced 5k − 1(3)/4 Collatz-Type Domain with Two Observed Attractors**

**Algebraic Structure, Basin Statistics, Probabilistic Contraction, and Exhaustive Verification up to 10¹¹**

- **Author:** [Farhad Banazadeh](https://orcid.org/0009-0004-7023-0298)
- **Affiliation:** Independent Researcher
- **Manuscript date:** September 14, 2026
- **Version:** V1
- **Research fields:** Number Theory, Computational Mathematics, Arithmetic Dynamics, and Discrete Dynamical Systems
- **Zenodo record:** [22752810](https://zenodo.org/records/22752810)
- **DOI:** [10.5281/zenodo.22752810](https://doi.org/10.5281/zenodo.22752810)
- **Related additive domain:** [10.5281/zenodo.22726453](https://doi.org/10.5281/zenodo.22726453)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)

---

## 1. Research Overview

This research investigates a deterministic residue-dependent Collatz-type dynamical system on the positive odd integers.

The system is denoted by the reduced (5k − 1(3))/4 domain.

Its defining operation consists of multiplying the current odd state by five, subtracting either one or three according to its residue modulo four, and removing every factor of two from the resulting positive integer.

The subtraction is not an arbitrary choice.

It is uniquely determined by the residue class of the current state.

The reduced map possesses two explicitly verified fixed-point attractors:

$$
1\to1,\qquad 3\to3.
$$

An exhaustive multithreaded computation tested every positive odd starting value strictly below 10¹¹.

The total number of tested starting values was

$$
50{,}000{,}000{,}000.
$$

Every tested trajectory entered one of the two displayed fixed points.

No additional terminal cycle and no unsigned 128-bit overflow event were detected.

The principal contributions of the research include:

- Exact definition of the residue-dependent subtractive map.
- Arithmetic closure on the positive odd integers.
- Complete two-adic reduction.
- Explicit verification of two fixed-point attractors.
- Exact Diophantine identity for every positive periodic orbit.
- Strict necessary valuation inequality for periodic orbits.
- Exact inverse-branch formulas.
- Modular classification of inverse exponents.
- Arithmetic predecessor forests rooted at the two fixed points.
- Natural two-adic valuation distribution.
- Negative logarithmic drift in the uniform residue model.
- Analysis of transient expansion and contraction.
- Exhaustive verification of fifty billion odd starting values.
- Exact finite basin counts and proportions.
- Terminal stopping-time records.
- First-lower stopping-time records.
- Reduced odd peak records.
- Raw affine numerator records.
- Accumulated two-adic valuation records.
- Reproducible computational methodology.
- Formulation of the global Two-Attractor Conjecture.

The finite computational results do not constitute a proof of unrestricted global convergence.

## 2. Definition of the Arithmetic Domain

Let the positive odd state space be

$$
\mathcal{D}=\{1,3,5,7,9,11,\ldots\}.
$$

Every admissible state belongs to exactly one of the two residue classes

$$
x\equiv1\pmod4
$$

or

$$
x\equiv3\pmod4.
$$

The map is defined exclusively on positive odd integers.

Even positive integers are not independent states of the reduced dynamical system.

The natural density of the admissible domain among all positive integers is

$$
d(\mathcal{D})=\frac12.
$$

The number of positive odd integers strictly below 10¹¹ is exactly

$$
\frac{10^{11}}2=5\cdot10^{10}.
$$

## 3. Residue-Dependent Subtraction Rule

Define the correction function r(x) by the following deterministic rule:

| Residue of x modulo 4 | Correction r(x) | Affine numerator |
|---:|---:|---|
| 1 | 1 | 5x − 1 |
| 3 | 3 | 5x − 3 |

The correction function satisfies

$$
r(x)\in\{1,3\}.
$$

It can also be expressed as the least positive residue of x modulo four:

$$
r(x)=x\bmod4.
$$

The affine numerator is defined by

$$
N(x)=5x-r(x).
$$

Thus every step uses a subtractive affine transformation.

This distinguishes the present domain from additive and mixed-sign Collatz-type systems.

## 4. First-Compression Map

Before complete two-adic reduction, define

$$
G(x)=\frac{5x-r(x)}4.
$$

The two branches are

| Residue class | First-compression expression |
|---|---|
| x ≡ 1 mod 4 | (5x − 1)/4 |
| x ≡ 3 mod 4 | (5x − 3)/4 |

Writing the state as

$$
x=4m+r(x)
$$

gives

$$
G(x)=5m+r(x).
$$

The first-compression value is always a positive integer.

However, it is not necessarily odd.

Any remaining factors of two must therefore be removed.

## 5. Complete Two-Adic Reduction

For a positive integer n, define its two-adic valuation by

$$
\nu_2(n)=\max\{a\geq0:2^a\mid n\}.
$$

The complete odd-part reduction is

$$
R_2(n)=\frac{n}{2^{\nu_2(n)}}.
$$

The reduced Collatz-type map is

$$
\boxed{T(x)=\frac{5x-r(x)}{2^{\nu_2(5x-r(x))}}}
$$

Equivalently,

$$
T(x)=R_2(N(x)).
$$

Using the first-compression map,

$$
T(x)=R_2(G(x)).
$$

The complete valuation includes the two mandatory factors of two removed by the initial division by four.

Every additional factor of two is also removed.

Each application of T is counted as one accelerated or reduced iteration.

## 6. Arithmetic Closure

**Proposition — Closure on positive odd integers.**

For every admissible state x,

$$
\nu_2(N(x))\geq2.
$$

Consequently,

$$
T(\mathcal{D})\subseteq\mathcal{D}.
$$

**Proof.**

If

$$
x=4m+1,
$$

then

$$
N(x)=5(4m+1)-1=4(5m+1).
$$

If

$$
x=4m+3,
$$

then

$$
N(x)=5(4m+3)-3=4(5m+3).
$$

In both cases, the affine numerator is a positive multiple of four.

Therefore,

$$
4\mid N(x).
$$

Removing all factors of two leaves a positive odd integer.

This proves arithmetic closure.

Every forward trajectory remains within the positive odd state space.

## 7. Elementary Map Examples

The following table illustrates the exact reduced operation.

| Starting state x | Correction | Affine numerator | Complete valuation | Next odd state |
|---:|---:|---:|---:|---:|
| 1 | 1 | 4 | 2 | 1 |
| 3 | 3 | 12 | 2 | 3 |
| 5 | 1 | 24 | 3 | 3 |
| 7 | 3 | 32 | 5 | 1 |
| 9 | 1 | 44 | 2 | 11 |
| 11 | 3 | 52 | 2 | 13 |
| 13 | 1 | 64 | 6 | 1 |
| 15 | 3 | 72 | 3 | 9 |
| 17 | 1 | 84 | 2 | 21 |
| 19 | 3 | 92 | 2 | 23 |
| 21 | 1 | 104 | 3 | 13 |
| 23 | 3 | 112 | 4 | 7 |
| 25 | 1 | 124 | 2 | 31 |
| 27 | 3 | 132 | 2 | 33 |
| 29 | 1 | 144 | 4 | 9 |
| 31 | 3 | 152 | 3 | 19 |

The reduced map can produce both increasing and decreasing transitions.

Its long-term behavior cannot be determined solely from the direction of an individual step.

## 8. The Two Fixed-Point Attractors

The first fixed point is

$$
T(1)=1.
$$

Indeed,

$$
5\cdot1-1=4=2^2\cdot1.
$$

The second fixed point is

$$
T(3)=3.
$$

Indeed,

$$
5\cdot3-3=12=2^2\cdot3.
$$

Therefore, the two displayed periodic attractors are

$$
C_1=\{1\},\qquad C_3=\{3\}.
$$

Both attractors have minimal period one.

Their complete two-adic valuations are equal to two.

Their correction values are one and three, respectively.

| Attractor | Minimal period | Correction | Complete valuation |
|---|---:|---:|---:|
| 1 | 1 | 1 | 2 |
| 3 | 1 | 3 | 2 |

## 9. Uniqueness of the Fixed Points

The following is an elementary additional consequence of the map definition.

Suppose x is a positive odd fixed point.

Then

$$
T(x)=x.
$$

For some integer a of at least two,

$$
2^a x=5x-r(x).
$$

Rearranging gives

$$
(5-2^a)x=r(x).
$$

The right-hand side is positive.

Since x is positive,

$$
5-2^a>0.
$$

Together with a being at least two, this forces

$$
a=2.
$$

Hence,

$$
x=r(x).
$$

Because the correction belongs to the set consisting of one and three, the only possibilities are

$$
x=1
$$

and

$$
x=3.
$$

Both have already been verified directly.

Thus 1 and 3 are the only positive fixed points of the reduced map.

This proves uniqueness among period-one orbits.

It does not exclude periodic orbits of greater length.

## 10. Explicit Complete Trajectories

Every arrow below represents one fully reduced iteration.

### Trajectories captured by 1

$$
7\to1.
$$

$$
9\to11\to13\to1.
$$

$$
31\to19\to23\to7\to1.
$$

$$
255\to159\to99\to123\to153\to191\to119\to37\to23\to7\to1.
$$

### Trajectories captured by 3

$$
5\to3.
$$

$$
27\to33\to41\to51\to63\to39\to3.
$$

$$
85\to53\to33\to41\to51\to63\to39\to3.
$$

$$
111\to69\to43\to53\to33\to41\to51\to63\to39\to3.
$$

These examples are taken from the numerical trajectories presented in the manuscript.

They illustrate both basins of attraction and several different transient lengths.

## 11. Statistics of the Example Trajectories

| Starting value | Terminal attractor | Terminal stopping time | Reduced odd peak |
|---:|---:|---:|---:|
| 5 | 3 | 1 | 5 |
| 7 | 1 | 1 | 7 |
| 9 | 1 | 3 | 13 |
| 27 | 3 | 6 | 63 |
| 31 | 1 | 4 | 31 |
| 85 | 3 | 7 | 85 |
| 111 | 3 | 9 | 111 |
| 255 | 1 | 10 | 255 |

The peak includes the initial state.

The stopping time counts reduced iterations through the first arrival at either fixed point.

The examples demonstrate that different initial states can merge into the same forward trajectory.

Once two trajectories reach the same state, their subsequent forward dynamics are identical.

## 12. Exact Affine Orbit Recurrence

Consider a finite trajectory

$$
x_0,x_1,\ldots,x_m.
$$

Define the correction and valuation at iteration i by

$$
r_i=r(x_i)
$$

and

$$
a_i=\nu_2(5x_i-r_i).
$$

The exact recurrence is

$$
2^{a_i}x_{i+1}=5x_i-r_i.
$$

Define the accumulated valuation

$$
A_m=\sum_{i=0}^{m-1}a_i.
$$

Define the partial valuation sums by

$$
S_j=\sum_{i=0}^{j-1}a_i,\qquad S_0=0.
$$

Successive substitution gives the exact finite-orbit identity

$$
2^{A_m}x_m=5^m x_0-\sum_{j=0}^{m-1}5^{m-1-j}r_j2^{S_j}.
$$

Every term in the correction sum is positive.

Consequently, for a nonempty trajectory segment,

$$
2^{A_m}x_m\lt5^m x_0.
$$

Equivalently,

$$
\frac{x_m}{x_0}\lt\frac{5^m}{2^{A_m}}.
$$

This inequality provides a deterministic upper bound for the growth of a finite trajectory in terms of its accumulated valuation.

## 13. Exact Diophantine Cycle Identity

**Proposition — Periodic-orbit identity.**

Suppose a positive periodic orbit has length L.

Then

$$
x_L=x_0.
$$

Define

$$
A=\sum_{i=0}^{L-1}a_i.
$$

Applying the finite-orbit identity over one complete period gives

$$
2^A x_0=5^L x_0-\sum_{j=0}^{L-1}5^{L-1-j}r_j2^{S_j}.
$$

Rearranging yields

$$
\boxed{(5^L-2^A)x_0=\sum_{j=0}^{L-1}5^{L-1-j}r_j2^{S_j}}
$$

Equivalently,

$$
x_0=\frac{\sum_{j=0}^{L-1}5^{L-1-j}r_j2^{S_j}}{5^L-2^A}.
$$

This identity is exact.

It applies to every positive periodic orbit of the reduced subtractive map.

A hypothetical additional cycle must satisfy this Diophantine equation together with all forward residue and valuation conditions.

## 14. Strict Necessary Cycle Inequality

Every term on the right-hand side of the cycle identity is positive.

Because the starting state is also positive,

$$
5^L-2^A>0.
$$

Therefore,

$$
\boxed{5^L>2^A}
$$

Taking logarithms gives

$$
L\log5>A\log2.
$$

Consequently,

$$
\boxed{\frac AL\lt\log_2 5}
$$

Numerically,

$$
\log_2 5\approx2.3219280949.
$$

Every reduced step removes at least two factors of two.

Thus every positive periodic orbit must satisfy

$$
2\leq\frac AL\lt2.3219280949\ldots
$$

The strict direction of this inequality is characteristic of the subtractive affine correction.

It is a necessary condition, not a sufficient condition for periodicity.

## 15. Additional Valuation Restrictions on Cycles

Write each complete valuation as

$$
a_i=2+b_i,\qquad b_i\geq0.
$$

Then

$$
A=2L+\sum_{i=0}^{L-1}b_i.
$$

The strict cycle inequality implies

$$
\frac1L\sum_{i=0}^{L-1}b_i\lt\log_2 5-2.
$$

Numerically,

$$
\log_2 5-2\approx0.3219280949.
$$

Thus the average number of additional factors of two beyond the mandatory two must be strictly below approximately 0.321928 for any positive periodic orbit.

In particular, let H denote the number of steps in a period whose complete valuation is at least three.

Then

$$
H\leq A-2L.
$$

Therefore,

$$
\frac HL\lt0.3219280949\ldots
$$

This elementary consequence shows that a positive cycle must have a valuation profile strongly biased toward the minimum valuation of two.

It does not independently exclude additional cycles.

## 16. Verification of the Fixed-Point Cycle Equations

### Fixed point 1

For the fixed point 1,

$$
L=1,\qquad A=2,\qquad r_0=1.
$$

The cycle equation becomes

$$
(5-4)x_0=1.
$$

Therefore,

$$
x_0=1.
$$

### Fixed point 3

For the fixed point 3,

$$
L=1,\qquad A=2,\qquad r_0=3.
$$

The cycle equation becomes

$$
(5-4)x_0=3.
$$

Therefore,

$$
x_0=3.
$$

Both fixed points satisfy the general Diophantine identity exactly.

Their mean valuation is

$$
\frac AL=2.
$$

This satisfies the strict necessary cycle inequality.

## 17. Arithmetic Conditions for Candidate Cycles

The Diophantine identity alone does not guarantee that a candidate sequence defines an admissible periodic orbit.

A valid positive periodic orbit must satisfy all of the following:

- Every state is a positive odd integer.
- Every correction belongs to the set consisting of one and three.
- Each correction agrees with the corresponding state modulo four.
- Every complete valuation is at least two.
- Every specified valuation equals the exact two-adic valuation of the corresponding affine numerator.
- Every intermediate state is integral.
- The strict inequality between the powers of five and two holds.
- The trajectory closes after the proposed period.

If a proposed period is claimed to be minimal, no smaller positive period may close the same orbit.

These restrictions must be enforced simultaneously.

## 18. Natural Two-Adic Valuation Distribution

The branch rule guarantees

$$
a=\nu_2(N(x))\geq2.
$$

Within either odd residue class modulo four, each additional factor of two imposes one further binary congruence condition.

Under the natural uniform two-adic residue model,

$$
\boxed{\Pr(a=k)=2^{-(k-1)},\qquad k\geq2}
$$

The corresponding tail distribution is

$$
\Pr(a\geq k)=2^{-(k-2)},\qquad k\geq2.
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

The probabilities sum to one:

$$
\sum_{k=2}^{\infty}2^{-(k-1)}=1.
$$

This is an exact residue-distribution result.

It does not establish independence of successive valuations along deterministic trajectories.

## 19. Expected Complete and Additional Valuations

The expected complete valuation is

$$
\mathbb{E}[a]=\sum_{k=2}^{\infty}k2^{-(k-1)}.
$$

Evaluating the series gives

$$
\boxed{\mathbb{E}[a]=3}
$$

The expected additional valuation after the mandatory division by four is

$$
\mathbb{E}[a-2]=1.
$$

Thus the natural residue model predicts an average of three removed factors of two per reduced step.

The corresponding valuation variance, obtained from the geometric distribution, is

$$
\mathrm{Var}(a)=2.
$$

These are residue-model quantities.

They are not assertions about the exact long-term valuation average of every individual orbit.

## 20. Exact One-Step Growth Multiplier

The exact reduced one-step ratio is

$$
\frac{T(x)}x=\frac{5-r(x)/x}{2^a}.
$$

For large states, the subtractive correction becomes small relative to the principal multiplicative term.

Therefore,

$$
\frac{T(x)}x\approx\frac5{2^a}.
$$

The principal multipliers are:

| Complete valuation | Principal multiplier | Approximate value |
|---:|---:|---:|
| 2 | 5/4 | 1.25 |
| 3 | 5/8 | 0.625 |
| 4 | 5/16 | 0.3125 |
| 5 | 5/32 | 0.15625 |
| 6 | 5/64 | 0.078125 |
| 7 | 5/128 | 0.0390625 |

The exact multiplier is always strictly smaller than the corresponding principal multiplier because the correction is subtractive.

## 21. Expansion and Contraction Regimes

When the complete valuation equals two,

$$
T(x)=\frac{5x-r(x)}4.
$$

Subtracting the initial state gives

$$
T(x)-x=\frac{x-r(x)}4.
$$

For every admissible state greater than three, the right-hand side is positive.

Therefore, a valuation-two step strictly expands every non-fixed admissible state.

At the fixed points 1 and 3, the same expression equals zero.

When the complete valuation is at least three,

$$
\frac{T(x)}x\lt\frac58.
$$

Thus every such step strictly contracts the current state.

Under the natural residue model,

$$
\Pr(a=2)=\frac12
$$

and

$$
\Pr(a\geq3)=\frac12.
$$

Approximately half of the residue mass lies in the weak expanding regime, while the other half lies in the contracting regime.

The contraction factors are substantially stronger than the principal expansion factor.

## 22. Arithmetic Mean Multiplier

Define the idealized principal multiplier by

$$
M=\frac5{2^a}.
$$

Its arithmetic expectation is

$$
\mathbb{E}[M]=\sum_{k=2}^{\infty}\frac5{2^k}2^{-(k-1)}.
$$

Evaluating the geometric series gives

$$
\boxed{\mathbb{E}[M]=\frac56}
$$

Numerically,

$$
\frac56\approx0.8333333333.
$$

This arithmetic mean is below one.

However, the expected arithmetic multiplier is not the same quantity as the typical multiplicative behavior inferred from logarithmic increments.

## 23. Negative Logarithmic Drift

The exact logarithmic increment is

$$
\log\frac{T(x)}x=\log5-a\log2+\log\left(1-\frac{r(x)}{5x}\right).
$$

The finite-state correction is strictly negative.

For large states,

$$
\log\frac{T(x)}x\approx\log5-a\log2.
$$

Using the natural residue-model expectation,

$$
\mathbb{E}[a]=3,
$$

gives

$$
\mathbb{E}[\Delta\log]\approx\log5-3\log2.
$$

Therefore,

$$
\boxed{\mathbb{E}[\Delta\log]\approx\log(5/8)}
$$

Numerically,

$$
\log(5/8)\approx-0.4700036292.
$$

The negative logarithmic drift supports a heuristic tendency toward contraction at large scales.

It does not prove that every deterministic orbit eventually reaches a fixed point.

## 24. Geometric Typical Multiplier

The geometric mean of the idealized principal multiplier is

$$
\exp(\mathbb{E}[\log M])=\frac58.
$$

Numerically,

$$
\frac58=0.625.
$$

The distinction between the arithmetic and geometric model quantities is important.

| Model quantity | Exact value | Approximate value |
|---|---:|---:|
| Mean complete valuation | 3 | 3.0000000000 |
| Mean additional valuation | 1 | 1.0000000000 |
| Valuation variance | 2 | 2.0000000000 |
| Arithmetic mean multiplier | 5/6 | 0.8333333333 |
| Geometric mean multiplier | 5/8 | 0.6250000000 |
| Mean logarithmic increment | log(5/8) | −0.4700036292 |

Both multiplier statistics indicate contraction within the idealized residue model.

Neither is a deterministic global convergence theorem.

## 25. Critical Average Valuation

For a trajectory segment of length m, define

$$
A_m=\sum_{i=0}^{m-1}a_i.
$$

The principal multiplicative contribution is

$$
\frac{5^m}{2^{A_m}}.
$$

The critical average valuation is

$$
a_{\mathrm{crit}}=\log_2 5.
$$

Numerically,

$$
a_{\mathrm{crit}}\approx2.3219280949.
$$

The natural residue-model expectation exceeds the critical threshold by

$$
3-\log_2 5\approx0.6780719051.
$$

For the exact subtractive map, the finite-orbit inequality gives a sufficient condition for descent:

$$
A_m\geq m\log_2 5
$$

implies

$$
x_m\lt x_0.
$$

The negative affine correction strengthens the principal contraction.

The unresolved issue is whether every noncaptured trajectory must eventually accumulate a sufficiently large valuation average.

## 26. Exact Logarithmic Orbit Identity

For each reduced step,

$$
\frac{x_{i+1}}{x_i}=\frac5{2^{a_i}}\left(1-\frac{r_i}{5x_i}\right).
$$

Multiplying over a finite trajectory segment gives

$$
\frac{x_m}{x_0}=\frac{5^m}{2^{A_m}}\prod_{i=0}^{m-1}\left(1-\frac{r_i}{5x_i}\right).
$$

Taking logarithms yields

$$
\log\frac{x_m}{x_0}=m\log5-A_m\log2+\sum_{i=0}^{m-1}\log\left(1-\frac{r_i}{5x_i}\right).
$$

This identity is exact.

Every correction term in the sum is negative.

The total logarithmic change is determined jointly by the accumulated valuation and the finite-state subtractive corrections.

## 27. Exact Periodic-Orbit Logarithmic Balance

For a periodic orbit of length L,

$$
x_L=x_0.
$$

Therefore,

$$
0=L\log5-A\log2+\sum_{i=0}^{L-1}\log\left(1-\frac{r_i}{5x_i}\right).
$$

Rearranging gives

$$
\frac AL=\log_2 5+\frac1{L\log2}\sum_{i=0}^{L-1}\log\left(1-\frac{r_i}{5x_i}\right).
$$

Every logarithmic correction is negative.

Consequently,

$$
\frac AL\lt\log_2 5.
$$

This independently recovers the strict necessary inequality obtained from the Diophantine cycle identity.

A hypothetical positive cycle at large state magnitudes would require an average valuation close to the critical threshold from below.

It would also need to satisfy the exact integrality and branch constraints.

## 28. Why Large Transient Excursions Remain Possible

Negative typical logarithmic drift does not imply monotonic descent.

A block of q consecutive valuation-two steps has a principal multiplicative contribution

$$
\left(\frac54\right)^q.
$$

Under an idealized independent residue model, the probability of such a block is approximately

$$
2^{-q}.
$$

Actual deterministic valuation sequences need not be independent.

More general expansion blocks can occur when the accumulated valuation is temporarily too small relative to the number of iterations.

Consequently, a trajectory can reach a very large peak before eventually contracting toward a fixed point.

The exhaustive computation observed a reduced odd peak exceeding

$$
3\cdot10^{14}
$$

despite every tested starting value being below 10¹¹.

This demonstrates the coexistence of substantial transient growth and eventual capture throughout the verified finite interval.

## 29. Exact Inverse Branches

Suppose an admissible odd state x maps to an odd target y.

Then

$$
T(x)=y.
$$

For some complete valuation a of at least two,

$$
2^a y=5x-r(x).
$$

Solving for the predecessor gives

$$
x=\frac{2^a y+r(x)}5.
$$

The two possible inverse formulas are

$$
\boxed{x=\frac{2^a y+1}{5}}
$$

and

$$
\boxed{x=\frac{2^a y+3}{5}}
$$

where a is an integer satisfying

$$
a\geq2.
$$

The first formula corresponds to the correction-one branch.

The second corresponds to the correction-three branch.

The inverse map is multivalued because a target may possess infinitely many admissible predecessors.

## 30. Necessary and Sufficient Inverse Congruences

For the correction-one branch, integrality requires

$$
2^a y+1\equiv0\pmod5.
$$

Equivalently,

$$
2^a y\equiv4\pmod5.
$$

For the correction-three branch, integrality requires

$$
2^a y+3\equiv0\pmod5.
$$

Equivalently,

$$
2^a y\equiv2\pmod5.
$$

These congruences are sufficient for admissibility when y is positive and odd and a is at least two.

Indeed, the resulting predecessor is positive and odd.

Since the power of two is divisible by four and five is congruent to one modulo four, the predecessor satisfies

$$
x\equiv r\pmod4.
$$

Furthermore,

$$
5x-r=2^a y.
$$

Because y is odd, the complete two-adic valuation is exactly a.

Thus the resulting predecessor maps to y under the specified branch.

## 31. Periodic Inverse-Exponent Arithmetic

The multiplicative order of two modulo five is four:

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

The inverse exponent classes are therefore:

| Target y modulo 5 | Correction 1: a modulo 4 | Correction 3: a modulo 4 |
|---:|---:|---:|
| 0 | None | None |
| 1 | 2 | 1 |
| 2 | 1 | 0 |
| 3 | 3 | 2 |
| 4 | 0 | 3 |

Only exponents of at least two are permitted.

For example, an exponent class congruent to one modulo four begins with exponent five, not exponent one.

The admissible inverse exponent classes depend only on the target residue modulo five.

## 32. States with No Predecessors

Suppose an odd target y is divisible by five.

Then for every nonnegative exponent a,

$$
2^a y\equiv0\pmod5.
$$

Neither inverse congruence can hold.

Therefore, y has no predecessor under T.

Equivalently, every output of the reduced map is coprime to five.

Indeed,

$$
N(x)=5x-r(x)
$$

is never divisible by five because the correction is either one or three.

Removing powers of two cannot introduce a factor of five.

Thus

$$
5\nmid T(x).
$$

Conversely, every positive odd target not divisible by five has infinitely many predecessors, obtained from the admissible exponent classes modulo four.

Consequently, the exact image of the reduced map is

$$
T(\mathcal{D})=\{y\in\mathcal{D}:5\nmid y\}.
$$

Odd multiples of five remain valid starting states, but they cannot occur as the output of a reduced step.

## 33. Predecessors of the Fixed Point 1

For target y equal to one, the correction-one inverse branch requires

$$
a\equiv2\pmod4.
$$

The correction-three inverse branch requires

$$
a\equiv1\pmod4.
$$

The first admissible predecessors include:

| Correction | Complete valuation | Predecessor |
|---:|---:|---:|
| 1 | 2 | 1 |
| 3 | 5 | 7 |
| 1 | 6 | 13 |
| 3 | 9 | 103 |
| 1 | 10 | 205 |
| 3 | 13 | 1639 |
| 1 | 14 | 3277 |

Each listed predecessor maps directly to one.

The first row represents the fixed-point self-loop.

The remaining rows provide direct entry states into the basin of one.

## 34. Predecessors of the Fixed Point 3

For target y equal to three, the correction-one inverse branch requires

$$
a\equiv3\pmod4.
$$

The correction-three inverse branch requires

$$
a\equiv2\pmod4.
$$

The first admissible predecessors include:

| Correction | Complete valuation | Predecessor |
|---:|---:|---:|
| 3 | 2 | 3 |
| 1 | 3 | 5 |
| 3 | 6 | 39 |
| 1 | 7 | 77 |
| 3 | 10 | 615 |
| 1 | 11 | 1229 |
| 3 | 14 | 9831 |

Each listed predecessor maps directly to three.

The first row represents the fixed-point self-loop.

The remaining rows provide direct entry states into the basin of three.

## 35. Arithmetic Inverse Forests

Define the predecessor set of an admissible target y by

$$
P(y)=\{x\in\mathcal{D}:T(x)=y\}.
$$

Repeated application of the inverse formulas generates the complete predecessor structure of each target.

For the fixed point one, an example inverse path is

$$
1\leftarrow13\leftarrow11\leftarrow9.
$$

For the fixed point three, an example inverse path is

$$
3\leftarrow39\leftarrow63\leftarrow51\leftarrow41\leftarrow33\leftarrow27.
$$

After excluding the fixed-point self-loops, the captured states form rooted inverse structures associated with the two fixed points.

Every state in either inverse structure reaches its corresponding root under deterministic forward iteration.

The inverse structures of the two fixed points cannot overlap.

An overlapping state would have to reach both distinct fixed points under the same deterministic map, which is impossible.

## 36. Definition of the Two Basins

Define the basin of the fixed point one by

$$
B_1=\{x\in\mathcal{D}:\exists j\geq0,\ T^j(x)=1\}.
$$

Define the basin of the fixed point three by

$$
B_3=\{x\in\mathcal{D}:\exists j\geq0,\ T^j(x)=3\}.
$$

Because both terminal states are fixed points,

$$
B_1\cap B_3=\varnothing.
$$

The global Two-Attractor Conjecture asserts

$$
B_1\cup B_3=\mathcal{D}.
$$

The exhaustive finite computation establishes the corresponding covering property for every tested positive odd starting value below 10¹¹.

The covering property over the complete infinite domain remains unproved.

## 37. Weighted Inverse-Branch Model

The natural residue-model weight associated with a complete valuation a is

$$
w(a)=2^{-(a-1)},\qquad a\geq2.
$$

For an admissible inverse exponent class modulo four, let s denote its first permitted exponent.

The total formal weight of that class is

$$
W_s=\sum_{m=0}^{\infty}2^{-(s+4m-1)}.
$$

Evaluating the geometric series gives

$$
\boxed{W_s=\frac{2^{-(s-1)}}{1-2^{-4}}}
$$

The four possible initial exponent values are two, three, four, and five.

| First admissible exponent s | Formal incoming weight |
|---:|---:|
| 2 | 8/15 |
| 3 | 4/15 |
| 4 | 2/15 |
| 5 | 1/15 |

These weights provide an idealized transfer-of-mass model on residue classes and inverse branches.

They are not established probabilities of eventual capture by the two fixed points.

## 38. Probabilistic Interpretation of the Basin Asymmetry

The two fixed points have different inverse residue configurations.

Consequently, their incoming weighted predecessor structures need not have identical statistical behavior.

The formal direct incoming weights at the fixed point one are

$$
W_2+W_5=\frac35.
$$

At the fixed point three, they are

$$
W_2+W_3=\frac45.
$$

These local weights do not directly determine the global basin proportions.

Recursive inverse branching, the distribution of residues at greater depths, self-loops, and arithmetic correlations must also be considered.

The weighted inverse-forest framework provides a mechanism for understanding why the observed basin split is not necessarily one-half versus one-half.

It does not establish the exact limiting basin densities.

## 39. Terminal Stopping Time

Define the displayed attractor set by

$$
\mathcal{A}=\{1,3\}.
$$

For a captured starting value x, define its terminal stopping time by

$$
\tau(x)=\min\{j\geq0:T^j(x)\in\mathcal{A}\}.
$$

The terminal stopping time counts reduced iterations through the first arrival at either fixed point.

In particular,

$$
\tau(1)=\tau(3)=0.
$$

The production scanner additionally monitors other detected cycles and arithmetic boundary events.

Because no such events occurred in the reported full computation, every tested trajectory terminated at one of the two displayed fixed points.

The maximum reported terminal stopping time was

$$
\boxed{\tau_{\max}=192}
$$

## 40. First-Lower Stopping Time

The first-lower stopping time is distinct from the terminal stopping time.

For a starting state possessing a strict first descent, define

$$
\sigma(x)=\min\{j\geq1:T^j(x)\lt x\}.
$$

The corresponding first-lower state is

$$
L(x)=T^{\sigma(x)}(x).
$$

The fixed points themselves have no strict first descent.

Every captured starting value greater than three necessarily has a strict first descent.

The maximum reported first-lower stopping time over the full verified interval was

$$
\boxed{\sigma_{\max}=102}
$$

The corresponding starting value was

$$
x_0=25{,}450{,}479{,}209.
$$

## 41. Reduced Odd Peak

For a captured trajectory, define its reduced odd peak by

$$
P(x)=\max_{0\leq j\leq\tau(x)}T^j(x).
$$

The initial state is included in this maximum.

The peak measures the largest odd state reached before or at terminal capture.

The maximum reduced odd peak reported in the full production computation was

$$
\boxed{P_{\max}=303{,}776{,}985{,}040{,}453}
$$

It occurred on the trajectory beginning at

$$
x_0=62{,}483{,}301{,}665.
$$

The peak was attained at accelerated iteration

$$
j=66.
$$

This record demonstrates substantial transient amplification.

## 42. Raw Affine Numerator Peak

For a captured trajectory requiring at least one reduced step, define its raw affine peak by

$$
Q(x)=\max_{0\leq j\lt\tau(x)}N(T^j(x)).
$$

The raw affine numerator is measured before complete two-adic reduction.

It must be distinguished from the reduced odd peak.

The largest raw affine numerator reported in the production scan was

$$
\boxed{Q_{\max}=1{,}518{,}884{,}925{,}202{,}264}
$$

It occurred on the same trajectory beginning at

$$
x_0=62{,}483{,}301{,}665.
$$

The raw peak occurred at raw step 67.

The two peak records are related by the affine transformation of the maximum reduced odd state:

$$
5\cdot303{,}776{,}985{,}040{,}453-1
$$

$$
=1{,}518{,}884{,}925{,}202{,}264.
$$

## 43. Accumulated Two-Adic Valuation

For a captured trajectory, define the accumulated valuation by

$$
V(x)=\sum_{i=0}^{\tau(x)-1}a_i.
$$

This quantity counts every individual factor of two removed during the complete reduced trajectory.

It differs from the number of accelerated iterations.

The maximum accumulated valuation reported in the production scan was

$$
\boxed{V_{\max}=482}
$$

It occurred at the same starting value that attained the maximum terminal stopping time:

$$
x_0=86{,}568{,}413{,}515.
$$

For this trajectory, the average complete valuation is

$$
\frac{482}{192}=\frac{241}{96}.
$$

The accumulated valuation and accelerated stopping time measure different aspects of the trajectory.

## 44. Computational Methodology

The exhaustive production computation used a multithreaded C implementation with POSIX threads.

The arithmetic and execution configuration reported in the manuscript was:

| Component | Configuration |
|---|---|
| Programming language | C |
| Threading framework | POSIX threads |
| Logical processors reported | 4 |
| Production worker threads | 4 |
| Starting indices | Unsigned 64-bit integers |
| Counters | Unsigned 64-bit integers |
| Orbit states | Unsigned 128-bit integers |
| Affine numerators | Unsigned 128-bit integers |
| Cycle detection | Brent's constant-memory method |
| Search strategy | Deterministic exhaustive enumeration |
| Number of production chunks | 1,000 |
| Odd starts per chunk | 50,000,000 |
| Checkpoint mechanism | Tab-separated durable chunk records |

Every positive odd starting value below the selected cutoff was processed.

No random sampling was used.

Each accelerated step formed the exact affine numerator and removed every factor of two.

The scanner recorded terminal stopping times, first-lower stopping times, reduced peaks, raw affine peaks, accumulated valuations, cycle events, and arithmetic boundary events.

## 45. Overflow Protection and Cycle Detection

The production implementation uses unsigned 128-bit arithmetic for trajectory states and affine numerators.

A multiplication guard is evaluated before forming the affine numerator.

This prevents silent arithmetic wraparound.

The scanner also integrates Brent's constant-memory cycle-detection method.

The reported production results were:

| Event category | Count |
|---|---:|
| Additional detected terminal cycles | 0 |
| Unsigned 128-bit overflow events | 0 |
| Starts outside the two reported basin classifications | 0 |

These zero counts apply to the reported finite production computation.

They do not guarantee that every trajectory starting outside the verified interval remains within unsigned 128-bit arithmetic.

The manuscript also identifies persistent recording of complete pre-overflow states as a possible future improvement.

## 46. Exact Counting of the Verified Domain

Let X be a positive integer cutoff.

Define the counting function

$$
A(X)=\left|\{x\in\mathcal{D}:x\lt X\}\right|.
$$

For positive integer X,

$$
A(X)=\left\lfloor\frac X2\right\rfloor.
$$

At the production cutoff,

$$
A(10^{11})=50{,}000{,}000{,}000.
$$

The first tested odd starting value was one.

The final tested odd starting value was

$$
99{,}999{,}999{,}999.
$$

The production chunk structure satisfies

$$
1000\cdot50{,}000{,}000=50{,}000{,}000{,}000.
$$

Thus the reported number of completed chunks agrees exactly with the requested number of admissible starting values.

## 47. Exhaustive Verification Across Multiple Cutoffs

The manuscript reports the following deterministic finite verification results.

| Exclusive upper bound | Odd starting values | Basin of 1 | Basin of 3 | Other cycles |
|---:|---:|---:|---:|---:|
| 10⁶ | 500,000 | 64.681400% | 35.318600% | 0 |
| 10⁸ | 50,000,000 | 64.728380% | 35.271620% | 0 |
| 10⁹ | 500,000,000 | 64.6527242% | 35.3472758% | 0 |
| 10¹⁰ | 5,000,000,000 | 64.61831082% | 35.38168918% | 0 |
| 10¹¹ | 50,000,000,000 | 64.637819974% | 35.362180026% | 0 |

The results at 10⁶ and 10⁸ are archived validation runs.

The results at 10⁹ and 10¹⁰ are exact prefix aggregations of the production chunks.

The final row represents the complete 10¹¹ production scan.

These are exhaustive finite frequencies, not estimates obtained from random samples.

## 48. Exact Finite Basin Counts

The following integer counts correspond to the reported basin percentages.

| Exclusive upper bound | Basin of 1 | Basin of 3 | Total starts |
|---:|---:|---:|---:|
| 10⁶ | 323,407 | 176,593 | 500,000 |
| 10⁸ | 32,364,190 | 17,635,810 | 50,000,000 |
| 10⁹ | 323,263,621 | 176,736,379 | 500,000,000 |
| 10¹⁰ | 3,230,915,541 | 1,769,084,459 | 5,000,000,000 |
| 10¹¹ | 32,318,909,987 | 17,681,090,013 | 50,000,000,000 |

At the full production cutoff,

$$
32{,}318{,}909{,}987+17{,}681{,}090{,}013
$$

$$
=50{,}000{,}000{,}000.
$$

Every tested starting value belongs to exactly one of the two observed basins.

The lower-cutoff integer counts in this table are arithmetic reconstructions from the reported exhaustive percentages.

## 49. Full Production Verification Summary

| Computational quantity | Reported result |
|---|---:|
| Exclusive upper bound | 100,000,000,000 |
| Completed odd starting values | 50,000,000,000 |
| Basin of fixed point 1 | 32,318,909,987 |
| Basin of fixed point 3 | 17,681,090,013 |
| Basin percentage for 1 | 64.637819974% |
| Basin percentage for 3 | 35.362180026% |
| Additional terminal cycles | 0 |
| Unsigned 128-bit overflow events | 0 |
| Maximum terminal stopping time | 192 |
| Maximum first-lower stopping time | 102 |
| Maximum accumulated valuation | 482 |
| Maximum reduced odd peak | 303,776,985,040,453 |
| Maximum raw affine numerator | 1,518,884,925,202,264 |
| Completed production chunks | 1,000 |
| Odd starting values per chunk | 50,000,000 |

The reported finite computation resolved every requested odd starting value.

## 50. Principal Computational Records

| Record category | Starting value | Record value |
|---|---:|---:|
| Maximum terminal stopping time | 86,568,413,515 | 192 |
| Maximum accumulated valuation | 86,568,413,515 | 482 |
| Maximum first-lower stopping time | 25,450,479,209 | 102 |
| Maximum reduced odd peak | 62,483,301,665 | 303,776,985,040,453 |
| Maximum raw affine numerator | 62,483,301,665 | 1,518,884,925,202,264 |

Additional peak information:

| Peak category | Attainment index |
|---|---:|
| Maximum reduced odd peak | Accelerated step 66 |
| Maximum raw affine numerator | Raw step 67 |

These records concern the complete finite set of fifty billion odd starting values below 10¹¹.

They are not claimed to be global maxima over the infinite domain.

## 51. Finite Basin Proportions

At the full production cutoff, the empirical basin vector is

$$
b(10^{11})=(0.64637819974,\ 0.35362180026).
$$

The entries correspond to the fixed points one and three, respectively.

The finite basin split is approximately

$$
64.64\%\quad\mathrm{versus}\quad35.36\%.
$$

The difference between the two basin counts is

$$
32{,}318{,}909{,}987-17{,}681{,}090{,}013
$$

$$
=14{,}637{,}819{,}974.
$$

The finite basin of one contains substantially more tested starting values than the finite basin of three.

The basin proportions vary modestly across the reported cutoffs.

They are compatible with stabilization toward nonzero limiting densities, but the existence and exact values of such limits remain open.

## 52. Limiting Basin Density Problem

For a positive integer cutoff X, define

$$
B_i(X)=\left|\{x\in B_i:x\lt X\}\right|,
$$

where i is either one or three.

The relative finite basin frequency is

$$
p_i(X)=\frac{B_i(X)}{A(X)}
$$

whenever the denominator is positive.

A possible limiting relative basin density would be

$$
p_i=\lim_{X\to\infty}p_i(X).
$$

The reported finite computation determines the basin frequencies exactly at the verified cutoffs.

It does not establish the existence of the infinite limits.

Even a future proof of universal two-attractor convergence would not automatically prove that the two limiting basin densities exist.

The density problem is a separate mathematical question.

## 53. Comparison with the Related Additive Domain

The present subtractive system is naturally related to the author's earlier additive domain:

**The Reduced 5k + 1(3)/4 Collatz-Type Domain with Four Observed Attractors: Algebraic Structure, Basin Statistics, Probabilistic Contraction, and Exhaustive Verification up to 10¹⁰.**

Related publication:

https://doi.org/10.5281/zenodo.22726453

| Feature | Additive domain | Present subtractive domain |
|---|---|---|
| Affine correction | Addition | Subtraction |
| Correction magnitudes | 1 and 3 | 1 and 3 |
| Observed attractors | 4 | 2 |
| Reported exhaustive cutoff | 10¹⁰ | 10¹¹ |
| Complete reduction prime | 2 | 2 |
| Global convergence | Open | Open |

The two systems share a residue-dependent affine framework and complete two-adic reduction.

However, their forward branch rules, periodic-orbit equations, inverse congruences, attractor structures, and finite basin statistics differ.

The present paper does not claim an algebraic conjugacy between the additive and subtractive systems.

## 54. Finite Exclusion of Additional Cycles

Every tested starting value below 10¹¹ entered either one or three.

Consequently, no additional positive periodic orbit can contain a state in the verified starting interval, assuming the correctness of the reported exhaustive computation.

Indeed, starting from a state belonging to an additional periodic orbit would keep the trajectory within that orbit.

Such a trajectory could not subsequently enter either distinct fixed point.

Therefore, any hypothetical additional positive cycle must have every state outside the verified interval.

The finite computation does not exclude cycles whose states all exceed the verified bound.

It also does not exclude an exceptional nonperiodic trajectory starting outside the verified interval.

## 55. Global Two-Attractor Conjecture

**Conjecture — Universal two-attractor convergence.**

Every positive odd integer eventually enters exactly one of the fixed points one and three under the reduced map

$$
T(x)=\frac{5x-r(x)}{2^{\nu_2(5x-r(x))}}.
$$

Equivalently,

$$
\forall x\in\mathcal{D},\ \exists j\geq0:T^j(x)\in\{1,3\}.
$$

If true, this conjecture would imply:

- Every positive odd trajectory is eventually constant.
- The fixed points one and three are the only positive periodic orbits.
- No positive trajectory diverges to infinity.
- No positive trajectory remains unbounded without capture.
- The two inverse basins cover the complete positive odd domain.

The conjecture remains open.

The exhaustive verification of fifty billion starts provides substantial finite computational evidence but is not a proof over the complete infinite state space.

## 56. Evidential Basis of the Conjecture

The conjecture is motivated by several mutually consistent mathematical and computational observations.

### Algebraic reduction

Every step removes at least two factors of two.

### Probabilistic contraction

The natural residue-model mean valuation equals three, exceeding the critical value of approximately 2.321928.

### Negative logarithmic drift

The idealized logarithmic increment has negative expectation.

### Periodic-orbit restrictions

Every positive periodic orbit must satisfy an exact Diophantine identity and a strict below-critical mean valuation condition.

### Inverse arithmetic

Captured states are organized into two deterministic inverse structures rooted at the displayed fixed points.

### Exhaustive finite verification

Every one of the fifty billion tested positive odd starting values entered one of the two fixed points.

These observations support the conjecture.

Their present combination does not establish universal capture.

## 57. A Possible Deterministic Descent Framework

The following observation identifies a possible route toward a global proof.

Suppose it could be established that every positive odd starting value greater than three eventually reaches a strictly smaller positive odd state.

That is, suppose

$$
\forall x\in\mathcal{D},\ x>3,\ \exists j\geq1:T^j(x)\lt x.
$$

Then strong induction on the positive odd integers would imply eventual capture by one or three.

The fixed points one and three would provide the base cases.

Every larger starting state would eventually reach a smaller admissible state, to which the induction hypothesis would apply.

Thus a universal strict-descent theorem would be sufficient to establish the Two-Attractor Conjecture.

Conversely, the conjecture itself would imply strict descent for every starting value greater than three.

The two statements are therefore equivalent.

The unresolved difficulty is proving such descent for every admissible starting value without relying solely on probabilistic assumptions.

## 58. Production Compilation and Execution

The manuscript provides the following representative compilation command.

```bash
clang -O3 -march=native -pthread -std=c11 -Wall -Wextra scan_5n_128.c -o scan_5n_128
```

The full production scan was invoked as follows.

```bash
./scan_5n_128 -m 100000000000 -t 4 -c 50000000 -o scan_1e11
```

The command-line parameters correspond to the reported production configuration.

| Parameter | Value | Purpose |
|---|---:|---|
| -m | 100000000000 | Exclusive search cutoff |
| -t | 4 | Number of worker threads |
| -c | 50000000 | Odd starting values per chunk |
| -o | scan_1e11 | Output prefix |

The compilation and execution commands require the original archived C source and a compatible build environment.

The original implementation and its documentation should be obtained from the publication archive.

## 59. Python Reference Implementation

The following standalone Python implementation provides a transparent reference version of the reduced map.

It uses arbitrary-precision integer arithmetic rather than fixed-width unsigned 128-bit arithmetic.

It supports:

- Domain validation.
- Deterministic branch selection.
- Complete two-adic reduction.
- Forward iteration.
- Terminal stopping-time calculation.
- First-lower stopping-time calculation.
- Reduced odd peak tracking.
- Raw affine peak tracking.
- Accumulated valuation tracking.
- Additional cycle detection.
- Inverse-branch enumeration.
- Finite basin classification.
- Verification of selected published record trajectories.

```python
from fractions import Fraction


ATTRACTORS = {1, 3}


def admissible(x):
    return (
        isinstance(x, int)
        and x > 0
        and x % 2 == 1
    )


def correction(x):
    if not admissible(x):
        raise ValueError("Positive odd integer required")

    return x % 4


def affine(x):
    return 5 * x - correction(x)


def reduce2(n):
    if not isinstance(n, int) or n < 1:
        raise ValueError("Positive integer required")

    a = (n & -n).bit_length() - 1

    return n >> a, a


def valuation2(n):
    return reduce2(n)[1]


def step(x):
    return reduce2(affine(x))


def T(x):
    return step(x)[0]


def orbit_statistics(start, cap=10**6):
    if not admissible(start):
        raise ValueError("Inadmissible starting value")

    x = start

    orbit = [x]
    seen = {x}

    valuations = []
    corrections = []

    peak = x
    peak_step = 0

    raw_peak = 0
    raw_peak_step = 0

    first_lower_time = None
    first_lower_value = None

    for j in range(cap + 1):

        if x in ATTRACTORS:

            return {
                "start": start,
                "status": "captured",
                "attractor": x,
                "terminal_time": j,
                "first_lower_time": first_lower_time,
                "first_lower_value": first_lower_value,
                "peak": peak,
                "peak_step": peak_step,
                "raw_peak": raw_peak,
                "raw_peak_step": raw_peak_step,
                "peak_ratio": Fraction(peak, start),
                "total_valuation": sum(valuations),
                "max_valuation": max(
                    valuations,
                    default=0
                ),
                "valuation_word": valuations,
                "correction_word": corrections,
                "orbit": orbit
            }

        if j == cap:
            break

        r = correction(x)

        raw = 5 * x - r

        if raw > raw_peak:
            raw_peak = raw
            raw_peak_step = j + 1

        x, a = reduce2(raw)

        assert a >= 2
        assert admissible(x)
        assert x % 5 != 0

        valuations.append(a)
        corrections.append(r)
        orbit.append(x)

        if x > peak:
            peak = x
            peak_step = j + 1

        if (
            first_lower_time is None
            and x < start
        ):
            first_lower_time = j + 1
            first_lower_value = x

        if x in seen and x not in ATTRACTORS:
            raise RuntimeError(
                "Additional cycle detected"
            )

        seen.add(x)

    raise RuntimeError("Iteration limit reached")


def predecessors(y, max_a=20):
    if not admissible(y):
        raise ValueError("Inadmissible target")

    result = []

    for a in range(2, max_a + 1):

        for r in (1, 3):

            numerator = (2**a) * y + r

            if numerator % 5 != 0:
                continue

            x = numerator // 5

            if not admissible(x):
                continue

            if correction(x) != r:
                continue

            next_x, actual_a = step(x)

            if next_x == y and actual_a == a:
                result.append((x, a, r))

    return sorted(result)


def verify_cycle(cycle):
    if not cycle:
        raise ValueError("Empty cycle")

    L = len(cycle)

    assert len(set(cycle)) == L

    valuations = []
    corrections = []

    for i, x in enumerate(cycle):

        next_x, a = step(x)

        expected = cycle[(i + 1) % L]

        assert next_x == expected

        valuations.append(a)
        corrections.append(correction(x))

    A = sum(valuations)

    partial = 0
    rhs = 0

    for j in range(L):

        rhs += (
            5**(L - 1 - j)
            * corrections[j]
            * 2**partial
        )

        partial += valuations[j]

    lhs = (5**L - 2**A) * cycle[0]

    assert lhs == rhs
    assert 5**L > 2**A

    return {
        "cycle": cycle,
        "period": L,
        "total_valuation": A,
        "valuation_word": valuations,
        "correction_word": corrections
    }


def verify_examples():

    examples = {
        5: [5, 3],
        7: [7, 1],
        9: [9, 11, 13, 1],
        27: [27, 33, 41, 51, 63, 39, 3],
        31: [31, 19, 23, 7, 1],
        85: [
            85, 53, 33, 41, 51, 63, 39, 3
        ],
        111: [
            111, 69, 43, 53, 33,
            41, 51, 63, 39, 3
        ],
        255: [
            255, 159, 99, 123, 153,
            191, 119, 37, 23, 7, 1
        ]
    }

    for start, expected in examples.items():

        actual = orbit_statistics(start)

        assert actual["orbit"] == expected

    print("All example trajectories verified")


def verify_published_records():

    terminal = orbit_statistics(86568413515)

    assert terminal["terminal_time"] == 192
    assert terminal["total_valuation"] == 482

    descent = orbit_statistics(25450479209)

    assert descent["first_lower_time"] == 102

    peak = orbit_statistics(62483301665)

    assert peak["peak"] == 303776985040453
    assert peak["peak_step"] == 66

    assert (
        peak["raw_peak"]
        == 1518884925202264
    )

    assert peak["raw_peak_step"] == 67

    print("Selected published record trajectories verified")

    return terminal, descent, peak


def verify_range(limit=10**4):

    if not isinstance(limit, int) or limit < 1:
        raise ValueError("Positive integer cutoff required")

    counts = {1: 0, 3: 0}

    maximum_time = (0, None)
    maximum_descent = (0, None)
    maximum_peak = (0, None)
    maximum_raw_peak = (0, None)
    maximum_total_valuation = (0, None)

    for start in range(1, limit, 2):

        result = orbit_statistics(start)

        counts[result["attractor"]] += 1

        t = result["terminal_time"]
        d = result["first_lower_time"]
        p = result["peak"]
        q = result["raw_peak"]
        v = result["total_valuation"]

        if t > maximum_time[0]:
            maximum_time = (t, start)

        if d is not None and d > maximum_descent[0]:
            maximum_descent = (d, start)

        if p > maximum_peak[0]:
            maximum_peak = (p, start)

        if q > maximum_raw_peak[0]:
            maximum_raw_peak = (q, start)

        if v > maximum_total_valuation[0]:
            maximum_total_valuation = (v, start)

    total = sum(counts.values())

    assert total == limit // 2

    return {
        "exclusive_limit": limit,
        "verified_starts": total,
        "basin_1": counts[1],
        "basin_3": counts[3],
        "maximum_terminal_time": maximum_time,
        "maximum_first_lower_time": maximum_descent,
        "maximum_reduced_peak": maximum_peak,
        "maximum_raw_peak": maximum_raw_peak,
        "maximum_total_valuation": maximum_total_valuation
    }


if __name__ == "__main__":

    verify_cycle([1])
    verify_cycle([3])

    print("Both fixed-point cycle identities verified")

    verify_examples()

    verify_published_records()

    result = verify_range(10**4)

    for key, value in result.items():
        print(f"{key}: {value}")
```

The reference implementation is designed for mathematical inspection, independent trajectory checks, and smaller finite verification runs.

It is not the original optimized production scanner.

The default finite verification processes five thousand positive odd starting values below ten thousand.

The selected record assertions are intended to reproduce the reported individual record trajectories.

Successful reproduction of an individual record trajectory does not independently establish its extremality over the complete fifty-billion-start production interval.

## 60. Independent Validation Procedure

A practical independent validation workflow consists of the following steps:

1. Verify the two fixed-point identities.
2. Verify the explicit example trajectories.
3. Check arithmetic closure over a selected finite range.
4. Check the exact cycle identity for both fixed points.
5. Verify the inverse formulas and modular congruences.
6. Reproduce the selected published record trajectories.
7. Run an independent small-cutoff exhaustive scan.
8. Compare its basin counts with the corresponding archived results.
9. Rebuild the original multithreaded C scanner.
10. Validate the original archive using its SHA-256 checksums.
11. Reproduce the full production scan if sufficient computational resources are available.

The mathematical identities can be checked independently of the original production hardware.

The complete exhaustive verification requires substantially greater computational resources than the small Python reference scan.

## 61. Reproducibility Archive

The publication describes an accompanying computational archive containing the following materials.

| Archive component | Purpose |
|---|---|
| Original C source | Exact production implementation |
| Full chunk-level results | Evidence for the complete 10¹¹ scan |
| Chronological record-breaker log | Historical progression of computational records |
| Cycle-event file | Recorded additional cycle events |
| Validation runs through 10⁶ and 10⁸ | Smaller independent computational checks |
| Summary files | Aggregated computational statistics |
| Build instructions | Reproduction of the production executable |
| Execution instructions | Reproduction of the exhaustive scan |
| Independent verification script | Additional validation |
| SHA-256 checksums | Archive integrity verification |

The manuscript reports exactly one thousand completed production chunks.

The cycle-event file contains no non-header records.

The aggregate summary reports fifty billion completed odd starting values.

Platform-dependent executable binaries are not essential for reproducibility because the original implementation can be rebuilt from source.

The authoritative supplementary archive should be obtained from:

https://zenodo.org/records/22752810

Files described in the publication are not assumed to be present in this GitHub directory unless separately uploaded.

## 62. Mathematical Status and Logical Classification

| Mathematical statement | Status |
|---|---|
| Definition of the subtractive map | Exact |
| Deterministic residue-dependent correction | Exact |
| Mandatory division by four | Proved |
| Arithmetic closure on positive odd integers | Proved |
| Fixed point 1 | Proved |
| Fixed point 3 | Proved |
| Uniqueness among positive fixed points | Elementary consequence |
| General finite-orbit identity | Proved |
| Exact Diophantine cycle identity | Proved |
| Strict periodic-orbit valuation inequality | Proved |
| Additional cycle valuation restrictions | Elementary consequence |
| Exact inverse formulas | Proved |
| Necessary and sufficient inverse congruences | Proved |
| Periodic inverse-exponent classes | Proved |
| Absence of predecessors for multiples of five | Proved |
| Exact image of the reduced map | Elementary consequence |
| Disjointness of the two captured basins | Proved |
| Natural two-adic valuation distribution | Proved in the uniform residue model |
| Expected complete valuation of three | Exact residue-model result |
| Arithmetic mean multiplier of 5/6 | Exact model result |
| Geometric mean multiplier of 5/8 | Exact model result |
| Negative logarithmic drift | Residue-model heuristic for trajectories |
| Weighted inverse-forest interpretation | Probabilistic model |
| Exhaustive verification below 10¹¹ | Reported completed computation |
| Number of verified starting values | 50,000,000,000 |
| Additional detected terminal cycles | 0 in the reported scan |
| Unsigned 128-bit overflow events | 0 in the reported scan |
| Maximum terminal stopping time | 192 in the verified interval |
| Maximum first-lower stopping time | 102 in the verified interval |
| Maximum accumulated valuation | 482 in the verified interval |
| Global absence of additional cycles | Open |
| Global absence of divergent trajectories | Open |
| Existence of limiting basin densities | Open |
| Exact limiting basin proportions | Open |
| Universal two-attractor convergence | Conjectural |

Exact algebraic results, finite computational evidence, and probabilistic interpretations must remain logically distinct.

## 63. Conclusion

The reduced (5k − 1(3))/4 Collatz-type map is a deterministic residue-dependent arithmetic dynamical system on the positive odd integers.

Its defining reduced transformation is

$$
\boxed{T(x)=\frac{5x-r(x)}{2^{\nu_2(5x-r(x))}}}
$$

where the correction is one for states congruent to one modulo four and three for states congruent to three modulo four.

The map possesses exactly two positive fixed points:

$$
1\to1,\qquad3\to3.
$$

Every positive periodic orbit must satisfy the exact Diophantine identity

$$
(5^L-2^A)x_0=\sum_{j=0}^{L-1}5^{L-1-j}r_j2^{S_j}.
$$

Consequently,

$$
5^L>2^A
$$

and

$$
\frac AL\lt\log_2 5.
$$

The natural two-adic residue model gives

$$
\mathbb{E}[a]=3
$$

and the idealized negative logarithmic drift

$$
\log(5/8)\approx-0.4700036292.
$$

The exhaustive production computation tested all

$$
50{,}000{,}000{,}000
$$

positive odd starting values below 10¹¹.

Every tested trajectory entered one of the two fixed points.

The exact finite basin counts were

$$
32{,}318{,}909{,}987
$$

for the fixed point one and

$$
17{,}681{,}090{,}013
$$

for the fixed point three.

No additional terminal cycle and no unsigned 128-bit overflow event were detected.

The maximum terminal stopping time was 192.

The maximum first-lower stopping time was 102.

The maximum accumulated valuation was 482.

The maximum reduced odd peak was 303,776,985,040,453.

The maximum raw affine numerator was 1,518,884,925,202,264.

These algebraic and computational results motivate the global Two-Attractor Conjecture.

A proof of unrestricted global convergence would require a new deterministic argument controlling arithmetic correlations or establishing a universal strict-descent principle.

The global convergence problem remains open.

## 64. Citation

Banazadeh, Farhad (2026). *The Reduced 5k − 1(3)/4 Collatz-Type Domain with Two Observed Attractors: Algebraic Structure, Basin Statistics, Probabilistic Contraction, and Exhaustive Verification up to 10¹¹*. Zenodo.

**DOI:** [10.5281/zenodo.22752810](https://doi.org/10.5281/zenodo.22752810)

### BibTeX

```bibtex
@misc{Banazadeh2026Reduced5kMinus13,
  author = {Banazadeh, Farhad},
  title = {The Reduced 5k-1(3)/4 Collatz-Type
           Domain with Two Observed Attractors:
           Algebraic Structure, Basin Statistics,
           Probabilistic Contraction, and
           Exhaustive Verification up to
           {$10^{11}$}},
  year = {2026},
  month = sep,
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22752810},
  url = {https://zenodo.org/records/22752810}
}
```

## 65. References

1. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *The American Mathematical Monthly*, 92(1), 3–23. [DOI: 10.1080/00029890.1985.11971528](https://doi.org/10.1080/00029890.1985.11971528).

2. Matthews, K., and Watts, A. (1985). A Markov approach to the generalized Syracuse algorithm. *Acta Arithmetica*, 45(1), 29–42. [DOI: 10.4064/aa-45-1-29-42](https://doi.org/10.4064/aa-45-1-29-42).

3. Carnielli, W. (2015). Some natural generalizations of the Collatz problem. *Applied Mathematics E-Notes*, 15, 207–215.

4. Banazadeh, F. (2026). The Reduced 5k + 1(3)/4 Collatz-Type Domain with Four Observed Attractors: Algebraic Structure, Basin Statistics, Probabilistic Contraction, and Exhaustive Verification up to 10¹⁰. Zenodo. [DOI: 10.5281/zenodo.22726453](https://doi.org/10.5281/zenodo.22726453).

5. Banazadeh, F. (2026). The Reduced 5k − 1(3)/4 Collatz-Type Domain with Two Observed Attractors: Algebraic Structure, Basin Statistics, Probabilistic Contraction, and Exhaustive Verification up to 10¹¹. Zenodo. [DOI: 10.5281/zenodo.22752810](https://doi.org/10.5281/zenodo.22752810).

## 66. Researcher Profiles and Resources

**Author:** Farhad Banazadeh

- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)
- **DataCite Commons:** [Researcher Profile](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- **Present publication:** [Zenodo 22752810](https://zenodo.org/records/22752810)
- **Related additive domain:** [Zenodo 22726453](https://zenodo.org/records/22726453)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)

## 67. Keywords

Collatz-type maps, generalized Collatz problem, Syracuse algorithm, reduced arithmetic maps, (5k − 1(3))/4 domain, subtractive Collatz-type map, residue-dependent affine transformation, positive odd integers, modular arithmetic, complete two-adic reduction, two-adic valuation, arithmetic closure, fixed-point attractors, two-attractor systems, periodic orbits, Diophantine cycle identities, strict cycle inequalities, critical average valuation, accumulated valuation, valuation words, correction words, inverse branches, inverse congruences, predecessor sets, arithmetic inverse forests, functional graphs, basin membership, basin statistics, finite basin frequencies, limiting basin densities, weighted inverse-branch models, negative logarithmic drift, probabilistic contraction, arithmetic mean multiplier, geometric mean multiplier, transient growth, terminal stopping times, first-lower stopping times, reduced odd peaks, raw affine numerator peaks, exhaustive finite verification, fifty billion starting values, 10¹¹ computational verification, unsigned 128-bit arithmetic, overflow protection, Brent cycle detection, multithreaded C computation, POSIX threads, checkpoint-based computation, computational number theory, arithmetic dynamics, discrete dynamical systems, global convergence conjecture, reproducible mathematical research.

---

Original mathematical research and computational methodology by Farhad Banazadeh.

**Two fixed-point attractors • Exact subtractive cycle identity • Strict periodic-orbit valuation inequality • Two-adic contraction model • Arithmetic inverse forests • Exhaustive verification of 50,000,000,000 odd starting values • Zero additional observed cycles • Zero reported overflow events • Open global convergence conjecture**
