# A Ternary (4k + 1(2))/3 Collatz-Type Map with Two Attracting Cycles

## Theoretical Analysis and Exhaustive Computational Verification up to 10¹¹

**Version 2 — V2**

**Farhad Banazadeh — Independent Mathematical Researcher**

---

## 1. Publication Information

| Publication information | Details |
|---|---|
| Author | Farhad Banazadeh |
| Version | V2 |
| Publication date | September 18, 2026 |
| Publication platform | Zenodo |
| DOI | 10.5281/zenodo.22823314 |
| ORCID | 0009-0004-7023-0298 |
| Research domain | Ternary Collatz-Type Dynamical Systems |
| Mathematical framework | Complete 3-adic compression |
| Previous verification limit | 10⁹ |
| Extended verification limit | 10¹¹ |
| Total admissible starting values | 66,666,666,667 |
| Newly verified admissible starts | 66,000,000,000 |
| Observed terminal cycles | 2 |
| Computational arithmetic | Adaptive unsigned 64-bit and 128-bit arithmetic |
| Unknown cases | 0 |

**Original archival publication:**

https://doi.org/10.5281/zenodo.22823314

### Associated OEIS Sequence

The positive-offset ternary (4k + 1(2))/3 Collatz-type map studied in this research is associated with the following registered sequence in The On-Line Encyclopedia of Integer Sequences (OEIS):

- **OEIS identifier:** A399761
- **Contributor:** Farhad Banazadeh
- **Sequence record:** https://oeis.org/A399761

The OEIS entry provides a complementary reference for the arithmetic dynamical system investigated in this publication.

---

## 2. Research Overview

Version 2 extends the theoretical and computational investigation of the positive-offset ternary (4k + 1(2))/3 Collatz-type map.

The mathematical transformation remains unchanged from Version 1.

The principal development is the extension of exhaustive computational verification from one billion to one hundred billion.

The research investigates:

- Residue-dependent affine transformations.
- Complete 3-adic compression.
- Two explicitly identified periodic cycles.
- Geometric valuation distributions.
- Average logarithmic contraction.
- First-descent statistics.
- Exhaustive basin classification.
- Large trajectory excursions.
- Adaptive 64-bit and 128-bit integer arithmetic.
- Multithreaded computational verification.
- Chunk-based computational checkpoints.
- Arithmetic combination of consecutive verification ranges.
- Computational reproducibility.

Every admissible starting value in the combined verified domain was classified into one of the two known cycles.

No unknown cases, arithmetic overflows, or step-limit cases were reported in the extension computation.

The unrestricted Two-Cycle Convergence Conjecture remains open.

---

## 3. Development from Version 1

Version 1 established exhaustive computational classification of every admissible starting integer through 10⁹.

Version 2 preserves the original completed computation and extends the verified domain through 10¹¹.

| Research property | V1 | V2 |
|---|---:|---:|
| Verification limit | 10⁹ | 10¹¹ |
| Admissible starting values | 666,666,667 | 66,666,666,667 |
| Observed cycles | 2 | 2 |
| Unknown cases | 0 | 0 |
| Maximum reported trajectory length | 385 | 487 |
| Maximum additional valuation | 19 | 23 |
| Arithmetic framework | 64-bit | Adaptive 64-bit and 128-bit |

The upper verification limit is increased by a factor of 100.

The extension does not unnecessarily repeat the original billion-scale audit.

Instead, the previously completed results are combined with a new exhaustive computation covering the remaining interval.

**Version 1 archival publication:**

https://doi.org/10.5281/zenodo.22279137

---

## 4. Admissible State Space

The compressed state space consists of all positive integers not divisible by 3.

```math
D=\lbrace n\in\mathbb{N}:3\nmid n\rbrace
```

Every admissible integer belongs to one of the residue classes

```math
n=3p+1
```

or

```math
n=3p+2
```

where p is a nonnegative integer.

The natural density of the admissible state space among the positive integers is

```math
d(D)=\frac{2}{3}
```

The exhaustive computational results refer specifically to this admissible state space.

---

## 5. Pre-Reduction Transformation

Define the pre-reduction map by

```math
G(n)=\left\lfloor\frac{4n+2}{3}\right\rfloor
```

The equivalent residue-dependent formulas are

```math
G(3p+1)=4p+2
```

and

```math
G(3p+2)=4p+3
```

These formulas ensure that the pre-reduced value is always a positive integer.

The floor notation combines the two residue-dependent branches into a single expression.

---

## 6. Complete 3-Adic Compression

For a positive integer m, define its 3-adic valuation by

```math
v_3(m)=\max\lbrace r\geq0:3^r\mid m\rbrace
```

The compressed map is

```math
T(n)=\frac{G(n)}{3^{v_3(G(n))}}
```

All additional factors of 3 are removed after the pre-reduction step.

Consequently,

```math
3\nmid T(n)
```

and

```math
T:D\longrightarrow D
```

The compressed transformation preserves the admissible state space.

---

## 7. Equivalent Affine Representation

For integers congruent to 1 modulo 3,

```math
G(n)=\frac{4n+2}{3}
```

For integers congruent to 2 modulo 3,

```math
G(n)=\frac{4n+1}{3}
```

Define the residue-dependent offset c(n) as follows:

| Residue class | Offset c(n) |
|---|---:|
| n ≡ 1 mod 3 | 2 |
| n ≡ 2 mod 3 | 1 |

Then

```math
G(n)=\frac{4n+c(n)}{3}
```

Let

```math
a(n)=v_3(G(n))
```

and

```math
b(n)=1+a(n)
```

The equivalent affine representation is

```math
T(n)=\frac{4n+c(n)}{3^{b(n)}}
```

