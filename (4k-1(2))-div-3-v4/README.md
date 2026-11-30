# Phase Structure and Limiting Laws for First-Descent Densities in the (4k − 1(2))/3 Ternary Collatz-Type Map — V4

![Research](https://img.shields.io/badge/Research-Number%20Theory-blue)
![Version](https://img.shields.io/badge/Version-V4-orange)
![Dynamics](https://img.shields.io/badge/Dynamics-First%20Descent-purple)
![Analysis](https://img.shields.io/badge/Analysis-Phase%20Asymptotics-blue)
![Spectrum](https://img.shields.io/badge/Spectrum-Nonvanishing-green)
![Cycles](https://img.shields.io/badge/Cycle%20Certificate-Period%207-green)
![Verification](https://img.shields.io/badge/Verification-GNU%20MPFR-green)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24158646.svg)](https://doi.org/10.5281/zenodo.24158646)

## 1. Research Overview

**Phase Structure and Limiting Laws for First-Descent Densities in the (4k − 1(2))/3 Ternary Collatz-Type Map**

*An arithmetic transfer of geometric-barrier asymptotics*

**Author:** Farhad Banazadeh  
**Affiliation:** Independent Mathematical Researcher  
**Version:** V4  
**Manuscript date:** November 11, 2026  
**Edition marking:** November 12, 2026  
**Manuscript length:** 16 pages  
**DOI:** [10.5281/zenodo.24158646](https://doi.org/10.5281/zenodo.24158646)

This manuscript develops an arithmetic and probabilistic framework for the asymptotic behavior of first-descent densities in the negative-offset ternary Collatz-type map.

Using the fixed-depth arithmetic density transfer established in V3, the strict Spitzer–Sparre Andersen factorization, exponential tilting, a lattice local limit theorem, and an independent convolution argument, the manuscript derives an explicit phase-modulated asymptotic law for first-descent densities.

The research further establishes the signed jump structure, exact total variation, nonvanishing Fourier spectrum, positivity properties, and non-atomic limiting distribution of the normalized densities.

Exact short-cycle exclusion, finite-cutoff arithmetic discrepancy estimates, and independently reproduced numerical interval certificates complement the analytical results.

## 2. Definition of the Accelerated Map

Let

$$S=\{n\in\mathbb Z_{\geq1}:3\nmid n\}.$$

Define the residue function by

$$r(n)=\begin{cases}1,&n\equiv1\pmod3,\\2,&n\equiv2\pmod3.\end{cases}$$

The mandatory-inclusive 3-adic valuation is

$$a(n)=v_3(4n-r(n)).$$

The accelerated map is

$$\boxed{T(n)=\frac{4n-r(n)}{3^{a(n)}}}.$$

Since the numerator is divisible by 3,

$$a(n)\geq1.$$

Consequently,

$$T:S\longrightarrow S.$$

The negative-offset rule distinguishes this map from the positive-offset ternary map and the separate ternary (4k ± 1)/3 domain.

## 3. Known Positive Cycles

### Fixed Point C₁

$$1\longrightarrow1.$$

### Fixed Point C₂

$$2\longrightarrow2.$$

### Four-Cycle C₄

$$22\longrightarrow29\longrightarrow38\longrightarrow50\longrightarrow22.$$

The manuscript establishes that these are the only positive cycles of primitive period at most seven.

The existence or absence of longer positive cycles remains an open question.

## 4. Principal Research Contributions

- Exact fixed-depth arithmetic transfer of first-descent densities.
- Explicit finite-seed cutoff for arithmetic and probabilistic equivalence.
- Exact negative-binomial endpoint probabilities.
- Strict Spitzer–Sparre Andersen generating-function factorization.
- Quantitative lattice local-limit estimates.
- Independent convolution proof of geometric-barrier phase asymptotics.
- Explicit phase-modulated first-descent asymptotics.
- Uniformly convergent phase-function representations.
- Exact signed jumps and distributional derivatives.
- Exact total variation and phase mean.
- Strict phase positivity away from phase zero.
- Nonvanishing Fourier coefficients at every integer frequency.
- Certified positive lower bound for phase variance.
- Non-atomic limiting distribution of normalized first-descent densities.
- Convergence of all positive integer empirical moments.
- Temporal phase-correlation identities.
- Exact exclusion of additional primitive cycles through period seven.
- Uniform phase-truncation certificates.
- Signed-tail and finite-jump sharpening of numerical bounds.
- Independent GNU MPFR directed-rounding verification.
- Exact finite-cutoff arithmetic discrepancy estimates.
- Order-sensitive and phase-preserving Fourier discrepancy bounds.
- Aligned ternary-block cancellation identities.

## 5. First-Descent Time and Natural Density

For an admissible starting integer n, define the first strict descent time by

```math
\tau(n)=\inf\{j\geq1:T^j(n)<n\}.
```

If no strict descent occurs, the descent time is infinite.

For a subset A of S, define its relative natural density, whenever the limit exists, by

```math
d_S(A)=\lim_{X\to\infty}\frac{\lvert A\cap[1,X]\rvert}{\lvert S\cap[1,X]\rvert}.
```

Here, the vertical bars denote the cardinality of a finite set.

The first-descent density at step m is

```math
D_m=d_S(\{n\in S:\tau(n)=m\}).
```

The foundational V3 study establishes the fixed-depth arithmetic density transfer used throughout this manuscript.

## 6. Geometric Valuation Model

Let the independent geometric increments satisfy

$$\Pr(a_i=k)=\frac{2}{3^k},\qquad k\geq1.$$

Define

$$A_n=\sum_{i=1}^{n}a_i,\qquad \alpha=\log_3 4.$$

The parameter alpha is irrational by unique prime factorization.

The strict-barrier survival probabilities are

$$h_0=1,$$

$$h_n=\Pr(A_j\lt\alpha j\text{ for all }1\leq j\leq n).$$

The endpoint probabilities are

$$b_n=\Pr(A_n\lt\alpha n).$$

For every fixed depth m, the arithmetic transfer gives

$$d_S(\{n:\tau(n)>m\})=h_m.$$

Therefore,

$$\boxed{D_m=h_{m-1}-h_m}.$$

This transfer takes the seed-size limit at fixed depth. It does not assume independence along every individual positive-integer orbit.

## 7. Explicit Finite-Seed Transfer Cutoff

For every positive integer j, define

$$k_j=\lfloor j\alpha\rfloor,\qquad k_0=0.$$

Put

$$C_j=2\sum_{i=1}^{j}4^{j-i}3^{k_{i-1}},$$

$$\Delta_j=4^j-3^{k_j}>0,$$

and

$$Q_m=\max_{1\leq j\leq m}\frac{C_j}{\Delta_j}.$$

For every admissible starting integer satisfying

$$n>Q_m,$$

the absence of strict descent through depth m is equivalent to the corresponding geometric-barrier inequalities through that depth.

All exceptional seeds are therefore contained in the finite set

$$S\cap[1,\lfloor Q_m\rfloor].$$

The accompanying integer-only audit reports

$$\lfloor Q_{300}\rfloor=6696.$$

The 4,464 admissible seeds at or below this threshold were checked through depth 300, with no discrepancy reported.

Larger seeds at these depths are covered by the analytical cutoff proposition.

## 8. Exact Endpoint Probabilities and Spitzer Factorization

The negative-binomial endpoint probability is

$$b_n=\sum_{s=n}^{\lfloor\alpha n\rfloor}\binom{s-1}{n-1}\frac{2^n}{3^s}.$$

Define the survival generating function by

$$H(z)=\sum_{n=0}^{\infty}h_nz^n.$$

The strict Spitzer–Sparre Andersen factorization gives

$$\boxed{H(z)=\exp\left(\sum_{n=1}^{\infty}\frac{b_n}{n}z^n\right)}.$$

Equivalently,

$$nh_n=\sum_{k=1}^{n}b_kh_{n-k}.$$

These identities permit exact rational computation of finite-depth survival and first-descent probabilities.

## 9. Fundamental Phase Constants

Define

$$q=\frac{3(\alpha-1)}{\alpha},$$

$$\rho=\frac{2q^{1-\alpha}}{3-q},$$

and

$$C_0=\frac{1}{\sqrt{2\pi\alpha(\alpha-1)}}.$$

The numerical values reported in the manuscript are:

| Constant | Approximate value |
|---|---:|
| Alpha | 1.261859507143 |
| q | 0.622556248918 |
| Rho | 0.952392652606 |
| C₀ | 0.694017450677 |

The fundamental periodic phase function is

$$f(\theta)=\frac{C_0q^{\{\theta\}}}{1-q}.$$

The fractional-part operation makes the phase function periodic and right-continuous.

## 10. Exponential Tilting and Local-Limit Analysis

Under the tilted probability law,

$$\mathbb Q(a=k)=(1-q/3)(q/3)^{k-1}.$$

Its mean and variance are

$$\mathbb E_{\mathbb Q}[a]=\alpha,$$

$$\sigma^2=\alpha(\alpha-1).$$

The lattice local limit theorem yields

$$\frac{b_n}{\rho^n}=n^{-1/2}\left(f(\{n\alpha\})+o(1)\right).$$

The manuscript also establishes an explicit quantitative error bound for this tilted endpoint probability.

Define

$$c_n=\frac{b_n}{n\rho^n}.$$

Then

$$c_n=n^{-3/2}\left(f(\{n\alpha\})+O(n^{-1/2})\right).$$

The quantitative estimate concerns the endpoint probability, not a uniform convergence rate for the entire barrier-survival asymptotic.

## 11. Independent Geometric-Barrier Phase Asymptotic

Define

$$U(z)=\exp\left(\sum_{n=1}^{\infty}c_nz^n\right)=\sum_{n=0}^{\infty}u_nz^n,$$

where

$$u_n=\frac{h_n}{\rho^n}.$$

The coefficients are summable, and the phase function

$$K(\theta)=\sum_{k=0}^{\infty}u_kf(\theta-k\alpha)$$

converges uniformly.

The principal barrier-survival asymptotic is

$$\boxed{h_n=\rho^nn^{-3/2}\left(K(\{n\alpha\})+o(1)\right)}.$$

The proof is developed independently through convolution estimates and the exponential generating-function identity.

The argument remains valid along the full sequence, including phases approaching discontinuities.

## 12. First-Descent Phase Asymptotic

Define

$$v_j=\rho^{-1}u_{j-1}-u_j,\qquad j\geq1.$$

The coefficients satisfy

$$v_j>0,\qquad \sum_{j=1}^{\infty}v_j\lt\infty.$$

The first-descent phase function is

$$L(\theta)=\rho^{-1}K(\theta-\alpha)-K(\theta).$$

Equivalently,

$$L(\theta)=-f(\theta)+\sum_{j=1}^{\infty}v_jf(\theta-j\alpha).$$

The central arithmetic asymptotic of V4 is

$$\boxed{D_n=\rho^nn^{-3/2}\left(L(\{n\alpha\})+o(1)\right)}.$$

The phase function is bounded, right-continuous, and nonnegative everywhere.

The asymptotic exhibits an exponential decay factor, a polynomial correction, and a nonconstant irrational-rotation phase modulation.

## 13. Signed Jump Geometry

Define the phase points

$$\beta_j=\{j\alpha\},\qquad j\geq0.$$

These points are pairwise distinct and dense on the circle.

The signed jumps of L are exactly

$$\Delta L(0)=-C_0,$$

and

$$\Delta L(\beta_j)=C_0v_j>0,\qquad j\geq1.$$

Thus the phase function has one negative jump at phase zero and a dense countable family of positive jumps.

Its distributional derivative is

$$dL=(\log q)L(\theta)d\theta-C_0\delta_0+C_0\sum_{j=1}^{\infty}v_j\delta_{\beta_j}.$$

This identity gives an exact decomposition of the continuous and atomic components of the phase variation.

## 14. Exact Total Variation and Mean

Write

$$U=\sum_{k=0}^{\infty}u_k,\qquad V=\sum_{j=1}^{\infty}v_j.$$

The coefficient sums satisfy

$$V=1+(\rho^{-1}-1)U.$$

The exact total variation on the circle is

$$\boxed{\mathrm{TV}(L)=2C_0V}.$$

Equivalently,

$$\mathrm{TV}(L)=2C_0[1+(\rho^{-1}-1)U].$$

The exact phase mean is

$$\boxed{\int_0^1L(\theta)d\theta=\frac{C_0(\rho^{-1}-1)U}{-\log q}}.$$

In particular, the phase mean is strictly positive.

## 15. Positivity and Oscillation

For every phase strictly between zero and one,

$$L(\theta)>0.$$

The manuscript establishes the representation

$$L(\theta)=q^\theta L(0)+C_0\sum_{0\lt\beta_j\leq\theta}v_jq^{\theta-\beta_j}.$$

For every fixed positive epsilon smaller than one, L has a strictly positive lower bound on the interval from epsilon to one.

Define the oscillation width by

$$W_L=\sup L-\inf L.$$

Then

$$\boxed{C_0\leq W_L\leq C_0V}.$$

A strictly positive uniform lower bound over the entire circle is not established.

The exact oscillation width is also left open.

## 16. Nonvanishing Fourier Spectrum

For a periodic function g, use the Fourier convention

$$\widehat g(j)=\int_0^1g(\theta)e^{-2\pi ij\theta}d\theta.$$

The Fourier coefficients of K are

$$\widehat K(j)=\frac{C_0}{-\log q+2\pi ij}\exp\left(\sum_{n=1}^{\infty}c_ne^{-2\pi ij\alpha n}\right).$$

The Fourier coefficients of L satisfy

$$\boxed{\widehat L(j)=(\rho^{-1}e^{-2\pi ij\alpha}-1)\widehat K(j)}.$$

Every integer-frequency Fourier coefficient of L is nonzero.

Furthermore,

$$|\widehat L(j)|^2=\left[(\rho^{-1}-1)^2+4\rho^{-1}\sin^2(\pi j\alpha)\right]|\widehat K(j)|^2.$$

This establishes a nonvanishing Fourier spectrum for the first-descent phase function.

## 17. Certified Positive Phase Variance

Let Theta be uniformly distributed on the unit interval.

By Parseval's identity,

$$\mathrm{Var}(L(\Theta))=2\sum_{j=1}^{\infty}|\widehat L(j)|^2.$$

Consequently,

$$\mathrm{Var}(L(\Theta))\geq2|\widehat L(1)|^2.$$

The manuscript derives an explicit analytical lower bound and reports the certified rational inequality

$$\boxed{\mathrm{Var}(L(\Theta))>\frac{1}{50000000}}.$$

The accompanying rational interval-arithmetic script verifies this numerical threshold using explicit Taylor-series remainder bounds.

This certificate establishes a strictly positive variance rather than an approximate evaluation of the exact variance.

## 18. Limiting Distribution of Normalized Densities

Define the normalized first-descent densities by

$$Z_n=n^{3/2}\rho^{-n}D_n.$$

The phase asymptotic gives

$$Z_n=L(\{n\alpha\})+o(1).$$

By irrational-rotation equidistribution, for every bounded continuous function phi,

$$\boxed{\lim_{M\to\infty}\frac1M\sum_{n=1}^{M}\phi(Z_n)=\int_0^1\phi(L(\theta))d\theta}.$$

Thus the empirical distribution of the normalized densities converges weakly to the distribution of

$$L(\Theta),\qquad \Theta\sim\mathrm{Uniform}[0,1).$$

All positive integer empirical moments converge to the corresponding moments of the limiting phase distribution.

The limiting law is non-atomic:

$$\boxed{\Pr(L(\Theta)=y)=0\qquad\text{for every }y\in\mathbb R}.$$

This result does not assert that the limiting distribution has a probability density.

## 19. Temporal Phase Correlations

Let

$$\mu_L=\int_0^1L(\theta)d\theta.$$

Define the phase autocovariance function by

$$\Gamma_L(t)=\int_0^1(L(\theta)-\mu_L)(L(\theta+t)-\mu_L)d\theta.$$

Its Fourier representation is

$$\Gamma_L(t)=\sum_{j\neq0}|\widehat L(j)|^2e^{2\pi ijt}.$$

The series converges absolutely.

The averaged temporal correlation satisfies

$$\lim_{M\to\infty}\frac1M\sum_{\ell=1}^{M}\Gamma_L(\ell\alpha)=0.$$

The manuscript also establishes

$$\mathrm{Cov}(K(\Theta),L(\Theta))=\rho^{-1}\Gamma_K(\alpha)-\mathrm{Var}(K(\Theta)).$$

The sign of this covariance is not claimed as a theorem.

## 20. Exact Short-Cycle Exclusion

For a positive periodic orbit of length ell, define the cumulative valuations by

$$A_i=\sum_{t=0}^{i-1}a_t,\qquad K=\sum_{i=0}^{\ell-1}a_i.$$

The exact cycle identity is

$$(4^\ell-3^K)x_0=\sum_{i=0}^{\ell-1}r_i4^{\ell-1-i}3^{A_i}.$$

Since the right-hand side is positive,

$$K\lt\alpha\ell.$$

For a nonconstant positive cycle, the excess valuation

$$E=K-\ell$$

must satisfy

$$1\leq E\lt(\alpha-1)\ell.$$

This excludes nonconstant cycles of primitive period two and three.

For periods four through seven, the valuation word must, after a cyclic shift, have the form

$$(2,1,\ldots,1).$$

The remaining residue words are checked by exact integer divisibility and independent orbit verification.

| Primitive length | Divisibility denominator | Valid residue words |
|---:|---:|---:|
| 4 | 13 | 1 |
| 5 | 295 | 0 |
| 6 | 1909 | 0 |
| 7 | 9823 | 0 |

The finite certificate examines

$$16+32+64+128=240$$

residue words.

The resulting complete classification through primitive period seven consists of the fixed points 1 and 2 and the four-cycle

$$50\longrightarrow22\longrightarrow29\longrightarrow38\longrightarrow50.$$

No exclusion of periods exceeding seven is claimed.

## 21. Analytical Coefficient-Tail Bounds

Put

$$r=q/3,$$

$$\kappa=\frac{1}{2\pi^2}\log\left(1+\frac{4r}{(1-r)^2}\right),$$

and

$$B=\frac{1}{2(1-q)\sqrt{\pi\kappa}}.$$

The analytical coefficient-tail estimate is

$$\boxed{0\leq\sum_{n=N+1}^{\infty}c_n\leq\frac{2B}{\sqrt N}}.$$

For

$$S_N=\sum_{n=1}^{N}c_n,$$

this implies

$$e^{S_N}\leq U\leq\exp\left(S_N+\frac{2B}{\sqrt N}\right).$$

These inequalities provide the analytical basis for rigorous phase-truncation estimates.

They are independent of ordinary floating-point evaluation.

## 22. Uniform Phase-Truncation Certificates

Define the finite phase approximations

$$K_N(\theta)=\sum_{k=0}^{N}u_kf(\theta-k\alpha),$$

$$L_N(\theta)=\rho^{-1}K_N(\theta-\alpha)-K_N(\theta).$$

For integers satisfying

$$1\leq N\leq M,$$

put

$$P_N=\sum_{k=0}^{N}u_k,$$

and

$$E_{N,M}=\exp\left(S_M+\frac{2B}{\sqrt M}\right)-P_N.$$

The uniform truncation estimates are

$$0\leq K(\theta)-K_N(\theta)\leq\frac{C_0}{1-q}E_{N,M},$$

and

$$|L(\theta)-L_N(\theta)|\leq(1+\rho^{-1})\frac{C_0}{1-q}E_{N,M}.$$

The manuscript develops sharper bounds using signed-tail decompositions and explicit evaluation at finite phase jumps.

## 23. Independent Numerical Certificates

The manuscript reports four phase-tail thresholds independently reproduced using GNU MPFR with outward-directed rounding.

| Quantity | Strict certified upper threshold | MPFR diagnostic upper endpoint |
|---|---:|---:|
| Uniform L-tail, signed-tail bound | 0.424255 | 0.424254869589091 |
| Uniform L-tail, phase-resolved bound | 0.395663 | 0.395661990225 |
| Uniform K-tail, finite-jump bound | 12.435312 | 12.435311349517 |
| Uniform K-tail, refined depth-600 bound | 7.789772 | 7.789771435527 |

The strongest reported thresholds are

$$\boxed{\|L-L_{100}\|_\infty\lt0.395663}$$

and

$$\boxed{\|K-K_{100}\|_\infty\lt7.789772}.$$

These are certified upper bounds on truncation errors, not measurements of their actual suprema.

The certificates depend on the analytical estimates and the correctness of the directed-rounding implementations.

They do not constitute formal machine-checked proofs of the underlying analytical theorems.

## 24. Exact Finite-Cutoff Arithmetic Transfer

For fixed depth m, let the arithmetic survival count be

```math
H_m(X)=\lvert\{n\in S\cap[1,X]:\tau(n)>m\}\rvert.
```

The vertical bars denote the number of elements in the specified finite set.

Let the barrier-survival count be denoted by B_m(X).

The corresponding periodic modulus is

$$P_m=3^{k_m+1},\qquad k_m=\lfloor m\alpha\rfloor.$$

The number of admissible starting integers is

$$N_S(X)=\lfloor X\rfloor-\lfloor\lfloor X\rfloor/3\rfloor.$$

Define the exact periodic discrepancy constant by

$$E_m=\max_{0\leq t\leq P_m-1}|B_m(t)-h_mN_S(t)|.$$

Let F_m count the admissible exceptional seeds at or below the explicit cutoff Q_m.

The finite-cutoff density estimate is

$$\boxed{\left|\frac{H_m(X)}{N_S(X)}-h_m\right|\leq\frac{E_m+F_m}{N_S(X)}}.$$

In particular, for every fixed depth m, the arithmetic density error is

$$O_m(X^{-1}).$$

This estimate is not uniform in depth.

## 25. Depth-Explicit Discrepancy Bounds

Let W_m be the set of positive valuation words satisfying all strict-barrier inequalities through depth m.

Define

$$R_m=2^m|W_m|.$$

The manuscript establishes the discrepancy envelopes

$$E_m\leq2R_m+\frac23h_m,$$

$$E_m\leq2\cdot3^{k_m}h_m+\frac23h_m,$$

and

$$E_m\leq2\cdot3^{k_m}h_m(1-h_m).$$

Using the bounded-phase survival asymptotic,

$$\boxed{E_m=O\left(\frac{(4\rho)^m}{m^{3/2}}\right)}.$$

The implied constant is not made explicit in the manuscript.

These estimates control finite-cutoff discrepancies without establishing a uniform joint limit in depth and seed size.

## 26. Order-Sensitive Fourier Discrepancy

The manuscript introduces periodic centered arithmetic weights and their prefix sums.

For the period P, define the discrete Fourier coefficients by

$$\widehat w(k)=\sum_{r=1}^{P}w(r)e^{-2\pi ikr/P}.$$

The exact Fourier representation of the prefix sum is

$$G(t)=\overline G+\frac1P\sum_{k=1}^{P-1}\frac{\widehat w(k)}{1-e^{-2\pi ik/P}}e^{2\pi ikt/P}.$$

The resulting order-sensitive bound is

$$E_m\leq|\overline G|+\frac1P\sum_{k=1}^{P-1}\frac{|\widehat w(k)|}{2|\sin(\pi k/P)|}.$$

A Parseval-based estimate is

$$E_m\leq|\overline G|+\sqrt{\frac{(P^2-1)h(1-h)}{18}}.$$

The manuscript also develops a hybrid Fourier bound retaining selected conjugate frequency pairs with their phases intact.

Reported interval-arithmetic checks certify an improvement over the cardinality envelope at depths one, two, and three.

No improved asymptotic growth rate for the discrepancy is claimed.

## 27. Aligned Ternary-Block Cancellation

For aligned ternary blocks

$$I_{b,j}=(b3^j,(b+1)3^j],$$

define their arithmetic discrepancy by

$$\Delta_{b,j}=B_m(I_{b,j})-h_mN_S(I_{b,j}).$$

The exact block-additivity identity is

$$\boxed{\Delta_{b,j+1}=\Delta_{3b,j}+\Delta_{3b+1,j}+\Delta_{3b+2,j}}.$$

A cylinder whose modulus does not exceed the block length contributes zero discrepancy on the corresponding aligned block.

Combining three sibling blocks produces additional exact cancellation.

These identities do not by themselves establish an improved asymptotic discrepancy bound.

## 28. Exact Rational Discrepancy Values

The manuscript reports the following exact finite-period computations:

| Depth m | Exact discrepancy E_m |
|---:|---:|
| 1 | 1 |
| 2 | 4/3 |
| 3 | 23/9 |
| 4 | 119/27 |
| 5 | 3277/729 |
| 6 | 5438/729 |
| 7 | 80084/6561 |

These are exact finite rational results.

They are not presented as evidence of an established polynomial growth theorem.

## 29. Exact Rational Probability Examples

The accompanying computational pack reports the following exact probabilities:

| Depth n | Endpoint probability b_n | Barrier-survival probability h_n |
|---:|---:|---:|
| 4 | 112/243 | 64/243 |
| 8 | 5888/19683 | 7424/59049 |
| 12 | 3002368/14348907 | 1015808/14348907 |

The integer threshold

$$\lfloor n\log_3 4\rfloor$$

is computed using exact comparisons between powers of three and powers of four.

This avoids floating-point ambiguity at the irrational barrier.

The strict-barrier dynamic programming and Spitzer recurrence are checked using exact rational arithmetic.

## 30. Computational Reproducibility

The accompanying computational archive documents exact arithmetic tests, rational certificates, interval computations, and independent numerical audits.

Scripts identified in the manuscript include:

| Script | Purpose |
|---|---|
| `verify.py` | Exact short-cycle enumeration and verification |
| `stage07_rational_certificate.py` | Certified positive phase-variance bound |
| `stage07_sharpened_interval.py` | Signed-tail interval certificate |
| `stage06_exact_phase_floor.py` | Phase-resolved truncation certificate |
| `stage08_full_bound_certificate.py` | Finite-jump sharpening |
| `stage08_certify_H600.py` | Refined depth-600 phase-tail certificate |

The manuscript additionally reports independent GNU MPFR implementations and their execution logs.

### Reported Verification Scope

| Verification component | Reported scope |
|---|---|
| Exact arithmetic transfer audit | Depth 300 |
| Admissible exceptional seeds checked | 4,464 |
| Exact rational probability tests | Depth 12 |
| Short-cycle classification | Primitive period at most 7 |
| Exact residue-word enumeration | 240 cases |
| Independent MPFR phase-tail certificates | 4 |
| Refined phase-tail coefficient cutoff | 600 |

Ordinary floating-point diagnostics are explicitly distinguished from directed-rounding numerical certificates.

## 31. Research Development: V1–V4

This manuscript belongs to the continuing research program on the negative-offset ternary Collatz-type map.

### Earlier Foundational Records

- [Zenodo record — 10.5281/zenodo.22662980](https://doi.org/10.5281/zenodo.22662980)
- [Zenodo record — 10.5281/zenodo.22834517](https://doi.org/10.5281/zenodo.22834517)

### V3 — Foundational Arithmetic and Symbolic Dynamics

*A Ternary (4k − 1(2))/3 Collatz-Type Map: Exact 3-Adic Symbolic Dynamics, a Density-One First-Descent Theorem, Algebraic Cycle Analysis, and Exhaustive Computational Verification up to 10¹¹.*

September 23, 2026.

[DOI: 10.5281/zenodo.22922802](https://doi.org/10.5281/zenodo.22922802)

V3 establishes the foundational arithmetic transfer and algebraic cycle identity used in V4.

### V4 — Phase Structure and Limiting Laws

*Phase Structure and Limiting Laws for First-Descent Densities in the (4k − 1(2))/3 Ternary Collatz-Type Map.*

November 2026.

[DOI: 10.5281/zenodo.24158646](https://doi.org/10.5281/zenodo.24158646)

V4 develops the independent geometric-barrier asymptotic, first-descent phase law, jump geometry, Fourier analysis, limiting distributions, short-cycle certificate, and quantitative arithmetic discrepancy estimates.

The manuscript's internal source declaration also identifies the work as a separate V11 synthesis. The V4 designation is retained here in accordance with its public edition marking and repository organization.

## 32. Related Probabilistic Research

A separate related manuscript by the author is:

*Phase-Modulated Strict Barrier Asymptotics for the (4k ± 1)/3 Domain: An IID Geometric Valuation Model.*

[DOI: 10.5281/zenodo.24079772](https://doi.org/10.5281/zenodo.24079772)

That manuscript concerns a different integer-map domain.

The present V4 manuscript does not assume that the two integer maps have identical dynamics.

Its required geometric-barrier phase asymptotic is derived independently using classical fluctuation identities, the lattice local limit theorem, and convolution estimates.

## 33. Scientific Scope and Limitations

The manuscript distinguishes the following mathematical and computational frameworks:

| Framework | Scope |
|---|---|
| Fixed-depth density transfer | Relative natural density on admissible integers |
| Geometric valuation model | Independent probabilistic increments |
| Phase asymptotics | Large-depth behavior of first-descent densities |
| Jump geometry | Periodic functions of bounded variation |
| Fourier spectrum | Exact analytical identities |
| Limiting distribution | Empirical normalized density sequence |
| Short-cycle classification | Primitive period at most seven |
| Numerical certificates | Conditional rigorous interval bounds |
| Finite-cutoff discrepancy | Fixed-depth arithmetic counting |
| Universal convergence | Open problem |

The manuscript does not establish:

- Universal convergence of positive-integer trajectories.
- Eventual strict descent for every admissible starting integer.
- Absence of positive cycles with primitive period exceeding seven.
- A strictly positive uniform lower bound for L over the entire circle.
- The exact oscillation width of the phase function.
- The sign of the covariance between K and L.
- A uniform joint limit in depth and seed cutoff.
- A quantitative convergence rate for the full exponential convolution asymptotic.
- Global research priority across all existing mathematical literature.

The computational certificates are distinguished from analytical proofs and ordinary numerical diagnostics.

## 34. Repository Materials

This directory is dedicated to V4 of the negative-offset ternary Collatz-type research program.

The intended archival materials are:

- Original research manuscript in PDF format.
- Original Zenodo source and computational archive.
- Revised LaTeX source.
- Research documentation.
- Exact integer and rational verification scripts included in the original archive.
- Interval-arithmetic certificates and independent GNU MPFR verification materials included in the original archive.

According to the manuscript's source declaration, the original accompanying ZIP contains the LaTeX source, computational tests, interval scripts, four independent GNU MPFR certificates, execution logs, and documentation.

The original ZIP intentionally excludes the PDF, which is archived separately.

The Zenodo publication remains the authoritative archival reference for this edition.

## 35. Publication and Citation

**Banazadeh, Farhad (2026).**

*Phase Structure and Limiting Laws for First-Descent Densities in the (4k − 1(2))/3 Ternary Collatz-Type Map.*

*An arithmetic transfer of geometric-barrier asymptotics.*

Version V4. Zenodo. November 2026.

https://doi.org/10.5281/zenodo.24158646

### BibTeX

```bibtex
@misc{banazadeh2026ternarynegativev4,
  author = {Banazadeh, Farhad},
  title = {Phase Structure and Limiting Laws for
           First-Descent Densities in the
           (4k - 1(2))/3 Ternary Collatz-Type Map},
  year = {2026},
  month = {nov},
  publisher = {Zenodo},
  version = {V4},
  doi = {10.5281/zenodo.24158646},
  url = {https://doi.org/10.5281/zenodo.24158646}
}
```

## 36. Foundational References

1. Banazadeh, F. (2026). *A Ternary (4k − 1(2))/3 Collatz-Type Map: Exact 3-Adic Symbolic Dynamics, a Density-One First-Descent Theorem, Algebraic Cycle Analysis, and Exhaustive Computational Verification up to 10¹¹.* [Zenodo](https://doi.org/10.5281/zenodo.22922802).

2. Sparre Andersen, E. (1953). On the fluctuations of sums of random variables. *Mathematica Scandinavica*, 1, 263–285. [DOI](https://doi.org/10.7146/math.scand.a-10385).

3. Spitzer, F. (1956). A combinatorial lemma and its application to probability theory. *Transactions of the American Mathematical Society*, 82, 323–339.

## 37. Author and Research Profiles

**Farhad Banazadeh**  
Independent Mathematical Researcher

- [ORCID — 0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- [DataCite Commons](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- [OEIS Research Profile](https://oeis.org/wiki/User:Farhad_Banazadeh)
- [GitHub Research Profile](https://github.com/FarhadBanazadeh)
- [Main Collatz Research Repository](../)

## 38. Research Keywords

Collatz-Type Maps · Ternary Dynamics · Negative-Offset Maps · First-Descent Densities · Natural Density · Phase Asymptotics · Irrational Rotations · Geometric Valuations · Strict Barriers · Spitzer Factorization · Sparre Andersen Theory · Lattice Local Limit Theorem · Exponential Tilting · Convolution Asymptotics · Bounded Variation · Distributional Derivatives · Fourier Analysis · Nonvanishing Spectrum · Limiting Distributions · Non-Atomic Measures · Equidistribution · Cycle Exclusion · Arithmetic Discrepancy · Exact Rational Arithmetic · Interval Arithmetic · GNU MPFR · Computational Number Theory · Reproducible Research

---

**Farhad Banazadeh | Independent Mathematical Research | V4 | November 2026**
