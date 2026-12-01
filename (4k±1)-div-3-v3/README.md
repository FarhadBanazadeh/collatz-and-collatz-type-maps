# A Ternary (4k ± 1)/3 Collatz-Type Map — Version 3.0

## Exact 3-Adic Symbolic Dynamics, Density-One First Descent, Cycle Constraints, and an Audited Exhaustive Certification through 10¹¹

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.22964212-blue)](https://doi.org/10.5281/zenodo.22964212)
[![Version](https://img.shields.io/badge/Version-3.0-blue)](https://doi.org/10.5281/zenodo.22964212)
[![OEIS](https://img.shields.io/badge/OEIS-A185023-orange)](https://oeis.org/A185023)
[![Verification](https://img.shields.io/badge/Verification-10%5E11-brightgreen)](https://doi.org/10.5281/zenodo.22964212)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-green)](https://orcid.org/0009-0004-7023-0298)

---

**Author:** Farhad Banazadeh

**Research status:** Independent mathematical research

**Publication date:** September 25, 2026

**Version:** 3.0

**DOI:** [10.5281/zenodo.22964212](https://doi.org/10.5281/zenodo.22964212)

---

## 1. Research Overview

This manuscript presents an analytical and computational investigation of a ternary Collatz-type dynamical system defined by residue-dependent affine transformations modulo 3.

Version 3.0 substantially extends the earlier computational investigations by establishing an exact 3-adic symbolic model, deterministic first-descent identities, natural-density theorems, algebraic cycle constraints, and a fresh audited exhaustive certification through 100 billion.

The principal contributions include:

- Exact 3-adic inverse-branch decomposition.
- Independent and identically distributed signed valuation symbols under normalized Haar measure.
- Deterministic signed affine cocycle identities.
- Uniform finite-discrepancy theorem.
- Exact-rational finite-horizon first-descent densities.
- Density-one first-descent theorem.
- Algebraic exclusion of nontrivial positive accelerated cycles of periods up to six.
- Exhaustive certification of 66,666,666,667 admissible starting values.
- Exact arbitrary-precision replay of global computational records.
- Finite-verification-assisted lower bounds for hypothetical nontrivial positive cycles.

## 2. Mathematical Definition

The original ternary map is defined on the positive integers by

$$
F(k)=
\begin{cases}
k/3,&k\equiv0\pmod3,\\
(4k-1)/3,&k\equiv1\pmod3,\\
(4k+1)/3,&k\equiv2\pmod3.
\end{cases}
$$

The positive integer 1 is a fixed point:

$$
F(1)=1.
$$

The central global convergence problem asks whether every positive integer eventually reaches this fixed point.

## 3. Accelerated Ternary Map

Define the admissible state space

$$
S=\left\{k\in\mathbb{Z}_{>0}:3\nmid k\right\}.
$$

For an admissible integer, define the sign function

$$
\varepsilon(k)=
\begin{cases}
1,&k\equiv1\pmod3,\\
-1,&k\equiv2\pmod3.
\end{cases}
$$

Let

$$
a(k)=v_3(4k-\varepsilon(k)),
$$

where the valuation denotes the exact exponent of 3 dividing the affine numerator.

The accelerated map is

$$
T(k)=\frac{4k-\varepsilon(k)}{3^{a(k)}}.
$$

The acceleration preserves the admissible state space and satisfies

$$
F^{a(k)}(k)=T(k).
$$

For every admissible integer greater than 1:

- Valuation 1 produces strict local expansion.
- Valuation at least 2 produces strict local contraction.
- Every reduced image is odd.

The unique positive fixed point is 1.

## 4. Exact 3-Adic Symbolic Dynamics

On the 3-adic unit space

$$
X=\mathbb{Z}_3^{\times},
$$

the inverse branches are

$$
\phi_{\varepsilon,a}(y)=
\frac{\varepsilon+3^a y}{4},
\qquad
\varepsilon\in\left\{-1,1\right\},
\qquad
a\geq1.
$$

After removing a countable exceptional set of Haar measure zero, these branches yield an exact symbolic decomposition.

Under normalized Haar measure,

$$
\Pr(\varepsilon=e,\ a=r)=3^{-r}.
$$

Consequently,

$$
\Pr(\varepsilon=e)=\frac{1}{2},
$$

and

$$
\Pr(a=r)=\frac{2}{3^r}.
$$

The signed valuation pairs are independent and identically distributed.

The valuation moments are

$$
\mathbb{E}[a]=\frac{3}{2},
\qquad
\mathrm{Var}(a)=\frac{3}{4}.
$$

The critical multiplicative slope is

$$
\alpha=\log_3 4
\approx1.261859507142914874.
$$

The typical 3-adic valuation rate therefore exceeds the critical slope.

This is an exact measure-theoretic result, not an assumed probabilistic model for every individual positive integer orbit.

## 5. Exact Signed Affine Cocycle

For an accelerated orbit, write

$$
x_0=x,
\qquad
x_{j+1}=T(x_j),
$$

and define

$$
A_t=\sum_{j=0}^{t-1}a_j,
$$

where

$$
a_j=a(x_j),
\qquad
\varepsilon_j=\varepsilon(x_j).
$$

The exact multi-step identity is

$$
T^t(x)=\frac{4^t x-C_t}{3^{A_t}},
$$

where

$$
C_t=
\sum_{j=0}^{t-1}
\varepsilon_j4^{t-1-j}3^{A_j}.
$$

The signed correction term satisfies the recurrence

$$
C_{t+1}=4C_t+\varepsilon_t3^{A_t},
\qquad
C_0=0.
$$

A universal normalized correction bound is established:

$$
\frac{|C_t|}{3^{A_t}}
\leq
\left(\frac{4}{3}\right)^t-1.
$$

These identities provide a deterministic foundation for first-descent analysis and periodic-orbit constraints.

## 6. First Descent and the Valuation Barrier

The exact strict-descent criterion at accelerated depth t is

$$
T^t(x)<x.
$$

Using the signed affine cocycle identity, this is equivalent to

$$
(4^t-3^{A_t})x<C_t.
$$

The first strict reduced descent occurs at the smallest positive t satisfying this inequality.

The critical valuation barrier is

$$
A_t=t\log_3 4.
$$

The manuscript establishes that, for every fixed finite horizon, disagreements between actual first-descent survival and valuation-barrier survival are confined to an explicitly bounded finite interval.

Selected certified discrepancy cutoffs are:

| Horizon | Integer cutoff |
|---:|---:|
| 10 | 82 |
| 20 | 8,808 |
| 30 | 38,211 |
| 40 | 1,060,106 |
| 50 | 84,746,117 |
| 100 | 29,226,808,579,889 |

In particular, for every admissible integer

$$
x\geq84,746,117,
$$

actual no-first-descent survival through depth 50 is equivalent to valuation-barrier survival through the same horizon.

## 7. Exact-Rational Dynamic Programming

Define the barrier-survivor set

$$
B_m=\left\{x:A_t(x)<t\log_3 4,\quad 1\leq t\leq m\right\}.
$$

The manuscript computes its Haar measure using exact-rational dynamic programming.

| Reduced horizon | Barrier-survival probability | First-descent density |
|---:|---:|---:|
| 6 | 0.175582990397805213 | 0.824417009602194787 |
| 10 | 0.092488159551107272 | 0.907511840448892728 |
| 20 | 0.027761091757698629 | 0.972238908242301371 |
| 25 | 0.017778910915217290 | 0.982221089084782710 |
| 30 | 0.011001198894873564 | 0.988998801105126436 |
| 40 | 0.004976589672990874 | 0.995023410327009126 |
| 50 | 0.002371926204921184 | 0.997628073795078816 |

At depth 50, the exact rational survival probability is

$$
\mu(B_{50})=
\frac{301646097509840481608007680}
{127173474825648610542883299603}.
$$

The corresponding relative natural density of admissible integers exhibiting first descent within 50 accelerated edges is approximately **99.76280738%**.

## 8. Density-One First-Descent Theorem

A Chernoff estimate establishes the exponential upper bound

$$
\mu(B_m)\leq\rho^m,
$$

where

$$
\rho\approx0.952392652605812657<1.
$$

Combining the exact symbolic law, finite-discrepancy theorem, and natural-density transfer establishes that the set of admissible integers that never descend below their starting value has relative natural density zero.

Therefore,

$$
d_S\left(\left\{n\in S:\exists j\geq1,\quad T^j(n)<n\right\}\right)=1.
$$

The corresponding first-descent property also holds with ordinary natural density one for the original map on all positive integers.

Universal first descent for admissible integers greater than 1 is equivalent to global convergence to 1 by strong induction.

However, density-one first descent does not establish universal first descent or global convergence.

## 9. Audited Exhaustive Computational Certification

Version 3.0 reports a fresh two-phase exhaustive computation through

$$
N=10^{11}=100,000,000,000.
$$

### Phase I — Full-Base Verification

Every admissible starting value through 10⁹ was freshly recomputed to the fixed point 1.

### Phase II — Extension Certification

Every admissible starting value in the interval from 10⁹ to 10¹¹, excluding the already verified base, was certified by first entry into that base.

### Computational Summary

| Parameter | Result |
|---|---:|
| Upper verification bound | 100,000,000,000 |
| Total admissible starts | 66,666,666,667 |
| Nonfixed admissible starts | 66,666,666,666 |
| Nonfixed starts exhibiting strict first descent | 66,666,666,666 |
| Unresolved cases | 0 |
| Arithmetic overflows | 0 |
| Invariant failures | 0 |
| Step-limit failures | 0 |
| Unknown cycles | 0 |
| Full-base checkpoints | 10 |
| Extension checkpoints | 990 |
| Total production checkpoints | 1,000 |
| Arbitrary-precision record replays | 9 |

Every positive multiple of 3 reduces by repeated division to an admissible integer.

Consequently, the finite certification covers convergence for all positive starting integers through 10¹¹.

## 10. Exact Barrier-Crossing Coincidence

One of the principal computational findings of Version 3.0 is the exact coincidence between:

- The first strict reduced descent below the starting value.
- The first crossing of the critical valuation barrier.

This coincidence was observed for all 66,666,666,666 nonfixed admissible starting values in the certified domain.

An independent depth-50 discrepancy audit also reported zero discrepancy cases throughout the complete possible discrepancy zone.

This is a finite computational result. Universal barrier-crossing rigidity remains an open problem.

## 11. Global Computational Records

The audited computation reports the following records within the certified domain.

| Record | Value | Starting integer |
|---|---:|---:|
| Maximum reduced steps to certificate | 431 | 58,528,894,046 |
| Maximum original steps to certificate | 548 | 58,528,894,046 |
| Maximum reduced first-descent edges | 382 | 58,528,894,046 |
| Maximum original first-descent steps | 483 | 58,528,894,046 |
| Largest reduced state | 772,688,843,721,858,022,441 | 72,496,238,260 |
| Largest original-map state | 1,030,251,791,629,144,029,921 | 72,496,238,260 |
| Largest single 3-adic valuation | 25 | 28,274,844,190 |
| Longest consecutive valuation-1 run | 63 | 85,550,841,914 |

The largest observed original-map state exceeds the capacity of unsigned 64-bit arithmetic.

The production computation uses fixed-width arithmetic with overflow checks, while nine global record starts were independently replayed using arbitrary-precision arithmetic and exact signed-cocycle verification.

Certificate-segment lengths must not be confused with complete stopping times to the fixed point 1.

## 12. Algebraic Cycle Analysis

For a hypothetical accelerated cycle of period

$$
\ell\geq1,
$$

define the total valuation

$$
A=\sum_{j=0}^{\ell-1}a_j.
$$

The exact cycle equation is

$$
x_0=
\frac{
\sum_{j=0}^{\ell-1}
\varepsilon_j4^{\ell-1-j}3^{A_j}
}{
4^\ell-3^A
}.
$$

The cycle-product identity is

$$
3^A=
\prod_{j=0}^{\ell-1}
\left(4-\frac{\varepsilon_j}{x_j}\right).
$$

The manuscript establishes:

- Uniqueness of the positive fixed point 1.
- Odd symmetry of the signed extension.
- Oddness of every accelerated periodic state.
- Necessary expansion and contraction steps in every nontrivial positive cycle.
- Unconditional exclusion of nontrivial positive accelerated cycles of periods 1 through 6.

## 13. Lower Bounds for Hypothetical Nontrivial Cycles

Combining the exhaustive finite certification, deterministic cycle-product identity, and an exact continued-fraction certificate for

$$
\log_3 4
$$

gives the following necessary conditions for any hypothetical nontrivial positive accelerated cycle.

| Cycle parameter | Certified lower bound |
|---|---:|
| Minimum cycle state | 100,000,000,001 |
| Accelerated period | 150,997 |
| Total 3-adic valuation | 190,537 |

Equivalently,

$$
m\geq100,000,000,001,
$$

$$
\ell\geq150,997,
$$

and

$$
A\geq190,537.
$$

Here, m denotes the minimum state of the hypothetical positive accelerated cycle.

These bounds combine exact mathematical arguments with the finite computational certification.

They do not exclude every possible nontrivial positive cycle.

## 14. Computational Reproducibility and Audit

According to the manuscript, the original publication archive includes:

- Frozen production scanner source code.
- Build and execution metadata.
- Exact barrier and theoretical cutoff certificates.
- Full-base and extension checkpoints.
- Checkpoint anomaly files.
- Strict aggregate summaries.
- Independent depth-50 discrepancy audit.
- Complete discrepancy-case TSV.
- Global computational record tables.
- Arbitrary-precision replay trajectories.
- Short-cycle obstruction certificates.
- Continued-fraction cycle-bound certificates.
- Recursive SHA-256 manifests.

The manuscript reports that all 1,000 expected production checkpoints were present without interval gaps or overlaps, all failure counters were zero, and the final archive passed its recursive SHA-256 integrity verification.

The full-base statistics and extension certificate-segment statistics are intentionally distinguished to preserve their correct mathematical and computational interpretation.

## 15. OEIS Integration

### OEIS A185023

The original ternary map investigated in this research is associated with integer sequence A185023 in The On-Line Encyclopedia of Integer Sequences (OEIS).

The sequence concerns the number of iterations required for a positive integer to reach the fixed point 1 under the original ternary map.

- **OEIS identifier:** A185023.
- **Original sequence author:** Michel Lagneau.
- **Research contributor:** Farhad Banazadeh.
- **OEIS entry:** https://oeis.org/A185023
- **Related research publication:** https://doi.org/10.5281/zenodo.22964212

The original sequence authorship is acknowledged and distinguished from subsequent theoretical and computational research contributions.

The ordinary stopping times represented by the OEIS sequence should be distinguished from accelerated first-descent times and finite certificate-segment lengths.

## 16. Open Mathematical Problems

The principal remaining research questions include:

- Universal first descent for every admissible integer greater than 1.
- Global convergence of every positive integer to the fixed point 1.
- Universal coincidence of first descent and valuation-barrier crossing.
- Existence or nonexistence of additional positive periodic orbits.
- Asymptotic behavior of barrier-survival probabilities.
- Rigidity of low-valuation orbit prefixes.
- Further improvements to the lower bounds for hypothetical nontrivial cycles.

The central global convergence conjecture remains open.

## 17. Repository Contents

This directory is dedicated to Version 3.0 of the ternary Collatz-type map research.

| File format | Description |
|---|---|
| PDF | Complete 30-page research manuscript |
| ZIP | Original Zenodo supplementary computational archive |
| TEX | LaTeX manuscript source |
| README.md | Scientific overview, mathematical definitions, computational results, and citation information |

The version-specific directory preserves the manuscript and its supporting research materials independently of earlier versions.

## 18. Research Version History

| Version | Research scope | Zenodo DOI |
|---|---|---|
| v1 | Initial definition, heuristic analysis, and computational verification through 10⁹ | [10.5281/zenodo.22195652](https://doi.org/10.5281/zenodo.22195652) |
| v2 | Extended 128-bit exhaustive certification through 10¹¹ | [10.5281/zenodo.22685074](https://doi.org/10.5281/zenodo.22685074) |
| v3.0 | Exact 3-adic symbolic dynamics, density-one first descent, cycle constraints, and fresh audited certification through 10¹¹ | [10.5281/zenodo.22964212](https://doi.org/10.5281/zenodo.22964212) |

Version 3.0 represents a substantial theoretical and computational development rather than merely an increase in the numerical verification bound.

Earlier versions are preserved as part of the research history.

## 19. Scientific Scope and Claim Boundaries

This research distinguishes four logically separate levels:

1. Exact 3-adic measure-theoretic results.
2. Deterministic integer-orbit identities and algebraic theorems.
3. Natural-density results for ordinary positive integers.
4. Finite exhaustive computational certification.

The manuscript acknowledges antecedents in generalized Collatz dynamics, including the closely related (3, 4)-directed Collatz variant studied by E. Säkkinen.

Elementary block identities with established antecedents are not presented as isolated novelty.

Neither density-one first descent nor exhaustive verification through 10¹¹ constitutes a proof of universal convergence.

This work does not claim to solve the classical 3x + 1 Collatz conjecture.

## 20. Publication and Citation

Farhad Banazadeh (2026).

*A Ternary (4k ± 1)/3 Collatz-Type Map: Exact 3-Adic Symbolic Dynamics, Density-One First Descent, Cycle Constraints, and an Audited Exhaustive Certification through 10¹¹.*

Version 3.0. Zenodo. September 25, 2026.

**Permanent DOI:** https://doi.org/10.5281/zenodo.22964212

### BibTeX

```bibtex
@misc{banazadeh2026ternaryv3,
  author    = {Banazadeh, Farhad},
  title     = {A Ternary $(4k \pm 1)/3$ Collatz-Type Map:
               Exact 3-Adic Symbolic Dynamics,
               Density-One First Descent, Cycle Constraints,
               and an Audited Exhaustive Certification
               through $10^{11}$},
  year      = {2026},
  month     = sep,
  version   = {3.0},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.22964212},
  url       = {https://doi.org/10.5281/zenodo.22964212}
}
```

## 21. Author and Research Profiles

**Farhad Banazadeh**

Independent Mathematical Researcher

- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **DataCite Commons:** [Research Publication Record](https://commons.datacite.org/doi.org/10.5281/zenodo.22964212)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **OEIS:** [Farhad Banazadeh](https://oeis.org/wiki/User:Farhad_Banazadeh)
- **Zenodo:** [Research Publication](https://doi.org/10.5281/zenodo.22964212)
- **Research repository:** Collatz and Collatz-Type Maps
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)

## 22. Research Keywords

Collatz-type maps · Generalized Collatz dynamics · Ternary dynamical systems · Number theory · 3-adic valuation · 3-adic symbolic dynamics · Haar measure · Signed affine cocycle · First descent · Stopping times · Natural density · Density-one theorem · Valuation barrier · Exact-rational dynamic programming · Chernoff bounds · Periodic orbits · Cycle constraints · Continued fractions · Exhaustive computational verification · 128-bit arithmetic · Arbitrary-precision arithmetic · Computational number theory · Reproducible research · OEIS A185023

---

*Research preservation, mathematical transparency, computational reproducibility, and version-specific scientific documentation.*