The exponent a counts the additional factors removed after the compulsory division by 3.

The exponent b counts the complete power of 3 removed from the affine numerator.

These two valuation conventions must be distinguished when interpreting computational statistics.

---

## 8. Orbit Notation and Initial Normalization

For an admissible starting integer n, define

```math
x_0=n
```

and

```math
x_{j+1}=T(x_j)
```

Equivalently,

```math
x_j=T^j(n)
```

For a positive integer outside the admissible state space, an initial normalization may be introduced by

```math
Q(n)=\frac{n}{3^{v_3(n)}}
```

The normalized value belongs to D.

In particular, the intermediate state 3 is represented by 1 after complete compression.

The computational audit directly enumerates admissible starting values and does not count multiples of 3 as independent starting values.

---

## 9. Elementary Numerical Examples

| Starting value n | Pre-reduced value G(n) | Additional valuation | Compressed value T(n) |
|---:|---:|---:|---:|
| 1 | 2 | 0 | 2 |
| 2 | 3 | 1 | 1 |
| 4 | 6 | 1 | 2 |
| 5 | 7 | 0 | 7 |
| 7 | 10 | 0 | 10 |
| 10 | 14 | 0 | 14 |
| 14 | 19 | 0 | 19 |
| 47 | 63 | 2 | 7 |

For example,

```math
4\to2\to1\to2\to1
```

and

```math
5\to7\to10\to14\to19\to26\to35\to47\to7
```

The examples illustrate how the residue-dependent expanding transformations interact with complete 3-adic compression.

---

## 10. The First Observed Cycle

The first observed periodic cycle is

```math
C_1=(1,2)
```

Its exact compressed transitions are

```math
1\to2\to1
```

The primitive period is 2.

The additional valuation pattern is

```math
(a_0,a_1)=(0,1)
```

The total affine-denominator exponent pattern is

```math
(b_0,b_1)=(1,2)
```

The intermediate uncompressed transition from 2 produces 3, which is immediately normalized to 1.

The existence of this cycle follows directly from the defining arithmetic rule.

---

## 11. The Second Observed Cycle

The second observed periodic cycle is

```math
C_7=(7,10,14,19,26,35,47)
```

Its exact compressed transitions are

```math
7\to10\to14\to19\to26\to35\to47\to7
```

The primitive period is 7.

The first six transitions remove no additional factors of 3.

The final pre-reduced value is

```math
G(47)=63=3^2\cdot7
```

Consequently,

```math
T(47)=\frac{63}{9}=7
```

The additional valuation pattern is

```math
(0,0,0,0,0,0,2)
```

The corresponding total affine-denominator exponent pattern is

```math
(1,1,1,1,1,1,3)
```

The seven-cycle illustrates six consecutive expanding transitions followed by a strong compression.

---

## 12. Exact Cycle Arithmetic

| Cycle | State | Pre-reduced value | Additional valuation | Next compressed state |
|---|---:|---:|---:|---:|
| C₁ | 1 | 2 | 0 | 2 |
| C₁ | 2 | 3 | 1 | 1 |
| C₇ | 7 | 10 | 0 | 10 |
| C₇ | 10 | 14 | 0 | 14 |
| C₇ | 14 | 19 | 0 | 19 |
| C₇ | 19 | 26 | 0 | 26 |
| C₇ | 26 | 35 | 0 | 35 |
| C₇ | 35 | 47 | 0 | 47 |
| C₇ | 47 | 63 | 2 | 7 |

Both cycles are established by exact finite arithmetic independently of the large-scale computational verification.

The exhaustive computation investigates their basins of attraction rather than merely verifying their existence.

---

## 13. Multiplicative Cycle-Scale Estimates

The theoretical analysis associates multiplicative scale estimates with the two observed cycles.

For the first cycle,

```math
\lambda_1=\frac{(4/3)^2}{3}=\frac{16}{27}
```

For the seven-cycle,

```math
\lambda_7=\frac{(4/3)^7}{3^2}=\frac{16384}{19683}
```

Numerically,

```math
\lambda_1\approx0.5926
```

and

```math
\lambda_7\approx0.8324
```

Both estimates are strictly below 1.

These quantities describe the multiplicative components of the corresponding affine compositions.

They are not ordinary derivatives of the discrete integer map.

For any closed positive cycle, the exact product of consecutive state ratios is 1.

In particular, the exact compressed ratio product around the first cycle is

```math
\frac21\cdot\frac12=1
```

The same telescoping identity applies to the seven-cycle.

This distinction separates the multiplicative scale model from exact periodic-orbit arithmetic.

---

## 14. First-Descent Time

For an admissible starting integer n, the first-descent time is the smallest positive iteration index at which the orbit becomes strictly smaller than its initial value.

```math
\sigma(n)=\min\lbrace j\geq1:T^j(n)\lt n\rbrace
```

This definition applies whenever such an index exists.

The first-descent time measures the duration of the initial orbit segment before a strict decrease below the starting value.

It is not the same as the number of steps required to enter a known terminal cycle.

For example, the minimum element of a positive periodic cycle has no finite first-descent time.

---

## 15. First-Descent Peak

For a starting integer with finite first-descent time, define

```math
P_{\sigma}(n)=\max_{0\leq j\leq\sigma(n)}T^j(n)
```

This quantity measures the largest compressed state encountered during the first-descent segment.

First-descent length and first-descent peak describe different aspects of the trajectory.

A trajectory with a relatively short first-descent time may nevertheless reach an exceptionally large intermediate value.

---

## 16. Steps to a Known Attractor

Let the set of known terminal states be

```math
\mathcal{C}=C_1\cup C_7
```

The natural first-entry time into this set is

```math
\tau(n)=\min\lbrace j\geq0:T^j(n)\in\mathcal{C}\rbrace
```

