# A Ternary (4k + 1(2))/3 Collatz-Type Map with Two Attracting Cycles

## Theoretical Analysis and Exhaustive Computational Verification up to 10⁹

**Version 1 — V1**

**Farhad Banazadeh — Independent Mathematical Researcher**

---

## 1. Publication Information

| Publication information | Details |
|---|---|
| Author | Farhad Banazadeh |
| Version | V1 |
| Date | September 3, 2026 |
| Publication platform | Zenodo |
| DOI | 10.5281/zenodo.22279137 |
| ORCID | 0009-0004-7023-0298 |
| Research domain | Ternary Collatz-Type Dynamical Systems |
| Mathematical framework | Complete 3-adic compression |
| Computational verification limit | 10⁹ |
| Admissible starting values | 666,666,667 |
| Observed terminal cycles | 2 |
| Computational arithmetic | 64-bit integer arithmetic |

**Original archival publication:**

https://doi.org/10.5281/zenodo.22279137

### Associated OEIS Sequence

The positive-offset ternary (4k + 1(2))/3 Collatz-type map studied in this research is associated with the following registered sequence in The On-Line Encyclopedia of Integer Sequences (OEIS):

- **OEIS identifier:** A399761
- **Contributor:** Farhad Banazadeh
- **Sequence record:** https://oeis.org/A399761

The OEIS entry provides a complementary reference for the arithmetic dynamical system investigated in this publication.

---

## 2. Research Overview

This research introduces and investigates a ternary Collatz-type dynamical system based on residue-dependent affine transformations and complete removal of factors of 3.

The map operates on positive integers not divisible by 3.

Unlike the author's earlier ternary (4k ± 1)/3 map, which possesses the fixed point 1, the present system possesses two explicitly identified periodic cycles:

- A cycle of length 2, denoted by C₁.
- A cycle of length 7, denoted by C₇.

The research combines:

- Exact mathematical definitions.
- Residue-dependent arithmetic transformations.
- Complete 3-adic compression.
- Algebraic analysis of periodic cycles.
- Haar-measure valuation models.
- Average logarithmic contraction.
- First-descent statistics.
- Exhaustive computational basin classification.
- Trajectory-length and peak records.
- Computational reproducibility.

Every admissible starting value up to one billion was classified into one of the two observed cycles, with zero reported unknown cases.

The unrestricted Two-Cycle Convergence Conjecture remains open.

---

## 3. Admissible State Space

The natural compressed state space consists of positive integers not divisible by 3.

$$
D=\lbrace n\in\mathbb{Z}_{\gt0}:3\nmid n\rbrace
$$

Every admissible integer belongs to exactly one of two residue classes:

$$
n=3p+1
$$

or

$$
n=3p+2
$$

where p is a nonnegative integer.

The admissible state space has natural density

$$
d(D)=\frac{2}{3}
$$

within the positive integers.

The computational experiment is performed on this compressed state space.

---

## 4. Pre-Reduction Map

Define the pre-reduction map by

$$
G(n)=\left\lfloor\frac{4n+2}{3}\right\rfloor
$$

for every admissible positive integer n.

The equivalent residue-dependent expressions are

$$
G(3p+1)=4p+2
$$

and

$$
G(3p+2)=4p+3
$$

These expressions establish that the pre-reduced value is always a positive integer.

The floor notation provides a unified representation of the two residue branches.

---

## 5. Complete 3-Adic Compression

For a positive integer m, define its 3-adic valuation by

$$
v_3(m)=\max\lbrace r\geq0:3^r\mid m\rbrace
$$

The compressed transformation is

$$
\boxed{T(n)=\frac{G(n)}{3^{v_3(G(n))}}}
$$

All factors of 3 are removed from the pre-reduced value.

Consequently,

$$
3\nmid T(n)
$$

and therefore

$$
T:D\longrightarrow D
$$

The map preserves the admissible state space under iteration.

---

## 6. Equivalent Affine Representation

The pre-reduction formulas can also be written as

$$
G(n)=\frac{4n+2}{3}
$$

when n is congruent to 1 modulo 3, and

$$
G(n)=\frac{4n+1}{3}
$$

when n is congruent to 2 modulo 3.

Define the residue-dependent offset

$$
c(n)=
\begin{cases}
2,&n\equiv1\pmod3,\\
1,&n\equiv2\pmod3.
\end{cases}
$$

Then

$$
G(n)=\frac{4n+c(n)}{3}
$$

Writing

$$
a(n)=v_3(G(n))
$$

and

$$
b(n)=1+a(n)
$$

gives the equivalent compressed representation

