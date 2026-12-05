
# A 6ʳ-Scaled Family of the Reduced ⌊6k/5⌋ + 1 Collatz-Type Map — V1

[![Research](https://img.shields.io/badge/Research-Number%20Theory-purple)](https://doi.org/10.5281/zenodo.23533046)
[![Verification](https://img.shields.io/badge/Verification-10%5E11%20Inherited-green)](https://doi.org/10.5281/zenodo.22856438)
[![Arithmetic](https://img.shields.io/badge/Arithmetic-5--Adic-blue)](https://doi.org/10.5281/zenodo.23533046)
[![Conjugacy](https://img.shields.io/badge/Conjugacy-Exact-orange)](https://doi.org/10.5281/zenodo.23533046)
[![Attractor](https://img.shields.io/badge/Observed%20Attractor-Period%204-red)](https://doi.org/10.5281/zenodo.23533046)
[![OEIS](https://img.shields.io/badge/OEIS-A401144-blue)](https://oeis.org/A401144)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23533046.svg)](https://doi.org/10.5281/zenodo.23533046)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39?logo=orcid)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-181717?logo=github)](https://github.com/FarhadBanazadeh)

## Publication

**A 6ʳ-Scaled Family of the Reduced ⌊6k/5⌋ + 1 Collatz-Type Map**

*Exact Algebraic Conjugacy, Floor-Form Representation, 5-Adic Reduction Invariance, Cycle and Inverse-Tree Transport, and Transfer of the 10¹¹ Finite Verification*

- **Author:** [Farhad Banazadeh](https://orcid.org/0009-0004-7023-0298)
- **Affiliation:** Independent Researcher
- **Version:** V1
- **Publication date:** October 21, 2026
- **Research field:** Number Theory and Discrete Dynamical Systems
- **Zenodo DOI:** [10.5281/zenodo.23533046](https://doi.org/10.5281/zenodo.23533046)
- **Base publication DOI:** [10.5281/zenodo.22856438](https://doi.org/10.5281/zenodo.22856438)
- **Related OEIS sequence:** [A401144](https://oeis.org/A401144)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Published manuscript:** [PDF](Farhad_Banazadeh_Zenodo23533046_6r_Scaled_Family_Floor_6k_over_5_plus_1_Collatz_Type_Map.pdf)

## 1. Research Overview

This research investigates an infinite family of discrete dynamical systems associated with the reduced floor-based Collatz-type map, obtained by scaling its residue-dependent affine correction by nonnegative integer powers of 6.

The publication develops:

- Exact residue-dependent algebra at every scale.
- A family of closed scaled arithmetic domains.
- Exact generalized floor-function representation.
- Preservation of residue branches modulo 5.
- Exact affine factorization.
- Complete 5-adic reduction invariance.
- Exact algebraic conjugacy for every nonnegative integer scale level.
- Directed functional-graph isomorphism.
- Exact transport of periodic orbits.
- Diophantine identities for scaled cycles.
- Exact inverse branches and predecessor-tree transport.
- Invariance of first-descent stopping times.
- Invariance of elementary-step counts and valuation words.
- Preservation of normalized trajectory geometry.
- Preservation of normalized multiplicative statistics.
- Algebraic transfer of the exhaustive finite verification through 10¹¹.
- Computational consistency checks and reproducibility methodology.

The central mathematical result is the exact conjugacy

```math
T_r(6^r n)=6^rT_0(n).
```

Consequently, every corresponding scaled trajectory is an exact scaled copy of its base trajectory.

The completed finite verification through 100 billion starting integers transfers to every corresponding scaled family without requiring an independent exhaustive computation at each scale.

The unrestricted global convergence conjecture remains open.

## 2. Definition of the Base Dynamical Map

For every positive integer n, define

```math
G_0(n)=\left\lfloor\frac{6n}{5}\right\rfloor+1.
```

Let

```math
e_0(n)=\nu_5(G_0(n)),
```

where the 5-adic valuation denotes the exponent of the highest power of 5 dividing its argument.

The fully reduced base map is

```math
T_0(n)=\frac{G_0(n)}{5^{e_0(n)}}.
```

Each iteration consists of two operations:

1. Apply the floor-affine growth rule.
2. Remove every factor of 5 from the resulting integer.

A macro step means one complete application of the reduced map.

An elementary-step count includes one growth operation and each individual explicit division by 5.

Thus a macro step with valuation e contributes exactly

```math
1+e
```

elementary steps.

## 3. Equivalent Residue-Dependent Form

Write

```math
n=5q+s,\qquad 0\leq s\leq4.
```

Define the residue-dependent correction

```math
c(n)=5-(n\bmod5).
```

In particular, c(n) = 5 whenever n is divisible by 5.

The corresponding constants are:

| Residue modulo 5 | Affine correction |
|---:|---:|
| 0 | 5 |
| 1 | 4 |
| 2 | 3 |
| 3 | 2 |
| 4 | 1 |

The initial quotient becomes

```math
G_0(n)=\frac{6n+c(n)}{5}.
```

Therefore,

```math
\left\lfloor\frac{6n}{5}\right\rfloor+1=\frac{6n+c(n)}{5}.
```

With the full denominator exponent

```math
a_0(n)=1+e_0(n),
```

the reduced map can equivalently be written as

```math
T_0(n)=\frac{6n+c(n)}{5^{a_0(n)}}.
```

This establishes the exact equivalence between the floor representation and the residue-dependent affine representation.

## 4. Closed Post-Transient State Space

After one iteration, every base trajectory lies in the state space

```math
D=\{n\in\mathbb{Z}_{>0}:5\nmid n,\;6\nmid n\}.
```

In particular,

```math
T_0(D)\subseteq D.
```

Complete 5-adic reduction excludes multiples of 5.

Writing

```math
n=5q+s
```

gives

```math
G_0(n)=6q+s+1.
```

Since s belongs to the set of integers from 0 through 4, the initial quotient is never divisible by 6.

Division by powers of 5 cannot introduce divisibility by 6.

Consequently, although the base map is defined on all positive integers, its long-term dynamics take place within the invariant arithmetic domain D.

## 5. Definition of the 6ʳ-Scaled Family

For every integer

```math
r\geq0,
```

define the scaled arithmetic domain

```math
D_r=6^rD.
```

Equivalently,

```math
D_r=\{6^rn:n\in D\}.
```

For every state x belonging to the scaled domain, define

```math
H_r(x)=\frac{6x+6^rc(x)}{5}.
```

Let

```math
e_r(x)=\nu_5(H_r(x)).
```

The fully reduced scaled map is

```math
T_r(x)=\frac{H_r(x)}{5^{e_r(x)}}.
```

Since no state in the scaled domain is divisible by 5, the residue-dependent correction belongs to the set

```math
c(x)\in\{1,2,3,4\}.
```

The four possible affine branches are

```math
\frac{6x+6^r}{5},
```

```math
\frac{6x+2\cdot6^r}{5},
```

```math
\frac{6x+3\cdot6^r}{5},
```

```math
\frac{6x+4\cdot6^r}{5}.
```

The appropriate branch is determined exactly by the residue of x modulo 5.

| Residue modulo 5 | Scaled affine correction |
|---:|---:|
| 1 | 4 × 6ʳ |
| 2 | 3 × 6ʳ |
| 3 | 2 × 6ʳ |
| 4 | 6ʳ |

At scale level r = 0, the original reduced floor-based dynamical system is recovered.

## 6. Exact Floor-Function Representation

The residue selector itself admits an exact floor representation.

For every admissible state x,

```math
c(x)=5\left(\left\lfloor\frac{6x}{5}\right\rfloor+1\right)-6x.
```

Indeed, writing

```math
x=5q+s
```

gives

```math
\left\lfloor\frac{6x}{5}\right\rfloor=6q+s.
```

Consequently,

```math
5(6q+s+1)-6(5q+s)=5-s.
```

The generalized initial quotient can therefore be expressed as

```math
H_r(x)=\left\lfloor\frac{6x}{5}\right\rfloor+1+\frac{6^r-1}{5}c(x).
```

Substitution of the exact residue selector yields

```math
H_r(x)=\left\lfloor\frac{6x}{5}\right\rfloor+1+\frac{6^r-1}{5}\left[5\left(\left\lfloor\frac{6x}{5}\right\rfloor+1\right)-6x\right].
```

Since

```math
6^r\equiv1\pmod5,
```

the coefficient

```math
\frac{6^r-1}{5}
```

is an integer.

At r = 0, the additional correction vanishes and the generalized expression reduces exactly to

```math
H_0(x)=\left\lfloor\frac{6x}{5}\right\rfloor+1.
```

## 7. Exact Residue Preservation

The fundamental congruence underlying the scaled family is

```math
6\equiv1\pmod5.
```

Therefore, for every nonnegative integer r,

```math
6^r\equiv1\pmod5.
```

For corresponding base and scaled states,

```math
x=6^rn,
```

one obtains

```math
x\equiv n\pmod5.
```

Consequently,

```math
c(6^rn)=c(n).
```

Multiplication by the scale factor preserves the residue branch exactly.

This property ensures that corresponding base and scaled states select the same normalized affine correction.

## 8. Exact Affine Factorization

For every base state n and corresponding scaled state

```math
x=6^rn,
```

the generalized initial quotient satisfies

```math
H_r(6^rn)=\frac{6(6^rn)+6^rc(n)}{5}.
```

Factoring out the scale gives

```math
H_r(6^rn)=6^r\frac{6n+c(n)}{5}.
```

Hence,

```math
\boxed{H_r(6^rn)=6^rG_0(n)}
```

This is an exact algebraic identity rather than an asymptotic approximation.

The generalized growth operation is therefore a scaled copy of the original growth operation on corresponding states.

## 9. Complete 5-Adic Reduction Invariance

Since

```math
\gcd(6^r,5)=1,
```

multiplication by the scale factor introduces no additional powers of 5.

For every nonzero integer m,

```math
\nu_5(6^rm)=\nu_5(m).
```

Applying this identity to the affine factorization gives

```math
\nu_5(H_r(6^rn))=\nu_5(G_0(n)).
```

Consequently,

```math
\boxed{e_r(6^rn)=e_0(n)}
```

Thus corresponding base and scaled iterations remove exactly the same number of factors of 5.

The entire valuation word is preserved under scaling.

## 10. Exact Algebraic Conjugacy

Define the scaling bijection

```math
\Phi_r:D\longrightarrow D_r
```

by

```math
\Phi_r(n)=6^rn.
```

The central theorem of the publication establishes

```math
\boxed{T_r(6^rn)=6^rT_0(n)}
```

Indeed,

```math
T_r(6^rn)=\frac{H_r(6^rn)}{5^{e_r(6^rn)}}.
```

Using affine factorization and valuation invariance,

```math
T_r(6^rn)=\frac{6^rG_0(n)}{5^{e_0(n)}}.
```

Therefore,

```math
T_r(6^rn)=6^rT_0(n).
```

Equivalently,

```math
T_r\circ\Phi_r=\Phi_r\circ T_0.
```

The scaled domain is closed under its corresponding reduced map:

```math
T_r(D_r)\subseteq D_r.
```

The base and scaled systems are therefore exactly algebraically conjugate.

## 11. All-Iterate Correspondence and Functional-Graph Isomorphism

The one-step conjugacy extends to every nonnegative iteration index j.

By induction,

```math
\boxed{T_r^j(6^rn)=6^rT_0^j(n)}
```

Thus every corresponding scaled trajectory satisfies

```math
x_j=6^rn_j.
```

For any two scale levels r and s, define

```math
\Psi_{r,s}:D_r\longrightarrow D_s
```

by

```math
\Psi_{r,s}(6^rn)=6^sn.
```

Then

```math
T_s\circ\Psi_{r,s}=\Psi_{r,s}\circ T_r.
```

Consequently, all scale levels are mutually conjugate.

Their directed functional graphs are isomorphic after normalization.

This correspondence preserves:

- Directed edges.
- Periodic orbits.
- Minimal cycle periods.
- Preperiod lengths.
- Predecessor relationships.
- Connected-component structure.
- First-repeat stopping times whenever a repetition occurs.

The scaled systems have identical normalized dynamics.

## 12. Exact Scaled Four-Cycle

The base reduced map has the exact periodic orbit

```math
C=(1,2,3,4).
```

Its trajectory is

```math
1\longrightarrow2\longrightarrow3\longrightarrow4\longrightarrow1.
```

Under the scaling conjugacy, this cycle becomes

```math
C_r=(6^r,2\cdot6^r,3\cdot6^r,4\cdot6^r).
```

The corresponding trajectory is

```math
6^r\longrightarrow2\cdot6^r\longrightarrow3\cdot6^r\longrightarrow4\cdot6^r\longrightarrow6^r.
```

Selected scale levels are:

| Scale level r | Scale factor | Exact periodic orbit |
|---:|---:|---|
| 0 | 1 | 1 → 2 → 3 → 4 → 1 |
| 1 | 6 | 6 → 12 → 18 → 24 → 6 |
| 2 | 36 | 36 → 72 → 108 → 144 → 36 |
| 3 | 216 | 216 → 432 → 648 → 864 → 216 |
| 4 | 1,296 | 1,296 → 2,592 → 3,888 → 5,184 → 1,296 |
| 5 | 7,776 | 7,776 → 15,552 → 23,328 → 31,104 → 7,776 |

Every displayed orbit has minimal period four.

The corresponding extra valuation word is

```math
(0,0,0,1).
```

The full denominator valuation word is

```math
(1,1,1,2).
```

Both valuation words are invariant under scaling.

Every base periodic orbit corresponds bijectively to a scaled periodic orbit of the same minimal period.

The existence of these exact four-cycles does not by itself establish their absolute uniqueness.

## 13. Exact Diophantine Cycle Identity

Consider a scaled periodic orbit of length L,

```math
x_0,x_1,\ldots,x_{L-1}.
```

Let

```math
a_i=1+e_r(x_i),
```

and

```math
c_i=c(x_i).
```

The reduced recurrence becomes

```math
5^{a_i}x_{i+1}=6x_i+6^rc_i.
```

Define

```math
A_j=\sum_{i=0}^{j-1}a_i,
```

with

```math
A_0=0,\qquad A=A_L.
```

Successive substitution gives the exact scaled cycle identity

```math
(5^A-6^L)x_0=6^r\sum_{j=0}^{L-1}6^{L-1-j}c_j5^{A_j}.
```

Every term on the right-hand side is positive.

Consequently, every scaled periodic orbit necessarily satisfies

```math
5^A>6^L.
```

Equivalently,

```math
\frac{A}{L}>\log_5 6.
```

Writing

```math
x_0=6^rn_0
```

and dividing by the scale factor yields

```math
(5^A-6^L)n_0=\sum_{j=0}^{L-1}6^{L-1-j}c_j5^{A_j}.
```

This is precisely the original base cycle identity.

Therefore, scaling introduces no new normalized Diophantine cycle constraints.

For the exact four-cycle,

```math
A=5,\qquad L=4,
```

and

```math
5^5-6^4=1829.
```

The scaled identity is satisfied exactly at every scale level.

## 14. Exact Inverse Branches and Predecessor-Tree Transport

Let y be an admissible scaled output and suppose

```math
T_r(x)=y.
```

For a full denominator exponent

```math
a\geq1,
```

the inverse relation is

```math
5^ay=6x+6^rc.
```

Hence,

```math
x=\frac{5^ay-6^rc}{6},
```

where

```math
c\in\{1,2,3,4\}.
```

Writing

```math
y=6^rz
```

gives

```math
x=6^r\frac{5^az-c}{6}.
```

Equivalently, the normalized predecessor is

```math
n=\frac{5^az-c}{6},
```

with

```math
x=6^rn.
```

The normalized integrality condition is

```math
c\equiv5^az\pmod6.
```

Since

```math
5^a\equiv(-1)^a\pmod6,
```

the residue condition depends on the parity of a.

| Normalized output z modulo 6 | Even exponent a | Odd exponent a |
|---:|---|---|
| 1 | c = 1 | None |
| 2 | c = 2 | c = 4 |
| 3 | c = 3 | c = 3 |
| 4 | c = 4 | c = 2 |
| 5 | None | c = 1 |

These conditions identify candidate inverse branches.

To retain admissible predecessors, the resulting normalized state must also be positive, integral, belong to D, and satisfy the defining residue and valuation conditions.

The scaling bijection transports the complete admissible predecessor tree of z to that of

```math
6^rz.
```

No new normalized inverse-tree structure is introduced by scaling.

## 15. First-Descent Stopping-Time Invariance

For a base starting integer n at least 2, define

```math
\tau_0(n)=\min\{j\geq1:T_0^j(n)\lt n\}.
```

For the corresponding scaled start, define

```math
\tau_r(6^rn)=\min\{j\geq1:T_r^j(6^rn)\lt6^rn\}.
```

Since

```math
T_r^j(6^rn)=6^rT_0^j(n),
```

and the scale factor is positive,

```math
T_r^j(6^rn)\lt6^rn\iff T_0^j(n)\lt n.
```

Consequently, whenever first descent exists,

```math
\boxed{\tau_r(6^rn)=\tau_0(n)}
```

The first-descent stopping time is invariant under scaling.

The first lower value, however, is multiplied by the scale factor:

```math
T_r^{\tau_r(6^rn)}(6^rn)=6^rT_0^{\tau_0(n)}(n).
```

First-descent time measures the number of reduced iterations required to reach a value strictly below the initial state.

It is not the total number of iterations required to enter the observed cycle.

## 16. Elementary-Step Counts and Valuation Words

For corresponding orbit segments,

```math
x_j=6^rn_j,
```

the valuation sequence satisfies

```math
e_r(x_j)=e_0(n_j).
```

Consequently, the total number of explicit divisions by 5 over J macro steps is unchanged:

```math
\sum_{j=0}^{J-1}e_r(x_j)=\sum_{j=0}^{J-1}e_0(n_j).
```

The corresponding elementary-step count is

```math
E_r(J)=\sum_{j=0}^{J-1}(1+e_r(x_j)).
```

Therefore,

```math
E_r(J)=E_0(J).
```

The following quantities are invariant under scaling:

- Reduced macro-step counts.
- Explicit divisions by 5.
- Elementary-step counts.
- Brake-event counts.
- Maximum extra valuation.
- Complete valuation words.
- Positions of growth and contraction events.

These are exact trajectory-by-trajectory identities.

## 17. Peak Geometry and Homogeneous Orbit Statistics

Let

```math
n_j=T_0^j(n)
```

and

```math
x_j=T_r^j(6^rn)=6^rn_j.
```

Every order relation between corresponding states is preserved.

For a finite trajectory segment,

```math
\max_{0\leq j\leq J}x_j=6^r\max_{0\leq j\leq J}n_j.
```

Thus absolute trajectory peaks are multiplied by the scale factor.

However,

```math
\frac{x_j}{x_0}=\frac{n_j}{n_0}.
```

Consequently,

```math
\frac{\max_jx_j}{x_0}=\frac{\max_jn_j}{n_0}.
```

The normalized peak-to-start ratio is invariant.

Peak positions are also preserved.

More generally, suppose a finite-trajectory statistic F is homogeneous of degree d:

```math
F(cz_0,\ldots,cz_J)=c^dF(z_0,\ldots,z_J).
```

Then

```math
F(x_0,\ldots,x_J)=6^{rd}F(n_0,\ldots,n_J).
```

This establishes an exact homogeneous-statistic transport theorem.

| Trajectory quantity | Scaling behavior |
|---|---|
| Absolute states | Multiplied by 6ʳ |
| First lower value | Multiplied by 6ʳ |
| Absolute peak | Multiplied by 6ʳ |
| Peak position | Invariant |
| Peak-to-start ratio | Invariant |
| First-descent time | Invariant |
| Elementary-step count | Invariant |
| Cycle period | Invariant |
| Valuation word | Invariant |

## 18. Exact 5-Adic Density and Multiplicative Drift Preservation

The base natural-residue distribution is

```math
\Pr(e=k)=\frac{4}{5^{k+1}},\qquad k\geq0.
```

The corresponding tail distribution is

```math
\Pr(e\geq k)=5^{-k}.
```

The expected extra valuation is

```math
\mathbb{E}[e]=\frac14.
```

The brake-event probability is

```math
\Pr(e\geq1)=\frac15.
```

Since corresponding states have identical valuations, the same residue-density law is transported to the scaled domains under normalized relative density.

For a matched step,

```math
\frac{T_r(x)}{x}=\frac{6^rT_0(n)}{6^rn}.
```

Therefore,

```math
\boxed{\frac{T_r(x)}{x}=\frac{T_0(n)}{n}}
```

Normalized one-step multipliers and logarithmic increments are identical.

For large normalized states, the approximate multiplicative factor remains

```math
M=\frac{6}{5^{e+1}}.
```

Under the natural-residue model,

```math
\mathbb{E}[M]=1.
```

The mean logarithmic multiplier is strictly negative:

```math
\mathbb{E}[\log M]=\log6-\frac54\log5\approx-0.220037921315.
```

The corresponding geometric typical multiplier is approximately

```math
\exp\left(\mathbb{E}[\log M]\right)\approx0.80249.
```

The critical arithmetic mean and negative logarithmic drift are preserved at every scale.

Independence or sufficient mixing between successive trajectory states remains a heuristic assumption.

The probabilistic interpretation does not constitute a proof of universal convergence.

## 19. Transfer of the Exhaustive Verification Through 10¹¹

The completed base computation exhaustively treated every starting integer satisfying

```math
1\leq n\leq10^{11}.
```

For every starting value n at least 2, a strict first descent was found.

Strong induction consequently establishes entry into the exact base four-cycle for every starting integer in the verified interval.

For a fixed scale level r, define the corresponding scaled finite set

```math
S_r(10^{11})=\{6^rn:1\leq n\leq10^{11}\}.
```

The all-iterate correspondence gives

```math
T_r^j(6^rn)=6^rT_0^j(n).
```

Consequently, the completed base verification transfers to the corresponding scaled starting values.

Every corresponding verified start eventually enters

```math
C_r=(6^r,2\cdot6^r,3\cdot6^r,4\cdot6^r).
```

For every normalized start n at least 2, the first-descent time is at most 422 macro steps.

### Domain Clarification

The publication defines the closed post-transient domain as

```math
D_r=6^rD.
```

The complete scaled finite set also includes transient starting values outside this closed domain.

To include those starting values explicitly, the same affine formula is evaluated on the extended lattice

```math
6^r\mathbb{Z}_{>0},
```

using the original residue convention c(x) = 5 when x is divisible by 5.

The residue-preservation, affine-factorization, and valuation-invariance arguments remain valid on this extended lattice.

After one iteration, the trajectory enters the closed scaled domain.

This clarification follows directly from the published formulas.

**The transferred verification is an exact algebraic consequence of the completed base computation, not an independent exhaustive 100-billion-start computation at each scale.**

## 20. Principal Inherited Computational Results

The following records originate from the completed base verification.

| Quantity | Base result |
|---|---:|
| Upper normalized verification bound | 100,000,000,000 |
| Starting values covered | 100,000,000,000 |
| Maximum first-descent time | 422 |
| First start attaining maximum first descent | 55,335,461,598 |
| Maximum elementary-step count | 470 |
| Maximum observed extra valuation | 16 |
| Mean first-descent time | 6.18073627485 |
| Largest pre-descent state | 8,669,800,813,122,806,007,604 |
| Start producing largest peak | 37,266,730,278 |

Under the exact scaling conjugacy, the corresponding records become:

| Quantity | Scaled result |
|---|---|
| Number of corresponding verified starts | 100,000,000,000 |
| Maximum first-descent time | 422 |
| Maximum elementary-step count | 470 |
| Maximum observed extra valuation | 16 |
| Mean first-descent time | 6.18073627485 |
| First start attaining maximum first descent | 6ʳ × 55,335,461,598 |
| Largest pre-descent state | 6ʳ × 8,669,800,813,122,806,007,604 |
| Start producing largest peak | 6ʳ × 37,266,730,278 |
| Start producing deepest observed valuation | 6ʳ × 88,717,666,380 |

All time-based and valuation-based records remain invariant.

All absolute state magnitudes acquire the factor 6ʳ.

These are inherited records rather than newly computed exhaustive results.

## 21. Longest First-Descent Trajectory

The longest base first-descent trajectory begins at

```math
n=55{,}335{,}461{,}598.
```

Its first-descent stopping time is

```math
\tau_0(n)=422.
```

The corresponding scaled starting value is

```math
x=6^r\cdot55{,}335{,}461{,}598.
```

By exact conjugacy,

```math
\tau_r(x)=422.
```

The following additional trajectory records originate from the base-publication documentation.

| Quantity | Corresponding scaled result |
|---|---|
| Reduced iterations | 422 |
| Explicit divisions by 5 | 48 |
| Elementary steps | 470 |
| First lower value | 6ʳ × 40,450,990,568 |
| Pre-descent peak | 6ʳ × 2,929,710,734,019,662 |
| Peak reached at macro step | 298 |
| Largest extra valuation on this trajectory | 2 |

The exceptional duration of the trajectory is preserved exactly at every scale.

The normalized sequence of growth and contraction events remains unchanged.

## 22. Largest Pre-Descent Peak

The largest state encountered during the completed base production scan was

```math
8{,}669{,}800{,}813{,}122{,}806{,}007{,}604.
```

It originated from the starting integer

```math
37{,}266{,}730{,}278.
```

The corresponding largest scaled pre-descent peak is

```math
P_r=6^r\cdot8{,}669{,}800{,}813{,}122{,}806{,}007{,}604.
```

The associated starting state is

```math
x_r=6^r\cdot37{,}266{,}730{,}278.
```

Additional inherited trajectory statistics are:

| Quantity | Corresponding scaled result |
|---|---|
| Peak reached at macro step | 223 |
| First-descent time | 350 |
| First lower value | 6ʳ × 21,181,525,426 |
| Peak-to-start ratio | Approximately 2.32642 × 10¹¹ |

The normalized peak ratio is independent of r:

```math
\frac{P_r}{x_r}=\frac{P_0}{n_0}.
```

The scaled family therefore permits arbitrarily large absolute magnitudes while preserving the normalized geometry of corresponding trajectories.

## 23. Deepest Observed 5-Adic Brake

The maximum observed extra valuation in the completed base verification was

```math
e_{\max}=16.
```

The corresponding base starting value was

```math
88{,}717{,}666{,}380.
```

After eight reduced growth steps, the base trajectory reaches

```math
381{,}469{,}726{,}562.
```

The next initial quotient is

```math
G_0(381469726562)=457763671875=3\cdot5^{16}.
```

Complete removal of the sixteen factors of 5 produces

```math
381469726562\longrightarrow3.
```

At scale level r, the corresponding state is

```math
6^r\cdot381469726562.
```

Its initial quotient is

```math
H_r(6^r\cdot381469726562)=6^r\cdot3\cdot5^{16}.
```

Since the scale factor is coprime to 5,

```math
\nu_5(6^r\cdot3\cdot5^{16})=16.
```

The corresponding scaled reduction is therefore

```math
6^r\cdot381469726562\longrightarrow3\cdot6^r.
```

The deepest observed valuation remains exactly 16 for the corresponding verified trajectories at every scale.

## 24. Why the Scaled Domain Is Essential

The generalized affine expression can also be evaluated at integers outside the corresponding scaled lattice.

However, such states cannot automatically be identified with scaled copies of positive-integer base states.

The exact factorization requires

```math
x=6^rn.
```

For example, consider

```math
r=1,\qquad x=1.
```

Since c(1) = 4,

```math
H_1(1)=\frac{6+24}{5}=6.
```

On the other hand,

```math
6T_0(1)=12.
```

Thus

```math
H_1(1)\neq6T_0(1).
```

The conjugacy concerns corresponding scaled states.

It is not a claim that the generalized affine map on arbitrary positive integers has the same dynamics as the base system.

This distinction is essential when interpreting the scaled finite-verification theorem.

## 25. Counting at Corresponding Cutoffs

Define the base counting function using set cardinality:

```math
A_0(X)=\left|\{n\in D:n\lt X\}\right|.
```

For the scaled domain, define

```math
A_r(Y)=\left|\{x\in D_r:x\lt Y\}\right|.
```

The scaling bijection gives

```math
A_r(6^rX)=A_0(X).
```

Equivalently,

```math
A_r(Y)=A_0\left(\frac{Y}{6^r}\right).
```

Consequently, exact counting correspondence concerns normalized cutoffs rather than equal absolute cutoffs.

The transferred verification bound is

```math
6^r\cdot10^{11}
```

for corresponding scaled starting values.

It does not represent exhaustive verification of every positive integer below that absolute bound.

## 26. Relationship to the Base Publication and OEIS A401144

The underlying base dynamical system is documented in the publication:

**The Reduced (⌊6k/5⌋ + 1)/5 Collatz-Type Domain with One Observed Attractor up to 10¹¹**

*Complete 5-Adic Reduction, Residue Algebra, Critical Multiplicative Statistics, Cycle Constraints, and Exhaustive First-Descent Verification*

- **Author:** Farhad Banazadeh
- **Zenodo DOI:** [10.5281/zenodo.22856438](https://doi.org/10.5281/zenodo.22856438)

The integer sequence associated with the base map is registered in the On-Line Encyclopedia of Integer Sequences.

- **OEIS identifier:** [A401144](https://oeis.org/A401144)
- **Author:** Farhad Banazadeh

A401144 counts the number of reduced iterations until a value occurs that has already appeared earlier in the same trajectory.

For an eventually periodic trajectory with preperiod length μ and cycle length λ, the first-repeat statistic is

```math
\mu+\lambda.
```

For trajectories entering the exact four-cycle, it is

```math
\mu+4.
```

Because multiplication by 6ʳ is injective,

```math
T_r^j(6^rn)=T_r^i(6^rn)\iff T_0^j(n)=T_0^i(n).
```

Consequently, corresponding scaled trajectories have identical first-repeat stopping times whenever a repetition occurs.

| Statistic | Base system | Corresponding scaled system |
|---|---|---|
| First-descent time | τ₀(n) | Identical |
| First-repeat time | A401144(n) | Identical |
| Preperiod length | μ | Identical |
| Minimal cycle period | λ | Identical |
| Valuation word | Base valuation word | Identical |
| Absolute trajectory states | Base states | Multiplied by 6ʳ |

The OEIS sequence refers directly to the base system.

Its relationship to the scaled family follows from the exact conjugacy.

No separate OEIS registration for the scaled family is claimed here.

### Official OEIS Resources

- [Sequence A401144](https://oeis.org/A401144)
- [B-file](https://oeis.org/A401144/b401144.txt)
- [Sequence graph](https://oeis.org/A401144/graph)
- [Sequence history](https://oeis.org/A401144/history)
- [Internal format](https://oeis.org/A401144/internal)

## 27. Python Reference Implementation

The following standalone reference implementation provides the base reduced map, the scaled affine representation, the generalized floor representation, and exact conjugacy checks.

The implementation uses Python arbitrary-precision integer arithmetic.

It also supports corresponding transient starts on the extended scaled lattice.

```python
def reduce5(y):
    """Remove every factor of 5 and return the valuation."""
    if y < 1:
        raise ValueError("y must be a positive integer")

    e = 0

    while y % 5 == 0:
        y //= 5
        e += 1

    return y, e


def correction(n):
    """Exact residue-dependent affine correction."""
    return 5 - n % 5


def G0(n):
    """Base floor-affine growth operation."""
    if n < 1:
        raise ValueError("n must be a positive integer")

    return 6 * n // 5 + 1


def T0(n):
    """One fully reduced base macro step."""
    return reduce5(G0(n))[0]


def Hr(x, r):
    """Scaled residue-affine growth operation."""
    if x < 1 or r < 0:
        raise ValueError("invalid state or scale")

    scale = 6 ** r

    return (6 * x + scale * correction(x)) // 5


def Hr_floor(x, r):
    """Exact generalized floor-function representation."""
    if x < 1 or r < 0:
        raise ValueError("invalid state or scale")

    scale = 6 ** r
    g = 6 * x // 5 + 1

    return g + ((scale - 1) // 5) * (5 * g - 6 * x)


def Tr(x, r):
    """One fully reduced scaled macro step."""
    if r < 0 or x < 1:
        raise ValueError("invalid state or scale")

    scale = 6 ** r

    if x % scale != 0:
        raise ValueError("state is outside the scaled lattice")

    return reduce5(Hr(x, r))[0]


def verify_scaled_family(limit=10000, max_r=5):
    """Check the five exact scaling identities."""
    checks = 0

    for r in range(max_r + 1):
        scale = 6 ** r

        for n in range(1, limit + 1):
            x = scale * n

            assert x % 5 == n % 5

            assert Hr(x, r) == scale * G0(n)

            assert Hr(x, r) == Hr_floor(x, r)

            assert reduce5(Hr(x, r))[1] == reduce5(G0(n))[1]

            assert Tr(x, r) == scale * T0(n)

            checks += 5

    return checks


if __name__ == "__main__":
    checks = verify_scaled_family()

    print(f"{checks:,} assertions passed")
```

The default parameters examine 10,000 normalized starting values at each of six scale levels.

The implementation checks five exact identities for each corresponding state, giving a total of

```math
10{,}000\cdot6\cdot5=300{,}000
```

assertions.

The expected successful output is:

```text
300,000 assertions passed
```

This standalone reference implementation is a computational consistency aid.

It is not the original distributed verifier and does not independently reproduce the exhaustive base verification through 10¹¹.

The conjugacy theorem is established algebraically and does not depend on these computational checks.

## 28. Computational Reproducibility and Archival Record

The publication describes an accompanying computational verifier that checks the following identities:

```math
x\bmod5=n\bmod5,
```

```math
H_r(6^rn)=6^rG_0(n),
```

```math
e_r(6^rn)=e_0(n),
```

```math
T_r(6^rn)=6^rT_0(n).
```

The verifier also independently compares the residue-affine and generalized floor-function representations.

The documented reproducibility command is:

```bash
python3 src/verify_scaled_family.py \
  --limit 10000 \
  --max-r 5 \
  --out data/verification_results.json
```

The publication reports a passing verification run with 300,000 assertions.

The accompanying research package described in the manuscript includes:

- Machine-readable mathematical definitions.
- Scaled-family verification code.
- Computational consistency results.
- Base-verification summary records.
- Selected inherited trajectory records.
- SHA-256 checksums.
- Reproducibility materials.

The original computational archive is distinct from the standalone reference implementation provided in this README.

The companion files are described in the publication. Their presence in this GitHub repository is not assumed.

### Research Files

| File or resource | Purpose |
|---|---|
| [Published PDF manuscript](Farhad_Banazadeh_Zenodo23533046_6r_Scaled_Family_Floor_6k_over_5_plus_1_Collatz_Type_Map.pdf) | Original mathematical publication |
| README.md | Scientific overview and reference implementation |
| [Zenodo record 23533046](https://doi.org/10.5281/zenodo.23533046) | DOI-linked scholarly reference |
| [Base Zenodo record 22856438](https://doi.org/10.5281/zenodo.22856438) | Original exhaustive finite-verification research |

The published Zenodo record remains the authoritative DOI-linked scholarly reference.

## 29. Mathematical Status and Open Conjecture

The base global convergence conjecture states that every positive integer eventually enters the exact four-cycle

```math
C=(1,2,3,4).
```

The corresponding scaled conjecture states that, for a fixed scale level r, every state in the scaled domain eventually enters

```math
C_r=(6^r,2\cdot6^r,3\cdot6^r,4\cdot6^r).
```

By exact algebraic conjugacy,

```math
\text{Base global convergence}\iff\text{Scaled global convergence}.
```

Nontrivial cycles, nonconvergent trajectories, and hypothetical counterexamples likewise transport bijectively between scale levels.

The current research establishes the following:

| Result | Status |
|---|---|
| Exact residue-dependent representation | Proved |
| Closed scaled post-transient domains | Proved |
| Generalized floor-function representation | Proved |
| Residue preservation modulo 5 | Proved |
| Exact affine factorization | Proved |
| Complete 5-adic valuation invariance | Proved |
| One-step algebraic conjugacy | Proved |
| All-iterate correspondence | Proved |
| Mutual conjugacy across scale levels | Proved |
| Functional-graph isomorphism | Proved |
| Existence of scaled four-cycles | Proved |
| Preservation of minimal cycle periods | Proved |
| Scaled Diophantine cycle identity | Proved |
| Inverse-branch and predecessor-tree transport | Proved |
| First-descent stopping-time invariance | Proved |
| Elementary-step count invariance | Proved |
| Valuation-word invariance | Proved |
| Normalized peak-ratio invariance | Proved |
| Homogeneous-statistic transport | Proved |
| Relative residue-density preservation | Proved |
| Base verification through 10¹¹ | Exhaustively verified in the base publication |
| Verification at corresponding scaled starts | Algebraically inherited |
| Critical multiplicative interpretation | Model-based |
| Independence of successive trajectory states | Not established |
| Global convergence equivalence across scales | Proved |
| Unrestricted global convergence | Open |
| Absolute uniqueness of the four-cycle | Open |

The publication maintains a strict distinction between:

1. Exact algebraic theorems.
2. Inherited finite computational results.
3. Probabilistic and heuristic interpretations.

Scaling neither proves nor disproves the unrestricted base convergence conjecture.

No unrestricted proof of global convergence is claimed.

## 30. Citation

Banazadeh, Farhad (2026). *A 6ʳ-Scaled Family of the Reduced ⌊6k/5⌋ + 1 Collatz-Type Map: Exact Algebraic Conjugacy, Floor-Form Representation, 5-Adic Reduction Invariance, Cycle and Inverse-Tree Transport, and Transfer of the 10¹¹ Finite Verification*. Version 1. Zenodo.

**DOI:** [10.5281/zenodo.23533046](https://doi.org/10.5281/zenodo.23533046)

### BibTeX

```bibtex
@misc{Banazadeh2026ScaledFamily,
  author = {Banazadeh, Farhad},
  title = {A {$6^r$}-Scaled Family of the Reduced
           {$\lfloor 6k/5\rfloor+1$} Collatz-Type Map:
           Exact Algebraic Conjugacy,
           Floor-Form Representation,
           5-Adic Reduction Invariance,
           Cycle and Inverse-Tree Transport,
           and Transfer of the {$10^{11}$}
           Finite Verification},
  year = {2026},
  month = oct,
  publisher = {Zenodo},
  version = {1},
  doi = {10.5281/zenodo.23533046},
  url = {https://doi.org/10.5281/zenodo.23533046}
}
```

### Related Base Publication

Banazadeh, Farhad (2026). *The Reduced (⌊6k/5⌋ + 1)/5 Collatz-Type Domain with One Observed Attractor up to 10¹¹: Complete 5-Adic Reduction, Residue Algebra, Critical Multiplicative Statistics, Cycle Constraints, and Exhaustive First-Descent Verification*. Version 1. Zenodo.

**DOI:** [10.5281/zenodo.22856438](https://doi.org/10.5281/zenodo.22856438)

### OEIS Citation

Banazadeh, Farhad (2026). OEIS A401144: Number of steps until the first repeated value under the fully reduced floor-based 6k/5 Collatz-type map.

The On-Line Encyclopedia of Integer Sequences.

https://oeis.org/A401144

### References

1. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *American Mathematical Monthly*, 92(1), 3–23. [DOI: 10.1080/00029890.1985.11971528](https://doi.org/10.1080/00029890.1985.11971528).

2. Matthews, K., and Watts, A. (1985). A Markov approach to the generalized Syracuse algorithm. *Acta Arithmetica*, 45(1), 29–42. [DOI: 10.4064/aa-45-1-29-42](https://doi.org/10.4064/aa-45-1-29-42).

3. Banazadeh, F. (2026). The Reduced (⌊6k/5⌋ + 1)/5 Collatz-Type Domain with One Observed Attractor up to 10¹¹. Zenodo. [DOI: 10.5281/zenodo.22856438](https://doi.org/10.5281/zenodo.22856438).

## 31. Researcher Profiles

**Author:** Farhad Banazadeh

- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **DataCite Commons:** [Researcher Profile](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- **OEIS:** [Farhad Banazadeh](https://oeis.org/wiki/User:Farhad_Banazadeh)

## 32. Keywords

Collatz-type maps, generalized Collatz dynamics, scaled dynamical systems, 6ʳ-scaled families, algebraic conjugacy, exact conjugacy, floor-affine maps, 5-adic valuation, complete 5-adic reduction, residue algebra, residue preservation, discrete dynamical systems, arithmetic lattices, functional graphs, graph isomorphism, periodic orbits, scaled four-cycles, Diophantine cycle identities, inverse branches, predecessor trees, first-descent stopping times, first repetition, valuation words, homogeneous orbit statistics, normalized trajectory geometry, critical multiplicative processes, negative logarithmic drift, finite verification transfer, computational number theory, OEIS A401144, SHA-256 checksums, reproducible research.

---

Original mathematical research and computational methodology by Farhad Banazadeh.

**Exact algebraic conjugacy • 5-adic invariance • Scaled periodic orbits • Exhaustive finite verification transfer • Computational reproducibility**