The corresponding trajectory peak is

```math
P_{\tau}(n)=\max_{0\leq j\leq\tau(n)}T^j(n)
```

The extended computational audit reports steps to a known attractor and the largest values encountered during classification.

These statistics must be distinguished from the first-descent quantities of the theoretical stopping-time study.

The exact implementation-specific counting convention is determined by the original computational source.

---

## 17. The 3-Adic Valuation Model

The theoretical framework uses normalized Haar measure on the 3-adic integers as a reference model for residue distributions.

For the additional valuation

```math
a=v_3(G(n))
```

the model assigns the tail probabilities

```math
\Pr(a\geq k)=3^{-k}
```

for nonnegative integers k.

Taking differences gives

```math
\Pr(a=k)=3^{-k}-3^{-(k+1)}
```

Therefore,

```math
\Pr(a=k)=\frac{2}{3^{k+1}}
```

The first probabilities are:

| Additional valuation k | Model probability |
|---:|---:|
| 0 | 2/3 |
| 1 | 2/9 |
| 2 | 2/27 |
| 3 | 2/81 |
| 4 | 2/243 |
| 5 | 2/729 |

The application of this geometric valuation model to long deterministic integer trajectories remains heuristic in the present version.

---

## 18. Expected Valuation Exponents

Under the geometric valuation model,

```math
\mathbb{E}[a]=\sum_{k=0}^{\infty}\frac{2k}{3^{k+1}}
```

Using the geometric-series identity,

```math
\mathbb{E}[a]=\frac{2}{9(1-1/3)^2}
```

Hence,

```math
\mathbb{E}[a]=\frac12
```

Since

```math
b=1+a
```

the expected total affine-denominator exponent is

```math
\mathbb{E}[b]=\frac32
```

The model predicts an average of one half of an additional factor-of-3 exponent per compressed step.

---

## 19. Average Logarithmic Contraction

For large positive states,

```math
G(n)\approx\frac43n
```

After complete compression,

```math
T(n)\approx\frac{4n}{3^{a+1}}
```

The approximate logarithmic increment is

```math
\log\frac{T(n)}{n}\approx\log\frac43-a\log3
```

Taking expectations gives

```math
\delta=\log\frac43-\frac12\log3
```

Equivalently,

```math
\delta=\log\frac{4}{3\sqrt3}
```

Numerically,

```math
\delta\approx-0.2616240719
```

The negative logarithmic drift provides a heuristic explanation for average contraction.

It does not establish convergence for every deterministic positive integer trajectory.

---

## 20. Geometric Mean Contraction Factor

The geometric mean factor associated with the logarithmic model is

```math
\rho=\exp(\delta)=\frac{4}{3\sqrt3}
```

Numerically,

```math
\rho\approx0.7698003589
```

The corresponding percentage decrease on the geometric mean scale is approximately

```math
100(1-\rho)\approx23.02
```

Thus the model predicts approximately 23.02% geometric contraction per compressed step.

This is not a universal stepwise decrease.

It is also distinct from the arithmetic mean of the approximate multiplicative factor.

---

## 21. Supplementary Multiplicative Statistics

Define the approximate multiplicative factor by

```math
M=\frac{4}{3^{a+1}}
```

The geometric valuation distribution gives

```math
\mathbb{E}[M]=\sum_{k=0}^{\infty}\frac{8}{3^{2k+2}}
```

Consequently,

```math
\mathbb{E}[M]=1
```

The arithmetic mean is exactly 1, while the geometric mean is strictly below 1.

The valuation variance is

```math
\mathrm{Var}(a)=\frac34
```

The corresponding logarithmic-factor variance is

```math
\mathrm{Var}(\log M)=\frac34(\log3)^2
```

These are supplementary mathematical consequences of the geometric valuation model.

They are not independently measured statistics from the exhaustive computation.

---

## 22. Exact Logarithmic Orbit Identity

The affine representation gives

```math
T(n)=\frac{4n+c(n)}{3^{b(n)}}
```

Therefore,

```math
\log\frac{T(n)}{n}=\log4-b(n)\log3+\log\left(1+\frac{c(n)}{4n}\right)
```

For an orbit segment of length m, define

```math
B_m=\sum_{j=0}^{m-1}b(x_j)
```

and

```math
R_m=\sum_{j=0}^{m-1}\log\left(1+\frac{c(x_j)}{4x_j}\right)
```

Summing the logarithmic increments gives the exact identity

```math
\log\frac{x_m}{x_0}=m\log4-B_m\log3+R_m
```

The correction term is strictly positive for every nonempty positive orbit segment.

This supplementary identity explicitly distinguishes the exact affine dynamics from the approximate multiplicative model.

---

## 23. Necessary Arithmetic Constraint on Positive Cycles

Suppose a positive orbit forms a cycle of length m.

Then

```math
x_m=x_0
```

The exact logarithmic identity implies

```math
B_m\log3=m\log4+R_m
```

Since the correction term is strictly positive,

```math
\frac{B_m}{m}\gt\frac{\log4}{\log3}
```

For the two observed cycles:

| Cycle | Period | Total exponent | Mean total exponent |
|---|---:|---:|---:|
| C₁ | 2 | 3 | 3/2 |
| C₇ | 7 | 9 | 9/7 |

Both cycles satisfy the necessary arithmetic constraint.

This is a supplementary consequence of the defining transformation rather than a complete classification of positive periodic cycles.

---

## 24. Original Verified Domain

Version 1 covers every admissible positive integer satisfying

```math
1\leq n\leq10^9
```

with

```math
3\nmid n
```

The number of admissible starting values is

```math
10^9-\left\lfloor\frac{10^9}{3}\right\rfloor=666666667
```

