
# A 5ʳ-Scaled Family of the Reduced (5k + 1(3))/4 Collatz-Type Map — V1

[![Research](https://img.shields.io/badge/Research-Number%20Theory-purple)](https://doi.org/10.5281/zenodo.22746283)
[![Dynamics](https://img.shields.io/badge/Dynamics-Collatz--Type-blue)](https://doi.org/10.5281/zenodo.22746283)
[![Scaling](https://img.shields.io/badge/Scaling-5%5Er-blue)](https://doi.org/10.5281/zenodo.22746283)
[![Conjugacy](https://img.shields.io/badge/Algebraic%20Conjugacy-Proved-brightgreen)](https://doi.org/10.5281/zenodo.22746283)
[![Attractors](https://img.shields.io/badge/Observed%20Attractors-4-orange)](https://doi.org/10.5281/zenodo.22746283)
[![Cycle Preservation](https://img.shields.io/badge/Cycle%20Preservation-Exact-brightgreen)](https://doi.org/10.5281/zenodo.22746283)
[![Verification](https://img.shields.io/badge/Inherited%20Verification-10%5E10-brightgreen)](https://doi.org/10.5281/zenodo.22746283)
[![Verified Starts](https://img.shields.io/badge/Inherited%20Starts-5%20Billion-brightgreen)](https://doi.org/10.5281/zenodo.22746283)
[![Base OEIS](https://img.shields.io/badge/Base%20OEIS-A401143-blue)](https://oeis.org/A401143)
[![Global Convergence](https://img.shields.io/badge/Global%20Convergence-Open-yellow)](https://doi.org/10.5281/zenodo.22746283)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22746283.svg)](https://doi.org/10.5281/zenodo.22746283)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39?logo=orcid)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-181717?logo=github)](https://github.com/FarhadBanazadeh)

## Publication and Research Information

**A 5ʳ-Scaled Family of the Reduced 5k + 1(3)/4 Collatz-Type Map**

*Exact Algebraic Conjugacy, Four-Cycle Preservation, Orbit-Statistic Invariance, and Transfer of the 10¹⁰ Finite Verification*

- **Author:** [Farhad Banazadeh](https://orcid.org/0009-0004-7023-0298)
- **Affiliation:** Independent Researcher
- **Manuscript date:** September 14, 2026
- **Version:** V1
- **Zenodo record:** [22746283](https://zenodo.org/records/22746283)
- **DOI:** [10.5281/zenodo.22746283](https://doi.org/10.5281/zenodo.22746283)
- **Base publication:** [10.5281/zenodo.22726453](https://doi.org/10.5281/zenodo.22726453)
- **Related base OEIS entry:** [A401143](https://oeis.org/A401143)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)
- **Research fields:** Number Theory, Arithmetic Dynamics, Computational Mathematics, and Discrete Dynamical Systems

---

## 1. Research Overview

This research develops an infinite family of scaled arithmetic dynamical systems associated with the reduced (5k + 1(3))/4 Collatz-type map.

The underlying base system is associated with OEIS entry [A401143](https://oeis.org/A401143).

The base transformation acts on the positive odd integers and uses two positive residue-dependent affine corrections, namely one and three.

The present generalization replaces these corrections by

$$
5^r,\qquad 3\cdot5^r
$$

for every nonnegative integer r.

Simultaneously, the state space is multiplied by the same scaling factor.

The central result is an exact algebraic conjugacy between the original arithmetic map and every member of its scaled family.

Consequently, scaling creates no independent dynamical system up to conjugacy.

The principal contributions include:

- Construction of an infinite family of scaled arithmetic domains.
- Exact preservation of residue-dependent branch selection.
- Exact affine scaling.
- Complete two-adic valuation invariance.
- Algebraic conjugacy for every nonnegative scaling exponent.
- Exact correspondence of all forward iterates.
- Preservation of periodic orbits and minimal periods.
- Transport of one fixed point and three observed period-three cycles.
- Preservation of capture times and first-descent stopping times.
- Scaling of absolute orbit peaks and first-lower values.
- Invariance of normalized orbit profiles.
- Exact transport of inverse branches and basin forests.
- Preservation of finite basin counts and proportions.
- Transfer of the exhaustive five-billion-start base verification.
- Logical equivalence of the base and scaled global convergence conjectures.

The scaling theorem is unconditional.

The global Four-Attractor Conjecture remains unresolved.

## 2. Definition of the Base Arithmetic Domain

Let S denote the positive odd integers:

$$
S=\{1,3,5,7,9,11,\ldots\}
$$

Every admissible base state belongs to exactly one of the two odd residue classes modulo four.

$$
y\equiv1\pmod4
$$

or

$$
y\equiv3\pmod4
$$

The base arithmetic system is closed on this state space.

## 3. Base Residue-Dependent Correction

The correction function is defined by the following rule.

| Residue of y modulo 4 | Correction c(y) |
|---:|---:|
| 1 | 3 |
| 3 | 1 |

Equivalently,

$$
\boxed{c(y)=4-(y\bmod4)}
$$

The correction is always strictly positive.

$$
c(y)\in\{1,3\}
$$

The branch selection is deterministic and depends only on the current state modulo four.

## 4. Base Affine Numerator

Define the base affine numerator by

$$
M_0(y)=5y+c(y)
$$

The two affine branches are

$$
5y+3
$$

and

$$
5y+1
$$

The first branch applies when y is congruent to one modulo four.

The second branch applies when y is congruent to three modulo four.

## 5. Complete Two-Adic Reduction

Define the complete two-adic valuation by

$$
a_0(y)=\nu_2(M_0(y))
$$

The base reduced map is

$$
\boxed{T_0(y)=\frac{M_0(y)}{2^{a_0(y)}}}
$$

Equivalently,

$$
T_0(y)=\frac{5y+c(y)}{2^{\nu_2(5y+c(y))}}
$$

Every admissible affine numerator is divisible by at least four.

Consequently,

$$
a_0(y)\geq2
$$

All remaining powers of two are removed.

One complete affine operation followed by complete two-adic reduction counts as one reduced iteration.

## 6. Arithmetic Closure of the Base Map

If

$$
y=4m+1
$$

then

$$
5y+3=4(5m+2)
$$

If

$$
y=4m+3
$$

then

$$
5y+1=4(5m+4)
$$

In both cases, the affine numerator is a positive multiple of four.

Complete removal of powers of two produces a positive odd integer.

Therefore,

$$
\boxed{T_0(S)\subseteq S}
$$

## 7. Definition of the Scaling Parameter

Let r be an arbitrary nonnegative integer.

$$
r=0,1,2,3,\ldots
$$

Define the scaling factor by

$$
s_r=5^r
$$

The first scaling factors are:

| r | Scaling factor |
|---:|---:|
| 0 | 1 |
| 1 | 5 |
| 2 | 25 |
| 3 | 125 |
| 4 | 625 |
| 5 | 3,125 |
| 6 | 15,625 |
| 7 | 78,125 |
| 8 | 390,625 |
| 9 | 1,953,125 |
| 10 | 9,765,625 |

There is no upper mathematical restriction on r.

The theorem applies to every finite nonnegative integer exponent.

## 8. Definition of the Scaled State Space

For every nonnegative integer r, define

$$
\boxed{S_r=5^rS}
$$

Equivalently,

$$
S_r=\{5^r,3\cdot5^r,5\cdot5^r,7\cdot5^r,\ldots\}
$$

Every scaled state has a unique representation

$$
x=5^r y,\qquad y\in S
$$

The scaled domain consists of positive odd multiples of the scaling factor.

| r | Initial admissible states |
|---:|---|
| 0 | 1, 3, 5, 7, 9, 11, ... |
| 1 | 5, 15, 25, 35, 45, 55, ... |
| 2 | 25, 75, 125, 175, 225, 275, ... |
| 3 | 125, 375, 625, 875, 1125, ... |
| 4 | 625, 1875, 3125, 4375, ... |

The restriction to the scaled state space is essential to the exact conjugacy theorem.

## 9. Natural Density of the Scaled Domain

The base domain contains one half of all positive integers.

Multiplication by the scaling factor increases the spacing between successive admissible states.

The natural density of the scaled domain among all positive integers is

$$
\boxed{d(S_r)=\frac{1}{2\cdot5^r}}
$$

Among positive odd integers, its relative natural density is

$$
\frac1{5^r}
$$

| r | Natural density among positive integers |
|---:|---:|
| 0 | 1/2 |
| 1 | 1/10 |
| 2 | 1/50 |
| 3 | 1/250 |
| 4 | 1/1250 |
| 5 | 1/6250 |

This density identity is an elementary consequence of the definition of the scaled domain.

It does not describe the relative densities of individual attractor basins.

## 10. Preservation of Residues Modulo Four

Since

$$
5\equiv1\pmod4
$$

we have

$$
\boxed{5^r\equiv1\pmod4}
$$

for every nonnegative integer r.

Consequently,

$$
5^r y\equiv y\pmod4
$$

Multiplication by the scaling factor preserves the residue class used to select the affine correction.

Thus,

$$
\boxed{c(5^r y)=c(y)}
$$

This identity is the first essential ingredient of the algebraic conjugacy.

## 11. Scaled Affine Numerator

For every admissible scaled state, define

$$
\boxed{M_r(x)=5x+5^r c(x)}
$$

The two scaled affine branches are:

| Residue of x modulo 4 | Scaled correction | Affine numerator |
|---:|---|---|
| 1 | 3 times 5ʳ | 5x + 3 times 5ʳ |
| 3 | 5ʳ | 5x + 5ʳ |

The generalized affine expressions are therefore

$$
5x+3\cdot5^r
$$

and

$$
5x+5^r
$$

The multiplier remains five.

Only the correction magnitudes and state space are scaled.

## 12. Forced First Compression

The mandatory first compression has the two forms

$$
\frac{5x+3\cdot5^r}{4}
$$

and

$$
\frac{5x+5^r}{4}
$$

The applicable expression is determined by the current state modulo four.

Both expressions are positive integers on their respective admissible branches.

However, the first compression alone is not the complete reduced transformation.

All additional factors of two must also be removed.

## 13. Definition of the Complete Scaled Map

Define

$$
a_r(x)=\nu_2(M_r(x))
$$

The complete scaled transformation is

$$
\boxed{T_r(x)=\frac{5x+5^r c(x)}{2^{\nu_2(5x+5^r c(x))}}}
$$

Equivalently,

$$
T_r(x)=\frac{M_r(x)}{2^{a_r(x)}}
$$

For r equal to zero, the scaled map reduces exactly to the base map.

$$
T_r=T_0\qquad\mathrm{when}\qquad r=0
$$

## 14. Exact Affine Scaling Lemma

**Lemma 1 — Affine scaling.**

For every nonnegative integer r and every positive odd base state y,

$$
\boxed{M_r(5^r y)=5^r M_0(y)}
$$

### Proof

Residue preservation gives

$$
c(5^r y)=c(y)
$$

Therefore,

$$
M_r(5^r y)=5(5^r y)+5^r c(5^r y)
$$

Substituting the preserved correction,

$$
M_r(5^r y)=5(5^r y)+5^r c(y)
$$

Factoring out the scaling factor,

$$
M_r(5^r y)=5^r(5y+c(y))
$$

Since

$$
M_0(y)=5y+c(y)
$$

we obtain

$$
M_r(5^r y)=5^r M_0(y)
$$

This proves the affine scaling identity.

## 15. Complete Two-Adic Valuation Invariance

**Lemma 2 — Valuation invariance.**

For every nonzero integer n and every nonnegative integer r,

$$
\boxed{\nu_2(5^r n)=\nu_2(n)}
$$

### Proof

The scaling factor is odd.

$$
\gcd(5^r,2)=1
$$

Multiplication by an odd integer introduces no additional factors of two.

Consequently,

$$
\nu_2(5^r n)=\nu_2(n)
$$

Combining this identity with affine scaling gives

$$
\boxed{\nu_2(M_r(5^r y))=\nu_2(M_0(y))}
$$

Corresponding base and scaled transitions remove exactly the same number of factors of two.

## 16. Arithmetic Closure of the Scaled Map

The affine scaling identity gives

$$
M_r(5^r y)=5^r M_0(y)
$$

Since the scaling factor is odd, complete two-adic reduction preserves that factor.

The reduced result is therefore a positive odd multiple of the scaling factor.

Consequently,

$$
\boxed{T_r(S_r)\subseteq S_r}
$$

Every scaled arithmetic domain is invariant under its corresponding reduced transformation.

## 17. The Scaling Bijection

Define the scaling map by

$$
\Phi_r:S\to S_r
$$

with

$$
\boxed{\Phi_r(y)=5^r y}
$$

Its inverse is

$$
\boxed{\Phi_r^{-1}(x)=\frac{x}{5^r}}
$$

The scaling map is injective because multiplication by a positive nonzero integer is injective.

It is surjective onto the scaled domain by definition.

Therefore, the scaling map is a bijection.

## 18. Exact One-Step Algebraic Conjugacy

**Theorem 1 — One-step conjugacy.**

For every nonnegative integer r and every positive odd integer y,

$$
\boxed{T_r(5^r y)=5^r T_0(y)}
$$

### Proof

By the affine scaling lemma,

$$
M_r(5^r y)=5^r M_0(y)
$$

By valuation invariance,

$$
\nu_2(M_r(5^r y))=\nu_2(M_0(y))
$$

Consequently,

$$
T_r(5^r y)=\frac{5^r M_0(y)}{2^{\nu_2(M_0(y))}}
$$

Factoring out the scaling factor,

$$
T_r(5^r y)=5^r\frac{M_0(y)}{2^{\nu_2(M_0(y))}}
$$

Therefore,

$$
\boxed{T_r(5^r y)=5^r T_0(y)}
$$

In composition notation,

$$
\boxed{T_r\circ\Phi_r=\Phi_r\circ T_0}
$$

Equivalently,

$$
\boxed{T_r=\Phi_r\circ T_0\circ\Phi_r^{-1}}
$$

The two systems are exactly algebraically conjugate.

## 19. Commutative Structure

The conjugacy can be represented by the following diagram:

```text
         T0
    S --------> S
    |           |
    | Phi_r     | Phi_r
    |           |
    v           v
    Sr -------> Sr
         Tr
```

Both routes produce the same result.

Scaling before iteration is equivalent to iteration before scaling.

This equality holds for every admissible state and every nonnegative scaling exponent.

## 20. Exact Conjugacy of All Iterates

**Theorem 2 — All-iterate conjugacy.**

For every nonnegative integer j,

$$
\boxed{T_r^j(5^r y)=5^r T_0^j(y)}
$$

### Proof by induction

For zero iterations,

$$
T_r^0(5^r y)=5^r y
$$

Assume

$$
T_r^j(5^r y)=5^r T_0^j(y)
$$

Then

$$
T_r^{j+1}(5^r y)=T_r(5^r T_0^j(y))
$$

Applying the one-step conjugacy gives

$$
T_r^{j+1}(5^r y)=5^r T_0^{j+1}(y)
$$

The identity follows for every nonnegative integer j.

This establishes exact orbit-by-orbit equivalence.

It is not an approximation or an empirical observation.

## 21. Conjugacy Between Arbitrary Scaling Levels

Let p and r be two nonnegative scaling exponents.

Define

$$
\Psi_{p,r}=\Phi_r\circ\Phi_p^{-1}
$$

For an admissible state at scaling level p,

$$
\Psi_{p,r}(x)=\frac{5^r x}{5^p}
$$

The quotient is an integer on the specified domain.

The corresponding transformations satisfy

$$
T_r\circ\Psi_{p,r}=\Psi_{p,r}\circ T_p
$$

Thus every pair of members of the scaled family is algebraically conjugate.

This is a direct consequence of the base conjugacy theorem.

## 22. Why the Scaled Domain Is Essential

The conjugacy theorem concerns the domain

$$
S_r=5^r S
$$

It does not assert equivalent dynamics on all positive odd integers under the scaled affine formulas.

If an odd state is not divisible by the scaling factor, the required normalized base state is not an integer.

For example, consider scaling level one and the odd state one.

This state does not belong to the scaled domain.

The scaled affine expression would give

$$
5(1)+15=20
$$

Complete two-adic reduction gives five.

Although this operation is arithmetically meaningful, it is outside the domain of the conjugacy theorem.

The distinction between an affine formula and its specified arithmetic state space is fundamental.

## 23. The Four Displayed Base Attractors

The base map contains the following four explicitly verified periodic components.

### Fixed point

$$
1\to1
$$

### First three-cycle

$$
31\to39\to49\to31
$$

### Second three-cycle

$$
37\to47\to59\to37
$$

### Third three-cycle

$$
61\to77\to97\to61
$$

| Attractor label | Periodic states | Minimal period |
|---:|---|---:|
| 1 | 1 | 1 |
| 31 | 31, 39, 49 | 3 |
| 37 | 37, 47, 59 | 3 |
| 61 | 61, 77, 97 | 3 |

The four displayed periodic components contain ten distinct states.

Their existence is established exactly.

Their global exhaustiveness remains conjectural.

## 24. General Cycle Bijection Theorem

**Theorem 3 — Cycle preservation.**

Every base periodic orbit corresponds to exactly one scaled periodic orbit.

If

$$
T_0^L(y)=y
$$

then

$$
T_r^L(5^r y)=5^r T_0^L(y)
$$

Therefore,

$$
T_r^L(5^r y)=5^r y
$$

Conversely, if

$$
T_r^L(x)=x
$$

for an admissible scaled state, write

$$
x=5^r y
$$

The all-iterate conjugacy gives

$$
5^r T_0^L(y)=5^r y
$$

Dividing by the scaling factor yields

$$
T_0^L(y)=y
$$

Thus periodic orbits correspond in both directions.

No scaled periodic orbit can exist inside the scaled domain without a corresponding base periodic orbit.

## 25. Preservation of Minimal Cycle Length

Suppose a base state has minimal period L.

Its scaled image returns to itself after L iterations.

If the scaled image returned after a smaller positive number of iterations, division by the scaling factor would produce a smaller base period.

This would contradict the minimality of L.

Consequently,

$$
\boxed{L_r=L_0}
$$

Every minimal cycle length is preserved exactly.

The theorem applies to both the four displayed attractors and any hypothetical additional periodic orbit.

## 26. The Scaled Fixed Point

The base fixed point is transported to

$$
\boxed{x=5^r}
$$

Direct verification gives

$$
M_r(5^r)=5\cdot5^r+3\cdot5^r
$$

Therefore,

$$
M_r(5^r)=8\cdot5^r
$$

Since the scaling factor is odd,

$$
\nu_2(8\cdot5^r)=3
$$

Consequently,

$$
T_r(5^r)=\frac{8\cdot5^r}{8}=5^r
$$

The complete valuation of the fixed-point transition is always three.

## 27. Uniqueness of the Scaled Fixed Point

The uniqueness of the positive base fixed point follows from

$$
(2^a-5)y=c(y)
$$

Since both sides are positive, the complete valuation must be at least three.

For a equal to three,

$$
3y=c(y)
$$

The only positive integer solution is one.

For a of at least four, the coefficient on the left exceeds either possible correction.

Therefore, the base map has exactly one positive fixed point.

By conjugacy, the scaled map also has exactly one fixed point inside its specified domain:

$$
\boxed{x=5^r}
$$

This elementary consequence does not exclude additional cycles of greater length.

## 28. The First Scaled Three-Cycle

The first nontrivial periodic component becomes

$$
\boxed{31\cdot5^r\to39\cdot5^r\to49\cdot5^r\to31\cdot5^r}
$$

The exact affine transitions are

$$
M_r(31\cdot5^r)=156\cdot5^r
$$

$$
M_r(39\cdot5^r)=196\cdot5^r
$$

$$
M_r(49\cdot5^r)=248\cdot5^r
$$

The complete valuation word remains

$$
(2,2,3)
$$

The normalized correction word remains

$$
(1,1,3)
$$

The total complete valuation over one period remains seven.

## 29. The Second Scaled Three-Cycle

The second nontrivial periodic component becomes

$$
\boxed{37\cdot5^r\to47\cdot5^r\to59\cdot5^r\to37\cdot5^r}
$$

The exact affine transitions are

$$
M_r(37\cdot5^r)=188\cdot5^r
$$

$$
M_r(47\cdot5^r)=236\cdot5^r
$$

$$
M_r(59\cdot5^r)=296\cdot5^r
$$

The complete valuation word remains

$$
(2,2,3)
$$

The normalized correction word remains

$$
(3,1,1)
$$

The minimal period remains three.

## 30. The Third Scaled Three-Cycle

The third nontrivial periodic component becomes

$$
\boxed{61\cdot5^r\to77\cdot5^r\to97\cdot5^r\to61\cdot5^r}
$$

The exact affine transitions are

$$
M_r(61\cdot5^r)=308\cdot5^r
$$

$$
M_r(77\cdot5^r)=388\cdot5^r
$$

$$
M_r(97\cdot5^r)=488\cdot5^r
$$

The complete valuation word remains

$$
(2,2,3)
$$

The normalized correction word remains

$$
(3,3,3)
$$

The minimal period remains three.

## 31. Explicit Scaled Attractors Across Several Levels

| r | Fixed point | First three-cycle | Second three-cycle | Third three-cycle |
|---:|---:|---|---|---|
| 0 | 1 | 31, 39, 49 | 37, 47, 59 | 61, 77, 97 |
| 1 | 5 | 155, 195, 245 | 185, 235, 295 | 305, 385, 485 |
| 2 | 25 | 775, 975, 1225 | 925, 1175, 1475 | 1525, 1925, 2425 |
| 3 | 125 | 3875, 4875, 6125 | 4625, 5875, 7375 | 7625, 9625, 12125 |
| 4 | 625 | 19375, 24375, 30625 | 23125, 29375, 36875 | 38125, 48125, 60625 |

Every row is obtained by exact multiplication of the base attractors.

These are theorem-level consequences of conjugacy, not independently discovered cycles.

## 32. Preservation of Valuation and Correction Words

Let corresponding trajectories be

$$
y_j=T_0^j(y)
$$

and

$$
x_j=T_r^j(5^r y)
$$

Then

$$
x_j=5^r y_j
$$

For every matched iteration,

$$
c(x_j)=c(y_j)
$$

and

$$
a_r(x_j)=a_0(y_j)
$$

Consequently, the entire normalized correction word and complete valuation word are preserved.

| Attractor | Valuation word | Normalized correction word |
|---:|---|---|
| Fixed point | (3,) | (3,) |
| First three-cycle | (2, 2, 3) | (1, 1, 3) |
| Second three-cycle | (2, 2, 3) | (3, 1, 1) |
| Third three-cycle | (2, 2, 3) | (3, 3, 3) |

The actual affine correction magnitudes are multiplied by the scaling factor.

The branch labels themselves are unchanged.

## 33. Explicit Corresponding Transient Trajectories

Consider the base trajectory

$$
5\to7\to9\to3\to1
$$

At scaling level one, the corresponding trajectory is

$$
25\to35\to45\to15\to5
$$

At scaling level two,

$$
125\to175\to225\to75\to25
$$

At scaling level three,

$$
625\to875\to1125\to375\to125
$$

The complete valuation word is identical in every case:

$$
(2,2,4,4)
$$

The normalized correction word is

$$
(3,1,3,1)
$$

The capture time remains four.

The reduced odd peak is multiplied by the scaling factor.

## 34. Examples of Capture by the Three Nontrivial Cycles

### First cycle

The base transition

$$
99\to31
$$

becomes

$$
99\cdot5^r\to31\cdot5^r
$$

### Second cycle

The base transient trajectory

$$
23\to29\to37
$$

becomes

$$
23\cdot5^r\to29\cdot5^r\to37\cdot5^r
$$

### Third cycle

The base transition

$$
195\to61
$$

becomes

$$
195\cdot5^r\to61\cdot5^r
$$

The respective capture times remain one, two, and one.

These examples illustrate exact basin transport.

## 35. Exact Finite-Orbit Recurrence

For a base trajectory, write

$$
2^{a_i}y_{i+1}=5y_i+c_i
$$

where

$$
a_i=\nu_2(5y_i+c_i)
$$

and

$$
c_i=c(y_i)
$$

For the corresponding scaled trajectory,

$$
x_i=5^r y_i
$$

Multiplication of the base recurrence by the scaling factor gives

$$
\boxed{2^{a_i}x_{i+1}=5x_i+5^r c_i}
$$

Define the accumulated valuation over m steps by

$$
A_m=\sum_{i=0}^{m-1}a_i
$$

and the partial valuation sums by

$$
S_j=\sum_{i=0}^{j-1}a_i,\qquad S_0=0
$$

Successive substitution gives

$$
2^{A_m}x_m=5^m x_0+5^r\sum_{j=0}^{m-1}5^{m-1-j}c_j2^{S_j}
$$

This exact identity applies to every finite scaled trajectory.

## 36. Exact Scaled Diophantine Cycle Identity

Suppose a scaled periodic orbit has length L.

Then

$$
x_L=x_0
$$

Define

$$
A=\sum_{i=0}^{L-1}a_i
$$

Applying the finite-orbit recurrence over one full period yields

$$
2^A x_0=5^L x_0+5^r\sum_{j=0}^{L-1}5^{L-1-j}c_j2^{S_j}
$$

Rearranging gives the exact scaled cycle identity:

$$
\boxed{(2^A-5^L)x_0=5^r\sum_{j=0}^{L-1}5^{L-1-j}c_j2^{S_j}}
$$

Equivalently,

$$
x_0=5^r\frac{\sum_{j=0}^{L-1}5^{L-1-j}c_j2^{S_j}}{2^A-5^L}
$$

The scaled cycle equation is precisely the base cycle equation multiplied by the scaling factor.

## 37. Preservation of Cycle Integrality Conditions

Since every admissible scaled state has the form

$$
x_0=5^r y_0
$$

substitution into the scaled cycle identity gives

$$
(2^A-5^L)5^r y_0=5^r\sum_{j=0}^{L-1}5^{L-1-j}c_j2^{S_j}
$$

Dividing by the scaling factor produces

$$
(2^A-5^L)y_0=\sum_{j=0}^{L-1}5^{L-1-j}c_j2^{S_j}
$$

This is exactly the base Diophantine cycle identity.

Consequently, the scaled domain introduces no independent normalized cycle integrality condition.

A candidate periodic orbit must still satisfy positivity, oddness, exact valuation consistency, and the residue-dependent correction rule.

## 38. Strict Necessary Cycle Inequality

Every normalized correction is positive.

Therefore, the right-hand side of the scaled cycle identity is strictly positive.

Since the initial state is positive,

$$
2^A-5^L>0
$$

Consequently,

$$
\boxed{2^A>5^L}
$$

Taking logarithms gives

$$
\boxed{\frac AL>\log_2 5}
$$

Numerically,

$$
\log_2 5\approx2.3219280949
$$

The strict necessary cycle inequality is independent of the scaling exponent.

Scaling does not weaken or strengthen this normalized arithmetic restriction.

The inequality is necessary but not sufficient for periodic-orbit existence.

## 39. Verification of the Four Scaled Cycle Equations

For the scaled fixed point,

$$
(2^3-5)5^r=3\cdot5^r
$$

For the first scaled three-cycle,

$$
(2^7-5^3)(31\cdot5^r)=93\cdot5^r
$$

For the second scaled three-cycle,

$$
(2^7-5^3)(37\cdot5^r)=111\cdot5^r
$$

For the third scaled three-cycle,

$$
(2^7-5^3)(61\cdot5^r)=183\cdot5^r
$$

Since

$$
2^7-5^3=128-125=3
$$

all four displayed periodic components satisfy their exact scaled cycle equations.

| Attractor | Period | Total valuation | Normalized correction sum |
|---:|---:|---:|---:|
| Fixed point | 1 | 3 | 3 |
| First three-cycle | 3 | 7 | 93 |
| Second three-cycle | 3 | 7 | 111 |
| Third three-cycle | 3 | 7 | 183 |

## 40. Capture-Time Invariance

Let the capture time denote the number of reduced iterations before first entry into one of the four displayed attractors.

The base capture time is denoted by

$$
\tau_0(y)
$$

The corresponding scaled capture time is denoted by

$$
\tau_r(5^r y)
$$

Every matched orbit enters its corresponding periodic component at the same iteration.

Consequently,

$$
\boxed{\tau_r(5^r y)=\tau_0(y)}
$$

The identity also preserves noncapture if capture times are extended to infinity.

Scaling cannot increase or decrease the number of reduced iterations required for capture.

## 41. Accumulated Valuation Invariance

For any finite orbit segment of length m, define

$$
V_0(m)=\sum_{j=0}^{m-1}a_0(y_j)
$$

and

$$
V_r(m)=\sum_{j=0}^{m-1}a_r(x_j)
$$

Since corresponding complete valuations are identical,

$$
\boxed{V_r(m)=V_0(m)}
$$

The accumulated number of removed factors of two is therefore preserved over every matched finite trajectory segment.

The additional valuation beyond the mandatory division by four is also preserved.

## 42. First-Descent Stopping-Time Invariance

The first-descent stopping time is the first positive iteration at which the trajectory falls strictly below its starting value.

For the base map, this is denoted by

$$
\sigma_0(y)
$$

For the scaled map, it is denoted by

$$
\sigma_r(5^r y)
$$

Since multiplication by a positive integer preserves strict inequalities,

$$
T_r^j(5^r y)\lt5^r y
$$

holds exactly when

$$
T_0^j(y)\lt y
$$

Therefore, whenever first descent exists,

$$
\boxed{\sigma_r(5^r y)=\sigma_0(y)}
$$

If no first descent exists in the base trajectory, none exists in its scaled copy.

First-descent stopping time and attractor-entry capture time are distinct statistics.

## 43. Scaling of First-Lower Values

Suppose the first-descent stopping time exists.

Define the base first-lower value by

$$
L_0(y)=T_0^{\sigma_0(y)}(y)
$$

The corresponding scaled first-lower value is

$$
L_r(5^r y)=T_r^{\sigma_r(5^r y)}(5^r y)
$$

By all-iterate conjugacy and first-descent invariance,

$$
\boxed{L_r(5^r y)=5^r L_0(y)}
$$

The first-lower iteration is invariant.

The first-lower state value scales.

## 44. Scaling of Reduced Odd Peaks

For a matched finite orbit segment of length m, define

$$
P_0(y;m)=\max_{0\leq j\leq m}y_j
$$

and

$$
P_r(5^r y;m)=\max_{0\leq j\leq m}x_j
$$

Since every scaled state is the corresponding base state multiplied by the same positive factor,

$$
\boxed{P_r(5^r y;m)=5^r P_0(y;m)}
$$

This applies in particular to the finite trajectory segment ending at first entry into an observed attractor.

Absolute reduced odd peaks scale exactly.

## 45. Scaling of Raw Affine Peaks

For a finite segment containing m transitions, define the base raw affine peak by

$$
R_0(y;m)=\max_{0\leq j\lt m}M_0(y_j)
$$

The corresponding scaled raw affine peak is

$$
R_r(5^r y;m)=\max_{0\leq j\lt m}M_r(x_j)
$$

For every matched transition,

$$
M_r(x_j)=5^r M_0(y_j)
$$

Therefore,

$$
\boxed{R_r(5^r y;m)=5^r R_0(y;m)}
$$

The identity applies to nonempty transition segments.

Raw affine peaks and reduced odd peaks are different orbit statistics.

## 46. Normalized Orbit-Profile Invariance

For corresponding trajectories,

$$
x_j=5^r y_j
$$

and

$$
x_0=5^r y_0
$$

Consequently,

$$
\boxed{\frac{x_j}{x_0}=\frac{y_j}{y_0}}
$$

The complete normalized orbit profile is invariant.

In particular,

$$
\boxed{\frac{P_r(5^r y;m)}{5^r y}=\frac{P_0(y;m)}y}
$$

The same normalization principle applies to raw affine peaks.

Scaling changes absolute state magnitudes but does not change dimensionless relative growth.

## 47. Preservation of Peak Iteration Indices

Multiplication by a positive constant preserves the ordering of all corresponding state values.

Therefore, the iteration indices at which a maximum occurs are identical.

If the first occurrence of a peak is used as the record convention, that first occurrence is also preserved.

The same argument applies to raw affine peaks.

Thus scaling preserves both the normalized peak magnitude and its location within the trajectory.

## 48. Complete Orbit-Statistic Transformation Table

| Statistic | Transformation under scaling |
|---|---|
| Initial state | Multiplied by 5ʳ |
| Reduced state at iteration j | Multiplied by 5ʳ |
| Raw affine numerator | Multiplied by 5ʳ |
| Normalized correction label | Unchanged |
| Actual correction magnitude | Multiplied by 5ʳ |
| Complete valuation | Unchanged |
| Additional valuation | Unchanged |
| Valuation word | Unchanged |
| Accumulated valuation | Unchanged |
| Minimal cycle length | Unchanged |
| Capture time | Unchanged |
| First-descent stopping time | Unchanged |
| First-lower state | Multiplied by 5ʳ |
| Reduced odd peak | Multiplied by 5ʳ |
| Raw affine peak | Multiplied by 5ʳ |
| Peak iteration indices | Unchanged |
| Normalized orbit profile | Unchanged |
| Peak/start ratio | Unchanged |
| Basin membership | Corresponding scaled basin |
| Basin counts on matched finite sets | Unchanged |
| Basin proportions on matched finite sets | Unchanged |

This table summarizes the exact statistical consequences of algebraic conjugacy.

## 49. Natural Two-Adic Valuation Distribution

The base affine numerator is always divisible by at least four.

In the natural uniform two-adic residue model,

$$
\boxed{P(a=k)=2^{-(k-1)},\qquad k\geq2}
$$

The corresponding tail distribution is

$$
P(a\geq k)=2^{-(k-2)}
$$

| Complete valuation | Probability |
|---:|---:|
| 2 | 1/2 |
| 3 | 1/4 |
| 4 | 1/8 |
| 5 | 1/16 |
| 6 | 1/32 |
| 7 | 1/64 |
| 8 | 1/128 |
| 9 | 1/256 |

Since corresponding valuations are identical, every scaled domain inherits the same relative valuation distribution under the corresponding residue model.

This is an exact one-step residue law.

It does not establish independence of successive valuations along deterministic trajectories.

## 50. Expected Complete Valuation

The expected complete valuation is

$$
E[a]=\sum_{k=2}^{\infty}k2^{-(k-1)}
$$

Evaluating the series gives

$$
\boxed{E[a]=3}
$$

The expected additional valuation after the mandatory division by four is

$$
E[a-2]=1
$$

These expectations are independent of the scaling exponent.

The critical average valuation is

$$
a_{\mathrm{crit}}=\log_2 5
$$

The residue-model expectation exceeds the critical threshold by

$$
3-\log_2 5\approx0.6780719051
$$

## 51. Exact One-Step Growth Ratio

The scaled one-step ratio is

$$
\frac{T_r(x)}x=\frac{5+5^r c(x)/x}{2^{a_r(x)}}
$$

For corresponding states,

$$
x=5^r y
$$

Therefore,

$$
\frac{5^r c(x)}x=\frac{c(y)}y
$$

Consequently,

$$
\boxed{\frac{T_r(5^r y)}{5^r y}=\frac{T_0(y)}y}
$$

The normalized one-step growth ratio is exactly invariant.

The finite-state correction does not become smaller merely because the scaling exponent increases.

The relevant large-state approximation concerns the normalized base state y.

## 52. Arithmetic and Geometric Mean Multipliers

The idealized principal multiplier is

$$
M=\frac5{2^a}
$$

Under the natural residue model,

$$
E[M]=\sum_{k=2}^{\infty}\frac5{2^k}2^{-(k-1)}
$$

Therefore,

$$
\boxed{E[M]=\frac56}
$$

The geometric mean multiplier is

$$
\boxed{\exp(E[\log M])=\frac58}
$$

| Quantity | Exact value | Approximate value |
|---|---|---:|
| Mean complete valuation | 3 | 3.0000000000 |
| Critical average valuation | log₂ 5 | 2.3219280949 |
| Arithmetic mean multiplier | 5/6 | 0.8333333333 |
| Geometric mean multiplier | 5/8 | 0.6250000000 |

All these principal residue-model quantities are preserved under scaling.

## 53. Negative Logarithmic Drift

For a large normalized base state, the logarithmic increment is approximately

$$
\Delta\log\approx\log5-a\log2
$$

Using the residue-model expectation gives

$$
E[\Delta\log]\approx\log5-3\log2
$$

Hence,

$$
\boxed{E[\Delta\log]\approx\log(5/8)}
$$

Numerically,

$$
\log(5/8)\approx-0.4700036292
$$

The scaled family inherits the same logarithmic-drift heuristic.

The negative expected logarithmic increment suggests typical contraction at large normalized scales.

However, deterministic global convergence does not follow from this expectation alone.

Arithmetic correlations and exceptional trajectories remain unresolved.

## 54. Exact Base Inverse Branches

Suppose

$$
T_0(y)=z
$$

For some complete valuation a of at least two,

$$
2^a z=5y+c(y)
$$

Solving for the predecessor gives

$$
y=\frac{2^a z-c(y)}5
$$

The two inverse candidates are

$$
\boxed{y=\frac{2^a z-3}{5}}
$$

and

$$
\boxed{y=\frac{2^a z-1}{5}}
$$

The corresponding integrality conditions are

$$
2^a z\equiv3\pmod5
$$

and

$$
2^a z\equiv1\pmod5
$$

For positive odd targets and admissible valuations, integrality also ensures the required residue-dependent correction branch.

## 55. Exact Scaled Inverse Branches

Suppose

$$
T_r(x)=w
$$

where

$$
x=5^r y,\qquad w=5^r z
$$

The scaled recurrence gives

$$
2^a w=5x+5^r c(x)
$$

The first inverse branch is

$$
\boxed{x=\frac{2^a w-3\cdot5^r}{5}}
$$

The second inverse branch is

$$
\boxed{x=\frac{2^a w-5^r}{5}}
$$

Substituting the normalized target gives

$$
x=5^r\frac{2^a z-3}{5}
$$

or

$$
x=5^r\frac{2^a z-1}{5}
$$

Thus every admissible scaled predecessor is exactly the scaled image of a base predecessor.

The normalized quotient must be an admissible positive odd integer.

## 56. Modular Classification of Inverse Exponents

The multiplicative order of two modulo five is four.

$$
\mathrm{ord}_5(2)=4
$$

The admissible inverse exponent classes depend on the normalized target z.

| Normalized target z modulo 5 | Correction 3: a modulo 4 | Correction 1: a modulo 4 |
|---:|---:|---:|
| 0 | None | None |
| 1 | 3 | 0 |
| 2 | 2 | 3 |
| 3 | 0 | 1 |
| 4 | 1 | 2 |

Only complete valuations of at least two are permitted.

The table applies unchanged to every scaling level after normalization.

For positive scaling exponents, the unnormalized target is divisible by five.

Therefore, the relevant modular classification must use the normalized target, not the scaled target directly.

## 57. Exact Transport of Inverse Forests

Let the base predecessor set of z be denoted by

$$
\mathrm{Pred}_0(z)
$$

Let the scaled predecessor set of the corresponding target be denoted by

$$
\mathrm{Pred}_r(5^r z)
$$

The inverse-branch correspondence gives

$$
\boxed{\mathrm{Pred}_r(5^r z)=5^r\mathrm{Pred}_0(z)}
$$

Here multiplication of a set means multiplication of every member by the scaling factor.

Every base inverse edge corresponds to exactly one scaled inverse edge.

Every scaled inverse edge inside the specified domain corresponds to exactly one base inverse edge.

Consequently, the complete directed functional graphs are isomorphic.

The four inverse forests rooted at the displayed periodic components are transported exactly.

## 58. Basin Membership and Basin Transport

Let C be a base periodic component.

Denote its basin by

$$
B_0(C)
$$

The corresponding scaled periodic component is

$$
5^r C
$$

Its basin inside the scaled domain is denoted by

$$
B_r(5^r C)
$$

By all-iterate conjugacy,

$$
\boxed{B_r(5^r C)=5^r B_0(C)}
$$

Every base trajectory belongs to a particular observed basin exactly when its scaled copy belongs to the corresponding scaled basin.

The four observed basin structures therefore correspond bijectively.

This does not establish that the four observed basins exhaust the entire infinite domain.

## 59. Exact Counting of Corresponding Finite Domains

For a positive integer exclusive cutoff X, the number of positive odd base states strictly below X is

$$
A_0(X)=\left\lfloor\frac X2\right\rfloor
$$

Define the corresponding scaled finite set by multiplying every admissible base state below X by the scaling factor.

The number of corresponding scaled states is

$$
\boxed{A_r(5^r X)=A_0(X)}
$$

For an arbitrary positive integer exclusive scaled cutoff Y,

$$
A_r(Y)=\left\lfloor\frac{Y+5^r-1}{2\cdot5^r}\right\rfloor
$$

These identities count admissible states in the specified scaled domain.

They do not count every positive odd integer below the absolute scaled cutoff.

## 60. The Original Base Computational Verification

The preceding base publication exhaustively examined every positive odd starting value strictly below

$$
10^{10}
$$

The total number of admissible starting values was

$$
\boxed{5{,}000{,}000{,}000}
$$

Every tested trajectory entered one of the four displayed periodic components.

The unresolved count was zero.

The original computational evidence is documented in:

- [Base publication DOI](https://doi.org/10.5281/zenodo.22726453)
- [Base Zenodo record](https://zenodo.org/records/22726453)
- [Related base OEIS entry A401143](https://oeis.org/A401143)

The present scaled-family research does not describe these inherited data as newly executed billion-scale scans.

## 61. Definition of the Transferred Verification Set

For every nonnegative integer r, define the corresponding finite verification set by

$$
F_r=5^r F_0
$$

where F₀ consists of all positive odd integers strictly below 10¹⁰.

Equivalently, Fᵣ consists of all states

$$
x=5^r y
$$

with y positive, odd, and strictly below 10¹⁰.

The absolute exclusive cutoff is

$$
\boxed{X_r=5^r\cdot10^{10}}
$$

The number of admissible starts is

$$
\boxed{|F_r|=5{,}000{,}000{,}000}
$$

for every scaling exponent.

The absolute cutoff increases with r, while the number of corresponding verified starting values remains unchanged.

## 62. Transferred Absolute Verification Cutoffs

| r | Scaling factor | Absolute exclusive cutoff | Corresponding starts |
|---:|---:|---:|---:|
| 0 | 1 | 10,000,000,000 | 5,000,000,000 |
| 1 | 5 | 50,000,000,000 | 5,000,000,000 |
| 2 | 25 | 250,000,000,000 | 5,000,000,000 |
| 3 | 125 | 1,250,000,000,000 | 5,000,000,000 |
| 4 | 625 | 6,250,000,000,000 | 5,000,000,000 |
| 5 | 3,125 | 31,250,000,000,000 | 5,000,000,000 |
| 6 | 15,625 | 156,250,000,000,000 | 5,000,000,000 |
| 7 | 78,125 | 781,250,000,000,000 | 5,000,000,000 |
| 8 | 390,625 | 3,906,250,000,000,000 | 5,000,000,000 |

Every row represents an exact algebraic transfer of the same base finite verification.

These rows are not independent exhaustive scans of all odd integers below their respective absolute cutoffs.

## 63. Exact Inherited Four-Basin Statistics

The base production computation reported the following exact basin counts.

| Scaled attractor | Inherited basin count | Inherited proportion |
|---|---:|---:|
| Fixed point 5ʳ | 3,151,484,732 | 63.02969464% |
| First scaled three-cycle | 663,199,586 | 13.26399172% |
| Second scaled three-cycle | 990,204,968 | 19.80409936% |
| Third scaled three-cycle | 195,110,714 | 3.90221428% |
| Unresolved | 0 | 0% |
| **Total** | **5,000,000,000** | **100%** |

The exact count identity is

$$
3{,}151{,}484{,}732+663{,}199{,}586+990{,}204{,}968+195{,}110{,}714=5{,}000{,}000{,}000
$$

Every corresponding finite scaled domain inherits these exact counts.

The finite basin vector is

$$
(0.6302969464,\ 0.1326399172,\ 0.1980409936,\ 0.0390221428)
$$

It is independent of the scaling exponent.

These proportions are finite empirical frequencies, not proved limiting natural densities.

## 64. Inherited Maximum Capture-Time Record

The maximum capture time in the base verified domain is

$$
\boxed{\tau_{\max}=194}
$$

The corresponding base starting value is

$$
9{,}614{,}632{,}545
$$

For every scaled verification set, the maximum capture time remains

$$
\boxed{\tau_{\max,r}=194}
$$

The corresponding scaled record holder is

$$
\boxed{x_{\tau,r}=5^r\cdot9{,}614{,}632{,}545}
$$

| r | Scaled record-holder start | Maximum capture time |
|---:|---:|---:|
| 0 | 9,614,632,545 | 194 |
| 1 | 48,073,162,725 | 194 |
| 2 | 240,365,813,625 | 194 |
| 3 | 1,201,829,068,125 | 194 |
| 4 | 6,009,145,340,625 | 194 |

The capture-time record is inherited exactly.

No additional orbit computation is required to derive these scaled values.

## 65. Inherited Maximum Reduced Odd Peak

The maximum reduced odd peak reported in the base verification is

$$
17{,}570{,}609{,}003{,}297
$$

The corresponding base starting value is

$$
9{,}123{,}181{,}791
$$

Its capture time is 77.

For every scaled verification set,

$$
\boxed{P_{\max,r}=5^r\cdot17{,}570{,}609{,}003{,}297}
$$

The corresponding scaled starting value is

$$
\boxed{x_{P,r}=5^r\cdot9{,}123{,}181{,}791}
$$

| r | Peak-holder starting value | Maximum reduced odd peak |
|---:|---:|---:|
| 0 | 9,123,181,791 | 17,570,609,003,297 |
| 1 | 45,615,908,955 | 87,853,045,016,485 |
| 2 | 228,079,544,775 | 439,265,225,082,425 |
| 3 | 1,140,397,723,875 | 2,196,326,125,412,125 |
| 4 | 5,701,988,619,375 | 10,981,630,627,060,625 |

The capture time of the peak-holder trajectory remains 77 at every scaling level.

The maximum capture-time holder and maximum peak holder are different trajectories.

## 66. Summary of Inherited Computational Records

| Quantity | Base value | Scaled value |
|---|---|---|
| Exclusive cutoff | 10¹⁰ | 5ʳ times 10¹⁰ |
| Admissible starts | 5,000,000,000 | 5,000,000,000 |
| Observed attractors | 4 | 4 corresponding attractors |
| Unresolved starts | 0 | 0 inherited |
| Maximum capture time | 194 | 194 |
| Capture-time record holder | 9,614,632,545 | Base value times 5ʳ |
| Maximum reduced odd peak | 17,570,609,003,297 | Base value times 5ʳ |
| Peak-holder start | 9,123,181,791 | Base value times 5ʳ |
| Capture time of peak holder | 77 | 77 |
| Finite basin proportions | Base proportions | Identical |

The transferred statistics are consequences of exact algebraic conjugacy and the reported base computation.

They are not new independent computational measurements.

## 67. Finite Transfer Theorem

**Theorem 4 — Exact finite verification transfer.**

For every nonnegative integer r, every state in the corresponding finite verification set enters one of the four displayed scaled attractors, subject to the correctness and scope of the original base computation.

### Proof

Every admissible scaled starting value in the finite set has a unique corresponding base state below 10¹⁰.

The reported base exhaustive verification establishes capture of every such base state.

The all-iterate conjugacy gives

$$
T_r^j(5^r y)=5^r T_0^j(y)
$$

Therefore, every verified base trajectory is transported to a corresponding scaled trajectory.

The scaled trajectory enters the corresponding scaled periodic component after exactly the same number of reduced iterations.

This establishes the finite transfer statement.

The algebraic transport is exact.

The underlying finite computational evidence is inherited from the base publication.

## 68. Finite Exclusion of Additional Periodic Orbits

The reported base verification excludes additional periodic components intersecting the verified base starting set.

By conjugacy, the same statement transfers to every corresponding scaled finite set.

If an additional scaled periodic orbit contained a state in the transferred verification set, its normalized base orbit would contain a state in the verified base interval.

That base trajectory could not enter a distinct displayed periodic component.

This would contradict the reported finite verification.

Consequently, any hypothetical additional scaled periodic orbit must lie entirely outside the corresponding verified finite set.

The finite result does not exclude additional cycles outside the verified region.

## 69. Scaled Four-Attractor Conjecture

**Conjecture — Scaled Four-Attractor Conjecture.**

For every nonnegative integer r, every admissible state in the scaled domain eventually enters exactly one of the four displayed periodic components:

$$
\{5^r\}
$$

$$
\{31\cdot5^r,39\cdot5^r,49\cdot5^r\}
$$

$$
\{37\cdot5^r,47\cdot5^r,59\cdot5^r\}
$$

$$
\{61\cdot5^r,77\cdot5^r,97\cdot5^r\}
$$

If true, the conjecture would establish:

- Universal capture in every scaled domain.
- Global exhaustiveness of the four displayed periodic components.
- Absence of additional positive periodic orbits.
- Absence of divergent admissible trajectories.
- Complete coverage of each scaled domain by its four observed basins.

The conjecture remains open.

## 70. Equivalence of the Base and Scaled Global Conjectures

**Theorem 5 — Global convergence equivalence.**

For any fixed nonnegative scaling exponent, the scaled Four-Attractor Conjecture holds if and only if the base Four-Attractor Conjecture holds.

### Proof

The scaling bijection transports every base trajectory to a corresponding scaled trajectory.

Its inverse transports every scaled trajectory back to a base trajectory.

Capture by a displayed periodic component is preserved in both directions.

Consequently,

$$
\boxed{\text{Base convergence}\iff\text{Scaled convergence}}
$$

A proof of the base conjecture would simultaneously prove the scaled conjecture for every nonnegative integer r.

Conversely, a proof of the scaled conjecture for any single fixed scaling exponent would establish the base conjecture.

The scaling parameter creates no independent global convergence problem.

## 71. Propagation of Hypothetical Counterexamples

Suppose an additional base periodic orbit exists.

By the cycle bijection theorem, its scaled image would exist in every corresponding scaled domain with the same minimal period.

Similarly, if an unbounded base trajectory exists, its scaled copies would also be unbounded.

A base trajectory failing to enter the four displayed periodic components would produce a corresponding noncaptured trajectory at every scaling level.

Thus hypothetical counterexamples propagate throughout the entire family.

The scaling construction neither removes nor resolves the open global difficulties of the base system.

## 72. Limiting Natural Basin Densities

The finite basin counts and proportions are preserved exactly on corresponding finite sets.

However, the existence and exact values of limiting relative basin densities remain open.

If a base basin has a limiting relative density within the positive odd integers, its corresponding scaled basin has the same limiting relative density within the scaled domain.

If that relative density is denoted by beta, then its absolute natural density among all positive integers is

$$
\frac{\beta}{2\cdot5^r}
$$

provided the relevant limit exists.

This is a conditional consequence of the scaling correspondence.

The observed finite basin percentages are not asserted to be exact limiting densities.

## 73. Relationship to OEIS A401143

[![Base OEIS](https://img.shields.io/badge/Base%20OEIS-A401143-blue)](https://oeis.org/A401143)

The underlying reduced (5k + 1(3))/4 arithmetic system is associated with OEIS entry **A401143**.

### Related resources

- **Base OEIS entry:** [A401143](https://oeis.org/A401143)
- **OEIS internal format:** [A401143/internal](https://oeis.org/A401143/internal)
- **Base publication:** [Zenodo 22726453](https://zenodo.org/records/22726453)
- **Base DOI:** [10.5281/zenodo.22726453](https://doi.org/10.5281/zenodo.22726453)
- **Scaled-family publication:** [Zenodo 22746283](https://zenodo.org/records/22746283)
- **Scaled-family DOI:** [10.5281/zenodo.22746283](https://doi.org/10.5281/zenodo.22746283)

The present research extends the underlying arithmetic system through exact scaling conjugacy.

The OEIS identifier refers to the associated base sequence.

It is not presented here as a separate OEIS registration of the entire scaled family.

The official OEIS entry should be consulted for its precise sequence definition, offset, terms, formulas, and comments.

OEIS registration is distinct from a proof of global convergence.

## 74. Python Reference Implementation

The following standalone implementation provides an arbitrary-precision reference model of the base and scaled maps.

It supports:

- Validation of scaling parameters and arithmetic domains.
- Residue-dependent correction.
- Exact affine numerator computation.
- Complete two-adic reduction.
- Base and scaled forward iteration.
- Scaled attractor construction.
- Capture-time computation.
- Reduced and raw affine peak tracking.
- Complete valuation and correction words.
- Additional-cycle detection.
- Exact scaled inverse-branch enumeration.
- Finite consistency checks of algebraic conjugacy.

```python
BASE_CYCLES = {
    1: (1,),
    31: (31, 39, 49),
    37: (37, 47, 59),
    61: (61, 77, 97),
}


def scale(r):
    if not isinstance(r, int) or r < 0:
        raise ValueError(
            "r must be a nonnegative integer"
        )
    return 5**r


def admissible(x, r=0):
    s = scale(r)
    return (
        isinstance(x, int)
        and x > 0
        and x % 2 == 1
        and x % s == 0
    )


def correction(x):
    if (
        not isinstance(x, int)
        or x <= 0
        or x % 2 == 0
    ):
        raise ValueError(
            "positive odd integer required"
        )
    return 4 - x % 4


def valuation2(n):
    if n <= 0:
        raise ValueError(
            "positive integer required"
        )
    return (n & -n).bit_length() - 1


def affine(x, r=0):
    if not admissible(x, r):
        raise ValueError(
            "state outside scaled domain"
        )
    return 5*x + scale(r)*correction(x)


def step(x, r=0):
    n = affine(x, r)
    a = valuation2(n)
    c = correction(x)
    z = n >> a

    assert a >= 2
    assert admissible(z, r)

    return z, a, c, n


def T(x, r=0):
    return step(x, r)[0]


def scaled_cycles(r=0):
    s = scale(r)
    return {
        label: tuple(s*y for y in cycle)
        for label, cycle in BASE_CYCLES.items()
    }


def orbit_statistics(start, r=0, cap=10**6):
    if not admissible(start, r):
        raise ValueError(
            "state outside scaled domain"
        )

    labels = {
        x: label
        for label, cycle in scaled_cycles(r).items()
        for x in cycle
    }

    x = start
    path = [x]
    seen = {x}

    valuations = []
    corrections = []
    raw_values = []

    first_descent = None
    first_lower = None

    for j in range(cap + 1):

        if x in labels:
            return {
                "status": "captured",
                "basin": labels[x],
                "capture_time": j,
                "orbit": path,
                "peak": max(path),
                "peak_step": path.index(max(path)),
                "raw_peak": max(
                    raw_values, default=None
                ),
                "valuations": valuations,
                "corrections": corrections,
                "total_valuation": sum(valuations),
                "first_descent_before_capture":
                    first_descent,
                "first_lower_before_capture":
                    first_lower,
            }

        if j == cap:
            break

        x, a, c, n = step(x, r)

        path.append(x)
        valuations.append(a)
        corrections.append(c)
        raw_values.append(n)

        if first_descent is None and x < start:
            first_descent = j + 1
            first_lower = x

        if x in seen and x not in labels:
            return {
                "status": "additional_cycle",
                "orbit": path,
            }

        seen.add(x)

    return {
        "status": "step_limit",
        "orbit": path,
    }


def predecessors(w, r=0, max_a=20):
    if not admissible(w, r):
        raise ValueError(
            "target outside scaled domain"
        )

    s = scale(r)
    z = w // s

    result = []

    for a in range(2, max_a + 1):
        for c in (1, 3):

            n = 2**a*z - c

            if n > 0 and n % 5 == 0:
                y = n // 5
                x = s*y

                assert step(x, r)[:3] == (
                    w, a, c
                )

                result.append((x, a, c))

    return sorted(result)
```

The first-descent fields in this implementation refer specifically to descent observed before or at first capture.

An unrestricted first-descent computation can require further iteration inside the terminal cycle.

The reference implementation uses Python arbitrary-precision integers rather than fixed-width production arithmetic.

## 75. Independent Conjugacy Consistency Verifier

The following functions may be appended to the preceding reference implementation.

```python
def verify_conjugacy(
    max_r=5,
    limit=1000,
    iterations=20
):
    for r in range(max_r + 1):

        s = scale(r)

        for y in range(1, limit, 2):

            x = s*y

            assert admissible(x, r)

            assert correction(x) == correction(y)

            assert affine(x, r) == s*affine(y, 0)

            assert valuation2(
                affine(x, r)
            ) == valuation2(
                affine(y, 0)
            )

            assert T(x, r) == s*T(y, 0)

            u = y
            v = x

            for _ in range(iterations):

                u = T(u, 0)
                v = T(v, r)

                assert v == s*u

    print("Conjugacy checks passed")


def verify_cycles(max_r=5):

    for r in range(max_r + 1):

        s = scale(r)

        for cycle in scaled_cycles(r).values():

            L = len(cycle)
            A = 0
            rhs = 0

            for j, x in enumerate(cycle):

                z, a, c, n = step(x, r)

                assert z == cycle[(j + 1) % L]

                rhs += (
                    s
                    * 5**(L - 1 - j)
                    * c
                    * 2**A
                )

                A += a

            assert (
                (2**A - 5**L)*cycle[0]
                == rhs
            )

            assert 2**A > 5**L

    print("Scaled cycle checks passed")


def verify_statistics(
    max_r=4,
    limit=1000
):

    for y in range(1, limit, 2):

        base = orbit_statistics(y)

        assert base["status"] == "captured"

        for r in range(max_r + 1):

            s = scale(r)

            other = orbit_statistics(s*y, r)

            assert other["status"] == "captured"

            for key in (
                "basin",
                "capture_time",
                "peak_step",
                "valuations",
                "corrections",
                "total_valuation",
                "first_descent_before_capture",
            ):
                assert other[key] == base[key]

            assert other["orbit"] == [
                s*z for z in base["orbit"]
            ]

            assert other["peak"] == s*base["peak"]

            for key in (
                "raw_peak",
                "first_lower_before_capture",
            ):
                if base[key] is None:
                    assert other[key] is None
                else:
                    assert other[key] == s*base[key]

    print("Orbit-statistic checks passed")


def verify_inverse_branches(
    max_r=4,
    limit=200,
    max_a=20
):

    for z in range(1, limit, 2):

        base = predecessors(z, 0, max_a)

        for r in range(max_r + 1):

            s = scale(r)

            other = predecessors(
                s*z, r, max_a
            )

            assert other == [
                (s*y, a, c)
                for y, a, c in base
            ]

    print("Inverse-branch checks passed")


if __name__ == "__main__":

    verify_conjugacy()
    verify_cycles()
    verify_statistics()
    verify_inverse_branches()
```

These finite consistency checks are intended to confirm the implementation.

They do not replace the exact algebraic proof.

They also do not independently reproduce the original five-billion-start production scan.

## 76. Reproduction of Inherited Record Trajectories

The following optional function checks the two principal published record trajectories at selected scaling levels.

```python
def verify_record_trajectories(max_r=5):

    records = [
        (
            9614632545,
            194,
            44771621699,
        ),
        (
            9123181791,
            77,
            17570609003297,
        ),
    ]

    for r in range(max_r + 1):

        s = scale(r)

        for y, expected_time, expected_peak in records:

            x = s*y

            result = orbit_statistics(x, r)

            assert result["status"] == "captured"

            assert (
                result["capture_time"]
                == expected_time
            )

            assert (
                result["peak"]
                == s*expected_peak
            )

            print(
                r,
                x,
                result["capture_time"],
                result["peak"],
            )
```

The expected scaled values are derived from the published base records.

Reproducing an individual record trajectory is distinct from independently establishing its maximality over all five billion starting values.

The maximality statement belongs to the original exhaustive base computation and its exact algebraic transfer.

## 77. Machine-Readable Scaling Rules

The following JSON example summarizes the central transformation rules.

```json
{
  "base_doi": "10.5281/zenodo.22726453",
  "scaled_doi": "10.5281/zenodo.22746283",
  "related_base_oeis": "A401143",
  "scaling_factor": "5^r",
  "parameter_domain": "nonnegative integers",
  "state_space": "5^r times positive odd integers",
  "affine_numerator": "5*x + 5^r*c(x)",
  "correction_rule": {
    "1_mod_4": 3,
    "3_mod_4": 1
  },
  "conjugacy": "T_r(5^r*y) = 5^r*T_0(y)",
  "base_exclusive_cutoff": 10000000000,
  "inherited_verified_starts": 5000000000,
  "inherited_basin_counts": {
    "fixed_point": 3151484732,
    "cycle_31": 663199586,
    "cycle_37": 990204968,
    "cycle_61": 195110714
  },
  "inherited_unresolved": 0,
  "maximum_capture_time": 194,
  "base_capture_record_start": 9614632545,
  "base_maximum_reduced_peak": 17570609003297,
  "base_peak_record_start": 9123181791,
  "peak_record_capture_time": 77,
  "global_convergence": "open",
  "verification_type": "algebraic transfer"
}
```

This example summarizes the published scaling rules and inherited computational statistics.

It is not represented as a verbatim copy of an archived JSON file.

## 78. Computational Reproducibility Archive

The supplementary archive accompanying the scaled-family publication is described as containing:

| Archive component | Purpose |
|---|---|
| Scientific PDF | Published mathematical manuscript |
| LaTeX source | Reproduction of the manuscript |
| Python verifier | Finite consistency checks |
| Machine-readable JSON | Scaling rules and inherited statistics |
| Base cutoff summaries | Documentation of inherited finite evidence |
| Full base verification summary | Original 10¹⁰ computational statistics |
| README | Reproduction instructions |
| Citation metadata | Academic referencing |
| SHA-256 checksums | Archive integrity verification |

The original scaled-family publication and supplementary materials are available at:

https://zenodo.org/records/22746283

The original base computational record is available at:

https://zenodo.org/records/22726453

The mathematical scaling proof does not depend on executing the supplementary verifier.

Files described in the publication are not assumed to be present in this GitHub directory unless separately uploaded.

## 79. Arithmetic Precision and Implementation Limitations

The scaling theorem is formulated over mathematical integers.

There is no mathematical upper bound on the nonnegative scaling exponent.

However, fixed-width computer arithmetic has a finite representable range.

Multiplying base states and affine numerators by large powers of five can exceed that range.

The inherited success of a fixed-width base computation does not guarantee that every scaled trajectory can be represented using the same fixed-width integer type.

For large scaling exponents, suitable implementations should use:

- Arbitrary-precision integers.
- Explicit overflow protection.
- Normalized base-state computations followed by exact scaling.
- Separate handling of absolute state magnitudes and dimensionless statistics.

Python arbitrary-precision arithmetic is suitable for finite reference checks of the scaling identities.

This implementation consideration does not restrict the mathematical validity of the conjugacy theorem.

## 80. Mathematical Status and Logical Classification

| Mathematical statement | Status |
|---|---|
| Definition of scaled domains | Exact |
| Preservation of branch residues | Proved |
| Exact affine scaling | Proved |
| Complete valuation invariance | Proved |
| Scaled arithmetic closure | Proved |
| Scaling bijection | Proved |
| One-step algebraic conjugacy | Proved |
| All-iterate conjugacy | Proved |
| Cycle correspondence | Proved |
| Minimal period preservation | Proved |
| Scaled fixed point | Exactly verified |
| Uniqueness of scaled fixed point | Elementary consequence |
| Three scaled period-three cycles | Exactly verified |
| Scaled Diophantine cycle identity | Proved |
| Strict necessary cycle inequality | Proved |
| Capture-time invariance | Proved |
| First-descent invariance | Proved |
| First-lower value scaling | Proved |
| Reduced odd peak scaling | Proved |
| Raw affine peak scaling | Proved |
| Normalized orbit invariance | Proved |
| Peak iteration preservation | Proved |
| Inverse-branch correspondence | Proved |
| Functional graph correspondence | Proved |
| Basin membership correspondence | Proved |
| Finite basin-count invariance | Proved |
| Natural valuation distribution | Exact residue law |
| Negative logarithmic drift | Probabilistic interpretation |
| Base five-billion-start verification | Published computational result |
| Scaled finite verification | Exact algebraic transfer |
| Related base OEIS entry | A401143 |
| Global conjecture equivalence | Proved |
| Global absence of additional cycles | Open |
| Global absence of divergent trajectories | Open |
| Existence of limiting basin densities | Open |
| Universal four-attractor capture | Conjectural |

The distinction between exact algebraic results, inherited finite computation, probabilistic interpretation, and unresolved global conjectures is fundamental.

## 81. Conclusion

The present research establishes an infinite family of scaled arithmetic dynamical systems associated with the reduced (5k + 1(3))/4 Collatz-type map.

The underlying base system is associated with OEIS entry [A401143](https://oeis.org/A401143).

For every nonnegative integer r, the scaled state space is

$$
S_r=5^r S
$$

The scaled affine numerator is

$$
M_r(x)=5x+5^r c(x)
$$

The complete scaled reduced transformation is

$$
T_r(x)=\frac{M_r(x)}{2^{\nu_2(M_r(x))}}
$$

The central theorem is the exact algebraic identity

$$
\boxed{T_r(5^r y)=5^r T_0(y)}
$$

Its extension to every forward iterate is

$$
\boxed{T_r^j(5^r y)=5^r T_0^j(y)}
$$

The scaling factor preserves the relevant residue modulo four and contributes no additional factors of two.

Consequently, the base and scaled systems are exactly conjugate.

Every periodic orbit is transported bijectively.

Every minimal cycle length is preserved.

The four displayed base attractors become

$$
5^r
$$

$$
(31,39,49)5^r
$$

$$
(37,47,59)5^r
$$

$$
(61,77,97)5^r
$$

Capture times, first-descent stopping times, valuation words, correction labels, accumulated valuations, normalized orbit profiles, and basin proportions are invariant.

First-lower values, absolute reduced peaks, and raw affine peaks are multiplied by the scaling factor.

The original exhaustive verification of

$$
5{,}000{,}000{,}000
$$

positive odd base starting values below 10¹⁰ transfers exactly to every corresponding finite scaled domain.

The inherited maximum capture time remains 194.

The inherited maximum reduced odd peak becomes

$$
5^r\cdot17{,}570{,}609{,}003{,}297
$$

The four finite basin counts remain unchanged.

No new independent billion-scale scan is required for these transferred results.

Nevertheless, the global Four-Attractor Conjecture remains open.

The scaled family inherits precisely the unresolved global status of the base arithmetic system.

A proof of the base conjecture would simultaneously establish the scaled conjecture for every nonnegative integer exponent.

Any hypothetical base counterexample would propagate through the entire scaled family.

The scaling parameter therefore represents an exact arithmetic symmetry rather than a source of independent dynamics.

## 82. Citation

If this research is used in mathematical, computational, or academic work, please cite the original publication.

Banazadeh, Farhad (2026). *A 5ʳ-Scaled Family of the Reduced 5k + 1(3)/4 Collatz-Type Map: Exact Algebraic Conjugacy, Four-Cycle Preservation, Orbit-Statistic Invariance, and Transfer of the 10¹⁰ Finite Verification*. Zenodo.

- **Scaled-family DOI:** [10.5281/zenodo.22746283](https://doi.org/10.5281/zenodo.22746283)
- **Base publication DOI:** [10.5281/zenodo.22726453](https://doi.org/10.5281/zenodo.22726453)
- **Related base OEIS entry:** [A401143](https://oeis.org/A401143)

### BibTeX

```bibtex
@misc{Banazadeh2026Scaled5rPlus13,
  author = {Banazadeh, Farhad},
  title = {A {$5^r$}-Scaled Family of the
           Reduced 5k + 1(3)/4 Collatz-Type Map:
           Exact Algebraic Conjugacy,
           Four-Cycle Preservation,
           Orbit-Statistic Invariance,
           and Transfer of the
           {$10^{10}$} Finite Verification},
  year = {2026},
  month = sep,
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22746283},
  url = {https://zenodo.org/records/22746283},
  note = {Related base OEIS entry A401143}
}
```

## 83. References

1. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *The American Mathematical Monthly*, 92(1), 3–23. [DOI: 10.1080/00029890.1985.11971528](https://doi.org/10.1080/00029890.1985.11971528).

2. Matthews, K., and Watts, A. (1985). A Markov approach to the generalized Syracuse algorithm. *Acta Arithmetica*, 45(1), 29–42. [DOI: 10.4064/aa-45-1-29-42](https://doi.org/10.4064/aa-45-1-29-42).

3. Carnielli, W. (2015). Some natural generalizations of the Collatz problem. *Applied Mathematics E-Notes*, 15, 207–215.

4. Banazadeh, F. (2026). The Reduced 5k + 1(3)/4 Collatz-Type Domain with Four Observed Attractors: Algebraic Structure, Basin Statistics, Probabilistic Contraction, and Exhaustive Verification up to 10¹⁰. Zenodo. [DOI: 10.5281/zenodo.22726453](https://doi.org/10.5281/zenodo.22726453).

5. Banazadeh, F. (2026). A 5ʳ-Scaled Family of the Reduced Ternary (5k ± 1)/4 Collatz-Type Map: Exact Algebraic Conjugacy, Cycle Preservation, Orbit-Statistic Invariance, and Transfer of the 10¹⁰ Finite Verification. Zenodo. [DOI: 10.5281/zenodo.22714150](https://doi.org/10.5281/zenodo.22714150).

6. Banazadeh, F. (2026). A 5ʳ-Scaled Family of the Reduced 5k + 1(3)/4 Collatz-Type Map. Zenodo. [DOI: 10.5281/zenodo.22746283](https://doi.org/10.5281/zenodo.22746283).

7. OEIS Foundation Inc. The On-Line Encyclopedia of Integer Sequences. Related base sequence [A401143](https://oeis.org/A401143).

8. Banazadeh, F. Research repository: [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations).

## 84. Researcher Profiles and Resources

**Author:** Farhad Banazadeh

**Affiliation:** Independent Researcher

- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)
- **DataCite Commons:** [Researcher Profile](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- **Scaled publication:** [Zenodo 22746283](https://zenodo.org/records/22746283)
- **Scaled DOI:** [10.5281/zenodo.22746283](https://doi.org/10.5281/zenodo.22746283)
- **Base publication:** [Zenodo 22726453](https://zenodo.org/records/22726453)
- **Base DOI:** [10.5281/zenodo.22726453](https://doi.org/10.5281/zenodo.22726453)
- **Related base OEIS entry:** [A401143](https://oeis.org/A401143)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)

## 85. Keywords

OEIS A401143, Collatz-type maps, generalized Collatz problem, Syracuse algorithm, reduced arithmetic maps, additive Collatz-type transformations, 5k + 1(3)/4 domain, 5ʳ-scaled family, infinite arithmetic families, scaling symmetry, algebraic conjugacy, exact dynamical equivalence, scaling bijection, residue preservation, affine scaling, modular arithmetic, positive odd integers, scaled arithmetic domains, arithmetic closure, complete two-adic reduction, two-adic valuation invariance, valuation distribution, valuation words, correction words, periodic orbits, fixed-point attractors, period-three cycles, four-attractor systems, cycle bijection, minimal period preservation, Diophantine cycle identities, scaled cycle equations, strict cycle inequalities, critical average valuation, logarithmic drift, probabilistic contraction, arithmetic mean multiplier, geometric mean multiplier, capture-time invariance, first-descent stopping time, first-lower values, accumulated valuations, reduced odd peaks, raw affine peaks, normalized orbit profiles, peak/start ratios, inverse branches, inverse congruences, predecessor sets, arithmetic inverse forests, functional graph isomorphism, basin transport, basin statistics, finite verification transfer, inherited computational records, five billion starting values, 10¹⁰ exhaustive verification, arbitrary-precision arithmetic, computational number theory, arithmetic dynamics, discrete dynamical systems, Four-Attractor Conjecture, global convergence equivalence, reproducible mathematical research.

---

Original mathematical research and computational methodology by Farhad Banazadeh.

**5ʳ-scaled arithmetic family • Related base OEIS A401143 • Exact algebraic conjugacy • Four observed attractors • One unique scaled fixed point • Three preserved period-three cycles • Complete valuation invariance • Exact orbit-statistic transport • Scaled inverse forests • Inherited verification of 5,000,000,000 starting values • Zero inherited unresolved starts • Global convergence remains open**