$$
\boxed{T(n)=\frac{4n+c(n)}{3^{b(n)}}}
$$

Here a counts the additional factors of 3 removed after the compulsory division by 3, whereas b counts the total exponent of 3 in the affine numerator.

This distinction is important when interpreting valuation statistics.

---

## 7. Orbit Notation and Normalization

For an admissible starting integer n, define

$$
x_0=n
$$

and

$$
x_{j+1}=T(x_j)
$$

Equivalently,

$$
x_j=T^j(n)
$$

The compressed convention eliminates every intermediate factor of 3.

In particular, the intermediate value 3 is normalized to 1.

For positive starting integers outside the admissible state space, an initial normalization may be defined by

$$
Q(n)=\frac{n}{3^{v_3(n)}}
$$

so that

$$
Q(n)\in D
$$

The exhaustive computation reported in this version directly tests admissible starting values rather than counting multiples of 3 as separate starting values.

---

## 8. Elementary Numerical Examples

### Starting value 1

$$
G(1)=2
$$

$$
T(1)=2
$$

### Starting value 2

$$
G(2)=3
$$

$$
T(2)=1
$$

Therefore,

$$
1\longrightarrow2\longrightarrow1
$$

### Starting value 4

$$
G(4)=6
$$

$$
T(4)=2
$$

The compressed trajectory is

$$
4\longrightarrow2\longrightarrow1
\longrightarrow2\longrightarrow\cdots
$$

### Starting value 5

$$
G(5)=7
$$

$$
T(5)=7
$$

Thus the starting value 5 enters the seven-cycle immediately.

### Starting value 47

$$
G(47)=63=3^2\cdot7
$$

$$
T(47)=\frac{63}{9}=7
$$

This transition illustrates complete removal of multiple factors of 3 in a single compressed step.

---

## 9. The First Observed Cycle

The first observed periodic cycle is

$$
\boxed{C_1=(1,2)}
$$

Its exact compressed transitions are

$$
1\longrightarrow2\longrightarrow1
$$

The primitive period is

$$
\ell(C_1)=2
$$

The corresponding additional valuation exponents are

$$
(a_0,a_1)=(0,1)
$$

The total affine-denominator exponents are

$$
(b_0,b_1)=(1,2)
$$

The intermediate uncompressed representation contains the value 3, which is eliminated by complete 3-adic normalization.

---

## 10. The Second Observed Cycle

The second observed periodic cycle is

$$
C_7=(7,10,14,19,26,35,47)
$$

Its exact compressed transitions are

$$
7\to10\to14\to19\to26\to35\to47\to7
$$

The primitive period is

$$
\ell(C_7)=7
$$

The first six transitions require no additional removal of factors of 3.

The final transition removes exactly two additional factors of 3:

$$
47\longrightarrow63\longrightarrow7
$$

The additional valuation pattern is

$$
(0,0,0,0,0,0,2)
$$

The total affine-denominator exponent pattern is

$$
(1,1,1,1,1,1,3)
$$

The cycle illustrates the interaction between consecutive expanding transitions and a subsequent strong compression.

---

## 11. Exact Cycle Arithmetic

The transitions of the two observed cycles can be summarized as follows.

| State n | Pre-reduced value G(n) | Additional exponent a | Compressed value T(n) |
|---:|---:|---:|---:|
| 1 | 2 | 0 | 2 |
| 2 | 3 | 1 | 1 |
| 7 | 10 | 0 | 10 |
| 10 | 14 | 0 | 14 |
| 14 | 19 | 0 | 19 |
| 19 | 26 | 0 | 26 |
| 26 | 35 | 0 | 35 |
| 35 | 47 | 0 | 47 |
| 47 | 63 | 2 | 7 |

Every transition follows directly from the defining arithmetic rule.

The existence of both cycles is therefore established by exact finite arithmetic, independently of the large-scale computational experiment.

---

## 12. Multiplicative Cycle-Scale Estimates

The theoretical analysis introduces multiplicative scale estimates based on the approximate factor 4/3 and the additional powers of 3 removed during a cycle.

For the first cycle,

$$
\lambda_1=\frac{(4/3)^2}{3}
$$

and therefore

$$
\lambda_1=\frac{16}{27}\approx0.5926
$$

For the seven-cycle,

$$
\lambda_7=\frac{(4/3)^7}{3^2}
$$

and therefore

$$
\lambda_7=\frac{16384}{19683}\approx0.8324
$$

Both quantities are less than 1.

These values describe the multiplicative part of the affine transformations.

They are not ordinary derivatives of the discrete map and should not be interpreted as exact products of actual state ratios.

