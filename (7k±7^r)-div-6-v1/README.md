
# A Ternary (7k ± 1)/6 Collatz-Type Map and Its (7k ± 7ʳ)/6 Scaled Family — V1

[![Research](https://img.shields.io/badge/Research-Number%20Theory-purple)](https://doi.org/10.5281/zenodo.22845484)
[![Verification](https://img.shields.io/badge/Verification-10%5E11%20Inherited-green)](https://zenodo.org/records/22829703)
[![Arithmetic](https://img.shields.io/badge/Arithmetic-(2%2C3)--Adic-blue)](https://doi.org/10.5281/zenodo.22845484)
[![Conjugacy](https://img.shields.io/badge/Conjugacy-Exact-orange)](https://doi.org/10.5281/zenodo.22845484)
[![Fixed Point](https://img.shields.io/badge/Fixed%20Point-7%5Er-red)](https://doi.org/10.5281/zenodo.22845484)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22845484.svg)](https://doi.org/10.5281/zenodo.22845484)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39?logo=orcid)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-181717?logo=github)](https://github.com/FarhadBanazadeh)

## Publication

**A Ternary (7k ± 1)/6 Collatz-Type Map and Its (7k ± 7ʳ)/6 Scaled Family**

*Exact Algebraic Conjugacy, Cycle and Inverse-Tree Transport, Orbit-Statistic Invariance, (2, 3)-Adic Drift Preservation, and Transfer of the 10¹¹ Finite Verification*

- **Author:** [Farhad Banazadeh](https://orcid.org/0009-0004-7023-0298)
- **Affiliation:** Independent Researcher
- **Manuscript date:** September 19, 2026
- **Version:** V1
- **Research field:** Number Theory and Discrete Dynamical Systems
- **Zenodo record:** [22845484](https://zenodo.org/records/22845484)
- **DOI:** [10.5281/zenodo.22845484](https://doi.org/10.5281/zenodo.22845484)
- **Related base OEIS entry:** [A397904](https://oeis.org/A397904)-
- **Base publication:** [Zenodo 22829703](https://zenodo.org/records/22829703)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Published manuscript:** [PDF](Farhad_Banazadeh_Zenodo22845484_7r_Scaled_Family_7k_pm_1_over6_Collatz_Type_Map.pdf)

## 1. Research Overview

This research develops the complete infinite family of scaled dynamical systems associated with the reduced ternary (7k ± 1)/6 Collatz-type map on positive integers coprime to 6.

The family is obtained by simultaneously scaling the arithmetic state space and the residue-dependent additive correction by nonnegative integer powers of 7.

The publication establishes:

- Exact preservation of branch residues modulo 6.
- Closed scaled arithmetic domains.
- Exact affine numerator factorization.
- Complete 2-adic and 3-adic valuation invariance.
- Exact algebraic conjugacy at every nonnegative integer scale.
- All-iterate correspondence.
- Mutual conjugacy between arbitrary scale levels.
- Directed functional-graph isomorphism.
- Uniqueness of the fixed point at every scale.
- Exact transport of periodic orbits and minimal periods.
- Scaled Diophantine cycle identities.
- Exact inverse-branch conditions.
- Predecessor-tree isomorphism.
- First-descent stopping-time invariance.
- Total stopping-time invariance.
- Preservation of valuation words.
- Homogeneous orbit-statistic transport.
- Preservation of normalized trajectory geometry.
- Exact relative-density invariance.
- Preservation of heuristic logarithmic drift.
- Transfer of the exhaustive finite verification below 10¹¹.
- Transfer of all principal computational records.
- Equivalence of global convergence conjectures across all scale levels.

The central mathematical theorem is

```math
\boxed{T_r(7^r n)=7^r T_0(n)}
```

The corresponding all-iterate identity is

```math
\boxed{T_r^j(7^r n)=7^r T_0^j(n)}
```

These identities establish that every corresponding scaled trajectory is an exact scaled copy of its normalized base trajectory.

The completed base verification of 33,333,333,333 admissible starting integers transfers algebraically to every scale level.

The unrestricted global convergence conjecture remains open.

## 2. Definition of the Base Arithmetic Domain

Define the positive-integer arithmetic domain

```math
D=\{n\in\mathbb{Z}_{>0}:\gcd(n,6)=1\}.
```

Equivalently,

```math
D=\{n\in\mathbb{Z}_{>0}:n\equiv1\text{ or }5\pmod{6}\}.
```

The admissible states are therefore precisely the positive integers that are divisible by neither 2 nor 3.

The first admissible states are

```math
1,5,7,11,13,17,19,23,25,29,31,35,\ldots
```

The natural density of the base domain among positive integers is

```math
\frac{\varphi(6)}{6}=\frac13.
```

Here, the arithmetic domain is an essential component of the dynamical system.

The reduced map is not defined as an unrestricted iteration on all positive integers.

## 3. Residue-Dependent Sign Rule

For every admissible state n, define the sign selector

```math
\varepsilon(n)=\begin{cases}-1,&n\equiv1\pmod{6},\\+1,&n\equiv5\pmod{6}.\end{cases}
```

The base affine numerator is

```math
N_0(n)=7n+\varepsilon(n).
```

The corresponding initial quotient is

```math
G_0(n)=\frac{7n+\varepsilon(n)}{6}.
```

The two admissible branches are:

| Residue modulo 6 | Sign | Affine numerator | Initial quotient |
|---:|---:|---|---|
| 1 | −1 | 7n − 1 | (7n − 1)/6 |
| 5 | +1 | 7n + 1 | (7n + 1)/6 |

Both branches guarantee divisibility of the affine numerator by 6.

Indeed,

```math
7n-1\equiv0\pmod{6}\qquad\text{if }n\equiv1\pmod{6},
```

and

```math
7n+1\equiv0\pmod{6}\qquad\text{if }n\equiv5\pmod{6}.
```

Thus every admissible affine numerator contains at least one factor of 2 and one factor of 3.

## 4. Complete (2, 3)-Adic Reduction

For a positive integer m, let

```math
\nu_2(m)=\max\{a\geq0:2^a\mid m\},
```

and

```math
\nu_3(m)=\max\{b\geq0:3^b\mid m\}.
```

Define the complete reduction operator

```math
R_{2,3}(m)=\frac{m}{2^{\nu_2(m)}3^{\nu_3(m)}}.
```

For the base affine numerator, define

```math
a_0(n)=\nu_2(N_0(n)),\qquad b_0(n)=\nu_3(N_0(n)).
```

The fully reduced base map is

```math
\boxed{T_0(n)=\frac{7n+\varepsilon(n)}{2^{a_0(n)}3^{b_0(n)}}}
```

Equivalently,

```math
T_0(n)=R_{2,3}\left(\frac{7n+\varepsilon(n)}{6}\right).
```

Each reduced iteration consists of:

1. Selecting the correct sign according to the residue modulo 6.
2. Applying the corresponding affine numerator.
3. Removing every factor of 2.
4. Removing every factor of 3.

The order of the complete prime-factor removal does not affect the resulting reduced state.

Throughout this research, a reduced step means one complete application of the fully reduced map.

The valuations a and b refer to the full affine numerator, including the mandatory factors contained in the initial denominator 6.

## 5. Base Closure and Arithmetic Invariance

**Proposition — Base closure.**

For every admissible state,

```math
a_0(n)\geq1,\qquad b_0(n)\geq1.
```

After complete reduction,

```math
\gcd(T_0(n),6)=1.
```

Consequently,

```math
\boxed{T_0(D)\subseteq D}
```

The base system is a closed discrete dynamical system.

Every subsequent iterate remains a positive integer coprime to 6.

For example,

| Base state | Affine numerator | Full valuation pair | Reduced output |
|---:|---:|---|---:|
| 1 | 6 | (1, 1) | 1 |
| 5 | 36 | (2, 2) | 1 |
| 7 | 48 | (4, 1) | 1 |
| 11 | 78 | (1, 1) | 13 |
| 13 | 90 | (1, 2) | 5 |
| 17 | 120 | (3, 1) | 5 |
| 19 | 132 | (2, 1) | 11 |
| 23 | 162 | (1, 4) | 1 |

These examples illustrate the residue-dependent growth rule followed by complete prime-adic reduction.

## 6. Definition of the 7ʳ-Scaled Family

For every nonnegative integer scale level,

```math
r\in\mathbb{Z}_{\geq0},
```

define the scaled arithmetic domain

```math
\boxed{D_r=7^rD}
```

Equivalently,

```math
D_r=\{7^rn:n\in D\}.
```

Every scaled state has a unique normalized coordinate

```math
n=\frac{x}{7^r}\in D.
```

The scaled affine numerator is

```math
N_r(x)=7x+7^r\varepsilon(x).
```

Its residue-dependent representation is

```math
N_r(x)=\begin{cases}7x-7^r,&x\equiv1\pmod{6},\\7x+7^r,&x\equiv5\pmod{6}.\end{cases}
```

Define the complete scaled valuations

```math
a_r(x)=\nu_2(N_r(x)),\qquad b_r(x)=\nu_3(N_r(x)).
```

The fully reduced scaled map is

```math
\boxed{T_r(x)=\frac{7x+7^r\varepsilon(x)}{2^{a_r(x)}3^{b_r(x)}}}
```

Equivalently,

```math
T_r(x)=R_{2,3}\left(\frac{7x+7^r\varepsilon(x)}{6}\right).
```

Selected members of the infinite family are:

| Scale level | Scale factor | Initial affine branches | Fixed point |
|---:|---:|---|---:|
| 0 | 1 | (7k ± 1)/6 | 1 |
| 1 | 7 | (7k ± 7)/6 | 7 |
| 2 | 49 | (7k ± 49)/6 | 49 |
| 3 | 343 | (7k ± 343)/6 | 343 |
| 4 | 2,401 | (7k ± 2,401)/6 | 2,401 |
| 5 | 16,807 | (7k ± 16,807)/6 | 16,807 |
| r | 7ʳ | (7k ± 7ʳ)/6 | 7ʳ |

Every initial affine operation is followed by complete removal of all remaining factors of 2 and 3.

At scale level zero, the original base map is recovered.

## 7. Exact Branch-Residue Preservation

The fundamental congruence underlying the scaled family is

```math
7\equiv1\pmod{6}.
```

Therefore, for every nonnegative integer r,

```math
7^r\equiv1\pmod{6}.
```

For corresponding states,

```math
x=7^rn,
```

one obtains

```math
x\equiv n\pmod{6}.
```

Consequently,

```math
\boxed{\varepsilon(7^rn)=\varepsilon(n)}
```

Multiplication by the scale factor preserves both admissible residue classes.

It also preserves the residue-dependent sign exactly.

The base and scaled trajectories therefore select the same affine branch at every corresponding iteration.

## 8. Exact Affine Numerator Factorization

**Lemma — Affine factorization.**

For every nonnegative integer r and every admissible base state n,

```math
\boxed{N_r(7^rn)=7^rN_0(n)}
```

Using residue preservation,

```math
N_r(7^rn)=7(7^rn)+7^r\varepsilon(n).
```

Factoring out the scale gives

```math
N_r(7^rn)=7^r(7n+\varepsilon(n)).
```

Hence,

```math
N_r(7^rn)=7^rN_0(n).
```

This is an exact integer identity.

No limiting argument, probabilistic assumption, or computational approximation is required.

The scaled affine numerator is precisely the original affine numerator multiplied by the scale factor.

## 9. Complete 2-Adic and 3-Adic Valuation Invariance

Since

```math
\gcd(7^r,6)=1,
```

multiplication by 7ʳ introduces neither a factor of 2 nor a factor of 3.

For every nonzero integer m,

```math
\nu_2(7^rm)=\nu_2(m),
```

and

```math
\nu_3(7^rm)=\nu_3(m).
```

Applying these identities to the exact affine factorization gives

```math
\nu_2(N_r(7^rn))=\nu_2(N_0(n)),
```

and

```math
\nu_3(N_r(7^rn))=\nu_3(N_0(n)).
```

Consequently,

```math
\boxed{a_r(7^rn)=a_0(n)}
```

and

```math
\boxed{b_r(7^rn)=b_0(n)}
```

Thus corresponding base and scaled iterations remove exactly the same powers of 2 and 3.

The entire ordered valuation pair is invariant under scaling.

## 10. Exact Algebraic Conjugacy

Define the scaling bijection

```math
\Phi_r:D\longrightarrow D_r
```

by

```math
\Phi_r(n)=7^rn.
```

Its inverse is

```math
\Phi_r^{-1}(x)=\frac{x}{7^r}.
```

**Theorem — One-step algebraic conjugacy.**

For every nonnegative integer r and every n in D,

```math
\boxed{T_r(7^rn)=7^rT_0(n)}
```

**Proof.**

By the definition of the scaled map,

```math
T_r(7^rn)=\frac{N_r(7^rn)}{2^{a_r(7^rn)}3^{b_r(7^rn)}}.
```

Using affine factorization and valuation invariance,

```math
T_r(7^rn)=\frac{7^rN_0(n)}{2^{a_0(n)}3^{b_0(n)}}.
```

Therefore,

```math
T_r(7^rn)=7^rT_0(n).
```

Equivalently,

```math
\boxed{T_r\circ\Phi_r=\Phi_r\circ T_0}
```

and

```math
T_r=\Phi_r\circ T_0\circ\Phi_r^{-1}.
```

This establishes exact algebraic conjugacy between the base and scaled dynamical systems.

**Corollary — Scaled closure.**

```math
T_r(D_r)\subseteq D_r.
```

Every scaled trajectory remains inside its corresponding scaled arithmetic domain.

## 11. All-Iterate Correspondence

The one-step conjugacy extends to every nonnegative iteration index.

**Theorem — All iterates.**

For every r and j greater than or equal to zero,

```math
\boxed{T_r^j(7^rn)=7^rT_0^j(n)}
```

The case j = 0 follows immediately from the identity map.

Suppose the identity holds at iteration j.

Then

```math
T_r^{j+1}(7^rn)=T_r(7^rT_0^j(n)).
```

Applying one-step conjugacy gives

```math
T_r^{j+1}(7^rn)=7^rT_0^{j+1}(n).
```

The result follows by induction.

Writing

```math
n_j=T_0^j(n_0),\qquad x_j=T_r^j(7^rn_0),
```

every corresponding trajectory satisfies

```math
\boxed{x_j=7^rn_j}
```

This exact relation holds at every iteration, not merely at the initial and terminal states.

## 12. Mutual Conjugacy and Functional-Graph Isomorphism

For any two nonnegative scale levels r and s, define

```math
\Psi_{r,s}:D_r\longrightarrow D_s
```

by

```math
\Psi_{r,s}(7^rn)=7^sn.
```

This is a bijection satisfying

```math
T_s\circ\Psi_{r,s}=\Psi_{r,s}\circ T_r.
```

Equivalently,

```math
\Psi_{r,s}=\Phi_s\circ\Phi_r^{-1}.
```

Thus all members of the scaled family are mutually conjugate.

Let the base directed functional graph be

```math
\mathcal{G}_0=(D,\{(n,T_0(n)):n\in D\}).
```

Let the corresponding scaled functional graph be

```math
\mathcal{G}_r=(D_r,\{(x,T_r(x)):x\in D_r\}).
```

The scaling bijection establishes

```math
\boxed{\mathcal{G}_0\cong\mathcal{G}_r}
```

The correspondence preserves:

- Directed edges.
- In-degree within the arithmetic domain.
- Connected-component structure.
- Fixed points.
- Periodic orbits.
- Minimal cycle periods.
- Preperiod lengths.
- Predecessor relationships.
- Basin structure.
- First-repeat indices whenever repetition occurs.
- Nonconvergent orbit structure.

The scaled systems contain identical normalized functional-graph structure.

## 13. Unique Fixed Point at Every Scale

**Proposition — Unique base fixed point.**

The only fixed point of the base reduced map in D is 1.

Suppose

```math
T_0(n)=n.
```

Then

```math
(2^a3^b-7)n=\varepsilon(n),\qquad a,b\geq1.
```

Since the right-hand side is either −1 or +1 and n is a positive integer, necessarily

```math
n=1.
```

At n = 1, the sign is negative, so

```math
2^a3^b-7=-1.
```

Therefore,

```math
2^a3^b=6.
```

This forces

```math
a=b=1.
```

Conversely,

```math
T_0(1)=\frac{7-1}{2\cdot3}=1.
```

Thus the base fixed point is unique.

**Corollary — Unique scaled fixed point.**

By exact conjugacy,

```math
\boxed{T_r(7^r)=7^r}
```

Moreover,

```math
T_r(x)=x\iff x=7^r,\qquad x\in D_r.
```

The unique fixed point at scale r is therefore 7ʳ.

This uniqueness theorem concerns fixed points, meaning periodic orbits of minimal period one.

It does not exclude hypothetical nontrivial cycles of longer periods.

## 14. Exact Cycle Transport and Minimal-Period Invariance

Suppose a base state belongs to a periodic orbit of minimal period L.

Then

```math
T_0^L(n)=n.
```

Applying all-iterate conjugacy gives

```math
T_r^L(7^rn)=7^rT_0^L(n)=7^rn.
```

If the scaled orbit had a smaller positive period, applying the inverse scaling bijection would give the same smaller period in the base system.

Consequently, the minimal periods are identical.

Every base periodic orbit

```math
(n_0,n_1,\ldots,n_{L-1})
```

corresponds to the scaled periodic orbit

```math
(7^rn_0,7^rn_1,\ldots,7^rn_{L-1}).
```

Thus

```math
\boxed{\text{Base cycles}\longleftrightarrow\text{Scaled cycles}}
```

The existence of a nontrivial cycle at any scale is equivalent to the existence of a nontrivial cycle in the base system.

Scaling introduces no new normalized cycle structure.

## 15. Exact Scaled Diophantine Cycle Identity

Suppose a scaled periodic orbit has length L.

For each iteration, write

```math
q_i=2^{a_i}3^{b_i},\qquad a_i,b_i\geq1.
```

The reduced recurrence is

```math
q_ix_{i+1}=7x_i+7^r\varepsilon_i.
```

Define

```math
Q_j=\prod_{i=0}^{j-1}q_i,\qquad Q_0=1,\qquad Q=Q_L.
```

Successive substitution gives

```math
Qx_L=7^Lx_0+7^r\sum_{j=0}^{L-1}7^{L-1-j}\varepsilon_jQ_j.
```

Since a periodic orbit satisfies

```math
x_L=x_0,
```

the exact scaled cycle identity is

```math
\boxed{(Q-7^L)x_0=7^r\sum_{j=0}^{L-1}7^{L-1-j}\varepsilon_jQ_j}
```

By unique prime factorization,

```math
Q=2^{\sum_i a_i}3^{\sum_i b_i}\neq7^L
```

for every positive cycle length L.

Therefore,

```math
x_0=7^r\frac{\sum_{j=0}^{L-1}7^{L-1-j}\varepsilon_jQ_j}{Q-7^L}.
```

Writing

```math
x_0=7^rn_0
```

and dividing by the scale factor gives

```math
(Q-7^L)n_0=\sum_{j=0}^{L-1}7^{L-1-j}\varepsilon_jQ_j.
```

This is exactly the base Diophantine cycle identity.

The scaled cycle equation contains no new normalized cycle arithmetic.

Unlike an exclusively positive-correction map, the signed sum in this cycle identity is not automatically positive.

Its sign must be consistent with the denominator and the positivity of the cycle state.

## 16. Exact Inverse Branches

Let y be an admissible scaled output and suppose

```math
T_r(x)=y.
```

For integers a and b satisfying

```math
a,b\geq1,
```

put

```math
q=2^a3^b.
```

The inverse relation is

```math
qy=7x+7^r\varepsilon.
```

Solving for the predecessor gives

```math
x=\frac{qy-7^r\varepsilon}{7}.
```

The two formal inverse branches are:

```math
x=\frac{2^a3^by+7^r}{7},\qquad\varepsilon=-1,
```

and

```math
x=\frac{2^a3^by-7^r}{7},\qquad\varepsilon=+1.
```

The first branch requires

```math
x\equiv1\pmod{6}.
```

The second branch requires

```math
x\equiv5\pmod{6}.
```

For a corresponding normalized output,

```math
y=7^rz,
```

the normalized predecessor formula becomes

```math
\frac{x}{7^r}=\frac{qz-\varepsilon}{7}.
```

The necessary and sufficient normalized integrality condition is

```math
\boxed{qz\equiv\varepsilon\pmod{7}}
```

Equivalently,

```math
2^a3^bz\equiv-1\pmod{7}
```

for the negative-sign branch, and

```math
2^a3^bz\equiv+1\pmod{7}
```

for the positive-sign branch.

Because z belongs to D and a and b are at least one, a normalized integral candidate is positive and has the required residue modulo 6.

The exact valuation pair is also recovered because z is coprime to both 2 and 3.

For scale levels greater than zero, ordinary integrality of x alone is insufficient.

The predecessor must belong to the correct scaled domain.

## 17. Inverse-Branch Arithmetic and Predecessor-Tree Isomorphism

The multiplicative orders of 2 and 3 modulo 7 are

```math
\mathrm{ord}_7(2)=3,\qquad \mathrm{ord}_7(3)=6.
```

Therefore, the inverse-branch congruence conditions depend periodically on

```math
a\bmod 3,\qquad b\bmod 6.
```

The residue table for the product of the prime powers is:

| a mod 3 / b mod 6 | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|---:|
| 0 | 1 | 3 | 2 | 6 | 4 | 5 |
| 1 | 2 | 6 | 4 | 5 | 1 | 3 |
| 2 | 4 | 5 | 1 | 3 | 2 | 6 |

Each entry represents

```math
2^a3^b\bmod 7.
```

The scale factor changes the absolute predecessor magnitudes but not the admissible exponent-pair structure.

Define the predecessor set of a base state z by

```math
\mathrm{Pred}_0(z)=\{n\in D:T_0(n)=z\}.
```

Similarly, define the predecessor set of a scaled state y by

```math
\mathrm{Pred}_r(y)=\{x\in D_r:T_r(x)=y\}.
```

Exact conjugacy gives

```math
\boxed{\mathrm{Pred}_r(7^rz)=7^r\mathrm{Pred}_0(z)}
```

Iterating this correspondence establishes isomorphism of the complete predecessor structures at every depth.

In particular, the basin of the base fixed point corresponds bijectively to the basin of the scaled fixed point.

## 18. First-Descent Stopping-Time Invariance

Define the base first-descent stopping time by

```math
\sigma_0(n)=\min\{j\geq1:T_0^j(n)\lt n\},
```

whenever such an index exists.

For the scaled system, define

```math
\sigma_r(x)=\min\{j\geq1:T_r^j(x)\lt x\}.
```

For corresponding starting states,

```math
x=7^rn,
```

all-iterate conjugacy gives

```math
T_r^j(7^rn)=7^rT_0^j(n).
```

Since the scale factor is strictly positive,

```math
T_r^j(7^rn)\lt7^rn\iff T_0^j(n)\lt n.
```

Consequently,

```math
\boxed{\sigma_r(7^rn)=\sigma_0(n)}
```

whenever either stopping time exists.

If the first lower base value is

```math
m=T_0^{\sigma_0(n)}(n),
```

then the corresponding first lower scaled value is

```math
T_r^{\sigma_r(7^rn)}(7^rn)=7^rm.
```

First-descent times are invariant.

First-lower magnitudes scale by 7ʳ.

The fixed point itself has no strict first descent.

## 19. Total Stopping-Time Invariance

Define the base total time to the fixed point by

```math
\tau_0(n)=\min\{j\geq0:T_0^j(n)=1\},
```

whenever the orbit reaches 1.

Define the corresponding scaled total time by

```math
\tau_r(x)=\min\{j\geq0:T_r^j(x)=7^r\}.
```

By exact all-iterate correspondence,

```math
T_r^j(7^rn)=7^r\iff T_0^j(n)=1.
```

Therefore,

```math
\boxed{\tau_r(7^rn)=\tau_0(n)}
```

The number of reduced iterations required to reach the fixed point is independent of the scale level.

The first-descent stopping time and the total stopping time are distinct dynamical statistics.

Both are preserved exactly under scaling.

## 20. Peak Geometry and Homogeneous Orbit Statistics

For corresponding finite trajectory segments,

```math
x_j=7^rn_j,\qquad 0\leq j\leq J.
```

The absolute reduced peak satisfies

```math
\max_{0\leq j\leq J}x_j=7^r\max_{0\leq j\leq J}n_j.
```

The first index attaining the maximum is unchanged.

Moreover,

```math
\frac{x_j}{x_0}=\frac{n_j}{n_0}.
```

Consequently,

```math
\boxed{\frac{\max_jx_j}{x_0}=\frac{\max_jn_j}{n_0}}
```

The normalized peak-to-start ratio is invariant.

More generally, suppose a finite-trajectory statistic F is homogeneous of degree d:

```math
F(cz_0,\ldots,cz_J)=c^dF(z_0,\ldots,z_J).
```

Then

```math
\boxed{F(x_0,\ldots,x_J)=7^{rd}F(n_0,\ldots,n_J)}
```

This establishes exact homogeneous orbit-statistic transport.

| Trajectory statistic | Scaling behavior |
|---|---|
| Absolute states | Multiplied by 7ʳ |
| Absolute peak | Multiplied by 7ʳ |
| First lower value | Multiplied by 7ʳ |
| Minimum state | Multiplied by 7ʳ |
| Arithmetic mean of states | Multiplied by 7ʳ |
| Range of states | Multiplied by 7ʳ |
| Peak-to-start ratio | Invariant |
| Peak position | Invariant |
| First-descent time | Invariant |
| Total stopping time | Invariant |
| Minimal cycle period | Invariant |
| Coordinatewise order relations | Invariant |

The scale parameter changes absolute magnitudes without changing normalized orbit geometry.

## 21. Valuation Words and Relative-Density Invariance

For corresponding trajectory states,

```math
x_j=7^rn_j,
```

the complete valuation pairs satisfy

```math
(a_r(x_j),b_r(x_j))=(a_0(n_j),b_0(n_j)).
```

Consequently, the complete symbolic valuation word is invariant.

For any matched finite trajectory segment,

```math
\sum_{j=0}^{J-1}a_r(x_j)=\sum_{j=0}^{J-1}a_0(n_j),
```

and

```math
\sum_{j=0}^{J-1}b_r(x_j)=\sum_{j=0}^{J-1}b_0(n_j).
```

The corresponding logarithmic prime-power removal is also unchanged.

For the base natural-residue model, the marginal valuation distributions are

```math
\Pr(a=k)=2^{-k},\qquad k\geq1,
```

and

```math
\Pr(b=\ell)=\frac{2}{3^\ell},\qquad\ell\geq1.
```

The tail distributions are

```math
\Pr(a\geq k)=2^{1-k},
```

and

```math
\Pr(b\geq\ell)=3^{1-\ell}.
```

At fixed finite valuation resolution, the Chinese remainder theorem gives the joint distribution

```math
\boxed{\Pr(a=k,b=\ell)=\frac{2}{2^k3^\ell}}
```

Selected joint residue densities are:

| Valuation pair | Relative density | Approximate multiplier |
|---|---:|---:|
| (1, 1) | 1/3 | 7/6 |
| (1, 2) | 1/9 | 7/18 |
| (2, 1) | 1/6 | 7/12 |
| (2, 2) | 1/18 | 7/36 |
| (3, 1) | 1/12 | 7/24 |
| (1, 3) | 1/27 | 7/54 |

The expected valuations are

```math
\mathbb{E}[a]=2,
```

and

```math
\mathbb{E}[b]=\frac32.
```

For a subset of the scaled domain, define the corresponding relative density by

```math
\delta_r(A_r)=\lim_{X\to\infty}\frac{\left|\{x\in A_r:x\lt7^rX\}\right|}{\left|\{x\in D_r:x\lt7^rX\}\right|},
```

whenever the limit exists.

Under normalization, both counting expressions reduce exactly to their base-domain counterparts.

Thus every fixed finite valuation condition has the same relative density at every scale.

The fixed-resolution density laws are exact.

Independence between successive states along a trajectory is a separate heuristic assumption.

## 22. Exact Normalized Multipliers and Heuristic Drift

For a corresponding scaled state,

```math
x=7^rn,
```

the exact one-step multiplier is

```math
\frac{T_r(x)}{x}=\frac{7+\varepsilon(x)7^r/x}{2^{a_r(x)}3^{b_r(x)}}.
```

Using normalization and valuation invariance,

```math
\frac{T_r(x)}{x}=\frac{7+\varepsilon(n)/n}{2^{a_0(n)}3^{b_0(n)}}.
```

Therefore,

```math
\boxed{\frac{T_r(x)}{x}=\frac{T_0(n)}{n}}
```

The normalized one-step ratio is exactly invariant.

For large normalized states, the idealized multiplicative factor is

```math
M=\frac{7}{2^a3^b}.
```

The corresponding logarithmic increment is approximately

```math
\Delta\log=\log7-a\log2-b\log3.
```

Using the residue-model means,

```math
\mathbb{E}[\Delta\log]=\log7-2\log2-\frac32\log3.
```

Numerically,

```math
\mathbb{E}[\Delta\log]\approx-1.0883026451.
```

The geometric typical multiplier is

```math
\exp(\mathbb{E}[\Delta\log])=\frac{7}{4\cdot3^{3/2}}\approx0.3367876570.
```

Furthermore,

```math
\mathbb{E}[2^{-a}]=\frac13,
```

and

```math
\mathbb{E}[3^{-b}]=\frac14.
```

By the joint residue-density factorization,

```math
\boxed{\mathbb{E}[M]=\frac7{12}}
```

Numerically,

```math
\mathbb{E}[M]\approx0.5833333333.
```

The only asymptotically expanding valuation pair is

```math
(a,b)=(1,1).
```

Its approximate multiplier is

```math
\frac76>1.
```

Its residue-model probability is

```math
\Pr(a=1,b=1)=\frac13.
```

Every other valuation pair has denominator at least 12 and is asymptotically contracting.

| Residue-model statistic | Value at every scale |
|---|---:|
| Expected 2-adic valuation | 2 |
| Expected 3-adic valuation | 1.5 |
| Asymptotic expansion probability | 1/3 |
| Asymptotic contraction probability | 2/3 |
| Arithmetic mean multiplier | 7/12 |
| Mean logarithmic increment | Approximately −1.08830 |
| Geometric typical multiplier | Approximately 0.33679 |

### Correct Asymptotic Variable

The additive correction relative to the principal affine term is

```math
\frac{7^r\varepsilon(x)}{7x}=\frac{\varepsilon(n)}{7n}.
```

Therefore, the relevant asymptotic variable is

```math
n=\frac{x}{7^r}\longrightarrow\infty.
```

Large absolute scaled states do not necessarily correspond to large normalized states.

The negative residue-model drift provides a statistical explanation of observed contraction.

It does not constitute a proof of universal convergence.

## 23. Critical Zero-Drift Balance for Hypothetical Cycles

For a finite scaled trajectory, the recurrence gives

```math
\log\frac{x_{i+1}}{x_i}=\log7-a_i\log2-b_i\log3+\log\left(1+\frac{7^r\varepsilon_i}{7x_i}\right).
```

Summing over L iterations yields

```math
\log\frac{x_L}{x_0}=\sum_{i=0}^{L-1}\left[\log7-a_i\log2-b_i\log3+\log\left(1+\frac{7^r\varepsilon_i}{7x_i}\right)\right].
```

For a periodic orbit,

```math
x_L=x_0.
```

Hence every hypothetical period-L cycle must satisfy the exact balance equation

```math
\frac1L\sum_{i=0}^{L-1}(a_i\log2+b_i\log3)=\log7+\frac1L\sum_{i=0}^{L-1}\log\left(1+\frac{7^r\varepsilon_i}{7x_i}\right).
```

Writing

```math
x_i=7^rn_i
```

reduces the correction term to

```math
\log\left(1+\frac{\varepsilon_i}{7n_i}\right).
```

Thus the scaled critical-balance equation is identical to the base equation after normalization.

For a hypothetical cycle with large normalized states, the average logarithmic removal weight must be close to

```math
\log7\approx1.94591.
```

The residue-model mean removal weight is

```math
2\log2+\frac32\log3\approx3.03421.
```

The difference is approximately

```math
1.08830.
```

This statistical gap is invariant across all scale levels.

The critical-balance identity is exact, but its probabilistic interpretation does not exclude all hypothetical nontrivial cycles.

## 24. Transfer of the Exhaustive Finite Verification Below 10¹¹

The preceding base publication exhaustively examined every admissible starting integer satisfying

```math
1\leq n\lt10^{11},\qquad\gcd(n,6)=1.
```

The number of admissible starting states was exactly

```math
33{,}333{,}333{,}333.
```

Every tested starting state reached the base fixed point 1.

No nontrivial cycle and no unresolved trajectory were reported.

For every fixed scale level r, define

```math
S_r(10^{11})=\{7^rn:1\leq n\lt10^{11},\ \gcd(n,6)=1\}.
```

This finite set is contained in the scaled arithmetic domain.

Its cardinality is

```math
|S_r(10^{11})|=33{,}333{,}333{,}333.
```

**Theorem — Finite verification transfer.**

For every nonnegative integer r and every corresponding verified scaled starting state, there exists a nonnegative integer j such that

```math
\boxed{T_r^j(x)=7^r}
```

Indeed, the inherited base computation establishes

```math
T_0^j(n)=1
```

for some j.

Exact conjugacy then gives

```math
T_r^j(7^rn)=7^rT_0^j(n)=7^r.
```

The corresponding scaled trajectories have exactly the same reduced stopping times as their normalized base trajectories.

This theorem transfers the completed finite base computation simultaneously to every scale.

It does not claim that a new exhaustive 33-billion-start computation was independently performed for each r.

## 25. Principal Inherited Computational Records

The following records originate from the completed base verification.

| Base verification quantity | Result |
|---|---:|
| Strict upper cutoff | 100,000,000,000 |
| Admissible starts | 33,333,333,333 |
| Starts reaching 1 | 33,333,333,333 |
| Detected nontrivial cycles | 0 |
| Unresolved trajectories | 0 |
| Safety cap | 1,000,000 reduced steps |
| Maximum first-descent time | 35 |
| Start attaining maximum first descent | 7,449,779,881 |
| Corresponding first lower value | 237,507,511 |
| Maximum total steps to 1 | 77 |
| Start attaining maximum total time | 62,073,713,149 |
| Largest reduced peak | 1,830,618,509,383 |
| Start producing largest peak | 97,860,819,035 |
| Step of largest peak | 19 |

The corresponding scaled records are:

| Scaled verification quantity | Result |
|---|---|
| Number of corresponding starts | 33,333,333,333 |
| Corresponding absolute cutoff | 7ʳ × 100,000,000,000 |
| Unique fixed point | 7ʳ |
| Starts reaching the fixed point | 33,333,333,333 |
| Detected nontrivial cycles | 0 |
| Unresolved trajectories | 0 |
| Maximum first-descent time | 35 |
| First-descent record start | 7ʳ × 7,449,779,881 |
| First lower value | 7ʳ × 237,507,511 |
| Maximum total stopping time | 77 |
| Total-time record start | 7ʳ × 62,073,713,149 |
| Largest reduced peak | 7ʳ × 1,830,618,509,383 |
| Peak record start | 7ʳ × 97,860,819,035 |
| Step of largest peak | 19 |

All time-based records remain invariant.

All absolute magnitude records acquire the factor 7ʳ.

### Explicit Scaled First-Descent and Total-Time Records

| r | Scale factor | First-descent record start | First lower value | Total-time record start |
|---:|---:|---:|---:|---:|
| 0 | 1 | 7,449,779,881 | 237,507,511 | 62,073,713,149 |
| 1 | 7 | 52,148,459,167 | 1,662,552,577 | 434,515,992,043 |
| 2 | 49 | 365,039,214,169 | 11,637,868,039 | 3,041,611,944,301 |
| 3 | 343 | 2,555,274,499,183 | 81,465,076,273 | 21,291,283,610,107 |

The corresponding stopping times remain 35 and 77, respectively.

### Explicit Scaled Peak Records

| r | Peak record start | Largest reduced peak | Peak step |
|---:|---:|---:|---:|
| 0 | 97,860,819,035 | 1,830,618,509,383 | 19 |
| 1 | 685,025,733,245 | 12,814,329,565,681 | 19 |
| 2 | 4,795,180,132,715 | 89,700,306,959,767 | 19 |
| 3 | 33,566,260,929,005 | 627,902,148,718,369 | 19 |

These records are inherited by exact algebraic transport.

## 26. Transferred Top-Ten First-Descent Records

The ten first-descent records reported in the base publication transfer term by term.

Every starting magnitude and first-lower magnitude is multiplied by 7ʳ.

The first-descent stopping time remains unchanged.

| Rank | Scaled starting value | First-descent time | Scaled first lower value |
|---:|---|---:|---|
| 1 | 7ʳ × 7,449,779,881 | 35 | 7ʳ × 237,507,511 |
| 2 | 7ʳ × 8,691,409,861 | 34 | 7ʳ × 237,507,511 |
| 3 | 7ʳ × 10,139,978,171 | 33 | 7ʳ × 237,507,511 |
| 4 | 7ʳ × 6,230,614,679 | 31 | 7ʳ × 3,859,936,355 |
| 5 | 7ʳ × 9,513,522,709 | 31 | 7ʳ × 3,929,156,705 |
| 6 | 7ʳ × 36,542,777,617 | 30 | 7ʳ × 2,156,063,293 |
| 7 | 7ʳ × 46,837,960,621 | 30 | 7ʳ × 11,053,960,777 |
| 8 | 7ʳ × 66,177,594,361 | 30 | 7ʳ × 35,140,944,995 |
| 9 | 7ʳ × 4,740,497,065 | 29 | 7ʳ × 2,157,642,821 |
| 10 | 7ʳ × 13,127,221,081 | 29 | 7ʳ × 7,966,493,509 |

The maximum inherited first-descent stopping time is

```math
\boxed{\sigma_{\max}=35}
```

The record starting value at scale r is

```math
n_{\sigma,r}=7^r\cdot7{,}449{,}779{,}881.
```

Its corresponding first lower value is

```math
m_{\sigma,r}=7^r\cdot237{,}507{,}511.
```

The complete normalized trajectory and its first-descent index remain unchanged.

## 27. Transferred Top-Ten Total-Time Records

The following total stopping-time records are inherited from the base computation.

| Rank | Scaled starting value | Total reduced steps to 7ʳ |
|---:|---|---:|
| 1 | 7ʳ × 62,073,713,149 | 77 |
| 2 | 7ʳ × 72,419,332,007 | 76 |
| 3 | 7ʳ × 81,452,110,031 | 76 |
| 4 | 7ʳ × 96,238,245,817 | 76 |
| 5 | 7ʳ × 56,326,147,045 | 75 |
| 6 | 7ʳ × 56,326,147,075 | 75 |
| 7 | 7ʳ × 56,326,147,117 | 75 |
| 8 | 7ʳ × 71,390,734,667 | 75 |
| 9 | 7ʳ × 84,489,220,667 | 75 |
| 10 | 7ʳ × 84,489,220,675 | 75 |

The maximum inherited total stopping time is

```math
\boxed{\tau_{\max}=77}
```

The corresponding scaled starting value is

```math
n_{\tau,r}=7^r\cdot62{,}073{,}713{,}149.
```

By exact conjugacy,

```math
T_r^{77}(n_{\tau,r})=7^r.
```

No earlier iterate of this corresponding trajectory reaches the scaled fixed point.

The total stopping-time record remains invariant at every scale.

## 28. Transferred Top-Ten Reduced-Peak Records

Every absolute reduced peak and its corresponding starting state acquire the scale factor.

Peak positions remain unchanged.

| Rank | Scaled starting value | Scaled reduced peak | Peak step |
|---:|---|---|---:|
| 1 | 7ʳ × 97,860,819,035 | 7ʳ × 1,830,618,509,383 | 19 |
| 2 | 7ʳ × 71,545,403,027 | 7ʳ × 1,821,647,393,467 | 21 |
| 3 | 7ʳ × 83,469,636,865 | 7ʳ × 1,821,647,393,467 | 20 |
| 4 | 7ʳ × 97,381,243,009 | 7ʳ × 1,821,647,393,467 | 19 |
| 5 | 7ʳ × 85,951,943,053 | 7ʳ × 1,737,595,384,783 | 24 |
| 6 | 7ʳ × 87,259,995,793 | 7ʳ × 1,632,315,823,655 | 19 |
| 7 | 7ʳ × 99,142,968,755 | 7ʳ × 1,589,659,583,891 | 18 |
| 8 | 7ʳ × 98,873,504,063 | 7ʳ × 1,585,338,983,705 | 18 |
| 9 | 7ʳ × 98,372,066,051 | 7ʳ × 1,577,298,920,429 | 18 |
| 10 | 7ʳ × 97,915,095,145 | 7ʳ × 1,569,971,843,285 | 18 |

The largest inherited scaled reduced peak is

```math
\boxed{P_r=7^r\cdot1{,}830{,}618{,}509{,}383}
```

The corresponding scaled starting value is

```math
n_{P,r}=7^r\cdot97{,}860{,}819{,}035.
```

The peak is first reached at reduced iteration 19.

The normalized peak ratio is

```math
\frac{P_r}{n_{P,r}}=\frac{1{,}830{,}618{,}509{,}383}{97{,}860{,}819{,}035}.
```

This ratio is independent of the scale level.

Arbitrarily large absolute scaled peaks can therefore arise without any change in normalized trajectory geometry.

## 29. Explicit Scaled Trajectories

Consider the following base trajectory:

```math
71\longrightarrow83\longrightarrow97\longrightarrow113\longrightarrow11\longrightarrow13\longrightarrow5\longrightarrow1.
```

The complete valuation and sign data are:

| Step | Base state | Sign | 2-adic valuation | 3-adic valuation | Reduced output |
|---:|---:|---:|---:|---:|---:|
| 0 | 71 | +1 | 1 | 1 | 83 |
| 1 | 83 | +1 | 1 | 1 | 97 |
| 2 | 97 | −1 | 1 | 1 | 113 |
| 3 | 113 | +1 | 3 | 2 | 11 |
| 4 | 11 | +1 | 1 | 1 | 13 |
| 5 | 13 | −1 | 1 | 2 | 5 |
| 6 | 5 | +1 | 2 | 2 | 1 |

At scale r = 1,

```math
497\longrightarrow581\longrightarrow679\longrightarrow791\longrightarrow77\longrightarrow91\longrightarrow35\longrightarrow7.
```

At scale r = 2,

```math
3479\longrightarrow4067\longrightarrow4753\longrightarrow5537\longrightarrow539\longrightarrow637\longrightarrow245\longrightarrow49.
```

At scale r = 3,

```math
24353\longrightarrow28469\longrightarrow33271\longrightarrow38759\longrightarrow3773\longrightarrow4459\longrightarrow1715\longrightarrow343.
```

The complete corresponding trajectory table is:

| Step | Base | Scale 7 | Scale 49 | Scale 343 |
|---:|---:|---:|---:|---:|
| 0 | 71 | 497 | 3,479 | 24,353 |
| 1 | 83 | 581 | 4,067 | 28,469 |
| 2 | 97 | 679 | 4,753 | 33,271 |
| 3 | 113 | 791 | 5,537 | 38,759 |
| 4 | 11 | 77 | 539 | 3,773 |
| 5 | 13 | 91 | 637 | 4,459 |
| 6 | 5 | 35 | 245 | 1,715 |
| 7 | 1 | 7 | 49 | 343 |

For example,

```math
N_1(497)=7\cdot497+7=3486=2\cdot3\cdot581.
```

Therefore,

```math
T_1(497)=581.
```

At the fourth growth operation,

```math
N_1(791)=7\cdot791+7=5544=2^3\cdot3^2\cdot77.
```

Hence,

```math
T_1(791)=77.
```

This corresponds exactly to the base step from 113 to 11.

### Short Exact Family

The base trajectory

```math
7\longrightarrow1
```

follows from

```math
7\cdot7-1=48=2^4\cdot3.
```

At every scale, this becomes

```math
\boxed{7^{r+1}\longrightarrow7^r}
```

The complete removed valuation pair remains

```math
(a,b)=(4,1).
```

All corresponding trajectories have identical sign words, valuation words, and reduced stopping times.

## 30. Essential Domain Restriction and Counterexample

The conjugacy theorem requires

```math
x\in D_r=7^rD.
```

It must not be interpreted as a statement about arbitrary positive integers subjected to the generalized affine expression.

For example, consider

```math
r=1,\qquad k=11.
```

Since

```math
11\equiv5\pmod{6},
```

the generalized positive branch gives

```math
R_{2,3}\left(\frac{7\cdot11+7}{6}\right)=R_{2,3}(14)=7.
```

However, the base map gives

```math
T_0(11)=13.
```

Therefore,

```math
7T_0(11)=91\neq7.
```

There is no contradiction because

```math
11\notin D_1=7D.
```

The exact scaling theorem is

```math
\boxed{T_r(x)=7^rT_0\left(\frac{x}{7^r}\right),\qquad x\in D_r}
```

The correct scaled-domain membership condition is indispensable.

The family studied here consists of conjugate dynamical systems on corresponding scaled arithmetic domains.

It is not a claim that arbitrary inputs under the modified affine formula generate scaled copies of base trajectories.

## 31. Counting at Corresponding and Absolute Cutoffs

For a positive cutoff X, define the base counting function

```math
A_0(X)=|\{n\in D:n\lt X\}|.
```

For the scaled domain, define

```math
A_r(Y)=|\{x\in D_r:x\lt Y\}|.
```

The scaling bijection gives

```math
\boxed{A_r(7^rX)=A_0(X)}
```

Equivalently,

```math
A_r(Y)=A_0\left(\frac{Y}{7^r}\right).
```

For the inherited verification cutoff,

```math
A_0(10^{11})=33{,}333{,}333{,}333.
```

Consequently,

```math
A_r(7^r10^{11})=33{,}333{,}333{,}333.
```

Selected corresponding absolute cutoffs are:

| Scale level | Absolute cutoff | Number of corresponding admissible starts |
|---:|---:|---:|
| 0 | 100,000,000,000 | 33,333,333,333 |
| 1 | 700,000,000,000 | 33,333,333,333 |
| 2 | 4,900,000,000,000 | 33,333,333,333 |
| 3 | 34,300,000,000,000 | 33,333,333,333 |
| 4 | 240,100,000,000,000 | 33,333,333,333 |
| 5 | 1,680,700,000,000,000 | 33,333,333,333 |

All cutoffs are strict upper bounds within their corresponding scaled domains.

The absolute natural density of the scaled domain is

```math
\mathrm{dens}(D_r)=\frac{1}{3\cdot7^r}.
```

Thus increasing the scale factor produces a sparser arithmetic lattice.

Exact finite-verification correspondence applies to normalized cutoffs, not to all positive integers below the enlarged absolute bound.

## 32. Python Reference Implementation

The following standalone implementation provides:

- The base arithmetic domain.
- The residue-dependent sign selector.
- Complete 2-adic and 3-adic reduction.
- Base and scaled affine numerators.
- Base and scaled reduced maps.
- Exact conjugacy checks.
- All-iterate correspondence checks.
- Explicit trajectory verification.
- Selected inherited record verification.

Python arbitrary-precision integers are used throughout.

```python
from math import gcd


def admissible(n):
    """Membership in the base arithmetic domain."""
    return n >= 1 and gcd(n, 6) == 1


def sign(n):
    """Residue-dependent sign selector."""
    if not admissible(n):
        raise ValueError("state must be positive and coprime to 6")

    return -1 if n % 6 == 1 else 1


def reduce23(m):
    """Remove all factors of 2 and 3."""
    if m < 1:
        raise ValueError("m must be a positive integer")

    a = 0
    b = 0

    while m % 2 == 0:
        m //= 2
        a += 1

    while m % 3 == 0:
        m //= 3
        b += 1

    return m, a, b


def N0(n):
    """Base affine numerator."""
    return 7 * n + sign(n)


def T0(n):
    """One fully reduced base step."""
    return reduce23(N0(n))[0]


def scaled_domain(x, r):
    """Membership in the scaled arithmetic domain."""
    if r < 0 or x < 1:
        return False

    scale = 7 ** r

    return x % scale == 0 and admissible(x // scale)


def Nr(x, r):
    """Scaled affine numerator."""
    if not scaled_domain(x, r):
        raise ValueError("state is outside the scaled domain")

    return 7 * x + (7 ** r) * sign(x)


def Tr(x, r):
    """One fully reduced scaled step."""
    return reduce23(Nr(x, r))[0]


def iterate(step, start, j):
    """Apply a reduced map exactly j times."""
    if j < 0:
        raise ValueError("iteration count must be nonnegative")

    x = start

    for _ in range(j):
        x = step(x)

    return x


def trajectory(start, r=0, cap=1000000):
    """Generate a trajectory until its fixed point."""
    if not scaled_domain(start, r):
        raise ValueError("invalid scaled starting state")

    target = 7 ** r
    x = start
    orbit = [x]
    seen = {x}

    for _ in range(cap):
        if x == target:
            return orbit

        x = Tr(x, r)
        orbit.append(x)

        if x == target:
            return orbit

        if x in seen:
            raise RuntimeError("nontrivial repetition detected")

        seen.add(x)

    raise RuntimeError("safety cap reached")


def first_descent(start, r=0, cap=1000000):
    """Return first-descent time and first lower value."""
    if not scaled_domain(start, r):
        raise ValueError("invalid scaled starting state")

    if start == 7 ** r:
        return None

    x = start
    seen = {x}

    for j in range(1, cap + 1):
        x = Tr(x, r)

        if x < start:
            return j, x

        if x in seen:
            raise RuntimeError("repetition before first descent")

        seen.add(x)

    raise RuntimeError("first-descent safety cap reached")


def orbit_statistics(start, r=0):
    """Compute total time, peak, and first peak position."""
    orbit = trajectory(start, r)

    peak = max(orbit)

    return {
        "start": start,
        "total_steps": len(orbit) - 1,
        "peak": peak,
        "peak_step": orbit.index(peak),
        "fixed_point": orbit[-1],
    }


def verify_scaled_family(limit=10000, max_r=5, depth=10):
    """Check exact scaling identities over finite ranges."""
    if limit < 1 or max_r < 0 or depth < 0:
        raise ValueError("invalid verification parameters")

    checks = 0

    for r in range(max_r + 1):
        scale = 7 ** r

        for n in range(1, limit + 1):
            if not admissible(n):
                continue

            x = scale * n

            assert scaled_domain(x, r)
            assert x % 6 == n % 6
            assert sign(x) == sign(n)
            assert Nr(x, r) == scale * N0(n)

            base, a0, b0 = reduce23(N0(n))
            scaled, ar, br = reduce23(Nr(x, r))

            assert ar == a0
            assert br == b0
            assert scaled == scale * base
            assert scaled_domain(scaled, r)

            checks += 8

            base_state = n
            scaled_state = x

            for _ in range(depth):
                base_state = T0(base_state)
                scaled_state = Tr(scaled_state, r)

                assert scaled_state == scale * base_state
                checks += 1

    return checks


def verify_examples():
    """Verify the explicit published example trajectories."""
    base_orbit = [71, 83, 97, 113, 11, 13, 5, 1]

    assert trajectory(71) == base_orbit

    for r in range(6):
        scale = 7 ** r

        expected = [scale * n for n in base_orbit]

        assert trajectory(scale * 71, r) == expected

        assert Tr(7 ** (r + 1), r) == scale

        assert reduce23(Nr(7 ** (r + 1), r))[1:] == (4, 1)


def verify_selected_records():
    """Check selected inherited records trajectory by trajectory."""
    first_start = 7449779881
    total_start = 62073713149
    peak_start = 97860819035

    first_time = 35
    first_lower = 237507511
    total_time = 77
    peak_value = 1830618509383
    peak_step = 19

    for r in range(6):
        scale = 7 ** r

        assert first_descent(scale * first_start, r) == (
            first_time,
            scale * first_lower,
        )

        total_stats = orbit_statistics(scale * total_start, r)

        assert total_stats["total_steps"] == total_time

        peak_stats = orbit_statistics(scale * peak_start, r)

        assert peak_stats["peak"] == scale * peak_value
        assert peak_stats["peak_step"] == peak_step


if __name__ == "__main__":
    checks = verify_scaled_family()

    verify_examples()
    verify_selected_records()

    print(f"{checks:,} scaling assertions passed")
    print("Explicit trajectory checks passed")
    print("Selected inherited record checks passed")
```

### Verification Scope

The default parameters examine every admissible normalized state up to 10,000 at six scale levels.

There are 3,333 admissible normalized states in this range.

The verifier performs eight direct scaling assertions and ten successive-iterate assertions for every corresponding state.

The number of scaling assertions is therefore

```math
3333\cdot6\cdot18=359{,}964.
```

If all checks succeed, the expected output is:

```text
359,964 scaling assertions passed
Explicit trajectory checks passed
Selected inherited record checks passed
```

This reference implementation is a lightweight consistency aid.

It does not independently reproduce the exhaustive verification of 33,333,333,333 admissible starting states.

The selected-record checks verify individual trajectories, not the global extremality of those records over the entire production scan.

The algebraic conjugacy theorem does not depend on these computational checks.

## 33. Computational Reproducibility and Archival Materials

The publication describes an accompanying computational package for checking the exact scaling identities.

The principal verification targets are

```math
N_r(7^rn)=7^rN_0(n),
```

```math
a_r(7^rn)=a_0(n),
```

```math
b_r(7^rn)=b_0(n),
```

```math
T_r(7^rn)=7^rT_0(n),
```

and

```math
T_r^j(7^rn)=7^rT_0^j(n).
```

The accompanying archive described in the publication includes:

1. Complete LaTeX source.
2. Compiled mathematical manuscript.
3. Python verifier for the base and scaled maps.
4. Machine-readable JSON definitions and main identities.
5. CSV files containing inherited top-ten computational records.
6. Scientific README and provenance documentation.
7. SHA-256 checksums for archived files.

The original archived verifier is distinct from the standalone reference implementation provided in this README.

The exhaustive base production computation is not rerun by the lightweight consistency verifier.

### Research Files and Resources

| File or resource | Purpose |
|---|---|
| [Published PDF manuscript](Farhad_Banazadeh_Zenodo22845484_7r_Scaled_Family_7k_pm_1_over6_Collatz_Type_Map.pdf) | Complete mathematical publication |
| README.md | Scientific overview and reference implementation |
| [Zenodo record 22845484](https://zenodo.org/records/22845484) | Scaled-family scholarly record |
| [Base Zenodo record 22829703](https://zenodo.org/records/22829703) | Original exhaustive finite verification |
| [Research repository](https://github.com/FarhadBanazadeh/sequence-computations) | Related research and reproducibility resources |

The companion files described by the publication are not assumed to be present in this GitHub directory unless separately uploaded.

The Zenodo record provides the primary archival reference.

## 34. Relationship to the Base Publication and Related Research

The principal base publication is:

**Ternary (7k ± 1)/6 Collatz-Type Map with a Single Observed Attractor: Complete (2, 3)-Adic Reduction, Algebraic Cycle Analysis, and Exhaustive Computational Verification up to 10¹¹**

- **Author:** Farhad Banazadeh
- **Year:** 2026
- **Zenodo record:** [22829703](https://zenodo.org/records/22829703)

The present scaled-family research inherits its exhaustive computational records exclusively from this base system.

The following publications provide related structural context:

### Related 4ʳ-Scaled Family

**A Ternary (4k ± 1)/3 Collatz-Type Map and Its (4n ± 4ʳ)/3 Scaled Family**

- **Author:** Farhad Banazadeh
- **Year:** 2026
- **Zenodo record:** [22228200](https://zenodo.org/records/22228200)

### Related 6ʳ-Scaled Family

**A 6ʳ-Scaled Family of the Reduced 6k ± {1, 2}/5 Collatz-Type Map with Three Observed Attractors**

- **Author:** Farhad Banazadeh
- **Year:** 2026
- **Zenodo record:** [22809470](https://zenodo.org/records/22809470)

These related systems have different affine branches, arithmetic reductions, and potentially different attractor structures.

No computational record, trajectory, or attractor conclusion from those distinct maps is imported into the present 7ʳ-scaled family.

The relationship is structural and methodological.

## 35. Global Convergence and Counterexample Transport

The unrestricted base convergence conjecture states that every admissible positive integer eventually reaches 1.

Formally,

```math
\forall n\in D,\ \exists j\geq0:\ T_0^j(n)=1.
```

The corresponding scaled convergence conjecture states that every state in the scaled arithmetic domain eventually reaches its unique fixed point.

Formally,

```math
\forall x\in D_r,\ \exists j\geq0:\ T_r^j(x)=7^r.
```

**Theorem — Equivalence of global convergence conjectures.**

For every fixed nonnegative scale level r,

```math
\boxed{\text{Base global convergence}\iff\text{Scaled global convergence at level }r}
```

If the base conjecture holds, then for every corresponding state

```math
x=7^rn,
```

there exists j such that

```math
T_r^j(x)=7^rT_0^j(n)=7^r.
```

Conversely, if every state in the scaled domain reaches 7ʳ, applying the inverse scaling bijection gives

```math
T_0^j(n)=1.
```

Therefore, global convergence at any one scale is equivalent to global convergence at every scale.

The same transport principle applies to hypothetical counterexamples.

A hypothetical nonconvergent base trajectory produces a corresponding nonconvergent trajectory at every scale.

A hypothetical nontrivial base cycle produces a scaled cycle of identical minimal period.

Conversely, every scaled counterexample normalizes to a base counterexample.

Scaling preserves the unresolved global status of the original dynamical system.

## 36. Mathematical Status and Logical Classification

The publication distinguishes exact mathematical theorems, inherited finite computations, and probabilistic interpretations.

| Mathematical result | Status |
|---|---|
| Base arithmetic closure | Proved |
| Scaled arithmetic closure | Proved |
| Branch-residue preservation | Proved |
| Exact affine numerator factorization | Proved |
| Complete 2-adic valuation invariance | Proved |
| Complete 3-adic valuation invariance | Proved |
| One-step algebraic conjugacy | Proved |
| All-iterate correspondence | Proved |
| Mutual conjugacy across scale levels | Proved |
| Directed functional-graph isomorphism | Proved |
| Unique base fixed point | Proved |
| Unique scaled fixed point | Proved |
| Cycle correspondence | Proved |
| Minimal-period invariance | Proved |
| Scaled Diophantine cycle identity | Proved |
| Exact inverse-domain conditions | Proved |
| Predecessor-tree transport | Proved |
| First-descent stopping-time invariance | Proved |
| Total stopping-time invariance | Proved |
| Valuation-word invariance | Proved |
| Peak-position invariance | Proved |
| Normalized peak-ratio invariance | Proved |
| Homogeneous-statistic transport | Proved |
| Fixed-resolution valuation-density laws | Exact residue-density result |
| Scaled relative-density invariance | Proved |
| Normalized one-step ratio invariance | Proved |
| Critical cycle-balance identity | Proved |
| Base verification below 10¹¹ | Exhaustively verified in the base publication |
| Scaled finite verification | Algebraically inherited |
| Transferred extremal records | Algebraically inherited |
| Negative logarithmic drift | Residue-model interpretation |
| Independence of successive orbit states | Not established |
| Global convergence equivalence | Proved |
| Unrestricted global convergence | Open |
| Absence of all nontrivial cycles | Open |

The unique fixed-point theorem is not a proof that every trajectory reaches that fixed point.

The completed finite verification is not a proof of unrestricted global convergence.

The residue-model drift is not a substitute for a deterministic convergence proof.

No unrestricted proof of the base or scaled global convergence conjecture is claimed.

## 37. Conclusion

The infinite family defined by the reduced affine expressions

```math
\frac{7k\pm7^r}{6}
```

becomes exactly conjugate to the original base dynamical system when restricted to the correct scaled arithmetic domains

```math
D_r=7^rD.
```

The complete algebraic mechanism is based on

```math
7^r\equiv1\pmod{6},
```

```math
\gcd(7^r,6)=1,
```

and

```math
N_r(7^rn)=7^rN_0(n).
```

Together, these identities establish

```math
\boxed{T_r(7^rn)=7^rT_0(n)}
```

and

```math
\boxed{T_r^j(7^rn)=7^rT_0^j(n)}
```

The scaled family preserves the complete normalized functional graph, periodic-orbit structure, predecessor relationships, stopping times, valuation sequences, and normalized trajectory geometry.

The unique fixed point becomes 7ʳ.

Absolute trajectory magnitudes and computational peak records acquire the factor 7ʳ.

The completed exhaustive verification of 33,333,333,333 admissible base starts below 10¹¹ transfers simultaneously to every corresponding scale level.

No independent massive computational scan is required for each scale.

The exact algebraic scaling mechanism preserves unresolved global questions as faithfully as it preserves proved finite and structural results.

Any future proof or counterexample for the base system would therefore propagate through the entire scaled family.

## 38. Citation

Banazadeh, Farhad (2026). *A Ternary (7k ± 1)/6 Collatz-Type Map and Its (7k ± 7ʳ)/6 Scaled Family: Exact Algebraic Conjugacy, Cycle and Inverse-Tree Transport, Orbit-Statistic Invariance, (2, 3)-Adic Drift Preservation, and Transfer of the 10¹¹ Finite Verification*. Zenodo.

**DOI:** [10.5281/zenodo.22845484](https://doi.org/10.5281/zenodo.22845484)

### BibTeX

```bibtex
@misc{Banazadeh2026SevenScaledFamily,
  author = {Banazadeh, Farhad},
  title = {A Ternary {$(7k \pm 1)/6$}
           Collatz-Type Map and Its
           {$(7k \pm 7^r)/6$} Scaled Family:
           Exact Algebraic Conjugacy,
           Cycle and Inverse-Tree Transport,
           Orbit-Statistic Invariance,
           {$(2,3)$}-Adic Drift Preservation,
           and Transfer of the {$10^{11}$}
           Finite Verification},
  year = {2026},
  month = sep,
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22845484},
  url = {https://zenodo.org/records/22845484}
}
```

### Related Base Publication Citation

Banazadeh, Farhad (2026). *Ternary (7k ± 1)/6 Collatz-Type Map with a Single Observed Attractor: Complete (2, 3)-Adic Reduction, Algebraic Cycle Analysis, and Exhaustive Computational Verification up to 10¹¹*. Zenodo.

[Zenodo record 22829703](https://zenodo.org/records/22829703)

## 39. References

1. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *American Mathematical Monthly*, 92(1), 3–23. [DOI: 10.1080/00029890.1985.11971528](https://doi.org/10.1080/00029890.1985.11971528).

2. Matthews, K., and Watts, A. (1985). A Markov approach to the generalized Syracuse algorithm. *Acta Arithmetica*, 45(1), 29–42. [DOI: 10.4064/aa-45-1-29-42](https://doi.org/10.4064/aa-45-1-29-42).

3. Carnielli, W. (2015). Some natural generalizations of the Collatz problem. *Applied Mathematics E-Notes*, 15, 207–215.

4. Banazadeh, F. (2026). Ternary (7k ± 1)/6 Collatz-Type Map with a Single Observed Attractor: Complete (2, 3)-Adic Reduction, Algebraic Cycle Analysis, and Exhaustive Computational Verification up to 10¹¹. Zenodo. [Record 22829703](https://zenodo.org/records/22829703).

5. Banazadeh, F. (2026). A Ternary (4k ± 1)/3 Collatz-Type Map and Its (4n ± 4ʳ)/3 Scaled Family. Zenodo. [Record 22228200](https://zenodo.org/records/22228200).

6. Banazadeh, F. (2026). A 6ʳ-Scaled Family of the Reduced 6k ± {1, 2}/5 Collatz-Type Map with Three Observed Attractors. Zenodo. [Record 22809470](https://zenodo.org/records/22809470).

7. Banazadeh, F. (2026). Sequence Computations: Research articles, source code, computational packages, and reproducibility materials. [GitHub repository](https://github.com/FarhadBanazadeh/sequence-computations).

## 40. Researcher Profiles

**Author:** Farhad Banazadeh

- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [Sequence Computations](https://github.com/FarhadBanazadeh/sequence-computations)
- **DataCite Commons:** [Researcher Profile](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)

## 41. Keywords

Collatz-type maps, generalized Collatz dynamics, Syracuse-type maps, ternary dynamical systems, reduced affine maps, 7k ± 1, 7k ± 7ʳ, 7ʳ-scaled families, exact algebraic conjugacy, arithmetic lattices, residue algebra, residue-dependent sign selection, complete prime-adic reduction, 2-adic valuation, 3-adic valuation, (2, 3)-adic reduction, valuation invariance, discrete dynamical systems, functional graphs, graph isomorphism, fixed-point uniqueness, periodic orbits, minimal-period invariance, Diophantine cycle identities, inverse branches, predecessor trees, basin structure, first-descent stopping times, total stopping times, valuation words, homogeneous orbit statistics, normalized trajectory geometry, relative-density invariance, Chinese remainder theorem, multiplicative processes, negative logarithmic drift, critical cycle balance, finite verification transfer, exhaustive computational verification, computational number theory, reproducible research, Python verification, SHA-256 checksums.

---

Original mathematical research and computational methodology by Farhad Banazadeh.

**Exact algebraic conjugacy • Complete (2, 3)-adic invariance • Unique scaled fixed points • Cycle and inverse-tree transport • Exhaustive finite verification transfer • Computational reproducibility**
