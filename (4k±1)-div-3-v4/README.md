# Phase-Modulated Strict Barrier Asymptotics for the (4k ± 1)/3 Domain — V4

![Research](https://img.shields.io/badge/Research-Number%20Theory-blue)
![Version](https://img.shields.io/badge/Version-V4-orange)
![Model](https://img.shields.io/badge/Model-IID%20Geometric-purple)
![Certificate](https://img.shields.io/badge/Certificate-Directed%20Decimal-green)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24079772.svg)](https://doi.org/10.5281/zenodo.24079772)

## 1. Research Overview

**Phase-Modulated Strict Barrier Asymptotics for the (4k ± 1)/3 Domain: An IID Geometric Valuation Model**

**Author:** Farhad Banazadeh  
**Affiliation:** Independent Mathematical Researcher  
**Version:** V4  
**Date:** November 9, 2026  
**DOI:** [10.5281/zenodo.24079772](https://doi.org/10.5281/zenodo.24079772)

This manuscript develops a probabilistic framework for the strict valuation barrier associated with the ternary accelerated Collatz-type domain.

The research investigates exact persistence probabilities, irrational phase modulation, exponential tilting, lattice asymptotics, Fourier coefficients, discontinuous periodic functions, and reproducible numerical certificates.

## 2. The Underlying Collatz-Type Map

The deterministic integer map associated with the research program is

$$
F(k)=
\begin{cases}
k/3, & k\equiv0\pmod3,\\
(4k-1)/3, & k\equiv1\pmod3,\\
(4k+1)/3, & k\equiv2\pmod3.
\end{cases}
$$

Version V4 studies an independent probabilistic valuation model associated with the accelerated symbolic dynamics investigated in V3.

The probabilistic model is not identified with every deterministic integer trajectory.

## 3. IID Geometric Valuation Model

Let the valuation symbols be independent and identically distributed random variables satisfying

$$\Pr(a_i=j)=\frac{2}{3^j},\qquad j\geq1.$$

Define

$$\alpha=\log_3 4,$$

and

$$A_n=\sum_{i=1}^{n}a_i.$$

The strict persistence probability is

$$h_n=\Pr(A_t<\alpha t,\quad 1\leq t\leq n),$$

with

$$h_0=1.$$

Since the slope is irrational, the strict barrier is equivalent to the integer constraint

$$A_t\leq\lfloor\alpha t\rfloor.$$

## 4. Main Research Contributions

- Exact rational dynamic programming for strict persistence probabilities.
- Exact coefficient recurrence derived from the Spitzer–Sparre Andersen identity.
- Exponential tilting of the geometric valuation distribution.
- Phase-dependent lattice local limit asymptotics.
- Convolution transfer for discontinuous periodic coefficients.
- Explicit positive and nonconstant periodic phase function.
- Fourier characterization of the phase modulation.
- Exact phase-jump amplitudes.
- Distributional derivative and exact total variation.
- Limiting phase distribution and moment identities.
- Analytical lower and upper bounds for asymptotic oscillation.
- Finite-jump and endpoint-tail numerical certification.
- Independent directed-decimal implementation.
- Reproducible computational and analytical audits.

## 5. Exact Persistence Recurrence

Define the endpoint probability

$$b_n=\Pr(A_n<\alpha n).$$

The classical Spitzer–Sparre Andersen factorization gives

$$H(z)=\sum_{n\geq0}h_nz^n=\exp\left(\sum_{n\geq1}\frac{b_n}{n}z^n\right).$$

Consequently,

$$nh_n=\sum_{k=1}^{n}b_kh_{n-k}.$$

This recurrence provides an exact rational computational method without Monte Carlo simulation.

### Initial Exact Values

| n | Endpoint probability | Strict persistence probability |
|---:|---:|---:|
| 1 | 2/3 | 2/3 |
| 2 | 4/9 | 4/9 |
| 3 | 8/27 | 8/27 |
| 4 | 112/243 | 64/243 |
| 5 | 256/729 | 160/729 |
| 6 | 64/243 | 128/729 |

The distinction between endpoint probabilities and strict persistence probabilities is essential to the analysis.

## 6. Main Phase-Modulated Asymptotic Theorem

Define

$$q=\frac{3(\alpha-1)}{\alpha},$$

$$\rho=\frac{2q^{1-\alpha}}{3-q},$$

and

$$\sigma^2=\alpha(\alpha-1).$$

The manuscript establishes the phase-dependent asymptotic formula

$$\boxed{h_n=\rho^n n^{-3/2}\left(K(\{\alpha n\})+o(1)\right)}.$$

Here, the periodic phase coefficient is

$$K(\theta)=\sum_{k\geq0}u_kf(\{\theta-\alpha k\}),$$

where

$$u_k=\frac{h_k}{\rho^k},$$

and

$$f(\theta)=\frac{q^\theta}{(1-q)\sqrt{2\pi\sigma^2}},\qquad 0\leq\theta<1.$$

The function K is positive, bounded, periodic, and nonconstant.

Consequently, the normalized persistence sequence

$$R_n=\frac{n^{3/2}h_n}{\rho^n}$$

does not converge to a single constant.

## 7. Fundamental Numerical Constants

| Parameter | Approximate value |
|---|---:|
| Irrational slope α | 1.2618595071 |
| Tilting parameter q | 0.6225562489 |
| Exponential decay factor ρ | 0.9523926526 |
| Tilted variance σ² | 0.3304299086 |
| Fundamental jump constant C₀ | 0.6940174507 |

These constants characterize the exponential decay and phase modulation of the strict persistence probabilities.

## 8. Fourier Structure and Exact Phase Jumps

The Fourier representation of the periodic coefficient satisfies

$$\widehat K(j)=\widehat f(j)U(e^{-2\pi ij\alpha}),$$

where

$$U(z)=\exp\left(\sum_{n\geq1}c_nz^n\right),$$

and

$$c_n=\frac{b_n}{n\rho^n}.$$

The manuscript also establishes exact upward jumps at the irrational phases

$$\beta_k=\{\alpha k\}.$$

The jump amplitude at each phase is

$$\Delta K(\beta_k)=C_0u_k,$$

where

$$C_0=\frac{1}{\sqrt{2\pi\alpha(\alpha-1)}}.$$

These structural identities provide an analytical explanation for the nonconstant asymptotic phase coefficient.

## 9. Exact Total Variation

Let

```math
S=\sum_{n\geq1}c_n.
```

The distributional derivative of K on the unit circle is

```math
dK=(\log q)K(\theta)\,d\theta+C_0\sum_{k\geq0}u_k\delta_{\beta_k}.
```

The exact total variation is

```math
\boxed{\mathrm{Var}_{\mathbb T}(K)=2C_0e^S}.
```

This identity describes the combined continuous decrease and atomic upward jumps of the periodic phase function.

## 10. Limiting Phase Distribution

Using irrational equidistribution, the manuscript derives the limiting distribution of the normalized persistence probabilities.

For every bounded continuous function g,

$$\lim_{M\to\infty}\frac1M\sum_{n=1}^{M}g(R_n)=\int_0^1g(K(\theta))\,d\theta.$$

The limiting first moment has the explicit representation

$$\lim_{M\to\infty}\frac1M\sum_{n=1}^{M}R_n=\frac{C_0e^S}{-\log q}.$$

The limiting distribution is the pushforward of uniform phase measure under K, rather than a probability distribution for deterministic integer trajectories.

## 11. Certified Oscillation Bounds

Define the asymptotic oscillation width by

$$W=\limsup_{n\to\infty}R_n-\liminf_{n\to\infty}R_n.$$

The exact phase-jump analysis establishes the analytical lower bound

$$W\geq\frac{1}{\sqrt{2\pi\alpha(\alpha-1)}}.$$

The finite-jump and endpoint-tail computational certificate establishes the upper bound

$$W<2.572.$$

Combining the two results gives

$$\boxed{C_0\leq W<2.572},$$

where

$$C_0\approx0.6940174507.$$

The upper bound is obtained using directed-rounding numerical enclosures and is conditional on the correctness of the implementation and its underlying analytical inequalities.

It is not an estimate of the exact value of W and is not a machine-checked formal proof.

## 12. Computational Reproducibility

The manuscript documents several complementary verification methods:

- Exact rational arithmetic.
- Exact integer endpoint calculations.
- Dynamic programming.
- Coefficient recurrences.
- Fourier analysis.
- Finite-jump range calculations.
- Explicit analytical tail estimates.
- Directed-decimal interval arithmetic.
- Independent computational implementation.

The final standalone numerical certificate described in the manuscript uses Python's standard library and does not require third-party numerical packages.

The successful execution is reported to terminate with:

```text
PASS: full independent directed-decimal interval certificate W<2.572.
```

The supplementary materials described in the manuscript include the certificate source, captured output, and cryptographic hash manifest.

## 13. Relationship to Previous Research Versions

Version V4 is part of the broader ternary Collatz-type research program.

Related foundational and analytical manuscripts:

- [Zenodo — 10.5281/zenodo.22195652](https://doi.org/10.5281/zenodo.22195652)
- [Zenodo — 10.5281/zenodo.22685074](https://doi.org/10.5281/zenodo.22685074)
- [Zenodo — 10.5281/zenodo.22964212](https://doi.org/10.5281/zenodo.22964212)

Version V4 focuses specifically on probabilistic persistence, phase-modulated asymptotics, and quantitative oscillation bounds.

## 14. Scientific Scope and Limitations

The results of this manuscript concern the IID geometric valuation model.

They do not establish:

- Universal convergence of deterministic integer trajectories.
- Universal descent for every positive integer seed.
- Equivalence between independent random valuation symbols and all deterministic trajectories.
- A proof of the classical Collatz conjecture.
- A machine-checked formal verification of the numerical certificate.

The research uses established probabilistic methods, including the classical Spitzer–Sparre Andersen identity, exponential tilting, lattice local limit theory, and irrational equidistribution.

The model-specific phase asymptotics and quantitative oscillation analysis are the focus of the present manuscript.

Independent scholarly assessment of mathematical novelty and external verification remain appropriate.

## 15. Repository Materials

This directory is dedicated to the V4 research manuscript and its associated scientific materials.

The original PDF archived on Zenodo remains the authoritative reference.

LaTeX sources, supplementary archives, computational certificates, and verification materials support scientific preservation, accessibility, and reproducibility.

## 16. Publication and Citation

**Banazadeh, Farhad (2026).**

*Phase-Modulated Strict Barrier Asymptotics for the (4k ± 1)/3 Domain: An IID Geometric Valuation Model.*

Version V4. Zenodo.

https://doi.org/10.5281/zenodo.24079772

### BibTeX

```bibtex
@misc{banazadeh2026phasev4,
  author = {Banazadeh, Farhad},
  title = {Phase-Modulated Strict Barrier Asymptotics
           for the (4k ± 1)/3 Domain:
           An IID Geometric Valuation Model},
  year = {2026},
  publisher = {Zenodo},
  version = {V4},
  doi = {10.5281/zenodo.24079772},
  url = {https://doi.org/10.5281/zenodo.24079772}
}
```

## 17. Author and Research Profiles

**Farhad Banazadeh**  
Independent Mathematical Researcher

- [ORCID — 0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- [DataCite Commons](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- [OEIS Research Profile](https://oeis.org/wiki/User:Farhad_Banazadeh)
- [GitHub Research Profile](https://github.com/FarhadBanazadeh)
- [Main Collatz Research Repository](../)

## 18. Research Keywords

Collatz-Type Maps · Ternary Dynamics · Geometric Valuation Model · Strict Persistence · Probability Theory · Phase-Modulated Asymptotics · Irrational Equidistribution · Spitzer–Sparre Andersen Identity · Exponential Tilting · Fourier Analysis · Bounded Variation · Random Walks · Directed Rounding · Numerical Certification · Computational Number Theory · Reproducible Research

---

**Farhad Banazadeh | Independent Mathematical Research | V4 | November 2026**