For any genuine closed positive cycle, the product of consecutive state ratios telescopes to 1.

For example, the exact compressed ratio product around C₁ is

$$
\frac{2}{1}\cdot\frac{1}{2}=1
$$

This distinction separates the multiplicative contraction model from exact periodic-orbit arithmetic.

---

## 13. First-Descent Time

The theoretical analysis defines the first-descent time of an admissible starting integer n as the smallest positive iteration index for which the orbit becomes strictly smaller than n.

```math
\sigma(n)=\min\lbrace j\geq1:T^j(n)<n\rbrace
```

The definition applies whenever such an index exists.

The first-descent time measures how long a trajectory remains at or above its starting value before its first strict descent.

It is distinct from the number of iterations required to enter a terminal cycle.

For example, the starting value 1 never reaches a smaller positive integer.

The same issue arises for the minimum element of any positive periodic cycle.

---

## 14. First-Descent Peak

For a starting integer with finite first-descent time, define

$$
P_{\sigma}(n)=\max_{0\leq j\leq\sigma(n)}T^j(n)
$$

This quantity measures the largest state encountered during the first-descent segment.

A trajectory may have a relatively short first-descent time while still reaching a very large intermediate value.

Conversely, a long first-descent time does not necessarily imply the largest trajectory peak.

These quantities describe different aspects of arithmetic dynamical behavior.

---

## 15. Cycle-Entry Time and Classification Peak

Let the union of the two observed cycles be

$$
\mathcal{C}=C_1\cup C_7
$$

The natural first-entry time into this set is

$$
\tau(n)=\min\lbrace j\geq0:T^j(n)\in\mathcal{C}\rbrace
$$

whenever the minimum exists.

The corresponding classification-segment peak is

$$
P_{\tau}(n)=\max_{0\leq j\leq\tau(n)}T^j(n)
$$

The billion-scale audit reports trajectory lengths and peaks associated with classification into the known cycles.

These quantities must be distinguished from the first-descent statistics of the separate one-million study.

The exact implementation-specific counting convention is determined by the original computational source.

---

## 16. The 3-Adic Valuation Model

The theoretical analysis uses the normalized Haar measure on the ring of 3-adic integers as a reference model for residue distributions.

For the additional valuation

$$
a=v_3(G(n))
$$

the model assigns the tail probabilities

$$
\Pr(a\geq k)=3^{-k}
$$

for nonnegative integers k.

Taking differences of successive tail probabilities gives

$$
\Pr(a=k)=3^{-k}-3^{-(k+1)}
$$

Hence,

$$
\boxed{\Pr(a=k)=\frac{2}{3^{k+1}}}
$$

for every nonnegative integer k.

The first probabilities are:

| Additional valuation k | Probability |
|---:|---:|
| 0 | 2/3 |
| 1 | 2/9 |
| 2 | 2/27 |
| 3 | 2/81 |
| 4 | 2/243 |
| 5 | 2/729 |

This geometric distribution is the basis of the logarithmic contraction analysis.

Its use as a long-term model for individual deterministic integer trajectories remains heuristic in this version.

---

## 17. Expected Number of Additional Factors of 3

Under the geometric valuation model,

$$
\mathbb{E}[a]=\sum_{k=0}^{\infty}\frac{2k}{3^{k+1}}
$$

Using the standard geometric-series identity gives

$$
\mathbb{E}[a]=\frac{2}{9(1-1/3)^2}
$$

Therefore,

$$
\boxed{\mathbb{E}[a]=\frac12}
$$

The model predicts that an average of one half of an additional factor-of-3 exponent is removed per compressed step.

For the total affine-denominator exponent,

$$
b=1+a
$$

the corresponding expectation is

$$
\mathbb{E}[b]=\frac32
$$

The compulsory division and the additional compression must not be conflated.

---

## 18. Average Logarithmic Contraction

For large positive states, the pre-reduced value has approximate scale

$$
G(n)\approx\frac43n
$$

After complete compression,

$$
T(n)\approx\frac{4n}{3^{a+1}}
$$

The approximate logarithmic increment is

$$
\log\frac{T(n)}{n}\approx\log\frac43-a\log3
$$

Taking the expectation under the valuation model gives

$$
\delta=\log\frac43-\frac12\log3
$$

Equivalently,

$$
\boxed{\delta=\log\frac{4}{3\sqrt3}}
$$

Numerically,

$$
\delta\approx-0.2616240719
$$

The negative logarithmic drift provides a theoretical heuristic for average contraction.

It does not establish convergence of every deterministic orbit.

---

## 19. Geometric Mean Contraction Factor

The geometric mean factor associated with the logarithmic model is

