
# A Ternary (4k + 1(2))/3 Collatz-Type Map and Its 4^r-Scaled Family

## Exact Scaling Conjugacy, Cycle Preservation, 3-Adic Compression, and Computational Transfer

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22639385.svg)](https://doi.org/10.5281/zenodo.22639385)
[![OEIS](https://img.shields.io/badge/OEIS-A399761-blue)](https://oeis.org/A399761)
[![Base Version 1](https://img.shields.io/badge/Base-V1-blue)](https://doi.org/10.5281/zenodo.22279137)
[![Base Version 2](https://img.shields.io/badge/Base-V2-blue)](https://doi.org/10.5281/zenodo.22823314)
[![Base Version 3](https://img.shields.io/badge/Base-V3-blue)](https://doi.org/10.5281/zenodo.24200922)
[![Base Version 4](https://img.shields.io/badge/Base-V4-blue)](https://doi.org/10.5281/zenodo.24421155)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39)](https://orcid.org/0009-0004-7023-0298)
[![Conjugacy](https://img.shields.io/badge/Scaling-Exact-brightgreen)](#12-exact-one-step-conjugacy)
[![Arithmetic](https://img.shields.io/badge/Arithmetic-Exact_Integer-blue)](#49-python-reference-implementation)
[![Convergence](https://img.shields.io/badge/Global_Convergence-Open-orange)](#41-global-convergence-conjecture)
[![GitHub](https://img.shields.io/badge/GitHub-Sequence_Computations-black)](https://github.com/FarhadBanazadeh/sequence-computations)

---

## 1. Publication Metadata

- **Author:** Farhad Banazadeh
- **Research status:** Independent mathematical researcher
- **Article title:** A Ternary (4k + 1(2))/3 Collatz-Type Map and Its 4^r-Scaled Family
- **Publication date:** September 6, 2026
- **DOI:** [10.5281/zenodo.22639385](https://doi.org/10.5281/zenodo.22639385)
- **Zenodo record:** [22639385](https://zenodo.org/records/22639385)
- **Related base OEIS entry:** [A399761](https://oeis.org/A399761)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **Email:** fn.bana@hotmail.com
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Repository:** [Sequence Computations](https://github.com/FarhadBanazadeh/sequence-computations)
- **Research area:** Number theory, discrete dynamical systems, Collatz-type maps, p-adic valuations, computational mathematics
- **Primary contribution:** Exact algebraic conjugacy of an infinite family of scaled ternary dynamical systems
- **Relationship to base research:** Generalized theoretical extension of the four-version base research series
- **Global convergence status:** Open conjecture

---

## 2. Research Overview

This research develops an infinite family of scaled dynamical systems associated with the positive ternary (4k + 1(2))/3 Collatz-type map.

The base system operates on positive integers not divisible by 3. Each iteration consists of an affine pre-reduction followed by complete removal of all factors of 3.

The generalized system replaces the additive branch constants by corresponding multiples of powers of 4.

The principal result is an exact algebraic identity:

$$
T_r(4^r y)=4^r T_0(y)
$$

This identity establishes that the generalized systems are not merely numerically similar to the base system.

They are exactly conjugate to it on their corresponding scaled domains.

Consequently, the entire dynamical structure of the base map is transported to every scaled level.

The transferred properties include:

- Complete orbit sequences.
- Periodic trajectories.
- Minimal cycle periods.
- First-descent stopping times.
- Cycle-entry times.
- Basin membership.
- Residue-class sequences.
- 3-adic valuation sequences.
- Normalized orbit ratios.
- Peak locations.
- Finite computational verification results.

Absolute state values and orbit peaks are multiplied by the scale factor.

The scaling theorem does not establish unconditional global convergence.

---

## 3. Relationship to the Four Base Research Versions

The present article belongs to a broader research program devoted to the ternary positive Collatz-type domain associated with OEIS A399761.

The base system has been studied through four separately identified research versions.

| Research component | Zenodo record | DOI |
|---|---:|---|
| Base Version 1 | 22279137 | [10.5281/zenodo.22279137](https://doi.org/10.5281/zenodo.22279137) |
| Base Version 2 | 22823314 | [10.5281/zenodo.22823314](https://doi.org/10.5281/zenodo.22823314) |
| Base Version 3 | 24200922 | [10.5281/zenodo.24200922](https://doi.org/10.5281/zenodo.24200922) |
| Base Version 4 | 24421155 | [10.5281/zenodo.24421155](https://doi.org/10.5281/zenodo.24421155) |
| Generalized scaled family | 22639385 | [10.5281/zenodo.22639385](https://doi.org/10.5281/zenodo.22639385) |

The scaled-family article is a distinct theoretical extension rather than a replacement for any of the four base versions.

Its purpose is to establish a general transfer mechanism applicable to the underlying base dynamics.

Any result established in the base research series can be transported to a scaled system whenever the result is invariant under the conjugacy or transformed according to its exact scaling law.

The computational statistics reproduced in this README are specifically those documented in the scaled-family article from the original Version 1 computation.

Later numerical and theoretical results should be consulted directly in their corresponding base publications.

---

## 4. OEIS Identification

The associated base sequence is registered in the On-Line Encyclopedia of Integer Sequences.

- **OEIS identifier:** A399761
- **Sequence page:** https://oeis.org/A399761
- **Related domain:** Positive ternary (4k + 1(2))/3 Collatz-type dynamics
- **Research relationship:** Base system underlying the generalized scaled family

The generalized family inherits its mathematical relationship to OEIS A399761 through exact normalization.

The present README does not claim that every scaled level has a separately registered OEIS sequence.

The OEIS identifier refers to the associated base sequence.

---

## 5. The Base Admissible Domain

Let the positive integers be denoted by N.

The base admissible domain consists of all positive integers not divisible by 3.

$$
D=\{n\in\mathbb{N}:3\nmid n\}
$$

Equivalently, every admissible integer belongs to one of the two nonzero residue classes modulo 3.

$$
n\equiv1\pmod3
$$

or

$$
n\equiv2\pmod3
$$

The first admissible integers are:

    1, 2, 4, 5, 7, 8, 10, 11, 13, 14,
    16, 17, 19, 20, 22, 23, 25, 26, ...

Integers divisible by 3 are excluded as compressed states.

They may occur as intermediate values before complete 3-adic reduction.

---

## 6. Base Pre-Reduction Rule

Every admissible integer has exactly one representation of the form:

$$
n=3p+1
$$

or

$$
n=3p+2
$$

where p is a nonnegative integer.

The base pre-reduction map G is defined by:

$$
G(3p+1)=4p+2
$$

$$
G(3p+2)=4p+3
$$

In terms of the state variable n, these formulas become:

$$
G(n)=\frac{4n+2}{3}
$$

for the residue class 1, and

$$
G(n)=\frac{4n+1}{3}
$$

for the residue class 2.

| Residue of n modulo 3 | Pre-reduction |
|---|---|
| 1 | (4n + 2)/3 |
| 2 | (4n + 1)/3 |

Both branches produce positive integers.

---

## 7. Unified Floor Representation

The two pre-reduction branches can be combined into a single floor formula:

$$
G(n)=\left\lfloor\frac{4n+2}{3}\right\rfloor
$$

For n = 3p + 1:

$$
G(3p+1)=4p+2
$$

For n = 3p + 2:

$$
G(3p+2)=4p+3
$$

The floor representation is therefore exactly equivalent to the two-branch definition on D.

It is not necessary to use floating-point arithmetic to evaluate this expression.

Integer division is sufficient.

---

## 8. The 3-Adic Valuation

For every positive integer m, define the 3-adic valuation by:

$$
v_3(m)=\max\{a\geq0:3^a\mid m\}
$$

The valuation counts the number of factors of 3 in the prime factorization of m.

Examples:

| m | v₃(m) | Fully reduced value |
|---:|---:|---:|
| 1 | 0 | 1 |
| 2 | 0 | 2 |
| 3 | 1 | 1 |
| 9 | 2 | 1 |
| 18 | 2 | 2 |
| 27 | 3 | 1 |
| 63 | 2 | 7 |
| 81 | 4 | 1 |
| 189 | 3 | 7 |
| 243 | 5 | 1 |

Define the complete reduction operator:

$$
R_3(m)=\frac{m}{3^{v_3(m)}}
$$

By construction, the output is a positive integer not divisible by 3.

---

## 9. The Base Compressed Map

The base compressed map is:

$$
T_0(n)=\frac{G(n)}{3^{v_3(G(n))}}
$$

Equivalently:

$$
T_0(n)=R_3(G(n))
$$

Define the unreduced affine numerator:

$$
M_0(n)=4n+3-(n\bmod3)
$$

Its two branches are:

$$
M_0(n)=4n+2
$$

when n has residue 1, and

$$
M_0(n)=4n+1
$$

when n has residue 2.

Since:

$$
M_0(n)=3G(n)
$$

we obtain:

$$
v_3(M_0(n))=1+v_3(G(n))
$$

Consequently:

$$
T_0(n)=\frac{M_0(n)}{3^{v_3(M_0(n))}}
$$

The two formulations define exactly the same compressed map.

This distinction is important when interpreting reported valuation statistics.

---

## 10. Definition of the Scaled Family

Let r be a nonnegative integer.

Define the scale factor:

$$
q=4^r
$$

The scaled admissible domain is:

$$
S_r=\{4^r y:y\in D\}
$$

Equivalently:

$$
S_r=qD
$$

The first few scaled levels are:

| r | Scale factor q | First admissible states |
|---:|---:|---|
| 0 | 1 | 1, 2, 4, 5, 7, 8 |
| 1 | 4 | 4, 8, 16, 20, 28, 32 |
| 2 | 16 | 16, 32, 64, 80, 112, 128 |
| 3 | 64 | 64, 128, 256, 320, 448, 512 |
| 4 | 256 | 256, 512, 1024, 1280, 1792, 2048 |

Every scaled state has a unique normalized representation:

$$
x=qy
$$

where y belongs to D.

The generalized affine numerator is:

$$
M_r(x)=4x+q(3-(x\bmod3))
$$

Its branch formulas are:

$$
M_r(x)=4x+2q
$$

for residue class 1, and

$$
M_r(x)=4x+q
$$

for residue class 2.

The generalized compressed map is:

$$
T_r(x)=\frac{M_r(x)}{3^{v_3(M_r(x))}}
$$

---

## 11. Preservation of Residue Classes

Since:

$$
4\equiv1\pmod3
$$

it follows that:

$$
4^r\equiv1\pmod3
$$

for every nonnegative integer r.

Therefore:

$$
4^r y\equiv y\pmod3
$$

The normalized state and its scaled counterpart always belong to the same residue class modulo 3.

This guarantees that corresponding trajectories select the same affine branch.

Furthermore:

$$
\gcd(4^r,3)=1
$$

Multiplication by the scale factor cannot introduce any additional factor of 3.

These two elementary facts are the foundation of the exact scaling theorem.

---

## 12. Exact One-Step Conjugacy

**Theorem.**

For every nonnegative integer r and every admissible base state y,

$$
T_r(4^r y)=4^r T_0(y)
$$

**Proof.**

Let q = 4^r.

Residue preservation gives:

$$
qy\bmod3=y\bmod3
$$

Substitution into the generalized affine numerator gives:

$$
M_r(qy)=4qy+q(3-(y\bmod3))
$$

Factoring q:

$$
M_r(qy)=qM_0(y)
$$

Because q is coprime to 3:

$$
v_3(qM_0(y))=v_3(M_0(y))
$$

Hence:

$$
T_r(qy)=\frac{qM_0(y)}{3^{v_3(M_0(y))}}
$$

Therefore:

$$
T_r(qy)=qT_0(y)
$$

This proves the exact one-step conjugacy.

---

## 13. Well-Definedness of the Generalized Map

For every scaled state x:

$$
M_r(x)\equiv0\pmod3
$$

Indeed:

$$
M_r(x)\equiv x+3-(x\bmod3)\pmod3
$$

The right-hand side is divisible by 3.

The numerator is also positive.

Complete removal of factors of 3 therefore produces a positive integer not divisible by 3.

Using the conjugacy identity:

$$
T_r(qy)=qT_0(y)
$$

and the fact that the base output belongs to D, we obtain:

$$
T_r(S_r)\subseteq S_r
$$

Thus every scaled domain is invariant under its corresponding generalized map.

---

## 14. The Scaling Transformation

Define the scaling transformation:

$$
H_r(y)=4^r y
$$

Its inverse on the scaled domain is:

$$
H_r^{-1}(x)=\frac{x}{4^r}
$$

The one-step theorem can be expressed as:

$$
T_r\circ H_r=H_r\circ T_0
$$

Equivalently:

$$
T_r=H_r\circ T_0\circ H_r^{-1}
$$

This is an exact conjugacy between discrete dynamical systems.

The transformation is bijective between D and S_r.

The use of H_r for the transformation distinguishes it from S_r, which denotes the scaled domain.

---

## 15. Commutative Dynamical Diagram

The conjugacy can be represented by the following diagram:

    D ---------------- T_0 ----------------> D
    |                                        |
    | H_r                                    | H_r
    |                                        |
    v                                        v
    S_r --------------- T_r ---------------> S_r

Both routes from the upper-left state to the lower-right state produce exactly the same integer.

Applying the base map and then scaling is equivalent to scaling first and applying the generalized map.

---

## 16. Exact Conjugacy of All Iterates

**Theorem.**

For every nonnegative iteration index j:

$$
T_r^j(4^r y)=4^r T_0^j(y)
$$

**Proof by induction.**

For j = 0, both sides equal the initial scaled state.

Assume the identity holds for some j.

Then:

$$
T_r^{j+1}(qy)=T_r(qT_0^j(y))
$$

Applying the one-step conjugacy:

$$
T_r^{j+1}(qy)=qT_0^{j+1}(y)
$$

The identity therefore holds for all nonnegative iteration indices.

The theorem establishes exact correspondence of complete trajectories, not merely their first transitions.

---

## 17. Preservation of Complete Orbit Sequences

Let a base orbit be:

    y_0, y_1, y_2, y_3, ...

Its scaled orbit is:

    q*y_0, q*y_1, q*y_2, q*y_3, ...

At every iteration:

$$
x_j=qy_j
$$

Therefore:

$$
\frac{x_j}{q}=y_j
$$

No approximation is involved.

There is no accumulation of numerical error.

The scaled orbit is an exact integer multiple of the corresponding base orbit at every step.

---

## 18. Conjugacy Between Different Scaled Levels

The same argument also establishes a direct relationship between any two scaled levels.

Let r and s be nonnegative integers.

For a state x belonging to S_r, define:

$$
H_{r,s}(x)=4^s\frac{x}{4^r}
$$

This maps S_r bijectively onto S_s.

The corresponding conjugacy is:

$$
T_s\circ H_{r,s}=H_{r,s}\circ T_r
$$

Thus every member of the family is dynamically equivalent to every other member on the corresponding scaled domain.

The base level is simply the special case r = 0.

---

## 19. Preservation of 3-Adic Valuations

Define the full numerator valuation:

$$
a_r(x)=v_3(M_r(x))
$$

For corresponding states:

$$
a_r(qy)=a_0(y)
$$

Define the extra valuation after the initial mandatory division by 3:

$$
b_r(x)=a_r(x)-1
$$

Then:

$$
b_r(qy)=b_0(y)
$$

Consequently, both valuation conventions are preserved by scaling.

For a matched trajectory of length L:

$$
\sum_{j=0}^{L-1}a_r(x_j)=\sum_{j=0}^{L-1}a_0(y_j)
$$

The same identity holds for the extra valuations b_r and b_0.

This allows valuation statistics to be transported exactly when the same counting convention is used.

---

## 20. Preservation of Branch Sequences

Define the branch constant:

$$
c(y)=3-(y\bmod3)
$$

Its possible values are 1 and 2.

The base numerator becomes:

$$
M_0(y)=4y+c(y)
$$

The scaled numerator is:

$$
M_r(x)=4x+qc(x)
$$

Because corresponding states have identical residues modulo 3:

$$
c(qy)=c(y)
$$

Thus the entire branch sequence of a trajectory is invariant under scaling.

Every corresponding transition uses the same normalized additive constant and the same 3-adic valuation.

---

## 21. Exact Affine Orbit Representation

The following identity is a supplementary algebraic consequence of the map definition.

Let:

$$
y_{j+1}=\frac{4y_j+c_j}{3^{a_j}}
$$

where c_j belongs to the set {1, 2}, and a_j is the full numerator valuation.

Define:

$$
A_0=0
$$

and:

$$
A_j=\sum_{i=0}^{j-1}a_i
$$

Define the accumulated affine correction recursively by:

$$
B_0=0
$$

$$
B_{j+1}=4B_j+c_j3^{A_j}
$$

Then:

$$
y_j=\frac{4^j y_0+B_j}{3^{A_j}}
$$

The explicit correction term is:

$$
B_j=\sum_{i=0}^{j-1}c_i4^{j-1-i}3^{A_i}
$$

For the scaled orbit:

$$
x_j=\frac{4^j x_0+qB_j}{3^{A_j}}
$$

Since x_0 = q*y_0, this again yields:

$$
x_j=qy_j
$$

The accumulated affine correction scales by q, while the valuation exponent remains unchanged.

---

## 22. Exact Logarithmic Orbit Identity

For a finite base trajectory of length L:

$$
y_{j+1}=\frac{4y_j+c_j}{3^{a_j}}
$$

The normalized one-step ratio is:

$$
\frac{y_{j+1}}{y_j}=\frac{4}{3^{a_j}}\left(1+\frac{c_j}{4y_j}\right)
$$

Taking natural logarithms and summing gives:

$$
\log\left(\frac{y_L}{y_0}\right)=L\log4-A_L\log3+\sum_{j=0}^{L-1}\log\left(1+\frac{c_j}{4y_j}\right)
$$

The final summation represents the exact contribution of the positive additive corrections.

The scaled orbit satisfies the identical normalized logarithmic relation.

In particular:

$$
\frac{x_L}{x_0}=\frac{y_L}{y_0}
$$

This identity is deterministic and exact.

It should be distinguished from probabilistic approximations of the average logarithmic drift.

---

## 23. Exact Preservation of Cycles

**Theorem.**

Every cycle of the base map corresponds to a scaled cycle of the generalized map with the same minimal period.

Suppose a base state satisfies:

$$
T_0^L(y)=y
$$

Then:

$$
T_r^L(qy)=qT_0^L(y)=qy
$$

Conversely, suppose a scaled state satisfies:

$$
T_r^L(qy)=qy
$$

By conjugacy:

$$
qT_0^L(y)=qy
$$

Dividing by q:

$$
T_0^L(y)=y
$$

Thus periodicity is preserved in both directions.

Because the correspondence holds for every positive iteration index, minimal periods are also preserved.

Scaling cannot create a new cycle structure on the scaled domain.

Any additional scaled cycle would necessarily correspond to an additional base cycle.

---

## 24. The Observed Base Two-Cycle

The first observed attracting cycle is:

$$
C_1=(1,2)
$$

The transitions are:

    1 -> 2 -> 1

Direct calculation gives:

$$
M_0(1)=6
$$

$$
T_0(1)=\frac{6}{3}=2
$$

Similarly:

$$
M_0(2)=9
$$

$$
T_0(2)=\frac{9}{9}=1
$$

The minimal period is 2.

The notation C_1 identifies the cycle containing the state 1.

It does not indicate a cycle of length 1.

---

## 25. The Observed Base Seven-Cycle

The second observed attracting cycle is:

$$
C_7=(7,10,14,19,26,35,47)
$$

Its complete trajectory is:

    7 -> 10 -> 14 -> 19 -> 26 -> 35 -> 47 -> 7

The minimal period is 7.

The following table gives the exact transitions using the full affine numerator.

| State | Branch constant | M₀(n) | Full valuation | Next state |
|---:|---:|---:|---:|---:|
| 7 | 2 | 30 | 1 | 10 |
| 10 | 2 | 42 | 1 | 14 |
| 14 | 1 | 57 | 1 | 19 |
| 19 | 2 | 78 | 1 | 26 |
| 26 | 1 | 105 | 1 | 35 |
| 35 | 1 | 141 | 1 | 47 |
| 47 | 1 | 189 | 3 | 7 |

For the final transition:

$$
G(47)=63
$$

$$
M_0(47)=189
$$

Therefore:

$$
T_0(47)=\frac{63}{9}=\frac{189}{27}=7
$$

This distinction separates the pre-reduced value G from the full numerator M_0.

---

## 26. The Generalized Two-Cycle

At every scaled level, the first observed cycle becomes:

$$
C_1^{(r)}=(4^r,2\cdot4^r)
$$

Equivalently:

    q -> 2q -> q

The exact numerator values are:

$$
M_r(q)=6q
$$

$$
M_r(2q)=9q
$$

Since q is coprime to 3:

$$
T_r(q)=2q
$$

$$
T_r(2q)=q
$$

The period remains exactly 2.

---

## 27. The Generalized Seven-Cycle

At every scaled level, the second observed cycle becomes:

$$
C_7^{(r)}=4^r(7,10,14,19,26,35,47)
$$

Equivalently:

    7q -> 10q -> 14q -> 19q -> 26q -> 35q -> 47q -> 7q

The final numerator is:

$$
M_r(47q)=189q
$$

Its full 3-adic valuation is 3.

Therefore:

$$
T_r(47q)=\frac{189q}{27}=7q
$$

The cycle closes exactly.

Its minimal period remains 7.

---

## 28. Explicit Scaled Cycles

### Level r = 0

Scale factor: 1

    1 -> 2 -> 1

    7 -> 10 -> 14 -> 19 -> 26 -> 35 -> 47 -> 7

### Level r = 1

Scale factor: 4

    4 -> 8 -> 4

    28 -> 40 -> 56 -> 76 -> 104 -> 140 -> 188 -> 28

### Level r = 2

Scale factor: 16

    16 -> 32 -> 16

    112 -> 160 -> 224 -> 304 -> 416 -> 560 -> 752 -> 112

### Level r = 3

Scale factor: 64

    64 -> 128 -> 64

    448 -> 640 -> 896 -> 1216 -> 1664 -> 2240 -> 3008 -> 448

### Level r = 4

Scale factor: 256

    256 -> 512 -> 256

    1792 -> 2560 -> 3584 -> 4864 -> 6656 -> 8960 -> 12032 -> 1792

All these cycles follow directly from the exact conjugacy theorem.

They are not results of independent large-scale searches.

---

## 29. Cycle Valuation Profiles

The full numerator valuation sequence of the two-cycle is:

    1, 2

Its total full valuation is 3.

Its extra valuation sequence is:

    0, 1

The full numerator valuation sequence of the seven-cycle is:

    1, 1, 1, 1, 1, 1, 3

Its total full valuation is 9.

Its extra valuation sequence is:

    0, 0, 0, 0, 0, 0, 2

| Cycle | Period | Full valuation sum | Extra valuation sum |
|---|---:|---:|---:|
| C₁ | 2 | 3 | 1 |
| C₇ | 7 | 9 | 2 |

These profiles remain unchanged at every scaled level.

---

## 30. Exact Periodic Orbit Identity

The affine representation gives a necessary arithmetic identity for every periodic trajectory.

Suppose:

$$
T_0^L(y)=y
$$

Then:

$$
3^{A_L}y=4^L y+B_L
$$

Equivalently:

$$
(3^{A_L}-4^L)y=B_L
$$

Since every additive correction is positive:

$$
B_L>0
$$

Consequently:

$$
3^{A_L}>4^L
$$

This gives the necessary condition:

$$
\frac{A_L}{L}>\frac{\log4}{\log3}
$$

For the scaled cycle:

$$
(3^{A_L}-4^L)x=qB_L
$$

The arithmetic condition on the period and total valuation is unchanged.

This is a supplementary consequence of the exact affine representation.

It does not exclude all hypothetical additional cycles.

---

## 31. First-Descent Stopping Time

For an admissible base state y, define the first-descent stopping time:

$$
\sigma_0(y)=\min\{j\geq1:T_0^j(y)\lt y\}
$$

If no such iteration exists, the stopping time may be assigned the value infinity.

For the scaled map:

$$
\sigma_r(qy)=\sigma_0(y)
$$

Indeed:

$$
T_r^j(qy)\lt qy
$$

holds exactly when:

$$
T_0^j(y)\lt y
$$

because q is positive.

This identity also preserves the absence of a first descent.

For example, the minimum state of a periodic cycle never falls below its own value along that cycle.

---

## 32. Cycle-Entry Time

First-descent stopping time must be distinguished from cycle-entry time.

Let:

$$
C=C_1\cup C_7
$$

Define the first entry into the union of the two observed cycles:

$$
\tau_0(y)=\min\{j\geq0:T_0^j(y)\in C\}
$$

The corresponding scaled cycle set is:

$$
C^{(r)}=qC
$$

Define the scaled cycle-entry time analogously.

Then:

$$
\tau_r(qy)=\tau_0(y)
$$

The equality follows because:

$$
T_r^j(qy)\in qC
$$

if and only if:

$$
T_0^j(y)\in C
$$

A state already belonging to the target cycle set has cycle-entry time zero under this definition.

Historical computational records must retain the exact stopping convention used in their original implementation.

---

## 33. Preservation of Basin Membership

For a base cycle C, define its basin of attraction as:

$$
\mathcal{B}_0(C)=\{y\in D:T_0^j(y)\in C\text{ for some }j\geq0\}
$$

The corresponding scaled basin satisfies:

$$
\mathcal{B}_r(qC)=q\mathcal{B}_0(C)
$$

Thus a base state belongs to the basin of C precisely when its scaled counterpart belongs to the basin of qC.

The conjugacy preserves:

- Cycle destination.
- Entry iteration.
- Entry phase.
- Subsequent periodic trajectory.
- Basin membership.

The scaled system cannot send a normalized state into a different cycle basin from that of the corresponding base state.

---

## 34. Exact Scaling of Orbit Peaks

For a finite trajectory segment of length L, define:

$$
P_0(y;L)=\max_{0\leq j\leq L}T_0^j(y)
$$

The corresponding scaled peak is:

$$
P_r(qy;L)=qP_0(y;L)
$$

The same result applies to peaks measured over matched first-descent segments or matched cycle-entry segments.

Because multiplication by a positive constant preserves order, every index at which the maximum is attained remains unchanged.

In particular:

$$
\frac{P_r(qy;L)}{qy}=\frac{P_0(y;L)}{y}
$$

Absolute peaks scale by q.

Relative peaks are invariant.

---

## 35. Preservation of Normalized Orbit Ratios

For every corresponding transition:

$$
\frac{T_r(qy)}{qy}=\frac{T_0(y)}{y}
$$

More generally:

$$
\frac{T_r^j(qy)}{qy}=\frac{T_0^j(y)}{y}
$$

Therefore, scaling preserves:

- Relative growth.
- Relative contraction.
- Normalized peak ratios.
- Logarithmic growth increments.
- Normalized finite orbit profiles.
- Relative first-descent behavior.

The generalized systems differ in absolute magnitude but not in normalized dynamics.

---

## 36. The 3-Adic Probabilistic Model

The base pre-reduction satisfies the large-state approximation:

$$
G(n)\approx\frac{4n}{3}
$$

Let:

$$
v=v_3(G(n))
$$

Under the uniform-residue or Haar-measure model, the extra valuation has the geometric distribution:

$$
\Pr(v=k)=\frac{2}{3^{k+1}}
$$

for nonnegative integers k.

The first probabilities are:

| Extra valuation k | Probability |
|---:|---:|
| 0 | 2/3 |
| 1 | 2/9 |
| 2 | 2/27 |
| 3 | 2/81 |
| 4 | 2/243 |
| 5 | 2/729 |

The probabilities sum to 1.

The expected extra valuation is:

$$
E[v]=\frac12
$$

Its variance is:

$$
\mathrm{Var}(v)=\frac34
$$

For the full numerator valuation:

$$
a=v+1
$$

we obtain:

$$
E[a]=\frac32
$$

These marginal probabilities describe the stated residue model.

They do not by themselves establish independence along deterministic positive-integer trajectories.

---

## 37. Average Logarithmic Drift

Ignoring the asymptotically small additive correction, the approximate one-step multiplier is:

$$
\frac{4}{3^{v+1}}
$$

The model average logarithmic drift is:

$$
\delta=\log4-\frac32\log3
$$

Equivalently:

$$
\delta=\log\left(\frac{4}{3\sqrt3}\right)
$$

Numerically:

    delta = -0.2616240719 approximately

The associated geometric mean multiplier is:

$$
\rho=\frac{4}{3\sqrt3}
$$

Numerically:

    rho = 0.7698003589 approximately

This corresponds to a geometric mean contraction of approximately 23.02% in the simplified model.

The negative drift supports a heuristic tendency toward smaller states.

It is not a deterministic proof of convergence.

---

## 38. Arithmetic and Geometric Mean Multipliers

A useful supplementary observation is that the arithmetic mean of the simplified multiplier differs from its geometric mean.

Under the stated valuation distribution:

$$
E[3^{-v}]=\frac34
$$

Consequently:

$$
E\left[\frac{4}{3^{v+1}}\right]=1
$$

However, the geometric mean multiplier is:

$$
\exp(E[\log(4/3^{v+1})])=\frac{4}{3\sqrt3}
$$

The arithmetic mean equals 1, whereas the geometric mean is less than 1.

This distinction illustrates why logarithmic averages are particularly useful in multiplicative dynamical models.

Neither calculation establishes unconditional convergence of the deterministic system.

---

## 39. Invariance of the Logarithmic Model

The scale parameter does not alter the normalized multiplier.

For every corresponding state:

$$
\log\left(\frac{T_r(qy)}{qy}\right)=\log\left(\frac{T_0(y)}{y}\right)
$$

The same identity holds for every finite logarithmic orbit increment.

Consequently, the normalized logarithmic model is inherited unchanged by every scaled level.

The scale parameter changes the absolute magnitude of the orbit but does not introduce a new logarithmic drift mechanism.

---

## 40. Distinction Between Exact Results and Heuristics

The following statements are exact algebraic results:

- Preservation of residue classes.
- Preservation of 3-adic valuations.
- One-step conjugacy.
- Conjugacy of all iterates.
- Preservation of periodicity.
- Preservation of minimal cycle periods.
- Preservation of stopping times.
- Preservation of basin membership.
- Scaling of orbit peaks.
- Transfer of finite computational results.

The following statements require additional qualifications:

- The negative average logarithmic drift is a model-based argument.
- The observed basin percentages are finite-range measurements.
- The existence of exactly two observed cycles does not prove that no other cycles exist globally.
- Universal convergence remains an open problem.

This distinction is essential for interpreting the scientific contribution correctly.

---

## 41. Global Convergence Conjecture

The base convergence conjecture states that every admissible positive integer eventually enters one of the two observed cycles:

$$
C_1=(1,2)
$$

or

$$
C_7=(7,10,14,19,26,35,47)
$$

The generalized convergence conjecture states that for every nonnegative integer r, every state in S_r eventually enters one of:

$$
C_1^{(r)}=(4^r,2\cdot4^r)
$$

or

$$
C_7^{(r)}=4^r(7,10,14,19,26,35,47)
$$

The generalized conjecture is equivalent to the base conjecture.

Neither is established solely by the scaling theorem.

---

## 42. Conditional Global Convergence Transfer

**Theorem.**

If every admissible base orbit eventually enters C_1 or C_7, then every orbit in every scaled domain eventually enters its corresponding scaled cycle.

**Proof.**

Let x = q*y.

Assume that for some finite iteration index j:

$$
T_0^j(y)\in C_i
$$

The iterate conjugacy gives:

$$
T_r^j(x)=qT_0^j(y)
$$

Therefore:

$$
T_r^j(x)\in qC_i
$$

The scaled orbit enters its corresponding cycle after the same number of iterations.

Conversely, universal convergence at any fixed scaled level implies universal convergence of the base system by applying the inverse scaling transformation.

Thus all scaled convergence problems are equivalent to the base convergence problem.

---

## 43. Original Base Computational Verification

The scaled-family article reproduces the original Version 1 computational evidence through the inclusive upper bound:

$$
N=10^9
$$

Every admissible starting value in this range was tested in the reported base computation.

The original reported statistics are:

| Quantity | Reported value |
|---|---:|
| Inclusive upper bound | 1,000,000,000 |
| Admissible starting values | 666,666,667 |
| C₁ basin | 21,785,111 |
| C₁ percentage | 3.267766648366117% |
| C₇ basin | 644,881,556 |
| C₇ percentage | 96.732233351633880% |
| Unknown outcomes | 0 |
| Total steps | 42,759,887,447 |
| Mean steps | 64.139831138430083 |
| Maximum steps | 385 |
| Start attaining maximum | 696,171,200 |
| Global peak | 134,701,251,885,711,310 |
| Start attaining global peak | 920,435,228 |
| Global-peak step | 115 |
| Total removed 3-factors | 21,683,837,513 |
| Maximum removed in one step | 19 |
| Runtime | 527.834688 seconds |

These statistics are inherited from the original base computation.

They are not results of a new exhaustive computation performed independently for every scaled level.

The step, peak, and valuation records retain the counting conventions of the original computational study.

---

## 44. Basin Distribution and Numerical Consistency

The reported basin counts satisfy:

    21,785,111 + 644,881,556 = 666,666,667

The total agrees with the number of admissible starting values.

The mean step count is obtained from:

$$
\frac{42759887447}{666666667}
$$

Numerically:

    64.139831138430083 approximately

The observed basin distribution is:

    C1 | #                               3.2678%
    C7 | #############################  96.7322%

The seven-cycle basin dominates the original finite computational range.

This observation does not establish the existence or exact value of a limiting natural density for either basin.

---

## 45. Counting Admissible Starting Values

For a positive integer cutoff N, the number of admissible base starts is:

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

Thus corresponding scaled intervals contain exactly the same number of admissible starting values.

---

## 46. Natural Density of the Scaled Domain

The base admissible domain has natural density:

$$
d(D)=\frac23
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

However, their normalized dynamical structures remain identical.

---

## 47. Exact Transfer of the Original Finite Verification

The original verified base interval is:

$$
D\cap[1,10^9]
$$

At level r, its corresponding scaled interval is:

$$
S_r\cap[1,4^r10^9]
$$

Every admissible start in the corresponding scaled interval inherits the reported base cycle-entry outcome.

| r | Scale factor | Corresponding upper bound | Admissible starts |
|---:|---:|---:|---:|
| 0 | 1 | 1,000,000,000 | 666,666,667 |
| 1 | 4 | 4,000,000,000 | 666,666,667 |
| 2 | 16 | 16,000,000,000 | 666,666,667 |
| 3 | 64 | 64,000,000,000 | 666,666,667 |
| 4 | 256 | 256,000,000,000 | 666,666,667 |
| 5 | 1024 | 1,024,000,000,000 | 666,666,667 |
| 6 | 4096 | 4,096,000,000,000 | 666,666,667 |

For every listed level, the corresponding inherited basin counts are:

| Quantity | Inherited value |
|---|---:|
| Scaled two-cycle basin | 21,785,111 |
| Scaled seven-cycle basin | 644,881,556 |
| Unknown outcomes | 0 |
| Maximum reported steps | 385 |
| Mean reported steps | 64.139831138430083 |
| Total reported steps | 42,759,887,447 |

These are exact transfers of the reported base results, conditional on the correctness of the original computational record.

They do not represent independent scans of all positive integers below the larger numerical cutoffs.

---

## 48. Transfer of Computational Records

The reported maximum step count is invariant under scaling.

Its corresponding starting value becomes:

$$
n_{\max}^{(r)}=4^r\cdot696171200
$$

The reported global peak becomes:

$$
P_{\max}^{(r)}=4^r\cdot134701251885711310
$$

The start attaining the global peak becomes:

$$
n_{\mathrm{peak}}^{(r)}=4^r\cdot920435228
$$

The peak iteration remains 115.

The first few scaled record values are:

| r | Maximum-step start | Global-peak start |
|---:|---:|---:|
| 0 | 696,171,200 | 920,435,228 |
| 1 | 2,784,684,800 | 3,681,740,912 |
| 2 | 11,138,739,200 | 14,726,963,648 |
| 3 | 44,554,956,800 | 58,907,854,592 |
| 4 | 178,219,827,200 | 235,631,418,368 |

The maximum step count remains 385 on each corresponding finite domain.

The absolute global peak increases proportionally to the scale factor.

---

## 49. Python Reference Implementation

The following supplementary reference implementation uses exact arbitrary-precision integer arithmetic.

It implements both the base map and the generalized scaled map.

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
            raise ValueError("Expected a nonnegative integer r")

        return 4 ** r


    def base_pre_reduction(n):
        if not admissible(n):
            raise ValueError("State is outside the base domain")

        return (4 * n + 2) // 3


    def base_numerator(n):
        if not admissible(n):
            raise ValueError("State is outside the base domain")

        return 4 * n + 3 - n % 3


    def T0(n):
        return strip3(base_pre_reduction(n))


    def scaled_numerator(x, r):
        q = scale_factor(r)

        if x <= 0 or x % q != 0:
            raise ValueError("State is outside the scaled domain")

        if not admissible(x // q):
            raise ValueError("Normalized state is inadmissible")

        return 4 * x + q * (3 - x % 3)


    def Tr(x, r):
        return strip3(scaled_numerator(x, r))


    def normalize(x, r):
        q = scale_factor(r)

        if x <= 0 or x % q != 0:
            raise ValueError("Invalid scaled state")

        y = x // q

        if not admissible(y):
            raise ValueError("Invalid normalized state")

        return y

The implementation avoids floating-point arithmetic.

It distinguishes the base pre-reduction from the full affine numerator.

---

## 50. Exact Conjugacy Verification

The following test verifies the numerator identity, valuation invariance, and compressed-map conjugacy on a finite sample.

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

                assert normalize(Tr(x, r), r) == T0(y)

                checked += 1

        print("Conjugacy checks:", checked)
        print("All checks passed.")


    verify_conjugacy()

Expected output:

    Conjugacy checks: 46669
    All checks passed.

This finite test illustrates the exact theorem.

The algebraic proof establishes the identity for every admissible state and every nonnegative integer r.

---

## 51. Complete Orbit Verification

The following implementation compares complete finite orbit segments.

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


    for y in [1, 2, 4, 5, 7, 8, 10, 11, 100, 1000]:
        for r in range(7):
            assert verify_orbit(y, r)

This test checks entire trajectories rather than only isolated transitions.

---

## 52. Exact Cycle Verification

Define the two observed base cycles:

    C1 = (1, 2)

    C7 = (7, 10, 14, 19, 26, 35, 47)


    def verify_cycle(cycle, step):
        assert len(set(cycle)) == len(cycle)

        for i, x in enumerate(cycle):
            expected = cycle[(i + 1) % len(cycle)]

            assert step(x) == expected

        return True


    assert verify_cycle(C1, T0)
    assert verify_cycle(C7, T0)


    for r in range(10):
        q = scale_factor(r)

        scaled_c1 = tuple(q * n for n in C1)
        scaled_c7 = tuple(q * n for n in C7)

        step = lambda x: Tr(x, r)

        assert verify_cycle(scaled_c1, step)
        assert verify_cycle(scaled_c7, step)

Because every listed state in each cycle is distinct, the verified cycle lengths are their minimal periods.

---

## 53. Reference Basin Classification

The following function classifies a trajectory according to its first entry into either observed cycle.

    def classify_base(n, max_steps=100000):
        if not admissible(n):
            raise ValueError("Invalid base state")

        c1 = {1, 2}
        c7 = {7, 10, 14, 19, 26, 35, 47}

        seen = set()
        peak = n

        for j in range(max_steps + 1):

            if n in c1:
                return "C1", j, peak

            if n in c7:
                return "C7", j, peak

            if n in seen:
                return "OTHER_CYCLE", j, peak

            if j == max_steps:
                break

            seen.add(n)

            n = T0(n)
            peak = max(peak, n)

        return "UNRESOLVED", max_steps, peak


    def classify_scaled(x, r, max_steps=100000):
        q = scale_factor(r)

        y = normalize(x, r)

        basin, steps, peak = classify_base(
            y,
            max_steps
        )

        return basin, steps, q * peak

The scaled classification is obtained by exact normalization.

This avoids redundant computation of dynamically equivalent trajectories.

The reference function uses an explicitly defined cycle-entry convention and is not presented as the original production scanner.

---

## 54. First-Descent Reference Implementation

The following function returns a first-descent time when one is found.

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

The value None indicates that no first descent was found under the stated search conditions.

It may represent a detected periodic orbit without descent or an unresolved finite search.

A finite step limit alone does not establish an infinite stopping time.

---

## 55. Small-Range Computational Reproduction

The following code provides a transparent small-range basin scan.

    def scan_base(limit):
        counts = {
            "C1": 0,
            "C7": 0,
            "OTHER_CYCLE": 0,
            "UNRESOLVED": 0
        }

        for n in range(1, limit + 1):
            if not admissible(n):
                continue

            basin, steps, peak = classify_base(n)

            counts[basin] += 1

        expected = limit - limit // 3

        assert sum(counts.values()) == expected

        return counts


    print(scan_base(10000))

This reference scanner is intended for mathematical inspection and modest computational experiments.

It is not optimized for billion-scale exhaustive verification.

The original production data should be consulted in the corresponding Zenodo base archive.

---

## 56. Generalized Inverse Branches

The following inverse-branch representation is a supplementary derivation.

Suppose z is an admissible base target and y is one of its predecessors.

Then:

$$
4y+c=3^a z
$$

where c belongs to {1, 2} and a is a positive integer.

Solving for y gives:

$$
y=\frac{3^a z-c}{4}
$$

The candidate must be a positive integer.

It must also satisfy the correct branch condition:

- c = 2 when y has residue 1 modulo 3.
- c = 1 when y has residue 2 modulo 3.

For the scaled map, the inverse formula becomes:

$$
x=\frac{3^a w-qc}{4}
$$

where w is the scaled target.

If w = q*z, then:

$$
x=q\frac{3^a z-c}{4}
$$

Therefore every admissible scaled predecessor is exactly q times its corresponding base predecessor.

The inverse dynamical graphs are conjugate as well.

---

## 57. Directed Graph Interpretation

The base system can be represented as a directed graph.

Each admissible positive integer is a vertex.

Each vertex has one outgoing edge determined by T_0.

The scaled system has the same graph structure after relabeling every vertex y as q*y.

The following graph properties are preserved:

- Outgoing edges.
- Incoming predecessor relationships.
- Directed paths.
- Periodic components.
- Cycle lengths.
- Transient trees.
- Distance to a corresponding cycle.
- Basin membership.
- Reachability.

The generalized family therefore consists of isomorphic directed dynamical graphs on different integer lattices.

---

## 58. Further Generalization Beyond Powers of 4

The proof of conjugacy uses two properties of the scale factor:

$$
q\equiv1\pmod3
$$

and:

$$
\gcd(q,3)=1
$$

Every power of 4 satisfies these conditions.

The same branch-preserving construction can also be defined for any positive integer q satisfying:

$$
q\equiv1\pmod3
$$

On the domain qD, define:

$$
M_q(x)=4x+q(3-(x\bmod3))
$$

After complete 3-adic compression, the same proof yields:

$$
T_q(qy)=qT_0(y)
$$

This is a supplementary extension of the scaling argument.

The primary published family in the present article remains the family with q = 4^r.

---

## 59. Exact Scaling Versus Fixed Numerical Cutoffs

A corresponding scaled interval has upper bound qN when the base interval has upper bound N.

It is essential not to confuse corresponding intervals with identical numerical intervals.

At a fixed numerical cutoff X, the normalized base cutoff is:

$$
\left\lfloor\frac{X}{q}\right\rfloor
$$

Therefore:

- Equal normalized cutoffs produce equal admissible counts.
- Equal normalized cutoffs produce equal basin counts.
- Equal numerical cutoffs generally do not produce equal counts.
- Absolute peak values depend on the scale factor.
- Runtime is an implementation-dependent measurement.

The original runtime of 527.834688 seconds is a historical base-computation measurement.

It is not a runtime prediction for arbitrary scaled implementations.

---

## 60. Transfer of Results From Base Versions 2, 3, and 4

The exact conjugacy is independent of the particular finite cutoff used in the original base computation.

It therefore provides a general mechanism for transferring applicable results from the later base research versions.

The later base publications are:

- [Base Version 2 — Zenodo 22823314](https://doi.org/10.5281/zenodo.22823314)
- [Base Version 3 — Zenodo 24200922](https://doi.org/10.5281/zenodo.24200922)
- [Base Version 4 — Zenodo 24421155](https://doi.org/10.5281/zenodo.24421155)

Whenever a base result concerns a corresponding orbit property, the scaling theorem determines its generalized form.

| Base property | Generalized transformation |
|---|---|
| Initial state | Multiply by q |
| Orbit state | Multiply by q |
| Cycle state | Multiply by q |
| Minimal period | Unchanged |
| First-descent time | Unchanged |
| Cycle-entry time | Unchanged |
| Branch sequence | Unchanged |
| Valuation sequence | Unchanged |
| Absolute peak | Multiply by q |
| Relative peak | Unchanged |
| Basin destination | Corresponding scaled cycle |
| Matched finite cutoff | Multiply by q |
| Matched admissible count | Unchanged |
| Matched basin count | Unchanged |
| Normalized logarithmic increment | Unchanged |

The precise numerical records and additional theorems of Versions 2, 3, and 4 remain documented in their respective publications.

They are not reproduced here without direct source verification.

---

## 61. Scientific Contributions

The principal scientific contributions of the generalized-family article are:

1. Construction of an infinite family of scaled positive ternary Collatz-type maps.

2. Identification of invariant scaled admissible domains.

3. Exact preservation of the nonzero residue classes modulo 3.

4. Exact invariance of the 3-adic valuation under multiplication by powers of 4.

5. Proof of one-step conjugacy.

6. Proof of conjugacy for all iterates.

7. Bidirectional correspondence of periodic trajectories.

8. Preservation of minimal cycle lengths.

9. Preservation of first-descent stopping times.

10. Preservation of cycle-entry behavior.

11. Preservation of basin membership.

12. Exact scaling of orbit peaks.

13. Preservation of normalized logarithmic dynamics.

14. Algebraic transfer of reported finite computational evidence.

15. Reduction of the generalized global convergence problem to the base convergence conjecture.

The central result is an exact structural theorem rather than a statistical similarity between numerical experiments.

---

## 62. What the Scaling Theorem Does Not Establish

The scaling theorem does not prove:

- Universal convergence of the base system.
- Global nonexistence of additional cycles.
- Global nonexistence of divergent trajectories.
- Independence of valuations along deterministic integer orbits.
- Existence of limiting basin densities.
- Equality of basin counts at unmatched numerical cutoffs.
- Convergence for states outside the specified scaled domain.
- Independent reproduction of the original billion-scale computation.

The theorem proves that any such question about a scaled system on its corresponding domain is related exactly to the equivalent question about the base system.

---

## 63. Open Research Problems

Important questions associated with the base and generalized systems include:

- Can universal convergence to C_1 or C_7 be proved?
- Can all additional periodic cycles be excluded?
- Can divergent positive-integer trajectories be excluded?
- Do the two observed basins possess natural densities?
- What is the exact asymptotic distribution of cycle-entry times?
- Can rigorous first-descent bounds be established?
- Can inverse-branch structures yield stronger global results?
- How do deterministic valuation sequences compare with the geometric residue model?
- Can stronger cycle-length restrictions be obtained from the affine periodic orbit identity?
- Which additional base results admit exact scaling transfer?

Because the systems are conjugate, resolving the corresponding base question resolves it simultaneously for every scaled level.

---

## 64. Reproducibility and Data Separation

The recommended research archive should distinguish between:

### Published source material

- The scaled-family article.
- The original base research publications.
- The associated computational data.
- The original production source code.

### Exact theoretical results

- Scaling identity.
- Valuation invariance.
- Conjugacy.
- Cycle preservation.
- Stopping-time invariance.
- Peak scaling.

### Supplementary reference material

- Small exact Python verifiers.
- Explicit cycle calculations.
- Machine-readable metadata.
- Small-range computational experiments.
- Derived scaled record tables.

The reference implementations in this README are supplementary.

They are not claimed to be identical to the original production implementations.

Large-scale inherited statistics should always be distinguished from newly executed computational experiments.

---

## 65. Suggested Repository Organization

A possible organization for the research directory is:

    (4k+4^r{1,2})∕3-v1/
    |
    |-- README.md
    |-- paper.pdf
    |-- paper.tex
    |
    |-- src/
    |   |-- scaled_map.py
    |   |-- verify_conjugacy.py
    |   |-- verify_cycles.py
    |   |-- verify_orbits.py
    |
    |-- data/
    |   |-- base_v1_reference.json
    |   |-- scaled_records.json
    |
    |-- tests/
    |   |-- test_conjugacy.py
    |   |-- test_cycles.py
    |
    |-- references/
    |   |-- publications.bib
    |
    |-- manifest.sha256

This is a recommended organization rather than a claim about the existing archive contents.

---

## 66. Machine-Readable Research Metadata

    {
      "author": "Farhad Banazadeh",
      "orcid": "0009-0004-7023-0298",
      "email": "fn.bana@hotmail.com",
      "publication_date": "2026-09-06",
      "research_family": "Positive ternary Collatz-type map",
      "base_oeis": "A399761",
      "base_versions": {
        "v1": "10.5281/zenodo.22279137",
        "v2": "10.5281/zenodo.22823314",
        "v3": "10.5281/zenodo.24200922",
        "v4": "10.5281/zenodo.24421155"
      },
      "scaled_family_doi": "10.5281/zenodo.22639385",
      "scale_factor": "4^r",
      "scale_parameter_minimum": 0,
      "base_domain": "n > 0 and n mod 3 != 0",
      "scaled_domain": "4^r * D",
      "base_numerator": "4*n + 3 - (n mod 3)",
      "scaled_numerator": "4*x + 4^r*(3 - (x mod 3))",
      "compression_prime": 3,
      "compression_type": "complete",
      "conjugacy": "T_r(4^r*y) = 4^r*T_0(y)",
      "observed_base_cycles": [
        [1, 2],
        [7, 10, 14, 19, 26, 35, 47]
      ],
      "base_v1_computation": {
        "upper_bound_inclusive": 1000000000,
        "admissible_starts": 666666667,
        "cycle_1_basin": 21785111,
        "cycle_7_basin": 644881556,
        "unknown": 0,
        "total_steps": 42759887447,
        "maximum_steps": 385,
        "maximum_steps_start": 696171200,
        "global_peak": 134701251885711310,
        "global_peak_start": 920435228,
        "global_peak_step": 115,
        "total_removed_3_factors": 21683837513,
        "maximum_removed_3_factors": 19,
        "runtime_seconds": 527.834688
      },
      "scaling_theorem": "proved",
      "global_convergence": "open_conjecture",
      "repository": "https://github.com/FarhadBanazadeh/sequence-computations"
    }

---

## 67. Citation of the Generalized Scaled-Family Article

If this research is used in mathematical, computational, or theoretical work, please cite:

Farhad Banazadeh (2026).

*A Ternary (4k + 1(2))/3 Collatz-Type Map and Its 4^r-Scaled Family.*

Zenodo.

DOI: [10.5281/zenodo.22639385](https://doi.org/10.5281/zenodo.22639385)

---

## 68. BibTeX: Generalized Scaled Family

    @misc{banazadeh2026ternary_positive_scaled,
      author = {Banazadeh, Farhad},
      title = {A Ternary (4k + 1(2))/3 Collatz-Type Map
               and Its 4^r-Scaled Family},
      year = {2026},
      month = {September},
      publisher = {Zenodo},
      doi = {10.5281/zenodo.22639385},
      url = {https://doi.org/10.5281/zenodo.22639385}
    }

---

## 69. BibTeX: Base Version 1

    @misc{banazadeh2026ternary_positive_v1,
      author = {Banazadeh, Farhad},
      title = {A Ternary (4k + 1(2))/3 Collatz-Type Map
               with Two Attracting Cycles: Theoretical
               Analysis and Exhaustive Computational
               Verification up to 10^9},
      year = {2026},
      publisher = {Zenodo},
      doi = {10.5281/zenodo.22279137},
      url = {https://doi.org/10.5281/zenodo.22279137}
    }

---

## 70. BibTeX: Base Version 2

The following entry uses a descriptive version label rather than an independently verified publication title.

    @misc{banazadeh2026ternary_positive_v2,
      author = {Banazadeh, Farhad},
      title = {Ternary (4k + 1(2))/3 Base Research,
               Version 2},
      year = {2026},
      publisher = {Zenodo},
      doi = {10.5281/zenodo.22823314},
      url = {https://doi.org/10.5281/zenodo.22823314}
    }

---

## 71. BibTeX: Base Version 3

The title below is a descriptive version label.

    @misc{banazadeh2026ternary_positive_v3,
      author = {Banazadeh, Farhad},
      title = {Ternary (4k + 1(2))/3 Base Research,
               Version 3},
      year = {2026},
      publisher = {Zenodo},
      doi = {10.5281/zenodo.24200922},
      url = {https://doi.org/10.5281/zenodo.24200922}
    }

---

## 72. BibTeX: Base Version 4

The title below is a descriptive version label.

    @misc{banazadeh2026ternary_positive_v4,
      author = {Banazadeh, Farhad},
      title = {Ternary (4k + 1(2))/3 Base Research,
               Version 4},
      year = {2026},
      publisher = {Zenodo},
      doi = {10.5281/zenodo.24421155},
      url = {https://doi.org/10.5281/zenodo.24421155}
    }

---

## 73. BibTeX: Related OEIS Entry

    @misc{oeisA399761,
      author = {{OEIS Foundation Inc.}},
      title = {The On-Line Encyclopedia of Integer
               Sequences, Sequence A399761},
      howpublished = {Online database},
      url = {https://oeis.org/A399761}
    }

The OEIS entry identifies the associated base sequence.

---

## 74. References

1. Farhad Banazadeh, *A Ternary (4k + 1(2))/3 Collatz-Type Map and Its 4^r-Scaled Family*, Zenodo, 2026.  
   https://doi.org/10.5281/zenodo.22639385

2. Farhad Banazadeh, *A Ternary (4k + 1(2))/3 Collatz-Type Map with Two Attracting Cycles: Theoretical Analysis and Exhaustive Computational Verification up to 10^9*, Base Version 1, Zenodo, 2026.  
   https://doi.org/10.5281/zenodo.22279137

3. Farhad Banazadeh, Base Research Version 2, Zenodo.  
   https://doi.org/10.5281/zenodo.22823314

4. Farhad Banazadeh, Base Research Version 3, Zenodo.  
   https://doi.org/10.5281/zenodo.24200922

5. Farhad Banazadeh, Base Research Version 4, Zenodo.  
   https://doi.org/10.5281/zenodo.24421155

6. The On-Line Encyclopedia of Integer Sequences, Sequence A399761.  
   https://oeis.org/A399761

7. Jeffrey C. Lagarias, *The 3x+1 Problem and Its Generalizations*, The American Mathematical Monthly, 92(1), 3–23, 1985.  
   https://doi.org/10.2307/2322189

8. Farhad Banazadeh, *Sequence Computations*, GitHub research repository.  
   https://github.com/FarhadBanazadeh/sequence-computations

---

## 75. Researcher and Scientific Profiles

**Farhad Banazadeh**

Independent Mathematical Researcher

Research interests include:

- Generalized Collatz-type dynamical systems.
- Integer iteration.
- Discrete mathematics.
- Number theory.
- p-adic valuations.
- Exact scaling conjugacy.
- Periodic orbit classification.
- Computational verification.
- Basin analysis.
- First-descent stopping times.
- Integer sequence research.

Scientific profiles:

- [ORCID](https://orcid.org/0009-0004-7023-0298)
- [GitHub](https://github.com/FarhadBanazadeh)
- [Research Repository](https://github.com/FarhadBanazadeh/sequence-computations)
- [Generalized Family on Zenodo](https://zenodo.org/records/22639385)
- [Related OEIS Sequence A399761](https://oeis.org/A399761)

Contact:

fn.bana@hotmail.com

---

## 76. Keywords

Collatz-type map, ternary dynamical system, generalized Collatz problem, positive affine map, 4^r-scaled family, exact conjugacy, linear conjugacy, 3-adic valuation, complete compression, residue classes, periodic orbits, two-cycle, seven-cycle, basin of attraction, stopping time, first descent, cycle-entry time, logarithmic drift, computational verification, integer arithmetic, OEIS A399761, Farhad Banazadeh.

---

## 77. Scientific Status Summary

| Research statement | Status |
|---|---|
| Base map definition | Exact |
| Generalized map definition | Exact |
| Scaled-domain invariance | Proved |
| Residue preservation | Proved |
| Valuation preservation | Proved |
| One-step conjugacy | Proved |
| All-iterate conjugacy | Proved |
| Cycle correspondence | Proved |
| Minimal-period preservation | Proved |
| First-descent invariance | Proved |
| Basin correspondence | Proved |
| Peak scaling | Proved |
| Original finite base verification | Reported computational result |
| Transfer of finite verification | Exact algebraic consequence |
| Negative logarithmic drift | Model-based heuristic |
| Universal two-cycle convergence | Open conjecture |
| Global exclusion of additional cycles | Open problem |

---

## 78. Final Mathematical Statement

The generalized family is defined by:

$$
M_r(x)=4x+4^r(3-(x\bmod3))
$$

followed by complete 3-adic compression:

$$
T_r(x)=\frac{M_r(x)}{3^{v_3(M_r(x))}}
$$

On the scaled admissible domain:

$$
S_r=4^rD
$$

the fundamental identity is:

$$
T_r(4^r y)=4^r T_0(y)
$$

For every nonnegative iteration index:

$$
T_r^j(4^r y)=4^r T_0^j(y)
$$

These identities establish exact dynamical equivalence between the base system and every member of the scaled family.

All corresponding cycles, stopping times, basin relations, valuation profiles, and normalized orbit properties are preserved.

Absolute orbit values and peaks are multiplied by the scale factor.

The generalized family therefore reveals an exact scaling symmetry of the original ternary dynamical system associated with OEIS A399761.

The theoretical framework applies to the underlying base dynamics studied throughout Versions 1, 2, 3, and 4.

The global convergence problem remains open.

---

**Author:** Farhad Banazadeh

**Generalized-family DOI:** [10.5281/zenodo.22639385](https://doi.org/10.5281/zenodo.22639385)

**Related base OEIS:** [A399761](https://oeis.org/A399761)

**ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)

**Repository:** [Sequence Computations](https://github.com/FarhadBanazadeh/sequence-computations)

---