The original completed audit is preserved as the historical computational foundation of Version 2.

The new computation extends the range without repeating the entire original audit.

---

## 25. Newly Verified Extension Interval

The Version 2 extension examines every admissible positive integer satisfying

```math
10^9\lt n\leq10^{11}
```

with

```math
3\nmid n
```

The extension begins at the raw integer 1,000,000,001 and ends at 100,000,000,000.

The number of raw integers in this interval is

```math
10^{11}-10^9=99000000000
```

The exact number of newly verified admissible starting values is

```math
N_{\mathrm{ext}}=66000000000
```

Thus the new computation classifies 66 billion additional admissible starting integers.

---

## 26. Combined Exhaustive Verification Domain

The original and extension intervals are disjoint.

The original interval is

```math
[1,10^9]
```

The extension interval is

```math
(10^9,10^{11}]
```

Their union is

```math
[1,10^9]\cup(10^9,10^{11}]=[1,10^{11}]
```

The combined number of admissible starting values is

```math
666666667+66000000000=66666666667
```

Equivalently,

```math
10^{11}-\left\lfloor\frac{10^{11}}{3}\right\rfloor=66666666667
```

The combined verified domain therefore contains exactly 66,666,666,667 admissible positive starting integers.

The combined result depends on the validity of both the original audit and the extension computation.

---

## 27. Adaptive 64-Bit and 128-Bit Arithmetic

The extension implementation uses a fast unsigned 64-bit arithmetic path.

When the next arithmetic operation cannot safely be represented using unsigned 64-bit arithmetic, the trajectory is automatically promoted to unsigned 128-bit arithmetic.

The largest unsigned 64-bit integer is

```math
2^{64}-1=18446744073709551615
```

The largest unsigned 128-bit integer is

```math
2^{128}-1
```

Its exact decimal representation is

340,282,366,920,938,463,463,374,607,431,768,211,455.

The adaptive arithmetic strategy combines the efficiency of ordinary machine-word operations with the substantially larger representable range of 128-bit arithmetic.

The reported extension completed with zero arithmetic overflow cases.

---

## 28. Necessity of Wider Arithmetic

The largest trajectory peak observed in the combined audit is

```math
P_{\max}=1261811304250099959379
```

This value exceeds the unsigned 64-bit limit.

More precisely,

```math
2^{70}\lt P_{\max}\lt2^{71}
```

The observed peak therefore requires 71 binary digits for its unsigned representation.

The need for wider arithmetic is demonstrated directly by the observed trajectory values.

A computation restricted to unsigned 64-bit state storage cannot represent this record exactly.

Intermediate arithmetic operations must also be protected against overflow before compression is applied.

---

## 29. Parallel Computational Architecture

The extension program uses four POSIX threads.

The raw integer interval is partitioned into computational chunks containing 30,000,000 integers.

Each chunk covers a contiguous portion of the raw starting interval.

The admissibility condition excludes multiples of 3 from trajectory classification.

The main computational architecture includes:

- A fast unsigned 64-bit arithmetic path.
- Automatic promotion to unsigned 128-bit arithmetic.
- Four parallel POSIX worker threads.
- Dynamic computational chunk processing.
- Explicit cycle classification.
- Arithmetic overflow detection.
- Unknown-case accounting.
- Step-limit accounting.
- Chunk-based checkpoint records.
- Aggregate computational summaries.

The implementation is designed to support a large exhaustive computation while retaining detailed verification statistics.

---

## 30. Chunk-Based Verification and Checkpoints

The extension interval contains 99 billion raw integers.

With a raw chunk width of 30 million integers, the number of chunks is

```math
\frac{99000000000}{30000000}=3300
```

The complete checkpoint CSV records all 3,300 chunks.

The checkpoint records provide a structured representation of the completed extension computation.

Independent examination should verify that the recorded chunk intervals collectively cover the intended range without gaps or unintended overlaps.

The chunk-based organization also facilitates consistency checks between local computational results and the final aggregate summary.

---

## 31. Computational Safety and Classification

The extension implementation includes a safety limit of 1,000,000 steps.

Each admissible starting value is followed until classification into a known terminal cycle or until a computational safety condition is encountered.

The reported extension results are:

| Safety and classification property | Reported result |
|---|---:|
| Unknown cases | 0 |
| Arithmetic overflow cases | 0 |
| Step-limit cases | 0 |
| Newly verified admissible starts | 66,000,000,000 |

The zero counters are essential to the completeness of the reported finite classification.

A finite safety limit alone would not establish convergence.

The significance of the reported result is that no tested admissible starting value remained unresolved under the implemented safety conditions.

---

## 32. Extension-Only Computational Results

The newly completed extension interval produced the following aggregate results.

| Computational quantity | Extension result |
|---|---:|
| Raw interval start | 1,000,000,001 |
| Raw interval end | 100,000,000,000 |
| Raw integers covered | 99,000,000,000 |
| Admissible starting values | 66,000,000,000 |
| C₁ basin count | 2,157,375,328 |
| C₇ basin count | 63,842,624,672 |
| Unknown cases | 0 |
| Arithmetic overflow cases | 0 |
| Step-limit cases | 0 |
| Total steps to known attractors | 5,406,806,745,632 |
| Total additional factors of 3 removed | 2,733,476,950,658 |
| Computational chunks | 3,300 |
| Worker threads | 4 |
| Runtime | 30,700.091 seconds |

The two basin counts satisfy

```math
2157375328+63842624672=66000000000
```

Every newly tested admissible starting value is accounted for by the two reported basin counts.

---

## 33. Complete Combined Computational Results

The combined results of the original and extension computations are summarized below.