$$
\rho=\exp(\delta)
$$

Therefore,

$$
\boxed{\rho=\frac{4}{3\sqrt3}}
$$

Numerically,

$$
\rho\approx0.7698003589
$$

The corresponding geometric decrease is approximately

$$
100(1-\rho)\approx23.02
$$

percent per compressed step.

This is a geometric-mean contraction estimate rather than a universal stepwise decrease.

It is also distinct from the arithmetic mean of the multiplicative factor.

---

## 20. Arithmetic Mean and Variance of the Multiplicative Model

The geometric valuation distribution also permits several direct supplementary calculations.

Define the approximate multiplicative factor by

$$
M=\frac{4}{3^{a+1}}
$$

Under the stated valuation model,

$$
\mathbb{E}[M]=\sum_{k=0}^{\infty}\frac{2}{3^{k+1}}\frac{4}{3^{k+1}}
$$

Consequently,

$$
\boxed{\mathbb{E}[M]=1}
$$

Thus the arithmetic mean multiplicative factor is exactly 1, while the geometric mean factor is strictly below 1.

The valuation variance is

$$
\mathrm{Var}(a)=\frac34
$$

The logarithmic-factor variance is therefore

$$
\mathrm{Var}(\log M)=\frac34(\log3)^2
$$

These identities are supplementary mathematical consequences of the geometric valuation model.

They are not separately measured statistics from the exhaustive audit.

---

## 21. Exact Logarithmic Orbit Identity

The affine representation gives

$$
T(n)=\frac{4n+c(n)}{3^{b(n)}}
$$

Dividing by n yields

$$
\frac{T(n)}{n}=\frac{4}{3^{b(n)}}\left(1+\frac{c(n)}{4n}\right)
$$

Taking logarithms gives the exact identity

$$
\log\frac{T(n)}{n}=\log4-b(n)\log3+\log\left(1+\frac{c(n)}{4n}\right)
$$

For an orbit of length m, summing the consecutive logarithmic increments yields

$$
\log\frac{x_m}{x_0}=m\log4-B_m\log3+R_m
$$

where

$$
B_m=\sum_{j=0}^{m-1}b(x_j)
$$

and

$$
R_m=\sum_{j=0}^{m-1}\log\left(1+\frac{c(x_j)}{4x_j}\right)
$$

The correction term is strictly positive for every nonempty orbit segment.

This supplementary identity makes explicit the difference between the exact affine dynamics and the approximate multiplicative model.

---

## 22. General Arithmetic Constraint on Positive Cycles

Suppose that an admissible positive orbit forms a cycle of length m.

Then

$$
x_m=x_0
$$

The exact logarithmic identity implies

$$
B_m\log3=m\log4+R_m
$$

Since the correction term is strictly positive,

$$
\boxed{\frac{B_m}{m}\gt\frac{\log4}{\log3}}
$$

Equivalently, the mean additional valuation along a positive cycle satisfies

$$
\frac{1}{m}\sum_{j=0}^{m-1}a(x_j)\gt\frac{\log4}{\log3}-1
$$

For the two observed cycles:

| Cycle | Period m | Total exponent B | Mean total exponent |
|---|---:|---:|---:|
| C₁ | 2 | 3 | 3/2 |
| C₇ | 7 | 9 | 9/7 |

Both satisfy the necessary cycle constraint.

This is a direct supplementary consequence of the defining map, not a classification theorem excluding all other cycles.

---

## 23. Interpretation and Limitations of the Heuristic

The negative logarithmic drift is consistent with the observed contraction of many trajectories.

However, the deterministic sequence of residue classes along an integer orbit cannot simply be assumed to consist of independent random samples.

The heuristic does not establish:

- Uniform long-term valuation frequencies for every integer orbit.
- Independence of successive valuation exponents.
- Almost-sure behavior for every positive integer.
- Absence of additional periodic cycles.
- Absence of divergent deterministic trajectories.
- Global convergence to the two observed cycles.

A global proof would require additional deterministic control or a fundamentally different mathematical argument.

---

## 24. Exact Computational Domain

The exhaustive computation examines every positive integer satisfying

$$
1\leq n\leq10^9
$$

and

$$
3\nmid n
$$

The number of admissible starting values is

$$
N_D=10^9-\left\lfloor\frac{10^9}{3}\right\rfloor
$$

Since

$$
\left\lfloor\frac{10^9}{3}\right\rfloor=333333333
$$

the exact admissible-start count is

$$
\boxed{N_D=666666667}
$$

No admissible starting value within the specified interval is intentionally omitted from the reported exhaustive audit.

---

