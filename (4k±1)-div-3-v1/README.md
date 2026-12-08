# A Ternary (4k ± 1)/3 Collatz-Type Map

## Definition, Heuristic Analysis, Independent Rediscovery, and Computational Verification up to 10⁹ with Subsequent Extension to 10¹¹

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22195652.svg)](https://doi.org/10.5281/zenodo.22195652)
[![OEIS](https://img.shields.io/badge/OEIS-A185023-blue)](https://oeis.org/A185023)
[![Former OEIS Registration](https://img.shields.io/badge/Former%20OEIS%20Registration-A399797-orange)](https://oeis.org/wiki/Deleted_sequences#September_2026)
[![Independent Rediscovery](https://img.shields.io/badge/Independent%20Rediscovery-2026-purple)](https://github.com/FarhadBanazadeh/sequence-computations)
[![OEIS Contributor](https://img.shields.io/badge/OEIS%20Contributor-Farhad%20Banazadeh-blue)](https://oeis.org/wiki/User:Farhad_Banazadeh)
[![Original Verification](https://img.shields.io/badge/Original%20Verification-10%5E9-brightgreen)](https://doi.org/10.5281/zenodo.22195652)
[![Extended Verification](https://img.shields.io/badge/Extended%20Verification-10%5E11-brightgreen)](https://doi.org/10.5281/zenodo.22685074)
[![Arithmetic](https://img.shields.io/badge/Extended%20Computation-128--Bit-blue)](https://doi.org/10.5281/zenodo.22685074)
[![Observed Attractor](https://img.shields.io/badge/Observed%20Attractor-1-brightgreen)](https://doi.org/10.5281/zenodo.22195652)
[![Scaled Family](https://img.shields.io/badge/Scaled%20Family-4%5Er-purple)](https://doi.org/10.5281/zenodo.22228200)
[![Global Convergence](https://img.shields.io/badge/Global%20Convergence-Open-orange)](https://doi.org/10.5281/zenodo.22195652)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-black?logo=github)](https://github.com/FarhadBanazadeh)

---

## Research Metadata

| Field | Information |
|---|---|
| Research author | Farhad Banazadeh |
| Research status | Independent mathematical research |
| Manuscript date | August 30, 2026 |
| Research article | A Ternary (4k ± 1)/3 Collatz-Type Map |
| Original subtitle | Definition, Heuristic Analysis, and Computational Verification up to 10⁹ |
| Article DOI | [10.5281/zenodo.22195652](https://doi.org/10.5281/zenodo.22195652) |
| Zenodo record | [22195652](https://zenodo.org/records/22195652) |
| Extended computational article | [10.5281/zenodo.22685074](https://doi.org/10.5281/zenodo.22685074) |
| Related scaled-family article | [10.5281/zenodo.22228200](https://doi.org/10.5281/zenodo.22228200) |
| Associated OEIS sequence | [A185023](https://oeis.org/A185023) |
| Original OEIS author | Michel Lagneau |
| Original OEIS registration | February 4, 2012 |
| Independent rediscovery | Farhad Banazadeh, 2026 |
| Former independent OEIS submission | A399797 |
| Official OEIS contribution date | September 15, 2026 |
| Recorded duplicate removal | September 30, 2026 |
| OEIS editorial documentation | [September 2026 deleted sequences](https://oeis.org/wiki/Deleted_sequences#September_2026) |
| Arithmetic domain | All positive integers |
| Number of arithmetic branches | 3 |
| Fundamental modulus | 3 |
| Affine multiplier | 4 |
| Original computational boundary | 10⁹ |
| Original verified starting values | 1,000,000,000 |
| Extended computational boundary | 10¹¹ |
| Extended verified starting values | 100,000,000,000 |
| Extended arithmetic precision | 128-bit |
| Observed attractor | 1 |
| Unique positive fixed point | 1 |
| Original maximum stopping time | 540 |
| Original maximum intermediate value | 193,592,042,138,992,737 |
| Original computational runtime | 1,608.3 seconds |
| Original computational platform | 2012 MacBook Pro |
| Original computational workers | 4 |
| Original computational implementation | Numba-JIT |
| Global reaching conjecture | Open |
| ORCID | [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298) |
| Email | [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com) |
| GitHub | [FarhadBanazadeh](https://github.com/FarhadBanazadeh) |
| Research repository | [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations) |

---

## 1. Research Overview

This repository presents a mathematical and computational investigation of a ternary Collatz-type arithmetic dynamical system based on multiplication by four, division by three, and residue-dependent additive corrections.

The map is defined on the complete domain of positive integers.

Unlike the classical Collatz transformation, which is primarily organized around parity and division by two, the present arithmetic system uses three residue classes modulo three.

The transformation contains:

- One division branch.
- One negative affine branch.
- One positive affine branch.

The arithmetic map is associated with the stopping-time sequence [OEIS A185023](https://oeis.org/A185023).

The present investigation includes:

- Exact arithmetic definition.
- Proof of arithmetic closure.
- Fixed-point analysis.
- Stopping-time analysis.
- Maximum intermediate-value analysis.
- Residue-class statistics.
- Probabilistic logarithmic contraction.
- Exhaustive finite computational verification.
- Detailed record trajectories.
- Computational reproducibility.
- Independent rediscovery and historical OEIS attribution.
- Subsequent extension of the computational boundary.
- Connection with an infinite family of scaled arithmetic domains.

The original computational investigation reported verification of every positive starting value through

$$
10^9
$$

A subsequent extended computational publication reports verification through

$$
10^{11}
$$

Every starting value in the reported verified ranges reaches the fixed point

$$
\boxed{1}
$$

The universal convergence conjecture remains open.

---

## 2. Historical Attribution, Independent Rediscovery, and OEIS Registration History

### 2.1. Original Historical OEIS Registration

The currently approved OEIS sequence associated with the arithmetic map investigated in this repository is

**[A185023](https://oeis.org/A185023).**

The original sequence was registered by

**[Michel Lagneau](https://oeis.org/wiki/User:Michel_Lagneau)**

on February 4, 2012.

The historical priority of this original OEIS registration is fully acknowledged.

The research author of the present repository, Farhad Banazadeh, does not claim original authorship of OEIS sequence A185023.

However, original historical registration and independent mathematical rediscovery are distinct scientific concepts.

The present research has its own independent mathematical and computational development history.

### 2.2. Independent Mathematical Origin of the Present Research

According to the research author's account, the arithmetic domain investigated in this repository was independently conceived, formulated, constructed, implemented, and computationally studied without prior knowledge of the existence of OEIS A185023.

The mathematical idea and the development of the arithmetic transformation were not derived from the work of Michel Lagneau.

At the time of the independent construction, the research author was unaware that an equivalent arithmetic system and stopping-time sequence had already been registered in OEIS in 2012.

The independent investigation involved:

- Construction of the residue-dependent arithmetic map.
- Mathematical examination of its three branches.
- Generation of integer trajectories.
- Construction of the associated stopping-time sequence.
- Development of independent computational implementations.
- Exhaustive finite computational verification.
- Investigation of maximum stopping times.
- Investigation of maximum intermediate values.
- Construction of an infinite family of scaled arithmetic domains.
- Proof of exact algebraic conjugacy.
- Development of the corresponding global convergence conjecture.

The earlier OEIS entry was identified only during the subsequent editorial process.

Accordingly, the research presented here is described as an independent rediscovery followed by mathematical, structural, and computational development.

This independent origin is compatible with full acknowledgment of the historical priority of the earlier registration.

### 2.3. Initial Independent OEIS Submission Under A399797

The independently generated stopping-time sequence was submitted to OEIS under the identifier

**A399797 — Farhad Banazadeh.**

According to the author's retained editorial correspondence, the submission was initially accepted and published by OEIS in September 2026.

The research author received an official publication notification from

[Sean A. Irvine](https://oeis.org/wiki/User:Sean_A._Irvine),

an OEIS Editor-in-Chief.

At the time of this independent submission, the research author had not been aware of the previously existing sequence A185023.

The initial submission and reported publication under A399797 form part of the historical provenance of the present research.

The former identifier is preserved in this repository for historical documentation.

It is not represented as a currently active independent OEIS entry.

### 2.4. Subsequent Editorial Identification of the Earlier Sequence

According to the research author's account, less than two days after the initial publication notification, a subsequent editorial communication was received from OEIS.

The communication explained that the independently submitted sequence corresponded to a previously registered sequence.

The earlier sequence was

[A185023](https://oeis.org/A185023),

originally registered by Michel Lagneau on February 4, 2012.

The relevant contributions were subsequently incorporated into the existing OEIS entry.

The former identifier A399797 was removed as a duplicate.

The editorial decision concerned the mathematical equivalence of the two integer sequences and the consolidation of their database records.

It does not establish that the independently developed research was derived from the earlier entry.

Nor does the removal of the duplicate identifier invalidate the subsequent mathematical research, computational investigations, or structural theorems.

### 2.5. Official OEIS Documentary Record

The historical relationship between A399797 and A185023 is documented in the official OEIS deleted-sequences register.

**Official archival source:**

[OEIS Deleted Sequences — September 2026](https://oeis.org/wiki/Deleted_sequences#September_2026)

The relevant editorial record identifies the following information:

| Field | Official archival information |
|---|---|
| Former identifier | A399797 |
| Associated researcher | Farhad Banazadeh |
| Retained sequence | A185023 |
| Editorial classification | Duplicate |
| Recorded by | Alois P. Heinz |
| Recorded date | September 30, 2026 |
| Recorded time | 14:53 EDT |

The public archival record explicitly connects the former independent submission with the retained sequence A185023.

The recorded duplicate-removal date is distinct from the September 15, 2026 date attached to the research author's contributions within A185023.

### 2.6. Chronological Research History

| Date | Event | Attribution |
|---|---|---|
| February 4, 2012 | Original OEIS registration of A185023 | Michel Lagneau |
| February 6, 2012 | Comment relating the map to the classical Collatz problem | T. D. Noe |
| July 20, 2013 | Mathematica implementation | Harvey P. Dale |
| 2026 | Independent mathematical rediscovery | Farhad Banazadeh |
| 2026 | Original exhaustive computation through 10⁹ | Farhad Banazadeh |
| August 30, 2026 | Date of the present base-map manuscript | Farhad Banazadeh |
| September 1, 2026 | Date of the related scaled-family manuscript | Farhad Banazadeh |
| September 2026 | Independent OEIS submission and reported initial publication under A399797 | Farhad Banazadeh |
| September 15, 2026 | Officially attributed contributions within A185023 | Farhad Banazadeh |
| September 30, 2026 | Recorded removal of A399797 as a duplicate of A185023 | Alois P. Heinz |
| September 30, 2026 | Additional Maple implementation | Alois P. Heinz |

The initial publication and subsequent editorial correspondence are described according to the author's account and retained correspondence.

The original sequence attribution, contribution dates, and duplicate-removal record are documented in the corresponding OEIS materials.

### 2.7. Current Scientific Attribution

| Scientific role | Attribution |
|---|---|
| Original OEIS sequence authorship | Michel Lagneau |
| Original historical registration | February 4, 2012 |
| Independent rediscovery in 2026 | Farhad Banazadeh |
| Former independent submission A399797 | Farhad Banazadeh |
| Original exhaustive computation through 10⁹ | Farhad Banazadeh |
| Extended exhaustive computation through 10¹¹ | Farhad Banazadeh |
| Contributed stopping-time recurrences | Farhad Banazadeh |
| Contributed C implementation | Farhad Banazadeh |
| Present base-map article | Farhad Banazadeh |
| Related scaled-family article | Farhad Banazadeh |
| Exact conjugacy analysis | Farhad Banazadeh |
| Current approved OEIS identifier | A185023 |

The scientific role of the research author is therefore described as:

**Independent Rediscoverer, Mathematical Researcher, Computational Investigator, Research Author, and OEIS Contributor.**

### 2.8. Scientific Significance of Independent Rediscovery

Independent rediscovery occurs when separate mathematical investigations arrive at equivalent structures without prior knowledge of one another.

Historical priority remains with the earlier documented work.

Nevertheless, independent reconstruction, new mathematical results, computational extensions, and reproducibility materials constitute distinct research contributions.

The existence of an earlier sequence registration does not, by itself, establish that a subsequent researcher obtained the mathematical construction from that registration.

The present research is evaluated through its independently documented mathematical analysis, computational investigations, structural theorems, and officially attributed OEIS contributions.

No claim is made concerning absolute historical priority for every related mathematical construction in the broader literature.

### 2.9. Historical and Editorial Sources

- [Current approved OEIS sequence A185023](https://oeis.org/A185023)
- [A185023 revision history](https://oeis.org/history?seq=A185023)
- [A185023 internal format](https://oeis.org/A185023/internal)
- [Former identifier A399797](https://oeis.org/A399797)
- [Official OEIS deleted-sequences register](https://oeis.org/wiki/Deleted_sequences#September_2026)
- [Farhad Banazadeh — OEIS profile](https://oeis.org/wiki/User:Farhad_Banazadeh)
- [Michel Lagneau — OEIS profile](https://oeis.org/wiki/User:Michel_Lagneau)
- [Sean A. Irvine — OEIS profile](https://oeis.org/wiki/User:Sean_A._Irvine)
- [Alois P. Heinz — OEIS profile](https://oeis.org/wiki/User:Alois_P._Heinz)

---

## 3. Definition of the Arithmetic Domain

Let the positive integers be denoted by

$$
\mathbb{N}^{+}=\{1,2,3,\ldots\}
$$

The arithmetic domain is

$$
\boxed{D=\mathbb{N}^{+}}
$$

Every positive integer is admissible.

The domain is not restricted to odd integers, prime numbers, or integers coprime to three.

Every positive integer belongs to exactly one of the following residue classes:

$$
k\equiv0\pmod3
$$

$$
k\equiv1\pmod3
$$

$$
k\equiv2\pmod3
$$

These three residue classes determine the complete arithmetic branch structure.

---

## 4. Definition of the Ternary Arithmetic Map

Define

$$
T:\mathbb{N}^{+}\to\mathbb{N}^{+}
$$

by the following three branches.

### Division branch

$$
T(k)=\frac{k}{3}
$$

when

$$
k\equiv0\pmod3
$$

### Negative affine branch

$$
T(k)=\frac{4k-1}{3}
$$

when

$$
k\equiv1\pmod3
$$

### Positive affine branch

$$
T(k)=\frac{4k+1}{3}
$$

when

$$
k\equiv2\pmod3
$$

The complete map is summarized below.

| Residue modulo 3 | Arithmetic transformation | Branch classification |
|---:|---|---|
| 0 | k / 3 | Division |
| 1 | (4k - 1) / 3 | Negative affine |
| 2 | (4k + 1) / 3 | Positive affine |

Every application of one branch counts as one elementary iteration.

Consecutive divisions by three are counted separately.

---

## 5. Arithmetic Well-Definedness

The fundamental modular identity is

$$
4\equiv1\pmod3
$$

For the division branch,

$$
k\equiv0\pmod3
$$

immediately implies that the quotient is an integer.

For the negative affine branch,

$$
4k-1\equiv k-1\equiv0\pmod3
$$

For the positive affine branch,

$$
4k+1\equiv k+1\equiv0\pmod3
$$

Therefore, every selected numerator is divisible by three.

Furthermore, the resulting quotient is positive for every admissible positive input.

Consequently,

$$
\boxed{T(k)\in\mathbb{N}^{+}}
$$

for every positive integer k.

---

## 6. Proof of Arithmetic Closure

The map satisfies

$$
T(\mathbb{N}^{+})\subseteq\mathbb{N}^{+}
$$

Since every output is again a positive integer, the transformation can be iterated indefinitely.

For every nonnegative integer j,

$$
\boxed{T^j(k)\in\mathbb{N}^{+}}
$$

This establishes exact arithmetic closure.

No trajectory can leave the positive-integer domain.

Arithmetic closure does not imply that every trajectory reaches one.

---

## 7. Quotient-Based Representation

Every positive integer has one of the forms

$$
k=3m
$$

$$
k=3m+1
$$

$$
k=3m+2
$$

Substitution gives

$$
\boxed{T(3m)=m}
$$

$$
\boxed{T(3m+1)=4m+1}
$$

$$
\boxed{T(3m+2)=4m+3}
$$

The first identity applies to positive integers m.

The remaining two identities apply to nonnegative integers m.

These formulas provide an alternative representation of the arithmetic transformation and directly yield the associated stopping-time recurrences.

---

## 8. Elementary Numerical Examples

| Starting value | Residue modulo 3 | Next value |
|---:|---:|---:|
| 1 | 1 | 1 |
| 2 | 2 | 3 |
| 3 | 0 | 1 |
| 4 | 1 | 5 |
| 5 | 2 | 7 |
| 6 | 0 | 2 |
| 7 | 1 | 9 |
| 8 | 2 | 11 |
| 9 | 0 | 3 |
| 10 | 1 | 13 |
| 11 | 2 | 15 |
| 12 | 0 | 4 |
| 13 | 1 | 17 |
| 14 | 2 | 19 |
| 15 | 0 | 5 |

For example,

$$
T(7)=\frac{28-1}{3}=9
$$

and

$$
T(8)=\frac{32+1}{3}=11
$$

---

## 9. The Fixed-Point Attractor

The number one satisfies

$$
T(1)=\frac{4-1}{3}=1
$$

Therefore,

$$
\boxed{1\to1}
$$

is a fixed-point orbit.

Once a trajectory reaches one, all subsequent iterates remain equal to one.

For every nonnegative integer j,

$$
T^j(1)=1
$$

The original and extended computational investigations identify one as the terminal attractor of every starting value in their reported verified ranges.

---

## 10. Uniqueness of the Positive Fixed Point

A positive fixed point must satisfy

$$
T(k)=k
$$

### Division branch

$$
\frac{k}{3}=k
$$

This implies

$$
2k=0
$$

There is no positive solution.

### Negative affine branch

$$
\frac{4k-1}{3}=k
$$

Therefore,

$$
4k-1=3k
$$

and hence

$$
k=1
$$

### Positive affine branch

$$
\frac{4k+1}{3}=k
$$

This gives

$$
k=-1
$$

which is outside the positive-integer domain.

Consequently,

$$
\boxed{1\text{ is the unique positive fixed point}}
$$

This exact result does not exclude hypothetical periodic orbits of length greater than one.

---

## 11. Definition of an Arithmetic Orbit

For a positive starting value n, define

$$
x_0=n
$$

and

$$
x_{j+1}=T(x_j)
$$

The complete forward orbit is

$$
n,T(n),T^2(n),T^3(n),\ldots
$$

Equivalently,

$$
x_j=T^j(n)
$$

Every orbit is deterministic.

The next state is uniquely determined by the current state and its residue modulo three.

---

## 12. Representative Arithmetic Trajectories

Starting from two,

$$
2\to3\to1
$$

Starting from four,

$$
4\to5\to7\to9\to3\to1
$$

Starting from six,

$$
6\to2\to3\to1
$$

Starting from eight,

$$
8\to11\to15\to5\to7\to9\to3\to1
$$

Starting from nine,

$$
9\to3\to1
$$

Starting from ten,

$$
10\to13\to17\to23\to31\to41
$$

$$
41\to55\to73\to97\to129\to43
$$

$$
43\to57\to19\to25\to33\to11
$$

$$
11\to15\to5\to7\to9\to3\to1
$$

The orbit beginning at ten requires 21 elementary iterations and reaches a maximum value of 129.

These examples demonstrate that temporary growth is compatible with eventual convergence.

---

## 13. Definition of Stopping Time

The original article denotes the stopping time by

$$
\boxed{\sigma(n)=\min\{j\geq0:T^j(n)=1\}}
$$

whenever such an iteration index exists.

The stopping time counts the number of elementary transformations required to reach one for the first time.

In particular,

$$
\sigma(1)=0
$$

For every reaching trajectory beginning at a state greater than one,

$$
\boxed{\sigma(n)=1+\sigma(T(n))}
$$

The stopping time is not the first iteration at which the orbit becomes smaller than its starting value.

It is the complete first hitting time of the fixed point one.

---

## 14. Definition of Maximum Intermediate Value

For an orbit that reaches one, define its peak by

$$
\boxed{P(n)=\max_{0\leq j\leq\sigma(n)}T^j(n)}
$$

The initial state is included in the maximum.

The terminal state is also included.

The peak index can be defined as the first iteration at which the maximum is attained:

$$
j_P(n)=\min\{j:T^j(n)=P(n)\}
$$

The stopping time and maximum intermediate value measure different properties of an arithmetic trajectory.

A longer trajectory does not necessarily have a higher peak.

---

## 15. Association with OEIS A185023

[![OEIS A185023](https://img.shields.io/badge/Integer%20Sequence-A185023-blue)](https://oeis.org/A185023)

OEIS A185023 records the number of iterations required to reach one under the ternary arithmetic map.

For every starting value whose orbit reaches one, define

$$
a(n)=\min\{j\geq0:T^j(n)=1\}
$$

In particular,

$$
a(1)=0
$$

The first terms are:

    0, 2, 1, 5, 4, 3, 3, 7, 2, 21,
    6, 6, 20, 10, 5, 5, 19, 4, 9, 4,
    4, 23, 18, 8, 8, 8, 3, 27, 22, 22,
    17, 12, 7, 7, 7, 7, 26, 21, 21, 16

The offset of the sequence is 1,2.

The sequence records stopping times, rather than the direct values of the arithmetic map.

| Starting value | Stopping time |
|---:|---:|
| 1 | 0 |
| 2 | 2 |
| 3 | 1 |
| 4 | 5 |
| 5 | 4 |
| 6 | 3 |
| 7 | 3 |
| 8 | 7 |
| 9 | 2 |
| 10 | 21 |

For the trajectory beginning at eight,

$$
\boxed{a(8)=7}
$$

---

## 16. Official OEIS Contributions by Farhad Banazadeh

The updated OEIS entry supplied for this research attributes the following contributions to Farhad Banazadeh, dated September 15, 2026:

- Global reaching-one conjecture.
- Computational verification through 10¹¹.
- Recursive stopping-time formulas.
- Conditional propagation of non-reaching classifications.
- C programming implementation.
- Bibliographic link to the extended computational publication.

The contributions are incorporated within the existing sequence A185023.

They are distinct from the original historical authorship of the sequence.

The extended computational publication is

**Extended Computational Verification of the Ternary (4k ± 1)/3 Collatz-Type Map up to 10¹¹: A 128-Bit Exhaustive Certification**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22685074.svg)](https://doi.org/10.5281/zenodo.22685074)

---

## 17. Recursive Stopping-Time Formulas

The contributed stopping-time formulas follow directly from the quotient-based branch identities.

The initial condition is

$$
\boxed{a(1)=0}
$$

Since

$$
T(3n)=n
$$

the corresponding stopping-time relation is

$$
\boxed{a(3n)=a(n)+1}
$$

for positive integers n whenever the target stopping time is nonnegative.

Similarly,

$$
T(3n+1)=4n+1
$$

implies

$$
\boxed{a(3n+1)=a(4n+1)+1}
$$

for positive integers n whenever the target stopping time is nonnegative.

Finally,

$$
T(3n+2)=4n+3
$$

implies

$$
\boxed{a(3n+2)=a(4n+3)+1}
$$

for nonnegative integers n whenever the target stopping time is nonnegative.

The complete contributed recurrence convention is:

| Input | Condition | Result |
|---|---|---|
| 1 | Initial condition | 0 |
| 3n | a(n) is nonnegative | a(n) + 1 |
| 3n | Otherwise | -1 |
| 3n + 1 | a(4n + 1) is nonnegative | a(4n + 1) + 1 |
| 3n + 1 | Otherwise | -1 |
| 3n + 2 | a(4n + 3) is nonnegative | a(4n + 3) + 1 |
| 3n + 2 | Otherwise | -1 |

The value minus one is a convention for a hypothetical non-reaching classification.

It does not imply that a non-reaching trajectory has been discovered.

These recurrences are exact conditional identities.

They do not independently prove global convergence.

**Contribution attribution:** Farhad Banazadeh, September 15, 2026.

---

## 18. Exact Expansion and Contraction Properties

The division branch satisfies

$$
\frac{T(k)}{k}=\frac13
$$

It is strictly decreasing.

For the negative affine branch,

$$
\frac{T(k)}{k}=\frac43-\frac{1}{3k}
$$

The difference between the next state and the current state is

$$
T(k)-k=\frac{k-1}{3}
$$

This is positive for every admissible state greater than one.

For the positive affine branch,

$$
\frac{T(k)}{k}=\frac43+\frac{1}{3k}
$$

and

$$
T(k)-k=\frac{k+1}{3}
$$

This is strictly positive.

Therefore, apart from the fixed point one, every affine step increases the current state, while every division step decreases it.

---

## 19. Approximate Branch Multipliers

For sufficiently large states, the three arithmetic branches have approximate multiplicative factors

$$
\frac13,\qquad\frac43,\qquad\frac43
$$

The division branch has an exact multiplier of one third.

The negative affine multiplier approaches four thirds from below.

The positive affine multiplier approaches four thirds from above.

The two increasing branches produce relatively moderate multiplicative growth.

The division branch produces a substantially stronger multiplicative contraction.

This asymmetry motivates the logarithmic drift calculation.

---

## 20. Equal-Residue Probabilistic Model

The heuristic model assumes that the three residue classes modulo three occur with approximately equal frequencies along a typical trajectory.

Under this model,

$$
p_0=p_1=p_2=\frac13
$$

The combined approximate probability of an increasing branch is

$$
p_{\mathrm{growth}}=\frac23
$$

The approximate probability of a division branch is

$$
p_{\mathrm{division}}=\frac13
$$

These probabilities describe a simplified model.

They are not established universal frequencies for deterministic trajectories.

---

## 21. Arithmetic Mean Multiplier

Under the equal-residue approximation, the arithmetic mean of the three asymptotic multipliers is

$$
E[M]=\frac13\cdot\frac13+\frac23\cdot\frac43
$$

Therefore,

$$
E[M]=\frac19+\frac89
$$

and

$$
\boxed{E[M]=1}
$$

The arithmetic mean multiplier is exactly one in the idealized model.

This does not imply that the typical multiplicative trajectory has zero logarithmic drift.

The geometric mean is more informative for repeated multiplicative behavior.

---

## 22. Geometric Mean Multiplier

The idealized geometric mean multiplier is

$$
G=\left(\frac13\right)^{1/3}\left(\frac43\right)^{2/3}
$$

Simplifying gives

$$
\boxed{G=\frac{4^{2/3}}{3}}
$$

Numerically,

$$
G\approx0.8399473666
$$

Thus,

$$
G\lt1
$$

Under the simplified probabilistic model, the geometric mean suggests contraction.

This result is heuristic when applied to arbitrary deterministic orbits.

---

## 23. Negative Average Logarithmic Drift

The original article introduces the average logarithmic change

$$
\delta=\frac13\log\left(\frac13\right)+\frac23\log\left(\frac43\right)
$$

Expanding the logarithms gives

$$
\delta=\frac23\log4-\log3
$$

Therefore,

$$
\boxed{\delta\approx-0.1744160479}
$$

The negative logarithmic drift suggests that the contraction caused by division by three may dominate the moderate expansion of the two affine branches.

The logarithmic calculation is an exact evaluation of the assumed model.

The applicability of the model to every deterministic orbit remains unproved.

---

## 24. Critical Growth-Branch Frequency

The following calculation is a supplementary consequence of the approximate multiplier model.

Let p denote the fraction of affine steps in a hypothetical long orbit segment.

The corresponding fraction of division steps is

$$
1-p
$$

The approximate average logarithmic increment is

$$
\mu(p)=p\log\left(\frac43\right)+(1-p)\log\left(\frac13\right)
$$

Simplifying,

$$
\mu(p)=p\log4-\log3
$$

The critical balance occurs when

$$
\mu(p)=0
$$

Therefore,

$$
\boxed{p_c=\frac{\log3}{\log4}}
$$

Numerically,

$$
p_c\approx0.7924812504
$$

The idealized drift is negative whenever

$$
p\lt p_c
$$

Thus, the approximate growth-branch frequency may be considerably greater than two thirds while the logarithmic model still predicts contraction.

This critical value is not a proven universal bound on deterministic branch frequencies.

---

## 25. Exact Logarithmic Orbit Identity

Let

$$
x_{j+1}=T(x_j)
$$

For every finite orbit segment of length L,

$$
\log\left(\frac{x_L}{x_0}\right)
=
\sum_{j=0}^{L-1}\log\left(\frac{x_{j+1}}{x_j}\right)
$$

Let B denote the number of affine steps in this segment.

Let I denote the set of indices at which an affine step occurs.

For each affine index, define

$$
\varepsilon_j\in\{-1,+1\}
$$

according to the selected affine branch.

Then the exact identity is

$$
\boxed{
\log\left(\frac{x_L}{x_0}\right)
=
B\log4-L\log3+
\sum_{j\in I}\log\left(1+\frac{\varepsilon_j}{4x_j}\right)
}
$$

The final summation accounts for the additive corrections.

This identity separates the main multiplicative contribution from the exact state-dependent corrections.

Unlike the equal-residue model, this identity holds for every finite orbit segment.

---

## 26. Limitations of the Probabilistic Argument

The negative average logarithmic drift does not prove global convergence.

A deterministic trajectory may exhibit correlated residue classes.

The frequency of the division branch may differ substantially from the assumed probability.

Long stretches of increasing steps are possible.

The additive corrections also affect the exact arithmetic dynamics.

A rigorous global proof must control the behavior of arbitrary trajectories rather than only the expected behavior of an idealized random model.

The original article explicitly maintains this distinction.

---

## 27. Exact Affine Composition Formula

The following supplementary algebraic analysis follows directly from the three branch definitions.

Write every elementary transformation as

$$
3x_{j+1}=b_jx_j+c_j
$$

where the possible coefficient pairs are

$$
(b_j,c_j)\in\{(1,0),(4,-1),(4,+1)\}
$$

For a finite orbit segment of length L, define

$$
B_L=\prod_{j=0}^{L-1}b_j
$$

Repeated substitution gives

$$
\boxed{
3^Lx_L=
B_Lx_0+
\sum_{j=0}^{L-1}
3^jc_j
\prod_{i=j+1}^{L-1}b_i
}
$$

An empty product is defined to be one.

If the segment contains m affine steps, then

$$
B_L=4^m
$$

Consequently,

$$
3^Lx_L=
4^mx_0+
\sum_{j=0}^{L-1}
3^jc_j
\prod_{i=j+1}^{L-1}b_i
$$

This formula is exact.

It applies to every admissible finite branch itinerary.

---

## 28. Exact Diophantine Cycle Identity

Suppose a positive periodic orbit has length L.

Then

$$
x_L=x_0
$$

Substituting this equality into the affine composition formula gives

$$
\boxed{
(3^L-4^m)x_0=
\sum_{j=0}^{L-1}
3^jc_j
\prod_{i=j+1}^{L-1}b_i
}
$$

Here m denotes the number of affine steps in the periodic orbit.

For every positive cycle length,

$$
3^L\neq4^m
$$

because powers of three and positive powers of four cannot be equal.

Therefore, the cycle equation determines at most one candidate initial state for a specified branch word.

That candidate must satisfy:

- Integrality.
- Positivity.
- Every prescribed residue-class condition.
- Exact return to the initial state.
- Minimal-period requirements.

This is a supplementary necessary algebraic condition for periodic orbits.

It does not prove the absence of additional cycles.

---

## 29. Verification of the Fixed-Point Cycle Identity

For the fixed point one,

$$
L=1
$$

$$
m=1
$$

$$
b_0=4
$$

$$
c_0=-1
$$

The cycle equation becomes

$$
(3-4)x_0=-1
$$

Therefore,

$$
-x_0=-1
$$

and

$$
\boxed{x_0=1}
$$

The known fixed point satisfies the exact Diophantine cycle identity.

---

## 30. Exact Inverse Branches

The following inverse formulas are supplementary deductions from the base map.

Let y be a positive target state.

### Division predecessor

From

$$
\frac{x}{3}=y
$$

we obtain

$$
\boxed{x=3y}
$$

This predecessor exists for every positive target y.

### Negative affine predecessor

From

$$
\frac{4x-1}{3}=y
$$

we obtain

$$
\boxed{x=\frac{3y+1}{4}}
$$

This predecessor exists precisely when

$$
y\equiv1\pmod4
$$

### Positive affine predecessor

From

$$
\frac{4x+1}{3}=y
$$

we obtain

$$
\boxed{x=\frac{3y-1}{4}}
$$

This predecessor exists precisely when

$$
y\equiv3\pmod4
$$

---

## 31. Modular Classification of Predecessors

The complete immediate predecessor structure is summarized below.

| Target residue modulo 4 | Division predecessor | Additional affine predecessor | Number of predecessors |
|---:|---|---|---:|
| 0 | 3y | None | 1 |
| 1 | 3y | (3y + 1) / 4 | 2 |
| 2 | 3y | None | 1 |
| 3 | 3y | (3y - 1) / 4 | 2 |

Every positive integer has at least one immediate predecessor.

Every odd positive integer has exactly two immediate predecessors.

Every even positive integer has exactly one immediate predecessor.

Consequently, the map is surjective on the positive integers.

---

## 32. Predecessor Sets and Functional Graph

Define

$$
P^{-}(y)=\{x\in\mathbb{N}^{+}:T(x)=y\}
$$

For example,

$$
P^{-}(1)=\{1,3\}
$$

$$
P^{-}(2)=\{6\}
$$

$$
P^{-}(3)=\{2,9\}
$$

$$
P^{-}(4)=\{12\}
$$

$$
P^{-}(5)=\{4,15\}
$$

$$
P^{-}(7)=\{5,21\}
$$

The arithmetic map defines a directed functional graph.

Every vertex has exactly one outgoing edge.

Every vertex has either one or two incoming edges.

The fixed point one is the root of its inverse component, apart from its self-loop.

If the global reaching-one conjecture is true, every positive integer belongs to this component.

---

## 33. Original Exhaustive Computational Verification

[![Original Verification](https://img.shields.io/badge/Exhaustive%20Verification-1%20Billion%20Starts-brightgreen)](https://doi.org/10.5281/zenodo.22195652)

The original computational investigation reports an exhaustive scan of every starting value satisfying

$$
1\leq n\leq10^9
$$

The total number of admissible starting values is

$$
\boxed{1{,}000{,}000{,}000}
$$

The reported result is that every tested starting value reached one.

The verification concerns every positive integer in the specified inclusive interval.

It is not a random sample.

It is not restricted to odd integers.

It is not restricted to a selected residue class.

The computational boundary refers to starting values, not to the maximum intermediate values permitted along their trajectories.

---

## 34. Original Computational Environment

The original article reports the following computational environment.

| Computational property | Reported information |
|---|---|
| Hardware | 2012 MacBook Pro |
| Original implementation | Numba-JIT |
| Workers | 4 |
| Starting interval | 1 through 1,000,000,000 |
| Total starting values | 1,000,000,000 |
| Reported elapsed time | 1,608.3 seconds |
| Approximate elapsed time | 26.8 minutes |
| Reported terminal state | 1 |

The reported elapsed time corresponds to an average throughput of approximately

$$
\frac{10^9}{1608.3}
$$

starting values per second.

Numerically, this is approximately

$$
6.22\times10^5
$$

starting values per second.

This is an aggregate throughput estimate derived from the reported runtime.

It is not a measurement of elementary arithmetic transformations per second.

---

## 35. Small-Range Computational Validation

The original article also reports a validation range

$$
1\leq n\leq10{,}000
$$

Every starting value in this range reportedly reaches one.

The maximum stopping time is

$$
\boxed{\sigma_{\max}=134}
$$

The corresponding starting value is

$$
\boxed{n=5252}
$$

This smaller range provides a practical validation target for independent reference implementations.

It can be reproduced without repeating the full one-billion-start computation.

---

## 36. Original Maximum Stopping-Time Record

The longest trajectory reported in the original scan begins at

$$
\boxed{n=972{,}526{,}420}
$$

Its stopping time is

$$
\boxed{\sigma(n)=540}
$$

The maximum intermediate value along this trajectory is

$$
\boxed{P(n)=18{,}094{,}445{,}548{,}713}
$$

The peak occurs at iteration

$$
\boxed{j_P(n)=92}
$$

The trajectory eventually reaches one.

These statistics belong specifically to the original verification through 10⁹.

---

## 37. Branch Statistics of the Longest Trajectory

The longest reported trajectory contains the following branch counts.

| Arithmetic branch | Number of occurrences |
|---|---:|
| k / 3 | 127 |
| (4k - 1) / 3 | 206 |
| (4k + 1) / 3 | 207 |
| Total | 540 |

The combined number of increasing steps is

$$
206+207=413
$$

The total branch count is

$$
127+206+207=540
$$

The empirical growth-branch fraction is

$$
p_{\mathrm{growth}}=\frac{413}{540}
$$

Numerically,

$$
p_{\mathrm{growth}}\approx0.7648148148
$$

Thus approximately 76.48 percent of the steps are increasing steps.

The division-branch fraction is

$$
\frac{127}{540}\approx0.2351851852
$$

Despite the predominance of increasing steps, the trajectory eventually reaches one.

---

## 38. Local Behavior Near the Longest-Trajectory Peak

The original article reports the following consecutive states near the maximum intermediate value of the longest trajectory.

| Relative position | Orbit state |
|---|---:|
| Peak step - 2 | 10,178,125,621,151 |
| Peak step - 1 | 13,570,834,161,535 |
| Peak step | 18,094,445,548,713 |
| Peak step + 1 | 6,031,481,849,571 |
| Peak step + 2 | 2,010,493,949,857 |

Immediately after reaching its peak, the trajectory undergoes two consecutive divisions by three.

The resulting contraction is

$$
\frac{1}{3^2}=\frac19
$$

This local behavior illustrates the substantial reduction that can occur when consecutive division branches are selected.

---

## 39. Terminal Segment of the Longest Trajectory

The final segment of the longest reported trajectory is

$$
73\to97\to129\to43\to57
$$

$$
57\to19\to25\to33\to11
$$

$$
11\to15\to5\to7\to9\to3\to1
$$

The final eight states are

$$
33\to11\to15\to5\to7\to9\to3\to1
$$

The trajectory reaches the fixed point one after exactly 540 elementary transformations.

---

## 40. Original Maximum Intermediate-Value Record

The highest peak reported in the original exhaustive scan belongs to the starting value

$$
\boxed{n=918{,}487{,}522}
$$

The maximum intermediate value is

$$
\boxed{P(n)=193{,}592{,}042{,}138{,}992{,}737}
$$

Approximately,

$$
P(n)\approx1.9359\times10^{17}
$$

The peak occurs at iteration

$$
\boxed{j_P(n)=163}
$$

The complete stopping time is

$$
\boxed{\sigma(n)=333}
$$

The highest-peak trajectory is shorter than the maximum-stopping-time trajectory.

This demonstrates that stopping time and maximum intermediate value are distinct orbit statistics.

---

## 41. Branch Statistics of the Highest-Peak Trajectory

The reported branch counts are:

| Arithmetic branch | Number of occurrences |
|---|---:|
| k / 3 | 84 |
| (4k - 1) / 3 | 123 |
| (4k + 1) / 3 | 126 |
| Total | 333 |

The combined number of increasing steps is

$$
123+126=249
$$

The total number of steps is

$$
84+123+126=333
$$

The empirical growth-branch fraction is

$$
p_{\mathrm{growth}}=\frac{249}{333}
$$

Numerically,

$$
p_{\mathrm{growth}}\approx0.7477477477
$$

Approximately 74.77 percent of the steps are increasing steps.

The division-branch fraction is

$$
\frac{84}{333}\approx0.2522522523
$$

Despite its extremely large temporary excursion, the trajectory eventually reaches one.

---

## 42. Local Behavior Near the Highest Peak

The archived milestone information reported in the original article gives the following consecutive states.

| Relative position | Orbit state |
|---|---:|
| Peak step - 2 | 108,895,523,703,183,415 |
| Peak step - 1 | 145,194,031,604,244,553 |
| Peak step | 193,592,042,138,992,737 |
| Peak step + 1 | 64,530,680,712,997,579 |
| Peak step + 2 | 86,040,907,617,330,105 |

Immediately after reaching the maximum, the trajectory selects the division branch.

The next state is exactly one third of the maximum value.

The trajectory subsequently increases again before its eventual descent to one.

The peak is therefore not the beginning of a necessarily monotonic decreasing segment.

---

## 43. Terminal Segment of the Highest-Peak Trajectory

The final segment reported in the article is

$$
1153\to1537\to2049\to683
$$

$$
683\to911\to1215\to405\to135
$$

$$
135\to45\to15\to5\to7\to9\to3\to1
$$

The final eight states are

$$
135\to45\to15\to5\to7\to9\to3\to1
$$

The trajectory reaches one after exactly 333 elementary transformations.

---

## 44. Consolidated Computational Record Table

The following table summarizes the two principal records of the original 10⁹ scan.

| Statistic | Longest trajectory | Highest-peak trajectory |
|---|---:|---:|
| Starting value | 972,526,420 | 918,487,522 |
| Stopping time | 540 | 333 |
| Maximum intermediate value | 18,094,445,548,713 | 193,592,042,138,992,737 |
| Peak iteration | 92 | 163 |
| Division steps | 127 | 84 |
| Negative affine steps | 206 | 123 |
| Positive affine steps | 207 | 126 |
| Total affine steps | 413 | 249 |
| Growth-branch percentage | 76.48% | 74.77% |
| Terminal state | 1 | 1 |

The maximum stopping time and maximum intermediate value occur for different starting values.

These records refer exclusively to the original one-billion-start computational range.

---

## 45. Comparison with the Critical Growth Frequency

The supplementary critical growth frequency derived from the idealized logarithmic model is

$$
p_c=\frac{\log3}{\log4}
$$

Numerically,

$$
p_c\approx0.7924812504
$$

For the longest trajectory,

$$
\frac{413}{540}\approx0.7648148148
$$

For the highest-peak trajectory,

$$
\frac{249}{333}\approx0.7477477477
$$

| Orbit or model | Growth-branch percentage |
|---|---:|
| Uniform residue heuristic | 66.67% |
| Longest reported trajectory | 76.48% |
| Highest-peak trajectory | 74.77% |
| Idealized critical threshold | 79.25% |

Both record trajectories exhibit a growth-branch frequency substantially greater than the uniform-residue expectation.

Nevertheless, both remain below the critical threshold of the approximate multiplicative model.

This comparison is consistent with the logarithmic contraction heuristic.

It is not a proof of convergence for arbitrary trajectories.

---

## 46. Additional Archived Trajectory Example

The original article also reports a larger representative trajectory beginning at

$$
n=679{,}715
$$

Its stopping time is

$$
\boxed{\sigma(n)=45}
$$

Its maximum intermediate value is

$$
\boxed{P(n)=1{,}611{,}177}
$$

The final segment is

$$
189\to63\to21\to7\to9\to3\to1
$$

This example provides an additional intermediate-scale validation target.

---

## 47. Logarithmic Trajectory Profiles

The original article includes logarithmic plots of both record trajectories.

The logarithmic altitude of an orbit state can be represented by

$$
h_j=\log_{10}(x_j)
$$

The logarithmic representation allows trajectories spanning many orders of magnitude to be compared on the same numerical scale.

The first figure in the article compares the 540-step longest trajectory with the 333-step highest-peak trajectory.

The second figure presents altitude profiles and bit-length evolution.

These figures illustrate:

- Large temporary arithmetic excursions.
- Different times at which peaks occur.
- Different relationships between stopping time and maximum altitude.
- Repeated expansion and contraction.
- Eventual arrival at the fixed point one.

The original figures are available through the supplementary research archive.

---

## 48. Supplementary Archive Contents

The original article describes the following supplementary materials.

| Archived material | Purpose |
|---|---|
| `run verification.py` | Deterministic verification program |
| `trajectories.txt` | Raw trajectory records |
| `trajectory milestones.txt` | Record and milestone information |
| `trajectory records.png` | Comparison of the two record trajectories |
| `record evolution.png` | Record evolution and altitude profiles |
| `record table.png` | Computational record summary |
| `collatz 3k minus9 analysis.md` | Separate background analysis of an earlier comparison map |
| `manifest.sha256` | SHA-256 integrity hashes |

The article PDF is maintained separately from the supplementary archive.

The archive is intended to make the computational evidence inspectable and reproducible.

The filenames above follow the descriptions printed in the article.

---

## 49. Verification Program Audit

The original article explicitly discusses an audit of the verification program against the mathematical definition.

The required division branch is

$$
T(k)=\frac{k}{3}
$$

whenever

$$
k\equiv0\pmod3
$$

The corrected checker must implement this branch explicitly.

The article states that the final accompanying archive should contain the corrected three-branch verification program.

The numerical record files and trajectory data described in the article were retained unchanged.

This audit is an important part of the computational methodology.

A computational implementation must reproduce the exact mathematical transformation rather than a superficially similar arithmetic rule.

The audit statement does not by itself establish that the complete corrected production scan was independently rerun.

The original exhaustive result is therefore presented as a reported computational result.

---

## 50. Data Integrity and Reproducibility

The supplementary archive includes a SHA-256 manifest.

Cryptographic hashes allow downloaded files to be checked against the corresponding archived hash values.

A typical integrity-check command, when the manifest uses the standard checksum format, is:

```bash
sha256sum -c manifest.sha256
```

On systems providing the macOS-compatible checksum utility, the corresponding command is:

```bash
shasum -a 256 -c manifest.sha256
```

Successful checksum verification establishes that the downloaded files match the recorded hashes.

It does not independently establish the mathematical correctness of the computational algorithm.

Complete computational reproducibility requires:

- Correct mathematical branch definitions.
- Correct arithmetic implementation.
- Sufficient integer precision.
- Complete coverage of the intended starting interval.
- Correct stopping-time counting.
- Appropriate handling of unresolved trajectories.
- Reliable recording of computational results.
- Independent consistency checks.

---

## 51. Exact Scope of the Original Finite Verification

Define the original verification set by

$$
F=\{n\in\mathbb{N}^{+}:n\leq10^9\}
$$

The cardinality is

$$
\boxed{|F|=1{,}000{,}000{,}000}
$$

The reported finite computational statement is:

For every starting value in F, there exists a nonnegative integer j satisfying

$$
T^j(n)=1
$$

This statement concerns the specified finite starting interval.

Intermediate orbit states are permitted to exceed the verification cutoff.

Indeed, the highest reported intermediate value is substantially greater than 10⁹.

The finite result does not establish the corresponding statement for every positive integer.

---

## 52. Subsequent Extended Computational Verification Through 10¹¹

[![Extended Research DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22685074.svg)](https://doi.org/10.5281/zenodo.22685074)
[![Extended Verification](https://img.shields.io/badge/Verification-100%20Billion%20Starting%20Values-brightgreen)](https://doi.org/10.5281/zenodo.22685074)
[![128 Bit](https://img.shields.io/badge/Arithmetic-128--Bit-blue)](https://doi.org/10.5281/zenodo.22685074)

A subsequent research publication extends the original computational investigation.

**Extended Computational Verification of the Ternary (4k ± 1)/3 Collatz-Type Map up to 10¹¹: A 128-Bit Exhaustive Certification**

- Author: Farhad Banazadeh.
- Publication year: 2026.
- DOI: [10.5281/zenodo.22685074](https://doi.org/10.5281/zenodo.22685074).
- Zenodo record: [22685074](https://zenodo.org/records/22685074).
- Associated sequence: [OEIS A185023](https://oeis.org/A185023).

The subsequent publication reports verification through

$$
10^{11}
$$

The corresponding inclusive range is

$$
1\leq n\leq10^{11}
$$

The number of positive starting values is

$$
\boxed{100{,}000{,}000{,}000}
$$

The extended verification is also identified in the research author's contributed comment within OEIS A185023.

The detailed computational methodology and extended record statistics belong to the separate extended research publication.

---

## 53. Comparison of the Original and Extended Verification

The original verification boundary was

$$
N_0=10^9
$$

The subsequent verification boundary was

$$
N_1=10^{11}
$$

Their ratio is

$$
\frac{N_1}{N_0}=\frac{10^{11}}{10^9}
$$

Therefore,

$$
\boxed{\frac{N_1}{N_0}=100}
$$

| Research stage | Verification cutoff | Number of positive starts |
|---|---:|---:|
| Original computational study | 10⁹ | 1,000,000,000 |
| Subsequent extended study | 10¹¹ | 100,000,000,000 |
| Increase factor | 100 | 100 |

The later study extends the original computational boundary by a factor of one hundred.

The original maximum stopping time of 540 and the original maximum intermediate value remain historical records of the 10⁹ computation.

They are not automatically the maximum records of the extended 10¹¹ computation.

For the detailed extended computational methodology and its associated records, consult the separate extended research publication.

---

## 54. Computational Arithmetic Precision

The original highest reported intermediate value is

$$
193{,}592{,}042{,}138{,}992{,}737
$$

This value is smaller than the maximum representable signed 64-bit integer,

$$
2^{63}-1
$$

However, arithmetic implementations must also account for intermediate numerators such as

$$
4k-1
$$

and

$$
4k+1
$$

The subsequent extended computational study identifies its arithmetic methodology as 128-bit.

The maximum representable unsigned 128-bit integer is

$$
2^{128}-1
$$

Fixed-width arithmetic always has a finite representational limit.

A finite computation using 128-bit arithmetic does not establish that all hypothetical trajectories of the infinite arithmetic domain remain within that limit.

Arbitrary-precision integers are therefore useful for supplementary reference implementations.

---

## 55. Relationship with the Infinite 4ʳ-Scaled Family

[![Scaled Family DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22228200.svg)](https://doi.org/10.5281/zenodo.22228200)

The arithmetic system investigated in this repository is the base map of the related structural research article:

**A Ternary (4k ± 1)/3 Collatz-Type Map and Its (4n ± 4ʳ)/3 Scaled Family**

DOI:

[10.5281/zenodo.22228200](https://doi.org/10.5281/zenodo.22228200)

For every nonnegative integer r, define

$$
D_r=4^r\mathbb{N}^{+}
$$

The scaling transformation is

$$
S_r(k)=4^rk
$$

The scaled map satisfies

$$
\boxed{T_r(4^rk)=4^rT(k)}
$$

The complete conjugacy relation is

$$
\boxed{T_r=S_r\circ T\circ S_r^{-1}}
$$

The present base map corresponds to

$$
r=0
$$

Thus,

$$
T_0=T
$$

The scaled family is an exact structural extension of the present arithmetic domain.

---

## 56. Explicit Scaled Branch Structure

Let

$$
n\in D_r
$$

Since

$$
4^r\equiv1\pmod3
$$

multiplication by the scaling factor preserves the residue classes modulo three.

The induced scaled map has the following branches.

| Residue modulo 3 | Scaled transformation |
|---:|---|
| 0 | n / 3 |
| 1 | (4n - 4ʳ) / 3 |
| 2 | (4n + 4ʳ) / 3 |

The exact iterate identity is

$$
\boxed{T_r^j(4^rk)=4^rT^j(k)}
$$

Consequently, the scaled fixed point is

$$
\boxed{4^r}
$$

The complete structural analysis is presented in the separate scaled-family publication.

---

## 57. Transfer of Finite Computational Verification

Exact conjugacy transfers every verified base trajectory to the corresponding scaled domain.

For the original verification range,

$$
1\leq k\leq10^9
$$

the corresponding scaled range is

$$
n\in D_r,\qquad n\leq4^r10^9
$$

For the subsequent extended verification range,

$$
1\leq k\leq10^{11}
$$

the corresponding scaled range is

$$
n\in D_r,\qquad n\leq4^r10^{11}
$$

| Scaling exponent | Scaled fixed point | Original corresponding cutoff | Extended corresponding cutoff |
|---:|---:|---:|---:|
| 0 | 1 | 1,000,000,000 | 100,000,000,000 |
| 1 | 4 | 4,000,000,000 | 400,000,000,000 |
| 2 | 16 | 16,000,000,000 | 1,600,000,000,000 |
| 3 | 64 | 64,000,000,000 | 6,400,000,000,000 |
| 4 | 256 | 256,000,000,000 | 25,600,000,000,000 |
| 5 | 1,024 | 1,024,000,000,000 | 102,400,000,000,000 |

Every corresponding scaled finite set contains the same number of admissible starting values as its base verification set.

These results are inherited through exact algebraic conjugacy.

They do not represent separately executed exhaustive scans at every scaling level.

---

## 58. Preservation of Orbit Statistics Under Scaling

For corresponding reaching trajectories,

$$
\boxed{\sigma_r(4^rk)=\sigma(k)}
$$

The maximum intermediate value satisfies

$$
\boxed{P_r(4^rk)=4^rP(k)}
$$

The peak iteration remains unchanged.

The normalized peak ratio is preserved:

$$
\boxed{
\frac{P_r(4^rk)}{4^rk}
=
\frac{P(k)}{k}
}
$$

The scaling transformation also preserves:

- Complete residue-class itineraries.
- Branch counts.
- Minimal periodic-orbit lengths.
- First hitting times.
- Functional graph structure.
- Relative orbit geometry.

The corresponding stopping-time sequence remains A185023 when indexed by the normalized positive integer k.

No separate OEIS registration is claimed for each scaling level.

---

## 59. Banazadeh's Ternary Stop-One Conjecture

The original article formulates the following conjecture.

**Conjecture — Banazadeh's ternary stop-one conjecture.**

For every positive integer n, the orbit of n under the ternary arithmetic map eventually reaches the fixed point one.

Equivalently, for every

$$
n\in\mathbb{N}^{+}
$$

there exists a nonnegative integer j satisfying

$$
\boxed{T^j(n)=1}
$$

The conjecture name follows the terminology used in the original manuscript.

It does not imply a claim of historical priority over earlier formulations of the equivalent arithmetic problem.

The original verification through 10⁹ and the subsequent reported extension through 10¹¹ provide substantial finite computational evidence.

The global statement remains unproved.

---

## 60. Equivalent First-Descent Formulation

The following is a supplementary mathematical observation.

For every starting value greater than one, consider the property that some positive iterate becomes strictly smaller than the starting value.

That is, for every

$$
n\gt1
$$

there exists a positive integer j such that

$$
T^j(n)\lt n
$$

If this property holds for every positive integer greater than one, strong induction proves that every positive integer eventually reaches one.

Conversely, if every positive integer reaches one, every starting value greater than one necessarily has a strictly smaller iterate.

Therefore, the global reaching-one conjecture is equivalent to the universal first-descent property.

This equivalence does not prove that the first-descent property holds.

---

## 61. Finite Exclusion of Additional Periodic Orbits

Suppose a hypothetical positive periodic orbit contains a state in the reported verified starting interval.

If the finite computational verification is correct, the trajectory beginning at that state reaches one.

A periodic orbit containing such a state must therefore coincide with the fixed-point orbit at one.

Consequently, any additional positive periodic orbit must avoid the entire verified starting interval.

For the subsequent reported verification, every state of a hypothetical additional positive cycle must exceed

$$
10^{11}
$$

This is a conditional finite exclusion statement.

It does not establish the global absence of additional periodic orbits.

---

## 62. Possible Non-Reaching Trajectories

Because the map is deterministic and integer-valued, every bounded infinite trajectory must eventually repeat a state.

Once a state repeats, the subsequent trajectory is periodic.

Therefore, a trajectory that never reaches one must fall into one of two categories:

- Eventual entry into an additional periodic orbit.
- An unbounded nonperiodic trajectory.

A nonperiodic trajectory cannot remain permanently inside a finite set of positive integers.

Indeed, such a trajectory must eventually leave every finite set permanently, because revisiting any state would force periodicity.

A complete proof of the global conjecture must exclude both possibilities.

---

## 63. Mathematical Requirements for a Global Proof

The original article identifies three principal unresolved issues.

### Deterministic branch-frequency control

A proof must establish sufficient control over the occurrence of division and affine branches along arbitrary trajectories, or use another argument that avoids probabilistic frequency assumptions.

### Exclusion of nontrivial cycles

A proof must rule out every positive periodic orbit other than the fixed point one.

### Exclusion of divergent trajectories

A proof must rule out trajectories that continue indefinitely without reaching one or entering a periodic orbit.

The record trajectories demonstrate that very large temporary growth is possible.

Therefore, a proof based only on short initial orbit segments would be insufficient.

---

## 64. Distinction from the Earlier 3k - 9 Comparison Map

The supplementary archive includes separate analysis notes concerning an earlier arithmetic map based on a 3k - 9 rule.

That earlier map is not the ternary arithmetic system investigated in the present article.

The earlier comparison map exhibited several attracting cycles within the small range studied.

Its cycle structure must not be attributed to the present map.

The separate analysis is included only as historical background and motivation.

The present arithmetic map is defined exclusively by the three branches

$$
\frac{k}{3}
$$

$$
\frac{4k-1}{3}
$$

$$
\frac{4k+1}{3}
$$

with the corresponding residue conditions modulo three.

---

## 65. Python Arbitrary-Precision Reference Implementation

The following supplementary implementation provides an independent reference for the mathematical definition, orbit statistics, record trajectories, inverse branches, cycle identities, and scaled-family consistency checks.

It uses Python arbitrary-precision integers.

It is not the original Numba-JIT production implementation or the subsequent 128-bit production implementation.

```python
from fractions import Fraction


def require_positive_integer(n):
    if not isinstance(n, int) or n < 1:
        raise ValueError("Expected a positive integer.")


def step(n):
    require_positive_integer(n)

    residue = n % 3

    if residue == 0:
        return n // 3

    if residue == 1:
        return (4 * n - 1) // 3

    return (4 * n + 1) // 3


def branch_coefficients(n):
    require_positive_integer(n)

    residue = n % 3

    if residue == 0:
        return 1, 0

    if residue == 1:
        return 4, -1

    return 4, 1


def iterate(n, steps):
    require_positive_integer(n)

    if not isinstance(steps, int) or steps < 0:
        raise ValueError("Invalid iteration count.")

    for _ in range(steps):
        n = step(n)

    return n


def orbit_statistics(n, max_steps=1000000):
    require_positive_integer(n)

    if not isinstance(max_steps, int) or max_steps < 0:
        raise ValueError("Invalid step limit.")

    start = n
    peak = n
    peak_step = 0
    steps = 0
    first_descent = None

    branch_counts = [0, 0, 0]

    trajectory = [n]
    seen = {n}

    while n != 1:

        if steps >= max_steps:
            raise RuntimeError(
                "Step limit reached: unresolved trajectory."
            )

        residue = n % 3
        branch_counts[residue] += 1

        n = step(n)
        steps += 1

        trajectory.append(n)

        if n > peak:
            peak = n
            peak_step = steps

        if first_descent is None and n < start:
            first_descent = steps

        if n != 1 and n in seen:
            raise RuntimeError(
                "Additional periodic orbit detected."
            )

        seen.add(n)

    return {
        "start": start,
        "terminal": n,
        "stopping_time": steps,
        "peak": peak,
        "peak_step": peak_step,
        "peak_ratio": Fraction(peak, start),
        "first_descent": first_descent,
        "division_steps": branch_counts[0],
        "negative_affine_steps": branch_counts[1],
        "positive_affine_steps": branch_counts[2],
        "growth_steps": (
            branch_counts[1] + branch_counts[2]
        ),
        "trajectory": trajectory,
    }


def stopping_time(n, max_steps=1000000):
    return orbit_statistics(
        n, max_steps
    )["stopping_time"]


def predecessors(y):
    require_positive_integer(y)

    result = {3 * y}

    if y % 4 == 1:
        result.add((3 * y + 1) // 4)

    elif y % 4 == 3:
        result.add((3 * y - 1) // 4)

    return result


def verify_inverse_branches(limit=10000):
    for y in range(1, limit + 1):

        pred = predecessors(y)

        assert len(pred) == 1 + (y % 2)

        for x in pred:
            assert step(x) == y

    print("Inverse-branch checks passed.")


def affine_composition(n, length):
    require_positive_integer(n)

    if not isinstance(length, int) or length < 0:
        raise ValueError("Invalid orbit length.")

    start = n

    multiplier = 1
    correction = 0
    denominator = 1

    for _ in range(length):

        b, c = branch_coefficients(n)

        correction = (
            b * correction + c * denominator
        )

        multiplier *= b
        denominator *= 3

        n = step(n)

    assert denominator * n == (
        multiplier * start + correction
    )

    return {
        "start": start,
        "terminal": n,
        "length": length,
        "multiplier": multiplier,
        "correction": correction,
        "denominator": denominator,
    }


def verify_affine_composition(limit=1000):
    for n in range(1, limit + 1):

        for length in (0, 1, 2, 5, 10, 20):

            result = affine_composition(n, length)

            assert result["terminal"] == iterate(
                n, length
            )

    fixed = affine_composition(1, 1)

    assert fixed["multiplier"] == 4
    assert fixed["correction"] == -1
    assert fixed["denominator"] == 3

    print("Affine-composition checks passed.")


def verify_oeis_initial_terms():
    expected = [
        0, 2, 1, 5, 4, 3, 3, 7, 2, 21,
        6, 6, 20, 10, 5, 5, 19, 4, 9, 4,
        4, 23, 18, 8, 8, 8, 3, 27, 22, 22,
        17, 12, 7, 7, 7, 7, 26, 21, 21, 16
    ]

    calculated = [
        stopping_time(n)
        for n in range(1, len(expected) + 1)
    ]

    assert calculated == expected

    print("OEIS initial-term check passed.")


def verify_small_examples():
    expected = {
        1: 0,
        2: 2,
        3: 1,
        4: 5,
        5: 4,
        6: 3,
        7: 3,
        8: 7,
        9: 2,
        10: 21,
    }

    for n, value in expected.items():
        assert stopping_time(n) == value

    result = orbit_statistics(10)

    assert result["peak"] == 129

    larger = orbit_statistics(679715)

    assert larger["stopping_time"] == 45
    assert larger["peak"] == 1611177

    print("Representative trajectory checks passed.")


def verify_original_records():

    longest = orbit_statistics(972526420)

    assert longest["terminal"] == 1
    assert longest["stopping_time"] == 540
    assert longest["peak"] == 18094445548713
    assert longest["peak_step"] == 92

    assert longest["division_steps"] == 127
    assert longest["negative_affine_steps"] == 206
    assert longest["positive_affine_steps"] == 207
    assert longest["growth_steps"] == 413

    assert longest["trajectory"][90:95] == [
        10178125621151,
        13570834161535,
        18094445548713,
        6031481849571,
        2010493949857,
    ]

    assert longest["trajectory"][-8:] == [
        33, 11, 15, 5, 7, 9, 3, 1
    ]

    highest = orbit_statistics(918487522)

    assert highest["terminal"] == 1
    assert highest["stopping_time"] == 333

    assert highest["peak"] == (
        193592042138992737
    )

    assert highest["peak_step"] == 163

    assert highest["division_steps"] == 84
    assert highest["negative_affine_steps"] == 123
    assert highest["positive_affine_steps"] == 126
    assert highest["growth_steps"] == 249

    assert highest["trajectory"][161:166] == [
        108895523703183415,
        145194031604244553,
        193592042138992737,
        64530680712997579,
        86040907617330105,
    ]

    assert highest["trajectory"][-8:] == [
        135, 45, 15, 5, 7, 9, 3, 1
    ]

    print("Original record trajectory checks passed.")

    return longest, highest


def scaled_step(n, r):
    require_positive_integer(n)

    if not isinstance(r, int) or r < 0:
        raise ValueError("Invalid scaling exponent.")

    q = 4 ** r

    if n % q != 0:
        raise ValueError(
            "State is outside the scaled domain."
        )

    residue = n % 3

    if residue == 0:
        result = n // 3

    elif residue == 1:
        result = (4 * n - q) // 3

    else:
        result = (4 * n + q) // 3

    assert result >= 1
    assert result % q == 0

    return result


def verify_scaled_family(
    max_start=1000,
    max_scale=8
):
    for r in range(max_scale + 1):

        q = 4 ** r

        assert q % 3 == 1
        assert scaled_step(q, r) == q

        for n in range(1, max_start + 1):

            assert scaled_step(q * n, r) == (
                q * step(n)
            )

            base = orbit_statistics(n)

            scaled = q * n

            for x in base["trajectory"]:

                assert scaled == q * x

                if x != 1:
                    scaled = scaled_step(scaled, r)

            assert scaled == q

    print("Scaled-family consistency checks passed.")


def finite_scan(limit, max_steps=1000000):
    require_positive_integer(limit)

    reached = 0

    max_time = -1
    max_time_start = None

    max_peak = -1
    max_peak_start = None

    for n in range(1, limit + 1):

        result = orbit_statistics(n, max_steps)

        reached += 1

        if result["stopping_time"] > max_time:
            max_time = result["stopping_time"]
            max_time_start = n

        if result["peak"] > max_peak:
            max_peak = result["peak"]
            max_peak_start = n

    return {
        "inclusive_cutoff": limit,
        "reached_one": reached,
        "maximum_stopping_time": max_time,
        "maximum_stopping_time_start": (
            max_time_start
        ),
        "maximum_peak": max_peak,
        "maximum_peak_start": max_peak_start,
    }


def verify_small_scan():
    result = finite_scan(10000)

    assert result["reached_one"] == 10000

    assert result["maximum_stopping_time"] == 134

    assert (
        result["maximum_stopping_time_start"]
        == 5252
    )

    print("Small-range exhaustive check passed.")
    print(result)


if __name__ == "__main__":

    verify_oeis_initial_terms()

    verify_small_examples()

    verify_original_records()

    verify_inverse_branches()

    verify_affine_composition()

    verify_scaled_family()

    verify_small_scan()

    print("All requested reference checks completed.")
```

The reference program uses explicit repeated-state detection and a finite step limit.

Reaching the step limit is classified as an unresolved computation rather than proof of divergence.

---

## 66. Expected Reference Verification Results

The reference implementation is designed to check:

- The first 40 stopping-time terms associated with OEIS A185023.
- Representative small trajectories.
- The archived trajectory beginning at 679,715.
- Both original record-producing trajectories.
- Exact stopping times.
- Exact maximum intermediate values.
- Peak iteration indices.
- Complete branch counts.
- Archived peak neighborhoods.
- Archived terminal segments.
- Exact inverse-branch identities.
- Affine-composition identities.
- Fixed-point cycle identity.
- Exact scaled-family conjugacy.
- Exhaustive verification through 10,000.

If all assertions succeed, the expected messages include:

    OEIS initial-term check passed.
    Representative trajectory checks passed.
    Original record trajectory checks passed.
    Inverse-branch checks passed.
    Affine-composition checks passed.
    Scaled-family consistency checks passed.
    Small-range exhaustive check passed.
    All requested reference checks completed.

Verifying the two record-producing trajectories establishes their individual orbit statistics.

It does not independently establish that they are the maximum records over the complete one-billion-start interval.

The reference implementation is not intended as a performance replacement for the archived production programs.

---

## 67. C Implementation Contributed to OEIS

The following elementary C implementation reproduces the stopping-time generation algorithm contributed by Farhad Banazadeh to OEIS A185023.

```c
#include <stdio.h>

int main(void)
{
    long long n, k, s;

    for (n = 1; n <= 100; n++) {

        k = n;
        s = 0;

        while (k != 1) {

            if (k % 3 == 0) {

                k = k / 3;

            } else if (k % 3 == 1) {

                k = (4 * k - 1) / 3;

            } else {

                k = (4 * k + 1) / 3;

            }

            s++;
        }

        printf("%lld, ", s);
    }

    return 0;
}
```

**Contribution attribution: Farhad Banazadeh, September 15, 2026.**

The program generates the elementary stopping-time sequence for the first 100 positive starting values.

It assumes that the evaluated trajectories reach one.

For unrestricted inputs, additional cycle detection, step limits, and overflow protection are required.

This elementary implementation must not be confused with the separate 128-bit exhaustive production computation.

---

## 68. Supplementary Record Visualization Code

The following optional Python program generates logarithmic altitude profiles and bit-length evolution for the two original record trajectories.

It assumes that the reference implementation from Section 65 has been saved as `reference.py`.

```python
import math
import matplotlib.pyplot as plt

from reference import orbit_statistics


records = [
    (
        972526420,
        "Longest trajectory: 540 steps"
    ),
    (
        918487522,
        "Highest-peak trajectory: 333 steps"
    ),
]


plt.figure(figsize=(11, 6))

for start, label in records:

    result = orbit_statistics(start)

    values = result["trajectory"]

    altitude = [
        math.log10(x)
        for x in values
    ]

    plt.plot(
        range(len(values)),
        altitude,
        label=label
    )

    peak_step = result["peak_step"]

    plt.scatter(
        peak_step,
        math.log10(result["peak"])
    )

plt.xlabel("Elementary iteration")
plt.ylabel("Logarithmic orbit altitude")
plt.title("Ternary (4k ± 1)/3 Record Trajectories")
plt.legend()
plt.grid(alpha=0.25)
plt.tight_layout()

plt.savefig(
    "record_altitude_profiles.png",
    dpi=300
)

plt.close()


plt.figure(figsize=(11, 6))

for start, label in records:

    result = orbit_statistics(start)

    values = result["trajectory"]

    bit_lengths = [
        x.bit_length()
        for x in values
    ]

    plt.plot(
        range(len(values)),
        bit_lengths,
        label=label
    )

plt.xlabel("Elementary iteration")
plt.ylabel("Integer bit length")
plt.title("Bit-Length Evolution of Record Trajectories")
plt.legend()
plt.grid(alpha=0.25)
plt.tight_layout()

plt.savefig(
    "record_bit_length_profiles.png",
    dpi=300
)

plt.close()
```

These are supplementary visualization procedures.

They are not represented as the original archived figure-generation programs.

---

## 69. Machine-Readable Research and Attribution Metadata

```json
{
  "research_author": "Farhad Banazadeh",
  "orcid": "0009-0004-7023-0298",
  "manuscript_date": "2026-08-30",
  "article_doi": "10.5281/zenodo.22195652",
  "base_map": {
    "domain": "positive integers",
    "modulus": 3,
    "division_branch": "n/3",
    "negative_affine_branch": "(4*n-1)/3",
    "positive_affine_branch": "(4*n+1)/3",
    "unique_positive_fixed_point": 1,
    "global_convergence_status": "open"
  },
  "oeis": {
    "active_identifier": "A185023",
    "original_author": "Michel Lagneau",
    "original_registration_date": "2012-02-04",
    "current_status": "approved",
    "independent_rediscovery": {
      "researcher": "Farhad Banazadeh",
      "year": 2026,
      "prior_awareness_of_existing_entry": false,
      "source": "research author's account"
    },
    "former_independent_submission": {
      "identifier": "A399797",
      "submitted_by": "Farhad Banazadeh",
      "reported_initial_publication": true,
      "publication_source": "author's editorial correspondence",
      "subsequent_status": "removed as duplicate",
      "retained_identifier": "A185023",
      "recorded_deletion_date": "2026-09-30",
      "recorded_deletion_time": "14:53 EDT",
      "recorded_by": "Alois P. Heinz"
    },
    "official_contributions": {
      "contributor": "Farhad Banazadeh",
      "date": "2026-09-15",
      "convergence_conjecture": true,
      "recursive_formulas": true,
      "c_implementation": true,
      "extended_verification_cutoff": 100000000000
    },
    "original_oeis_authorship_claimed": false,
    "historical_priority_acknowledged": true
  },
  "original_computation": {
    "doi": "10.5281/zenodo.22195652",
    "inclusive_cutoff": 1000000000,
    "starting_values": 1000000000,
    "reported_terminal_state": 1,
    "runtime_seconds": 1608.3,
    "workers": 4,
    "hardware": "2012 MacBook Pro",
    "implementation": "Numba-JIT",
    "longest_trajectory": {
      "start": 972526420,
      "stopping_time": 540,
      "peak": "18094445548713",
      "peak_step": 92,
      "division_steps": 127,
      "negative_affine_steps": 206,
      "positive_affine_steps": 207,
      "terminal": 1
    },
    "highest_peak_trajectory": {
      "start": 918487522,
      "stopping_time": 333,
      "peak": "193592042138992737",
      "peak_step": 163,
      "division_steps": 84,
      "negative_affine_steps": 123,
      "positive_affine_steps": 126,
      "terminal": 1
    },
    "small_range_validation": {
      "inclusive_cutoff": 10000,
      "maximum_stopping_time": 134,
      "maximum_stopping_time_start": 5252
    }
  },
  "extended_computation": {
    "doi": "10.5281/zenodo.22685074",
    "reported_inclusive_cutoff": 100000000000,
    "reported_starting_values": 100000000000,
    "arithmetic_precision": "128-bit",
    "increase_factor": 100
  },
  "scaled_family": {
    "doi": "10.5281/zenodo.22228200",
    "scaling_factor": "4^r",
    "parameter": "nonnegative integer",
    "domain": "4^r times the positive integers",
    "fixed_point": "4^r",
    "exact_conjugacy": true,
    "stopping_time_invariance": true,
    "peak_scaling": "4^r",
    "global_convergence_status": "open"
  }
}
```

This metadata is provided for research documentation and historical provenance.

It is not represented as an official OEIS data export.

---

## 70. Mathematical and Computational Status

| Statement | Status |
|---|---|
| Arithmetic well-definedness | Proved |
| Closure of the positive-integer domain | Proved |
| Quotient-based branch identities | Proved |
| Existence of fixed point one | Proved |
| Uniqueness of the positive fixed point | Proved |
| Exact stopping-time recurrences | Proved conditional identities |
| Exact expansion and contraction properties | Proved |
| Exact inverse branches | Derived mathematical result |
| Surjectivity | Derived mathematical result |
| Exact affine-composition identity | Derived mathematical result |
| Diophantine cycle identity | Derived necessary condition |
| Negative average logarithmic drift | Heuristic model |
| Critical growth-branch frequency | Heuristic model |
| Original verification through 10⁹ | Reported finite computation |
| Original record trajectories | Reported computational records |
| Extended verification through 10¹¹ | Reported subsequent finite computation |
| Exact scaled-family conjugacy | Proved in related publication |
| Transfer of finite verification | Exact conditional consequence |
| Universal first-descent equivalence | Derived mathematical result |
| Universal convergence | Open |
| Global absence of additional cycles | Open |
| Global absence of divergent trajectories | Open |

The distinction between exact mathematical results, finite computational evidence, and probabilistic heuristics is essential.

---

## 71. Scientific Significance

The present research investigates a simple but nontrivial integer dynamical system with three residue-dependent branches.

The arithmetic transformation provides an alternative setting for studying Collatz-type convergence phenomena.

The original exhaustive computation reports convergence for one billion positive starting values.

The subsequent extended publication increases this boundary to one hundred billion starting values.

The detailed record trajectories demonstrate that:

- Long trajectories need not have the largest peaks.
- Very large temporary growth is possible.
- Increasing steps may substantially outnumber decreasing steps.
- Strong division steps can compensate for extended periods of growth.
- Finite computational convergence is compatible with complicated transient behavior.

The related scaled-family theorem establishes that the same normalized dynamics occur on infinitely many corresponding arithmetic domains.

The independent rediscovery, computational investigations, structural analysis, and officially attributed OEIS contributions constitute distinct aspects of the research.

---

## 72. Open Mathematical Problems

The following questions remain unresolved within the scope of the present research.

### Global reaching-one property

Does every positive integer eventually reach one?

### Additional periodic orbits

Does any positive periodic orbit other than the fixed point one exist?

### Divergent trajectories

Does any positive starting value generate a trajectory that grows without bound?

### Universal first descent

Does every starting value greater than one eventually have an iterate smaller than itself?

### Deterministic branch frequencies

Can the frequency of division branches be bounded rigorously along arbitrary trajectories?

### Stopping-time bounds

Can a general effective upper bound for the stopping time be established?

### Maximum intermediate-value bounds

Can the maximum intermediate value be bounded rigorously as a function of the starting value?

### Inverse-tree coverage

Does the complete inverse component of one contain every positive integer?

### Record growth

How do maximum stopping times and maximum intermediate values evolve as the finite computational boundary increases?

### Broader arithmetic families

Can similar mathematical methods establish convergence properties for other residue-dependent affine maps?

---

## 73. Conclusion

The present research investigates a ternary Collatz-type arithmetic map defined on all positive integers.

The transformation contains one division branch and two affine branches.

The unique positive fixed point is

$$
\boxed{1}
$$

The original article reports exhaustive computational verification through

$$
10^9
$$

The maximum stopping time in the original reported scan is

$$
\boxed{540}
$$

obtained from the starting value

$$
972{,}526{,}420
$$

The largest intermediate value in the original reported scan is

$$
\boxed{193{,}592{,}042{,}138{,}992{,}737}
$$

obtained from the starting value

$$
918{,}487{,}522
$$

at iteration 163.

The average logarithmic calculation gives a negative drift under the equal-residue heuristic.

This provides a probabilistic motivation for convergence but does not constitute a proof.

The subsequent extended computational publication reports verification through

$$
10^{11}
$$

The associated stopping-time sequence is currently recorded as OEIS A185023.

The historical priority of the original sequence registration belongs to Michel Lagneau, whose entry is dated February 4, 2012.

According to the research author's account, the 2026 investigation originated independently, without prior knowledge of the existing OEIS entry.

The independently generated sequence was submitted under A399797 and was reportedly accepted and published before being identified as equivalent to A185023.

The subsequent editorial consolidation retained A185023 as the official sequence identifier.

The duplicate-removal record dated September 30, 2026 documents the relationship between the two identifiers.

The contributions attributed to Farhad Banazadeh on September 15, 2026 include recursive stopping-time formulas, a C implementation, the global convergence conjecture, and extended computational verification through 10¹¹.

The related scaled-family article establishes exact algebraic conjugacy for infinitely many corresponding arithmetic domains.

The global convergence problem remains open.

---

## 74. Citation of the Present Research Article

Banazadeh, Farhad (2026).

**A Ternary (4k ± 1)/3 Collatz-Type Map: Definition, Heuristic Analysis, and Computational Verification up to 10⁹.**

Zenodo.

Manuscript dated August 30, 2026.

DOI: [10.5281/zenodo.22195652](https://doi.org/10.5281/zenodo.22195652).

### BibTeX

```bibtex
@misc{Banazadeh2026Ternary4kBase,
  author = {Banazadeh, Farhad},
  title = {A Ternary {$(4k \pm 1)/3$}
           Collatz-Type Map:
           Definition, Heuristic Analysis,
           and Computational Verification
           up to {$10^9$}},
  year = {2026},
  month = aug,
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22195652},
  url = {https://zenodo.org/records/22195652},
  note = {Original base-map research.
          Related OEIS sequence A185023.
          Former independent submission A399797}
}
```

---

## 75. Citation of the Extended Computational Research

Banazadeh, Farhad (2026).

**Extended Computational Verification of the Ternary (4k ± 1)/3 Collatz-Type Map up to 10¹¹: A 128-Bit Exhaustive Certification.**

Zenodo.

DOI: [10.5281/zenodo.22685074](https://doi.org/10.5281/zenodo.22685074).

### BibTeX

```bibtex
@misc{Banazadeh2026Ternary4kExtended,
  author = {Banazadeh, Farhad},
  title = {Extended Computational Verification
           of the Ternary {$(4k \pm 1)/3$}
           Collatz-Type Map up to {$10^{11}$}:
           A 128-Bit Exhaustive Certification},
  year = {2026},
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22685074},
  url = {https://zenodo.org/records/22685074},
  note = {Related to OEIS A185023.
          Independent rediscovery and subsequent
          extended computational investigation}
}
```

---

## 76. Citation of the Related Scaled-Family Research

Banazadeh, Farhad (2026).

**A Ternary (4k ± 1)/3 Collatz-Type Map and Its (4n ± 4ʳ)/3 Scaled Family.**

Zenodo.

DOI: [10.5281/zenodo.22228200](https://doi.org/10.5281/zenodo.22228200).

### BibTeX

```bibtex
@misc{Banazadeh2026Ternary4rScaled,
  author = {Banazadeh, Farhad},
  title = {A Ternary {$(4k \pm 1)/3$}
           Collatz-Type Map and Its
           {$(4n \pm 4^r)/3$} Scaled Family},
  year = {2026},
  month = sep,
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22228200},
  url = {https://zenodo.org/records/22228200},
  note = {Exact algebraic conjugacy and scaled
          arithmetic dynamics.
          Related OEIS sequence A185023.
          Former independent submission A399797}
}
```

---

## 77. Citation of the Original OEIS Sequence

Lagneau, Michel (2012).

**OEIS Sequence A185023.**

The On-Line Encyclopedia of Integer Sequences.

Original entry dated February 4, 2012.

With subsequent contributions by Farhad Banazadeh and other contributors.

[https://oeis.org/A185023](https://oeis.org/A185023)

### BibTeX

```bibtex
@misc{Lagneau2012A185023,
  author = {Lagneau, Michel},
  title = {OEIS Sequence A185023},
  year = {2012},
  month = feb,
  publisher = {OEIS Foundation Inc.},
  url = {https://oeis.org/A185023},
  note = {Original entry dated February 4, 2012.
          Includes subsequent contributions by
          Farhad Banazadeh dated September 15, 2026,
          and contributions by other researchers}
}
```

---

## 78. Citation of the OEIS Editorial Record

OEIS Foundation Inc. (2026).

**Deleted Sequences — September 2026.**

Historical editorial record connecting A399797 with A185023.

Recorded by Alois P. Heinz on September 30, 2026, at 14:53 EDT.

[Official archival source](https://oeis.org/wiki/Deleted_sequences#September_2026)

### BibTeX

```bibtex
@misc{OEIS2026A399797EditorialRecord,
  author = {{OEIS Foundation Inc.}},
  title = {Deleted Sequences:
           September 2026},
  year = {2026},
  month = sep,
  url = {https://oeis.org/wiki/Deleted_sequences#September_2026},
  note = {A399797, submitted by Farhad Banazadeh,
          recorded as a duplicate of A185023
          by Alois P. Heinz on September 30, 2026}
}
```

---

## 79. References

1. Banazadeh, F. (2026). *A Ternary (4k ± 1)/3 Collatz-Type Map: Definition, Heuristic Analysis, and Computational Verification up to 10⁹*. Zenodo. [DOI: 10.5281/zenodo.22195652](https://doi.org/10.5281/zenodo.22195652).

2. Banazadeh, F. (2026). *Extended Computational Verification of the Ternary (4k ± 1)/3 Collatz-Type Map up to 10¹¹: A 128-Bit Exhaustive Certification*. Zenodo. [DOI: 10.5281/zenodo.22685074](https://doi.org/10.5281/zenodo.22685074).

3. Banazadeh, F. (2026). *A Ternary (4k ± 1)/3 Collatz-Type Map and Its (4n ± 4ʳ)/3 Scaled Family*. Zenodo. [DOI: 10.5281/zenodo.22228200](https://doi.org/10.5281/zenodo.22228200).

4. Lagneau, M. (2012). *OEIS Sequence A185023*. The On-Line Encyclopedia of Integer Sequences. [A185023](https://oeis.org/A185023).

5. OEIS Foundation Inc. (2026). *Deleted Sequences — September 2026*. [Official editorial register](https://oeis.org/wiki/Deleted_sequences#September_2026).

6. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *The American Mathematical Monthly*, 92(1), 3–23. [DOI: 10.2307/2322189](https://doi.org/10.2307/2322189).

7. Banazadeh, F. (2026). *Ternary (4k ± 1)/3 Collatz-Type Map: Supplementary Computational Archive*. Computational materials accompanying the original research article.

8. The On-Line Encyclopedia of Integer Sequences. [A006369](https://oeis.org/A006369).

9. The On-Line Encyclopedia of Integer Sequences. [A006577](https://oeis.org/A006577).

10. The On-Line Encyclopedia of Integer Sequences. [A006666](https://oeis.org/A006666).

---

## 80. Acknowledgments and Historical Research Integrity

The research author acknowledges the original historical registration of OEIS A185023 by Michel Lagneau in 2012.

The contributions of T. D. Noe, Harvey P. Dale, Alois P. Heinz, and other contributors to the existing OEIS entry are also acknowledged.

The editorial work associated with the identification and consolidation of the equivalent independent submission is acknowledged.

The former identifier A399797 is retained in this documentation to preserve the historical provenance of the independent submission.

This repository does not attempt to reinstate the former identifier as an active OEIS entry.

It does not claim original authorship of A185023.

The purpose of the historical documentation is to distinguish the earlier registration from the independent mathematical reconstruction and subsequent scientific contributions.

The initial publication notification and subsequent editorial correspondence are described according to the research author's retained correspondence and personal account.

The public OEIS records provide the documentary basis for the original attribution, contributed material, and recorded duplicate removal.

Historical priority is acknowledged.

Independent research provenance is preserved.

Subsequent mathematical and computational contributions are explicitly attributed.

---

## 81. Author Information and Research Resources

**Farhad Banazadeh**

Independent Mathematical Researcher

- ORCID: [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- Email: [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)
- GitHub: [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- Research repository: [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)
- OEIS profile: [Farhad Banazadeh](https://oeis.org/wiki/User:Farhad_Banazadeh)
- Associated OEIS entry: [A185023](https://oeis.org/A185023)
- Historical independent submission: A399797
- Present base-map publication: [22195652](https://zenodo.org/records/22195652)
- Extended computational publication: [22685074](https://zenodo.org/records/22685074)
- Related scaled-family publication: [22228200](https://zenodo.org/records/22228200)

---

## 82. Keywords

Collatz-type map; generalized Collatz problem; ternary arithmetic dynamics; integer dynamical systems; modular arithmetic; residue-dependent affine transformations; division by three; multiplication by four; independent rediscovery; OEIS A185023; former OEIS A399797; OEIS contribution; historical research provenance; stopping times; total stopping times; maximum intermediate values; record trajectories; peak indices; branch frequencies; logarithmic drift; probabilistic contraction; geometric mean multiplier; critical growth frequency; exact affine composition; Diophantine cycle identities; inverse branches; inverse trees; functional graphs; fixed points; periodic orbits; computational number theory; exhaustive verification; one billion starting values; one hundred billion starting values; Numba-JIT; 128-bit arithmetic; computational reproducibility; SHA-256; algebraic conjugacy; powers of four; infinite scaled families; global convergence conjecture.

---

## 83. Final Scientific Statement

The original historical authorship of OEIS A185023 belongs to Michel Lagneau.

The independently developed 2026 research, former independent submission A399797, subsequent computational investigations, officially attributed OEIS contributions, and the mathematical development presented in this base-map research are attributed to Farhad Banazadeh.

The arithmetic domain is

$$
\boxed{D=\mathbb{N}^{+}}
$$

The unique positive fixed point is

$$
\boxed{T(1)=1}
$$

The original reported finite verification covers

$$
\boxed{1\leq n\leq10^9}
$$

The subsequent reported extended verification covers

$$
\boxed{1\leq n\leq10^{11}}
$$

The global reaching-one conjecture states that for every positive integer n, there exists a nonnegative integer j satisfying

$$
\boxed{T^j(n)=1}
$$

The finite computational evidence supports the conjecture.

Universal convergence remains an open mathematical problem.

---

**Original OEIS registration: A185023 (2012) • Independent rediscovery: Farhad Banazadeh (2026) • Former independent submission: A399797 • Official contributions: September 15, 2026 • Recorded duplicate removal: September 30, 2026 • Original verification: 10⁹ • Extended verification: 10¹¹ • Unique positive fixed point: 1 • Related infinite 4ʳ-scaled family • Global convergence open**

---