| Computational quantity | Combined result |
|---|---:|
| Upper verification limit | 100,000,000,000 |
| Admissible starting values | 66,666,666,667 |
| C₁ basin count | 2,179,160,439 |
| C₁ basin percentage | 3.2687406585% |
| C₇ basin count | 64,487,506,228 |
| C₇ basin percentage | 96.7312593415% |
| Unknown cases | 0 |
| Total steps to known attractors | 5,449,566,633,079 |
| Mean steps to known attractors | 81.7434994958 |
| Maximum steps to a known attractor | 487 |
| Start attaining maximum steps | 81,078,368,921 |
| Largest observed trajectory peak | 1,261,811,304,250,099,959,379 |
| Start attaining largest peak | 96,110,420,480 |
| Step attaining largest peak | 165 |
| Total additional factors of 3 removed | 2,755,160,788,171 |
| Maximum additional factors removed in one step | 23 |

The combined verification classifies every admissible starting integer through 10¹¹.

---

## 34. Arithmetic Combination of Basin Counts

The original and extension basin counts are combined by exact integer addition.

For the first cycle,

```math
21785111+2157375328=2179160439
```

For the seven-cycle,

```math
644881556+63842624672=64487506228
```

The combined basin counts satisfy

```math
2179160439+64487506228=66666666667
```

Thus the two reported basins account for the entire admissible starting domain.

The combined unknown count is zero.

---

## 35. Arithmetic Combination of Computational Steps

The original audit recorded

```math
S_1=42759887447
```

computational steps.

The extension recorded

```math
S_2=5406806745632
```

steps to known attractors.

The combined total is

```math
S=S_1+S_2
```

Consequently,

```math
S=5449566633079
```

The combined mean is

```math
\overline{L}=\frac{5449566633079}{66666666667}
```

Numerically,

```math
\overline{L}\approx81.7434994958
```

The mean is calculated from the combined total and combined admissible-start count rather than by taking an unweighted average of the two individual means.

---

## 36. Combined Additional Factor-of-3 Statistics

The original computation recorded

```math
A_1=21683837513
```

additional factors of 3 removed.

The extension recorded

```math
A_2=2733476950658
```

additional removed factors.

The combined total is

```math
A=A_1+A_2
```

Therefore,

```math
A=2755160788171
```

The reported combined statistics quantify the cumulative action of complete 3-adic compression across more than 5.44 trillion recorded steps.

---

## 37. Empirical Basin Proportions

The combined empirical basin proportions are

```math
p_1=\frac{2179160439}{66666666667}
```

and

```math
p_7=\frac{64487506228}{66666666667}
```

They satisfy

```math
p_1+p_7=1
```

The numerical results are:

| Terminal cycle | Basin count | Percentage |
|---|---:|---:|
| C₁ | 2,179,160,439 | 3.2687406585% |
| C₇ | 64,487,506,228 | 96.7312593415% |
| Unknown | 0 | 0% |
| Total | 66,666,666,667 | 100% |

The seven-cycle remains the dominant terminal cycle within the combined verified domain.

These percentages are empirical finite-domain proportions.

They are not established unrestricted asymptotic basin densities.

---

## 38. Basin Stability Across Verification Ranges

| Verification limit | C₁ basin percentage | C₇ basin percentage |
|---|---:|---:|
| 10⁶ | Approximately 3.31% | Approximately 96.69% |
| 10⁹ | 3.2677666484% | 96.7322333516% |
| 10¹¹ | 3.2687406585% | 96.7312593415% |

The observed basin proportions remain close across the investigated finite ranges.

In particular, the first-cycle basin remains near 3.27%, while the seven-cycle basin remains near 96.73%.

The numerical stability motivates further investigation of asymptotic basin behavior.

However, finite numerical agreement does not prove the existence of limiting basin densities.

---

## 39. Maximum Steps to a Known Attractor

The combined audit reports a maximum of

```math
L_{\max}=487
```

steps to a known attractor.

The corresponding starting integer is

```math
n=81078368921
```

| Record property | Value |
|---|---:|
| Starting integer | 81,078,368,921 |
| Maximum recorded steps | 487 |
| Previous V1 record | 385 |
| Verification limit | 10¹¹ |

This statistic is deliberately identified as steps to a known attractor.

It is not the maximum first-descent time.

---

## 40. Largest Observed Trajectory Peak

The largest trajectory value found in the complete audit is

```math
P_{\max}=1261811304250099959379
```

The corresponding starting integer is

```math
n=96110420480
```

The peak occurs at step

```math
j=165
```

In scientific notation,

```math
P_{\max}\approx1.2618\times10^{21}
```

| Record property | Value |
|---|---:|
| Starting integer | 96,110,420,480 |
| Largest observed peak | 1,261,811,304,250,099,959,379 |
| Step attaining peak | 165 |
| Minimum unsigned representation | 71 bits |

This record demonstrates that trajectories beginning below 10¹¹ may reach values above 10²¹ before entering a known terminal cycle.

The result provides direct computational evidence of exceptionally large temporary excursions.

---

## 41. Maximum Additional 3-Adic Valuation

The largest number of additional factors of 3 removed in one compressed transition is

```math
a_{\max}=23
```

The record is attained at the first compressed step of the starting value

```math
n=70607384120
```

Since this starting value is congruent to 2 modulo 3, its affine numerator is

```math
4n+1=282429536481
```

This numerator satisfies

```math
282429536481=3^{24}
```

The pre-reduced value is therefore

```math
G(n)=3^{23}
```

Complete compression gives

```math
T(n)=1
```

The maximum total affine-denominator exponent corresponding to this transition is

```math
b_{\max}=24
```

The explicit arithmetic calculation provides a direct check of the reported valuation record.

---

## 42. Empirical Mean Additional Valuation