## 25. Computational Methodology

The final computational audit uses exact integer iteration.

For each admissible starting integer, the program:

1. Initializes the trajectory.
2. Determines the residue class modulo 3.
3. Computes the corresponding pre-reduced value.
4. Removes all additional factors of 3.
5. Updates the trajectory-length counter.
6. Updates the peak-value record.
7. Records the number of removed factors of 3.
8. Checks whether a known terminal cycle has been reached.
9. Classifies the starting value into the appropriate basin.
10. Records an unknown case if the safety limit is reached without classification.

The final audit uses 64-bit integer arithmetic.

The reported computation was performed on a 2012 MacBook Pro.

The original source code and numerical result files provide the basis for independent examination of the implementation.

---

## 26. Complete Exhaustive Computational Results

The final billion-scale computation reported the following results.

| Computational quantity | Result |
|---|---:|
| Upper verification limit | 1,000,000,000 |
| Admissible starting values | 666,666,667 |
| C₁ basin count | 21,785,111 |
| C₁ basin percentage | 3.267766648366117% |
| C₇ basin count | 644,881,556 |
| C₇ basin percentage | 96.732233351633880% |
| Unknown cases | 0 |
| Total recorded steps | 42,759,887,447 |
| Mean recorded steps | 64.139831138430083 |
| Maximum recorded steps | 385 |
| Start attaining maximum steps | 696,171,200 |
| Largest observed peak | 134,701,251,885,711,310 |
| Start attaining largest peak | 920,435,228 |
| Step attaining largest peak | 115 |
| Total additional factors of 3 removed | 21,683,837,513 |
| Maximum additional factors removed in one step | 19 |
| Runtime | 527.834688 seconds |

The reported unknown count is zero.

Every admissible starting value in the tested interval was classified into one of the two observed cycles.

---

## 27. Exact Basin Classification

Define the finite basin counts by

$$
N_1=21785111
$$

and

$$
N_7=644881556
$$

The two counts satisfy the exact consistency identity

$$
21785111+644881556=666666667
$$

Thus,

$$
N_1+N_7=N_D
$$

The corresponding empirical basin proportions are

$$
p_1=\frac{21785111}{666666667}
$$

and

$$
p_7=\frac{644881556}{666666667}
$$

Numerically,

| Terminal cycle | Basin count | Percentage |
|---|---:|---:|
| C₁ | 21,785,111 | 3.2677666484% |
| C₇ | 644,881,556 | 96.7322333516% |
| Unknown | 0 | 0% |
| Total | 666,666,667 | 100% |

The seven-cycle is the dominant terminal cycle within the tested finite domain.

The computation does not establish the existence or value of unrestricted asymptotic basin densities.

---

## 28. Aggregate Trajectory-Length Statistics

The total number of recorded computational steps is

$$
S=42759887447
$$

The mean number of recorded steps per admissible starting integer is

$$
\overline{L}=\frac{42759887447}{666666667}
$$

Numerically,

$$
\boxed{\overline{L}\approx64.1398311384}
$$

This mean concerns the trajectory-length convention of the billion-scale classification audit.

It must not be interpreted as the mean first-descent time.

---

## 29. Maximum Trajectory-Length Record

The maximum recorded trajectory length in the billion-scale audit is

$$
L_{\max}=385
$$

The corresponding starting integer is

$$
n=696171200
$$

| Record property | Value |
|---|---:|
| Starting integer | 696,171,200 |
| Maximum recorded trajectory length | 385 |
| Computational domain | Admissible starts through 10⁹ |

This record concerns the classification audit.

It is distinct from the first-descent record of 143 steps reported in the separate one-million study.

---

## 30. Largest Observed Trajectory Peak

The largest state encountered in the final exhaustive audit is

$$
\boxed{P_{\max}=134701251885711310}
$$

This value was reached from

$$
n=920435228
$$

at iteration

$$
j=115
$$

In scientific notation,

$$
P_{\max}\approx1.3470125188571131\times10^{17}
$$

| Record property | Value |
|---|---:|
| Starting integer | 920,435,228 |
| Largest observed peak | 134,701,251,885,711,310 |
| Iteration attaining the peak | 115 |

This record demonstrates that trajectories beginning below one billion may experience exceptionally large temporary growth before entering a known terminal cycle.

The reported peak is a finite computational record rather than a universal upper bound.

---

## 31. Additional Factor-of-3 Statistics

The exhaustive computation recorded a total of

$$
A_{\mathrm{total}}=21683837513
$$

additional removed factors of 3.

The largest additional valuation encountered in a single compressed transition was

$$
a_{\max}=19
$$

