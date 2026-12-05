# The Reduced (⌊6k/5⌋ + 1)/5 Collatz-Type Domain — V1

![Research](https://img.shields.io/badge/Research-Number%20Theory-blue)
![Verification](https://img.shields.io/badge/Verified-10%5E11-brightgreen)
![Arithmetic](https://img.shields.io/badge/Arithmetic-128--bit-orange)
![Attractor](https://img.shields.io/badge/Observed%20Attractor-Period%204-purple)
[![OEIS](https://img.shields.io/badge/OEIS-A401144-green)](https://oeis.org/A401144)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22856438.svg)](https://doi.org/10.5281/zenodo.22856438)

## Publication

**The Reduced (⌊6k/5⌋ + 1)/5 Collatz-Type Domain with One Observed Attractor up to 10¹¹**

### Complete 5-Adic Reduction, Residue Algebra, Critical Multiplicative Statistics, Cycle Constraints, and Exhaustive First-Descent Verification

- **Author:** Farhad Banazadeh
- **Affiliation:** Independent Researcher
- **Version:** V1
- **Publication date:** September 20, 2026
- **Research field:** Number Theory and Discrete Dynamical Systems
- **Zenodo DOI:** [10.5281/zenodo.22856438](https://doi.org/10.5281/zenodo.22856438)
- **Registered OEIS sequence:** [A401144](https://oeis.org/A401144)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)

---

## 1. Research Overview

This research investigates a floor-based Collatz-type dynamical system on the positive integers, combining an affine growth rule with complete removal of powers of 5.

The publication develops:

- Exact residue-dependent algebra.
- Complete 5-adic reduction.
- A closed post-transient state space.
- Deterministic growth and contraction properties.
- Exact inverse branches.
- Diophantine identities for periodic orbits.
- Exact natural-residue valuation distributions.
- Critical multiplicative statistics.
- Negative logarithmic drift.
- Exhaustive first-descent verification through 10¹¹.
- Historical stopping-time and trajectory records.
- Compact SHA-256 computational certificates.
- Reproducible computational methodology.

Every starting integer in the interval from 1 through 100 billion was computationally certified to enter the exact four-cycle

```math
1\to2\to3\to4\to1.
```

The unrestricted global convergence conjecture remains open.

## 2. Definition of the Dynamical Map

For every positive integer n, define

```math
G(n)=\left\lfloor\frac{6n}{5}\right\rfloor+1.
```

Let

```math
e(n)=\nu_5(G(n)),
```

where the 5-adic valuation denotes the exponent of the highest power of 5 dividing its argument.

The fully reduced map is

```math
\boxed{
T(n)=
\frac{\left\lfloor\frac{6n}{5}\right\rfloor+1}
{5^{\nu_5(\left\lfloor\frac{6n}{5}\right\rfloor+1)}}
}.
```

Each iteration consists of two operations:

1. Apply the floor-affine growth rule.
2. Remove every factor of 5 from the resulting integer.

A macro step means one complete application of T.

An elementary-step count includes one growth operation and each individual explicit division by 5.

Thus a macro step with valuation e contributes exactly

```math
1+e
```

elementary steps.

## 3. Equivalent Residue-Dependent Form

Write

```math
n=5q+r,\qquad 0\leq r\leq4.
```

Then

```math
G(n)=6q+r+1
=\frac{6n+5-r}{5}.
```

Define the residue-dependent constant

```math
c_r=5-r.
```

The corresponding constants are:

| Residue r modulo 5 | Affine constant |
| ---: | ---: |
| 0 | 5 |
| 1 | 4 |
| 2 | 3 |
| 3 | 2 |
| 4 | 1 |

With the full valuation exponent

```math
a(n)=\nu_5(6n+c_r)=1+e(n),
```

the map becomes

```math
T(n)=\frac{6n+c_r}{5^{a(n)}}.
```

This establishes an exact equivalence between the floor representation and the residue-dependent affine representation.

## 4. Closed Post-Transient State Space

After one iteration, every trajectory lies in the state space

```math
D=\lbrace m\in\mathbb{Z}_{\gt0}:
5\nmid m,\ 6\nmid m\rbrace.
```

In particular,

```math
T(D)\subseteq D.
```

Complete 5-adic reduction excludes multiples of 5.

The residue algebra modulo 6 simultaneously excludes multiples of 6.

Therefore, although the original map is defined on all positive integers, its long-term dynamics take place within a smaller invariant arithmetic domain.

## 5. Exact Four-Cycle and Absence of Fixed Points

The map has the exact periodic orbit

```math
C=(1,2,3,4).
```

Its trajectory is

```math
1\to2\to3\to4\to1.
```

The corresponding full valuation word is

```math
(1,1,1,2).
```

The publication proves that the map has no positive fixed point.

Indeed, a hypothetical fixed point x would satisfy

```math
(5^a-6)x=c,
```

where a is a positive integer and c belongs to the set of integers from 1 through 4.

No positive integer solution is possible.

Consequently, the observed attractor is a genuine period-four orbit rather than a fixed point.

## 6. Exact 5-Adic Residue Structure

A brake event occurs whenever

```math
e(n)\geq1.
```

The first brake classes are exactly

```math
n\equiv4,8,12,16,20\pmod{25}.
```

More generally, the publication establishes the exact natural-residue density law

```math
\boxed{
\Pr(e=k)=\frac{4}{5^{k+1}},
\qquad k\geq0.
}
```

The corresponding tail distribution is

```math
\Pr(e\geq k)=5^{-k}.
```

This law follows directly from the arithmetic of congruence classes modulo successive powers of 5.

It does not require independence between successive trajectory states.

## 7. Exact Valuation Statistics

The natural-residue distribution gives

```math
\mathbb{E}[e]=\frac14,
```

```math
\mathrm{Var}(e)=\frac5{16}.
```

The brake probability is

```math
\Pr(e\geq1)=\frac15.
```

The conditional expected number of explicit divisions at a brake is

```math
\mathbb{E}[e\mid e\geq1]=\frac54.
```

These identities provide an exact arithmetic foundation for the probabilistic interpretation of the map.

## 8. Deterministic Growth and Braking

Every non-brake step strictly increases the current state.

```math
e(n)=0\Longrightarrow T(n)\gt n.
```

More precisely,

```math
\frac65n\lt T(n)\leq\frac65n+1.
```

Every brake step strictly decreases the current state.

```math
e(n)\geq1\Longrightarrow T(n)\lt n.
```

A sequence of r consecutive non-brake steps satisfies

```math
\left(\frac65\right)^r n
\lt
T^r(n)
\leq
\left(\frac65\right)^r(n+5)-5.
```

The trajectories therefore consist of increasing runs interrupted by downward jumps.

This deterministic structure permits exceptionally large excursions before a first descent below the original starting value.

## 9. Exact Inverse Branches

For an admissible output y and full denominator exponent a, a possible predecessor satisfies

```math
5^a y=6x+c.
```

Hence

```math
x=\frac{5^a y-c}{6}.
```

For predecessors not divisible by 5, the admissible affine constants belong to the set of integers from 1 through 4.

The residue condition is

```math
c\equiv5^a y\pmod6.
```

Since

```math
5^a\equiv(-1)^a\pmod6,
```

the residue admissibility depends on the parity of a.

| y modulo 6 | Even exponent a | Odd exponent a |
| ---: | ---: | ---: |
| 1 | c = 1 | None |
| 2 | c = 2 | c = 4 |
| 3 | c = 3 | c = 3 |
| 4 | c = 4 | c = 2 |
| 5 | None | c = 1 |

To retain only predecessors inside the closed state space D, the resulting positive integer x must also satisfy the defining conditions of D.

These inverse relations describe the predecessor structure of the observed four-cycle.

## 10. Exact Diophantine Cycle Identity

Consider a hypothetical periodic orbit of length L satisfying

```math
5^{a_i}x_{i+1}=6x_i+c_i.
```

Define

```math
A_j=\sum_{i=0}^{j-1}a_i,
\qquad A_0=0,
\qquad A=A_L.
```

The publication derives the exact cycle identity

```math
\boxed{
(5^A-6^L)x_0
=
\sum_{j=0}^{L-1}
6^{L-1-j}c_j5^{A_j}.
}
```

Every term on the right-hand side is positive.

Therefore every periodic orbit necessarily satisfies

```math
5^A\gt6^L.
```

Equivalently,

```math
\frac{A}{L}\gt\log_5 6
\approx1.113282752559.
```

For the observed four-cycle,

```math
A=5,\qquad L=4,
```

and

```math
5^5-6^4=1829.
```

The corresponding cycle identity is satisfied exactly.

## 11. Exact Logarithmic Cycle Balance

For any periodic orbit, the mean full valuation satisfies

```math
\frac1L\sum_{i=0}^{L-1}a_i
=
\log_5 6+
\frac1{L\log5}
\sum_{i=0}^{L-1}
\log\left(1+\frac{c_i}{6x_i}\right).
```

The correction term is strictly positive.

For a hypothetical cycle whose states are all large, its average valuation must therefore be close to

```math
\log_5 6\approx1.113282752559.
```

By comparison, the natural-residue mean full valuation is

```math
\mathbb{E}[a]=\frac54.
```

The difference is approximately

```math
0.136717247441.
```

This provides a quantitative constraint on the valuation profile required by a hypothetical large periodic orbit.

It does not by itself exclude all such cycles.

## 12. Critical Multiplicative Model

For large states, the approximate multiplicative factor is

```math
M_e=\frac6{5^{e+1}}.
```

Under the natural-residue distribution, its moment function is

```math
\boxed{
\mathbb{E}[M_e^s]
=
\frac{4\cdot6^s}{5^{s+1}-1},
\qquad s\gt-1.
}
```

The first arithmetic moment is exactly critical:

```math
\boxed{\mathbb{E}[M_e]=1.}
```

However, the mean logarithmic multiplier is strictly negative:

```math
\boxed{
\mathbb{E}[\log M_e]
=
\log6-\frac54\log5
\approx-0.220037921315.
}
```

The geometric typical multiplier is approximately

```math
0.802488365972.
```

Furthermore,

```math
\mathbb{E}[M_e^2]=\frac{144}{124}\gt1.
```

The combination of a critical arithmetic mean, negative logarithmic drift, and expanding higher moments provides a model-based explanation for the coexistence of typical descent and rare extreme excursions.

Independence or sufficient mixing between successive orbit states is a heuristic assumption, not an established global property.

## 13. First-Descent Stopping Time

For every starting integer n at least 2, define

```math
\tau(n)=
\min\lbrace j\geq1:T^j(n)\lt n\rbrace.
```

The first-descent time measures the number of reduced iterations required to reach a value strictly below the initial state.

It is not the total number of iterations required to enter the observed cycle.

The computational convention is

```math
\tau(1)=0.
```

This convention is used because 1 is already part of the target cycle.

## 14. Finite First-Descent Induction Theorem

Suppose every starting integer in the interval from 2 through N has a finite first-descent time.

Strong induction then establishes that every starting integer from 1 through N eventually enters

```math
1\to2\to3\to4\to1.
```

Indeed, every certified start reaches a smaller positive integer, whose trajectory is already covered by the induction hypothesis.

A corresponding finite cycle-exclusion result follows:

No periodic orbit other than the displayed four-cycle can have a minimum state at most N when the first-descent hypothesis holds throughout the interval.

## 15. Exhaustive Computational Verification Through 10¹¹

The completed production scan covered every integer satisfying

```math
1\leq n\leq10^{11}.
```

No residue classes or positive starting values were omitted.

For every starting value from 2 through 100 billion, a strict first descent was found.

Consequently, the finite induction theorem establishes entry into the exact four-cycle for every starting integer in the complete verified interval.

### Principal computational results

| Quantity | Result |
| --- | ---: |
| Upper verification bound | 100,000,000,000 |
| Starting values covered | 100,000,000,000 |
| Contiguous computational chunks | 4,000 |
| Starting values per chunk | 25,000,000 |
| Worker threads | 4 |
| Arithmetic precision | Unsigned 128-bit |
| Coverage gaps | 0 |
| Triggered overflow guards | 0 |
| Total reduced macro steps | 618,073,627,485 |
| Total elementary steps | 772,591,920,353 |
| Total explicit divisions by 5 | 154,518,292,868 |
| Total brake events | 123,614,478,358 |
| Maximum first-descent time | 422 |
| Maximum elementary-step count | 470 |
| Maximum observed extra valuation | 16 |
| Mean first-descent time | 6.18073627485 |
| Mean elementary-step count | 7.72591920353 |

The result is an exhaustive finite computational verification, not a statistical sampling experiment.

## 16. Longest First-Descent Trajectory

The longest first-descent trajectory begins at

```math
n=55,335,461,598.
```

Its first-descent stopping time is

```math
\tau(n)=422.
```

The first lower value is

```math
T^{422}(n)=40,450,990,568.
```

Additional trajectory statistics:

| Quantity | Result |
| --- | ---: |
| Reduced iterations | 422 |
| Explicit divisions by 5 | 48 |
| Elementary steps | 470 |
| Pre-descent peak | 2,929,710,734,019,662 |
| Peak reached at macro step | 298 |
| Largest extra valuation on this trajectory | 2 |

The exceptional duration arises from the arrangement of many modest brakes rather than a single exceptionally deep reduction.

## 17. Largest Pre-Descent Peak

The largest state encountered during the entire production scan was

```text
8,669,800,813,122,806,007,604
```

It originated from the starting integer

```text
37,266,730,278
```

| Quantity | Result |
| --- | ---: |
| Peak reached at macro step | 223 |
| First-descent time | 350 |
| First lower value | 21,181,525,426 |
| Peak-to-start ratio | Approximately 2.32642 × 10^11 |
| Peak relative to unsigned 64-bit maximum | Approximately 469.991 times |

This record demonstrates why unsigned 128-bit arithmetic was necessary for the exhaustive computation.

## 18. Deepest Observed 5-Adic Brake

The maximum observed extra valuation was

```math
e_{\max}=16.
```

The corresponding starting value was

```text
88,717,666,380
```

After eight reduced growth steps, the trajectory reaches

```text
381,469,726,562
```

The next growth operation gives

```math
G(381469726562)
=
457763671875
=
3\cdot5^{16}.
```

Complete removal of the sixteen factors of 5 produces

```math
381469726562\to3.
```

Only one event with extra valuation 16 was observed during the entire production scan.

## 19. Empirical First-Descent Distribution

The exhaustive computation provides exact aggregate histograms for both reduced and elementary stopping times.

| Percentile | Macro steps | Elementary steps |
| ---: | ---: | ---: |
| 50% | 4 | 5 |
| 75% | 7 | 8 |
| 90% | 14 | 17 |
| 95% | 22 | 25 |
| 99% | 42 | 47 |
| 99.9% | 81 | 91 |
| 99.99% | 126 | 141 |
| 99.999% | 174 | 194 |
| 99.9999% | 223 | 250 |

Selected first-descent upper-tail counts are:

| First-descent threshold | Number of starting values |
| ---: | ---: |
| 10 | 16,106,127,360 |
| 20 | 5,822,255,578 |
| 50 | 634,350,639 |
| 100 | 37,317,848 |
| 150 | 2,983,825 |
| 200 | 297,257 |
| 250 | 29,954 |
| 300 | 3,238 |
| 350 | 353 |
| 400 | 33 |

The complete scan contains 22 strict historical first-descent records.

## 20. Observed Versus Exact Residue Statistics

The production computation pooled more than 618 billion reduced iterations.

The observed valuation statistics agree closely with the exact one-step natural-residue predictions.

| Statistic | Exact residue prediction | Observed value |
| --- | ---: | ---: |
| Brake-event probability | 0.2 | 0.199999600146343 |
| Explicit divisions per reduced step | 0.25 | 0.249999815550697 |
| Explicit divisions per brake event | 1.25 | 1.250001576842 |

These comparisons are descriptive.

The pooled deterministic trajectory states are correlated and are not treated as independent random samples.

---

## 21. Registered OEIS Sequence — A401144

The integer sequence directly associated with this dynamical domain is registered in the On-Line Encyclopedia of Integer Sequences (OEIS).

**OEIS identifier:** [A401144](https://oeis.org/A401144)

**Author:** Farhad Banazadeh

**Registration date:** October 16, 2026

**Status:** Approved

A401144 counts the number of reduced iterations, starting at n, until a value occurs that has already appeared earlier in the same trajectory.

If no value ever repeats, the sequence value is defined to be -1.

Formally,

```math
a(n)=
\min\lbrace j\geq1:
T^j(n)=T^i(n)
\text{ for some }0\leq i\lt j\rbrace.
```

For an eventually periodic trajectory with preperiod length mu and cycle length lambda,

```math
a(n)=\mu+\lambda.
```

For trajectories entering the observed four-cycle,

```math
a(n)=\mu+4.
```

### Initial terms

```text
4, 4, 4, 4, 18, 6, 17, 5, 16, 7,
15, 5, 6, 14, 10, 5, 13, 9, 9, 5,
12, 8, 8, 19, 65, 11, 7, 7, 18, 18,
64, 10, 6, 6, 72, 14, 17, 63, 9, 10
```

### Official OEIS resources

- [Sequence A401144](https://oeis.org/A401144)
- [B-file: 10,000 terms](https://oeis.org/A401144/b401144.txt)
- [Sequence graph](https://oeis.org/A401144/graph)
- [Sequence history](https://oeis.org/history?seq=A401144)
- [Internal format](https://oeis.org/A401144/internal)

The OEIS entry directly references this publication as its accompanying mathematical research.

## 22. Relationship Between A401144 and the Publication

The registered sequence and the publication investigate exactly the same fully reduced dynamical map.

However, their principal stopping-time statistics are distinct.

| Statistic | Publication | OEIS A401144 |
| --- | --- | --- |
| Starting domain | Positive integers | Positive integers |
| Dynamical map | Identical | Identical |
| Complete 5-adic reduction | Yes | Yes |
| Stopping condition | First strict descent below the start | First repeated trajectory value |
| Elementary-step counting | Separately recorded | Not used |
| Starting value 1 | 0 by convention | 4 |

For example, starting at 5 gives the trajectory

```text
5 → 7 → 9 → 11 → 14 → 17 → 21 → 26
  → 32 → 39 → 47 → 57 → 69 → 83
  → 4 → 1 → 2 → 3 → 4
```

The first strict descent occurs after 14 reduced iterations.

Therefore,

```math
\tau(5)=14.
```

The first repeated value occurs after 18 reduced iterations.

Therefore,

```math
a(5)=18.
```

The paper's exhaustive finite convergence result guarantees that A401144 has a finite first-repeat value for every starting integer within the verified range through 10¹¹.

The production scan measures first descent rather than directly enumerating all first-repeat stopping times.

## 23. Python Reference Implementation

The following implementation provides the exact reduced map, the first-descent statistic, and the first-repeat statistic associated with OEIS A401144.

```python
def T(n):
    """One fully reduced macro step."""
    if n < 1:
        raise ValueError("n must be a positive integer")

    y = 6 * n // 5 + 1

    while y % 5 == 0:
        y //= 5

    return y


def first_descent(n):
    """Number of reduced steps until the first strict descent."""
    if n < 1:
        raise ValueError("n must be a positive integer")

    if n == 1:
        return 0

    x = n
    steps = 0

    while x >= n:
        x = T(x)
        steps += 1

    return steps


def a401144(n):
    """Number of reduced steps until the first repeated value."""
    if n < 1:
        raise ValueError("n must be a positive integer")

    x = n
    seen = set()

    while x not in seen:
        seen.add(x)
        x = T(x)

    return len(seen)


print([a401144(n) for n in range(1, 21)])
```

These reference algorithms assume termination for the requested starting value.

They do not decide whether an arbitrary unverified trajectory diverges.

## 24. Computational Certificate Architecture

The exhaustive production run uses a compact reproducibility architecture instead of retaining a raw 100-billion-entry trajectory array.

The complete interval was partitioned into 4,000 contiguous chunks.

Each chunk contains:

- Exact starting and ending values.
- Number of inputs covered.
- Solved-count statistics.
- Stopping-time histograms.
- Valuation histograms.
- Local historical record staircases.
- SHA-256 digest of the canonical binary result stream.

The canonical per-input record contains:

```text
n             : u64
tau           : u32
elementary    : u32
lower         : u64
max_v5        : u32
divisions     : u64
brake_events  : u64
peak          : u128
```

Records are serialized in little-endian order with the documented format tag and chunk metadata.

Independent implementations can regenerate individual chunks and compare their canonical SHA-256 digests against the published manifest.

## 25. Arithmetic Safety and Preliminary Validation

The production implementation uses C++ unsigned 128-bit arithmetic for evolving states, intermediate products, and trajectory peaks.

Before evaluating the affine growth expression, the implementation checks the appropriate overflow guard

```math
x\leq\frac{2^{128}-1-5}{6}.
```

No overflow guard was triggered in the completed production scan.

Before the full computation, a one-million-input test was independently checked using Python in four blocks of 250,000 starting values.

The compact-certificate implementation also reproduced the statistics of the earlier raw first-descent engine on the same test range.

## 26. Computational Reproducibility

The accompanying research archive includes the following essential components:

| File or directory | Purpose |
| --- | --- |
| `firstlower_certificate.cpp` | Production 128-bit scanner |
| `aggregate_certificate.py` | Deterministic certificate aggregation |
| `certificate_chunks/` | 4,000 production JSON chunk certificates |
| `results/summary.json` | Final aggregate statistics |
| `results/manifest.csv` | Chunk digests and JSON SHA-256 checksums |
| Historical record CSV files | Extremal trajectory records |
| Histogram CSV files | Exact empirical distributions |
| Production terminal log | Computational execution record |
| LaTeX source | Mathematical manuscript source |

The documented production regeneration commands are:

```bash
clang++ -O3 -std=c++17 -pthread \
  firstlower_certificate.cpp \
  -o firstlower_certificate
```

```bash
./firstlower_certificate \
  --begin 1 \
  --end 100000000000 \
  --chunk 25000000 \
  --threads 4 \
  --out certificate_1e11
```

```bash
python3 aggregate_certificate.py certificate_1e11 \
  --out zenodo_certificate_1e11
```

The resulting canonical chunk digests can be compared with the original published manifest.

A complete regeneration requires substantial computational resources.

## 27. Research Files and Archival Record

This article directory is intended to preserve:

- The original published PDF manuscript.
- The revised LaTeX source.
- The original Zenodo computational archive.

The computational archive preserves the production programs, exact numerical data, certificates, results, and reproducibility materials.

The published Zenodo record remains the authoritative DOI-linked scholarly reference.

## 28. Mathematical Status and Open Conjecture

The global convergence conjecture for this dynamical domain is

```math
\boxed{
\forall n\in\mathbb{Z}_{\gt0},
\quad
\exists j\geq0:T^j(n)=1.
}
```

The current research establishes the following:

| Result | Status |
| --- | --- |
| Exact residue algebra | Proved |
| Closed post-transient state space | Proved |
| Existence of the four-cycle | Proved |
| Absence of positive fixed points | Proved |
| Exact valuation-density law | Proved |
| Deterministic growth and braking | Proved |
| Diophantine cycle identity | Proved |
| Finite first-descent induction theorem | Proved |
| Convergence for all starts through 10¹¹ | Exhaustively verified |
| Other cycles with minimum state at most 10¹¹ | Excluded by finite verification |
| Critical multiplicative interpretation | Model-based |
| Global convergence for all positive integers | Open |
| Absolute uniqueness of the four-cycle | Open |

The publication maintains a strict distinction between exact mathematical results, finite computational results, and probabilistic interpretations.

No unrestricted proof of global convergence is claimed.

## 29. Citation

Banazadeh, Farhad (2026). *The Reduced (⌊6k/5⌋ + 1)/5 Collatz-Type Domain with One Observed Attractor up to 10¹¹: Complete 5-Adic Reduction, Residue Algebra, Critical Multiplicative Statistics, Cycle Constraints, and Exhaustive First-Descent Verification*. Version 1. Zenodo.

DOI: [10.5281/zenodo.22856438](https://doi.org/10.5281/zenodo.22856438)

### BibTeX

```bibtex
@misc{Banazadeh2026ReducedFloor6k5Plus1,
  author = {Banazadeh, Farhad},
  title = {The Reduced Floor-Based (6k/5 + 1)/5
           Collatz-Type Domain with One Observed
           Attractor up to 10^11},
  year = {2026},
  month = {September},
  publisher = {Zenodo},
  version = {1},
  doi = {10.5281/zenodo.22856438},
  url = {https://doi.org/10.5281/zenodo.22856438}
}
```

### OEIS Citation

Banazadeh, Farhad (2026). *OEIS A401144: Number of steps until the first repeated value under the fully reduced floor-based 6k/5 Collatz-type map.*

The On-Line Encyclopedia of Integer Sequences.

https://oeis.org/A401144

## 30. Researcher Profiles

- **Author:** Farhad Banazadeh
- **ORCID:** https://orcid.org/0009-0004-7023-0298
- **GitHub:** https://github.com/FarhadBanazadeh
- **DataCite Commons:** https://commons.datacite.org/orcid.org/0009-0004-7023-0298
- **OEIS:** https://oeis.org/wiki/User:Farhad_Banazadeh

## 31. Keywords

Collatz-type maps, generalized Collatz dynamics, integer sequences, OEIS A401144, floor-affine maps, 5-adic valuation, residue algebra, discrete dynamical systems, first descent, first repetition, periodic orbits, Diophantine cycle identities, critical multiplicative processes, computational number theory, exhaustive verification, 128-bit arithmetic, SHA-256 certificates, reproducible research.

---

**Original mathematical research and computational implementation by Farhad Banazadeh.**

**Exact arithmetic • Exhaustive finite verification • Registered OEIS sequence • Computational reproducibility**