The combined aggregate counters imply the pooled mean additional valuation

```math
\overline{a}=\frac{2755160788171}{5449566633079}
```

Numerically, this value is approximately 0.5056.

For comparison, the geometric valuation model predicts

```math
\mathbb{E}[a]=0.5
```

The pooled empirical average is close to the theoretical reference value.

Nevertheless, the pooled statistic weights trajectories according to their recorded lengths.

It does not establish independence or exact geometric valuation frequencies along individual deterministic trajectories.

This empirical comparison is derived from the reported aggregate counters.

---

## 43. Separate One-Million First-Descent Study

The accompanying theoretical investigation also contains a first-descent study through 10⁶.

The number of admissible starting values is

```math
10^6-\left\lfloor\frac{10^6}{3}\right\rfloor=666667
```

The maximum reported first-descent time is

```math
\sigma_{\max}=143
```

attained by

```math
n=497116
```

The peak within this first-descent segment is

```math
P_{\sigma}(497116)=410683162
```

This historical study is retained in Version 2.

Its first-descent statistics must not be confused with the steps-to-attractor statistics of the combined 10¹¹ audit.

---

## 44. Leading First-Descent Records Through 10⁶

| Rank | Starting integer | First-descent time | First-descent peak |
|---:|---:|---:|---:|
| 1 | 497,116 | 143 | 410,683,162 |
| 2 | 662,822 | 142 | 410,683,162 |
| 3 | 883,763 | 141 | 410,683,162 |
| 4 | 749,897 | 129 | 2,687,932,606 |
| 5 | 629,449 | 127 | 263,207,404,847 |
| 6 | 839,266 | 126 | 263,207,404,847 |
| 7 | 832,280 | 121 | 2,687,932,606 |
| 8 | 981,244 | 120 | 40,062,776,062 |
| 9 | 360,637 | 119 | 517,652,138 |
| 10 | 999,863 | 118 | 2,687,932,606 |

These records illustrate the distinction between first-descent length and first-descent peak.

The starting value with the longest first-descent time does not necessarily attain the largest first-descent peak.

---

## 45. Historical Comparison of V1 and V2

| Computational property | V1 | V2 |
|---|---:|---:|
| Verification limit | 10⁹ | 10¹¹ |
| Admissible starts | 666,666,667 | 66,666,666,667 |
| C₁ basin count | 21,785,111 | 2,179,160,439 |
| C₇ basin count | 644,881,556 | 64,487,506,228 |
| Unknown cases | 0 | 0 |
| Total steps | 42,759,887,447 | 5,449,566,633,079 |
| Mean steps | 64.1398311384 | 81.7434994958 |
| Maximum steps | 385 | 487 |
| Largest peak | 134,701,251,885,711,310 | 1,261,811,304,250,099,959,379 |
| Total additional factors removed | 21,683,837,513 | 2,755,160,788,171 |
| Maximum additional valuation | 19 | 23 |

Version 2 substantially extends the computational evidence while preserving the original mathematical transformation and the historical Version 1 results.

---

## 46. Computational Runtime and Environment

The extension computation was performed on the author's MacBook Pro.

| Computational property | Description |
|---|---|
| Computational language | C |
| Arithmetic framework | Adaptive unsigned 64-bit and 128-bit |
| Parallelization | POSIX threads |
| Worker threads | 4 |
| Raw chunk width | 30,000,000 |
| Completed chunks | 3,300 |
| Newly verified admissible starts | 66,000,000,000 |
| Safety step limit | 1,000,000 |
| Extension runtime | 30,700.091 seconds |

The reported runtime corresponds to approximately 8 hours, 31 minutes, and 40 seconds.

This runtime refers to the new extension computation rather than a complete rerun of both historical verification ranges.

---

## 47. Compilation and Execution

The recommended reproduction program for the extension range is

```text
scan_ternary_4k_plus_1_2_over_3_FAST_mac_v2.c
```

The manuscript provides the following representative compilation command.

```bash
clang -O3 -march=native -flto -DNDEBUG -std=c11 -pthread scan_ternary_4k_plus_1_2_over_3_FAST_mac_v2.c -o scan_ternary_FAST
```

The corresponding execution command is

```bash
./scan_ternary_FAST
```

The original extension source determines the exact runtime configuration and implementation-specific conventions.

Compiler compatibility and available support for unsigned 128-bit arithmetic should be checked before reproduction.

---

## 48. Computational Archive and Checkpoint Materials

According to the manuscript, the supplementary computational package contains:

- Original 10⁹ verification materials.
- Original verification source code.
- Extension verification source code.
- FAST extension implementation.
- Complete extension summary.
- Chunk-by-chunk checkpoint CSV.
- Original numerical audit results.
- Computational documentation.
- LaTeX source.
- Generated research manuscript.

The checkpoint records cover all 3,300 computational chunks of the extension interval.

The original and extension materials support independent examination of the combined finite computational result.

---

## 49. Independent Reproducibility Checklist

Independent reproduction should examine the following properties:

1. Exact implementation of both residue-dependent branches.
2. Complete removal of additional factors of 3.
3. Correct recognition of the two known cycles.
4. Correct exclusion of multiples of 3.
5. Exact coverage of the extension interval.
6. Safe unsigned 64-bit arithmetic.
7. Correct promotion to unsigned 128-bit arithmetic.
8. Protection against intermediate arithmetic overflow.
9. Correct handling of the safety step limit.
10. Complete checkpoint coverage.
11. Consistency of local and aggregate basin counts.
12. Consistency of aggregate trajectory-length statistics.
13. Consistency of factor-of-3 counters.
14. Correct identification of record starting values.
15. Exact arithmetic combination of the original and extension results.