Therefore, at least one pre-reduced value encountered during the computation was divisible by

$$
3^{19}=1162261467
$$

The corresponding maximum total affine-denominator exponent is

$$
b_{\max}=20
$$

These statistics quantify the strength and frequency of the compression mechanism in the reported computational experiment.

---

## 32. Empirical Mean Additional Valuation

The reported aggregate counters imply the pooled mean additional valuation

$$
\overline{a}=\frac{21683837513}{42759887447}
$$

This empirical value is approximately 0.5071.

For comparison, the geometric valuation model predicts

$$
\mathbb{E}[a]=0.5
$$

The empirical pooled average is therefore close to the theoretical reference value.

However, the pooled statistic weights trajectories according to their recorded lengths and does not establish independence or an exact geometric distribution along individual trajectories.

This comparison is derived from the reported aggregate counters.

---

## 33. Separate One-Million First-Descent Study

The theoretical note accompanying the research also reports a first-descent investigation through

$$
10^6
$$

The number of admissible starting values in this smaller domain is

$$
10^6-\left\lfloor\frac{10^6}{3}\right\rfloor=666667
$$

The maximum reported first-descent time is

$$
\sigma_{\max}=143
$$

attained by

$$
n=497116
$$

The peak within this first-descent segment is

$$
P_{\sigma}(497116)=410683162
$$

The smaller experiment also reports approximate basin proportions of:

| Cycle | Approximate percentage |
|---|---:|
| C₁ | 3.31% |
| C₇ | 96.69% |

These results belong to the separate one-million study and should not be mixed with the billion-scale classification statistics.

---

## 34. Leading First-Descent Records Through 10⁶

The ten leading first-descent records reported in the manuscript are reproduced below.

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

The table demonstrates that first-descent length and first-descent peak are substantially different trajectory characteristics.

The starting integer with the longest first-descent time does not necessarily attain the largest peak.

---

## 35. Distinction Between the Two Computational Studies

| Computational property | One-million study | Billion-scale audit |
|---|---:|---:|
| Upper limit | 10⁶ | 10⁹ |
| Admissible starting values | 666,667 | 666,666,667 |
| Principal length statistic | First-descent time | Classification trajectory length |
| Maximum reported length | 143 | 385 |
| Start attaining maximum length | 497,116 | 696,171,200 |
| C₁ basin percentage | Approximately 3.31% | Approximately 3.2677666484% |
| C₇ basin percentage | Approximately 96.69% | Approximately 96.7322333516% |

The two studies investigate the same mathematical map but report different trajectory statistics.

The distinction is essential for accurate interpretation and comparison of computational records.

---

## 36. Computational Runtime and Hardware

The reported exhaustive audit was performed on a 2012 MacBook Pro.

| Computational property | Description |
|---|---|
| Hardware | MacBook Pro, 2012 |
| Arithmetic | 64-bit integer arithmetic |
| Computational approach | Exhaustive deterministic audit |
| Admissible starts | 666,666,667 |
| Recorded steps | 42,759,887,447 |
| Runtime | 527.834688 seconds |

The recorded runtime corresponds approximately to 8 minutes and 48 seconds.

The computational experiment demonstrates the practical feasibility of large-scale exhaustive investigation of this compressed arithmetic dynamical system.

---

## 37. Compilation and Reproducibility

The manuscript provides the following compilation command for the final C audit.

```bash
cc -O3 -std=c11 ternary_collatz.c -o ternary_collatz
```

The corresponding execution command is

```bash
./ternary_collatz
```

The principal C source file identified in the manuscript is

```text
ternary_collatz.c
```

Independent reproduction should verify:

- The exact admissible starting interval.
- The residue-dependent affine formulas.
- Complete removal of factors of 3.
- The cycle-detection convention.
- The trajectory-length counting convention.
- The peak-tracking convention.
- The arithmetic safety of intermediate calculations.
- The handling of unresolved trajectories.
- The aggregate counters and reported records.

The computational source is the authoritative reference for implementation-specific details.

---

## 38. Computational Archive and Result Summaries

According to the manuscript, the accompanying research materials include computational source code, numerical results, and supporting documentation.

The recorded quantities include:

- Admissible starting-value count.
- Basin counts and percentages.
- Unknown-case count.
- Total recorded steps.
- Mean recorded trajectory length.
- Maximum trajectory length.
- Starting value attaining the maximum length.
- Largest observed peak.
- Starting value attaining the largest peak.
- Iteration attaining the largest peak.
- Total removed factors of 3.
- Maximum additional valuation.
- Computational runtime.

The supplementary archive supports independent examination and reproduction of the reported finite verification.

