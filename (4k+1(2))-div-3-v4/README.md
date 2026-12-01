# Arithmetic Cylinders, Bernoulli Coding, and Finite-Word Statistics for the Ternary (4k + 1(2))/3 Collatz-Type Map — V4

![Research](https://img.shields.io/badge/Research-Number%20Theory-blue)
![Version](https://img.shields.io/badge/Version-V4-orange)
![Dynamics](https://img.shields.io/badge/Dynamics-Bernoulli%20Coding-purple)
![Arithmetic](https://img.shields.io/badge/Arithmetic-3--Adic%20Dynamics-blue)
![Statistics](https://img.shields.io/badge/Statistics-Exact%20Finite%20Words-green)
![Entropy](https://img.shields.io/badge/Entropy-Exact-green)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24421155.svg)](https://doi.org/10.5281/zenodo.24421155)

## 1. Research Overview

**Arithmetic Cylinders, Bernoulli Coding, and Finite-Word Statistics for the Ternary (4k + 1(2))/3 Collatz-Type Map**

**Author:** Farhad Banazadeh  
**Affiliation:** Independent Mathematical Researcher  
**Version:** V4  
**Date:** November 21, 2026  
**Manuscript length:** 28 pages  
**DOI:** [10.5281/zenodo.24421155](https://doi.org/10.5281/zenodo.24421155)

### Associated OEIS Sequence

The positive-offset ternary (4k + 1(2))/3 Collatz-type map studied in this research is associated with the following registered sequence in The On-Line Encyclopedia of Integer Sequences (OEIS):

- **OEIS identifier:** A399761
- **Contributor:** Farhad Banazadeh
- **Sequence record:** https://oeis.org/A399761

The OEIS entry provides a complementary reference for the arithmetic dynamical system investigated in this publication.
This manuscript develops a systematic arithmetic and measure-theoretic framework for the positive-offset ternary Collatz-type map.

The principal contributions concern exact finite arithmetic cylinders, mixed-modulus congruence fibers, measurable Bernoulli coding, entropy, conditional valuation compositions, modular distributions, valuation bridges, extremal statistics, run-length profiles, and algebraic constraints on periodic symbolic words.

The work distinguishes rigorously between finite arithmetic densities on positive integers and probabilistic laws under normalized Haar measure on the 3-adic units.

## 2. Definition of the Accelerated Map

Let

$$D=\{n\in\mathbb Z_{>0}:3\nmid n\}.$$

Define

$$d(n)=\begin{cases}
2,&n\equiv1\pmod3,\\
1,&n\equiv2\pmod3.
\end{cases}$$

The mandatory-inclusive valuation is

$$b(n)=v_3(4n+d(n)).$$

The accelerated map is

$$\boxed{T(n)=\frac{4n+d(n)}{3^{b(n)}}}.$$

Since the numerator is divisible by 3,

$$b(n)\geq1.$$

Consequently,

$$T:D\longrightarrow D.$$

The offset rule is essential to the arithmetic and symbolic structure developed in this manuscript.

## 3. Previously Observed Cycles

The two cycles established in the preceding studies are:

### Cycle C₁ — Period 2

$$1\longrightarrow2\longrightarrow1.$$

### Cycle C₇ — Period 7

$$7\longrightarrow10\longrightarrow14\longrightarrow19\longrightarrow26\longrightarrow35\longrightarrow47\longrightarrow7.$$

These cycles were documented in the author's earlier research and are not presented as new discoveries in V4.

The existence or absence of additional positive-integer cycles remains an open global question.

## 4. Principal Research Contributions

- Exact affine identities for arbitrary finite symbolic itineraries.
- Complete arithmetic classification of finite-word cylinders.
- Exact natural densities of prescribed offset–valuation words.
- Terminal congruence fibers at arbitrary 3-adic precision.
- Mixed 2-adic and 3-adic congruence criteria.
- Measurable one-sided Bernoulli coding.
- Haar-measure preservation and mixing of all finite orders.
- Exact Kolmogorov–Sinai entropy.
- Uniform conditional valuation compositions.
- Exact modular laws and exponential Fourier decay.
- Valuation bridges, martingales, and covariance identities.
- Maximum-valuation distributions and extremal-position statistics.
- Joint run-count and longest-run multiplicity distributions.
- Refined run-length occupancy and threshold profiles.
- Multiplicity generating functions and singleton power sums.
- Integer-only recurrences for exact residual feasibility.
- Finite-depth exponential concentration under Haar measure.
- Exact realizability criteria for periodic symbolic words.
- Binary congruence synchronization and valuation recovery.
- Local divisibility sieves and cycle-height constraints.

## 5. Exact Affine Iteration Identity

Let the symbolic alphabet be

$$\mathcal A=\{(d,b):d\in\{1,2\},\ b\geq1\}.$$

For a prescribed word

$$w=((d_0,b_0),\ldots,(d_{m-1},b_{m-1})),$$

define

$$B_j=\sum_{i=0}^{j-1}b_i,\qquad B=B_m,$$

and

$$C_w=\sum_{j=0}^{m-1}4^{m-1-j}3^{B_j}d_j.$$

For every positive integer realizing the word,

$$\boxed{3^BT^m(n)=4^mn+C_w}.$$

This identity provides the algebraic foundation for the finite-cylinder and periodic-word results.

## 6. Exact Arithmetic Cylinders

For every prescribed finite word w, its positive-integer cylinder consists of exactly two residue classes modulo

$$3^{B+1}.$$

These classes are explicitly given by

$$n\equiv4^{-m}(3^Bt-C_w)\pmod{3^{B+1}},$$

where

$$t\in\{1,2\}.$$

The absolute natural density is

$$\boxed{\mathrm{dens}(C_D(w))=\frac{2}{3^{B+1}}}.$$

The relative natural density within D is

$$\boxed{\mathrm{dens}_D(C_D(w))=3^{-B}}.$$

Equivalently,

$$\mathrm{dens}_D(C_D(w))=\prod_{j=0}^{m-1}3^{-b_j}.$$

For a prescribed valuation word without specified offsets, the relative density becomes

$$\prod_{j=0}^{m-1}\frac{2}{3^{b_j}}.$$

Conditional on the valuation word, all corresponding offset words have equal relative density.

## 7. Terminal Precision and Mixed-Modulus Fibers

For a fixed word w and terminal unit residue

$$T^m(n)\equiv t\pmod{3^s},$$

the corresponding initial values form exactly one residue class modulo

$$3^{B+s}.$$

Its absolute natural density is

$$3^{-(B+s)}.$$

If an additional terminal constraint is imposed,

$$T^m(n)\equiv r\pmod{2^k},$$

define

$$g=2^{\min(2m,k)}.$$

The mixed-modulus system is compatible if and only if

$$\boxed{3^Br\equiv C_w\pmod g}.$$

When compatible, it determines exactly g initial residue classes modulo

$$2^k3^{B+s},$$

with total absolute density

$$\frac{g}{2^k3^{B+s}}.$$

This is an exact local congruence theorem and does not impose periodic orbit closure.

## 8. Measurable Bernoulli Coding

Consider the 3-adic unit space

$$U=\mathbb Z_3^\times$$

with normalized Haar measure.

The inverse branches are

$$F_{d,b}(y)=\frac{3^by-d}{4}.$$

Each branch has normalized Haar measure

$$p(d,b)=3^{-b}.$$

The itinerary map is

$$\Phi(x)=((d(T^jx),b(T^jx)))_{j\geq0}.$$

The manuscript establishes a measure-theoretic isomorphism, modulo null sets, between the 3-adic dynamical system and the countable-alphabet one-sided Bernoulli shift.

The coding satisfies

$$\Phi\circ T=\sigma\circ\Phi,$$

where σ denotes the left shift.

Consequences include:

- Preservation of normalized Haar measure.
- Independence of symbolic coordinates under the product measure.
- Strong mixing.
- Mixing of all finite orders.
- An exact entropy formula.

The exceptional set consists of the two numerator roots and their finite inverse-branch preimages. It is countable and has Haar measure zero.

## 9. Exact Kolmogorov–Sinai Entropy

The entropy of the symbolic system is

$$h_{\mu_U}(T)=-\sum_{d=1}^{2}\sum_{b=1}^{\infty}3^{-b}\log(3^{-b}).$$

Therefore,

$$\boxed{h_{\mu_U}(T)=\frac32\log3}.$$

This entropy identity is a property of the normalized Haar-measure dynamical system.

It is not an assertion about the empirical entropy of every positive-integer trajectory.

## 10. Valuation Distribution and Conditional Compositions

Under normalized Haar measure,

$$\Pr(b=j)=\frac{2}{3^j},\qquad j\geq1.$$

The corresponding moments are

$$\mathbb E[b]=\frac32,$$

$$\mathbb E[b^2]=3,$$

$$\mathrm{Var}(b)=\frac34.$$

The one-step valuation distribution and its moments already appear in the preceding research.

The V4 manuscript develops their full finite-word consequences.

For fixed word length m and total valuation

$$B=\sum_{j=0}^{m-1}b_j,$$

every positive ordered composition of B into m parts has equal conditional relative natural density

$$\boxed{\binom{B-1}{m-1}^{-1}}.$$

The conditioning event itself has relative natural density

$$\binom{B-1}{m-1}2^m3^{-B}.$$

This establishes an exact connection between arithmetic cylinders and finite-composition combinatorics.

## 11. Maximum-Valuation Statistics

Let

$$M=\max_{0\leq j\leq m-1}b_j.$$

Conditional on total valuation B, the exact distribution is

$$\Pr_D(M\leq H\mid B)=
\frac{\displaystyle\sum_{i=0}^{m}(-1)^i\binom mi\binom{B-iH-1}{m-1}}
{\displaystyle\binom{B-1}{m-1}}.$$

The support satisfies

$$\left\lceil\frac Bm\right\rceil\leq M\leq B-m+1.$$

The manuscript also develops exact formulas for maximum multiplicities, first and last maximizing positions, extremal spans, and clusters of maximal valuations.

## 12. Modular Laws and Fourier Decay

Define cumulative valuations by

$$S_m=\sum_{j=0}^{m-1}b(T^jx).$$

For a modulus q, put

$$\omega=e^{2\pi i/q}.$$

The Fourier coefficients of the one-step valuation distribution are

$$A_k=\frac{2\omega^k}{3-\omega^k}.$$

The exact Haar residue distribution is

$$h_{m,q}(r)=\frac1q\sum_{k=0}^{q-1}\omega^{-kr}A_k^m.$$

For

$$\lambda_q=\max_{1\leq k\leq q-1}|A_k|,$$

where the constant satisfies

$$\lambda_q\lt1,$$

the deviation from uniformity satisfies

$$\left|h_{m,q}(r)-\frac1q\right|
\leq\frac{q-1}{q}\lambda_q^m.$$

In particular, the parity distribution is

$$\Pr(S_m\equiv0\pmod2)=\frac{1+(-1/2)^m}{2},$$

$$\Pr(S_m\equiv1\pmod2)=\frac{1-(-1/2)^m}{2}.$$

The manuscript further establishes joint modular observations and character-correlation identities.

These unbounded-valuation laws are stated under normalized Haar measure.

## 13. Exact Valuation Bridges

Conditional on

$$S_t=N,$$

the partial-sum distribution is

$$\Pr_D(S_s=a\mid S_t=N)=
\frac{\binom{a-1}{s-1}\binom{N-a-1}{t-s-1}}
{\binom{N-1}{t-1}}.$$

The remaining-average process

$$A_s=\frac{N-S_s}{t-s}$$

is a martingale under the conditional bridge law.

For distinct valuation positions,

$$\mathrm{Cov}(b_i,b_j\mid S_t=N)
=-\frac{N(N-t)}{t^2(t+1)}.$$

The conditional variance is

$$\mathrm{Var}(b_i\mid S_t=N)
=\frac{N(N-t)(t-1)}{t^2(t+1)}.$$

These identities describe finite conditional arithmetic statistics rather than an assumed stochastic evolution of individual integer trajectories.

## 14. Runs of High Valuations

For a fixed threshold

$$h\geq2,$$

define

$$X_j=\mathbf1_{\{b(T^jx)\geq h\}}.$$

Under normalized Haar measure, the indicators form an independent Bernoulli family with parameter

$$\boxed{p_h=3^{1-h}}.$$

The manuscript derives exact joint distributions involving:

- Number of threshold exceedances.
- Number of consecutive occupied runs.
- Longest run length.
- Multiplicity of the longest run.
- Occupied endpoints.
- Boundary-sensitive moments.
- Factorial moments of run multiplicities.

These are exact finite-dimensional Haar probabilities.

## 15. Refined Run-Length and Occupancy Profiles

Conditional on a fixed number of maximal-valuation positions, their locations form a uniform subset of the finite index set.

Given k maximal sites and r consecutive runs, the ordered run lengths are uniformly distributed over the positive compositions of k into r parts.

The number of such compositions is

$$\binom{k-1}{r-1}.$$

The manuscript develops a unified treatment of:

- Complete run-length histograms.
- Singleton runs.
- Endpoint contact.
- Threshold-occupancy profiles.
- Joint threshold moments and covariances.
- Sampling and deletion of runs.
- Minimum and maximum run lengths.
- Highest distinct lengths and their multiplicities.
- Residual multiplicity profiles.
- Singleton first and second power sums.

The resulting formulas use exact finite coefficient extraction and integer combinatorics.

## 16. Exact Residual Feasibility

The manuscript introduces an integer recurrence for counting ordered words with prescribed:

- Word length.
- Total sum.
- Number of distinct symbols.
- Number of singleton symbols.
- Singleton first power sum.
- Singleton second power sum.

A prescribed residual profile is feasible precisely when its associated integer count is positive.

For singleton levels with first and second power sums W and U, a necessary arithmetic condition is

$$U\equiv W\pmod2.$$

For p distinct singleton levels, the manuscript also establishes the dispersion inequality

$$\boxed{pU-W^2\geq\frac{p^2(p^2-1)}{12}}.$$

These necessary constraints are distinguished from the complete feasibility criterion supplied by the integer recurrence.

## 17. Finite-Depth Concentration

The Bernoulli coding provides exact finite-depth generating functions and quantitative bounds for cumulative valuations.

The manuscript develops:

- Joint total-valuation and maximum-valuation laws.
- Quantitative cutoff errors.
- Finite-depth generating functions.
- Expected maximum valuations.
- Exponential concentration inequalities.

Unconditional concentration results involving unbounded valuations are formulated under normalized Haar measure.

Their transfer to positive-integer natural density is not assumed without an additional uniform-tail argument.

## 18. Periodic Symbolic Words and Cycle Constraints

For a positive periodic orbit whose period divides m, the affine identity yields

$$(3^B-4^m)n=C_w.$$

Thus every positive periodic realization must satisfy

$$3^B>4^m.$$

Equivalently,

$$\frac Bm>\log_3 4.$$

The manuscript develops an exact one-divisibility criterion for the realizability of prescribed periodic symbolic words.

Further results include:

- One-step ternary transition classes.
- Parity synchronization along cycles.
- Successor residues modulo 8 and 16.
- Recovery of valuation exponents at binary precision.
- Strict ascent and descent criteria.
- Constraints on cyclic extrema.
- Effective cutoffs for unknown cyclic valuations.
- Local divisibility sieves.
- Cycle-height bounds.
- Ascent-frequency constraints.
- Cyclic residue conditions at powers of two.

These results constrain possible cycles without establishing their complete global classification.

## 19. Reproducible Arithmetic Examples

### One-symbol cylinder

For the symbol

$$(d,b)=(2,1),$$

the corresponding positive-integer classes are

$$n\equiv1,7\pmod9.$$

Their combined absolute natural density is

$$\frac29,$$

and their relative density in D is

$$\frac13.$$

### Two-symbol cylinder

For

$$w=((2,1),(1,2)),$$

one obtains

$$B=3,\qquad C_w=11.$$

The initial residue classes satisfy

$$n\equiv16^{-1}(27t-11)\pmod{81},$$

where t is either 1 or 2.

Explicitly, these classes are

$$n\equiv1,28\pmod{81}.$$

The combined absolute natural density is

$$\frac{2}{81}.$$

These examples illustrate the exact arithmetic-cylinder construction.

## 20. Computational Reproducibility

The manuscript describes accompanying verification scripts for independently checking:

- Finite symbolic words.
- Arithmetic residue classes.
- Binary run configurations.
- Joint run–endpoint–longest-run coefficients.
- Conditional run-count moments.
- Factorial moments of longest-run multiplicities.

Reported finite checks include:

| Verification component | Reported bound |
|---|---:|
| Binary run configurations and conditional run-count moments | Word length 12 |
| Factorial moments of longest-run multiplicity | Word length 11 |

These finite checks test formulas, implementations, and boundary conventions.

The mathematical theorems are established algebraically and do not depend on the tested enumeration bounds.

## 21. Research Development: V1–V4

| Version | Date | Principal research focus |
|---|---|---|
| V1 | September 3, 2026 | Theoretical analysis and exhaustive computational verification through 10⁹ |
| V2 | September 18, 2026 | Extended exhaustive computational verification through 10¹¹ |
| V3 | November 13, 2026 | Algebraic inverse trees, certified basin growth, and spectral obstructions |
| V4 | November 21, 2026 | Arithmetic cylinders, Bernoulli coding, finite-word statistics, and periodic-word constraints |

### V1 — Foundational Study

*A Ternary (4k + 1(2))/3 Collatz-Type Map with Two Attracting Cycles: Theoretical Analysis and Exhaustive Computational Verification up to 10⁹.*

[DOI: 10.5281/zenodo.22279137](https://doi.org/10.5281/zenodo.22279137)

### V2 — Extended Computational Study

*A Ternary (4k + 1(2))/3 Collatz-Type Map with Two Attracting Cycles: Theoretical Analysis and Exhaustive Computational Verification up to 10¹¹.*

[DOI: 10.5281/zenodo.22823314](https://doi.org/10.5281/zenodo.22823314)

### V3 — Inverse Trees and Spectral Analysis

*A Ternary (4k + 1(2))/3 Collatz-Type Map: Algebraic Inverse Trees, Certified Basin Growth, and Spectral Obstructions.*

[DOI: 10.5281/zenodo.24200922](https://doi.org/10.5281/zenodo.24200922)

### V4 — Arithmetic and Symbolic Dynamics

*Arithmetic Cylinders, Bernoulli Coding, and Finite-Word Statistics for the Ternary (4k + 1(2))/3 Collatz-Type Map.*

[DOI: 10.5281/zenodo.24421155](https://doi.org/10.5281/zenodo.24421155)

The earlier computational classifications provide historical context for V4 and are not presented as newly executed exhaustive computations in this edition.

## 22. Scientific Scope and Limitations

The manuscript carefully distinguishes between:

| Mathematical framework | Scope |
|---|---|
| Exact arithmetic cylinders | Positive-integer residue classes |
| Conditional natural densities | Fixed finite words and fixed valuation totals |
| Bernoulli coding | Normalized Haar measure on 3-adic units |
| Entropy and mixing | Measure-theoretic dynamical system |
| Unconditional valuation statistics | Haar probability |
| Periodic-word criteria | Exact algebraic and congruence constraints |
| Historical computational verification | Finite tested ranges |
| Universal convergence | Open problem |

The results do not establish:

- Universal convergence of positive-integer trajectories.
- Absence of additional positive-integer cycles.
- Independence along every individual integer orbit.
- Empirical Bernoulli frequencies for arbitrary integer trajectories.
- Global priority over the existing mathematical literature.

Some combinatorial identities may be classical or implicit in earlier literature. Their role here is their exact application to the arithmetic cylinders of the specified ternary map.

Independent mathematical referee review and systematic literature comparison remain outstanding.

## 23. Repository Materials

This directory is dedicated to V4 of the positive-offset ternary Collatz-type research program.

The intended archival materials are:

- Original research manuscript in PDF format.
- Original Zenodo source archive.
- Revised LaTeX source.
- Research documentation.
- Associated verification materials, where included in the source archive.

The Zenodo publication remains the authoritative archival reference for this edition.

## 24. Publication and Citation

**Banazadeh, Farhad (2026).**

*Arithmetic Cylinders, Bernoulli Coding, and Finite-Word Statistics for the Ternary (4k + 1(2))/3 Collatz-Type Map.*

Version V4. Zenodo. November 21, 2026.

https://doi.org/10.5281/zenodo.24421155

### BibTeX

```bibtex
@misc{banazadeh2026ternarypositivev4,
  author = {Banazadeh, Farhad},
  title = {Arithmetic Cylinders, Bernoulli Coding,
           and Finite-Word Statistics for the Ternary
           (4k + 1(2))/3 Collatz-Type Map},
  year = {2026},
  month = {nov},
  publisher = {Zenodo},
  version = {V4},
  doi = {10.5281/zenodo.24421155},
  url = {https://doi.org/10.5281/zenodo.24421155}
}
```

## 25. Author and Research Profiles

**Farhad Banazadeh**  
Independent Mathematical Researcher

- [ORCID — 0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- [DataCite Commons](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- [OEIS Research Profile](https://oeis.org/wiki/User:Farhad_Banazadeh)
- [GitHub Research Profile](https://github.com/FarhadBanazadeh)
- [Main Collatz Research Repository](../)

## 26. Research Keywords

Collatz-Type Maps · Ternary Dynamics · Positive-Offset Maps · Arithmetic Cylinders · Symbolic Dynamics · Bernoulli Shifts · 3-Adic Dynamics · Haar Measure · Ergodic Theory · Kolmogorov–Sinai Entropy · Fourier Analysis · Natural Density · Valuation Bridges · Finite-Word Statistics · Ordered Compositions · Run-Length Distributions · Extremal Statistics · Generating Functions · Periodic Symbolic Words · Diophantine Cycle Constraints · Mixed-Modulus Congruences · Computational Number Theory · Reproducible Research

---

**Farhad Banazadeh | Independent Mathematical Research | V4 | November 2026**
