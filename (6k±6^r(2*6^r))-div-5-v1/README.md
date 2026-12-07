
# A 6ʳ-Scaled Family of the Reduced (6k ± {1, 2})/5 Collatz-Type Map with Three Observed Attractors — V1

[![Research](https://img.shields.io/badge/Research-Number%20Theory-purple)](https://doi.org/10.5281/zenodo.22809470)
[![Verification](https://img.shields.io/badge/Inherited%20Verification-10%5E11-green)](https://doi.org/10.5281/zenodo.22786203)
[![Arithmetic](https://img.shields.io/badge/Arithmetic-5--Adic-blue)](https://doi.org/10.5281/zenodo.22809470)
[![Conjugacy](https://img.shields.io/badge/Conjugacy-Exact-brightgreen)](https://doi.org/10.5281/zenodo.22809470)
[![Attractors](https://img.shields.io/badge/Observed%20Attractors-3-orange)](https://doi.org/10.5281/zenodo.22809470)
[![Scaling](https://img.shields.io/badge/Scaling-6%5Er-purple)](https://doi.org/10.5281/zenodo.22809470)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22809470.svg)](https://doi.org/10.5281/zenodo.22809470)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39?logo=orcid)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-181717?logo=github)](https://github.com/FarhadBanazadeh)

## Publication

**A 6ʳ-Scaled Family of the Reduced 6k ± {1, 2}/5 Collatz-Type Map with Three Observed Attractors**

*Exact Algebraic Conjugacy, Three-Attractor Transport, Orbit-Statistic Invariance, and Transfer of the 10¹¹ Finite Verification*

- **Author:** [Farhad Banazadeh](https://orcid.org/0009-0004-7023-0298)
- **Affiliation:** Independent Researcher
- **Manuscript date:** September 17, 2026
- **Version:** V1
- **Research field:** Number Theory and Discrete Dynamical Systems
- **Zenodo record:** [22809470](https://zenodo.org/records/22809470)
- **DOI:** [10.5281/zenodo.22809470](https://doi.org/10.5281/zenodo.22809470)
- **Related base OEIS entry:** [A400182](https://oeis.org/A400182)
- **Base publication:** [10.5281/zenodo.22786203](https://doi.org/10.5281/zenodo.22786203)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Published manuscript:** [PDF](Farhad_Banazadeh_Zenodo22809470_6r_Scaled_6k_pm_1_2_over5_Collatz_Type_Map.pdf)

## 1. Research Overview

This research develops an infinite scaled family of the reduced residue-dependent Collatz-type map

```math
\frac{6k\pm\{1,2\}}{5}.
```

The base system operates on positive integers not divisible by 5.

Its four residue-dependent affine branches are followed by complete removal of every factor of 5.

The base finite computation identified three observed attractors:

- Fixed point 1.
- Fixed point 2.
- A periodic orbit of minimal length 9.

The present work establishes that simultaneous scaling of the arithmetic domain and all four affine correction constants by a nonnegative integer power of 6 produces an exactly conjugate dynamical system.

The principal contributions include:

- Definition of an infinite scaled arithmetic family.
- Preservation of residue-dependent branch selection.
- Exact affine factorization.
- Complete 5-adic valuation invariance.
- Exact one-step algebraic conjugacy.
- Exact correspondence of all iterates.
- Transport of both fixed points.
- Transport of the observed 9-cycle.
- Preservation of minimal cycle periods.
- Preservation of valuation sequences.
- Preservation of attractor-entry stopping times.
- Preservation of accumulated prime-adic reductions.
- Exact transport of basin membership.
- Scaling of absolute trajectory peaks.
- Invariance of normalized orbit geometry.
- Exact correspondence of periodic-orbit Diophantine equations.
- Inheritance of the base residue-density model.
- Transfer of exhaustive finite verification through 10¹¹.
- Transfer of 80,000,000,000 verified starting states to every scale.
- Equivalence of the global three-attractor convergence conjectures.

The scaling parameter creates an infinite family of arithmetic realizations of the same normalized dynamical system.

The inherited finite computation is not an independent computational scan at each scale.

Universal convergence remains an open global question.

## 2. Definition of the Base Arithmetic Domain

Define the base reduced state space by

```math
D=\{y\in\mathbb{Z}_{>0}:5\nmid y\}.
```

Equivalently, the admissible residue classes are

```math
y\equiv1,2,3,4\pmod{5}.
```

The first admissible states are

```math
1,2,3,4,6,7,8,9,11,12,13,14,16,17,18,19,\ldots
```

The natural density of the base domain is

```math
\frac45.
```

Unlike some other reduced Collatz-type systems, this domain does not exclude multiples of 2 or 3.

The only excluded positive integers are multiples of 5.

This arithmetic restriction is essential to the definition of the reduced map.

## 3. Residue-Dependent Correction Function

For every admissible state y, define the correction function c(y) according to its residue modulo 5.

| Residue modulo 5 | Correction c(y) | Affine numerator |
|---:|---:|---|
| 1 | −1 | 6y − 1 |
| 2 | −2 | 6y − 2 |
| 3 | +2 | 6y + 2 |
| 4 | +1 | 6y + 1 |

The correction function takes values in

```math
c(y)\in\{-2,-1,1,2\}.
```

Define the base affine numerator by

```math
M_0(y)=6y+c(y).
```

Since

```math
6\equiv1\pmod{5},
```

the correction rule guarantees

```math
M_0(y)\equiv0\pmod{5}.
```

Thus every admissible affine numerator is divisible by 5.

The correction function is completely determined by the current residue class.

## 4. Complete 5-Adic Reduction

For a positive integer m, define the 5-adic valuation by

```math
\nu_5(m)=\max\{a\geq0:5^a\mid m\}.
```

Define the complete reduction operator by

```math
R_5(m)=\frac{m}{5^{\nu_5(m)}}.
```

The base reduced map is

```math
\boxed{T_0(y)=\frac{6y+c(y)}{5^{\nu_5(6y+c(y))}}}
```

Equivalently,

```math
T_0(y)=R_5(M_0(y)).
```

The computational form first divides the affine numerator by 5 and then removes every remaining factor of 5.

The complete valuation includes the mandatory initial factor of 5.

Every reduced iteration consists of:

1. Determining the residue modulo 5.
2. Selecting the corresponding correction.
3. Forming the affine numerator.
4. Removing every factor of 5.
5. Returning the resulting reduced state.

## 5. Arithmetic Closure of the Base Map

**Proposition — Closure.**

For every admissible state y,

```math
\nu_5(M_0(y))\geq1.
```

After complete reduction,

```math
5\nmid T_0(y).
```

Consequently,

```math
\boxed{T_0(D)\subseteq D}
```

**Proof.**

The correction function guarantees that the affine numerator is a positive multiple of 5.

Removing all factors of 5 leaves a positive integer not divisible by 5.

Therefore, the reduced output belongs to the original domain.

Every subsequent iterate remains admissible.

This establishes a closed deterministic arithmetic dynamical system.

## 6. Elementary Base-Map Examples

The following examples illustrate the four branches and complete reduction.

| Starting state | Correction | Affine numerator | 5-adic valuation | Reduced output |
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

For example,

```math
6\cdot8+2=50=5^2\cdot2.
```

Therefore,

```math
T_0(8)=2.
```

Similarly,

```math
6\cdot4+1=25=5^2.
```

Hence,

```math
T_0(4)=1.
```

These examples demonstrate how stronger 5-adic reductions can produce substantial contractions.

## 7. The Two Base Fixed Points

The smallest two admissible states are exact fixed points.

For the first state,

```math
T_0(1)=\frac{6-1}{5}=1.
```

For the second state,

```math
T_0(2)=\frac{12-2}{5}=2.
```

Consequently,

```math
\boxed{T_0(1)=1,\qquad T_0(2)=2}
```

An elementary consequence of the map definition establishes that these are the only fixed points.

Suppose

```math
T_0(y)=y.
```

Then, for some positive integer a,

```math
6y+c(y)=5^ay.
```

Rearranging gives

```math
(5^a-6)y=c(y).
```

Since the absolute value of the correction is at most 2, the positive integer y must divide either 1 or 2.

Therefore,

```math
y\in\{1,2\}.
```

Both candidates are fixed points.

Hence,

```math
\boxed{T_0(y)=y\iff y\in\{1,2\}}
```

Fixed-point uniqueness within this two-element set does not exclude periodic orbits of greater length.

## 8. The Observed Base 9-Cycle

The third observed attractor is the periodic orbit

```math
22\to26\to31\to37\to44\to53\to64\to77\to92\to22.
```

Define its state set by

```math
C=\{22,26,31,37,44,53,64,77,92\}.
```

The exact cycle transitions are:

| Current state | Correction | Affine numerator | 5-adic valuation | Next state |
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

The complete valuation word is

```math
(1,1,1,1,1,1,1,1,2).
```

The accumulated valuation over one complete period is

```math
A=10.
```

All nine cycle states are distinct.

Therefore, the minimal cycle period is exactly 9.

The base system has three observed attractors, consisting of two fixed points and one 9-cycle.

The global absence of additional longer cycles remains unproved.

## 9. Definition of the Infinite Scaled Family

Let the scale parameter satisfy

```math
r\in\mathbb{Z}_{\geq0}.
```

Define the scaling factor by

```math
s_r=6^r.
```

The corresponding scaled arithmetic domain is

```math
\boxed{D_r=6^rD}
```

Equivalently,

```math
D_r=\{6^ry:y\in D\}.
```

Another equivalent description is

```math
D_r=\{x\in\mathbb{Z}_{>0}:6^r\mid x,\ 5\nmid x\}.
```

Every scaled state has a unique representation

```math
x=6^ry,\qquad y\in D.
```

Selected scale levels are:

| Scale parameter r | Scaling factor | Arithmetic domain |
|---:|---:|---|
| 0 | 1 | D |
| 1 | 6 | 6D |
| 2 | 36 | 36D |
| 3 | 216 | 216D |
| 4 | 1,296 | 1,296D |
| 5 | 7,776 | 7,776D |
| 6 | 46,656 | 46,656D |

The case r = 0 recovers the original base map.

The scaling parameter is unrestricted among nonnegative integers.

## 10. The Four Scaled Affine Branches

Define the scaled affine numerator by

```math
\boxed{M_r(x)=6x+6^rc(x)}
```

The four scaled branches are:

| Residue modulo 5 | Correction | Scaled affine numerator |
|---:|---:|---|
| 1 | −1 | 6x − 6ʳ |
| 2 | −2 | 6x − 2·6ʳ |
| 3 | +2 | 6x + 2·6ʳ |
| 4 | +1 | 6x + 6ʳ |

The corresponding initial quotient is

```math
G_r(x)=\frac{6x+6^rc(x)}{5}.
```

The complete reduced map is

```math
\boxed{T_r(x)=\frac{M_r(x)}{5^{\nu_5(M_r(x))}}}
```

Equivalently,

```math
T_r(x)=R_5(G_r(x)).
```

The complete scaled family can be described symbolically as

```math
\frac{6x\pm6^r\{1,2\}}{5}
```

followed by complete removal of all remaining factors of 5.

The residue-dependent branch rule remains unchanged.

## 11. Preservation of Residue Classes

The fundamental modular identity is

```math
6\equiv1\pmod{5}.
```

Therefore, for every nonnegative integer r,

```math
\boxed{6^r\equiv1\pmod{5}}
```

For corresponding states,

```math
x=6^ry.
```

Consequently,

```math
x\equiv y\pmod{5}.
```

Since the correction depends only on the residue modulo 5,

```math
\boxed{c(6^ry)=c(y)}
```

This identity establishes exact preservation of affine branch selection.

The scaled system does not introduce a new residue-selection mechanism.

Every corresponding base and scaled state selects the same correction coefficient.

## 12. Exact Affine Scaling Lemma

**Lemma — Affine scaling.**

For every nonnegative integer r and every admissible base state y,

```math
\boxed{M_r(6^ry)=6^rM_0(y)}
```

**Proof.**

By the definition of the scaled numerator,

```math
M_r(6^ry)=6(6^ry)+6^rc(6^ry).
```

Residue preservation gives

```math
c(6^ry)=c(y).
```

Hence,

```math
M_r(6^ry)=6^r(6y+c(y)).
```

By the definition of the base numerator,

```math
M_r(6^ry)=6^rM_0(y).
```

This proves exact affine factorization.

The identity is algebraic and holds at every scale.

It does not depend on computational verification.

## 13. Complete 5-Adic Valuation Invariance

**Lemma — Valuation invariance.**

For every nonzero integer m and every nonnegative integer r,

```math
\boxed{\nu_5(6^rm)=\nu_5(m)}
```

The reason is

```math
\gcd(6^r,5)=1.
```

The scaling factor introduces no additional factor of 5.

Combining this property with affine factorization gives

```math
\nu_5(M_r(6^ry))=\nu_5(6^rM_0(y)).
```

Therefore,

```math
\boxed{\nu_5(M_r(6^ry))=\nu_5(M_0(y))}
```

Corresponding base and scaled iterations remove exactly the same power of 5.

This is an exact arithmetic invariance, not a statistical approximation.

## 14. Exact One-Step Algebraic Conjugacy

Define the scaling bijection

```math
\Phi_r:D\to D_r,\qquad \Phi_r(y)=6^ry.
```

Its inverse is

```math
\Phi_r^{-1}(x)=\frac{x}{6^r}.
```

**Theorem — One-step conjugacy.**

For every nonnegative integer r and every admissible base state y,

```math
\boxed{T_r(6^ry)=6^rT_0(y)}
```

**Proof.**

By definition,

```math
T_r(6^ry)=\frac{M_r(6^ry)}{5^{\nu_5(M_r(6^ry))}}.
```

Using affine factorization and valuation invariance,

```math
T_r(6^ry)=\frac{6^rM_0(y)}{5^{\nu_5(M_0(y))}}.
```

Extracting the scaling factor gives

```math
T_r(6^ry)=6^r\frac{M_0(y)}{5^{\nu_5(M_0(y))}}.
```

Consequently,

```math
T_r(6^ry)=6^rT_0(y).
```

The equivalent functional identity is

```math
\boxed{T_r\circ\Phi_r=\Phi_r\circ T_0}
```

Thus,

```math
T_r=\Phi_r\circ T_0\circ\Phi_r^{-1}.
```

This is the central theorem of the scaled-family construction.

It also establishes closure of the scaled map:

```math
T_r(D_r)\subseteq D_r.
```

## 15. Exact Conjugacy of All Iterates

**Theorem — All-iterate correspondence.**

For every nonnegative iteration index j,

```math
\boxed{T_r^j(6^ry)=6^rT_0^j(y)}
```

**Proof.**

For j = 0, the identity follows immediately from the definition of scaling.

Assume that

```math
T_r^j(6^ry)=6^rT_0^j(y).
```

Applying the one-step conjugacy theorem gives

```math
T_r^{j+1}(6^ry)=T_r(6^rT_0^j(y)).
```

Therefore,

```math
T_r^{j+1}(6^ry)=6^rT_0^{j+1}(y).
```

The result follows by induction.

Every complete scaled trajectory is exactly the corresponding base trajectory multiplied by the constant factor 6ʳ.

No approximation or asymptotic argument is required.

## 16. Functional-Graph Isomorphism

The base functional graph has vertex set D and directed edges

```math
y\to T_0(y).
```

The scaled functional graph has vertex set D_r and directed edges

```math
x\to T_r(x).
```

The scaling bijection preserves every directed edge.

In particular,

```math
T_r(\Phi_r(y))=\Phi_r(T_0(y)).
```

Consequently, the two functional graphs are isomorphic.

The following structures correspond bijectively:

- Individual states.
- Directed edges.
- Forward trajectories.
- Fixed points.
- Periodic orbits.
- Minimal cycle periods.
- Preperiodic trajectories.
- Attractor basins.
- Predecessor structures.
- Transient lengths.

The absolute numerical labels change, but the directed dynamical structure remains identical.

This is stronger than similarity of statistical behavior.

It is exact dynamical equivalence.

## 17. Transport of the Two Fixed Points

The base fixed points satisfy

```math
T_0(1)=1,\qquad T_0(2)=2.
```

By conjugacy,

```math
T_r(6^r)=6^rT_0(1)=6^r.
```

Similarly,

```math
T_r(2\cdot6^r)=6^rT_0(2)=2\cdot6^r.
```

Therefore,

```math
\boxed{T_r(6^r)=6^r}
```

and

```math
\boxed{T_r(2\cdot6^r)=2\cdot6^r}
```

The scaled map has exactly two fixed points within its corresponding domain.

| Scale level | First fixed point | Second fixed point |
|---:|---:|---:|
| 0 | 1 | 2 |
| 1 | 6 | 12 |
| 2 | 36 | 72 |
| 3 | 216 | 432 |
| 4 | 1,296 | 2,592 |
| 5 | 7,776 | 15,552 |
| 6 | 46,656 | 93,312 |

Any additional fixed point in the scaled domain would normalize to an additional base fixed point.

The base map has no such fixed point.

This statement concerns fixed points, not all possible longer periodic orbits.

## 18. Transport of the Observed 9-Cycle

Let

```math
C=\{22,26,31,37,44,53,64,77,92\}.
```

Define the corresponding scaled cycle by

```math
C_r=6^rC.
```

Explicitly,

```math
C_r=6^r\{22,26,31,37,44,53,64,77,92\}.
```

The complete scaled cycle is

```math
22\cdot6^r\to26\cdot6^r\to31\cdot6^r\to37\cdot6^r\to44\cdot6^r\to53\cdot6^r\to64\cdot6^r\to77\cdot6^r\to92\cdot6^r\to22\cdot6^r.
```

Selected cycle states at different scales are:

| Base state | r = 1 | r = 2 | r = 3 |
|---:|---:|---:|---:|
| 22 | 132 | 792 | 4,752 |
| 26 | 156 | 936 | 5,616 |
| 31 | 186 | 1,116 | 6,696 |
| 37 | 222 | 1,332 | 7,992 |
| 44 | 264 | 1,584 | 9,504 |
| 53 | 318 | 1,908 | 11,448 |
| 64 | 384 | 2,304 | 13,824 |
| 77 | 462 | 2,772 | 16,632 |
| 92 | 552 | 3,312 | 19,872 |

At r = 1, the cycle is

```math
132\to156\to186\to222\to264\to318\to384\to462\to552\to132.
```

At r = 2, the cycle is

```math
792\to936\to1116\to1332\to1584\to1908\to2304\to2772\to3312\to792.
```

Every corresponding scaled cycle has minimal period 9.

## 19. General Cycle Bijection and Period Preservation

**Theorem — Cycle transport.**

A tuple of base states

```math
(y_0,y_1,\ldots,y_{L-1})
```

forms a periodic orbit of the base map if and only if

```math
(6^ry_0,6^ry_1,\ldots,6^ry_{L-1})
```

forms a periodic orbit of the scaled map.

Indeed, the all-iterate identity gives

```math
T_r^L(6^ry_0)=6^rT_0^L(y_0).
```

Therefore,

```math
T_r^L(6^ry_0)=6^ry_0\iff T_0^L(y_0)=y_0.
```

If a shorter period existed in either system, normalization would produce the same shorter period in the other system.

Consequently, minimal periods are preserved exactly.

Every base periodic orbit has a scaled counterpart.

Every scaled periodic orbit inside D_r has a base counterpart.

The theorem does not assert that the three observed attractors exhaust all possible periodic behavior.

It establishes exact correspondence of all periodic behavior, including any hypothetical undiscovered cycles.

## 20. Numerical Example A — Basin of the First Fixed Point

The base trajectory starting at 9 is

```math
9\to11\to13\to16\to19\to23\to28\to34\to41\to49\to59\to71\to17\to4\to1.
```

The corresponding scaled trajectory at r = 1 starts at 54.

| Step | Base state | Scaled state |
|---:|---:|---:|
| 0 | 9 | 54 |
| 1 | 11 | 66 |
| 2 | 13 | 78 |
| 3 | 16 | 96 |
| 4 | 19 | 114 |
| 5 | 23 | 138 |
| 6 | 28 | 168 |
| 7 | 34 | 204 |
| 8 | 41 | 246 |
| 9 | 49 | 294 |
| 10 | 59 | 354 |
| 11 | 71 | 426 |
| 12 | 17 | 102 |
| 13 | 4 | 24 |
| 14 | 1 | 6 |

The first scaled iteration is

```math
T_1(54)=\frac{6\cdot54+6}{5}=66.
```

A stronger reduction occurs at the scaled state 102:

```math
M_1(102)=6\cdot102-12=600.
```

Since

```math
600=5^2\cdot24,
```

the reduced output is

```math
T_1(102)=24.
```

The corresponding base and scaled trajectories enter their respective first fixed points after 14 reduced iterations.

This correspondence holds for every scale level.

## 21. Numerical Example B — Basin of the Second Fixed Point

The base trajectory starting at 24 is

```math
24\to29\to7\to8\to2.
```

At r = 1, the corresponding trajectory is

```math
144\to174\to42\to48\to12.
```

| Step | Base state | Scaled state | Valuation for next step |
|---:|---:|---:|---:|
| 0 | 24 | 144 | 1 |
| 1 | 29 | 174 | 2 |
| 2 | 7 | 42 | 1 |
| 3 | 8 | 48 | 2 |
| 4 | 2 | 12 | Attractor entry |

At the scaled state 174,

```math
M_1(174)=6\cdot174+6=1050.
```

Since

```math
1050=5^2\cdot42,
```

the corresponding reduced output is

```math
T_1(174)=42.
```

The complete transient valuation word is

```math
(1,2,1,2).
```

Both trajectories enter their corresponding second fixed points after four reduced iterations.

The accumulated valuation before attractor entry is 6 in both systems.

## 22. Numerical Example C — Basin of the 9-Cycle

The base trajectory starting at 36 is

```math
36\to43\to52\to62\to74\to89\to107\to128\to154\to37.
```

The final state 37 belongs to the observed base 9-cycle.

At r = 1, the corresponding trajectory is

```math
216\to258\to312\to372\to444\to534\to642\to768\to924\to222.
```

| Step | Base state | Scaled state |
|---:|---:|---:|
| 0 | 36 | 216 |
| 1 | 43 | 258 |
| 2 | 52 | 312 |
| 3 | 62 | 372 |
| 4 | 74 | 444 |
| 5 | 89 | 534 |
| 6 | 107 | 642 |
| 7 | 128 | 768 |
| 8 | 154 | 924 |
| 9 | 37 | 222 |

At the final transient step,

```math
M_1(924)=6\cdot924+6=5550.
```

Since

```math
5550=5^2\cdot222,
```

the reduced output is

```math
T_1(924)=222.
```

The trajectory subsequently follows the scaled cycle

```math
222\to264\to318\to384\to462\to552\to132\to156\to186\to222.
```

Both corresponding trajectories enter their respective 9-cycles after nine reduced iterations.

## 23. Exact Diophantine Cycle Equation

Suppose a scaled periodic orbit has length L.

For each iteration, write

```math
5^{a_i}x_{i+1}=6x_i+6^rc_i.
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
5^Ax_L=6^Lx_0+6^r\sum_{j=0}^{L-1}6^{L-1-j}c_j5^{S_j}.
```

For a periodic orbit,

```math
x_L=x_0.
```

Consequently,

```math
\boxed{(5^A-6^L)x_0=6^r\sum_{j=0}^{L-1}6^{L-1-j}c_j5^{S_j}}
```

Writing

```math
x_0=6^ry_0
```

and dividing by the scale factor gives

```math
(5^A-6^L)y_0=\sum_{j=0}^{L-1}6^{L-1-j}c_j5^{S_j}.
```

This is exactly the corresponding base cycle equation.

The scaling parameter introduces no new normalized Diophantine cycle condition.

## 24. Verification of the Cycle Equation for the 9-Cycle

For the observed base 9-cycle,

```math
L=9,\qquad A=10.
```

The correction word, starting at 22, is

```math
(-2,-1,-1,-2,1,2,1,-2,-2).
```

The valuation word is

```math
(1,1,1,1,1,1,1,1,2).
```

The cycle-equation denominator is

```math
5^{10}-6^9=-312071.
```

For the initial cycle state 22,

```math
(5^{10}-6^9)\cdot22=-6865562.
```

The signed correction sum has the same value.

Under scaling, the complete identity becomes

```math
(5^{10}-6^9)(22\cdot6^r)=-6865562\cdot6^r.
```

Thus the known cycle satisfies the scaled Diophantine identity at every scale level.

A candidate periodic orbit must also satisfy the exact residue rules, exact valuations, positivity, and integrality conditions.

The cycle equation alone is not sufficient to establish admissibility.

## 25. Preservation of Attractor-Entry Stopping Times

Let the observed base attractor set be

```math
\mathcal{A}_0=\{1,2\}\cup C.
```

Define the scaled observed attractor set by

```math
\mathcal{A}_r=6^r\mathcal{A}_0.
```

For a trajectory that reaches one of the observed attractors, define

```math
\tau_0(y)=\min\{j\geq0:T_0^j(y)\in\mathcal{A}_0\}.
```

Similarly,

```math
\tau_r(x)=\min\{j\geq0:T_r^j(x)\in\mathcal{A}_r\}.
```

By exact all-iterate conjugacy,

```math
T_r^j(6^ry)\in\mathcal{A}_r\iff T_0^j(y)\in\mathcal{A}_0.
```

Therefore,

```math
\boxed{\tau_r(6^ry)=\tau_0(y)}
```

The transient length is preserved exactly.

The stopping time measures first entry into any of the three observed attractors.

It does not include subsequent repetitions of a fixed point or the 9-cycle.

The equality holds whenever the corresponding attractor-entry time is defined.

## 26. Preservation of Complete Valuation Sequences

For a base trajectory, write

```math
y_j=T_0^j(y).
```

For the corresponding scaled trajectory, write

```math
x_j=T_r^j(6^ry).
```

Exact conjugacy gives

```math
x_j=6^ry_j.
```

Define the valuation at each step by

```math
a_j=\nu_5(M_0(y_j)).
```

For the corresponding scaled state,

```math
a_{r,j}=\nu_5(M_r(x_j)).
```

Valuation invariance gives

```math
\boxed{a_{r,j}=a_j}
```

Consequently, the complete valuation words are identical.

For any finite number of iterations L,

```math
\sum_{j=0}^{L-1}a_{r,j}=\sum_{j=0}^{L-1}a_j.
```

The accumulated number of removed factors of 5 is preserved.

The number of additional factors removed after the mandatory initial division by 5 is also preserved.

Thus the scaling parameter changes absolute state magnitudes but does not change the prime-adic reduction history.

## 27. Absolute Peak Scaling and Normalized Orbit Geometry

For a matched finite trajectory segment, define the base reduced peak by

```math
P_0(y;L)=\max_{0\leq j\leq L}T_0^j(y).
```

Similarly,

```math
P_r(x;L)=\max_{0\leq j\leq L}T_r^j(x).
```

Since all corresponding states differ by the same positive factor,

```math
\boxed{P_r(6^ry;L)=6^rP_0(y;L)}
```

The first position at which the maximum occurs is unchanged.

Moreover,

```math
\frac{x_j}{x_0}=\frac{6^ry_j}{6^ry_0}.
```

Hence,

```math
\boxed{\frac{x_j}{x_0}=\frac{y_j}{y_0}}
```

The normalized peak ratio is also invariant:

```math
\frac{P_r(6^ry;L)}{6^ry}=\frac{P_0(y;L)}{y}.
```

Absolute trajectory magnitudes scale by 6ʳ.

Relative trajectory geometry remains identical.

This applies to corresponding finite segments and to complete transients ending at the corresponding attractors.

## 28. Basin Membership and Basin Transport

For a base cycle K, define its basin by

```math
B_0(K)=\{y\in D:\exists j\geq0,\ T_0^j(y)\in K\}.
```

For the corresponding scaled cycle,

```math
K_r=6^rK.
```

Define its scaled basin by

```math
B_r(K_r)=\{x\in D_r:\exists j\geq0,\ T_r^j(x)\in K_r\}.
```

Exact conjugacy gives

```math
\boxed{6^ry\in B_r(6^rK)\iff y\in B_0(K)}
```

Equivalently,

```math
B_r(6^rK)=6^rB_0(K).
```

This identity applies separately to:

- The basin of fixed point 1.
- The basin of fixed point 2.
- The basin of the observed 9-cycle.
- The basin of any hypothetical additional periodic orbit.

Basin membership is therefore preserved bijectively.

Basin counts and basin proportions are identical on corresponding finite sets.

This does not imply equality of basin counts at the same unscaled absolute cutoff.

## 29. Exact Inverse Branches and Predecessor Transport

The inverse-branch formulas below are direct consequences of the map definition and the conjugacy theorem.

Suppose the base reduced output is z.

For a positive integer a and a correction coefficient c, the inverse relation is

```math
5^az=6y+c.
```

Therefore,

```math
y=\frac{5^az-c}{6}.
```

A valid predecessor must satisfy positivity, integrality, membership in D, and the correct residue-dependent correction rule.

For the corresponding scaled system,

```math
5^aw=6x+6^rc.
```

Consequently,

```math
x=\frac{5^aw-6^rc}{6}.
```

If

```math
w=6^rz,
```

then

```math
x=6^r\frac{5^az-c}{6}.
```

Thus,

```math
x=6^ry.
```

Define the base predecessor set by

```math
\mathrm{Pred}_0(z)=\{y\in D:T_0(y)=z\}.
```

Similarly,

```math
\mathrm{Pred}_r(w)=\{x\in D_r:T_r(x)=w\}.
```

The exact predecessor correspondence is

```math
\boxed{\mathrm{Pred}_r(6^rz)=6^r\mathrm{Pred}_0(z)}
```

Repeated application establishes isomorphism of the predecessor structures at every depth.

The complete directed basin structure is transported, including the periodic core and its attached predecessor trees.

## 30. Natural 5-Adic Valuation Distribution

The base residue model gives the natural valuation-density law

```math
\boxed{\Pr(\nu_5=k)=\frac4{5^k},\qquad k\geq1}
```

The initial factor of 5 is compulsory.

Each additional divisibility condition has relative density 1/5.

The corresponding tail distribution is

```math
\Pr(\nu_5\geq k)=5^{1-k}.
```

Selected valuation probabilities are:

| Complete valuation | Relative residue density |
|---:|---:|
| 1 | 4/5 |
| 2 | 4/25 |
| 3 | 4/125 |
| 4 | 4/625 |
| 5 | 4/3,125 |
| 6 | 4/15,625 |

The expected complete valuation is

```math
\mathbb{E}[\nu_5]=\sum_{k=1}^{\infty}\frac{4k}{5^k}.
```

Therefore,

```math
\boxed{\mathbb{E}[\nu_5]=\frac54}
```

The scaled family inherits the same valuation-density law through the exact scaling bijection.

These residue densities do not establish independence between successive states along a deterministic trajectory.

## 31. Logarithmic Drift and Geometric Multiplier

For the base map, the exact one-step ratio is

```math
\frac{T_0(y)}{y}=\frac{6+c(y)/y}{5^{\nu_5(M_0(y))}}.
```

For large normalized states, the relative correction term becomes small.

The idealized logarithmic increment is

```math
\Delta\approx\log6-\nu_5\log5.
```

Using the residue-model valuation mean,

```math
\mathbb{E}[\Delta]\approx\log6-\frac54\log5.
```

Numerically,

```math
\boxed{\mathbb{E}[\Delta]\approx-0.2200379213}
```

The geometric typical multiplier is

```math
\frac6{5^{5/4}}.
```

Hence,

```math
\boxed{\exp(\mathbb{E}[\Delta])\approx0.802488366}
```

The idealized residue model predicts negative logarithmic drift.

For corresponding base and scaled states,

```math
\boxed{\frac{T_r(6^ry)}{6^ry}=\frac{T_0(y)}{y}}
```

Therefore, the normalized one-step ratios are exactly identical.

The scaled family inherits the same heuristic logarithmic drift.

The negative drift is not a deterministic global convergence proof.

## 32. Expansion, Contraction, and Arithmetic Mean

The idealized one-step multiplier is

```math
M=\frac6{5^{\nu_5}}.
```

The only asymptotically expanding valuation is

```math
\nu_5=1.
```

Its multiplier is

```math
M=\frac65.
```

Every valuation of at least 2 gives an asymptotically contracting multiplier.

The residue-model probabilities are:

| Dynamical event | Relative density |
|---|---:|
| Asymptotic expansion | 4/5 |
| Asymptotic contraction | 1/5 |
| Minimum complete valuation | 1 |
| Mean complete valuation | 5/4 |

An additional consequence of the residue model is

```math
\mathbb{E}[M]=6\sum_{k=1}^{\infty}\frac4{25^k}.
```

Evaluating the geometric series gives

```math
\boxed{\mathbb{E}[M]=1}
```

Thus the idealized arithmetic mean multiplier equals one, while the geometric typical multiplier is strictly below one.

This distinction is important.

The negative logarithmic drift does not arise from an arithmetic mean multiplier strictly below one.

It arises from the multiplicative structure of repeated reductions.

Neither expectation establishes universal convergence.

## 33. Exact Counting of the Base and Scaled Domains

For a nonnegative integer cutoff N, define the inclusive base counting function by

```math
A_0(N)=|\{y\in D:y\leq N\}|.
```

The number of excluded positive multiples of 5 is the integer part of N divided by 5.

Therefore,

```math
A_0(N)=N-\lfloor N/5\rfloor.
```

At the base verification cutoff,

```math
N=10^{11}.
```

Consequently,

```math
A_0(10^{11})=10^{11}-2\cdot10^{10}.
```

Hence,

```math
\boxed{A_0(10^{11})=80{,}000{,}000{,}000}
```

Define the corresponding scaled counting function by

```math
A_r(Y)=|\{x\in D_r:x\leq Y\}|.
```

For a nonnegative integer cutoff Y,

```math
A_r(Y)=A_0(\lfloor Y/6^r\rfloor).
```

At corresponding cutoffs,

```math
\boxed{A_r(6^rN)=A_0(N)}
```

The absolute natural density of the scaled domain is

```math
\frac4{5\cdot6^r}.
```

Increasing the scaling parameter produces a sparser arithmetic lattice.

The number of states at corresponding normalized cutoffs remains unchanged.

## 34. Inherited Exhaustive Finite Verification

The preceding base publication exhaustively tested every admissible starting state satisfying

```math
1\leq y\leq10^{11},\qquad5\nmid y.
```

The total number of admissible starting states was

```math
80{,}000{,}000{,}000.
```

The reported production computation found that every tested starting state entered one of the three observed attractors.

The base results were:

| Verification quantity | Reported result |
|---|---:|
| Base cutoff | 100,000,000,000 |
| Admissible starts tested | 80,000,000,000 |
| Observed attractors | 3 |
| Observed fixed points | 2 |
| Observed nontrivial cycle | Period 9 |
| Additional cycles | 0 |
| Unsigned 128-bit overflow events | 0 |
| Step-limit events | 0 |
| Maximum attractor-entry stopping time | 755 |

These results belong to the original base computation.

The scaled-family publication does not claim to have repeated the full 80-billion-start computation independently at each scale.

Instead, the exact algebraic conjugacy transfers the verified trajectories.

## 35. Exact Basin Counts and Percentages

The full-cutoff base basin counts reported in the preceding publication are:

| Observed attractor | Admissible starts | Percentage |
|---|---:|---:|
| Fixed point 1 | 41,199,583,259 | 51.49947907% |
| Fixed point 2 | 11,613,268,146 | 14.51658518% |
| Observed 9-cycle | 27,187,148,595 | 33.98393574% |
| Total | 80,000,000,000 | 100% |

For every scale level r, the corresponding inherited basin counts are:

| Scaled attractor | Corresponding basin count |
|---|---:|
| 6ʳ | 41,199,583,259 |
| 2·6ʳ | 11,613,268,146 |
| 6ʳ-scaled 9-cycle | 27,187,148,595 |
| Total | 80,000,000,000 |

The basin proportions are invariant on the corresponding finite sets.

The percentages are finite empirical basin proportions.

They are not asserted to be limiting basin densities over the entire infinite domain.

## 36. Transfer of the Maximum Stopping-Time Record

The maximum attractor-entry stopping time reported in the base computation was

```math
\boxed{\tau_{\max}=755}
```

The corresponding base starting state was

```math
y=63{,}909{,}268{,}656.
```

For every scale level, the corresponding starting state is

```math
x=6^r\cdot63{,}909{,}268{,}656.
```

Stopping-time invariance gives

```math
\boxed{\tau_r(6^r\cdot63{,}909{,}268{,}656)=755}
```

Selected scaled record starts are:

| Scale level | Corresponding starting state | Stopping time |
|---:|---|---:|
| 0 | 63,909,268,656 | 755 |
| 1 | 6 × 63,909,268,656 | 755 |
| 2 | 36 × 63,909,268,656 | 755 |
| 3 | 216 × 63,909,268,656 | 755 |
| 4 | 1,296 × 63,909,268,656 | 755 |
| 5 | 7,776 × 63,909,268,656 | 755 |

The maximum is preserved on every corresponding finite verified set.

This is an exact inherited record, not a new independent measurement.

## 37. Transfer of the Largest Reduced Peak

The largest reduced peak reported in the base computation was

```math
P_{\max}=18{,}774{,}256{,}269{,}070{,}896{,}812{,}821.
```

The corresponding starting state was

```math
y=73{,}433{,}001{,}822.
```

For every scale level r, the corresponding record starting state is

```math
x=6^r\cdot73{,}433{,}001{,}822.
```

The inherited largest reduced peak is

```math
\boxed{P_{\max,r}=6^r\cdot18{,}774{,}256{,}269{,}070{,}896{,}812{,}821}
```

The normalized peak-to-start ratio is invariant:

```math
\frac{P_{\max,r}}{6^r\cdot73{,}433{,}001{,}822}=\frac{P_{\max}}{73{,}433{,}001{,}822}.
```

The scaled peak grows in direct proportion to the scale factor.

The relative magnitude of the excursion remains unchanged.

The inherited algebraic result is not restricted by the fixed-width arithmetic capacity of the original production scanner.

An independent numerical implementation at large scales must nevertheless use sufficient arithmetic precision.

## 38. Corresponding Absolute Verification Cutoffs

Define the verified base set by

```math
V_0=\{y\in D:1\leq y\leq10^{11}\}.
```

Define the corresponding scaled verified set by

```math
V_r=6^rV_0.
```

Equivalently,

```math
V_r=\{x\in D_r:1\leq x\leq6^r10^{11}\}.
```

The corresponding absolute cutoff is

```math
X_r=6^r10^{11}.
```

Selected corresponding cutoffs are:

| Scale level | Scaling factor | Absolute cutoff | Verified starts |
|---:|---:|---:|---:|
| 0 | 1 | 100,000,000,000 | 80,000,000,000 |
| 1 | 6 | 600,000,000,000 | 80,000,000,000 |
| 2 | 36 | 3,600,000,000,000 | 80,000,000,000 |
| 3 | 216 | 21,600,000,000,000 | 80,000,000,000 |
| 4 | 1,296 | 129,600,000,000,000 | 80,000,000,000 |
| 5 | 7,776 | 777,600,000,000,000 | 80,000,000,000 |
| 6 | 46,656 | 4,665,600,000,000,000 | 80,000,000,000 |

The absolute cutoff increases with the scale parameter.

The number of corresponding verified starts remains exactly 80 billion.

The finite transfer theorem does not verify every positive integer below the enlarged absolute cutoff.

It verifies precisely the admissible states in the corresponding scaled domain.

## 39. Finite Transfer Theorem

**Theorem — Exact finite-verification transfer.**

For every nonnegative integer r and every state

```math
x=6^ry,\qquad1\leq y\leq10^{11},\qquad5\nmid y,
```

the trajectory under the scaled map enters one of the following observed attractors:

```math
6^r,\qquad2\cdot6^r,\qquad6^rC.
```

**Proof.**

The base finite computation establishes that every corresponding admissible state y enters one of the observed base attractors.

Therefore, for some nonnegative integer j,

```math
T_0^j(y)\in\mathcal{A}_0.
```

By exact conjugacy,

```math
T_r^j(6^ry)=6^rT_0^j(y).
```

Consequently,

```math
T_r^j(6^ry)\in\mathcal{A}_r.
```

This proves the finite transfer theorem.

The result combines the reported exhaustive base computation with an exact algebraic theorem.

No new large-scale computation is required for the transfer.

## 40. Why the Scaled Domain Restriction Is Essential

The conjugacy theorem is formulated on

```math
D_r=6^rD.
```

Every admissible scaled state must have an admissible positive integer normalization

```math
y=\frac{x}{6^r}.
```

For states outside the corresponding scaled domain, this normalization may not be an integer or may not belong to D.

Consequently, the stated conjugacy does not automatically apply to arbitrary positive starting states.

The affine correction constants and the arithmetic domain must be scaled simultaneously.

Scaling only the correction constants while retaining an unrestricted state space is a different dynamical problem.

The finite verification must therefore be interpreted within the precise corresponding scaled domain.

## 41. Global Three-Attractor Convergence Conjecture

The base global conjecture asserts that every admissible base state eventually enters one of the three observed attractors.

Symbolically,

```math
\forall y\in D,\ \exists j\geq0:\ T_0^j(y)\in\mathcal{A}_0.
```

The corresponding scaled conjecture is

```math
\forall x\in D_r,\ \exists j\geq0:\ T_r^j(x)\in\mathcal{A}_r.
```

**Theorem — Equivalence of global conjectures.**

The scaled three-attractor convergence conjecture holds for any fixed nonnegative scale parameter if and only if the base conjecture holds.

This follows from the bijective all-iterate conjugacy.

Therefore:

- A proof of the base conjecture proves every scaled conjecture.
- A proof at any one scale proves the base conjecture.
- Any additional base cycle produces a corresponding cycle at every scale.
- Any nonconvergent base trajectory produces a corresponding nonconvergent scaled trajectory.

The scaling parameter creates no additional normalized global convergence problem.

However, it does not resolve the original open problem.

## 42. Python Reference Implementation

The following standalone Python implementation provides a transparent reference version of the base and scaled maps.

It uses arbitrary-precision integers and includes:

- Arithmetic-domain validation.
- Residue-dependent correction selection.
- Complete 5-adic reduction.
- Base and scaled affine numerators.
- Exact valuation extraction.
- One-step conjugacy checks.
- All-iterate conjugacy checks.
- Fixed-point verification.
- Verification of the observed 9-cycle.
- Attractor-entry stopping times.
- Peak statistics.
- Selected inherited record checks.

```python
BASE_CYCLE = (
    22, 26, 31, 37, 44,
    53, 64, 77, 92
)

BASE_ATTRACTORS = {
    1, 2, *BASE_CYCLE
}

CORRECTIONS = {
    1: -1,
    2: -2,
    3: 2,
    4: 1
}


def admissible(y):
    """Check membership in the base domain."""
    return y >= 1 and y % 5 != 0


def scale(r):
    """Return the scaling factor."""
    if not isinstance(r, int) or r < 0:
        raise ValueError(
            "r must be a nonnegative integer"
        )

    return 6 ** r


def admissible_scaled(x, r):
    """Check membership in the scaled domain."""
    s = scale(r)

    return (
        x >= 1
        and x % s == 0
        and x % 5 != 0
    )


def correction(n):
    """Return the residue-dependent correction."""
    if not admissible(n):
        raise ValueError("inadmissible state")

    return CORRECTIONS[n % 5]


def reduce5(m):
    """Remove every factor of 5."""
    if m < 1:
        raise ValueError("m must be positive")

    a = 0

    while m % 5 == 0:
        m //= 5
        a += 1

    return m, a


def valuation5(m):
    """Return the complete 5-adic valuation."""
    return reduce5(m)[1]


def M0(y):
    """Return the base affine numerator."""
    return 6 * y + correction(y)


def Mr(x, r):
    """Return the scaled affine numerator."""
    if not admissible_scaled(x, r):
        raise ValueError("invalid scaled state")

    return 6 * x + scale(r) * correction(x)


def T0(y):
    """Perform one base reduced iteration."""
    return reduce5(M0(y))[0]


def Tr(x, r):
    """Perform one scaled reduced iteration."""
    return reduce5(Mr(x, r))[0]


def scaled_attractors(r):
    """Return the observed scaled attractor set."""
    s = scale(r)

    return {
        s * y for y in BASE_ATTRACTORS
    }


def orbit_statistics(start, r=0, cap=1000000):
    """Follow a trajectory to an observed attractor."""
    if not admissible_scaled(start, r):
        raise ValueError("invalid starting state")

    attractors = scaled_attractors(r)

    x = start
    orbit = [x]
    valuations = []
    seen = {x}

    for j in range(cap + 1):

        if x in attractors:
            peak = max(orbit)

            return {
                "start": start,
                "entry_state": x,
                "steps": j,
                "peak": peak,
                "peak_step": orbit.index(peak),
                "valuation_word": valuations,
                "total_valuation": sum(valuations),
                "orbit": orbit
            }

        if j == cap:
            break

        x, a = reduce5(Mr(x, r))

        if x in seen:
            raise RuntimeError(
                "additional cycle detected"
            )

        seen.add(x)
        orbit.append(x)
        valuations.append(a)

    raise RuntimeError("safety cap reached")


def verify_attractors(max_r=5):
    """Verify both fixed points and the 9-cycle."""
    for r in range(max_r + 1):

        s = scale(r)

        assert Tr(s, r) == s
        assert Tr(2 * s, r) == 2 * s

        for i, y in enumerate(BASE_CYCLE):

            next_y = BASE_CYCLE[
                (i + 1) % len(BASE_CYCLE)
            ]

            assert Tr(s * y, r) == s * next_y


def verify_conjugacy(
    limit=10000,
    max_r=5,
    iterations=10
):
    """Check exact identities on finite samples."""
    tested_pairs = 0
    iterate_checks = 0

    for r in range(max_r + 1):

        s = scale(r)

        for y in range(1, limit + 1):

            if not admissible(y):
                continue

            x = s * y

            assert admissible_scaled(x, r)

            assert x % 5 == y % 5

            assert correction(x) == correction(y)

            assert Mr(x, r) == s * M0(y)

            assert (
                valuation5(Mr(x, r))
                == valuation5(M0(y))
            )

            assert Tr(x, r) == s * T0(y)

            tested_pairs += 1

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

                iterate_checks += 1

    return tested_pairs, iterate_checks


def verify_example_trajectories():
    """Verify examples from all three basins."""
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

        base = orbit_statistics(start)

        assert base["orbit"] == expected

        for r in range(6):

            s = scale(r)

            scaled = orbit_statistics(
                s * start, r
            )

            assert scaled["orbit"] == [
                s * y for y in expected
            ]

            assert (
                scaled["steps"]
                == base["steps"]
            )

            assert (
                scaled["valuation_word"]
                == base["valuation_word"]
            )

            assert (
                scaled["peak"]
                == s * base["peak"]
            )


def verify_selected_records():
    """Check selected published base records."""
    stopping_start = 63909268656
    peak_start = 73433001822

    base_stopping = orbit_statistics(
        stopping_start
    )

    base_peak = orbit_statistics(
        peak_start
    )

    assert base_stopping["steps"] == 755

    assert (
        base_peak["peak"]
        == 18774256269070896812821
    )

    for r in range(6):

        s = scale(r)

        scaled_stopping = orbit_statistics(
            s * stopping_start, r
        )

        scaled_peak = orbit_statistics(
            s * peak_start, r
        )

        assert scaled_stopping["steps"] == 755

        assert (
            scaled_peak["peak"]
            == s * base_peak["peak"]
        )


if __name__ == "__main__":

    verify_attractors()

    pairs, iterates = verify_conjugacy(
        limit=10000,
        max_r=5,
        iterations=10
    )

    verify_example_trajectories()

    verify_selected_records()

    print(
        f"State-scale pairs tested: {pairs:,}"
    )

    print(
        f"Iterate checks: {iterates:,}"
    )

    print("Fixed-point checks passed")
    print("9-cycle checks passed")
    print("Example trajectory checks passed")
    print("Selected record checks passed")
```

### Expected Reference Output

```text
State-scale pairs tested: 48,000
Iterate checks: 480,000
Fixed-point checks passed
9-cycle checks passed
Example trajectory checks passed
Selected record checks passed
```

The reference implementation is designed to check finite samples of the exact identities and selected published trajectories.

The expected output is not presented as a completed execution log.

The code does not independently reproduce the original 80-billion-start computation.

The selected record checks do not independently establish the global extremality of the reported finite-range records.

The mathematical proof of conjugacy is independent of the reference implementation.

## 43. Computational Reproducibility and Archival Materials

The accompanying research archive described in the publication contains:

- Mathematical manuscript source.
- Compiled PDF publication.
- Python verification program.
- Machine-readable JSON description of the scaled rules.
- Inherited base finite-verification summary.
- Base-paper source as provenance material.
- Scientific README.
- SHA-256 checksums.

The original verifier checks finite samples of the following exact identities:

```math
M_r(6^ry)=6^rM_0(y).
```

```math
\nu_5(M_r(6^ry))=\nu_5(M_0(y)).
```

```math
T_r(6^ry)=6^rT_0(y).
```

It also checks several corresponding iterates.

These checks support computational consistency.

They are not substitutes for the algebraic proof.

### Research Resources

| Resource | Purpose |
|---|---|
| [Published PDF](Farhad_Banazadeh_Zenodo22809470_6r_Scaled_6k_pm_1_2_over5_Collatz_Type_Map.pdf) | Complete scaled-family manuscript |
| README.md | Scientific overview and reference implementation |
| [Zenodo 22809470](https://zenodo.org/records/22809470) | Scaled-family archival publication |
| [Zenodo 22786203](https://zenodo.org/records/22786203) | Original base publication |
| [Research repository](https://github.com/FarhadBanazadeh/sequence-computations) | Research and computational resources |

The companion archival files described by the publication are not assumed to be present in this GitHub directory unless separately uploaded.

## 44. Relationship to the Original Base Publication

The present scaled-family research extends the structural analysis of the preceding base study:

**The Reduced 6k ± {1, 2}/5 Collatz-Type Domain with Three Observed Attractors up to 10¹¹**

- **Author:** Farhad Banazadeh
- **Year:** 2026
- **Zenodo record:** [22786203](https://zenodo.org/records/22786203)
- **DOI:** [10.5281/zenodo.22786203](https://doi.org/10.5281/zenodo.22786203)

The base publication provides the original reduced map, the observed attractors, and the exhaustive computational record.

The present publication establishes the exact algebraic mechanism by which those dynamics and finite results transfer to every scale.

The two publications have distinct roles:

| Research component | Base publication | Scaled-family publication |
|---|---|---|
| Original reduced map | Defined | Inherited |
| Three observed attractors | Established | Transported |
| Exhaustive 80-billion-start scan | Original computation | Inherited |
| Scale parameter | Base level | All nonnegative integer levels |
| Exact scaling conjugacy | Not the central subject | Proved |
| Basin counts | Computed | Preserved |
| Maximum stopping time | Computed | Preserved |
| Largest reduced peak | Computed | Scaled |
| Global convergence | Open | Equivalent and open |

The scaled-family publication is an algebraic extension of the original computational research.

## 45. Mathematical Status and Logical Classification

The research distinguishes exact algebraic results, inherited finite computations, and probabilistic interpretations.

| Mathematical statement | Status |
|---|---|
| Base arithmetic closure | Proved |
| Scaled arithmetic closure | Proved |
| Scaling bijection | Exact |
| Residue preservation | Proved |
| Correction-function invariance | Proved |
| Affine factorization | Proved |
| Complete 5-adic valuation invariance | Proved |
| One-step conjugacy | Proved |
| All-iterate conjugacy | Proved |
| Functional-graph isomorphism | Exact consequence |
| Two scaled fixed points | Proved |
| Observed scaled 9-cycle | Proved |
| Minimal period preservation | Proved |
| General cycle bijection | Proved |
| Diophantine cycle-equation correspondence | Proved |
| Attractor-entry stopping-time invariance | Proved |
| Complete valuation-word invariance | Proved |
| Accumulated valuation invariance | Proved |
| Absolute peak scaling | Proved |
| Normalized orbit-geometry invariance | Proved |
| Basin membership transport | Proved |
| Predecessor correspondence | Exact consequence |
| Natural valuation-density law | Inherited residue-model result |
| Negative logarithmic drift | Heuristic orbit interpretation |
| Base verification through 10¹¹ | Reported completed finite computation |
| Number of inherited verified starts | 80,000,000,000 per scale |
| Maximum inherited stopping time | 755 |
| Independent full scan at every scale | Not claimed |
| Equivalence of global conjectures | Proved |
| Universal three-attractor convergence | Open |
| Absence of all additional longer cycles | Open |
| Absence of all nonconvergent trajectories | Open |

The exact conjugacy theorem is unconditional.

The finite transfer theorem depends on the reported completed base computation.

The probabilistic drift model does not resolve the unrestricted global convergence conjecture.

## 46. Conclusion

The infinite scaled family of the reduced map

```math
\frac{6x\pm6^r\{1,2\}}{5}
```

with complete removal of all remaining factors of 5 defines an exact family of conjugate arithmetic dynamical systems.

The fundamental identity is

```math
\boxed{T_r(6^ry)=6^rT_0(y)}
```

For every nonnegative iteration index,

```math
\boxed{T_r^j(6^ry)=6^rT_0^j(y)}
```

The two base fixed points become

```math
6^r,\qquad2\cdot6^r.
```

The observed base 9-cycle becomes

```math
6^r\{22,26,31,37,44,53,64,77,92\}.
```

The complete valuation sequences, transient lengths, basin memberships, minimal cycle periods, and normalized orbit geometries are preserved.

Absolute trajectory magnitudes and reduced peaks scale by 6ʳ.

The exhaustive base computation of

```math
80{,}000{,}000{,}000
```

admissible starting states transfers exactly to every corresponding scaled finite set.

The inherited maximum stopping time remains 755.

The inherited largest reduced peak is multiplied by the scale factor.

The corresponding absolute verification cutoff is

```math
6^r10^{11}.
```

The global convergence question remains unchanged.

A proof of the base three-attractor convergence conjecture would establish the conjecture simultaneously for the entire infinite scaled family.

Any counterexample in the base system would likewise propagate through the exact algebraic conjugacy.

## 47. Citation

Banazadeh, Farhad (2026). *A 6ʳ-Scaled Family of the Reduced 6k ± {1, 2}/5 Collatz-Type Map with Three Observed Attractors: Exact Algebraic Conjugacy, Three-Attractor Transport, Orbit-Statistic Invariance, and Transfer of the 10¹¹ Finite Verification*. Zenodo.

**DOI:** [10.5281/zenodo.22809470](https://doi.org/10.5281/zenodo.22809470)

### BibTeX

```bibtex
@misc{Banazadeh2026ScaledThreeAttractors,
  author = {Banazadeh, Farhad},
  title = {A {$6^r$}-Scaled Family of the Reduced
           {$6k \pm \{1,2\}/5$} Collatz-Type Map
           with Three Observed Attractors:
           Exact Algebraic Conjugacy,
           Three-Attractor Transport,
           Orbit-Statistic Invariance,
           and Transfer of the {$10^{11}$}
           Finite Verification},
  year = {2026},
  month = sep,
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22809470},
  url = {https://zenodo.org/records/22809470}
}
```

### Base Publication Citation

Banazadeh, Farhad (2026). *The Reduced 6k ± {1, 2}/5 Collatz-Type Domain with Three Observed Attractors up to 10¹¹*. Zenodo.

**DOI:** [10.5281/zenodo.22786203](https://doi.org/10.5281/zenodo.22786203)

## 48. References

1. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *The American Mathematical Monthly*, 92(1), 3–23. [DOI: 10.1080/00029890.1985.11971528](https://doi.org/10.1080/00029890.1985.11971528).

2. Matthews, K., and Watts, A. (1985). A Markov approach to the generalized Syracuse algorithm. *Acta Arithmetica*, 45(1), 29–42. [DOI: 10.4064/aa-45-1-29-42](https://doi.org/10.4064/aa-45-1-29-42).

3. Carnielli, W. (2015). Some natural generalizations of the Collatz problem. *Applied Mathematics E-Notes*, 15, 207–215.

4. Banazadeh, F. (2026). The Reduced 6k ± {1, 2}/5 Collatz-Type Domain with Three Observed Attractors up to 10¹¹. Zenodo. [DOI: 10.5281/zenodo.22786203](https://doi.org/10.5281/zenodo.22786203).

5. Banazadeh, F. (2026). A 6ʳ-Scaled Family of the Reduced 6k ± {1, 2}/5 Collatz-Type Map with Three Observed Attractors. Zenodo. [DOI: 10.5281/zenodo.22809470](https://doi.org/10.5281/zenodo.22809470).

## 49. Researcher Profiles

**Author:** Farhad Banazadeh

- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [Sequence Computations](https://github.com/FarhadBanazadeh/sequence-computations)
- **DataCite Commons:** [Researcher Profile](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- **Scaled-family publication:** [Zenodo 22809470](https://zenodo.org/records/22809470)
- **Base publication:** [Zenodo 22786203](https://zenodo.org/records/22786203)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)

## 50. Keywords

Collatz-type maps, generalized Collatz dynamics, Syracuse-type maps, scaled arithmetic families, 6ʳ scaling, 6k ± {1, 2}, residue-dependent affine maps, complete 5-adic reduction, 5-adic valuation, modular arithmetic, arithmetic closure, exact algebraic conjugacy, all-iterate conjugacy, functional-graph isomorphism, fixed points, three observed attractors, period-nine cycle, cycle transport, minimal period preservation, Diophantine cycle identities, inverse branches, predecessor structures, basin membership, basin transport, valuation-word invariance, stopping-time invariance, normalized orbit geometry, reduced trajectory peaks, natural residue density, logarithmic drift, geometric multiplier, exhaustive finite verification, 80 billion admissible starts, computational number theory, inherited computational records, finite transfer theorem, global conjecture equivalence, discrete dynamical systems, reproducible research.

---

Original mathematical research and computational methodology by Farhad Banazadeh.

**Exact algebraic conjugacy • Infinite 6ʳ-scaled family • Three observed attractors • Complete 5-adic reduction • 80,000,000,000 inherited verified starting states • Orbit-statistic invariance • Computational reproducibility**