---

## 39. Finite Computational Conclusion

The reported exhaustive audit establishes that every admissible positive starting integer not exceeding one billion enters one of the two observed cycles.

The finite domain is

```math
1\leq n\leq10^9,\qquad 3\nmid n
```

For every tested admissible starting integer, the reported conclusion is

$$
\exists j\geq0:T^j(n)\in C_1\cup C_7
$$

All 666,666,667 admissible starting values were classified.

The reported number of unknown cases is zero.

This is an exhaustive finite computational result, not a proof of unrestricted global convergence.

---

## 40. Two-Cycle Convergence Conjecture

The numerical evidence motivates the following conjecture:

Every admissible positive integer eventually enters either the two-cycle C₁ or the seven-cycle C₇.

Formally,

$$
\forall n\in D,\quad\exists j\geq0:T^j(n)\in C_1\cup C_7
$$

Under initial complete 3-adic normalization, the conjecture can also be formulated for every positive integer.

The conjecture would imply that:

- No additional positive periodic cycle exists.
- No admissible positive trajectory diverges to infinity.
- Every admissible positive trajectory is eventually periodic.
- Every terminal periodic orbit belongs to one of the two identified cycles.

The exhaustive computation through 10⁹ provides substantial finite evidence.

The global conjecture remains open.

---

## 41. Implications for Hypothetical Additional Cycles

The finite verification excludes any additional positive cycle containing an admissible integer within the tested interval.

Consequently, if an additional positive cycle exists, its minimum element must satisfy

$$
\min(C)\gt10^9
$$

Likewise, any trajectory that never enters either known cycle cannot subsequently enter the verified admissible interval.

These are direct consequences of the reported finite verification.

They do not establish the impossibility of additional cycles or divergent trajectories outside the tested range.

---

## 42. Outstanding Mathematical Problems

A complete proof of the Two-Cycle Convergence Conjecture would require resolving fundamental questions concerning the deterministic dynamics.

Principal open problems include:

- Controlling valuation frequencies along arbitrary integer trajectories.
- Establishing sufficient deterministic contraction.
- Understanding long expanding orbit segments.
- Excluding all additional positive periodic cycles.
- Excluding divergent trajectories.
- Establishing rigorous asymptotic basin properties.
- Determining whether the probabilistic contraction model can be transferred to deterministic integer dynamics.

The large observed trajectory peak illustrates why arguments based solely on short initial orbit segments are insufficient.

---

## 43. Relationship to the Earlier Ternary Map

The present map must be distinguished from the author's earlier ternary (4k ± 1)/3 map.

The earlier map uses

$$
T_0(k)=
\begin{cases}
k/3,&k\equiv0\pmod3,\\
(4k-1)/3,&k\equiv1\pmod3,\\
(4k+1)/3,&k\equiv2\pmod3.
\end{cases}
$$

The present map instead uses the positive-offset branches

$$
G(3p+1)=4p+2
$$

and

$$
G(3p+2)=4p+3
$$

followed by complete removal of factors of 3.

| Property | Earlier map | Present map |
|---|---|---|
| Mathematical designation | (4k ± 1)/3 | (4k + 1(2))/3 |
| Natural state space | Positive integers | Positive integers not divisible by 3 |
| Compression convention | Individual ternary steps | Complete 3-adic compression |
| Observed terminal structure | Fixed point 1 | Two cycles C₁ and C₇ |

The two systems have different defining rules and different terminal dynamics.

Their computational results must be maintained as separate research records.

Earlier related publication:

https://doi.org/10.5281/zenodo.22195651

---

## 44. Relationship to the Classical Collatz Problem

The present research belongs to the broader study of arithmetic dynamical systems inspired by the classical Collatz problem.

Shared structural features include:

- Residue-dependent arithmetic transformations.
- Alternating expansion and contraction.
- Prime-power compression.
- Large temporary trajectory growth.
- Periodic-orbit investigations.
- Computational convergence verification.
- Probabilistic models of arithmetic behavior.

Nevertheless, the present ternary map is a distinct mathematical system.

Its finite computational verification does not establish the classical Collatz conjecture.

---

## 45. Principal Research Contributions

The principal contributions of Version 1 include:

1. Introduction of a positive-offset ternary Collatz-type map.
2. Exact definition of the admissible compressed state space.
3. Complete removal of additional factors of 3.
4. Identification and exact verification of two periodic cycles.
5. Development of the geometric valuation model.
6. Derivation of the average logarithmic contraction heuristic.
7. Separate investigation of first-descent statistics through 10⁶.
8. Exhaustive classification of admissible starts through 10⁹.
9. Classification of all 666,666,667 admissible starting values.
10. Determination of the finite basin proportions.
11. Recording of more than 42.75 billion computational steps.
12. Determination of the maximum reported trajectory length.
13. Determination of the largest observed trajectory peak.
14. Recording of aggregate factor-of-3 statistics.
15. Formulation of the Two-Cycle Convergence Conjecture.
16. Provision of computational materials supporting reproducibility.

