
# A Ternary (4k ± 1)/3 Collatz-Type Map and Its (4n ± 4ʳ)/3 Scaled Family — V1

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22228200.svg)](https://doi.org/10.5281/zenodo.22228200)
[![Research](https://img.shields.io/badge/Research-Number%20Theory-purple)](https://doi.org/10.5281/zenodo.22228200)
[![Dynamics](https://img.shields.io/badge/Dynamics-Ternary%20Collatz--Type-blue)](https://doi.org/10.5281/zenodo.22228200)
[![OEIS](https://img.shields.io/badge/Related%20OEIS-A085023-blue)](https://oeis.org/A085023)
[![OEIS Contribution](https://img.shields.io/badge/OEIS%20Role-Contributor-orange)](https://oeis.org/A085023)
[![Scaling](https://img.shields.io/badge/Scaling-4%5Er-blue)](https://doi.org/10.5281/zenodo.22228200)
[![Conjugacy](https://img.shields.io/badge/Exact%20Conjugacy-Proved-brightgreen)](https://doi.org/10.5281/zenodo.22228200)
[![Verification](https://img.shields.io/badge/Base%20Verification-10%5E9-brightgreen)](https://doi.org/10.5281/zenodo.22195651)
[![Verified Starts](https://img.shields.io/badge/Verified%20Starts-1%20Billion-brightgreen)](https://doi.org/10.5281/zenodo.22195651)
[![Attractor](https://img.shields.io/badge/Observed%20Attractor-1-orange)](https://doi.org/10.5281/zenodo.22195651)
[![Global Convergence](https://img.shields.io/badge/Global%20Convergence-Open-yellow)](https://doi.org/10.5281/zenodo.22228200)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39?logo=orcid)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-181717?logo=github)](https://github.com/FarhadBanazadeh)

## Publication and Research Information

**A Ternary (4k ± 1)/3 Collatz-Type Map and Its (4n ± 4ʳ)/3 Scaled Family**

- **Research paper author:** [Farhad Banazadeh](https://orcid.org/0009-0004-7023-0298)
- **Affiliation:** Independent Researcher
- **Manuscript date:** September 1, 2026
- **Repository version:** V1
- **Zenodo record:** [22228200](https://zenodo.org/records/22228200)
- **DOI:** [10.5281/zenodo.22228200](https://doi.org/10.5281/zenodo.22228200)
- **Earlier computational publication:** [10.5281/zenodo.22195651](https://doi.org/10.5281/zenodo.22195651)
- **Related scaled-family note:** [10.5281/zenodo.22195652](https://doi.org/10.5281/zenodo.22195652)
- **Related OEIS sequence:** [A085023](https://oeis.org/A085023)
- **OEIS role:** Contributor
- **Research contribution:** Extended computational investigation, arithmetic analysis, and exact scaling conjugacy.
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)
- **Research fields:** Number Theory, Arithmetic Dynamics, Computational Mathematics, and Discrete Dynamical Systems.

---

## 1. Research Overview

This research investigates a ternary Collatz-type arithmetic map based on multiplication by four, division by three, and residue-dependent additive corrections.

The associated arithmetic dynamics are related to the existing OEIS sequence [A085023](https://oeis.org/A085023).

The present research combines an extended computational investigation of the base map with an exact mathematical analysis of an infinite family of scaled dynamical systems.

The central structural result establishes that every scaled system indexed by a nonnegative integer r is algebraically conjugate to the base map.

The principal contributions include:

- Extended computational verification through one billion positive starting values.
- Construction of an infinite family of scaled arithmetic domains.
- Exact preservation of residue classes modulo three.
- Derivation of explicit scaled affine branches.
- Proof of arithmetic closure.
- Exact algebraic conjugacy.
- Preservation of all forward iterates.
- Preservation of periodic orbits and minimal periods.
- Exact transport of the observed fixed-point attractor.
- Invariance of stopping times.
- Scaling of absolute intermediate values and orbit peaks.
- Exact transport of inverse branches.
- Derivation of the constant-term discrepancy between scaled and unscaled dynamics.
- Generalization to positive scaling factors congruent to one modulo three.
- Algebraic transfer of the finite computational verification.
- Equivalence of the base and scaled global convergence conjectures.

The algebraic conjugacy is proved unconditionally.

The universal reaching-one conjecture remains open.

## 2. OEIS Attribution and Research Contribution

[![Related OEIS](https://img.shields.io/badge/OEIS-A085023-blue)](https://oeis.org/A085023)

The related OEIS sequence A085023 existed independently of the present research.

Farhad Banazadeh is a contributor to this existing sequence, not its original author or creator.

The present research concerns the extended computational investigation and mathematical development of the associated arithmetic dynamics.

The contributions documented in the research publications include:

- Computational investigation of the ternary arithmetic map.
- Exhaustive finite verification through one billion starting values.
- Identification and documentation of computational records.
- Construction of the scaled arithmetic family.
- Exact algebraic conjugacy.
- Structural analysis of the scaled and unscaled transformations.
- Formulation of the corresponding global convergence conjecture.

Original sequence authorship and earlier contributions remain attributed to their respective authors as documented by OEIS.

The official OEIS entry should be consulted for the complete attribution history, original sequence definition, formulas, comments, and subsequent contributions.

### OEIS resources

- [A085023 — Official sequence entry](https://oeis.org/A085023)
- [A085023 — Internal format and contribution history](https://oeis.org/A085023/internal)

The authorship of the present research article is distinct from the original authorship of the OEIS sequence.

## 3. Definition of the Base Arithmetic Domain

Let the base state space be the positive integers.

$$
\mathbb{N}=\{1,2,3,4,\ldots\}
$$

Every positive integer belongs to exactly one of three residue classes modulo three.

$$
n\equiv0\pmod3
$$

$$
n\equiv1\pmod3
$$

$$
n\equiv2\pmod3
$$

Unlike arithmetic maps restricted to odd integers or integers coprime to a particular divisor, this ternary system acts on all positive integers.

## 4. Definition of the Base Ternary Map

Define the transformation

$$
T:\mathbb{N}\to\mathbb{N}
$$

by the following three branches.

$$
T(n)=\frac n3,\qquad n\equiv0\pmod3
$$

$$
T(n)=\frac{4n-1}{3},\qquad n\equiv1\pmod3
$$

$$
T(n)=\frac{4n+1}{3},\qquad n\equiv2\pmod3
$$

The complete branch structure is summarized below.

| Residue modulo 3 | Transformation | Branch type |
|---:|---|---|
| 0 | n/3 | Division |
| 1 | (4n - 1)/3 | Negative affine correction |
| 2 | (4n + 1)/3 | Positive affine correction |

Every application of one of these branches counts as one iteration.

No additional automatic division by powers of three is included in this iteration convention.

## 5. Arithmetic Well-Definedness

The congruence

$$
4\equiv1\pmod3
$$

ensures that every branch produces an integer.

For the zero residue class, divisibility by three is immediate.

For the first nonzero residue class,

$$
4n-1\equiv n-1\equiv0\pmod3
$$

For the second nonzero residue class,

$$
4n+1\equiv n+1\equiv0\pmod3
$$

All three branches produce positive integers for their respective admissible inputs.

Consequently,

$$
\boxed{T(\mathbb{N})\subseteq\mathbb{N}}
$$

The base arithmetic system is closed on the positive integers.

## 6. Equivalent Quotient-Based Representation

Every positive integer can be written in one of the forms

$$
n=3m
$$

$$
n=3m+1
$$

$$
n=3m+2
$$

Substitution into the branch formulas gives

$$
T(3m)=m
$$

$$
T(3m+1)=4m+1
$$

$$
T(3m+2)=4m+3
$$

This equivalent representation avoids division in the two nonzero residue branches.

It also provides a convenient form for computational implementation.

The zero-residue branch requires a positive input, so m is positive in that branch.

## 7. Elementary Map Examples

| Initial state | Residue modulo 3 | Next state |
|---:|---:|---:|
| 1 | 1 | 1 |
| 2 | 2 | 3 |
| 3 | 0 | 1 |
| 4 | 1 | 5 |
| 5 | 2 | 7 |
| 6 | 0 | 2 |
| 7 | 1 | 9 |
| 8 | 2 | 11 |
| 9 | 0 | 3 |
| 10 | 1 | 13 |
| 11 | 2 | 15 |
| 12 | 0 | 4 |

These examples illustrate the interaction between the two expanding affine branches and the contracting division branch.

## 8. The Base Fixed-Point Attractor

The smallest positive integer satisfies

$$
T(1)=\frac{4-1}{3}=1
$$

Therefore,

$$
\boxed{1\to1}
$$

is a fixed-point orbit.

The first elementary transient orbit is

$$
2\to3\to1
$$

The earlier exhaustive computation reports that every starting value through one billion eventually reaches this fixed point.

The global exhaustiveness of this attractor remains conjectural.

## 9. Uniqueness of the Positive Fixed Point

The uniqueness of the positive fixed point follows directly from the three branch equations.

For the division branch, a fixed point would satisfy

$$
n=\frac n3
$$

which implies

$$
n=0
$$

This value is outside the positive state space.

For the negative affine branch,

$$
n=\frac{4n-1}{3}
$$

which gives

$$
n=1
$$

For the positive affine branch,

$$
n=\frac{4n+1}{3}
$$

which gives

$$
n=-1
$$

This value is also outside the positive state space.

Consequently,

$$
\boxed{n=1}
$$

is the unique positive fixed point.

This elementary result does not exclude periodic orbits of greater length.

## 10. Explicit Base Trajectories

Several elementary trajectories are given below.

### Starting value 2

$$
2\to3\to1
$$

### Starting value 4

$$
4\to5\to7\to9\to3\to1
$$

### Starting value 7

$$
7\to9\to3\to1
$$

### Starting value 11

$$
11\to15\to5\to7\to9\to3\to1
$$

### Starting value 27

$$
27\to9\to3\to1
$$

| Starting value | Steps to 1 | Maximum state |
|---:|---:|---:|
| 1 | 0 | 1 |
| 2 | 2 | 3 |
| 4 | 5 | 9 |
| 7 | 3 | 9 |
| 11 | 6 | 15 |
| 27 | 3 | 27 |

The maximum state includes the initial value and the terminal fixed point.

## 11. Definition of the Scaling Parameter

Let r be an arbitrary nonnegative integer.

$$
r=0,1,2,3,\ldots
$$

Define the scaling factor by

$$
q=4^r
$$

The first scaling factors are:

| r | Scaling factor |
|---:|---:|
| 0 | 1 |
| 1 | 4 |
| 2 | 16 |
| 3 | 64 |
| 4 | 256 |
| 5 | 1,024 |
| 6 | 4,096 |
| 7 | 16,384 |
| 8 | 65,536 |
| 9 | 262,144 |
| 10 | 1,048,576 |

There is no finite upper bound on the scaling exponent in the mathematical theorem.

## 12. Definition of the Scaled State Space

For every nonnegative integer r, define

$$
\boxed{D_r=4^r\mathbb{N}}
$$

Equivalently,

$$
D_r=\{4^r,2\cdot4^r,3\cdot4^r,\ldots\}
$$

Every admissible scaled state has a unique representation

$$
n=4^r k,\qquad k\in\mathbb{N}
$$

The first scaled domains are:

| r | Initial admissible states |
|---:|---|
| 0 | 1, 2, 3, 4, 5, ... |
| 1 | 4, 8, 12, 16, 20, ... |
| 2 | 16, 32, 48, 64, 80, ... |
| 3 | 64, 128, 192, 256, 320, ... |
| 4 | 256, 512, 768, 1024, 1280, ... |

These domains are infinite arithmetic lattices.

The scaled map is defined on its corresponding lattice, not on all positive integers.

## 13. Natural Density of the Scaled Domains

As an elementary consequence of the domain definition, the natural density of the scaled lattice among the positive integers is

$$
\boxed{d(D_r)=\frac1{4^r}}
$$

The number of admissible states not exceeding a positive integer X is

$$
\boxed{A_r(X)=\left\lfloor\frac{X}{4^r}\right\rfloor}
$$

In particular,

$$
A_r(4^r X)=X
$$

for every positive integer X.

| r | Natural density |
|---:|---:|
| 0 | 1 |
| 1 | 1/4 |
| 2 | 1/16 |
| 3 | 1/64 |
| 4 | 1/256 |
| 5 | 1/1024 |

The absolute size of the scaled state space increases with the scale factor, while its relative density decreases.

## 14. Preservation of Residues Modulo Three

The fundamental arithmetic identity is

$$
4\equiv1\pmod3
$$

Raising both sides to a nonnegative integer power gives

$$
\boxed{4^r\equiv1\pmod3}
$$

Therefore,

$$
\boxed{4^r k\equiv k\pmod3}
$$

Multiplication by the scaling factor preserves every residue class modulo three.

| Base residue | Scaled residue |
|---:|---:|
| 0 | 0 |
| 1 | 1 |
| 2 | 2 |

This preservation ensures that corresponding base and scaled states select the same arithmetic branch.

## 15. The Scaling Bijection

Define

$$
S_r:\mathbb{N}\to D_r
$$

by

$$
\boxed{S_r(k)=4^r k}
$$

The inverse is

$$
\boxed{S_r^{-1}(n)=\frac n{4^r}}
$$

The scaling map is injective because multiplication by a positive nonzero integer is injective.

It is surjective onto the scaled domain by definition.

Consequently, the scaling map is a bijection.

Every scaled state corresponds to exactly one positive base state.

## 16. Definition of the Scaled Transformation

For every admissible scaled state, define

$$
\boxed{T_r(4^r k)=4^r T(k)}
$$

Equivalently,

$$
T_r(n)=4^r T\left(\frac n{4^r}\right)
$$

The normalized state is always a positive integer.

The transformation first applies the base map to the normalized state and then multiplies the result by the same scaling factor.

For r equal to zero,

$$
T_0=T
$$

Thus the original arithmetic map is the first member of the infinite scaled family.

## 17. Explicit Scaled Branch Form

Using the residue-preservation identity, the scaled map has the following explicit branches.

$$
T_r(n)=\frac n3,\qquad n\equiv0\pmod3
$$

$$
T_r(n)=\frac{4n-4^r}{3},\qquad n\equiv1\pmod3
$$

$$
T_r(n)=\frac{4n+4^r}{3},\qquad n\equiv2\pmod3
$$

These formulas apply to

$$
n\in D_r
$$

The corresponding branch table is:

| Residue modulo 3 | Scaled transformation |
|---:|---|
| 0 | n/3 |
| 1 | (4n - 4ʳ)/3 |
| 2 | (4n + 4ʳ)/3 |

The affine multiplier remains four.

The divisor remains three.

Only the additive correction and the state space are scaled.

## 18. Derivation of the Scaled Branches

Let

$$
n=4^r k
$$

If the normalized state is divisible by three, then

$$
T_r(n)=4^r\frac k3=\frac n3
$$

If the normalized state is congruent to one modulo three, then

$$
T_r(n)=4^r\frac{4k-1}{3}
$$

Therefore,

$$
T_r(n)=\frac{4n-4^r}{3}
$$

If the normalized state is congruent to two modulo three, then

$$
T_r(n)=4^r\frac{4k+1}{3}
$$

Therefore,

$$
T_r(n)=\frac{4n+4^r}{3}
$$

Since the scaling factor is congruent to one modulo three, the residue conditions may equivalently be expressed using n or k.

## 19. Arithmetic Closure of the Scaled Map

Every admissible scaled state has the form

$$
n=4^r k
$$

The base map produces a positive integer.

Consequently,

$$
T_r(n)=4^r T(k)
$$

is a positive multiple of the scaling factor.

Therefore,

$$
\boxed{T_r(D_r)\subseteq D_r}
$$

Every forward iterate remains inside the same scaled arithmetic lattice.

This closure is essential to the dynamical equivalence.

## 20. Exact Scale Conjugacy Theorem

**Theorem 1 — Scale isomorphism.**

For every nonnegative integer r, the base map and the corresponding scaled map are conjugate through the scaling bijection.

$$
\boxed{T_r\circ S_r=S_r\circ T}
$$

Equivalently,

$$
\boxed{T_r=S_r\circ T\circ S_r^{-1}}
$$

This theorem establishes exact dynamical equivalence between the base system and every member of the scaled family.

The equivalence is algebraic and does not depend on computational sampling.

## 21. Proof of the Conjugacy Theorem

Let

$$
q=4^r
$$

and let k be a positive integer.

Because

$$
q\equiv1\pmod3
$$

we have

$$
qk\equiv k\pmod3
$$

Consider the three residue classes.

### Case 1: Zero residue

$$
T_r(qk)=\frac{qk}{3}=qT(k)
$$

### Case 2: First nonzero residue

$$
T_r(qk)=\frac{4qk-q}{3}
$$

Factoring out q gives

$$
T_r(qk)=q\frac{4k-1}{3}=qT(k)
$$

### Case 3: Second nonzero residue

$$
T_r(qk)=\frac{4qk+q}{3}
$$

Factoring out q gives

$$
T_r(qk)=q\frac{4k+1}{3}=qT(k)
$$

Thus all three branches satisfy

$$
\boxed{T_r(qk)=qT(k)}
$$

Since the scaling map is a bijection,

$$
T_r=S_r\circ T\circ S_r^{-1}
$$

This completes the proof.

## 22. Commutative Diagram

The conjugacy can be represented by the following diagram.

    Base state k -------- T --------> T(k)
         |                              |
         | S_r                          | S_r
         v                              v
    Scaled state 4^r k --- T_r ---> 4^r T(k)

Both routes produce exactly the same state.

Scaling before iteration is equivalent to iteration before scaling.

## 23. Exact All-Iterate Conjugacy

**Theorem 2 — Iterate identity.**

For every nonnegative integer r, every positive integer k, and every nonnegative iteration index j,

$$
\boxed{T_r^j(4^r k)=4^r T^j(k)}
$$

The entire scaled trajectory is obtained by multiplying every base trajectory state by the scaling factor.

This identity applies to finite and infinite trajectories.

## 24. Inductive Proof of the Iterate Identity

For zero iterations,

$$
T_r^0(4^r k)=4^r k
$$

Assume that

$$
T_r^j(4^r k)=4^r T^j(k)
$$

Then

$$
T_r^{j+1}(4^r k)=T_r(4^r T^j(k))
$$

Applying the one-step conjugacy gives

$$
T_r^{j+1}(4^r k)=4^r T^{j+1}(k)
$$

The identity follows by mathematical induction for every nonnegative iteration index.

## 25. Exact Orbit Correspondence

Let the base trajectory be

$$
k_0=k
$$

$$
k_{j+1}=T(k_j)
$$

Define the corresponding scaled trajectory by

$$
n_0=4^r k
$$

$$
n_{j+1}=T_r(n_j)
$$

The all-iterate conjugacy gives

$$
\boxed{n_j=4^r k_j}
$$

for every iteration index.

In orbit notation,

$$
\boxed{\mathrm{Orb}_{T_r}(4^r k)=4^r\mathrm{Orb}_T(k)}
$$

The order of states, branch sequence, and iteration indices are preserved exactly.

## 26. Explicit Scaled Map Examples

Consider the base trajectory

$$
7\to9\to3\to1
$$

At scaling level one,

$$
28\to36\to12\to4
$$

At scaling level two,

$$
112\to144\to48\to16
$$

At scaling level three,

$$
448\to576\to192\to64
$$

At scaling level four,

$$
1792\to2304\to768\to256
$$

| r | Starting state | Maximum state | Terminal state | Steps |
|---:|---:|---:|---:|---:|
| 0 | 7 | 9 | 1 | 3 |
| 1 | 28 | 36 | 4 | 3 |
| 2 | 112 | 144 | 16 | 3 |
| 3 | 448 | 576 | 64 | 3 |
| 4 | 1792 | 2304 | 256 | 3 |

The absolute state values change.

The number of iterations remains unchanged.

## 27. A Second Explicit Scaled Trajectory

Consider the base trajectory

$$
11\to15\to5\to7\to9\to3\to1
$$

At scaling level one,

$$
44\to60\to20\to28\to36\to12\to4
$$

At scaling level two,

$$
176\to240\to80\to112\to144\to48\to16
$$

At scaling level three,

$$
704\to960\to320\to448\to576\to192\to64
$$

Every corresponding trajectory has six iterations before reaching its fixed-point attractor.

The complete branch sequence remains unchanged.

## 28. The Scaled Fixed-Point Attractor

The base fixed point is transported by the scaling bijection to

$$
\boxed{n=4^r}
$$

Direct verification gives

$$
T_r(4^r)=\frac{4\cdot4^r-4^r}{3}
$$

Therefore,

$$
\boxed{T_r(4^r)=4^r}
$$

Since the base map has exactly one positive fixed point, conjugacy implies that the scaled map has exactly one fixed point inside its specified domain.

| r | Scaled fixed point |
|---:|---:|
| 0 | 1 |
| 1 | 4 |
| 2 | 16 |
| 3 | 64 |
| 4 | 256 |
| 5 | 1,024 |
| 6 | 4,096 |
| 7 | 16,384 |
| 8 | 65,536 |

The existence and uniqueness of these fixed points are exact mathematical results.

Universal capture by these fixed points remains conjectural.

## 29. Exact Cycle Preservation

Suppose a positive base state satisfies

$$
T^m(k)=k
$$

for some positive integer m.

The all-iterate identity gives

$$
T_r^m(4^r k)=4^r T^m(k)
$$

Therefore,

$$
T_r^m(4^r k)=4^r k
$$

Conversely, suppose an admissible scaled state satisfies

$$
T_r^m(n)=n
$$

Writing

$$
n=4^r k
$$

and applying conjugacy gives

$$
4^r T^m(k)=4^r k
$$

Division by the scaling factor yields

$$
T^m(k)=k
$$

Consequently, every base periodic orbit corresponds to exactly one scaled periodic orbit, and every scaled periodic orbit corresponds to a base periodic orbit.

## 30. Preservation of Minimal Periods

Suppose a base periodic state has minimal period m.

Its scaled image returns to itself after m iterations.

If the scaled image returned after fewer positive iterations, applying the inverse scaling bijection would produce a shorter base period.

This would contradict the minimality of m.

Consequently,

$$
\boxed{m_r=m_0}
$$

Every minimal cycle period is preserved exactly.

This result applies to the known fixed point and to any hypothetical additional periodic orbit.

## 31. Conjugacy Between Arbitrary Scaling Levels

Let p and r be two nonnegative scaling exponents.

Define

$$
\Psi_{p,r}=S_r\circ S_p^{-1}
$$

For a state in the domain indexed by p,

$$
\Psi_{p,r}(n)=\frac{4^r n}{4^p}
$$

This expression is an integer on the specified domain.

The corresponding transformations satisfy

$$
\boxed{T_r\circ\Psi_{p,r}=\Psi_{p,r}\circ T_p}
$$

Therefore, every pair of members of the scaled family is algebraically conjugate.

This is a direct consequence of the base conjugacy theorem.

## 32. The Original Map Is Not the Scaled Map

A fundamental distinction must be maintained between

$$
T_r(4^r k)
$$

and

$$
T(4^r k)
$$

The first expression applies the induced scaled map.

The second expression applies the original unscaled map directly to a scaled input.

Although

$$
T_r(4^r k)=4^r T(k)
$$

the corresponding identity for the original map is generally false.

The unscaled map retains its original additive corrections of minus one and plus one.

The scaled map uses corrections of minus the scaling factor and plus the scaling factor.

This difference produces an exact additive discrepancy.

## 33. Constant-Term Relation: Zero Residue Branch

Let

$$
k\equiv0\pmod3
$$

Then

$$
T(4^r k)=\frac{4^r k}{3}
$$

Therefore,

$$
\boxed{T(4^r k)=4^r T(k)}
$$

In the division branch, the scaled and unscaled transformations agree.

There is no additive discrepancy.

## 34. Constant-Term Relation: Negative Affine Branch

Let

$$
k\equiv1\pmod3
$$

The original map applied to the scaled input gives

$$
T(4^r k)=\frac{4^{r+1}k-1}{3}
$$

On the other hand,

$$
4^r T(k)=\frac{4^{r+1}k-4^r}{3}
$$

Subtracting these expressions gives

$$
T(4^r k)-4^r T(k)=\frac{4^r-1}{3}
$$

Consequently,

$$
\boxed{T(4^r k)=4^r T(k)+\frac{4^r-1}{3}}
$$

The unscaled map introduces a positive additive discrepancy relative to the conjugate scaled map.

## 35. Constant-Term Relation: Positive Affine Branch

Let

$$
k\equiv2\pmod3
$$

The original map gives

$$
T(4^r k)=\frac{4^{r+1}k+1}{3}
$$

The scaled base result is

$$
4^r T(k)=\frac{4^{r+1}k+4^r}{3}
$$

Subtracting yields

$$
T(4^r k)-4^r T(k)=-\frac{4^r-1}{3}
$$

Therefore,

$$
\boxed{T(4^r k)=4^r T(k)-\frac{4^r-1}{3}}
$$

The unscaled map introduces a negative additive discrepancy relative to the conjugate scaled map.

## 36. Complete Constant-Term Discrepancy

Define

$$
\delta_r=\frac{4^r-1}{3}
$$

This is an integer because

$$
4^r\equiv1\pmod3
$$

The exact relation is summarized below.

| Normalized residue modulo 3 | Unscaled result |
|---:|---|
| 0 | Scaled result |
| 1 | Scaled result plus δᵣ |
| 2 | Scaled result minus δᵣ |

Equivalently,

$$
T(4^r k)-T_r(4^r k)=0
$$

for the zero residue branch,

$$
T(4^r k)-T_r(4^r k)=\delta_r
$$

for the first nonzero residue branch, and

$$
T(4^r k)-T_r(4^r k)=-\delta_r
$$

for the second nonzero residue branch.

| r | Scaling factor | Absolute discrepancy |
|---:|---:|---:|
| 0 | 1 | 0 |
| 1 | 4 | 1 |
| 2 | 16 | 5 |
| 3 | 64 | 21 |
| 4 | 256 | 85 |
| 5 | 1,024 | 341 |
| 6 | 4,096 | 1,365 |
| 7 | 16,384 | 5,461 |

The discrepancy also satisfies the recurrence

$$
\delta_{r+1}=4\delta_r+1
$$

with

$$
\delta_0=0
$$

## 37. Why the Unscaled Map Does Not Preserve the Lattice

For every positive scaling exponent,

$$
0\lt\delta_r\lt4^r
$$

Therefore, the discrepancy is nonzero and is not divisible by the scaling factor.

For a normalized state in either nonzero residue class, the unscaled result differs from a multiple of the scaling factor by this nonzero discrepancy.

Consequently, the unscaled result lies outside the scaled lattice.

Thus, for positive r,

$$
\boxed{T(D_r)\not\subseteq D_r}
$$

By contrast,

$$
\boxed{T_r(D_r)\subseteq D_r}
$$

The induced scaled map is necessary to obtain an invariant arithmetic lattice.

## 38. Explicit Comparison of Scaled and Unscaled Dynamics

At scaling level one, the scaling factor is four.

Consider the admissible scaled states 4, 8, and 12.

| State | Original map T | Scaled map T₁ | Difference |
|---:|---:|---:|---:|
| 4 | 5 | 4 | +1 |
| 8 | 11 | 12 | -1 |
| 12 | 4 | 4 | 0 |

At scaling level two, the scaling factor is sixteen.

| State | Original map T | Scaled map T₂ | Difference |
|---:|---:|---:|---:|
| 16 | 21 | 16 | +5 |
| 32 | 43 | 48 | -5 |
| 48 | 16 | 16 | 0 |

These examples demonstrate that the two transformations are genuinely different when evaluated at the same scaled input.

Their distinction is central to the structural analysis.

## 39. Branch-Sequence Invariance

Let corresponding trajectories satisfy

$$
n_j=4^r k_j
$$

Since

$$
4^r\equiv1\pmod3
$$

we obtain

$$
n_j\equiv k_j\pmod3
$$

at every iteration.

Therefore, the complete sequence of residue classes is preserved.

The division, negative affine, and positive affine branches occur at identical iteration indices.

The number of occurrences of each branch over any matched finite trajectory segment is unchanged.

This is an exact consequence of the conjugacy and residue-preservation identities.

## 40. Stopping-Time Definition

The terminal stopping time of a base state is the first iteration at which the trajectory reaches one.

Denote this quantity by

$$
\tau(k)
$$

It is the smallest nonnegative integer j satisfying

$$
T^j(k)=1
$$

If no such iteration exists, the stopping time may be defined as infinity.

For the scaled map, define

$$
\tau_r(n)
$$

as the first iteration at which the trajectory reaches the scaled fixed point.

Thus the target state is

$$
4^r
$$

rather than one.

## 41. Exact Stopping-Time Invariance

By the all-iterate identity,

$$
T_r^j(4^r k)=4^r T^j(k)
$$

The equality

$$
T_r^j(4^r k)=4^r
$$

holds exactly when

$$
T^j(k)=1
$$

Therefore,

$$
\boxed{\tau_r(4^r k)=\tau(k)}
$$

The first hitting time is preserved exactly.

This result also preserves infinite stopping times.

Increasing the scaling exponent does not increase the number of iterations required by a corresponding trajectory.

## 42. First-Descent Stopping Time

A useful additional orbit statistic is the first-descent stopping time.

For a base starting value k, this is the first positive iteration at which

$$
T^j(k)\lt k
$$

The corresponding scaled condition is

$$
T_r^j(4^r k)\lt4^r k
$$

Since multiplication by a positive integer preserves strict inequalities, these conditions are equivalent.

Consequently,

$$
\boxed{\sigma_r(4^r k)=\sigma(k)}
$$

where sigma denotes the first-descent stopping time.

This is an additional consequence of exact orbit conjugacy.

First descent and terminal stopping time are distinct quantities.

## 43. Scaling of First-Lower Values

Suppose the first-descent stopping time exists.

Define the first-lower base state by

$$
L(k)=T^{\sigma(k)}(k)
$$

The corresponding scaled first-lower state is

$$
L_r(4^r k)=T_r^{\sigma_r(4^r k)}(4^r k)
$$

Using stopping-time invariance and all-iterate conjugacy gives

$$
\boxed{L_r(4^r k)=4^r L(k)}
$$

The iteration at which the first descent occurs is unchanged.

The first-lower state itself is multiplied by the scaling factor.

## 44. Scaling of Maximum Intermediate Values

For a finite base orbit segment containing j iterations, define

$$
P(k;j)=\max_{0\leq i\leq j}T^i(k)
$$

For the corresponding scaled orbit,

$$
P_r(4^r k;j)=\max_{0\leq i\leq j}T_r^i(4^r k)
$$

Using the all-iterate identity,

$$
\boxed{P_r(4^r k;j)=4^r P(k;j)}
$$

In particular, the maximum intermediate value before first arrival at the attractor is multiplied by the scaling factor.

This exact identity transfers the published maximum-peak record to every corresponding scaled finite domain.

## 45. Normalized Orbit-Profile Invariance

Corresponding trajectory states satisfy

$$
n_j=4^r k_j
$$

The starting values satisfy

$$
n_0=4^r k_0
$$

Therefore,

$$
\boxed{\frac{n_j}{n_0}=\frac{k_j}{k_0}}
$$

The complete normalized orbit profile is invariant.

The normalized maximum growth ratio is also preserved:

$$
\boxed{\frac{P_r(4^r k;j)}{4^r k}=\frac{P(k;j)}k}
$$

Scaling changes the absolute numerical magnitudes but does not change the relative growth of corresponding trajectories.

## 46. Preservation of Peak Iteration Indices

Multiplication by a positive constant preserves the ordering of all corresponding orbit states.

Consequently, every iteration index at which the maximum state occurs is preserved.

If the first occurrence of the maximum is used as the record convention, that first occurrence is also preserved.

Thus both the normalized peak magnitude and its location within the trajectory are invariant.

This is a direct mathematical consequence of the exact scaling identity.

## 47. Complete Orbit-Statistic Transformation Table

| Statistic | Effect of scaling |
|---|---|
| Starting value | Multiplied by 4ʳ |
| State at iteration j | Multiplied by 4ʳ |
| Residue modulo 3 | Unchanged |
| Branch sequence | Unchanged |
| Branch occurrence counts | Unchanged |
| Affine correction magnitude | Multiplied by 4ʳ |
| Minimal cycle period | Unchanged |
| Terminal stopping time | Unchanged |
| First-descent stopping time | Unchanged |
| First-lower state | Multiplied by 4ʳ |
| Maximum intermediate value | Multiplied by 4ʳ |
| Peak iteration indices | Unchanged |
| Normalized orbit profile | Unchanged |
| Peak/start ratio | Unchanged |
| Fixed-point attractor | Multiplied by 4ʳ |
| Number of corresponding finite starts | Unchanged |
| Capture or noncapture | Preserved |

These identities distinguish quantities measured in the state space from quantities measured in iteration time.

## 48. Exact Base Inverse Branches

The following inverse-branch analysis is an elementary extension of the base arithmetic formulas.

Suppose

$$
T(k)=z
$$

The division branch gives the predecessor

$$
\boxed{k=3z}
$$

This predecessor exists for every positive target z.

The negative affine branch gives

$$
3z=4k-1
$$

Therefore,

$$
\boxed{k=\frac{3z+1}{4}}
$$

The positive affine branch gives

$$
3z=4k+1
$$

Therefore,

$$
\boxed{k=\frac{3z-1}{4}}
$$

The affine predecessors exist only when their corresponding quotients are positive integers.

## 49. Modular Classification of Inverse Branches

For the negative affine predecessor, integrality requires

$$
3z+1\equiv0\pmod4
$$

Equivalently,

$$
z\equiv1\pmod4
$$

For the positive affine predecessor, integrality requires

$$
3z-1\equiv0\pmod4
$$

Equivalently,

$$
z\equiv3\pmod4
$$

The complete inverse classification is:

| Target residue modulo 4 | Division predecessor | Additional affine predecessor |
|---:|---|---|
| 0 | 3z | None |
| 1 | 3z | (3z + 1)/4 |
| 2 | 3z | None |
| 3 | 3z | (3z - 1)/4 |

Every positive target has at least one predecessor.

Odd targets have two predecessors.

Even targets have exactly one predecessor.

The required source residue modulo three follows automatically from the inverse affine equation.

## 50. Exact Scaled Inverse Branches

Let the scaled target be

$$
w=4^r z
$$

The division predecessor is

$$
\boxed{n=3w}
$$

The negative affine predecessor is

$$
\boxed{n=\frac{3w+4^r}{4}}
$$

The positive affine predecessor is

$$
\boxed{n=\frac{3w-4^r}{4}}
$$

Substituting the normalized target gives

$$
n=4^r\frac{3z+1}{4}
$$

or

$$
n=4^r\frac{3z-1}{4}
$$

The normalized quotient must be a positive integer.

For positive scaling exponents, the unnormalized target is divisible by four.

Therefore, the inverse-branch classification must use the normalized target z rather than the unnormalized target w.

## 51. Exact Transport of Inverse Trees

Let the predecessor set of a base state z be denoted by

$$
\mathrm{Pred}(z)
$$

Let the corresponding scaled predecessor set be denoted by

$$
\mathrm{Pred}_r(4^r z)
$$

The inverse-branch correspondence gives

$$
\boxed{\mathrm{Pred}_r(4^r z)=4^r\mathrm{Pred}(z)}
$$

Here multiplication of a set means multiplication of every member by the scaling factor.

Every base inverse edge corresponds to exactly one scaled inverse edge.

Every scaled inverse edge inside the specified domain corresponds to exactly one base inverse edge.

Consequently, the directed functional graphs are isomorphic.

The inverse structure rooted at the fixed point is transported exactly, including its fixed-point self-loop.

## 52. Attractor Basin Transport

Let B denote the set of positive base states whose trajectories eventually reach one.

Let the corresponding scaled basin be denoted by

$$
B_r
$$

The all-iterate identity gives

$$
\boxed{B_r=4^r B}
$$

A base state belongs to the reaching-one basin exactly when its scaled copy belongs to the reaching-4ʳ basin.

The same correspondence applies to states that do not reach the displayed fixed point.

The basin transport theorem does not prove that the base basin contains every positive integer.

## 53. Generalization Beyond Powers of Four

The structural argument extends to any positive integer q satisfying

$$
q\equiv1\pmod3
$$

Define

$$
D_q=q\mathbb{N}
$$

and

$$
S_q(k)=qk
$$

The induced map is

$$
T_q(qk)=qT(k)
$$

The explicit branch formulas are

$$
T_q(n)=\frac n3,\qquad n\equiv0\pmod3
$$

$$
T_q(n)=\frac{4n-q}{3},\qquad n\equiv1\pmod3
$$

$$
T_q(n)=\frac{4n+q}{3},\qquad n\equiv2\pmod3
$$

Consequently,

$$
\boxed{T_q=S_q\circ T\circ S_q^{-1}}
$$

The powers of four are a particularly natural subfamily because the multiplier four is already present in the base affine branches.

## 54. Distinction Between Abstract and Residue-Preserving Scaling

For any positive integer q, an abstract conjugate map can be defined by

$$
T_q(qk)=qT(k)
$$

This definition automatically produces a conjugacy on the scaled domain.

However, the explicit branch formulas using the residue of the unnormalized scaled state require appropriate residue preservation.

The condition

$$
q\equiv1\pmod3
$$

ensures that the scaled state selects exactly the same residue branch as the normalized state.

The powers of four satisfy this condition for every nonnegative exponent.

This distinction clarifies the arithmetic significance of the chosen scaling family.

## 55. Original Base Computational Verification

The earlier computational publication reports exhaustive verification of every positive starting value in the inclusive interval

$$
1\leq n\leq10^9
$$

The total number of tested starting values was

$$
\boxed{1{,}000{,}000{,}000}
$$

Every tested trajectory reached one.

The principal reported records are:

| Computational quantity | Reported value |
|---|---:|
| Inclusive verification cutoff | 1,000,000,000 |
| Tested starting values | 1,000,000,000 |
| Starts reaching one | 1,000,000,000 |
| Counterexamples found | 0 |
| Maximum stopping time | 540 |
| Stopping-time record start | 972,526,420 |
| Maximum intermediate value | 193,592,042,138,992,737 |
| Peak record start | 918,487,522 |

These are finite computational results reported in the earlier research.

They do not constitute a proof of universal convergence.

## 56. Original Maximum Stopping-Time Record

The reported maximum stopping time is

$$
\boxed{\tau_{\max}=540}
$$

The corresponding starting value is

$$
\boxed{k_{\tau}=972{,}526{,}420}
$$

The record trajectory satisfies

$$
T^{540}(972{,}526{,}420)=1
$$

The first arrival at one occurs after exactly 540 iterations.

A separate reference calculation of this individual trajectory also gives the maximum intermediate value

$$
18{,}094{,}445{,}548{,}713
$$

This additional trajectory statistic is obtained by direct evaluation of the map.

It is distinct from the global finite maximum-peak record.

## 57. Original Maximum Intermediate-Value Record

The largest intermediate value reported in the base verification is

$$
\boxed{P_{\max}=193{,}592{,}042{,}138{,}992{,}737}
$$

The corresponding starting value is

$$
\boxed{k_P=918{,}487{,}522}
$$

A separate reference calculation of this individual trajectory gives a terminal stopping time of

$$
\tau(k_P)=333
$$

The stopping-time record holder and maximum-peak record holder are different trajectories.

Reproducing either individual trajectory confirms its reported trajectory statistic but does not independently establish maximality over all one billion starting values.

## 58. Definition of the Transferred Verification Set

Define the original finite verification set by

$$
F_0=\{1,2,3,\ldots,10^9\}
$$

For every nonnegative scaling exponent, define

$$
\boxed{F_r=4^r F_0}
$$

Equivalently,

$$
F_r=\{4^r,2\cdot4^r,\ldots,10^9\cdot4^r\}
$$

The absolute inclusive verification cutoff becomes

$$
\boxed{X_r=4^r\cdot10^9}
$$

The number of corresponding admissible starting values remains

$$
\boxed{|F_r|=1{,}000{,}000{,}000}
$$

The transferred finite set consists only of multiples of the scaling factor.

It does not contain every positive integer below the absolute scaled cutoff.

## 59. Transferred Absolute Verification Cutoffs

| r | Scaling factor | Inclusive scaled cutoff | Corresponding starts |
|---:|---:|---:|---:|
| 0 | 1 | 1,000,000,000 | 1,000,000,000 |
| 1 | 4 | 4,000,000,000 | 1,000,000,000 |
| 2 | 16 | 16,000,000,000 | 1,000,000,000 |
| 3 | 64 | 64,000,000,000 | 1,000,000,000 |
| 4 | 256 | 256,000,000,000 | 1,000,000,000 |
| 5 | 1,024 | 1,024,000,000,000 | 1,000,000,000 |
| 6 | 4,096 | 4,096,000,000,000 | 1,000,000,000 |
| 7 | 16,384 | 16,384,000,000,000 | 1,000,000,000 |
| 8 | 65,536 | 65,536,000,000,000 | 1,000,000,000 |
| 9 | 262,144 | 262,144,000,000,000 | 1,000,000,000 |
| 10 | 1,048,576 | 1,048,576,000,000,000 | 1,000,000,000 |

Every row represents an exact transfer of the same original finite computational verification.

These rows are not independent exhaustive scans.

## 60. Inherited Maximum Stopping-Time Record

Since stopping times are invariant,

$$
\boxed{\tau_{\max,r}=540}
$$

for every corresponding finite scaled domain.

The scaled record-holder starting value is

$$
\boxed{n_{\tau,r}=4^r\cdot972{,}526{,}420}
$$

| r | Scaled record-holder start | Maximum stopping time |
|---:|---:|---:|
| 0 | 972,526,420 | 540 |
| 1 | 3,890,105,680 | 540 |
| 2 | 15,560,422,720 | 540 |
| 3 | 62,241,690,880 | 540 |
| 4 | 248,966,763,520 | 540 |
| 5 | 995,867,054,080 | 540 |

The stopping-time record is inherited exactly.

No additional exhaustive computation is required to derive the corresponding scaled record.

## 61. Inherited Maximum Intermediate-Value Record

The maximum intermediate-value record scales according to

$$
\boxed{P_{\max,r}=4^r\cdot193{,}592{,}042{,}138{,}992{,}737}
$$

The corresponding scaled starting value is

$$
\boxed{n_{P,r}=4^r\cdot918{,}487{,}522}
$$

| r | Scaled peak-holder start | Maximum intermediate value |
|---:|---:|---:|
| 0 | 918,487,522 | 193,592,042,138,992,737 |
| 1 | 3,673,950,088 | 774,368,168,555,970,948 |
| 2 | 14,695,800,352 | 3,097,472,674,223,883,792 |
| 3 | 58,783,201,408 | 12,389,890,696,895,535,168 |
| 4 | 235,132,805,632 | 49,559,562,787,582,140,672 |

The corresponding trajectory stopping time remains 333.

The absolute peak grows proportionally to the scaling factor.

## 62. Summary of Inherited Computational Records

| Quantity | Base value | Scaled value |
|---|---|---|
| Inclusive cutoff | 10⁹ | 4ʳ times 10⁹ |
| Number of tested starts | 1,000,000,000 | 1,000,000,000 |
| Observed attractor | 1 | 4ʳ |
| Captured starts | 1,000,000,000 | 1,000,000,000 |
| Finite capture proportion | 100% | 100% |
| Counterexamples found | 0 | 0 inherited |
| Maximum stopping time | 540 | 540 |
| Stopping-time record start | 972,526,420 | Base value times 4ʳ |
| Maximum intermediate value | 193,592,042,138,992,737 | Base value times 4ʳ |
| Peak record start | 918,487,522 | Base value times 4ʳ |
| Global convergence | Open | Equivalent to base conjecture |

All scaled computational statistics are inherited through exact algebraic conjugacy.

They are not represented as newly executed independent production scans.

## 63. Finite Verification Transfer Theorem

**Theorem 3 — Exact finite transfer.**

Subject to the correctness and scope of the reported base computation, every state in the corresponding finite scaled verification set reaches the scaled fixed point.

### Proof

Every state in the finite scaled set has a unique representation

$$
n=4^r k
$$

where

$$
1\leq k\leq10^9
$$

The reported base computation establishes the existence of an iteration index j satisfying

$$
T^j(k)=1
$$

By the all-iterate conjugacy,

$$
T_r^j(4^r k)=4^r T^j(k)
$$

Therefore,

$$
\boxed{T_r^j(4^r k)=4^r}
$$

The stopping time is identical to that of the corresponding base trajectory.

This establishes the exact algebraic transfer of the finite verification.

## 64. Finite Exclusion of Additional Cycles

The reported base verification excludes additional periodic orbits intersecting the verified base starting set.

If a distinct periodic orbit contained a tested starting value, that trajectory could not subsequently enter the fixed point at one.

This would contradict the reported finite computation.

By conjugacy, the same finite exclusion transfers to every corresponding scaled domain.

Any hypothetical additional scaled periodic orbit must lie entirely outside the corresponding verified finite set.

This result does not exclude additional cycles outside the verified region.

## 65. Strong Computational Conjecture

**Conjecture — Strong 4ʳ-scaled reaching conjecture.**

For every nonnegative integer r and every positive integer k, there exists a nonnegative iteration index j such that

$$
\boxed{T_r^j(4^r k)=4^r}
$$

The scaling exponent is allowed to be arbitrarily large.

There is no finite upper bound on r.

If true, this conjecture would establish:

- Universal capture in every scaled domain.
- Global exhaustiveness of the displayed fixed-point attractor.
- Absence of additional positive periodic orbits.
- Absence of unbounded admissible trajectories.
- Complete coverage of every scaled domain by its fixed-point basin.

The conjecture is supported by finite computation and exact structural equivalence.

It remains an unresolved global mathematical statement.

## 66. Equivalence of the Base and Scaled Conjectures

**Theorem 4 — Global convergence equivalence.**

For every fixed nonnegative scaling exponent, the scaled reaching conjecture holds if and only if the base reaching-one conjecture holds.

By the all-iterate identity,

$$
T_r^j(4^r k)=4^r T^j(k)
$$

Consequently,

$$
T_r^j(4^r k)=4^r
$$

if and only if

$$
T^j(k)=1
$$

Therefore,

$$
\boxed{\text{Base convergence}\iff\text{Scaled convergence}}
$$

A proof of the base conjecture would simultaneously establish the scaled conjecture for every nonnegative integer r.

Conversely, a proof of the scaled conjecture for any single fixed scaling exponent would establish the base conjecture.

The scaling family introduces no independent global convergence problem.

## 67. Propagation of Hypothetical Counterexamples

Suppose a base trajectory never reaches one.

Its scaled copy never reaches the corresponding scaled fixed point.

Suppose an additional base periodic orbit exists.

Its scaled copy exists in every corresponding scaled domain with the same minimal period.

Suppose an unbounded base trajectory exists.

Multiplication by a fixed positive scaling factor preserves unboundedness.

Consequently, hypothetical base counterexamples propagate throughout the entire scaled family.

Scaling neither removes nor resolves the open global difficulties of the base system.

## 68. Interpretation of Computational Evidence

Three logically distinct levels must be maintained.

### Finite computational evidence

The earlier production computation reports reaching one for every positive starting value through one billion.

### Exact mathematical theorem

The conjugacy theorem proves that every scaled system is dynamically equivalent to the base system.

### Open global conjecture

The universal reaching-one property for all positive integers remains unresolved.

The exact scaling theorem transfers established base behavior.

It does not independently establish unknown infinite base behavior.

The absence of counterexamples in a finite interval is substantial computational evidence but is not a universal proof.

## 69. Python Reference Implementation

The following standalone implementation provides an arbitrary-precision reference model.

It supports the base map, scaled maps, trajectory statistics, and cycle detection.

    def base_step(n):
        if not isinstance(n, int) or n < 1:
            raise ValueError("Positive integer required")

        residue = n % 3

        if residue == 0:
            return n // 3

        if residue == 1:
            return (4*n - 1) // 3

        return (4*n + 1) // 3


    def scale(r):
        if not isinstance(r, int) or r < 0:
            raise ValueError(
                "Nonnegative integer exponent required"
            )

        return 4**r


    def admissible(n, r=0):
        q = scale(r)

        return (
            isinstance(n, int)
            and n > 0
            and n % q == 0
        )


    def scaled_step(n, r=0):
        if not admissible(n, r):
            raise ValueError(
                "State outside scaled domain"
            )

        q = scale(r)
        residue = n % 3

        if residue == 0:
            result = n // 3

        elif residue == 1:
            result = (4*n - q) // 3

        else:
            result = (4*n + q) // 3

        assert admissible(result, r)

        return result


    def normalized_step(n, r=0):
        if not admissible(n, r):
            raise ValueError(
                "State outside scaled domain"
            )

        q = scale(r)

        return q * base_step(n // q)


    def orbit_statistics(start, r=0, cap=10**6):
        if not admissible(start, r):
            raise ValueError(
                "State outside scaled domain"
            )

        target = scale(r)

        n = start
        path = [n]
        seen = {n}

        branches = []

        first_descent = None
        first_lower = None

        for j in range(cap + 1):

            if n == target:
                peak = max(path)

                return {
                    "status": "captured",
                    "start": start,
                    "target": target,
                    "stopping_time": j,
                    "peak": peak,
                    "peak_step": path.index(peak),
                    "orbit": path,
                    "branches": branches,
                    "first_descent": first_descent,
                    "first_lower": first_lower,
                }

            if j == cap:
                break

            branches.append(n % 3)

            n = scaled_step(n, r)
            path.append(n)

            if first_descent is None and n < start:
                first_descent = j + 1
                first_lower = n

            if n in seen and n != target:
                return {
                    "status": "additional_cycle",
                    "orbit": path,
                }

            seen.add(n)

        return {
            "status": "step_limit",
            "orbit": path,
        }

The implementation uses Python arbitrary-precision integers.

It is intended for mathematical reference and finite consistency testing rather than billion-scale production performance.

## 70. Python Inverse-Branch Implementation

The following functions may be appended to the reference implementation.

    def base_predecessors(z):
        if not isinstance(z, int) or z < 1:
            raise ValueError(
                "Positive target required"
            )

        result = [3*z]

        if z % 4 == 1:
            result.append((3*z + 1) // 4)

        if z % 4 == 3:
            result.append((3*z - 1) // 4)

        for k in result:
            assert base_step(k) == z

        return sorted(result)


    def scaled_predecessors(w, r=0):
        if not admissible(w, r):
            raise ValueError(
                "Target outside scaled domain"
            )

        q = scale(r)
        z = w // q

        result = [
            q*k for k in base_predecessors(z)
        ]

        for n in result:
            assert scaled_step(n, r) == w

        return result

The implementation uses the normalized target to classify the inverse branches.

Every generated predecessor is checked against the corresponding forward map.

## 71. Independent Conjugacy Consistency Verifier

The following functions provide finite checks of the exact algebraic identities.

    def verify_conjugacy(
        max_r=5,
        limit=1000,
        iterations=20
    ):
        for r in range(max_r + 1):

            q = scale(r)

            for k in range(1, limit + 1):

                n = q*k

                assert n % 3 == k % 3

                assert (
                    scaled_step(n, r)
                    == q*base_step(k)
                )

                assert (
                    scaled_step(n, r)
                    == normalized_step(n, r)
                )

                u = k
                v = n

                for _ in range(iterations):

                    u = base_step(u)
                    v = scaled_step(v, r)

                    assert v == q*u

        print("Conjugacy checks passed")


    def verify_constant_relation(
        max_r=5,
        limit=1000
    ):
        for r in range(max_r + 1):

            q = scale(r)
            delta = (q - 1) // 3

            for k in range(1, limit + 1):

                difference = (
                    base_step(q*k)
                    - scaled_step(q*k, r)
                )

                if k % 3 == 0:
                    expected = 0

                elif k % 3 == 1:
                    expected = delta

                else:
                    expected = -delta

                assert difference == expected

        print("Constant-term checks passed")


    def verify_fixed_points(max_r=10):

        for r in range(max_r + 1):

            q = scale(r)

            assert scaled_step(q, r) == q

        print("Fixed-point checks passed")


    def verify_inverse_branches(
        max_r=5,
        limit=1000
    ):
        for r in range(max_r + 1):

            q = scale(r)

            for z in range(1, limit + 1):

                expected = [
                    q*k
                    for k in base_predecessors(z)
                ]

                assert (
                    scaled_predecessors(q*z, r)
                    == expected
                )

        print("Inverse-branch checks passed")

These finite tests are intended to validate the reference implementation.

The algebraic proof itself does not depend on their execution.

## 72. Verification of Orbit-Statistic Invariance

The following additional verifier compares complete matched trajectories.

    def verify_statistics(
        max_r=4,
        limit=1000
    ):
        for k in range(1, limit + 1):

            base = orbit_statistics(k)

            assert base["status"] == "captured"

            for r in range(max_r + 1):

                q = scale(r)

                other = orbit_statistics(q*k, r)

                assert other["status"] == "captured"

                assert (
                    other["stopping_time"]
                    == base["stopping_time"]
                )

                assert (
                    other["peak"]
                    == q*base["peak"]
                )

                assert (
                    other["peak_step"]
                    == base["peak_step"]
                )

                assert (
                    other["branches"]
                    == base["branches"]
                )

                assert other["orbit"] == [
                    q*z for z in base["orbit"]
                ]

                assert (
                    other["first_descent"]
                    == base["first_descent"]
                )

                if base["first_lower"] is None:

                    assert other["first_lower"] is None

                else:

                    assert (
                        other["first_lower"]
                        == q*base["first_lower"]
                    )

        print("Orbit-statistic checks passed")

The verifier distinguishes iteration-based invariants from quantities that scale with the state space.

## 73. Reproduction of the Published Record Trajectories

The following function checks the two principal record trajectories.

    def verify_record_trajectories(max_r=5):

        records = [
            (
                972526420,
                540,
                18094445548713,
            ),
            (
                918487522,
                333,
                193592042138992737,
            ),
        ]

        for r in range(max_r + 1):

            q = scale(r)

            for k, expected_time, expected_peak in records:

                result = orbit_statistics(q*k, r)

                assert result["status"] == "captured"

                assert (
                    result["stopping_time"]
                    == expected_time
                )

                assert (
                    result["peak"]
                    == q*expected_peak
                )

                print(
                    "r =", r,
                    "start =", q*k,
                    "steps =", result["stopping_time"],
                    "peak =", result["peak"],
                )

        print("Record trajectory checks passed")

The two principal published record trajectories were independently evaluated using the stated base arithmetic rule.

The stopping-time record holder reaches one after 540 iterations.

The maximum-peak record holder reaches one after 333 iterations and attains the reported maximum intermediate value.

These individual trajectory checks do not independently reproduce the exhaustive one-billion-start computation.

## 74. Running the Reference Verifier

Save the preceding Python functions in a single file, for example:

    verify_4r_scaled_family.py

Append the following entry point.

    if __name__ == "__main__":

        verify_conjugacy()

        verify_constant_relation()

        verify_fixed_points()

        verify_inverse_branches()

        verify_statistics()

        verify_record_trajectories()

Run the script using Python 3.

    python3 verify_4r_scaled_family.py

No external Python libraries are required.

The verifier uses exact integer arithmetic.

The suggested filename is illustrative and does not imply that a file with this name is already present in the original research archive.

## 75. Machine-Readable Research Summary

The following JSON example summarizes the central definitions and computational records.

    {
      "research_author": "Farhad Banazadeh",
      "related_oeis": "A085023",
      "oeis_role": "contributor",
      "original_oeis_authorship_claimed": false,
      "publication_doi": "10.5281/zenodo.22228200",
      "base_computation_doi": "10.5281/zenodo.22195651",
      "related_note_doi": "10.5281/zenodo.22195652",
      "base_domain": "positive integers",
      "base_map": {
        "0_mod_3": "n/3",
        "1_mod_3": "(4*n-1)/3",
        "2_mod_3": "(4*n+1)/3"
      },
      "scaling_factor": "4^r",
      "parameter_domain": "nonnegative integers",
      "scaled_domain": "4^r times positive integers",
      "scaled_map": {
        "0_mod_3": "n/3",
        "1_mod_3": "(4*n-4^r)/3",
        "2_mod_3": "(4*n+4^r)/3"
      },
      "conjugacy": "T_r(4^r*k) = 4^r*T(k)",
      "base_inclusive_cutoff": 1000000000,
      "verified_starts": 1000000000,
      "reported_counterexamples": 0,
      "base_attractor": 1,
      "scaled_attractor": "4^r",
      "maximum_stopping_time": 540,
      "stopping_time_record_start": 972526420,
      "maximum_intermediate_value": 193592042138992737,
      "peak_record_start": 918487522,
      "peak_record_stopping_time": 333,
      "scaled_verification_type": "algebraic transfer",
      "global_convergence": "open"
    }

This JSON is a repository documentation example.

It is not represented as a verbatim copy of an archived data file.

## 76. Computational Reproducibility and Research Materials

The research publications identify the original computational materials as publicly available through GitHub and Zenodo.

The documented research resources include:

| Resource | Purpose |
|---|---|
| Original computational article | Finite verification methodology and results |
| Scientific PDF | Mathematical research documentation |
| LaTeX source | Reproduction of the manuscript |
| Data and code archive | Computational reproducibility |
| Related scaled-family note | Earlier structural development |
| Present scaled-family article | Exact conjugacy and constant-term analysis |
| Python reference implementation | Supplementary consistency testing |
| OEIS entry A085023 | Related sequence and contribution history |

### Original computational publication

https://doi.org/10.5281/zenodo.22195651

### Related scaled-family note

https://doi.org/10.5281/zenodo.22195652

### Present research publication

https://doi.org/10.5281/zenodo.22228200

### Research repository

https://github.com/FarhadBanazadeh/sequence-computations

The supplementary Python examples in this README are reference implementations.

They should not be confused with the original production computation unless explicitly identified as such.

## 77. Arithmetic Precision and Implementation Limitations

The mathematical scaling theorem applies to arbitrarily large finite nonnegative scaling exponents.

Computer implementations using fixed-width integer types have finite representable ranges.

Multiplication by powers of four can cause scaled state values to exceed those ranges.

For example, the inherited maximum intermediate value at scaling level four exceeds the maximum representable unsigned 64-bit integer.

Therefore, practical implementations may require:

- Arbitrary-precision integer arithmetic.
- Explicit overflow protection.
- Normalized base-state computations.
- Exact multiplication of final state-space statistics.
- Separation of iteration counts from absolute numerical magnitudes.

Python arbitrary-precision integers are suitable for finite reference checks.

The limitations of a particular computer integer type do not restrict the mathematical conjugacy theorem.

## 78. Mathematical Status and Logical Classification

| Mathematical statement | Status |
|---|---|
| Base map definition | Exact |
| Base arithmetic closure | Proved |
| Positive fixed-point uniqueness | Elementary consequence |
| Scaled domain definition | Exact |
| Residue preservation modulo 3 | Proved |
| Scaling bijection | Proved |
| Explicit scaled branch formulas | Proved |
| Scaled arithmetic closure | Proved |
| One-step algebraic conjugacy | Proved |
| All-iterate conjugacy | Proved |
| Complete orbit correspondence | Proved |
| Cycle correspondence | Proved |
| Minimal period preservation | Proved |
| Scaled fixed-point existence | Proved |
| Scaled fixed-point uniqueness | Consequence of conjugacy |
| Terminal stopping-time invariance | Proved |
| First-descent invariance | Derived consequence |
| First-lower value scaling | Derived consequence |
| Maximum intermediate-value scaling | Proved |
| Normalized orbit-profile invariance | Derived consequence |
| Peak iteration preservation | Derived consequence |
| Constant-term discrepancy | Proved |
| Unscaled lattice noninvariance | Proved |
| Inverse-branch correspondence | Derived consequence |
| Basin correspondence | Derived consequence |
| Generalization to q congruent to 1 modulo 3 | Established algebraically |
| Base verification through 10⁹ | Published computational result |
| Scaled finite verification | Exact algebraic transfer |
| Individual record trajectory checks | Independently evaluated |
| Related OEIS sequence | A085023 |
| Researcher's OEIS role | Contributor |
| Global conjecture equivalence | Proved |
| Universal reaching-one property | Open |
| Global absence of additional cycles | Open |
| Global absence of unbounded trajectories | Open |

This classification separates original computational evidence, exact mathematical results, additional elementary consequences, and unresolved conjectures.

## 79. Future Research Directions

The present research suggests several directions for further investigation.

### Global convergence

Develop deterministic arguments establishing whether every positive base state eventually reaches one.

### Periodic-orbit exclusion

Investigate whether additional positive periodic orbits can be excluded through arithmetic or Diophantine methods.

### Extended computational verification

Increase the verified base interval while preserving reproducible computational methodology and reliable arithmetic precision.

### General scaling factors

Investigate the broader family indexed by positive integers congruent to one modulo three.

### Unscaled lattice departure

Study trajectories generated when the original map is applied directly to multiples of powers of four.

### Inverse-tree structure

Investigate the arithmetic organization and growth of the inverse structure rooted at the fixed point.

### Formal verification

Develop machine-checkable formalizations of arithmetic closure, exact conjugacy, cycle preservation, and finite transfer theorems.

These directions are prospective research questions rather than established global results.

## 80. Conclusion

This research combines an extended computational investigation of a ternary Collatz-type map with an exact structural analysis of its infinite scaled family.

The associated arithmetic dynamics are related to the existing OEIS sequence [A085023](https://oeis.org/A085023), to which Farhad Banazadeh has contributed.

The base arithmetic map acts on all positive integers through three residue-dependent branches.

For every nonnegative integer r, the scaled domain is

$$
D_r=4^r\mathbb{N}
$$

The central mathematical theorem establishes the exact conjugacy

$$
\boxed{T_r=S_r\circ T\circ S_r^{-1}}
$$

where

$$
S_r(k)=4^r k
$$

The complete iterate identity is

$$
\boxed{T_r^j(4^r k)=4^r T^j(k)}
$$

Consequently, every scaled trajectory is an exact numerical copy of its corresponding base trajectory.

The residue sequence, branch sequence, minimal cycle period, and stopping time are preserved.

Absolute state values and maximum intermediate values are multiplied by the scaling factor.

The unique positive fixed point of the base map is one.

Its scaled counterpart is

$$
\boxed{4^r}
$$

The original exhaustive verification through

$$
10^9
$$

positive starting values transfers exactly to every corresponding finite scaled domain.

The inherited maximum stopping time remains

$$
540
$$

The inherited maximum intermediate value becomes

$$
4^r\cdot193{,}592{,}042{,}138{,}992{,}737
$$

The research also establishes the exact discrepancy between the original unscaled map and the induced scaled map.

The discrepancy magnitude is

$$
\frac{4^r-1}{3}
$$

This explains why the original map does not preserve the scaled arithmetic lattice, whereas the conjugate scaled map does.

The global reaching-one conjecture remains open.

The corresponding global reaching-4ʳ conjecture is exactly equivalent to the base conjecture.

A proof of the base conjecture would simultaneously establish the convergence of every member of the infinite scaled family.

The scaling construction therefore represents an exact arithmetic symmetry rather than an independent source of dynamical complexity.

## 81. Citation

If this research is used in mathematical, computational, or academic work, please cite the corresponding research publication.

Banazadeh, Farhad (2026). *A Ternary (4k ± 1)/3 Collatz-Type Map and Its (4n ± 4ʳ)/3 Scaled Family*. Zenodo.

- **DOI:** [10.5281/zenodo.22228200](https://doi.org/10.5281/zenodo.22228200)
- **Earlier computational publication:** [10.5281/zenodo.22195651](https://doi.org/10.5281/zenodo.22195651)
- **Related scaled-family note:** [10.5281/zenodo.22195652](https://doi.org/10.5281/zenodo.22195652)
- **Related OEIS sequence:** [A085023](https://oeis.org/A085023)

### BibTeX — Present research publication

    @misc{Banazadeh2026Ternary4rScaled,
      author = {Banazadeh, Farhad},
      title = {A Ternary {$(4k \pm 1)/3$}
               Collatz-Type Map and Its
               {$(4n \pm 4^r)/3$} Scaled Family},
      year = {2026},
      month = sep,
      publisher = {Zenodo},
      doi = {10.5281/zenodo.22228200},
      url = {https://zenodo.org/records/22228200},
      note = {Related OEIS sequence A085023;
              author is an OEIS contributor}
    }

### BibTeX — Earlier computational publication

    @misc{Banazadeh2026Ternary4kVerification,
      author = {Banazadeh, Farhad},
      title = {A Ternary {$(4k \pm 1)/3$}
               Collatz-Type Map:
               Computational Verification
               up to {$10^9$}},
      year = {2026},
      publisher = {Zenodo},
      doi = {10.5281/zenodo.22195651},
      url = {https://zenodo.org/records/22195651}
    }

### BibTeX — Related OEIS sequence

    @misc{OEISA085023,
      author = {{OEIS Foundation Inc.}},
      title = {The On-Line Encyclopedia of
               Integer Sequences, Sequence A085023},
      url = {https://oeis.org/A085023},
      note = {See the official sequence entry
              for original authorship and
              contributor attribution}
    }

The citation of the present research article must not be interpreted as a claim of original authorship of OEIS sequence A085023.

## 82. References

1. Banazadeh, F. (2026). *A Ternary (4k ± 1)/3 Collatz-Type Map: Computational Verification up to 10⁹*. Zenodo. [DOI: 10.5281/zenodo.22195651](https://doi.org/10.5281/zenodo.22195651).

2. Banazadeh, F. (2026). *A Ternary Collatz-Type Map and a Scaled Conjugate Family*. Zenodo. [DOI: 10.5281/zenodo.22195652](https://doi.org/10.5281/zenodo.22195652).

3. Banazadeh, F. (2026). *A Ternary (4k ± 1)/3 Collatz-Type Map and Its (4n ± 4ʳ)/3 Scaled Family*. Zenodo. [DOI: 10.5281/zenodo.22228200](https://doi.org/10.5281/zenodo.22228200).

4. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *The American Mathematical Monthly*, 92(1), 3–23. [DOI: 10.2307/2322189](https://doi.org/10.2307/2322189).

5. OEIS Foundation Inc. *The On-Line Encyclopedia of Integer Sequences*. Sequence [A085023](https://oeis.org/A085023). Original authorship and contributor attribution are documented in the official entry.

6. Banazadeh, F. Research repository: [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations).

## 83. Researcher Profiles and Resources

**Research paper author:** Farhad Banazadeh

**Affiliation:** Independent Researcher

**Related OEIS role:** Contributor to A085023

- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)
- **DataCite Commons:** [Researcher profile](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- **Present publication:** [Zenodo 22228200](https://zenodo.org/records/22228200)
- **Present DOI:** [10.5281/zenodo.22228200](https://doi.org/10.5281/zenodo.22228200)
- **Earlier computational publication:** [Zenodo 22195651](https://zenodo.org/records/22195651)
- **Related scaled-family note:** [Zenodo 22195652](https://zenodo.org/records/22195652)
- **Related OEIS entry:** [A085023](https://oeis.org/A085023)
- **OEIS contribution history:** [A085023/internal](https://oeis.org/A085023/internal)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)

## 84. Acknowledgment and Attribution

The author acknowledges the existing OEIS sequence A085023 and the work of its original author and subsequent contributors.

The present research represents an extended computational and mathematical investigation of the associated arithmetic dynamics.

The author's contributions concern computational verification, structural analysis, exact scaling conjugacy, and the mathematical development documented in the cited research publications.

No claim of original authorship of OEIS sequence A085023 is made.

Original sequence attribution remains with the respective authors and contributors documented by the OEIS Foundation.

## 85. Keywords

OEIS A085023, OEIS contributor, existing integer sequences, computational extension, ternary Collatz-type maps, generalized Collatz problem, Syracuse algorithm, 4k ± 1 arithmetic map, division by three, multiplication by four, positive integers, modular arithmetic, residue classes modulo three, ternary arithmetic dynamics, affine branches, additive corrections, arithmetic closure, powers of four, 4ʳ-scaled family, infinite arithmetic families, scaled arithmetic domains, invariant lattices, scaling bijection, exact algebraic conjugacy, scale isomorphism, dynamical equivalence, all-iterate conjugacy, orbit correspondence, cycle preservation, minimal period invariance, unique positive fixed point, scaled fixed-point attractor, reaching-one conjecture, reaching-4ʳ conjecture, terminal stopping time, first-descent stopping time, stopping-time invariance, first-lower values, maximum intermediate values, normalized orbit profiles, peak/start ratios, branch-sequence invariance, constant-term discrepancy, lattice noninvariance, inverse branches, inverse trees, predecessor sets, basin transport, directed functional graph isomorphism, generalized scaling factors, finite computational verification, one billion starting values, 10⁹ verification, inherited computational records, finite verification transfer, arbitrary-precision arithmetic, reproducible computational mathematics, arithmetic dynamics, discrete dynamical systems, computational number theory, global convergence equivalence, open mathematical conjectures.

---

Research article and extended computational investigation by Farhad Banazadeh.

Related OEIS sequence A085023 — contribution and extension, not original sequence authorship.

**Ternary arithmetic dynamics • OEIS A085023 contributor • 4ʳ-scaled family • Exact algebraic conjugacy • Unique positive fixed point • Exact cycle preservation • Constant-term discrepancy • Stopping-time invariance • Verification through 1,000,000,000 starting values • Maximum stopping time 540 • Global convergence remains open**
