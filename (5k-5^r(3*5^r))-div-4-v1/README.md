
# A 5ʳ-Scaled Family of the Reduced (5k − 1(3))/4 Collatz-Type Map with Two Observed Attractors — V1

[![Research](https://img.shields.io/badge/Research-Number%20Theory-purple)](https://doi.org/10.5281/zenodo.22770779)
[![Scaling](https://img.shields.io/badge/Scaling-5%5Er-blue)](https://doi.org/10.5281/zenodo.22770779)
[![Family](https://img.shields.io/badge/Family-Infinite-blue)](https://doi.org/10.5281/zenodo.22770779)
[![Conjugacy](https://img.shields.io/badge/Algebraic%20Conjugacy-Exact-brightgreen)](https://doi.org/10.5281/zenodo.22770779)
[![Valuation](https://img.shields.io/badge/2--Adic%20Valuation-Invariant-brightgreen)](https://doi.org/10.5281/zenodo.22770779)
[![Attractors](https://img.shields.io/badge/Observed%20Attractors-2-orange)](https://doi.org/10.5281/zenodo.22770779)
[![Verification](https://img.shields.io/badge/Inherited%20Verification-10%5E11-brightgreen)](https://doi.org/10.5281/zenodo.22770779)
[![Verified Starts](https://img.shields.io/badge/Corresponding%20Starts-50%20Billion-brightgreen)](https://doi.org/10.5281/zenodo.22770779)
[![Global Convergence](https://img.shields.io/badge/Global%20Convergence-Open-yellow)](https://doi.org/10.5281/zenodo.22770779)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22770779.svg)](https://doi.org/10.5281/zenodo.22770779)
[![Base Paper](https://img.shields.io/badge/Base%20Publication-Zenodo-blue)](https://doi.org/10.5281/zenodo.22752810)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39?logo=orcid)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-181717?logo=github)](https://github.com/FarhadBanazadeh)

## Publication

**A 5ʳ-Scaled Family of the Reduced 5k − 1(3)/4 Collatz-Type Map with Two Observed Attractors up to 10¹¹**

**Exact Algebraic Conjugacy, Two-Attractor Transport, Orbit-Statistic Invariance, and Transfer of the 10¹¹ Finite Verification**

- **Author:** [Farhad Banazadeh](https://orcid.org/0009-0004-7023-0298)
- **Affiliation:** Independent Researcher
- **Manuscript date:** September 15, 2026
- **Version:** V1
- **Research fields:** Number Theory, Arithmetic Dynamics, Computational Mathematics, and Discrete Dynamical Systems
- **Zenodo record:** [22770779](https://zenodo.org/records/22770779)
- **DOI:** [10.5281/zenodo.22770779](https://doi.org/10.5281/zenodo.22770779)
- **Base publication:** [10.5281/zenodo.22752810](https://doi.org/10.5281/zenodo.22752810)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)

---

## 1. Research Overview

This research develops the complete infinite 5ʳ-scaled family associated with the residue-dependent subtractive reduced (5k − 1(3))/4 Collatz-type map.

The original base system acts on the positive odd integers and uses two subtractive affine branches, determined by the residue of the current state modulo four.

The generalized family simultaneously scales the arithmetic state space and the subtractive correction by an arbitrary nonnegative integer power of five.

The central result is an exact algebraic conjugacy:

$$
\boxed{T_r(5^r y)=5^r T_0(y)}
$$

This identity holds for every nonnegative integer scaling exponent and every positive odd base state.

It establishes that the generalized systems are exact scaled copies of the original dynamics rather than merely statistically similar arithmetic maps.

The principal contributions include:

- Definition of an infinite family of scaled arithmetic domains.
- Exact preservation of residue-dependent branch selection.
- Exact scaling of affine numerators.
- Complete two-adic valuation invariance.
- One-step and all-iterate algebraic conjugacy.
- Functional-graph isomorphism.
- Exact transport of the two fixed-point attractors.
- Preservation of periodic orbits and minimal periods.
- Exact scaled Diophantine cycle identities.
- Preservation of strict necessary cycle inequalities.
- Invariance of capture and first-descent stopping times.
- Invariance of complete valuation and branch sequences.
- Scaling of reduced and raw affine peaks.
- Preservation of normalized orbit geometry.
- Exact transport of inverse branches and inverse forests.
- Preservation of finite basin counts and proportions.
- Inheritance of the base two-adic contraction model.
- Transfer of the exhaustive verification of fifty billion starting values.
- Equivalence of the global convergence conjectures across all scaling levels.

The finite computational results are inherited through exact algebraic conjugacy.

They are not presented as independently executed large-scale scans of the generalized systems.

## 2. Definition of the Base Arithmetic Domain

Let the base state space be the set of positive odd integers:

$$
S=\{1,3,5,7,9,11,\ldots\}.
$$

Every admissible state belongs to exactly one of two residue classes:

$$
y\equiv1\pmod4
$$

or

$$
y\equiv3\pmod4.
$$

The base system corresponds to scaling exponent zero.

$$
S_0=S.
$$

The natural density of the base domain among all positive integers is

$$
d(S)=\frac12.
$$

## 3. Residue-Dependent Correction Function

Define the deterministic correction function q by the following rule.

| Residue of y modulo 4 | Correction q(y) | Affine numerator |
|---:|---:|---|
| 1 | 1 | 5y − 1 |
| 3 | 3 | 5y − 3 |

The correction function satisfies

$$
q(y)\in\{1,3\}.
$$

Equivalently, q(y) is the least positive residue of the odd state y modulo four.

$$
q(y)=y\bmod4.
$$

The correction is uniquely determined by the current state.

There is no arbitrary branch selection.

Both branches are subtractive.

## 4. Base Affine Numerator and Complete Reduction

Define the base affine numerator by

$$
M_0(y)=5y-q(y).
$$

For a positive integer n, let its complete two-adic valuation be

$$
\nu_2(n)=\max\{a\geq0:2^a\mid n\}.
$$

The base reduced map is

$$
\boxed{T_0(y)=\frac{M_0(y)}{2^{\nu_2(M_0(y))}}}
$$

Equivalently,

$$
T_0(y)=\frac{5y-q(y)}{2^{\nu_2(5y-q(y))}}.
$$

The complete reduction removes every factor of two from the affine numerator.

Each application of the reduced map is counted as one accelerated iteration.

## 5. Arithmetic Closure of the Base Map

Every admissible state can be written as

$$
y=4m+q(y).
$$

Consequently,

$$
M_0(y)=5(4m+q(y))-q(y).
$$

Simplifying gives

$$
M_0(y)=4(5m+q(y)).
$$

Therefore,

$$
4\mid M_0(y).
$$

In particular,

$$
\nu_2(M_0(y))\geq2.
$$

The affine numerator is positive, and complete removal of its factors of two produces a positive odd integer.

Thus

$$
T_0(S)\subseteq S.
$$

This proves arithmetic closure of the base reduced map.

## 6. Elementary Base-Map Examples

| Base state y | Correction q(y) | Numerator M₀(y) | Complete valuation | Next state T₀(y) |
|---:|---:|---:|---:|---:|
| 1 | 1 | 4 | 2 | 1 |
| 3 | 3 | 12 | 2 | 3 |
| 5 | 1 | 24 | 3 | 3 |
| 7 | 3 | 32 | 5 | 1 |
| 9 | 1 | 44 | 2 | 11 |
| 11 | 3 | 52 | 2 | 13 |
| 13 | 1 | 64 | 6 | 1 |
| 15 | 3 | 72 | 3 | 9 |
| 19 | 3 | 92 | 2 | 23 |
| 23 | 3 | 112 | 4 | 7 |
| 27 | 3 | 132 | 2 | 33 |
| 31 | 3 | 152 | 3 | 19 |

These examples illustrate both expanding and contracting reduced transitions.

The complete valuation determines the principal multiplicative behavior of each step.

## 7. The Two Base Fixed Points

The first displayed fixed point is

$$
T_0(1)=1.
$$

Indeed,

$$
M_0(1)=5-1=4=2^2.
$$

The second displayed fixed point is

$$
T_0(3)=3.
$$

Indeed,

$$
M_0(3)=15-3=12=2^2\cdot3.
$$

The two base attractors are therefore

$$
1\to1,\qquad3\to3.
$$

Both have minimal period one and complete valuation two.

### Uniqueness among fixed points

Suppose y is a positive odd fixed point.

For some integer a of at least two,

$$
2^a y=5y-q(y).
$$

Rearranging gives

$$
(5-2^a)y=q(y).
$$

Since both y and q(y) are positive,

$$
5-2^a>0.
$$

This forces

$$
a=2.
$$

Consequently,

$$
y=q(y).
$$

The only possibilities are one and three.

Thus the base map has exactly two positive fixed points.

This elementary argument does not exclude additional periodic orbits of greater length.

## 8. Definition of the Infinite Scaled Family

Let r be an arbitrary nonnegative integer.

$$
r=0,1,2,3,\ldots
$$

Define the scaling factor by

$$
s_r=5^r.
$$

The corresponding scaled state space is

$$
\boxed{S_r=5^r S}
$$

Equivalently,

$$
S_r=\{5^r y:y\in S\}.
$$

Every state in the scaled domain possesses a unique representation

$$
x=5^r y
$$

with y a positive odd integer.

The first scaling levels are:

| Scaling exponent r | Scaling factor | Scaled domain |
|---:|---:|---|
| 0 | 1 | 1, 3, 5, 7, 9, ... |
| 1 | 5 | 5, 15, 25, 35, 45, ... |
| 2 | 25 | 25, 75, 125, 175, 225, ... |
| 3 | 125 | 125, 375, 625, 875, 1125, ... |
| 4 | 625 | 625, 1875, 3125, 4375, 5625, ... |
| 5 | 3125 | 3125, 9375, 15625, 21875, 28125, ... |

The family contains infinitely many scaling levels.

No upper restriction on the nonnegative integer exponent r is imposed by the algebraic theory.

## 9. Arithmetic Structure of the Scaled Domains

Because every power of five is odd, every element of S_r is odd.

The scaled domain consists precisely of the positive odd integers divisible by the corresponding scaling factor.

$$
S_r=\{x\in S:5^r\mid x\}.
$$

The domains form a nested family:

$$
S_0\supset S_1\supset S_2\supset S_3\supset\cdots.
$$

The inclusions are strict.

For example, the smallest element of S_r is 5ʳ, which does not belong to the next scaled domain.

Although the domains are nested as arithmetic sets, the maps defined on them are different transformations.

The exact correspondence between their dynamics is given by the scaling conjugacy, not by ordinary set inclusion.

## 10. Definition of the Scaled Affine Map

For every admissible scaled state x, define

$$
\boxed{M_r(x)=5x-5^r q(x)}
$$

The two scaled affine branches are:

| Residue of x modulo 4 | Correction | Scaled affine numerator |
|---:|---|---|
| 1 | 5ʳ | 5x − 5ʳ |
| 3 | 3 × 5ʳ | 5x − 3 × 5ʳ |

The generalized first-compression expressions are

$$
\frac{5x-5^r}{4}
$$

and

$$
\frac{5x-3\cdot5^r}{4}.
$$

After this mandatory first division by four, every remaining factor of two is removed.

The scaled correction and the scaled state space must be used together.

## 11. Definition of the Scaled Reduced Map

The complete scaled reduced transformation is

$$
\boxed{T_r(x)=\frac{M_r(x)}{2^{\nu_2(M_r(x))}}}
$$

Equivalently,

$$
T_r(x)=\frac{5x-5^r q(x)}{2^{\nu_2(5x-5^r q(x))}}.
$$

At scaling exponent zero,

$$
5^0=1.
$$

Therefore, the generalized definition reduces exactly to the original base map.

$$
M_r(x)=M_0(x)\qquad(r=0).
$$

The base system is the initial member of the infinite scaled family.

## 12. Preservation of Residue Classes

The key modular property is

$$
5\equiv1\pmod4.
$$

Consequently,

$$
\boxed{5^r\equiv1\pmod4}
$$

for every nonnegative integer r.

If

$$
x=5^r y,
$$

then

$$
x\equiv y\pmod4.
$$

Hence the branch correction is preserved:

$$
\boxed{q(5^r y)=q(y)}
$$

This identity ensures that corresponding base and scaled states always use the same residue-dependent branch.

The preservation is exact and holds independently of the size of the scaling exponent.

## 13. Exact Affine Scaling Lemma

**Lemma — Affine numerator scaling.**

For every nonnegative integer r and every positive odd base state y,

$$
\boxed{M_r(5^r y)=5^r M_0(y)}
$$

**Proof.**

By the definition of the scaled affine map,

$$
M_r(5^r y)=5(5^r y)-5^r q(5^r y).
$$

Using branch invariance,

$$
q(5^r y)=q(y).
$$

Therefore,

$$
M_r(5^r y)=5^r(5y-q(y)).
$$

Since

$$
M_0(y)=5y-q(y),
$$

we obtain

$$
M_r(5^r y)=5^r M_0(y).
$$

This completes the proof.

The entire affine numerator is multiplied by exactly the same factor as the initial state.

## 14. Complete Two-Adic Valuation Invariance

**Lemma — Valuation invariance.**

For every nonzero integer n and every nonnegative integer r,

$$
\boxed{\nu_2(5^r n)=\nu_2(n)}
$$

**Proof.**

Every power of five is odd.

Consequently,

$$
\nu_2(5^r)=0.
$$

By additivity of the two-adic valuation under multiplication,

$$
\nu_2(5^r n)=\nu_2(5^r)+\nu_2(n).
$$

Thus

$$
\nu_2(5^r n)=\nu_2(n).
$$

Applying this identity to the affine scaling lemma gives

$$
\boxed{\nu_2(M_r(5^r y))=\nu_2(M_0(y))}
$$

Corresponding base and scaled states remove exactly the same power of two.

The complete valuation is invariant under the scaling transformation.

## 15. Exact One-Step Algebraic Conjugacy

**Theorem — One-step conjugacy.**

For every nonnegative integer r and every positive odd base state y,

$$
\boxed{T_r(5^r y)=5^r T_0(y)}
$$

**Proof.**

By definition,

$$
T_r(5^r y)=\frac{M_r(5^r y)}{2^{\nu_2(M_r(5^r y))}}.
$$

Using exact affine scaling and valuation invariance,

$$
T_r(5^r y)=\frac{5^r M_0(y)}{2^{\nu_2(M_0(y))}}.
$$

Extracting the scaling factor gives

$$
T_r(5^r y)=5^r\frac{M_0(y)}{2^{\nu_2(M_0(y))}}.
$$

Hence

$$
T_r(5^r y)=5^r T_0(y).
$$

This proves the central algebraic identity of the generalized family.

It also proves closure of every scaled domain because T₀(y) is a positive odd integer.

$$
T_r(S_r)\subseteq S_r.
$$

## 16. Scaling Bijection and Conjugacy Diagram

Define the scaling transformation

$$
\Phi_r:S\to S_r
$$

by

$$
\Phi_r(y)=5^r y.
$$

Its inverse is

$$
\Phi_r^{-1}(x)=\frac{x}{5^r}.
$$

The transformation is bijective.

The one-step conjugacy can therefore be written as

$$
\boxed{T_r\circ\Phi_r=\Phi_r\circ T_0}
$$

Equivalently,

$$
T_r=\Phi_r\circ T_0\circ\Phi_r^{-1}.
$$

The commutative structure is

    S   -------- T₀ --------> S
    |                         |
    | Φᵣ                      | Φᵣ
    |                         |
    v                         v
    Sᵣ  -------- Tᵣ --------> Sᵣ

Applying the base transformation and then scaling produces exactly the same result as scaling first and applying the generalized transformation.

This is an exact algebraic conjugacy between discrete dynamical systems.

## 17. Exact Conjugacy of All Iterates

**Theorem — All-iterate conjugacy.**

For every nonnegative integer iteration index j,

$$
\boxed{T_r^j(5^r y)=5^r T_0^j(y)}
$$

**Proof by induction.**

For j equal to zero,

$$
T_r^0(5^r y)=5^r y.
$$

Suppose the identity holds at iteration j.

Then

$$
T_r^{j+1}(5^r y)=T_r(5^r T_0^j(y)).
$$

Applying the one-step conjugacy gives

$$
T_r^{j+1}(5^r y)=5^r T_0(T_0^j(y)).
$$

Therefore,

$$
T_r^{j+1}(5^r y)=5^r T_0^{j+1}(y).
$$

The result follows by induction.

Every finite or infinite scaled trajectory is the exact scaled image of a unique base trajectory.

## 18. Conjugacy Between Arbitrary Scaling Levels

The following is a direct consequence of the base conjugacy.

Let r and s be two nonnegative integer scaling exponents.

Define

$$
\Psi_{r,s}:S_r\to S_s
$$

by

$$
\Psi_{r,s}(x)=\frac{5^s x}{5^r}.
$$

Because x belongs to S_r, this expression is a positive integer in S_s.

The transformation satisfies

$$
T_s\circ\Psi_{r,s}=\Psi_{r,s}\circ T_r.
$$

Consequently,

$$
T_s^j(\Psi_{r,s}(x))=\Psi_{r,s}(T_r^j(x)).
$$

Thus every pair of members of the infinite family is algebraically conjugate.

The base system is a canonical representative of the entire family.

## 19. Functional-Graph Isomorphism

Associate a directed functional graph with each reduced map.

The vertices of the base graph are the states in S.

Each vertex y has one outgoing edge:

$$
y\to T_0(y).
$$

The scaled graph has vertex set S_r and directed edges

$$
x\to T_r(x).
$$

The scaling bijection transforms every base edge into the corresponding scaled edge:

$$
5^r y\to5^r T_0(y).
$$

The inverse scaling transformation recovers the original edge.

Consequently, the base and scaled functional graphs are isomorphic.

The following structures are preserved:

- Directed adjacency.
- Forward orbit merging.
- Periodic components.
- Minimal cycle periods.
- Transient path lengths.
- Predecessor relationships.
- Rooted inverse forests.
- Basin membership.

Scaling changes numerical labels but does not change the underlying directed graph structure.

## 20. Exact Transport of the Two Fixed Points

The base fixed points satisfy

$$
T_0(1)=1,\qquad T_0(3)=3.
$$

By conjugacy,

$$
T_r(5^r)=5^r T_0(1)=5^r.
$$

Similarly,

$$
T_r(3\cdot5^r)=5^r T_0(3)=3\cdot5^r.
$$

Therefore, the two scaled fixed points are

$$
\boxed{5^r\to5^r}
$$

and

$$
\boxed{3\cdot5^r\to3\cdot5^r}
$$

Their complete valuations remain equal to two.

Direct verification gives

$$
M_r(5^r)=4\cdot5^r
$$

and

$$
M_r(3\cdot5^r)=12\cdot5^r.
$$

The scaled fixed points are the only fixed points in S_r because every scaled fixed point corresponds to a base fixed point.

This statement concerns period-one orbits and does not establish global exclusion of longer cycles.

## 21. Fixed Points Across Scaling Levels

| Exponent r | Scaling factor | First fixed point | Second fixed point |
|---:|---:|---:|---:|
| 0 | 1 | 1 | 3 |
| 1 | 5 | 5 | 15 |
| 2 | 25 | 25 | 75 |
| 3 | 125 | 125 | 375 |
| 4 | 625 | 625 | 1,875 |
| 5 | 3,125 | 3,125 | 9,375 |
| 6 | 15,625 | 15,625 | 46,875 |
| 7 | 78,125 | 78,125 | 234,375 |
| 8 | 390,625 | 390,625 | 1,171,875 |
| 9 | 1,953,125 | 1,953,125 | 5,859,375 |
| 10 | 9,765,625 | 9,765,625 | 29,296,875 |

Both fixed points grow by a factor of five whenever the scaling exponent increases by one.

Their ratio remains invariant:

$$
\frac{3\cdot5^r}{5^r}=3.
$$

Their absolute difference is

$$
3\cdot5^r-5^r=2\cdot5^r.
$$

## 22. General Periodic-Orbit Bijection

**Theorem — Periodic-orbit transport.**

Suppose a base periodic orbit is

$$
C=(c_0,c_1,\ldots,c_{L-1}).
$$

Its scaled counterpart is

$$
C_r=(5^r c_0,5^r c_1,\ldots,5^r c_{L-1}).
$$

The all-iterate identity implies that C is a periodic orbit of T₀ if and only if C_r is a periodic orbit of T_r.

Indeed, if

$$
T_0^L(y)=y,
$$

then

$$
T_r^L(5^r y)=5^r y.
$$

Conversely, dividing a scaled periodic-orbit identity by the scaling factor recovers a base periodic-orbit identity.

Minimal periods are preserved because the scaling transformation is injective.

Therefore, scaling cannot create an additional periodic orbit without a corresponding periodic orbit in the base system.

Any hypothetical undiscovered base cycle would generate a corresponding scaled cycle at every scaling level.

## 23. Numerical Illustration A — One-Step Capture

Consider the base trajectory

$$
5\to3.
$$

The corresponding affine numerator is

$$
5\cdot5-1=24=2^3\cdot3.
$$

Its complete valuation is three.

For arbitrary r,

$$
5^{r+1}\to3\cdot5^r.
$$

The scaled numerator is

$$
M_r(5^{r+1})=24\cdot5^r.
$$

Therefore, the complete valuation remains three.

| Scaling exponent | Complete trajectory | Capture time |
|---:|---|---:|
| 0 | 5 → 3 | 1 |
| 1 | 25 → 15 | 1 |
| 2 | 125 → 75 | 1 |
| 3 | 625 → 375 | 1 |
| 4 | 3125 → 1875 | 1 |

The absolute state values change, but the orbit structure and capture time remain unchanged.

## 24. Numerical Illustration B — Capture by the First Fixed Point

Consider the base trajectory

$$
9\to11\to13\to1.
$$

The complete valuation sequence is

$$
(2,2,6).
$$

The correction sequence is

$$
(1,3,1).
$$

The corresponding scaled trajectories are:

### Scaling exponent r = 1

$$
45\to55\to65\to5.
$$

### Scaling exponent r = 2

$$
225\to275\to325\to25.
$$

### Scaling exponent r = 3

$$
1125\to1375\to1625\to125.
$$

Every trajectory has capture time three.

The reduced peak is multiplied by the scaling factor.

| Exponent | Starting state | Reduced peak | Capture time |
|---:|---:|---:|---:|
| 0 | 9 | 13 | 3 |
| 1 | 45 | 65 | 3 |
| 2 | 225 | 325 | 3 |
| 3 | 1,125 | 1,625 | 3 |

The normalized peak ratio is always

$$
\frac{13}{9}.
$$

## 25. Numerical Illustration C — Capture by the Second Fixed Point

Consider the base trajectory

$$
27\to33\to41\to51\to63\to39\to3.
$$

The complete valuation sequence is

$$
(2,2,2,2,3,6).
$$

The correction sequence is

$$
(3,1,1,3,3,3).
$$

For scaling exponent one, the corresponding trajectory is

$$
135\to165\to205\to255\to315\to195\to15.
$$

For scaling exponent two,

$$
675\to825\to1025\to1275\to1575\to975\to75.
$$

For scaling exponent three,

$$
3375\to4125\to5125\to6375\to7875\to4875\to375.
$$

The capture time is six at every scaling level.

The base reduced peak is 63.

The corresponding scaled peak is

$$
63\cdot5^r.
$$

The peak iteration index is four.

## 26. Numerical Illustration D — Four-Step Capture

Consider the base trajectory

$$
31\to19\to23\to7\to1.
$$

Its complete valuation sequence is

$$
(3,2,4,5).
$$

For scaling exponent one,

$$
155\to95\to115\to35\to5.
$$

For scaling exponent two,

$$
775\to475\to575\to175\to25.
$$

For scaling exponent three,

$$
3875\to2375\to2875\to875\to125.
$$

The capture time remains four.

The first-descent stopping time remains one.

The maximum reduced state is the initial state at every scaling level.

These numerical trajectories illustrate the proved algebraic identities.

They are not independent large-scale computational evidence.

## 27. Exact Affine Orbit Recurrence

Let a base trajectory be

$$
y_0,y_1,\ldots,y_m.
$$

Define

$$
q_i=q(y_i)
$$

and

$$
a_i=\nu_2(5y_i-q_i).
$$

The exact base recurrence is

$$
2^{a_i}y_{i+1}=5y_i-q_i.
$$

For the corresponding scaled trajectory,

$$
x_i=5^r y_i.
$$

The scaled recurrence becomes

$$
\boxed{2^{a_i}x_{i+1}=5x_i-5^r q_i}
$$

The complete valuation sequence is unchanged.

Define the accumulated valuation

$$
A_m=\sum_{i=0}^{m-1}a_i.
$$

Define the partial valuation sums

$$
S_j=\sum_{i=0}^{j-1}a_i,\qquad S_0=0.
$$

Successive substitution gives the exact finite-orbit identity

$$
2^{A_m}x_m=5^m x_0-5^r\sum_{j=0}^{m-1}5^{m-1-j}q_j2^{S_j}.
$$

This is the scaled version of the base finite-orbit identity.

## 28. Exact Diophantine Cycle Identity

Suppose a scaled periodic orbit has length L.

Then

$$
x_L=x_0.
$$

Let

$$
A=\sum_{i=0}^{L-1}a_i.
$$

Applying the finite-orbit identity over one complete period gives

$$
2^A x_0=5^L x_0-5^r\sum_{j=0}^{L-1}5^{L-1-j}q_j2^{S_j}.
$$

Rearranging yields

$$
\boxed{(5^L-2^A)x_0=5^r\sum_{j=0}^{L-1}5^{L-1-j}q_j2^{S_j}}
$$

Consequently,

$$
x_0=5^r\frac{\sum_{j=0}^{L-1}5^{L-1-j}q_j2^{S_j}}{5^L-2^A}.
$$

The corresponding base cycle satisfies

$$
y_0=\frac{\sum_{j=0}^{L-1}5^{L-1-j}q_j2^{S_j}}{5^L-2^A}.
$$

Hence

$$
x_0=5^r y_0.
$$

The generalized family introduces no independent Diophantine cycle condition within the scaled domain.

The base integrality and branch-consistency conditions are transported exactly.

## 29. Strict Necessary Periodic-Orbit Inequality

Every correction q_j is positive.

Every term on the right-hand side of the scaled cycle identity is therefore positive.

Since the initial state is positive,

$$
5^L-2^A>0.
$$

Thus every positive periodic orbit must satisfy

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

Because every reduced step removes at least two factors of two,

$$
2\leq\frac AL\lt2.3219280949\ldots
$$

This necessary cycle restriction is independent of the scaling exponent.

It is not a sufficient condition for the existence of a periodic orbit.

## 30. Additional Valuation Restrictions on Periodic Orbits

Write each complete valuation as

$$
a_i=2+b_i,\qquad b_i\geq0.
$$

Then

$$
A=2L+\sum_{i=0}^{L-1}b_i.
$$

The strict periodic-orbit inequality implies

$$
\frac1L\sum_{i=0}^{L-1}b_i\lt\log_2 5-2.
$$

Numerically,

$$
\log_2 5-2\approx0.3219280949.
$$

Thus every hypothetical positive periodic orbit must have an average additional valuation strictly below approximately 0.321928.

Let H denote the number of steps whose complete valuation is at least three.

Then

$$
H\leq A-2L.
$$

Therefore,

$$
\frac HL\lt0.3219280949\ldots
$$

This additional elementary consequence constrains the valuation profiles of possible periodic orbits throughout the scaled family.

It does not independently exclude longer cycles.

## 31. Verification of the Scaled Fixed-Point Cycle Equations

For the first scaled fixed point,

$$
L=1,\qquad A=2,\qquad q_0=1.
$$

The scaled cycle identity becomes

$$
(5-4)x_0=5^r.
$$

Therefore,

$$
x_0=5^r.
$$

For the second scaled fixed point,

$$
L=1,\qquad A=2,\qquad q_0=3.
$$

The cycle identity becomes

$$
(5-4)x_0=3\cdot5^r.
$$

Therefore,

$$
x_0=3\cdot5^r.
$$

Both fixed points satisfy the exact general cycle equation.

Their mean complete valuation is two.

## 32. Preservation of Capture Times

Define the base displayed attractor set by

$$
\mathcal{A}_0=\{1,3\}.
$$

The corresponding scaled attractor set is

$$
\mathcal{A}_r=\{5^r,3\cdot5^r\}.
$$

For a captured base state y, define its capture time as

$$
\tau_0(y)=\min\{j\geq0:T_0^j(y)\in\mathcal{A}_0\}.
$$

The corresponding scaled capture time is

$$
\tau_r(x)=\min\{j\geq0:T_r^j(x)\in\mathcal{A}_r\}.
$$

By all-iterate conjugacy,

$$
\boxed{\tau_r(5^r y)=\tau_0(y)}
$$

The first entrance into the scaled attractor set occurs at exactly the same iteration as the first entrance into the base attractor set.

If a base trajectory never enters its displayed attractor set, its scaled counterpart also never enters the corresponding scaled attractor set.

## 33. Preservation of First-Descent Stopping Times

For a base state possessing a strict first descent, define

$$
\sigma_0(y)=\min\{j\geq1:T_0^j(y)\lt y\}.
$$

The scaled first-descent stopping time is

$$
\sigma_r(x)=\min\{j\geq1:T_r^j(x)\lt x\}.
$$

Multiplication by a positive constant preserves strict inequalities.

Therefore,

$$
T_r^j(5^r y)\lt5^r y
$$

if and only if

$$
T_0^j(y)\lt y.
$$

Consequently,

$$
\boxed{\sigma_r(5^r y)=\sigma_0(y)}
$$

If the first-lower base state is

$$
L_0(y)=T_0^{\sigma_0(y)}(y),
$$

then the corresponding scaled first-lower state is

$$
\boxed{L_r(5^r y)=5^r L_0(y)}
$$

The stopping-time index is invariant, while the first-lower state is multiplied by the scaling factor.

## 34. Preservation of Branch and Valuation Sequences

For every matched pair of trajectory states,

$$
x_j=5^r y_j.
$$

Branch invariance gives

$$
q(x_j)=q(y_j).
$$

Complete valuation invariance gives

$$
\nu_2(M_r(x_j))=\nu_2(M_0(y_j)).
$$

Thus corresponding trajectories have identical branch words:

$$
(q_0,q_1,\ldots,q_{m-1}).
$$

They also have identical complete valuation words:

$$
(a_0,a_1,\ldots,a_{m-1}).
$$

Consequently, their accumulated valuations are equal:

$$
A_m^{(r)}=A_m^{(0)}.
$$

Their maximum individual valuations are also equal.

Every statistic depending exclusively on the branch or valuation sequence is preserved under scaling.

## 35. Exact Scaling of Reduced Odd Peaks

For a captured base trajectory, define the reduced odd peak by

$$
P_0(y)=\max_{0\leq j\leq\tau_0(y)}T_0^j(y).
$$

The corresponding scaled peak is

$$
P_r(x)=\max_{0\leq j\leq\tau_r(x)}T_r^j(x).
$$

Using all-iterate conjugacy and capture-time invariance,

$$
P_r(5^r y)=\max_j(5^r T_0^j(y)).
$$

Because the scaling factor is positive,

$$
\boxed{P_r(5^r y)=5^r P_0(y)}
$$

The iteration index at which the maximum is first attained remains unchanged.

All indices attaining the maximum are preserved.

## 36. Exact Scaling of Raw Affine Peaks

For a captured trajectory requiring at least one reduced step, define the raw affine peak by

$$
Q_0(y)=\max_{0\leq j\lt\tau_0(y)}M_0(T_0^j(y)).
$$

For the scaled trajectory,

$$
Q_r(x)=\max_{0\leq j\lt\tau_r(x)}M_r(T_r^j(x)).
$$

By affine scaling,

$$
M_r(T_r^j(5^r y))=5^r M_0(T_0^j(y)).
$$

Therefore,

$$
\boxed{Q_r(5^r y)=5^r Q_0(y)}
$$

The raw affine peak and the reduced odd peak are distinct quantities.

Both scale by the same factor, while their attainment indices remain invariant.

## 37. Invariance of Normalized Orbit Geometry

For corresponding trajectories,

$$
x_j=5^r y_j
$$

and

$$
x_0=5^r y_0.
$$

Therefore,

$$
\boxed{\frac{x_j}{x_0}=\frac{y_j}{y_0}}
$$

The complete normalized orbit profile is invariant.

Similarly,

$$
\frac{P_r(5^r y)}{5^r y}=\frac{P_0(y)}{y}.
$$

The normalized raw affine peak also satisfies

$$
\frac{Q_r(5^r y)}{5^r y}=\frac{Q_0(y)}{y}.
$$

Consequently, the following quantities are preserved:

- Peak-to-start ratios.
- Relative growth factors.
- Relative contraction factors.
- Normalized trajectory profiles.
- Peak iteration indices.
- First-descent iteration indices.
- Relative first-lower values.

The scaling transformation changes absolute numerical magnitudes but not normalized orbit geometry.

## 38. Exact Transport of Basin Membership

Let B₀(1) and B₀(3) denote the two base basins.

A state belongs to B₀(1) if its forward orbit eventually reaches one.

A state belongs to B₀(3) if its forward orbit eventually reaches three.

The corresponding scaled basins are Bᵣ(5ʳ) and Bᵣ(3 × 5ʳ).

By conjugacy,

$$
5^r y\in B_r(5^r)\iff y\in B_0(1).
$$

Similarly,

$$
5^r y\in B_r(3\cdot5^r)\iff y\in B_0(3).
$$

Equivalently,

$$
\boxed{B_r(5^r)=5^r B_0(1)}
$$

and

$$
\boxed{B_r(3\cdot5^r)=5^r B_0(3)}
$$

The two captured basins remain disjoint.

Basin membership is transported bijectively.

Consequently, basin counts and relative basin proportions are identical on corresponding finite sets.

## 39. Summary of Orbit-Statistic Invariance

| Orbit quantity | Behavior under scaling |
|---|---|
| Residue branch | Invariant |
| Correction label q | Invariant |
| Absolute subtractive correction | Multiplied by 5ʳ |
| Complete two-adic valuation | Invariant |
| Complete valuation word | Invariant |
| Branch word | Invariant |
| Accumulated valuation | Invariant |
| Maximum individual valuation | Invariant |
| Capture time | Invariant |
| First-descent stopping time | Invariant |
| First-lower state | Multiplied by 5ʳ |
| Reduced odd peak | Multiplied by 5ʳ |
| Raw affine peak | Multiplied by 5ʳ |
| Peak iteration index | Invariant |
| Normalized orbit profile | Invariant |
| Peak-to-start ratio | Invariant |
| Minimal periodic-orbit length | Invariant |
| Basin membership | Transported bijectively |
| Basin counts on corresponding sets | Invariant |
| Relative finite basin proportions | Invariant |

This table summarizes the structural consequences of exact algebraic conjugacy.

## 40. Natural Two-Adic Valuation Distribution

The base residue model has the exact valuation distribution

$$
\boxed{P(a=k)=2^{-(k-1)},\qquad k\geq2}
$$

The corresponding tail distribution is

$$
P(a\geq k)=2^{-(k-2)}.
$$

The first probabilities are:

| Complete valuation | Probability | Percentage |
|---:|---:|---:|
| 2 | 1/2 | 50% |
| 3 | 1/4 | 25% |
| 4 | 1/8 | 12.5% |
| 5 | 1/16 | 6.25% |
| 6 | 1/32 | 3.125% |
| 7 | 1/64 | 1.5625% |
| 8 | 1/128 | 0.78125% |

The expected complete valuation is

$$
E[a]=\sum_{k=2}^{\infty}k2^{-(k-1)}.
$$

Evaluating gives

$$
\boxed{E[a]=3}
$$

Because complete valuations are invariant under scaling, the same relative residue distribution applies within every scaled domain.

This statement does not establish independence of successive valuations along deterministic trajectories.

## 41. Exact One-Step Multiplier Under Scaling

The scaled one-step ratio is

$$
\frac{T_r(x)}{x}=\frac{5-5^r q(x)/x}{2^a}.
$$

Substituting

$$
x=5^r y
$$

gives

$$
\frac{T_r(5^r y)}{5^r y}=\frac{5-q(y)/y}{2^a}.
$$

Therefore,

$$
\boxed{\frac{T_r(5^r y)}{5^r y}=\frac{T_0(y)}{y}}
$$

The normalized one-step multiplier is exactly invariant.

The finite-state correction becomes small when the normalized base state y becomes large.

Increasing r alone does not make the relative correction smaller because both the state and correction are multiplied by the same factor.

## 42. Negative Logarithmic Drift

The exact logarithmic increment is

$$
\log\frac{T_r(x)}x=\log5-a\log2+\log\left(1-\frac{5^r q(x)}{5x}\right).
$$

At corresponding states,

$$
\frac{5^r q(x)}{5x}=\frac{q(y)}{5y}.
$$

Consequently, the complete logarithmic increment is invariant under scaling.

For large normalized base states, the principal logarithmic increment is approximately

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

Thus

$$
\boxed{E[\Delta\log]\approx\log(5/8)}
$$

Numerically,

$$
\log(5/8)\approx-0.4700036292.
$$

The negative logarithmic drift supports the same probabilistic contraction heuristic at every scaling level.

It does not prove global convergence.

## 43. Arithmetic and Geometric Mean Multipliers

Define the idealized principal multiplier by

$$
M=\frac5{2^a}.
$$

Its arithmetic expectation under the natural residue model is

$$
E[M]=\sum_{k=2}^{\infty}\frac5{2^k}2^{-(k-1)}.
$$

Evaluating the series gives

$$
E[M]=\frac56.
$$

The geometric mean multiplier is

$$
\exp(E[\log M])=\frac58.
$$

The model quantities are therefore:

| Quantity | Exact value | Approximate value |
|---|---|---:|
| Mean complete valuation | 3 | 3.0000000000 |
| Mean additional valuation | 1 | 1.0000000000 |
| Arithmetic mean multiplier | 5/6 | 0.8333333333 |
| Geometric mean multiplier | 5/8 | 0.6250000000 |
| Mean logarithmic increment | log(5/8) | −0.4700036292 |
| Critical mean valuation | log₂ 5 | 2.3219280949 |

All these idealized residue-model quantities are independent of the scaling exponent.

## 44. Critical Average Valuation and Periodic Balance

The critical average valuation is

$$
a_{\mathrm{crit}}=\log_2 5.
$$

The residue-model expectation exceeds this threshold by

$$
3-\log_2 5\approx0.6780719051.
$$

For a scaled periodic orbit of length L, the exact logarithmic balance is

$$
0=L\log5-A\log2+\sum_{i=0}^{L-1}\log\left(1-\frac{5^r q_i}{5x_i}\right).
$$

Rearranging gives

$$
\frac AL=\log_2 5+\frac1{L\log2}\sum_{i=0}^{L-1}\log\left(1-\frac{5^r q_i}{5x_i}\right).
$$

Each logarithmic correction is negative.

Therefore,

$$
\frac AL\lt\log_2 5.
$$

The correction terms are identical to the corresponding base correction terms.

Hence the exact periodic balance is preserved under scaling.

## 45. Exact Base Inverse Branches

Suppose a base state y maps to a positive odd target z.

Then

$$
T_0(y)=z.
$$

For some complete valuation a of at least two,

$$
2^a z=5y-q(y).
$$

Solving for the predecessor gives

$$
y=\frac{2^a z+q(y)}5.
$$

The two inverse candidates are

$$
\boxed{y=\frac{2^a z+1}{5}}
$$

and

$$
\boxed{y=\frac{2^a z+3}{5}}
$$

The corresponding integrality conditions are

$$
2^a z\equiv4\pmod5
$$

and

$$
2^a z\equiv2\pmod5.
$$

For positive odd z and a of at least two, these congruences also ensure the correct odd residue branch.

The exact valuation is a because z is odd.

## 46. Exact Scaled Inverse Branches

Let the scaled target be

$$
w=5^r z.
$$

Suppose

$$
T_r(x)=w.
$$

Then

$$
2^a w=5x-5^r q(x).
$$

Solving for the predecessor gives

$$
x=\frac{2^a w+5^r q(x)}5.
$$

The two scaled inverse candidates are

$$
\boxed{x=\frac{2^a w+5^r}{5}}
$$

and

$$
\boxed{x=\frac{2^a w+3\cdot5^r}{5}}
$$

Substituting w gives

$$
x=5^r\frac{2^a z+1}{5}
$$

or

$$
x=5^r\frac{2^a z+3}{5}.
$$

Therefore,

$$
\boxed{x=5^r y}
$$

where y is the corresponding base predecessor.

The inverse integrality conditions must be applied to the normalized target z.

For positive scaling exponents, ordinary integrality of the displayed scaled candidate alone is not sufficient to guarantee membership in S_r.

## 47. Periodic Inverse-Exponent Arithmetic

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

The inverse exponent classes depend on the normalized target z.

| Target z modulo 5 | Correction 1: a modulo 4 | Correction 3: a modulo 4 |
|---:|---:|---:|
| 0 | None | None |
| 1 | 2 | 1 |
| 2 | 1 | 0 |
| 3 | 3 | 2 |
| 4 | 0 | 3 |

Only complete valuations of at least two are permitted.

The same modular inverse classification applies at every scaling level after normalization by 5ʳ.

## 48. Exact Transport of Predecessor Sets

Define the base predecessor set by

$$
P_0(z)=\{y\in S:T_0(y)=z\}.
$$

Define the scaled predecessor set by

$$
P_r(w)=\{x\in S_r:T_r(x)=w\}.
$$

Exact conjugacy gives

$$
\boxed{P_r(5^r z)=5^r P_0(z)}
$$

Every base predecessor corresponds to exactly one scaled predecessor.

Conversely, dividing any admissible scaled predecessor by 5ʳ recovers a base predecessor.

This correspondence extends recursively to predecessor sets at every finite depth.

Consequently, both inverse forests are exact scaled copies of their base counterparts.

## 49. Examples of Scaled Inverse Forests

Some immediate predecessors of the base fixed point one are

$$
1,\ 7,\ 13,\ 103,\ 205,\ 1639,\ldots
$$

Their scaled counterparts are obtained by multiplication by 5ʳ.

| Base predecessor | Complete valuation | r = 1 | r = 2 |
|---:|---:|---:|---:|
| 1 | 2 | 5 | 25 |
| 7 | 5 | 35 | 175 |
| 13 | 6 | 65 | 325 |
| 103 | 9 | 515 | 2,575 |
| 205 | 10 | 1,025 | 5,125 |
| 1,639 | 13 | 8,195 | 40,975 |

Some immediate predecessors of the base fixed point three are

$$
3,\ 5,\ 39,\ 77,\ 615,\ 1229,\ldots
$$

Their scaled counterparts are:

| Base predecessor | Complete valuation | r = 1 | r = 2 |
|---:|---:|---:|---:|
| 3 | 2 | 15 | 75 |
| 5 | 3 | 25 | 125 |
| 39 | 6 | 195 | 975 |
| 77 | 7 | 385 | 1,925 |
| 615 | 10 | 3,075 | 15,375 |
| 1,229 | 11 | 6,145 | 30,725 |

The first row of each table represents the fixed-point self-loop.

The remaining rows represent direct entry states into the corresponding basin.

## 50. Exact Image of the Scaled Map

The base affine numerator is never divisible by five.

Indeed,

$$
M_0(y)=5y-q(y)
$$

and q(y) is either one or three.

Removing powers of two cannot introduce a factor of five.

Consequently,

$$
5\nmid T_0(y).
$$

Conversely, the inverse congruences show that every positive odd target not divisible by five possesses admissible predecessors.

Thus the exact image of the base map is

$$
T_0(S)=\{z\in S:5\nmid z\}.
$$

By conjugacy,

$$
T_r(S_r)=5^r T_0(S).
$$

Equivalently,

$$
\boxed{T_r(S_r)=S_r\setminus S_{r+1}}
$$

Every output of T_r has five-adic valuation exactly r.

States divisible by 5 raised to the power r + 1 remain admissible initial states in S_r, but they cannot occur as outputs of T_r.

This is an additional elementary consequence of the exact inverse arithmetic and scaling identities.

## 51. Exact Counting of the Base and Scaled Domains

For a positive integer cutoff N, let A₀(N) count the positive odd integers strictly below N.

Then

$$
A_0(N)=\left\lfloor\frac N2\right\rfloor.
$$

Let Aᵣ(X) count the elements of S_r strictly below a positive integer cutoff X.

Since the elements of S_r are the odd multiples of 5ʳ,

$$
A_r(X)=\left\lfloor\frac{X+5^r-1}{2\cdot5^r}\right\rfloor.
$$

For corresponding integer cutoffs,

$$
\boxed{A_r(5^r N)=A_0(N)}
$$

The natural density of the scaled domain among all positive integers is

$$
d(S_r)=\frac1{2\cdot5^r}.
$$

The domains become progressively sparser as the scaling exponent increases.

Nevertheless, their corresponding finite sets contain exactly the same number of admissible states.

## 52. Exhaustive Finite Verification Inherited from the Base Paper

The original base computation exhaustively verified every positive odd starting value strictly below

$$
10^{11}.
$$

The total number of verified starting values was

$$
\boxed{50{,}000{,}000{,}000}
$$

Every tested base trajectory entered either one or three.

The reported base results were:

| Computational quantity | Base result |
|---|---:|
| Exclusive upper bound | 100,000,000,000 |
| Verified positive odd starts | 50,000,000,000 |
| Basin of fixed point 1 | 32,318,909,987 |
| Basin of fixed point 3 | 17,681,090,013 |
| Additional terminal cycles | 0 |
| Unsigned 128-bit overflow events | 0 |
| Maximum terminal stopping time | 192 |
| Maximum first-lower stopping time | 102 |
| Maximum reduced odd peak | 303,776,985,040,453 |
| Maximum raw affine numerator | 1,518,884,925,202,264 |

These are results of the archived base computation.

The generalized paper transfers these results algebraically rather than repeating the exhaustive scan.

## 53. Definition of the Corresponding Verified Sets

For every nonnegative integer r, define

$$
F_r=\{5^r y:y\in S,\ 1\leq y\lt10^{11}\}.
$$

Equivalently,

$$
F_r=\{x\in S_r:x\lt5^r10^{11}\}.
$$

The base verified set is

$$
F_0=\{y\in S:y\lt10^{11}\}.
$$

The scaling transformation gives a bijection

$$
\Phi_r:F_0\to F_r.
$$

Therefore,

$$
\boxed{|F_r|=50{,}000{,}000{,}000}
$$

for every nonnegative integer r.

The number of corresponding verified states does not increase with the scaling exponent.

Their absolute numerical magnitudes increase.

## 54. Finite Transfer Theorem

**Theorem — Transfer of the complete base verification.**

For every nonnegative integer r, every state in F_r eventually enters one of the two scaled fixed points:

$$
5^r,\qquad3\cdot5^r.
$$

**Proof.**

Every x in F_r has a unique representation

$$
x=5^r y
$$

where y belongs to the verified base set F₀.

The archived base computation establishes that the corresponding base trajectory enters either one or three.

By all-iterate conjugacy,

$$
T_r^j(x)=5^r T_0^j(y).
$$

Thus the scaled trajectory enters the corresponding scaled fixed point at exactly the same iteration.

The scaling bijection preserves the number of starts in each basin.

This proves the finite transfer statement.

The conclusion applies to the corresponding structured set F_r, not to all positive odd integers below its absolute upper bound.

## 55. Exact Preservation of Finite Basin Counts

The base basin counts are

$$
N_1=32{,}318{,}909{,}987
$$

and

$$
N_3=17{,}681{,}090{,}013.
$$

Their sum is

$$
N_1+N_3=50{,}000{,}000{,}000.
$$

For every scaling exponent, the same counts apply to the corresponding scaled fixed points.

| Exponent | First attractor | First basin count | Second attractor | Second basin count |
|---:|---:|---:|---:|---:|
| 0 | 1 | 32,318,909,987 | 3 | 17,681,090,013 |
| 1 | 5 | 32,318,909,987 | 15 | 17,681,090,013 |
| 2 | 25 | 32,318,909,987 | 75 | 17,681,090,013 |
| 3 | 125 | 32,318,909,987 | 375 | 17,681,090,013 |
| 4 | 625 | 32,318,909,987 | 1,875 | 17,681,090,013 |
| 5 | 3,125 | 32,318,909,987 | 9,375 | 17,681,090,013 |

The relative finite basin proportions remain

$$
64.637819974\%
$$

and

$$
35.362180026\%.
$$

The empirical basin vector is

$$
(0.64637819974,\ 0.35362180026).
$$

These proportions are exact finite frequencies on corresponding verified sets.

They are not proved limiting natural basin densities.

## 56. Corresponding Absolute Verification Cutoffs

The exclusive upper bound for the scaled verified set is

$$
U_r=5^r10^{11}.
$$

The corresponding cutoffs are:

| Exponent r | Scaling factor | Exclusive upper bound | Corresponding starts |
|---:|---:|---:|---:|
| 0 | 1 | 100,000,000,000 | 50,000,000,000 |
| 1 | 5 | 500,000,000,000 | 50,000,000,000 |
| 2 | 25 | 2,500,000,000,000 | 50,000,000,000 |
| 3 | 125 | 12,500,000,000,000 | 50,000,000,000 |
| 4 | 625 | 62,500,000,000,000 | 50,000,000,000 |
| 5 | 3,125 | 312,500,000,000,000 | 50,000,000,000 |
| 6 | 15,625 | 1,562,500,000,000,000 | 50,000,000,000 |
| 7 | 78,125 | 7,812,500,000,000,000 | 50,000,000,000 |
| 8 | 390,625 | 39,062,500,000,000,000 | 50,000,000,000 |

The last admissible starting state in F_r is

$$
5^r(10^{11}-1).
$$

These increasing absolute bounds do not represent additional exhaustive searches over all integers below those bounds.

They describe exact scaled copies of the original verified set.

## 57. Transfer of the Maximum Terminal Stopping-Time Record

The reported base maximum terminal stopping time is

$$
\tau_{\max}=192.
$$

It occurs at the base starting state

$$
y_0=86{,}568{,}413{,}515.
$$

The corresponding scaled record is

$$
\boxed{\tau_r(5^r y_0)=192}
$$

The record starting state becomes

$$
x_0=5^r\cdot86{,}568{,}413{,}515.
$$

| Exponent | Corresponding record start | Maximum terminal time |
|---:|---:|---:|
| 0 | 86,568,413,515 | 192 |
| 1 | 432,842,067,575 | 192 |
| 2 | 2,164,210,337,875 | 192 |
| 3 | 10,821,051,689,375 | 192 |
| 4 | 54,105,258,446,875 | 192 |
| 5 | 270,526,292,234,375 | 192 |

Because the scaling correspondence is bijective on the verified sets, the maximum remains exactly 192.

This is a finite record on F_r, not a global maximum over S_r.

## 58. Transfer of the Maximum First-Lower Stopping-Time Record

The reported base maximum first-lower stopping time is

$$
\sigma_{\max}=102.
$$

It occurs at

$$
y_0=25{,}450{,}479{,}209.
$$

The scaled record satisfies

$$
\boxed{\sigma_r(5^r y_0)=102}
$$

The corresponding starting states are:

| Exponent | Corresponding record start | Maximum first-lower time |
|---:|---:|---:|
| 0 | 25,450,479,209 | 102 |
| 1 | 127,252,396,045 | 102 |
| 2 | 636,261,980,225 | 102 |
| 3 | 3,181,309,901,125 | 102 |
| 4 | 15,906,549,505,625 | 102 |
| 5 | 79,532,747,528,125 | 102 |

The iteration count remains invariant.

The corresponding first-lower state is multiplied by 5ʳ.

## 59. Transfer of the Largest Reduced Odd Peak

The reported base maximum reduced odd peak is

$$
P_{\max}^{(0)}=303{,}776{,}985{,}040{,}453.
$$

The corresponding base starting state is

$$
y_0=62{,}483{,}301{,}665.
$$

For arbitrary r,

$$
\boxed{P_{\max}^{(r)}=5^r\cdot303{,}776{,}985{,}040{,}453}
$$

The corresponding record starting state is

$$
x_0=5^r\cdot62{,}483{,}301{,}665.
$$

| Exponent | Corresponding starting state | Maximum reduced odd peak |
|---:|---:|---:|
| 0 | 62,483,301,665 | 303,776,985,040,453 |
| 1 | 312,416,508,325 | 1,518,884,925,202,265 |
| 2 | 1,562,082,541,625 | 7,594,424,626,011,325 |
| 3 | 7,810,412,708,125 | 37,972,123,130,056,625 |
| 4 | 39,052,063,540,625 | 189,860,615,650,283,125 |
| 5 | 195,260,317,703,125 | 949,303,078,251,415,625 |

The absolute maximum increases geometrically with the scaling exponent.

Its attainment index and normalized peak-to-start ratio remain invariant.

## 60. Transfer of the Largest Raw Affine Numerator

The reported base maximum raw affine numerator is

$$
Q_{\max}^{(0)}=1{,}518{,}884{,}925{,}202{,}264.
$$

The corresponding scaled maximum is

$$
\boxed{Q_{\max}^{(r)}=5^r\cdot1{,}518{,}884{,}925{,}202{,}264}
$$

The record occurs on the corresponding scaled trajectory of the base peak-record start.

| Exponent | Maximum raw affine numerator |
|---:|---:|
| 0 | 1,518,884,925,202,264 |
| 1 | 7,594,424,626,011,320 |
| 2 | 37,972,123,130,056,600 |
| 3 | 189,860,615,650,283,000 |
| 4 | 949,303,078,251,415,000 |
| 5 | 4,746,515,391,257,075,000 |

The raw affine maximum must not be confused with the reduced odd maximum.

Both are transported exactly by the scaling transformation.

## 61. Consolidated Computational Record Transfer

| Record category | Base value | Scaled value |
|---|---:|---|
| Verified starts | 50,000,000,000 | Unchanged |
| First basin count | 32,318,909,987 | Unchanged |
| Second basin count | 17,681,090,013 | Unchanged |
| Maximum terminal time | 192 | Unchanged |
| Maximum first-lower time | 102 | Unchanged |
| Maximum reduced odd peak | 303,776,985,040,453 | Base value × 5ʳ |
| Maximum raw affine numerator | 1,518,884,925,202,264 | Base value × 5ʳ |
| Terminal-time record start | 86,568,413,515 | Base start × 5ʳ |
| First-lower record start | 25,450,479,209 | Base start × 5ʳ |
| Peak-record start | 62,483,301,665 | Base start × 5ʳ |
| Additional cycles on verified trajectories | 0 | None by conjugacy |

All transferred maxima follow from exact orbit correspondence and the reported base computational records.

No independent production scan is required to derive these mathematical consequences.

## 62. Arithmetic Precision and Overflow Interpretation

The original base production computation reported zero unsigned 128-bit overflow events.

This is a property of the original finite computation.

It must not be interpreted as a guarantee that every scaled state and scaled affine numerator fits within unsigned 128-bit arithmetic for arbitrary r.

The scaling factor is unbounded.

Consequently, sufficiently large scaling exponents produce absolute numerical values exceeding any fixed-width integer representation.

The exact mathematical conjugacy remains valid because it is an identity over integers, independent of machine representation.

A direct implementation of the scaled family should therefore use either:

- Arbitrary-precision integer arithmetic.
- Explicit overflow guards.
- Normalized base-state computation followed by exact rescaling.

The inherited absence of additional cycles is a dynamical consequence.

The absence of machine overflow in an independently executed scaled computation is a separate implementation-dependent question.

## 63. Why the Scaled Domain Restriction Is Essential

The conjugacy theorem is defined on

$$
S_r=5^r S.
$$

It requires every scaled state to possess the representation

$$
x=5^r y
$$

with y a positive odd integer.

Applying the displayed affine formulas to arbitrary positive odd integers outside S_r does not establish the same conjugacy.

For example, consider scaling exponent one and the odd state one.

This state does not belong to S₁.

The corresponding affine expression would be

$$
5\cdot1-5=0.
$$

The complete odd-part reduction is not defined at zero.

Similarly, some other states outside the scaled domain can produce negative affine numerators.

Thus the domain restriction is not merely a notational convention.

It is essential to positivity, closure, and the exact dynamical correspondence.

## 64. Finite Exclusion of Additional Cycles

The base computation resolved every positive odd starting value below 10¹¹ into one of the two displayed fixed points.

Consequently, assuming the correctness of the reported exhaustive computation, no additional positive base periodic orbit can contain a state in that verified interval.

By exact conjugacy, no additional scaled periodic orbit can contain a state in F_r.

Any hypothetical additional scaled cycle must correspond to a base cycle whose states lie outside the verified base interval.

This finite exclusion does not establish the global nonexistence of additional periodic orbits.

It also does not exclude exceptional nonperiodic trajectories outside the verified sets.

## 65. Global Scaled Two-Attractor Conjecture

**Conjecture — Universal scaled two-attractor convergence.**

For every nonnegative integer r and every state x in S_r, the orbit of x eventually enters exactly one of the two scaled fixed points.

Formally,

$$
\forall x\in S_r,\ \exists j\geq0:T_r^j(x)\in\{5^r,3\cdot5^r\}.
$$

If true, the conjecture would imply that:

- Every admissible scaled trajectory is eventually constant.
- The two scaled fixed points are the only positive periodic orbits in S_r.
- No admissible scaled trajectory diverges to infinity.
- No admissible scaled trajectory remains unbounded without capture.
- The two captured basins cover the complete scaled domain.

The conjecture remains open.

The exact conjugacy does not independently prove the unresolved global convergence of the base map.

## 66. Equivalence of the Global Convergence Conjectures

**Theorem — Global equivalence.**

For any fixed nonnegative integer r, the scaled Two-Attractor Conjecture holds on S_r if and only if the base Two-Attractor Conjecture holds on S.

**Proof.**

Suppose every base state eventually enters one or three.

Every scaled state is the image of a unique base state.

By all-iterate conjugacy, the corresponding scaled trajectory eventually enters 5ʳ or 3 × 5ʳ.

Conversely, suppose every state in S_r eventually enters one of its two scaled fixed points.

For an arbitrary base state y, consider its scaled image 5ʳy.

Dividing the scaled terminal identity by 5ʳ shows that the base trajectory enters one or three.

Therefore, the two conjectures are equivalent.

A proof for the base system would immediately prove the conjecture for every scaling level.

A counterexample in the base system would immediately generate a corresponding counterexample at every scaling level.

The scaling exponent is an exact algebraic symmetry rather than an independent source of global dynamics.

## 67. Limiting Basin Density Problem

The finite basin counts are preserved on corresponding sets.

However, the existence of limiting natural basin densities remains an independent mathematical question.

For a positive integer cutoff N, let b₀(i,N) denote the relative frequency of base starts below N that belong to the basin of i, where i is either one or three.

The corresponding scaled relative frequency satisfies

$$
b_r(5^r i,5^r N)=b_0(i,N).
$$

If the limiting relative base basin densities exist, then the corresponding relative scaled basin densities exist and have the same values.

The reported finite basin proportions do not establish the existence or exact values of these limits.

Relative densities within S_r must also be distinguished from absolute densities among all positive integers.

If a relative base basin density is p, its corresponding absolute scaled density among all positive integers is

$$
\frac{p}{2\cdot5^r}.
$$

This follows conditionally from the existence of the relevant base density.

## 68. Python Reference Implementation

The following standalone implementation provides a transparent arbitrary-precision reference model of the complete scaled family.

It supports:

- Base and scaled domain validation.
- Residue-dependent correction.
- Exact affine scaling.
- Complete two-adic reduction.
- Base and scaled forward iteration.
- Valuation-invariance checks.
- All-iterate conjugacy checks.
- Fixed-point verification.
- Capture-time calculation.
- First-descent calculation.
- Reduced and raw affine peak tracking.
- Inverse-branch enumeration.
- Verification of selected published record trajectories.

```python
from fractions import Fraction


BASE_ATTRACTORS = {1, 3}


def admissible(y):
    return (
        isinstance(y, int)
        and y > 0
        and y % 2 == 1
    )


def scale(r):
    if not isinstance(r, int) or r < 0:
        raise ValueError(
            "Scaling exponent must be a nonnegative integer"
        )

    return 5**r


def admissible_scaled(x, r):
    s = scale(r)

    return (
        admissible(x)
        and x % s == 0
    )


def correction(x):
    if not admissible(x):
        raise ValueError(
            "Positive odd integer required"
        )

    return x % 4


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


def M0(y):
    if not admissible(y):
        raise ValueError(
            "Inadmissible base state"
        )

    return 5 * y - correction(y)


def Mr(x, r):
    if not admissible_scaled(x, r):
        raise ValueError(
            "Inadmissible scaled state"
        )

    return 5 * x - scale(r) * correction(x)


def T0(y):
    return reduce2(M0(y))[0]


def Tr(x, r):
    return reduce2(Mr(x, r))[0]


def scaled_attractors(r):
    s = scale(r)

    return {s, 3 * s}


def orbit_statistics(start, r=0, cap=10**6):

    if not admissible_scaled(start, r):
        raise ValueError(
            "Inadmissible starting state"
        )

    attractors = scaled_attractors(r)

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

        if x in attractors:

            return {
                "start": start,
                "scale_exponent": r,
                "attractor": x,
                "capture_time": j,
                "first_lower_time": first_lower_time,
                "first_lower_value": first_lower_value,
                "peak": peak,
                "peak_step": peak_step,
                "raw_peak": raw_peak,
                "raw_peak_step": raw_peak_step,
                "peak_ratio": Fraction(peak, start),
                "total_valuation": sum(valuations),
                "valuation_word": valuations,
                "correction_word": corrections,
                "orbit": orbit
            }

        if j == cap:
            break

        q = correction(x)

        raw = Mr(x, r)

        if raw > raw_peak:
            raw_peak = raw
            raw_peak_step = j + 1

        x, a = reduce2(raw)

        assert a >= 2
        assert admissible_scaled(x, r)

        valuations.append(a)
        corrections.append(q)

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

        if x in seen and x not in attractors:
            raise RuntimeError(
                "Additional cycle detected"
            )

        seen.add(x)

    raise RuntimeError(
        "Iteration limit reached"
    )


def verify_fixed_points(max_r=10):

    for r in range(max_r + 1):

        s = scale(r)

        assert Tr(s, r) == s
        assert Tr(3 * s, r) == 3 * s

        assert valuation2(Mr(s, r)) == 2

        assert valuation2(
            Mr(3 * s, r)
        ) == 2

    print(
        "All selected scaled fixed points verified"
    )


def verify_conjugacy(
    limit=10**4,
    max_r=5,
    iterations=10
):

    checked_pairs = 0
    checked_iterates = 0

    for r in range(max_r + 1):

        s = scale(r)

        assert s % 4 == 1

        for y in range(1, limit, 2):

            x = s * y

            assert admissible_scaled(x, r)

            assert correction(x) == correction(y)

            assert Mr(x, r) == s * M0(y)

            assert valuation2(
                Mr(x, r)
            ) == valuation2(
                M0(y)
            )

            assert Tr(x, r) == s * T0(y)

            checked_pairs += 1

            base_state = y
            scaled_state = x

            for _ in range(iterations):

                base_state = T0(base_state)

                scaled_state = Tr(
                    scaled_state, r
                )

                assert (
                    scaled_state
                    == s * base_state
                )

                checked_iterates += 1

    print("Exact conjugacy checks passed")
    print("Checked pairs:", checked_pairs)
    print("Checked iterates:", checked_iterates)


def verify_orbit_transport(y, r):

    s = scale(r)

    base = orbit_statistics(y, 0)

    scaled = orbit_statistics(s * y, r)

    assert scaled["attractor"] == (
        s * base["attractor"]
    )

    assert scaled["capture_time"] == (
        base["capture_time"]
    )

    assert scaled["first_lower_time"] == (
        base["first_lower_time"]
    )

    if base["first_lower_value"] is not None:

        assert scaled["first_lower_value"] == (
            s * base["first_lower_value"]
        )

    else:

        assert scaled["first_lower_value"] is None

    assert scaled["peak"] == (
        s * base["peak"]
    )

    assert scaled["raw_peak"] == (
        s * base["raw_peak"]
    )

    assert scaled["peak_step"] == (
        base["peak_step"]
    )

    assert scaled["raw_peak_step"] == (
        base["raw_peak_step"]
    )

    assert scaled["peak_ratio"] == (
        base["peak_ratio"]
    )

    assert scaled["total_valuation"] == (
        base["total_valuation"]
    )

    assert scaled["valuation_word"] == (
        base["valuation_word"]
    )

    assert scaled["correction_word"] == (
        base["correction_word"]
    )

    assert scaled["orbit"] == [
        s * state
        for state in base["orbit"]
    ]

    return scaled


def predecessors(w, r=0, max_a=20):

    if not admissible_scaled(w, r):
        raise ValueError(
            "Inadmissible scaled target"
        )

    s = scale(r)

    z = w // s

    result = []

    for a in range(2, max_a + 1):

        for q in (1, 3):

            numerator = (2**a) * z + q

            if numerator % 5 != 0:
                continue

            y = numerator // 5

            if not admissible(y):
                continue

            if correction(y) != q:
                continue

            x = s * y

            assert admissible_scaled(x, r)

            assert Tr(x, r) == w

            assert valuation2(
                Mr(x, r)
            ) == a

            result.append((x, a, q))

    return sorted(result)


def verify_inverse_transport(
    limit=100,
    max_r=5,
    max_a=20
):

    for r in range(max_r + 1):

        s = scale(r)

        for z in range(1, limit, 2):

            base = predecessors(
                z, 0, max_a
            )

            scaled = predecessors(
                s * z, r, max_a
            )

            expected = sorted(
                (s * y, a, q)
                for y, a, q in base
            )

            assert scaled == expected

    print("Inverse-branch transport verified")


def verify_examples():

    examples = {
        5: [5, 3],
        9: [9, 11, 13, 1],
        27: [
            27, 33, 41, 51, 63, 39, 3
        ],
        31: [31, 19, 23, 7, 1]
    }

    for y, expected in examples.items():

        base = orbit_statistics(y)

        assert base["orbit"] == expected

        for r in range(6):

            verify_orbit_transport(y, r)

    print(
        "Example trajectories and orbit statistics verified"
    )


def verify_published_records(max_r=5):

    terminal_start = 86568413515

    descent_start = 25450479209

    peak_start = 62483301665

    terminal = orbit_statistics(
        terminal_start
    )

    descent = orbit_statistics(
        descent_start
    )

    peak = orbit_statistics(
        peak_start
    )

    assert terminal["capture_time"] == 192

    assert descent["first_lower_time"] == 102

    assert peak["peak"] == (
        303776985040453
    )

    assert peak["raw_peak"] == (
        1518884925202264
    )

    for r in range(max_r + 1):

        s = scale(r)

        terminal_scaled = verify_orbit_transport(
            terminal_start, r
        )

        descent_scaled = verify_orbit_transport(
            descent_start, r
        )

        peak_scaled = verify_orbit_transport(
            peak_start, r
        )

        assert (
            terminal_scaled["capture_time"]
            == 192
        )

        assert (
            descent_scaled["first_lower_time"]
            == 102
        )

        assert peak_scaled["peak"] == (
            s * 303776985040453
        )

        assert peak_scaled["raw_peak"] == (
            s * 1518884925202264
        )

    print(
        "Selected published record trajectories verified"
    )


def verify_finite_basins(limit=10**4, r=2):

    s = scale(r)

    base_counts = {1: 0, 3: 0}

    scaled_counts = {
        s: 0,
        3 * s: 0
    }

    for y in range(1, limit, 2):

        base = orbit_statistics(y, 0)

        scaled = orbit_statistics(s * y, r)

        base_counts[
            base["attractor"]
        ] += 1

        scaled_counts[
            scaled["attractor"]
        ] += 1

        assert scaled["attractor"] == (
            s * base["attractor"]
        )

    assert sum(base_counts.values()) == (
        limit // 2
    )

    assert scaled_counts[s] == (
        base_counts[1]
    )

    assert scaled_counts[3 * s] == (
        base_counts[3]
    )

    print("Finite basin transport verified")
    print("Base counts:", base_counts)
    print("Scaled counts:", scaled_counts)


if __name__ == "__main__":

    verify_fixed_points()

    verify_conjugacy(
        limit=10**4,
        max_r=5,
        iterations=10
    )

    verify_inverse_transport()

    verify_examples()

    verify_published_records()

    verify_finite_basins(
        limit=10**4,
        r=2
    )
```

The implementation uses Python arbitrary-precision integers.

It is an independent reference implementation for consistency checks and smaller finite computations.

It is not the original optimized production scanner.

The exact conjugacy is established by the algebraic proof, not by the number of successful finite consistency checks.

## 69. Expected Consistency-Verification Output

With the default conjugacy-verification parameters, the program examines five thousand positive odd base starts at each of six scaling levels.

The number of corresponding state pairs is

$$
6\cdot5000=30{,}000.
$$

The number of subsequent matched iterate comparisons is

$$
30{,}000\cdot10=300{,}000.
$$

The expected successful output includes:

    All selected scaled fixed points verified
    Exact conjugacy checks passed
    Checked pairs: 30000
    Checked iterates: 300000
    Inverse-branch transport verified
    Example trajectories and orbit statistics verified
    Selected published record trajectories verified
    Finite basin transport verified

The program additionally prints the independently computed finite basin counts.

This is an expected output specification, not a recorded execution log.

The consistency checks do not constitute a repetition of the fifty-billion-start production computation.

## 70. Computational Reproducibility and Archival Materials

The accompanying publication describes a computational reproducibility package containing:

| Archive component | Purpose |
|---|---|
| LaTeX manuscript source | Reproduction of the scientific paper |
| Independent Python verifier | Finite checks of exact scaling identities |
| Machine-readable JSON statement | Scaling rules and inherited base statistics |
| README documentation | Mathematical and computational instructions |
| SHA-256 checksums | Archive integrity verification |

The consistency verifier checks the identities

$$
M_r(5^r y)=5^r M_0(y)
$$

$$
\nu_2(M_r(5^r y))=\nu_2(M_0(y))
$$

and

$$
T_r(5^r y)=5^r T_0(y).
$$

It also checks several successive iterates and the two scaled fixed points.

The original archive should be obtained from:

https://zenodo.org/records/22770779

The original base production computation and its associated archival materials are available through the base publication:

https://zenodo.org/records/22752810

Files described in the publication are not assumed to be present in this GitHub directory unless separately uploaded.

## 71. Relationship to the Original Base Publication

The present research is a direct algebraic extension of:

**The Reduced 5k − 1(3)/4 Collatz-Type Domain with Two Observed Attractors: Algebraic Structure, Basin Statistics, Probabilistic Contraction, and Exhaustive Verification up to 10¹¹.**

Author: Farhad Banazadeh.

Base publication DOI:

https://doi.org/10.5281/zenodo.22752810

The base paper establishes the original arithmetic map, its displayed attractors, cycle identities, inverse arithmetic, probabilistic contraction model, and exhaustive finite computational results.

The generalized paper establishes that all these corresponding dynamical structures are transported through multiplication by arbitrary nonnegative integer powers of five.

| Feature | Base publication | Scaled-family publication |
|---|---|---|
| Scaling exponent | r = 0 | Arbitrary r ≥ 0 |
| State space | Positive odd integers | 5ʳ-scaled positive odd integers |
| Affine correction | q(y) | 5ʳq(x) |
| First fixed point | 1 | 5ʳ |
| Second fixed point | 3 | 3 × 5ʳ |
| Finite verification | Original exhaustive computation | Exact algebraic transfer |
| Verified starts | 50 billion | 50 billion per corresponding set |
| Valuation model | Base two-adic law | Exactly inherited |
| Global convergence | Open | Equivalent to the base conjecture |

The present work does not replace the base computational evidence.

It extends its mathematical applicability through an exact scaling theorem.

## 72. Mathematical Status and Logical Classification

| Mathematical statement | Status |
|---|---|
| Definition of the infinite scaled family | Exact |
| Bijection between base and scaled domains | Proved |
| Preservation of branch residues | Proved |
| Affine numerator scaling | Proved |
| Complete two-adic valuation invariance | Proved |
| Exact one-step algebraic conjugacy | Proved |
| Exact all-iterate conjugacy | Proved |
| Closure of every scaled domain | Proved |
| Functional-graph isomorphism | Consequence of conjugacy |
| Conjugacy between arbitrary scaling levels | Consequence of conjugacy |
| Two scaled fixed points | Proved |
| Uniqueness among scaled fixed points | Elementary consequence |
| General periodic-orbit bijection | Proved |
| Preservation of minimal periods | Proved |
| Scaled Diophantine cycle identity | Proved |
| Strict necessary periodic-orbit inequality | Proved |
| Capture-time invariance | Proved |
| First-descent stopping-time invariance | Proved |
| Branch and valuation sequence invariance | Proved |
| Absolute reduced peak scaling | Proved |
| Raw affine peak scaling | Proved |
| Normalized orbit-profile invariance | Proved |
| Basin membership transport | Proved |
| Exact inverse-branch transport | Proved |
| Exact inverse-forest transport | Proved |
| Exact image of the scaled map | Elementary consequence |
| Relative residue valuation distribution | Exactly inherited |
| Negative logarithmic drift | Probabilistic heuristic |
| Base exhaustive verification below 10¹¹ | Reported completed computation |
| Finite verification transfer | Proved from conjugacy and base results |
| Basin counts on corresponding finite sets | Exactly inherited |
| Computational record transfer | Exact algebraic consequence |
| Zero overflow in original base scan | Reported computational result |
| Zero overflow for arbitrary scaled machine arithmetic | Not established |
| Global equivalence of convergence conjectures | Proved |
| Global absence of additional cycles | Open |
| Global absence of divergent trajectories | Open |
| Existence of limiting basin densities | Open |
| Universal scaled two-attractor convergence | Conjectural |

Exact algebraic theorems, inherited finite computational results, probabilistic models, and unresolved global conjectures must remain logically distinct.

## 73. Conclusion

The infinite 5ʳ-scaled family associated with the reduced (5k − 1(3))/4 Collatz-type map is governed by an exact algebraic scaling symmetry.

For every nonnegative integer scaling exponent, the state space is

$$
S_r=5^r S.
$$

The scaled affine numerator is

$$
M_r(x)=5x-5^r q(x).
$$

The complete reduced map is

$$
\boxed{T_r(x)=\frac{5x-5^r q(x)}{2^{\nu_2(5x-5^r q(x))}}}
$$

The central conjugacy identity is

$$
\boxed{T_r(5^r y)=5^r T_0(y)}
$$

and its all-iterate extension is

$$
\boxed{T_r^j(5^r y)=5^r T_0^j(y)}
$$

The two base fixed points one and three become

$$
5^r,\qquad3\cdot5^r.
$$

All periodic orbits, minimal periods, branch sequences, complete valuation sequences, capture times, first-descent stopping times, and normalized orbit profiles are transported exactly.

Absolute reduced states, first-lower states, reduced peaks, and raw affine numerators are multiplied by 5ʳ.

The exhaustive base verification of

$$
50{,}000{,}000{,}000
$$

positive odd starting values below 10¹¹ transfers exactly to the corresponding scaled verified set F_r.

The finite basin counts remain

$$
32{,}318{,}909{,}987
$$

and

$$
17{,}681{,}090{,}013.
$$

The maximum terminal stopping time remains 192.

The maximum first-lower stopping time remains 102.

The absolute peak records are multiplied by the scaling factor.

These results establish a complete structural correspondence across the infinite family.

They do not constitute an independent proof of unrestricted global convergence.

The global Two-Attractor Conjecture remains exactly equivalent to the unresolved base conjecture.

The scaling exponent is therefore an exact algebraic symmetry, not a source of independent arithmetic dynamics.

## 74. Citation

Banazadeh, Farhad (2026). *A 5ʳ-Scaled Family of the Reduced 5k − 1(3)/4 Collatz-Type Map with Two Observed Attractors up to 10¹¹: Exact Algebraic Conjugacy, Two-Attractor Transport, Orbit-Statistic Invariance, and Transfer of the 10¹¹ Finite Verification*. Zenodo.

**DOI:** [10.5281/zenodo.22770779](https://doi.org/10.5281/zenodo.22770779)

### BibTeX

```bibtex
@misc{Banazadeh2026Scaled5kMinus13,
  author = {Banazadeh, Farhad},
  title = {A {$5^r$}-Scaled Family of the Reduced
           5k-1(3)/4 Collatz-Type Map with Two
           Observed Attractors up to {$10^{11}$}:
           Exact Algebraic Conjugacy,
           Two-Attractor Transport,
           Orbit-Statistic Invariance, and
           Transfer of the {$10^{11}$}
           Finite Verification},
  year = {2026},
  month = sep,
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22770779},
  url = {https://zenodo.org/records/22770779}
}
```

## 75. References

1. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *The American Mathematical Monthly*, 92(1), 3–23. [DOI: 10.1080/00029890.1985.11971528](https://doi.org/10.1080/00029890.1985.11971528).

2. Matthews, K., and Watts, A. (1985). A Markov approach to the generalized Syracuse algorithm. *Acta Arithmetica*, 45(1), 29–42. [DOI: 10.4064/aa-45-1-29-42](https://doi.org/10.4064/aa-45-1-29-42).

3. Carnielli, W. (2015). Some natural generalizations of the Collatz problem. *Applied Mathematics E-Notes*, 15, 207–215.

4. Banazadeh, F. (2026). The Reduced 5k − 1(3)/4 Collatz-Type Domain with Two Observed Attractors: Algebraic Structure, Basin Statistics, Probabilistic Contraction, and Exhaustive Verification up to 10¹¹. Zenodo. [DOI: 10.5281/zenodo.22752810](https://doi.org/10.5281/zenodo.22752810).

5. Banazadeh, F. (2026). A 5ʳ-Scaled Family of the Reduced 5k − 1(3)/4 Collatz-Type Map with Two Observed Attractors up to 10¹¹. Zenodo. [DOI: 10.5281/zenodo.22770779](https://doi.org/10.5281/zenodo.22770779).

## 76. Researcher Profiles and Resources

**Author:** Farhad Banazadeh

- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)
- **DataCite Commons:** [Researcher Profile](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- **Scaled-family publication:** [Zenodo 22770779](https://zenodo.org/records/22770779)
- **Base publication:** [Zenodo 22752810](https://zenodo.org/records/22752810)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)

## 77. Keywords

Collatz-type maps, generalized Collatz problem, Syracuse algorithm, reduced arithmetic maps, subtractive Collatz-type maps, (5k − 1(3))/4 domain, infinite scaled family, 5ʳ scaling, scaled arithmetic domains, algebraic scaling symmetry, exact algebraic conjugacy, all-iterate conjugacy, functional-graph isomorphism, residue-dependent affine transformations, positive odd integers, modular arithmetic, complete two-adic reduction, two-adic valuation invariance, branch invariance, arithmetic closure, fixed-point attractors, two-attractor systems, periodic-orbit transport, minimal-period preservation, Diophantine cycle identities, strict cycle inequalities, critical average valuation, valuation sequences, correction sequences, inverse branches, inverse congruences, predecessor sets, scaled inverse forests, exact image of arithmetic maps, basin membership, basin transport, basin statistics, finite basin frequencies, limiting basin densities, negative logarithmic drift, probabilistic contraction, arithmetic mean multiplier, geometric mean multiplier, capture times, first-descent stopping times, reduced odd peaks, raw affine numerator peaks, normalized orbit geometry, computational record transfer, inherited exhaustive verification, fifty billion starting values, 10¹¹ finite verification, arbitrary-precision arithmetic, computational number theory, arithmetic dynamics, discrete dynamical systems, global convergence equivalence, Two-Attractor Conjecture, reproducible mathematical research.

---

Original mathematical research and computational methodology by Farhad Banazadeh.

**Infinite 5ʳ-scaled family • Exact algebraic conjugacy • Two fixed-point attractors • Complete two-adic valuation invariance • Periodic-orbit and inverse-forest transport • Exact orbit-statistic preservation • Inherited verification of 50,000,000,000 starting values • Equivalent global convergence conjectures**