The supplementary identities in this README are direct mathematical consequences of the defining map or the stated valuation model.

They are distinguished from the original computational measurements.

---

## 46. Research Limitations

The present research does not establish:

- Unrestricted convergence of every positive integer.
- A complete classification of all possible positive cycles.
- Absence of divergent trajectories beyond the verified interval.
- A universal upper bound for trajectory lengths.
- A universal upper bound for trajectory peaks.
- Independence of successive 3-adic valuations along deterministic orbits.
- Exact unrestricted basin densities.
- A proof of the classical Collatz conjecture.

The analytical contraction model and the exhaustive finite computation provide complementary forms of evidence.

Neither should be interpreted beyond its established mathematical scope.

---

## 47. Research Materials and Archival Availability

The Version 1 research materials are organized around the following components:

- Original Version 1 research manuscript in PDF format.
- Original Zenodo computational archive.
- Revised LaTeX source.
- Comprehensive mathematical and computational documentation.

The original archival publication is available through the permanent DOI:

**https://doi.org/10.5281/zenodo.22279137**

The Zenodo publication remains the canonical archival reference for Version 1.

This GitHub directory provides structured access to the corresponding research materials and version-specific documentation.

---

## 48. Versioning and Historical Research Preservation

Version 1 documents the original introduction and computational investigation of the positive-offset ternary map through one billion.

Its mathematical definitions, numerical records, computational methodology, and theoretical framework are preserved as a distinct historical research version.

Subsequent versions may introduce:

- Extended computational verification.
- Refined arithmetic analysis.
- Improved computational implementations.
- Stronger theoretical results.
- Additional inverse-tree investigations.
- More detailed valuation and residue statistics.
- Corrections and mathematical clarifications.

Later developments should be consulted in their respective version-specific research directories.

They do not replace the historical computational results reported in this version.

---

## 49. Citation

If this research is used or referenced, please cite the original Version 1 publication.

Banazadeh, F. (2026). *A Ternary (4k + 1(2))/3 Collatz-Type Map with Two Attracting Cycles: Theoretical Analysis and Exhaustive Computational Verification up to 10⁹*. Version 1. Zenodo.

https://doi.org/10.5281/zenodo.22279137

### BibTeX

```bibtex
@misc{banazadeh2026ternarypositivev1,
  author    = {Banazadeh, Farhad},
  title     = {A Ternary (4k + 1(2))/3 Collatz-Type Map
               with Two Attracting Cycles:
               Theoretical Analysis and Exhaustive
               Computational Verification up to 10^9},
  year      = {2026},
  month     = sep,
  publisher = {Zenodo},
  version   = {1},
  doi       = {10.5281/zenodo.22279137},
  url       = {https://doi.org/10.5281/zenodo.22279137}
}
```

---

## 50. References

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

Zenodo.

https://doi.org/10.5281/zenodo.22279137

### Reference 4

Banazadeh, F. (2026).

Collatz and Collatz-Type Maps — Mathematical Research Repository.

Formerly organized under the repository name Sequence Computations.

https://github.com/FarhadBanazadeh/collatz-and-collatz-type-maps

---

## 51. Author and Research Profiles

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

## 52. Keywords

Number Theory · Collatz-Type Maps · Ternary Collatz Map · (4k + 1(2))/3 Map · Positive-Offset Arithmetic Dynamics · 3-Adic Compression · 3-Adic Valuation · Haar Measure · Geometric Distribution · Logarithmic Contraction · Arithmetic Dynamical Systems · Periodic Cycles · Attracting Cycles · Two-Cycle Convergence Conjecture · Basin Classification · First-Descent Time · Cycle-Entry Time · Trajectory Peaks · Modular Arithmetic · Residue Classes · Exhaustive Computational Verification · Computational Number Theory · Integer Iteration · Finite Verification · Reproducible Research

---

**Research version:** V1

**Publication date:** September 3, 2026

**Verification limit:** 1,000,000,000

**Admissible starting values:** 666,666,667

**Observed terminal cycles:** 2

**Unknown cases:** 0

**Global Two-Cycle Convergence Conjecture:** Open

**Author:** Farhad Banazadeh

**DOI:** 10.5281/zenodo.22279137
