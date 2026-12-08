
# A 4^r-Scaled Family of the Ternary (4k − 1(2))/3 Collatz-Type Map

## Exact Algebraic Conjugacy, Cycle Preservation, and Transfer of the 10^9 Finite Verification

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22671949.svg)](https://doi.org/10.5281/zenodo.22671949)
[![OEIS](https://img.shields.io/badge/OEIS-A399120-blue)](https://oeis.org/A399120)
[![Base Version 1](https://img.shields.io/badge/Base-V1-blue)](https://doi.org/10.5281/zenodo.22662980)
[![Base Version 2](https://img.shields.io/badge/Base-V2-blue)](https://doi.org/10.5281/zenodo.22834517)
[![Base Version 3](https://img.shields.io/badge/Base-V3-blue)](https://doi.org/10.5281/zenodo.22922802)
[![Base Version 4](https://img.shields.io/badge/Base-V4-blue)](https://doi.org/10.5281/zenodo.24158646)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39)](https://orcid.org/0009-0004-7023-0298)
[![Conjugacy](https://img.shields.io/badge/Scaling-Exact-brightgreen)](#13-exact-one-step-conjugacy)
[![Attractors](https://img.shields.io/badge/Observed_Attractors-3-blue)](#23-the-three-observed-base-attractors)
[![Verification](https://img.shields.io/badge/Base_Verification-10%5E9-brightgreen)](#43-original-base-computational-verification)
[![Convergence](https://img.shields.io/badge/Global_Convergence-Open-orange)](#41-global-three-attractor-conjecture)
[![GitHub](https://img.shields.io/badge/GitHub-Sequence_Computations-black)](https://github.com/FarhadBanazadeh/sequence-computations)

---

## 1. Publication Metadata

- **Author:** Farhad Banazadeh
- **Research status:** Independent mathematical researcher
- **Article title:** A 4^r-Scaled Family of the Ternary (4k − 1(2))/3 Collatz-Type Map
- **Subtitle:** Exact Algebraic Conjugacy, Cycle Preservation, and Transfer of the 10^9 Finite Verification
- **Publication date:** September 9, 2026
- **DOI:** [10.5281/zenodo.22671949](https://doi.org/10.5281/zenodo.22671949)
- **Zenodo record:** [22671949](https://zenodo.org/records/22671949)
- **Related base OEIS entry:** [A399120](https://oeis.org/A399120)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **Email:** fn.bana@hotmail.com
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Repository:** [Sequence Computations](https://github.com/FarhadBanazadeh/sequence-computations)
- **Research field:** Number theory, discrete dynamical systems, generalized Collatz maps, p-adic valuations, computational mathematics
- **Primary contribution:** Exact algebraic conjugacy of an infinite family of scaled ternary dynamical systems
- **Research relationship:** Generalized theoretical extension of the four-version base research series
- **Global convergence status:** Open conjecture

---

## 2. Research Overview

This research develops the complete 4^r-scaled family associated with the subtractive ternary (4k − 1(2))/3 Collatz-type map.

The underlying base system operates on positive integers not divisible by 3.

Each compressed iteration consists of three operations:

1. Multiplication by 4.
2. Subtraction of the nonzero residue modulo 3.
3. Complete removal of all factors of 3.

The generalized system multiplies both subtraction constants and the admissible state space by a common power of 4.

The fundamental theorem is:

$$
T_r(4^r y)=4^r T_0(y)
$$

This identity establishes an exact algebraic conjugacy between the base system and every corresponding scaled system.

It is not an approximation or an empirical observation.

The entire orbit structure is preserved under the scaling transformation.

In particular, the two observed base fixed points and the observed four-cycle are transported exactly to every scaled level.

The scaling parameter introduces no independent dynamical structure on the specified scaled domains.

---

## 3. Relationship to the Four Base Research Versions

The present article belongs to the research program associated with the ternary subtractive domain registered as OEIS A399120.

The underlying base system has been investigated through four research versions.

| Research component | Zenodo record | DOI |
|---|---:|---|
| Base Version 1 | 22662980 | [10.5281/zenodo.22662980](https://doi.org/10.5281/zenodo.22662980) |
| Base Version 2 | 22834517 | [10.5281/zenodo.22834517](https://doi.org/10.5281/zenodo.22834517) |
| Base Version 3 | 22922802 | [10.5281/zenodo.22922802](https://doi.org/10.5281/zenodo.22922802) |
| Base Version 4 | 24158646 | [10.5281/zenodo.24158646](https://doi.org/10.5281/zenodo.24158646) |
| Generalized scaled family | 22671949 | [10.5281/zenodo.22671949](https://doi.org/10.5281/zenodo.22671949) |

The generalized-family article is a distinct theoretical extension of the base research program.

It is not designated as Base Version 5.

Although the original scaled-family publication explicitly references the first base version, its exact conjugacy theorem is independent of the computational cutoff or publication version.

Consequently, applicable mathematical and computational results from all four base versions can be transported to the generalized family.

The historical numerical statistics reproduced in this README are those explicitly documented in the scaled-family article.

Later base-version statistics should be obtained directly from their corresponding publications.

---

## 4. OEIS Identification

The associated base integer sequence is identified by:

- **OEIS identifier:** A399120
- **Sequence page:** https://oeis.org/A399120
- **Related domain:** Subtractive ternary (4k − 1(2))/3 Collatz-type dynamics
- **Generalized research:** Exact 4^r-scaled family

The generalized family inherits its relationship to the base OEIS entry through exact normalization.

Every admissible scaled state corresponds uniquely to an admissible base state.

The OEIS identifier refers to the associated base sequence.

No separate OEIS registration is claimed for every individual scaled level.

---

## 5. The Base Admissible Domain

Let S denote the set of positive integers not divisible by 3.

$$
S=\{y\in\mathbb{N}:3\nmid y\}
$$

Every admissible state belongs to one of the two nonzero residue classes modulo 3.

$$
y\equiv1\pmod3
$$

or

$$
y\equiv2\pmod3
$$

The first admissible states are:

    1, 2, 4, 5, 7, 8, 10, 11, 13, 14,
    16, 17, 19, 20, 22, 23, 25, 26, ...

Integers divisible by 3 may occur as intermediate affine values but are excluded from the compressed state space.

Complete 3-adic reduction ensures that every compressed output belongs to S.

---

## 6. The Residue Selector

Define the residue selector:

$$
\rho(y)=y\bmod3
$$

For every admissible state:

$$
\rho(y)\in\{1,2\}
$$

The selector determines which subtraction constant is used.

| Residue modulo 3 | Subtraction constant |
|---|---:|
| 1 | 1 |
| 2 | 2 |

This residue-dependent subtraction guarantees that the affine numerator is divisible by 3.

---

## 7. The Base Affine Numerator

Define:

$$
M_0(y)=4y-\rho(y)
$$

The two branches are:

$$
M_0(y)=4y-1
$$

when y has residue 1 modulo 3, and:

$$
M_0(y)=4y-2
$$

when y has residue 2 modulo 3.

Because 4 is congruent to 1 modulo 3:

$$
M_0(y)\equiv0\pmod3
$$

The numerator is positive for every admissible positive integer.

Therefore complete 3-adic reduction is always well-defined.

---

## 8. Equivalent Pre-Reduction Formulation

Every admissible state has one of the forms:

$$
y=3m+1
$$

or:

$$
y=3m+2
$$

where m is a nonnegative integer.

For the first branch:

$$
M_0(3m+1)=3(4m+1)
$$

For the second branch:

$$
M_0(3m+2)=3(4m+2)
$$

After the first mandatory division by 3, define:

$$
G_0(y)=\frac{M_0(y)}{3}
$$

Thus:

$$
G_0(3m+1)=4m+1
$$

$$
G_0(3m+2)=4m+2
$$

An equivalent floor representation is:

$$
G_0(y)=\left\lfloor\frac{4y}{3}\right\rfloor
$$

This floor representation is valid on the admissible base domain.

It can be evaluated using exact integer division.

---

## 9. Complete 3-Adic Reduction

For a nonzero integer n, define its 3-adic valuation:

$$
\nu_3(n)=\max\{a\geq0:3^a\mid n\}
$$

The valuation counts the number of factors of 3 dividing n.

Examples:

| Integer | 3-adic valuation | Fully reduced value |
|---:|---:|---:|
| 3 | 1 | 1 |
| 6 | 1 | 2 |
| 9 | 2 | 1 |
| 18 | 2 | 2 |
| 27 | 3 | 1 |
| 54 | 3 | 2 |
| 87 | 1 | 29 |
| 198 | 2 | 22 |
| 243 | 5 | 1 |

Define the complete reduction operator:

$$
R_3(n)=\frac{n}{3^{\nu_3(n)}}
$$

For every positive integer n, the reduced output is positive and not divisible by 3.

---

## 10. The Base Compressed Map

The accelerated base map is:

$$
T_0(y)=\frac{M_0(y)}{3^{\nu_3(M_0(y))}}
$$

Equivalently:

$$
T_0(y)=R_3(4y-\rho(y))
$$

Using the pre-reduction formulation:

$$
T_0(y)=R_3(G_0(y))
$$

The two formulations produce exactly the same compressed output.

However, their valuation conventions differ by one.

$$
\nu_3(M_0(y))=1+\nu_3(G_0(y))
$$

The full numerator valuation includes the initial mandatory division by 3.

The extra valuation counts only the additional divisions after that first division.

This distinction is important when comparing computational statistics.

---

## 11. Definition of the Generalized Scaled Family

Let r be a nonnegative integer.

Define the scale factor:

$$
q=4^r
$$

The scaled admissible domain is:

$$
S_r=4^r S
$$

Equivalently:

$$
S_r=\{qy:y\in S\}
$$

Every scaled state has a unique representation:

$$
x=qy
$$

where y belongs to S.

The generalized affine numerator is:

$$
M_r(x)=4x-4^r\rho(x)
$$

Its two branches are:

$$
M_r(x)=4x-4^r
$$

for residue class 1, and:

$$
M_r(x)=4x-2\cdot4^r
$$

for residue class 2.

The generalized compressed map is:

$$
T_r(x)=\frac{M_r(x)}{3^{\nu_3(M_r(x))}}
$$

At r = 0, the generalized definition reduces exactly to the base system.

---

## 12. Residue and Valuation Preservation

Since:

$$
4\equiv1\pmod3
$$

we have:

$$
4^r\equiv1\pmod3
$$

Consequently:

$$
4^r y\equiv y\pmod3
$$

Therefore:

$$
\rho(4^r y)=\rho(y)
$$

Furthermore:

$$
\gcd(4^r,3)=1
$$

Multiplication by 4^r introduces no additional factors of 3.

For every nonzero integer n:

$$
\nu_3(4^r n)=\nu_3(n)
$$

These two identities preserve both branch selection and complete 3-adic reduction.

---

## 13. Exact One-Step Conjugacy

**Theorem.**

For every nonnegative integer r and every admissible base state y,

$$
T_r(4^r y)=4^r T_0(y)
$$

**Proof.**

Let q = 4^r.

Residue preservation gives:

$$
\rho(qy)=\rho(y)
$$

Substitution into the generalized affine numerator yields:

$$
M_r(qy)=4qy-q\rho(y)
$$

Factoring q:

$$
M_r(qy)=qM_0(y)
$$

Since q is coprime to 3:

$$
\nu_3(M_r(qy))=\nu_3(M_0(y))
$$

Therefore:

$$
T_r(qy)=\frac{qM_0(y)}{3^{\nu_3(M_0(y))}}
$$

Hence:

$$
T_r(qy)=qT_0(y)
$$

This proves the exact one-step conjugacy.

The proof applies simultaneously to every nonnegative integer r.

---

## 14. Well-Definedness and Domain Invariance

For every x in S_r, the affine numerator is positive.

Indeed, writing x = qy gives:

$$
M_r(x)=qM_0(y)
$$

The base numerator is positive, and q is positive.

The numerator is also divisible by 3.

Therefore:

$$
\nu_3(M_r(x))\geq1
$$

By the conjugacy theorem:

$$
T_r(x)=qT_0(y)
$$

Since the base output belongs to S:

$$
T_r(S_r)\subseteq S_r
$$

Thus the generalized map preserves its scaled admissible domain.

---

## 15. The Scaling Bijection

Define:

$$
\Phi_r(y)=4^r y
$$

The inverse transformation is:

$$
\Phi_r^{-1}(x)=\frac{x}{4^r}
$$

The transformation is a bijection from S onto S_r.

The fundamental identity becomes:

$$
T_r\circ\Phi_r=\Phi_r\circ T_0
$$

Equivalently:

$$
T_r=\Phi_r\circ T_0\circ\Phi_r^{-1}
$$

This is an exact conjugacy of discrete dynamical systems.

The generalized system is the base system expressed on a different integer lattice.

---

## 16. Commutative Dynamical Diagram

The conjugacy can be represented as:

    S ----------------- T_0 ----------------> S
    |                                         |
    | Phi_r                                   | Phi_r
    |                                         |
    v                                         v
    S_r --------------- T_r ----------------> S_r

Both routes produce exactly the same result.

Applying the base map and then scaling is equivalent to scaling first and applying the generalized map.

---

## 17. Exact Conjugacy of All Iterates

**Theorem.**

For every nonnegative iteration index j:

$$
T_r^j(4^r y)=4^r T_0^j(y)
$$

**Proof by induction.**

For j = 0, both sides equal the initial scaled state.

Assume that the identity holds for some j.

Then:

$$
T_r^{j+1}(qy)=T_r(qT_0^j(y))
$$

Using one-step conjugacy:

$$
T_r^{j+1}(qy)=qT_0^{j+1}(y)
$$

Therefore the identity holds for all nonnegative iteration indices.

The theorem establishes exact correspondence of complete trajectories.

---

## 18. Preservation of Complete Orbit Sequences

Let a base orbit be:

    y_0, y_1, y_2, y_3, ...

Its corresponding scaled orbit is:

    q*y_0, q*y_1, q*y_2, q*y_3, ...

At every iteration:

$$
x_j=qy_j
$$

Consequently:

$$
\frac{x_j}{q}=y_j
$$

There is no approximation, rounding error, or accumulated numerical discrepancy.

Every scaled state is exactly q times its corresponding base state.

---

## 19. Conjugacy Between Arbitrary Scaled Levels

The same construction relates any two scaled levels.

Let r and s be nonnegative integers.

For x belonging to S_r, define:

$$
\Phi_{r,s}(x)=4^s\frac{x}{4^r}
$$

This transformation maps S_r bijectively onto S_s.

The corresponding identity is:

$$
T_s\circ\Phi_{r,s}=\Phi_{r,s}\circ T_r
$$

Thus every scaled member is dynamically equivalent to every other scaled member.

This is a supplementary consequence of the base conjugacy theorem.

---

## 20. Preservation of Branch and Valuation Sequences

Define the full numerator valuation:

$$
a_r(x)=\nu_3(M_r(x))
$$

Then:

$$
a_r(qy)=a_0(y)
$$

The residue sequence is also preserved:

$$
\rho(qy)=\rho(y)
$$

For a matched trajectory of length L, the cumulative valuation satisfies:

$$
\sum_{j=0}^{L-1}a_r(x_j)=\sum_{j=0}^{L-1}a_0(y_j)
$$

Therefore the following quantities are invariant:

- Residue-class sequence.
- Branch sequence.
- Full numerator valuation sequence.
- Extra valuation sequence.
- Total number of divisions by 3.
- Maximum valuation over a matched finite segment.

The equality holds step by step, not merely in an average sense.

---

## 21. Exact Affine Orbit Representation

Let a base trajectory satisfy:

$$
3^{a_j}y_{j+1}=4y_j-\rho_j
$$

where:

$$
\rho_j=\rho(y_j)
$$

and:

$$
a_j=\nu_3(M_0(y_j))
$$

Define the accumulated valuation:

$$
A_0=0
$$

$$
A_j=\sum_{i=0}^{j-1}a_i
$$

Define the accumulated affine correction recursively:

$$
B_0=0
$$

$$
B_{j+1}=4B_j+\rho_j3^{A_j}
$$

Then the exact finite-orbit representation is:

$$
y_j=\frac{4^j y_0-B_j}{3^{A_j}}
$$

The explicit correction term is:

$$
B_j=\sum_{i=0}^{j-1}\rho_i4^{j-1-i}3^{A_i}
$$

For the scaled orbit:

$$
x_j=\frac{4^j x_0-qB_j}{3^{A_j}}
$$

Since x_0 = q*y_0, the scaled affine representation again gives:

$$
x_j=qy_j
$$

The accumulated subtraction term scales by q.

The cumulative valuation remains unchanged.

---

## 22. Exact Logarithmic Orbit Identity

For every finite base trajectory:

$$
y_{j+1}=\frac{4y_j-\rho_j}{3^{a_j}}
$$

The normalized one-step ratio is:

$$
\frac{y_{j+1}}{y_j}=\frac{4}{3^{a_j}}\left(1-\frac{\rho_j}{4y_j}\right)
$$

The exact logarithmic identity is:

$$
\log\left(\frac{y_L}{y_0}\right)=L\log4-A_L\log3+\sum_{j=0}^{L-1}\log\left(1-\frac{\rho_j}{4y_j}\right)
$$

The final summation accounts for the residue-dependent subtraction terms.

Every term in this correction sum is negative.

The corresponding scaled orbit satisfies the identical normalized logarithmic relation.

$$
\frac{x_L}{x_0}=\frac{y_L}{y_0}
$$

This identity is exact and deterministic.

It should not be confused with the probabilistic average-drift approximation.

---

## 23. The Three Observed Base Attractors

The original finite computational verification identified three attracting periodic structures:

| Attractor | States | Minimal period |
|---|---|---:|
| Fixed point 1 | 1 | 1 |
| Fixed point 2 | 2 | 1 |
| Four-cycle | 22, 29, 38, 50 | 4 |

The two fixed points satisfy:

    1 -> 1

    2 -> 2

The four-cycle satisfies:

    22 -> 29 -> 38 -> 50 -> 22

All three attractors are preserved under exact scaling.

The finite observation of these three attractors does not establish that no additional cycles exist globally.

---

## 24. Exact Classification of Positive Fixed Points

Suppose y is a fixed point of the base map.

Then:

$$
T_0(y)=y
$$

For some positive integer a:

$$
3^a y=4y-\rho(y)
$$

Therefore:

$$
(4-3^a)y=\rho(y)
$$

The right-hand side is positive.

Consequently:

$$
3^a\lt4
$$

Since a is a positive integer, necessarily:

$$
a=1
$$

The fixed-point equation reduces to:

$$
y=\rho(y)
$$

Hence the only positive fixed points are:

$$
y=1
$$

and:

$$
y=2
$$

Both satisfy the original map definition.

This proves that the base system has exactly two positive fixed points.

By conjugacy, the scaled system has exactly two fixed points within S_r:

$$
x=4^r
$$

and:

$$
x=2\cdot4^r
$$

---

## 25. Exact Verification of the Base Four-Cycle

The observed four-cycle is:

    22 -> 29 -> 38 -> 50 -> 22

Its exact transition table is:

| State | Residue | Affine numerator | Full valuation | Next state |
|---:|---:|---:|---:|---:|
| 22 | 1 | 87 | 1 | 29 |
| 29 | 2 | 114 | 1 | 38 |
| 38 | 2 | 150 | 1 | 50 |
| 50 | 2 | 198 | 2 | 22 |

Explicitly:

$$
T_0(22)=\frac{87}{3}=29
$$

$$
T_0(29)=\frac{114}{3}=38
$$

$$
T_0(38)=\frac{150}{3}=50
$$

$$
T_0(50)=\frac{198}{9}=22
$$

All four states are distinct.

Therefore the minimal period is exactly four.

---

## 26. Exact Cycle Bijection

**Theorem.**

Every base cycle corresponds to a scaled cycle with the same minimal period.

Suppose:

$$
T_0^L(y)=y
$$

Then:

$$
T_r^L(qy)=qT_0^L(y)=qy
$$

Conversely, if a scaled state satisfies:

$$
T_r^L(qy)=qy
$$

the iterate conjugacy gives:

$$
qT_0^L(y)=qy
$$

Dividing by q yields:

$$
T_0^L(y)=y
$$

Thus periodicity is preserved in both directions.

Because the correspondence holds for every positive iteration index, minimal periods are preserved as well.

Every scaled cycle is the exact scaled image of a base cycle.

No additional periodic structure can arise solely from the scaling parameter.

---

## 27. The Generalized Fixed Points

At scaled level r, the first fixed point becomes:

$$
F_1^{(r)}=4^r
$$

The second fixed point becomes:

$$
F_2^{(r)}=2\cdot4^r
$$

Writing q = 4^r:

$$
M_r(q)=3q
$$

$$
M_r(2q)=6q
$$

Because q is coprime to 3:

$$
T_r(q)=q
$$

$$
T_r(2q)=2q
$$

Both remain fixed points at every scaled level.

---

## 28. The Generalized Four-Cycle

The scaled four-cycle is:

$$
C_4^{(r)}=4^r(22,29,38,50)
$$

Equivalently:

    22q -> 29q -> 38q -> 50q -> 22q

The corresponding affine numerators are:

    87q, 114q, 150q, 198q

Their full valuation sequence remains:

    1, 1, 1, 2

Consequently, the scaled cycle closes exactly.

Its minimal period remains four.

---

## 29. Explicit Attractors at Different Scaled Levels

| r | Scale factor | First fixed point | Second fixed point | Four-cycle |
|---:|---:|---:|---:|---|
| 0 | 1 | 1 | 2 | 22, 29, 38, 50 |
| 1 | 4 | 4 | 8 | 88, 116, 152, 200 |
| 2 | 16 | 16 | 32 | 352, 464, 608, 800 |
| 3 | 64 | 64 | 128 | 1408, 1856, 2432, 3200 |
| 4 | 256 | 256 | 512 | 5632, 7424, 9728, 12800 |
| 5 | 1024 | 1024 | 2048 | 22528, 29696, 38912, 51200 |

These attractors are obtained directly from the algebraic theorem.

They are not independent numerical discoveries at each scaled level.

---

## 30. Cycle Valuation Profiles

The full numerator valuation at fixed point 1 is:

    1

The full numerator valuation at fixed point 2 is:

    1

The four-cycle valuation sequence is:

    1, 1, 1, 2

Its total valuation is:

$$
K=1+1+1+2=5
$$

Its mean valuation per compressed iteration is:

$$
\frac{K}{L}=\frac54
$$

| Attractor | Period | Full valuation sum | Extra valuation sum |
|---|---:|---:|---:|
| Fixed point 1 | 1 | 1 | 0 |
| Fixed point 2 | 1 | 1 | 0 |
| Four-cycle | 4 | 5 | 1 |

These valuation profiles remain unchanged at every scaled level.

---

## 31. The General Diophantine Cycle Equation

Consider a base cycle of length L.

Its one-step relations are:

$$
3^{a_j}y_{j+1}=4y_j-\rho_j
$$

Define the total valuation:

$$
K=\sum_{j=0}^{L-1}a_j
$$

Using the affine orbit representation and periodicity:

$$
3^K y_0=4^L y_0-B_L
$$

Therefore:

$$
(4^L-3^K)y_0=B_L
$$

The cycle starting value satisfies:

$$
y_0=\frac{B_L}{4^L-3^K}
$$

where:

$$
B_L=\sum_{j=0}^{L-1}\rho_j4^{L-1-j}3^{A_j}
$$

This equation gives a necessary arithmetic condition for every positive periodic orbit.

A candidate solution must additionally satisfy the prescribed residue and exact valuation conditions at every step.

---

## 32. The Cycle Equation Under Scaling

For the scaled system:

$$
3^{a_j}x_{j+1}=4x_j-q\rho_j
$$

Iterating around a cycle gives:

$$
(4^L-3^K)x_0=qB_L
$$

Consequently:

$$
x_0=\frac{qB_L}{4^L-3^K}
$$

Comparing with the base cycle equation:

$$
x_0=qy_0
$$

Thus scaling introduces no new Diophantine condition.

The normalized cycle equation is exactly the same at every scaled level.

This provides a second algebraic proof of cycle preservation.

---

## 33. Explicit Diophantine Verification of the Four-Cycle

For the observed four-cycle:

    L = 4

    K = 5

    Residues = (1, 2, 2, 2)

    Valuations = (1, 1, 1, 2)

The denominator is:

$$
4^4-3^5=256-243=13
$$

The accumulated correction is:

$$
B_4=64+96+72+54=286
$$

Therefore:

$$
y_0=\frac{286}{13}=22
$$

At scaled level r:

$$
x_0=\frac{286\cdot4^r}{13}
$$

Hence:

$$
x_0=22\cdot4^r
$$

The closed Diophantine equation reproduces the observed cycle exactly.

---

## 34. Necessary Valuation Condition for Positive Cycles

Because every residue selector is positive:

$$
B_L\gt0
$$

For a positive cycle starting value, the cycle equation requires:

$$
4^L-3^K\gt0
$$

Equivalently:

$$
3^K\lt4^L
$$

Taking logarithms:

$$
\frac{K}{L}\lt\frac{\log4}{\log3}
$$

The critical value is approximately:

    log(4) / log(3) = 1.2618595071

The observed four-cycle satisfies:

    K / L = 5 / 4 = 1.25

This necessary condition is invariant under scaling.

It does not by itself exclude additional positive cycles.

---

## 35. First-Descent Stopping Time

Define the base first-descent stopping time:

$$
\sigma_0(y)=\min\{j\geq1:T_0^j(y)\lt y\}
$$

If no first descent exists, the stopping time may be assigned infinity.

The corresponding scaled stopping time satisfies:

$$
\sigma_r(qy)=\sigma_0(y)
$$

This follows because:

$$
T_r^j(qy)=qT_0^j(y)
$$

and multiplication by a positive constant preserves strict inequalities.

Thus scaling preserves the first iteration at which a trajectory falls below its initial state.

It also preserves the absence of such a descent.

First-descent time must be distinguished from transient length and cycle-entry time.

---

## 36. Transient Length and Cycle-Entry Time

Let C denote the union of the three observed attractors.

    C = {1, 2, 22, 29, 38, 50}

Define the first entry into this set:

$$
\tau_0(y)=\min\{j\geq0:T_0^j(y)\in C\}
$$

The corresponding scaled target set is:

$$
C^{(r)}=qC
$$

The scaled entry time satisfies:

$$
\tau_r(qy)=\tau_0(y)
$$

The same result applies to entry into any corresponding eventual cycle.

A state already belonging to the target cycle set has entry time zero under this convention.

The transient length is preserved exactly.

---

## 37. Preservation of Basin Membership

For any base cycle C, let its basin be the set of admissible states eventually entering C.

Denote this basin by B_0(C).

The corresponding scaled basin satisfies:

$$
B_r(qC)=qB_0(C)
$$

Therefore:

    y belongs to B_0(C)

if and only if:

    q*y belongs to B_r(qC).

Scaling preserves:

- Eventual attractor.
- Cycle-entry time.
- Cycle-entry phase.
- Transient trajectory.
- Subsequent periodic trajectory.
- Basin membership.

Basin counts are consequently identical on corresponding finite domains.

---

## 38. Exact Scaling of Reduced and Raw Peaks

For a finite base trajectory segment of length L, define its reduced peak:

$$
P_0(y;L)=\max_{0\leq j\leq L}T_0^j(y)
$$

The corresponding scaled peak is:

$$
P_r(qy;L)=qP_0(y;L)
$$

The raw affine values also satisfy:

$$
M_r(x_j)=qM_0(y_j)
$$

Therefore the maximum raw affine numerator over a matched segment scales by q.

This distinguishes two possible peak conventions:

- Maximum compressed state.
- Maximum raw affine numerator.

Both scale linearly, provided the same convention and corresponding trajectory segment are used.

The iteration indices attaining the peaks remain unchanged.

---

## 39. Preservation of Normalized Orbit Ratios

For every corresponding state:

$$
\frac{T_r(qy)}{qy}=\frac{T_0(y)}{y}
$$

More generally:

$$
\frac{x_j}{x_0}=\frac{y_j}{y_0}
$$

The normalized peak identity is:

$$
\frac{P_r(qy;L)}{qy}=\frac{P_0(y;L)}{y}
$$

The generalized system preserves:

- Relative growth.
- Relative contraction.
- Normalized peak ratios.
- Relative orbit geometry.
- Logarithmic increments.
- First-descent behavior.

Only absolute magnitudes are changed by the scaling factor.

---

## 40. The 3-Adic Drift Model

The base research considers the geometric valuation model:

$$
\Pr(a=k)=\frac{2}{3^k}
$$

for positive integers k.

The first probabilities are:

| Full valuation k | Probability |
|---:|---:|
| 1 | 2/3 |
| 2 | 2/9 |
| 3 | 2/27 |
| 4 | 2/81 |
| 5 | 2/243 |
| 6 | 2/729 |

The expected full valuation is:

$$
E[a]=\frac32
$$

Its variance under the model is:

$$
\mathrm{Var}(a)=\frac34
$$

Ignoring the finite subtraction correction, the approximate multiplier is:

$$
\frac{4}{3^a}
$$

The model average logarithmic drift is:

$$
\Delta=\log4-\frac32\log3
$$

Numerically:

    Delta = -0.2616240719 approximately

The associated geometric factor is:

$$
\lambda=\frac{4}{3\sqrt3}
$$

Numerically:

    Lambda = 0.7698003589 approximately

The simplified model therefore has a negative average logarithmic drift.

The exact normalized ratios are invariant under scaling, so every scaled level inherits the same drift viewpoint.

This probabilistic model is not a proof of deterministic global convergence.

---

## 41. Global Three-Attractor Conjecture

The base conjecture states that every admissible positive integer eventually enters one of:

    1 -> 1

    2 -> 2

    22 -> 29 -> 38 -> 50 -> 22

The generalized conjecture states that every x in S_r eventually enters one of:

    q -> q

    2q -> 2q

    22q -> 29q -> 38q -> 50q -> 22q

where q = 4^r.

The conjecture concerns all admissible positive states, not merely the finite verified interval.

The scaling theorem does not prove this global statement.

---

## 42. Equivalence of the Global Conjectures

**Theorem.**

The generalized three-attractor convergence conjecture holds at any one scaled level if and only if it holds for the base system.

**Proof.**

Suppose the base conjecture holds.

For every scaled state x = q*y, the base state y eventually enters one of the three observed attractors.

By iterate conjugacy, the scaled state enters the corresponding scaled attractor after exactly the same number of iterations.

Conversely, suppose universal convergence holds at a fixed scaled level.

Applying the inverse scaling bijection transports every corresponding orbit back to the base system.

Therefore the base conjecture holds.

The global convergence problem is consequently equivalent at every scaled level.

A hypothetical additional base cycle would generate a corresponding scaled cycle.

A hypothetical unbounded base trajectory would generate a corresponding unbounded trajectory at every scaled level.

---

## 43. Original Base Computational Verification

The scaled-family article inherits the original base computation through the inclusive upper bound:

$$
N=10^9
$$

The admissible starting states satisfy:

$$
1\leq y\leq10^9
$$

and:

$$
3\nmid y
$$

The total number of admissible starting values is:

    666,666,667

The reported basin counts are:

| Attractor | Count | Reported percentage |
|---|---:|---:|
| Fixed point 1 | 66,019,616 | 9.902942395% |
| Fixed point 2 | 432,100,455 | 64.815068218% |
| Four-cycle | 168,546,596 | 25.281989387% |
| Total | 666,666,667 | 100% |

The article reports zero overflow.

All tested admissible starts were classified into the three observed attractors.

These are inherited base-system results.

They are not presented as a new independent billion-scale computation of every scaled system.

---

## 44. Basin Distribution and Numerical Consistency

The basin counts satisfy:

    66,019,616
    + 432,100,455
    + 168,546,596
    = 666,666,667

The observed finite-range distribution is approximately:

    Fixed point 1 | ###                  9.9029%
    Fixed point 2 | #################### 64.8151%
    Four-cycle    | ########            25.2820%

The second fixed point has the largest observed basin within the original verified range.

The four-cycle has the second-largest observed basin.

The first fixed point has the smallest observed basin.

These finite percentages should not be interpreted as proved limiting natural densities.

---

## 45. Original Computational Records

The scaled-family article reports the following inherited records:

| Quantity | Reported value |
|---|---:|
| Inclusive base cutoff | 1,000,000,000 |
| Admissible starts | 666,666,667 |
| Maximum transient length | 405 |
| Start attaining maximum transient | 833,560,375 |
| Maximum accumulated divisions by 3 | 529 |
| Start attaining maximum accumulated divisions | 833,560,375 |
| Largest reduced state | 164,210,561,845,359,809 |
| Start attaining largest reduced state | 664,934,564 |
| Reported overflow | 0 |

The transient-length and cumulative-valuation records are attained by the same reported starting value.

The largest reduced peak is attained by a different starting value.

All these records transfer exactly to corresponding scaled finite domains.

---

## 46. Supplementary Exact Record Replay

An independent small reference replay of the two reported record-starting values gives the following results.

| Starting value | Cycle-entry steps | Total full valuations | Reduced peak | Destination |
|---:|---:|---:|---:|---:|
| 833,560,375 | 405 | 529 | 704,592,789,505 | Fixed point 2 |
| 664,934,564 | 234 | 313 | 164,210,561,845,359,809 | Fixed point 2 |

The replay uses exact arbitrary-precision integer arithmetic.

It stops upon first entry into the union of the three observed attractors.

These supplementary checks reproduce the principal reported trajectory records.

They do not independently establish that these values are global maxima over the entire billion-scale finite interval.

That maximality remains inherited from the original exhaustive base computation.

---

## 47. Counting Admissible Starting Values

For a positive integer cutoff N, the number of admissible base states is:

$$
A_0(N)=N-\left\lfloor\frac{N}{3}\right\rfloor
$$

At the original computational cutoff:

$$
A_0(10^9)=666666667
$$

For a scaled numerical cutoff X, define:

$$
m=\left\lfloor\frac{X}{q}\right\rfloor
$$

Then:

$$
A_r(X)=m-\left\lfloor\frac{m}{3}\right\rfloor
$$

In particular:

$$
A_r(qN)=A_0(N)
$$

Corresponding finite domains therefore contain exactly the same number of admissible starting values.

---

## 48. Natural Density of the Scaled Domains

The base admissible domain has natural density:

$$
d(S)=\frac23
$$

The scaled domain has natural density:

$$
d(S_r)=\frac{2}{3\cdot4^r}
$$

Examples:

| r | Scale factor | Natural density |
|---:|---:|---:|
| 0 | 1 | 2/3 |
| 1 | 4 | 1/6 |
| 2 | 16 | 1/24 |
| 3 | 64 | 1/96 |
| 4 | 256 | 1/384 |
| 5 | 1024 | 1/1536 |

The scaled domains become progressively sparser within the positive integers.

Their normalized dynamical structures remain exactly equivalent.

Domain density must be distinguished from the relative basin proportions inside the admissible domain.

---

## 49. Exact Transfer of the Original Finite Verification

The original verified base interval is:

$$
S\cap[1,10^9]
$$

At scaled level r, the corresponding interval is:

$$
S_r\cap[1,4^r10^9]
$$

The scaling bijection transports every verified base trajectory to this corresponding scaled set.

| r | Scale factor | Absolute upper bound | Admissible starts |
|---:|---:|---:|---:|
| 0 | 1 | 1,000,000,000 | 666,666,667 |
| 1 | 4 | 4,000,000,000 | 666,666,667 |
| 2 | 16 | 16,000,000,000 | 666,666,667 |
| 3 | 64 | 64,000,000,000 | 666,666,667 |
| 4 | 256 | 256,000,000,000 | 666,666,667 |
| 5 | 1024 | 1,024,000,000,000 | 666,666,667 |
| 6 | 4096 | 4,096,000,000,000 | 666,666,667 |
| 7 | 16384 | 16,384,000,000,000 | 666,666,667 |

These larger numerical cutoffs refer only to the corresponding scaled admissible domains.

They do not represent exhaustive verification of every positive integer below those numerical cutoffs.

---

## 50. Exact Transfer of Basin Counts

For every nonnegative integer r, the inherited basin counts on the corresponding finite scaled domain are:

| Scaled attractor | Inherited basin count |
|---|---:|
| Fixed point q | 66,019,616 |
| Fixed point 2q | 432,100,455 |
| Four-cycle q*(22,29,38,50) | 168,546,596 |
| Total | 666,666,667 |

The corresponding percentages remain unchanged.

The result follows from the bijective preservation of basin membership.

No additional large-scale trajectory search is required for this transfer.

The transfer is conditional on the correctness of the original finite computational verification.

---

## 51. Exact Transfer of Transient Records

The maximum reported transient length remains:

    405 compressed iterations

The corresponding record-starting value is:

$$
n_{\max}^{(r)}=4^r\cdot833560375
$$

The maximum accumulated number of divisions by 3 remains:

    529

Examples:

| r | Scale factor | Maximum-transient starting value |
|---:|---:|---:|
| 0 | 1 | 833,560,375 |
| 1 | 4 | 3,334,241,500 |
| 2 | 16 | 13,336,966,000 |
| 3 | 64 | 53,347,864,000 |
| 4 | 256 | 213,391,456,000 |

The transient length and cumulative valuation remain invariant.

The corresponding starting value scales linearly.

---

## 52. Exact Transfer of Peak Records

The original largest reduced state is:

    164,210,561,845,359,809

The corresponding scaled maximum is:

$$
P_{\max}^{(r)}=4^r\cdot164210561845359809
$$

Its corresponding starting value is:

$$
n_{\mathrm{peak}}^{(r)}=4^r\cdot664934564
$$

The first few scaled peak records are:

| r | Scale factor | Largest reduced state |
|---:|---:|---:|
| 0 | 1 | 164,210,561,845,359,809 |
| 1 | 4 | 656,842,247,381,439,236 |
| 2 | 16 | 2,627,368,989,525,756,944 |
| 3 | 64 | 10,509,475,958,103,027,776 |
| 4 | 256 | 42,037,903,832,412,111,104 |

These values are exact integer multiples of the original reported maximum.

They illustrate how absolute trajectory magnitudes increase without altering normalized dynamics.

---

## 53. Exact Finite Transfer Theorem

**Theorem.**

For every nonnegative integer r, every scaled starting value of the form:

$$
x=4^r y
$$

with:

$$
1\leq y\leq10^9
$$

and:

$$
3\nmid y
$$

inherits the corresponding reported base convergence outcome.

The destination is one of:

    4^r

    2*4^r

    4^r*(22,29,38,50)

The corresponding transient length is identical.

The complete valuation sequence is identical.

The reduced and raw affine peaks are multiplied by 4^r.

The theorem is an exact algebraic transfer of the original computational evidence.

It is not a proof of unrestricted global convergence.

---

## 54. Python Reference Implementation

The following supplementary reference implementation uses exact arbitrary-precision integer arithmetic.

    def valuation3(n):
        if n <= 0:
            raise ValueError("Expected a positive integer")

        a = 0

        while n % 3 == 0:
            n //= 3
            a += 1

        return a


    def strip3(n):
        if n <= 0:
            raise ValueError("Expected a positive integer")

        while n % 3 == 0:
            n //= 3

        return n


    def admissible(n):
        return n > 0 and n % 3 != 0


    def scale_factor(r):
        if not isinstance(r, int) or r < 0:
            raise ValueError("Expected nonnegative integer r")

        return 4 ** r


    def base_numerator(y):
        if not admissible(y):
            raise ValueError("Invalid base state")

        return 4 * y - y % 3


    def T0(y):
        return strip3(base_numerator(y))


    def normalize(x, r):
        q = scale_factor(r)

        if x <= 0 or x % q != 0:
            raise ValueError("Invalid scaled state")

        y = x // q

        if not admissible(y):
            raise ValueError("Invalid normalized state")

        return y


    def scaled_numerator(x, r):
        normalize(x, r)

        q = scale_factor(r)

        return 4 * x - q * (x % 3)


    def Tr(x, r):
        return strip3(scaled_numerator(x, r))

The implementation explicitly distinguishes the base and scaled maps.

No floating-point arithmetic is required.

---

## 55. Exact Conjugacy Verification

The following verifier checks the affine scaling identity, valuation preservation, and compressed-map conjugacy.

    def verify_conjugacy(limit=10000, max_r=6):
        checked = 0

        for r in range(max_r + 1):
            q = scale_factor(r)

            for y in range(1, limit + 1):
                if not admissible(y):
                    continue

                x = q * y

                m0 = base_numerator(y)
                mr = scaled_numerator(x, r)

                assert mr == q * m0

                assert valuation3(mr) == valuation3(m0)

                assert Tr(x, r) == q * T0(y)

                checked += 1

        print("Conjugacy checks:", checked)
        print("All checks passed.")


    verify_conjugacy()

Expected output:

    Conjugacy checks: 46669
    All checks passed.

An equivalent exact-integer verification was executed during preparation of this README.

All 46,669 tested state-and-scale pairs satisfied the three identities.

The finite verification illustrates the theorem but does not replace its algebraic proof.

---

## 56. Complete Orbit Verification

The following reference code compares finite trajectories.

    def orbit(n, step, length):
        states = [n]

        for _ in range(length):
            n = step(n)
            states.append(n)

        return states


    def verify_orbit(y, r, length=100):
        q = scale_factor(r)

        base = orbit(y, T0, length)

        scaled = orbit(
            q * y,
            lambda x: Tr(x, r),
            length
        )

        assert scaled == [q * n for n in base]

        assert max(scaled) == q * max(base)

        return True


    for y in [1, 2, 4, 5, 7, 8, 22, 29, 100, 1000]:
        for r in range(7):
            assert verify_orbit(y, r)

This supplementary verifier checks complete finite orbit segments rather than isolated transitions.

---

## 57. Exact Cycle Verification

Define the observed base cycles:

    F1 = (1,)

    F2 = (2,)

    C4 = (22, 29, 38, 50)


    def verify_cycle(cycle, step):
        assert len(set(cycle)) == len(cycle)

        for i, x in enumerate(cycle):
            expected = cycle[(i + 1) % len(cycle)]

            assert step(x) == expected

        return True


    assert verify_cycle(F1, T0)
    assert verify_cycle(F2, T0)
    assert verify_cycle(C4, T0)


    for r in range(10):
        q = scale_factor(r)

        for cycle in [F1, F2, C4]:
            scaled_cycle = tuple(q * n for n in cycle)

            assert verify_cycle(
                scaled_cycle,
                lambda x: Tr(x, r)
            )

The distinctness of the listed cycle states establishes their minimal periods.

---

## 58. Reference Basin Classification

The following function classifies a trajectory according to its first entry into one of the three observed attractors.

    TARGETS = {
        1: "F1",
        2: "F2",
        22: "C4",
        29: "C4",
        38: "C4",
        50: "C4"
    }


    def classify_base(n, max_steps=100000):
        if not admissible(n):
            raise ValueError("Invalid base state")

        seen = set()
        peak = n
        valuation_total = 0

        for j in range(max_steps + 1):

            if n in TARGETS:
                return (
                    TARGETS[n],
                    j,
                    valuation_total,
                    peak
                )

            if n in seen:
                return (
                    "OTHER_CYCLE",
                    j,
                    valuation_total,
                    peak
                )

            if j == max_steps:
                break

            seen.add(n)

            m = base_numerator(n)

            a = valuation3(m)

            valuation_total += a

            n = m // (3 ** a)

            peak = max(peak, n)

        return (
            "UNRESOLVED",
            max_steps,
            valuation_total,
            peak
        )


    def classify_scaled(x, r, max_steps=100000):
        q = scale_factor(r)

        y = normalize(x, r)

        basin, steps, total, peak = classify_base(
            y,
            max_steps
        )

        return basin, steps, total, q * peak

The scaled classification is obtained by exact normalization.

This avoids redundant evaluation of dynamically equivalent trajectories.

---

## 59. Reproduction of the Reported Record Trajectories

The following assertions reproduce the two principal record trajectories.

    result1 = classify_base(833560375)

    assert result1 == (
        "F2",
        405,
        529,
        704592789505
    )


    result2 = classify_base(664934564)

    assert result2 == (
        "F2",
        234,
        313,
        164210561845359809
    )


    print("Record trajectory checks passed.")

The corresponding scaled records can be generated without repeating the full trajectory search.

    for r in range(7):
        q = scale_factor(r)

        result = classify_scaled(
            q * 833560375,
            r
        )

        assert result == (
            "F2",
            405,
            529,
            q * 704592789505
        )

        result = classify_scaled(
            q * 664934564,
            r
        )

        assert result == (
            "F2",
            234,
            313,
            q * 164210561845359809
        )

The destination labels F1, F2, and C4 identify the corresponding normalized attractors.

---

## 60. First-Descent Reference Implementation

The following function searches for the first iteration below the initial state.

    def first_descent(n, step, max_steps=100000):
        start = n
        seen = {n}

        for j in range(1, max_steps + 1):
            n = step(n)

            if n < start:
                return j

            if n in seen:
                return None

            seen.add(n)

        return None


    def verify_first_descent(y, r):
        q = scale_factor(r)

        base_time = first_descent(y, T0)

        scaled_time = first_descent(
            q * y,
            lambda x: Tr(x, r)
        )

        assert base_time == scaled_time

The value None means that no first descent was found under the stated search conditions.

A finite search limit alone does not establish an infinite stopping time.

---

## 61. Small-Range Computational Reproduction

The following reference scanner performs a transparent finite-range basin classification.

    def scan_base(limit):
        counts = {
            "F1": 0,
            "F2": 0,
            "C4": 0,
            "OTHER_CYCLE": 0,
            "UNRESOLVED": 0
        }

        for y in range(1, limit + 1):
            if not admissible(y):
                continue

            basin, steps, total, peak = classify_base(y)

            counts[basin] += 1

        expected = limit - limit // 3

        assert sum(counts.values()) == expected

        return counts


    print(scan_base(10000))

This reference scanner is intended for inspection and modest numerical experiments.

It is not optimized for billion-scale exhaustive verification.

The original production data and implementation should be consulted in the corresponding base research archive.

---

## 62. Generalized Inverse Branches

Suppose z is an admissible base target and y is one of its predecessors.

Then:

$$
4y-\rho=3^a z
$$

where:

$$
\rho\in\{1,2\}
$$

and:

$$
a\geq1
$$

Solving for y:

$$
y=\frac{3^a z+\rho}{4}
$$

A candidate predecessor must satisfy:

- Positivity.
- Integer divisibility.
- The prescribed residue class modulo 3.
- The exact numerator valuation.

For a scaled target w = q*z, the inverse formula becomes:

$$
x=\frac{3^a w+q\rho}{4}
$$

Therefore:

$$
x=q\frac{3^a z+\rho}{4}
$$

Every admissible scaled predecessor is exactly q times its corresponding base predecessor.

The inverse dynamical graphs are conjugate as well.

---

## 63. Directed Graph Interpretation

The base dynamical system can be represented as a directed graph.

Every admissible positive integer is a vertex.

Each vertex has exactly one outgoing edge determined by T_0.

The scaled system is obtained by relabeling every base vertex y as q*y.

The following graph properties are preserved:

- Directed edges.
- Predecessor relationships.
- Directed paths.
- Periodic components.
- Minimal cycle lengths.
- Transient trees.
- Distance to corresponding cycles.
- Basin membership.
- Reachability.

The generalized family therefore consists of isomorphic directed dynamical graphs on different integer lattices.

---

## 64. Arithmetic and Geometric Mean Multipliers

Under the geometric valuation model:

$$
\Pr(a=k)=\frac{2}{3^k}
$$

The arithmetic mean of the simplified multiplier is:

$$
E[4\cdot3^{-a}]=1
$$

However, the geometric mean multiplier is:

$$
\exp(E[\log(4\cdot3^{-a})])=\frac{4}{3\sqrt3}
$$

The arithmetic mean equals one.

The geometric mean is less than one.

The exact subtractive map contains the additional factor:

$$
1-\frac{\rho(y)}{4y}
$$

This factor is positive and strictly less than one.

These observations clarify the distinction between arithmetic averages, logarithmic averages, and exact finite-state corrections.

They do not establish unconditional deterministic convergence.

---

## 65. Further Generalization Beyond Powers of 4

The scaling proof uses the properties:

$$
q\equiv1\pmod3
$$

and:

$$
\gcd(q,3)=1
$$

Every power of 4 satisfies both conditions.

The same branch-preserving construction can therefore be defined for any positive integer q satisfying:

$$
q\equiv1\pmod3
$$

On the domain qS, define:

$$
M_q(x)=4x-q\rho(x)
$$

After complete 3-adic reduction:

$$
T_q(x)=\frac{M_q(x)}{3^{\nu_3(M_q(x))}}
$$

The same factorization yields:

$$
T_q(qy)=qT_0(y)
$$

This is a supplementary extension of the original scaling argument.

The primary published family remains the family with q = 4^r.

---

## 66. Exact Scaling Versus Fixed Numerical Cutoffs

A corresponding scaled interval has upper bound qN when the base interval has upper bound N.

At a fixed absolute numerical cutoff X, the normalized base cutoff is:

$$
\left\lfloor\frac{X}{q}\right\rfloor
$$

Consequently:

- Equal normalized cutoffs produce equal admissible counts.
- Equal normalized cutoffs produce equal basin counts.
- Equal absolute cutoffs generally produce different admissible counts.
- Absolute peak magnitudes depend on the scaling factor.
- Computational runtime depends on implementation and arithmetic representation.

A larger absolute cutoff obtained through scaling must not be interpreted as an independently expanded base verification.

---

## 67. Transfer of Results From Base Versions 2, 3, and 4

The conjugacy theorem is independent of the historical finite cutoff.

It therefore provides a general transfer mechanism for applicable results from the later base research versions.

The later base publications are:

- [Base Version 2 — Zenodo 22834517](https://doi.org/10.5281/zenodo.22834517)
- [Base Version 3 — Zenodo 22922802](https://doi.org/10.5281/zenodo.22922802)
- [Base Version 4 — Zenodo 24158646](https://doi.org/10.5281/zenodo.24158646)

The exact transformation rules are:

| Base property | Generalized transformation |
|---|---|
| Initial state | Multiply by q |
| Compressed orbit state | Multiply by q |
| Raw affine numerator | Multiply by q |
| Fixed point | Multiply by q |
| Cycle state | Multiply by q |
| Minimal period | Unchanged |
| Branch sequence | Unchanged |
| Valuation sequence | Unchanged |
| Total valuation | Unchanged |
| First-descent time | Unchanged |
| Cycle-entry time | Unchanged |
| Transient length | Unchanged |
| Absolute reduced peak | Multiply by q |
| Absolute raw peak | Multiply by q |
| Normalized peak | Unchanged |
| Peak iteration index | Unchanged |
| Basin destination | Corresponding scaled attractor |
| Matched finite cutoff | Multiply by q |
| Matched admissible count | Unchanged |
| Matched basin count | Unchanged |
| Normalized logarithmic increment | Unchanged |

Any additional theorem from the base research series must be transferred according to its precise hypotheses and mathematical definitions.

The numerical records and additional results of the later versions are not reproduced here without direct source verification.

---

## 68. Scientific Contributions

The principal contributions of the generalized-family research are:

1. Construction of an infinite family of subtractive ternary dynamical systems.

2. Identification of the invariant scaled admissible domains.

3. Exact preservation of nonzero residue classes modulo 3.

4. Exact preservation of 3-adic valuations.

5. Proof of the affine scaling identity.

6. Proof of one-step algebraic conjugacy.

7. Proof of conjugacy for all iterates.

8. Bidirectional correspondence of periodic trajectories.

9. Preservation of minimal cycle lengths.

10. Exact scaling of the two fixed points.

11. Exact scaling of the observed four-cycle.

12. Preservation of the Diophantine cycle equation.

13. Preservation of transient lengths.

14. Preservation of valuation totals.

15. Preservation of basin membership.

16. Exact scaling of reduced and raw affine peaks.

17. Preservation of normalized orbit ratios.

18. Algebraic transfer of the original finite computational verification.

19. Equivalence of the generalized and base convergence conjectures.

The principal contribution is an exact structural theorem rather than a statistical similarity between numerical experiments.

---

## 69. What Is Proved and What Remains Open

| Research statement | Scientific status |
|---|---|
| Base map definition | Exact |
| Scaled map definition | Exact |
| Scaled-domain invariance | Proved |
| Residue preservation | Proved |
| Valuation preservation | Proved |
| One-step conjugacy | Proved |
| All-iterate conjugacy | Proved |
| Fixed-point correspondence | Proved |
| Exactly two fixed points in each scaled domain | Proved |
| Periodic-orbit correspondence | Proved |
| Minimal-period preservation | Proved |
| Transient-length preservation | Proved |
| Basin correspondence | Proved |
| Peak scaling | Proved |
| Original finite base verification | Reported computational result |
| Transfer of finite verification | Exact algebraic consequence |
| Negative logarithmic drift | Model-based heuristic |
| Universal three-attractor convergence | Open conjecture |
| Global exclusion of additional cycles | Open problem |
| Global exclusion of unbounded trajectories | Open problem |
| Limiting basin densities | Not established by this article |

The scaling theorem does not solve the unresolved base convergence problem.

It proves that the corresponding global problem is equivalent at every scaled level.

---

## 70. Open Research Problems

Important questions include:

- Can universal convergence to the three observed attractors be proved?
- Can all additional positive periodic cycles be excluded?
- Can unbounded positive trajectories be excluded?
- Do the three observed basins possess natural densities?
- What are the asymptotic distributions of transient lengths?
- Can stronger deterministic first-descent bounds be established?
- Can the Diophantine cycle equation exclude additional cycle lengths?
- Can inverse-branch structures yield stronger global results?
- How closely do deterministic valuation sequences follow the geometric model?
- Which additional base-version results admit exact scaling transfer?

Because the systems are conjugate, resolving the corresponding base problem resolves it simultaneously for every scaled level.

---

## 71. Reproducibility and Research Archive

The published article describes a supplementary archive containing:

- LaTeX source.
- Compiled PDF.
- Python scaling verifier.
- Machine-readable JSON statement of the scaling rules.
- README documentation.
- Clearly labelled inherited base computational summary.

The small scaling verifier checks:

    M_r(4^r*y) = 4^r*M_0(y)

    valuation3(M_r(4^r*y)) = valuation3(M_0(y))

    T_r(4^r*y) = 4^r*T_0(y)

It can also compare multiple iterates.

These checks are consistency tests.

The mathematical proof is the exact affine factorization combined with the coprimality of 4^r and 3.

The supplementary reference code in this README should be distinguished from the original production scanner.

---

## 72. Suggested Repository Organization

A possible research directory organization is:

    (4k−4^r{1,2})∕3-v1/
    |
    |-- README.md
    |-- paper.pdf
    |-- paper.tex
    |
    |-- src/
    |   |-- scaled_map.py
    |   |-- verify_conjugacy.py
    |   |-- verify_cycles.py
    |   |-- verify_records.py
    |
    |-- data/
    |   |-- base_v1_reference.json
    |   |-- scaling_rules.json
    |   |-- scaled_records.json
    |
    |-- tests/
    |   |-- test_conjugacy.py
    |   |-- test_cycles.py
    |   |-- test_records.py
    |
    |-- references/
    |   |-- publications.bib
    |
    |-- manifest.sha256

This is a suggested organization rather than a claim about the existing archive filenames.

---

## 73. Machine-Readable Research Metadata

    {
      "author": "Farhad Banazadeh",
      "orcid": "0009-0004-7023-0298",
      "email": "fn.bana@hotmail.com",
      "publication_date": "2026-09-09",
      "research_family": "Subtractive ternary Collatz-type map",
      "base_oeis": "A399120",
      "base_versions": {
        "v1": "10.5281/zenodo.22662980",
        "v2": "10.5281/zenodo.22834517",
        "v3": "10.5281/zenodo.22922802",
        "v4": "10.5281/zenodo.24158646"
      },
      "scaled_family_doi": "10.5281/zenodo.22671949",
      "scale_factor": "4^r",
      "scale_parameter_minimum": 0,
      "base_domain": "y > 0 and y mod 3 != 0",
      "scaled_domain": "4^r * S",
      "residue_selector": "n mod 3",
      "base_numerator": "4*y - (y mod 3)",
      "scaled_numerator": "4*x - 4^r*(x mod 3)",
      "compression_prime": 3,
      "compression_type": "complete",
      "conjugacy": "T_r(4^r*y) = 4^r*T_0(y)",
      "base_fixed_points": [1, 2],
      "observed_base_four_cycle": [22, 29, 38, 50],
      "four_cycle_residues": [1, 2, 2, 2],
      "four_cycle_valuations": [1, 1, 1, 2],
      "four_cycle_total_valuation": 5,
      "four_cycle_diophantine_numerator": 286,
      "four_cycle_diophantine_denominator": 13,
      "base_v1_computation": {
        "upper_bound_inclusive": 1000000000,
        "admissible_starts": 666666667,
        "fixed_point_1_basin": 66019616,
        "fixed_point_2_basin": 432100455,
        "four_cycle_basin": 168546596,
        "unclassified": 0,
        "reported_overflow": 0,
        "maximum_transient": 405,
        "maximum_transient_start": 833560375,
        "maximum_accumulated_valuation": 529,
        "maximum_accumulated_valuation_start": 833560375,
        "maximum_reduced_peak": 164210561845359809,
        "maximum_reduced_peak_start": 664934564
      },
      "supplementary_record_replay": {
        "833560375": {
          "cycle_entry_steps": 405,
          "total_full_valuation": 529,
          "reduced_peak": 704592789505,
          "destination": 2
        },
        "664934564": {
          "cycle_entry_steps": 234,
          "total_full_valuation": 313,
          "reduced_peak": 164210561845359809,
          "destination": 2
        }
      },
      "scaling_theorem": "proved",
      "global_convergence": "open_conjecture",
      "repository": "https://github.com/FarhadBanazadeh/sequence-computations"
    }

---

## 74. Citation of the Generalized-Family Article

If this research is used in mathematical, theoretical, or computational work, please cite:

Farhad Banazadeh (2026).

*A 4^r-Scaled Family of the Ternary (4k − 1(2))/3 Collatz-Type Map: Exact Algebraic Conjugacy, Cycle Preservation, and Transfer of the 10^9 Finite Verification.*

Zenodo.

DOI: [10.5281/zenodo.22671949](https://doi.org/10.5281/zenodo.22671949)

---

## 75. BibTeX: Generalized Scaled Family

    @misc{banazadeh2026ternary_subtractive_scaled,
      author = {Banazadeh, Farhad},
      title = {A {$4^r$}-Scaled Family of the Ternary
               {$(4k-1(2))/3$} Collatz-Type Map:
               Exact Algebraic Conjugacy, Cycle Preservation,
               and Transfer of the {$10^9$} Finite Verification},
      year = {2026},
      month = {September},
      publisher = {Zenodo},
      doi = {10.5281/zenodo.22671949},
      url = {https://doi.org/10.5281/zenodo.22671949}
    }

---

## 76. BibTeX: Base Version 1

    @misc{banazadeh2026ternary_subtractive_v1,
      author = {Banazadeh, Farhad},
      title = {A Ternary {$(4k-1(2))/3$} Collatz-Type Map:
               Complete 3-Adic Reduction, Algebraic Cycle
               Analysis, and Exhaustive Computational
               Verification up to {$10^9$}},
      year = {2026},
      publisher = {Zenodo},
      doi = {10.5281/zenodo.22662980},
      url = {https://doi.org/10.5281/zenodo.22662980}
    }

---

## 77. BibTeX: Base Version 2

The following entry uses a descriptive version label.

    @misc{banazadeh2026ternary_subtractive_v2,
      author = {Banazadeh, Farhad},
      title = {Ternary {$(4k-1(2))/3$} Base Research,
               Version 2},
      year = {2026},
      publisher = {Zenodo},
      doi = {10.5281/zenodo.22834517},
      url = {https://doi.org/10.5281/zenodo.22834517}
    }

---

## 78. BibTeX: Base Version 3

The following entry uses a descriptive version label.

    @misc{banazadeh2026ternary_subtractive_v3,
      author = {Banazadeh, Farhad},
      title = {Ternary {$(4k-1(2))/3$} Base Research,
               Version 3},
      year = {2026},
      publisher = {Zenodo},
      doi = {10.5281/zenodo.22922802},
      url = {https://doi.org/10.5281/zenodo.22922802}
    }

---

## 79. BibTeX: Base Version 4

The following entry uses a descriptive version label.

    @misc{banazadeh2026ternary_subtractive_v4,
      author = {Banazadeh, Farhad},
      title = {Ternary {$(4k-1(2))/3$} Base Research,
               Version 4},
      year = {2026},
      publisher = {Zenodo},
      doi = {10.5281/zenodo.24158646},
      url = {https://doi.org/10.5281/zenodo.24158646}
    }

---

## 80. BibTeX: Related OEIS Entry

    @misc{oeisA399120,
      author = {{OEIS Foundation Inc.}},
      title = {The On-Line Encyclopedia of Integer
               Sequences, Sequence A399120},
      howpublished = {Online database},
      url = {https://oeis.org/A399120}
    }

The OEIS entry identifies the associated base sequence.

---

## 81. References

1. Farhad Banazadeh, *A 4^r-Scaled Family of the Ternary (4k − 1(2))/3 Collatz-Type Map: Exact Algebraic Conjugacy, Cycle Preservation, and Transfer of the 10^9 Finite Verification*, Zenodo, 2026.  
   https://doi.org/10.5281/zenodo.22671949

2. Farhad Banazadeh, *A Ternary (4k − 1(2))/3 Collatz-Type Map: Complete 3-Adic Reduction, Algebraic Cycle Analysis, and Exhaustive Computational Verification up to 10^9*, Base Version 1, Zenodo, 2026.  
   https://doi.org/10.5281/zenodo.22662980

3. Farhad Banazadeh, Base Research Version 2, Zenodo.  
   https://doi.org/10.5281/zenodo.22834517

4. Farhad Banazadeh, Base Research Version 3, Zenodo.  
   https://doi.org/10.5281/zenodo.22922802

5. Farhad Banazadeh, Base Research Version 4, Zenodo.  
   https://doi.org/10.5281/zenodo.24158646

6. The On-Line Encyclopedia of Integer Sequences, Sequence A399120.  
   https://oeis.org/A399120

7. Jeffrey C. Lagarias, *The 3x+1 Problem and Its Generalizations*, The American Mathematical Monthly, 92(1), 3–23, 1985.  
   https://doi.org/10.2307/2322189

8. Farhad Banazadeh, *Sequence Computations*, GitHub research repository.  
   https://github.com/FarhadBanazadeh/sequence-computations

---

## 82. Researcher and Scientific Profiles

**Farhad Banazadeh**

Independent Mathematical Researcher

Research interests include:

- Generalized Collatz-type dynamical systems.
- Integer iteration.
- Discrete mathematics.
- Number theory.
- p-adic valuations.
- Algebraic conjugacy.
- Exact scaling symmetries.
- Diophantine cycle equations.
- Periodic orbit classification.
- Basin analysis.
- First-descent stopping times.
- Computational verification.
- Integer sequence research.

Scientific profiles:

- [ORCID](https://orcid.org/0009-0004-7023-0298)
- [GitHub](https://github.com/FarhadBanazadeh)
- [Research Repository](https://github.com/FarhadBanazadeh/sequence-computations)
- [Generalized Family on Zenodo](https://zenodo.org/records/22671949)
- [Related OEIS Sequence A399120](https://oeis.org/A399120)

Contact:

fn.bana@hotmail.com

---

## 83. Keywords

Collatz-type map, ternary dynamics, subtractive affine map, generalized Collatz problem, 4^r-scaled family, exact algebraic conjugacy, scaling symmetry, 3-adic valuation, complete 3-adic reduction, residue selector, fixed points, four-cycle, periodic orbits, Diophantine cycle equation, basin of attraction, transient length, first descent, stopping time, logarithmic drift, computational verification, arbitrary-precision integer arithmetic, OEIS A399120, Farhad Banazadeh.

---

## 84. Final Mathematical Statement

The base map is defined by:

$$
M_0(y)=4y-\rho(y)
$$

followed by complete 3-adic reduction:

$$
T_0(y)=\frac{M_0(y)}{3^{\nu_3(M_0(y))}}
$$

The generalized affine numerator is:

$$
M_r(x)=4x-4^r\rho(x)
$$

The generalized compressed map is:

$$
T_r(x)=\frac{M_r(x)}{3^{\nu_3(M_r(x))}}
$$

On the scaled admissible domain:

$$
S_r=4^r S
$$

the fundamental affine identity is:

$$
M_r(4^r y)=4^r M_0(y)
$$

The corresponding valuation identity is:

$$
\nu_3(M_r(4^r y))=\nu_3(M_0(y))
$$

Consequently:

$$
T_r(4^r y)=4^r T_0(y)
$$

For every nonnegative iteration index:

$$
T_r^j(4^r y)=4^r T_0^j(y)
$$

These identities establish exact dynamical equivalence between the base system and every corresponding scaled system.

The two base fixed points become:

    4^r and 2*4^r

The base four-cycle becomes:

    22*4^r -> 29*4^r -> 38*4^r -> 50*4^r -> 22*4^r

Every corresponding cycle, transient length, valuation sequence, basin relation, and normalized orbit property is preserved.

Absolute orbit values and peaks are multiplied by the scale factor.

The original finite computational verification transfers exactly to every corresponding scaled finite domain.

The same theoretical framework applies to appropriate results from all four base research versions.

The scaling parameter is therefore an exact algebraic symmetry of the underlying ternary dynamical system associated with OEIS A399120.

The global three-attractor convergence problem remains open.

---

**Author:** Farhad Banazadeh

**Generalized-family DOI:** [10.5281/zenodo.22671949](https://doi.org/10.5281/zenodo.22671949)

**Related base OEIS:** [A399120](https://oeis.org/A399120)

**ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)

**Repository:** [Sequence Computations](https://github.com/FarhadBanazadeh/sequence-computations)

---
