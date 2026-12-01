# A Ternary (4k + 1(2))/3 Collatz-Type Map — V3

![Research](https://img.shields.io/badge/Research-Number%20Theory-blue)
![Version](https://img.shields.io/badge/Version-V3-orange)
![Verification](https://img.shields.io/badge/Verification-10%5E11-green)
![Cycles](https://img.shields.io/badge/Observed%20Cycles-2-purple)
![Inverse](https://img.shields.io/badge/Inverse%20Trees-Certified-blue)
![Basin](https://img.shields.io/badge/Basin%20Exponent-0.383-green)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24200922.svg)](https://doi.org/10.5281/zenodo.24200922)

## 1. Research Overview

**A Ternary (4k + 1(2))/3 Collatz-Type Map: Algebraic Inverse Trees, Certified Basin Growth, and Spectral Obstructions**

**Author:** Farhad Banazadeh  
**Affiliation:** Independent Mathematical Researcher  
**Version:** V3  
**Date:** November 13, 2026  
**DOI:** [10.5281/zenodo.24200922](https://doi.org/10.5281/zenodo.24200922)

### Associated OEIS Sequence

The positive-offset ternary (4k + 1(2))/3 Collatz-type map studied in this research is associated with the following registered sequence in The On-Line Encyclopedia of Integer Sequences (OEIS):

- **OEIS identifier:** A399761
- **Contributor:** Farhad Banazadeh
- **Sequence record:** https://oeis.org/A399761

The OEIS entry provides a complementary reference for the arithmetic dynamical system investigated in this publication.

This manuscript investigates a positive-offset ternary Collatz-type dynamical system based on complete 3-adic compression.

The research combines exact algebraic identities, 3-adic symbolic dynamics, natural-density theorems, Diophantine cycle constraints, inverse-tree analysis, certified quantitative basin growth, spectral obstructions, and extensive computational verification.

The historical exhaustive computation covers every admissible starting integer up to 10¹¹.

## 2. Definition of the Map

Let

```math
D=\left\{n\in\mathbb Z_{>0}:3\nmid n\right\}.
```

Define the pre-reduction map

```math
G(n)=\left\lfloor\frac{4n+2}{3}\right\rfloor.
```

Equivalently,

```math
G(3p+1)=4p+2,
```

```math
G(3p+2)=4p+3.
```

The completely compressed map is

```math
T(n)=\frac{G(n)}{3^{v_3(G(n))}}.
```

An equivalent affine representation is

```math
T(n)=\frac{4n+c(n)}{3^{b(n)}},
```

where

```math
c(n)=\begin{cases}
2,&n\equiv1\pmod3,\\
1,&n\equiv2\pmod3,
\end{cases}
```

and

```math
b(n)=v_3(4n+c(n)).
```

The exponent b includes the mandatory first division by 3.

## 3. The Two Observed Cycles

### Cycle C₁ — Period 2

```math
1\longrightarrow2\longrightarrow1.
```

### Cycle C₇ — Period 7

```math
7\longrightarrow10\longrightarrow14\longrightarrow19\longrightarrow26\longrightarrow35\longrightarrow47\longrightarrow7.
```

The final transition of the seven-cycle follows from

```math
G(47)=63=3^2\cdot7.
```

These two cycles are verified exactly. Their existence does not by itself establish that no other positive cycles exist.

## 4. Principal Research Contributions

- Exact affine representation and multi-step iteration identities.
- Necessary and sufficient finite-step descent criteria.
- Exact one-step increasing and decreasing dichotomy.
- Diophantine constraints on periodic cycles.
- Exact 3-adic inverse branches and Haar symbolic laws.
- Finite-horizon natural-density identities.
- Density-one first descent theorem.
- Rigorous initial-state valuation and logarithmic drift laws.
- Complete direct-preimage classification.
- Exact invariant image and refined inverse-fiber counting.
- Certified finite-period cycle exclusion.
- Infinite inverse paths and quantitative basin estimates.
- Weighted inverse-tree certificates.
- Certified inverse-basin growth with exponent 0.383.
- Nonlinear spectral operators and periodic-weight obstructions.
- Exact integer and rational verification methods.
- Historical exhaustive computation through 10¹¹.

## 5. Exhaustive Computational Verification

The archived computation covers

```math
1\leq n\leq10^{11},\qquad3\nmid n.
```

The total number of admissible starting values is

```math
66{,}666{,}666{,}667.
```

### Computational Results

| Quantity | Result |
|---|---:|
| Upper verification bound | 100,000,000,000 |
| Admissible starting values | 66,666,666,667 |
| Basin C₁ | 2,179,160,439 |
| Basin C₁ percentage | 3.2687406585% |
| Basin C₇ | 64,487,506,228 |
| Basin C₇ percentage | 96.7312593415% |
| Unknown cases | 0 |
| Arithmetic overflows | 0 |
| Step-limit cases | 0 |
| Total steps to known attractors | 5,449,566,633,079 |
| Mean steps to known attractors | 81.7434994958 |
| Maximum steps to an attractor | 487 |
| Maximum-step starting value | 81,078,368,921 |
| Largest trajectory value | 1,261,811,304,250,099,959,379 |
| Largest-peak starting value | 96,110,420,480 |
| Step attaining largest peak | 165 |
| Total extra factors of 3 removed | 2,755,160,788,171 |
| Maximum extra factors removed in one step | 23 |

Every admissible starting value in the tested range was classified into one of the two observed cycles.

These results are finite computational evidence, not a proof of universal convergence or asymptotic basin densities.

## 6. Exact Multi-Step Iteration Identity

Let

```math
x_0=n,\qquad x_{j+1}=T(x_j),
```

and define

```math
B_j=\sum_{i=0}^{j-1}b(x_i).
```

The manuscript establishes

```math
3^{B_j}x_j=4^jn+C_j,
```

where

```math
C_0=0,
```

```math
C_{j+1}=4C_j+c(x_j)3^{B_j}.
```

Consequently, the exact descent criterion is

```math
x_j\lt n
\quad\Longleftrightarrow\quad
(3^{B_j}-4^j)n>C_j.
```

This identity separates the multiplicative valuation mechanism from the accumulated positive affine corrections.

## 7. Exact Valuation Laws and Logarithmic Drift

Under normalized Haar measure on the 3-adic units, the mandatory-inclusive valuation symbols satisfy

```math
\Pr(b=k)=\frac{2}{3^k},\qquad k\geq1.
```

Their moments are

```math
\mathbb E[b]=\frac32,
```

```math
\mathbb E[b^2]=3,
```

```math
\mathrm{Var}(b)=\frac34.
```

For the extra valuation

```math
a=b-1,
```

the corresponding distribution is

```math
\Pr(a=k)=\frac{2}{3^{k+1}},\qquad k\geq0.
```

The manuscript establishes exact limiting arithmetic averages over admissible initial integers.

The logarithmic drift is

```math
\mu=\log4-\frac32\log3\approx-0.2616240719.
```

The associated geometric mean factor is

```math
e^\mu=\frac{4}{3\sqrt3}\approx0.7698.
```

The negative drift supports a contraction mechanism but does not establish convergence along every deterministic trajectory.

## 8. Density-One First Descent

The exact Haar symbolic law and finite-horizon density analysis establish that the set

```math
\left\{n\in D:\exists j\geq1,\quad T^j(n)\lt n\right\}
```

has relative natural density one in D.

The proof combines finite 3-adic cylinder counting, the exact affine iteration identity, and exponential probability bounds.

This is a density-one first-descent theorem, not a universal first-descent theorem.

## 9. Diophantine Cycle Constraints

For a periodic orbit of length ℓ, the iteration identity yields

```math
(3^{B_\ell}-4^\ell)n=C_\ell>0.
```

In particular,

```math
\frac{B_\ell}{\ell}>\log_3 4.
```

The manuscript develops exact cycle reconstruction and finite-period exclusion methods based on integer arithmetic, valuation constraints, and residue consistency.

The two known cycles are treated separately from the unresolved question of whether longer positive cycles exist.

## 10. Exact Inverse Fibers and Invariant Image

Define

```math
S=\left\{n\in\mathbb Z_{>0}:3\nmid n,\quad4\nmid n\right\}.
```

The exact image of the map is

```math
T(D)=S.
```

Moreover,

```math
T(S)\subseteq S.
```

Thus no multiple of four can belong to a periodic orbit.

The relative natural density of S in D is

```math
d_D(S)=\frac34.
```

The inverse-fiber analysis classifies all direct predecessors through the affine equation

```math
n=\frac{3^bm-c}{4}.
```

The manuscript establishes infinite inverse fibers for admissible target states in S, together with logarithmic counting laws and refined congruence restrictions.

## 11. Certified Quantitative Inverse-Basin Growth

For a fixed target state y in S, define

```math
B_y(X)=\left|\left\{n\in S:n\leq X,\quad\exists j\geq0,\quad T^j(n)=y\right\}\right|.
```

The outer vertical bars denote the cardinality of the finite set.

The weighted inverse-tree method constructs positive periodic weights satisfying certified inequalities over admissible inverse branches.

The strongest positive certificate presented in this edition uses

- Modulus: 2048.
- Certified exponent: 383/1000.
- Exact integer weight vectors.
- Finite admissible inverse branches.
- Reproducible verification scripts.

The resulting quantitative theorem establishes

```math
B_y(X)\gg_y X^{383/1000}.
```

Equivalently,

```math
B_y(X)\gg_y X^{0.383}.
```

This lower bound concerns the growth of inverse basins of fixed admissible target states.

It does not establish that either observed cycle has a positive asymptotic basin density.

## 12. Spectral Obstructions

The manuscript develops a nonlinear minimum operator for periodic inverse-tree weights.

The operator is monotone, positively homogeneous, and continuous.

A positive vector satisfying a strict componentwise spectral inequality provides an obstruction to the existence of a positive periodic weight certificate.

The strongest verified infinite-branch obstruction uses

- Modulus: 4096.
- Exponent: 38973/100000.
- Explicit inverse branches: 64.
- Exact selected-row checks: 3072.
- Certified analytical tail control.

The resulting obstruction excludes positive weights depending only on the residue modulo 4096 for

```math
\beta\geq0.38973.
```

Together with the positive certificate, this gives

```math
0.383\leq\beta_{\mathrm{crit}}(4096,\infty)\lt0.38973.
```

This interval concerns the specified periodic-weight certification method.

It is not an upper bound on the actual inverse-basin growth exponent.

## 13. Computational Reproducibility

The manuscript documents several complementary computational methods:

- Exact integer arithmetic.
- Exhaustive finite orbit enumeration.
- Memoized trajectory classification.
- Automatic 64-bit to 128-bit arithmetic promotion.
- Multithreaded C computation.
- Chunk-based checkpoint records.
- Exact inverse-tree weight certificates.
- Rational coefficient enclosures.
- Spectral-obstruction vectors.
- Independent certificate verification scripts.
- SHA-256 integrity checks.

The historical extension from 10⁹ to 10¹¹ classified 66 billion additional admissible starting values.

The reported extension computation used four POSIX threads and completed in approximately 8.53 hours.

Historical large-scale computations are retained as previously reported and were not independently rerun in full during the preparation of V3.

## 14. Two-Cycle Convergence Conjecture

The computational and theoretical results motivate the conjecture that every positive integer, after the appropriate 3-adic normalization, eventually enters one of the two cycles

```math
C_1=(1,2),
```

or

```math
C_7=(7,10,14,19,26,35,47).
```

The conjecture remains open.

Neither the finite exhaustive verification nor the density-one and inverse-tree results exclude every possible additional cycle or divergent integer orbit.

## 15. Scientific Scope and Limitations

The manuscript distinguishes between:

- Exact algebraic theorems.
- Rigorous 3-adic Haar-space results.
- Natural-density statements.
- Certified numerical inequalities.
- Historical finite computational evidence.
- Heuristic trajectory models.
- Open global convergence conjectures.

The positive-offset map studied here is mathematically distinct from the separate ternary (4k ± 1)/3 domain.

The spectral obstruction applies specifically to the periodic-weight certificate method and should not be interpreted as a limitation on the actual dynamical system.

## 16. Repository Materials

This directory is dedicated to Version V3 of the positive-offset ternary Collatz-type research program.

The research materials include the manuscript, source archives, LaTeX sources, computational certificates, and verification components associated with this edition.

The original Zenodo publication remains the authoritative archival reference.

## 17. Publication and Citation

**Banazadeh, Farhad (2026).**

*A Ternary (4k + 1(2))/3 Collatz-Type Map: Algebraic Inverse Trees, Certified Basin Growth, and Spectral Obstructions.*

Version V3. Zenodo.

https://doi.org/10.5281/zenodo.24200922

### BibTeX

```bibtex
@misc{banazadeh2026ternarypositivev3,
  author = {Banazadeh, Farhad},
  title = {A Ternary (4k + 1(2))/3 Collatz-Type Map:
           Algebraic Inverse Trees, Certified Basin Growth,
           and Spectral Obstructions},
  year = {2026},
  publisher = {Zenodo},
  version = {V3},
  doi = {10.5281/zenodo.24200922},
  url = {https://doi.org/10.5281/zenodo.24200922}
}
```

## 18. Author and Research Profiles

**Farhad Banazadeh**  
Independent Mathematical Researcher

- [ORCID — 0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- [DataCite Commons](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- [OEIS Research Profile](https://oeis.org/wiki/User:Farhad_Banazadeh)
- [GitHub Research Profile](https://github.com/FarhadBanazadeh)
- [Main Collatz Research Repository](../)

## 19. Research Keywords

Collatz-Type Maps · Ternary Dynamics · Positive-Offset Maps · 3-Adic Valuations · Algebraic Inverse Trees · Diophantine Cycle Equations · Density-One Descent · Haar Measure · Inverse Fibers · Certified Basin Growth · Spectral Obstructions · Nonlinear Spectral Operators · Periodic Weights · Exact Arithmetic · Computational Number Theory · Reproducible Research

---

**Farhad Banazadeh | Independent Mathematical Research | V3 | November 2026**