The original source code and computational records remain the authoritative references for implementation-specific details.

---

## 50. Finite Computational Conclusion

The combined exhaustive computation establishes classification into one of the two known cycles for every tested admissible positive integer through 10¹¹.

The verified starting domain satisfies

```math
1\leq n\leq10^{11}
```

and

```math
3\nmid n
```

For every tested admissible starting value, the reported result is

```math
\exists j\geq0:T^j(n)\in C_1\cup C_7
```

The exact number of classified admissible starting values is 66,666,666,667.

The reported unknown count is zero.

This is an exhaustive finite computational result rather than a proof of unrestricted global convergence.

---

## 51. Two-Cycle Convergence Conjecture

The theoretical analysis and computational evidence motivate the following conjecture.

Every admissible positive integer eventually enters either the two-cycle C₁ or the seven-cycle C₇.

Formally,

```math
\forall n\in D,\quad\exists j\geq0:T^j(n)\in C_1\cup C_7
```

Under initial complete 3-adic normalization, the conjecture can also be formulated for every positive integer.

The conjecture would imply:

- Absence of additional positive periodic cycles.
- Absence of divergent positive trajectories.
- Eventual periodicity of every admissible positive orbit.
- Exhaustion of all terminal positive cycles by C₁ and C₇.

The exhaustive verification through 10¹¹ provides strong finite computational evidence.

The unrestricted conjecture remains open.

---

## 52. Implications for Hypothetical Additional Cycles

Any additional positive periodic cycle must avoid the entire verified admissible starting domain.

Consequently, if an additional positive cycle C exists, its minimum element must satisfy

```math
\min(C)\gt10^{11}
```

Similarly, a trajectory that never enters either known cycle cannot enter the verified admissible interval at any later iteration.

Otherwise, the verified convergence of that state would imply eventual entry into one of the two known cycles.

These are direct consequences of the reported finite computational verification.

They do not exclude additional cycles or divergent trajectories outside the verified domain.

---

## 53. Outstanding Mathematical Problems

A complete proof of the Two-Cycle Convergence Conjecture would require further deterministic mathematical arguments.

Principal open problems include:

- Controlling long-term 3-adic valuation frequencies.
- Establishing deterministic contraction for arbitrary trajectories.
- Understanding long expanding orbit segments.
- Excluding every additional positive periodic cycle.
- Excluding divergent positive trajectories.
- Establishing unrestricted basin densities.
- Relating probabilistic valuation models to deterministic arithmetic dynamics.
- Controlling exceptionally large temporary excursions.

The observed trajectory peak above 10²¹ demonstrates why short-range numerical behavior is insufficient for a global convergence proof.

---

## 54. Relationship to the Earlier Ternary Map

The present positive-offset map is distinct from the author's earlier ternary (4k ± 1)/3 map.

The earlier map uses the residue-dependent transformations:

| Residue class | Earlier transformation |
|---|---|
| n ≡ 0 mod 3 | n/3 |
| n ≡ 1 mod 3 | (4n − 1)/3 |
| n ≡ 2 mod 3 | (4n + 1)/3 |

The present map instead uses

```math
G(3p+1)=4p+2
```

and

```math
G(3p+2)=4p+3
```

followed by complete removal of additional factors of 3.

| Mathematical property | Earlier map | Present map |
|---|---|---|
| Designation | (4k ± 1)/3 | (4k + 1(2))/3 |
| State space | Positive integers | Positive nonmultiples of 3 |
| Compression | Individual ternary steps | Complete 3-adic compression |
| Observed terminal structure | Fixed point 1 | Two cycles |

The mathematical definitions, computational records, and convergence conjectures of the two systems must be maintained separately.

Earlier related publication:

https://doi.org/10.5281/zenodo.22195651

---

## 55. Relationship to the Classical Collatz Problem

The present research belongs to the broader investigation of arithmetic dynamical systems inspired by the classical Collatz problem.

Shared mathematical features include:

- Residue-dependent transformations.
- Alternating expansion and contraction.
- Prime-power compression.
- Periodic-orbit analysis.
- Large temporary trajectory growth.
- Computational convergence verification.
- Probabilistic models of arithmetic behavior.

Nevertheless, the positive-offset ternary map is a distinct mathematical system.

The reported finite computational verification does not establish the classical Collatz conjecture.

---

## 56. Principal Contributions of Version 2

The principal research contributions of Version 2 include:

1. Preservation of the original positive-offset ternary transformation.
2. Preservation of the two exactly verified periodic cycles.
3. Extension of exhaustive verification from 10⁹ to 10¹¹.
4. Classification of 66 billion additional admissible starting values.
5. Combined classification of 66,666,666,667 admissible starts.
6. Implementation of adaptive unsigned 64-bit and 128-bit arithmetic.
7. Multithreaded verification using four POSIX threads.
8. Complete checkpoint coverage across 3,300 computational chunks.
9. Zero reported unknown, overflow, and step-limit cases in the extension.
10. Determination of updated empirical basin proportions.
11. Recording of more than 5.44 trillion combined computational steps.
12. Establishment of a new maximum trajectory-length record.
13. Establishment of a new trajectory-peak record above 10²¹.
14. Establishment of a new additional valuation record of 23.
15. Preservation of the historical first-descent investigation.
16. Provision of source code and computational records for independent reproduction.
17. Substantial extension of the finite evidence supporting the Two-Cycle Convergence Conjecture.

Supplementary mathematical identities and derived comparisons in this README are distinguished from the original computational measurements.

---

## 57. Research Limitations

The present research does not establish:

- Unrestricted global convergence.
- Absence of all additional positive periodic cycles.
- Absence of divergent trajectories beyond the verified interval.
- A universal upper bound for trajectory peaks.
- A universal upper bound for trajectory lengths.
- Independence of successive valuation exponents.
- Exact unrestricted asymptotic basin densities.
- A proof of the classical Collatz conjecture.

The negative logarithmic drift remains a theoretical heuristic when applied to arbitrary deterministic integer trajectories.

The exhaustive computational results establish finite-domain behavior subject to the correctness of the original and extension implementations.

---

## 58. Research Materials and Archival Availability

The Version 2 research materials are organized around the following components:

- Original Version 2 research manuscript in PDF format.
- Original Zenodo computational archive.
- Revised LaTeX source.
- Comprehensive mathematical and computational documentation.

The permanent archival publication is available at

**https://doi.org/10.5281/zenodo.22823314**

The Zenodo publication remains the canonical archival reference for Version 2.

This GitHub directory provides structured access to the corresponding version-specific research materials.

---

## 59. Versioning and Historical Research Preservation

Version 2 represents the first extension of the original billion-scale computational investigation to one hundred billion.

The original Version 1 results remain preserved in their dedicated research directory.

The mathematical definitions, computational records, numerical summaries, and implementation methodology of Version 2 are maintained as a distinct historical research version.

Later versions may introduce stronger theoretical results, refined arithmetic models, inverse-tree analysis, spectral investigations, and more detailed finite-word statistics.

Such developments should be consulted in their respective version-specific directories.

They do not replace the historical computational results of Version 2.

---

## 60. Citation

If this research is used or referenced, please cite the original Version 2 publication.

Banazadeh, F. (2026). *A Ternary (4k + 1(2))/3 Collatz-Type Map with Two Attracting Cycles: Theoretical Analysis and Exhaustive Computational Verification up to 10¹¹*. Version 2. Zenodo.

https://doi.org/10.5281/zenodo.22823314

### BibTeX

```bibtex
@misc{banazadeh2026ternarypositivev2,
  author    = {Banazadeh, Farhad},
  title     = {A Ternary (4k + 1(2))/3 Collatz-Type Map
               with Two Attracting Cycles:
               Theoretical Analysis and Exhaustive
               Computational Verification up to 10^11},
  year      = {2026},
  month     = sep,
  publisher = {Zenodo},
  version   = {2},
  doi       = {10.5281/zenodo.22823314},
  url       = {https://doi.org/10.5281/zenodo.22823314}
}
```

---

## 61. References

### Reference 1

Lagarias, J. C. (1985).

The 3x + 1 Problem and Its Generalizations.

*The American Mathematical Monthly*, 92(1), 3–23.

https://doi.org/10.2307/2322189

### Reference 2

Banazadeh, F. (2026).

*A Ternary (4k ± 1)/3 Collatz-Type Map: Computational Verification up to 10⁹.*

Zenodo.

https://doi.org/10.5281/zenodo.22195651

### Reference 3

Banazadeh, F. (2026).

*A Ternary (4k + 1(2))/3 Collatz-Type Map with Two Attracting Cycles: Theoretical Analysis and Exhaustive Computational Verification up to 10⁹.*

Version 1. Zenodo.

https://doi.org/10.5281/zenodo.22279137

### Reference 4

Banazadeh, F. (2026).

*A Ternary (4k + 1(2))/3 Collatz-Type Map with Two Attracting Cycles: Theoretical Analysis and Exhaustive Computational Verification up to 10¹¹.*

Version 2. Zenodo.

https://doi.org/10.5281/zenodo.22823314

### Reference 5

Banazadeh, F. (2026).

Collatz and Collatz-Type Maps — Mathematical Research Repository.

Formerly organized under the repository name Sequence Computations.

https://github.com/FarhadBanazadeh/collatz-and-collatz-type-maps

---

## 62. Author and Research Profiles

**Farhad Banazadeh**

Independent Mathematical Researcher

| Platform | Research profile |
|---|---|
| ORCID | [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298) |
| DataCite Commons | [Research publications and DOI records](https://commons.datacite.org/orcid.org/0009-0004-7023-0298) |
| GitHub | [FarhadBanazadeh](https://github.com/FarhadBanazadeh) |
| OEIS | [Farhad Banazadeh](https://oeis.org/wiki/User:Farhad_Banazadeh) |
| Research repository | [Collatz and Collatz-Type Maps](https://github.com/FarhadBanazadeh/collatz-and-collatz-type-maps) |

---

## 63. Keywords

Number Theory · Collatz-Type Maps · Ternary Collatz Map · (4k + 1(2))/3 Map · Positive-Offset Arithmetic Dynamics · Complete 3-Adic Compression · 3-Adic Valuation · Haar Measure · Geometric Distribution · Logarithmic Contraction · Arithmetic Dynamical Systems · Periodic Cycles · Attracting Cycles · Two-Cycle Convergence Conjecture · Basin Classification · First-Descent Time · Steps to an Attractor · Trajectory Peaks · Residue Classes · Modular Arithmetic · Exhaustive Computational Verification · Computational Number Theory · Adaptive Integer Arithmetic · Unsigned 64-Bit Arithmetic · Unsigned 128-Bit Arithmetic · POSIX Threads · Parallel Computation · Computational Checkpoints · Overflow Detection · Finite Verification · Reproducible Research

---

**Research version:** V2

**Publication date:** September 18, 2026

**Verification limit:** 100,000,000,000

**Admissible starting values:** 66,666,666,667

**Newly verified admissible starts:** 66,000,000,000

**Total recorded steps:** 5,449,566,633,079

**Observed terminal cycles:** 2

**Unknown cases:** 0

**Global Two-Cycle Convergence Conjecture:** Open

**Author:** Farhad Banazadeh

**DOI:** 10.5281/zenodo.22823314
