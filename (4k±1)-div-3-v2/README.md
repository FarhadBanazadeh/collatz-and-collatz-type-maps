
# Extended Computational Verification of the Ternary (4k ± 1)/3 Collatz-Type Map up to 10¹¹

## A 128-Bit Exhaustive Certification

### Version 2 — V2

**Farhad Banazadeh — Independent Mathematical Researcher**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22685074.svg)](https://doi.org/10.5281/zenodo.22685074)
[![Version](https://img.shields.io/badge/Research%20Version-V2-blue)](https://doi.org/10.5281/zenodo.22685074)
[![OEIS](https://img.shields.io/badge/OEIS-A185023-blue)](https://oeis.org/A185023)
[![Former OEIS Registration](https://img.shields.io/badge/Former%20OEIS%20Registration-A399797-orange)](https://oeis.org/wiki/Deleted_sequences#September_2026)
[![Independent Rediscovery](https://img.shields.io/badge/Independent%20Rediscovery-2026-purple)](https://github.com/FarhadBanazadeh/sequence-computations)
[![OEIS Contributor](https://img.shields.io/badge/OEIS%20Contributor-Farhad%20Banazadeh-blue)](https://oeis.org/wiki/User:Farhad_Banazadeh)
[![Original Verification](https://img.shields.io/badge/Original%20Verification-10%5E9-brightgreen)](https://doi.org/10.5281/zenodo.22195652)
[![Extended Verification](https://img.shields.io/badge/Extended%20Verification-10%5E11-brightgreen)](https://doi.org/10.5281/zenodo.22685074)
[![Certified Starts](https://img.shields.io/badge/Combined%20Verified%20Starts-100%20Billion-brightgreen)](https://doi.org/10.5281/zenodo.22685074)
[![Additional Starts](https://img.shields.io/badge/Additional%20Certified%20Starts-99%20Billion-brightgreen)](https://doi.org/10.5281/zenodo.22685074)
[![Arithmetic](https://img.shields.io/badge/Extended%20Computation-128--Bit-blue)](https://doi.org/10.5281/zenodo.22685074)
[![Overflows](https://img.shields.io/badge/128--Bit%20Overflows-0-brightgreen)](https://doi.org/10.5281/zenodo.22685074)
[![Unresolved](https://img.shields.io/badge/Unresolved%20Starts-0-brightgreen)](https://doi.org/10.5281/zenodo.22685074)
[![Observed Attractor](https://img.shields.io/badge/Observed%20Attractor-1-brightgreen)](https://doi.org/10.5281/zenodo.22685074)
[![Language](https://img.shields.io/badge/Language-C11-blue)](https://doi.org/10.5281/zenodo.22685074)
[![Parallel Computing](https://img.shields.io/badge/POSIX%20Workers-4-blue)](https://doi.org/10.5281/zenodo.22685074)
[![Scaled Family](https://img.shields.io/badge/Scaled%20Family-4%5Er-purple)](https://doi.org/10.5281/zenodo.22228200)
[![Global Convergence](https://img.shields.io/badge/Global%20Convergence-Open-orange)](https://doi.org/10.5281/zenodo.22685074)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-black?logo=github)](https://github.com/FarhadBanazadeh)

---

## 1. Publication Information

| Publication information | Details |
|---|---|
| Author | Farhad Banazadeh |
| Research status | Independent mathematical research |
| Research version | V2 |
| Manuscript date | September 10, 2026 |
| Publication platform | Zenodo |
| Article DOI | [10.5281/zenodo.22685074](https://doi.org/10.5281/zenodo.22685074) |
| Zenodo record | [22685074](https://zenodo.org/records/22685074) |
| Previous base-map publication | [10.5281/zenodo.22195652](https://doi.org/10.5281/zenodo.22195652) |
| Related base publication record | [10.5281/zenodo.22195651](https://doi.org/10.5281/zenodo.22195651) |
| Related scaled-family article | [10.5281/zenodo.22228200](https://doi.org/10.5281/zenodo.22228200) |
| Associated OEIS sequence | [A185023](https://oeis.org/A185023) |
| Original OEIS author | Michel Lagneau |
| Original OEIS registration | February 4, 2012 |
| Independent rediscovery | Farhad Banazadeh, 2026 |
| Former independent OEIS submission | A399797 |
| Official OEIS contribution date | September 15, 2026 |
| Recorded duplicate removal | September 30, 2026 |
| OEIS editorial documentation | [September 2026 deleted sequences](https://oeis.org/wiki/Deleted_sequences#September_2026) |
| Mathematical domain | Ternary Collatz-type dynamical systems |
| Arithmetic domain | All positive integers |
| Research methodology | Exhaustive computational certification |
| Fundamental modulus | 3 |
| Affine multiplier | 4 |
| Number of arithmetic branches | 3 |
| Previous verification limit | 10⁹ |
| Extended verification limit | 10¹¹ |
| Previously verified starting values | 1,000,000,000 |
| Additional certified starting values | 99,000,000,000 |
| Combined verified starting values | 100,000,000,000 |
| Total scanned certificate steps | 2,325,729,627,461 |
| Orbit arithmetic | Unsigned 128-bit |
| Programming language | C11 |
| Computational architecture | Four POSIX worker threads |
| Principal computational source | `ternary_v3_u128.c` |
| Previously unresolved 64-bit cases | 158 |
| Final unresolved starting values | 0 |
| Final unsigned 128-bit overflows | 0 |
| Maximum certificate entry time | 548 |
| Largest observed peak | 1,030,251,791,629,144,029,921 |
| Reported wall-clock runtime | 45,956.016890 seconds |
| Unique positive fixed point | 1 |
| Global convergence conjecture | Open |
| ORCID | [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298) |
| Email | [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com) |
| GitHub | [FarhadBanazadeh](https://github.com/FarhadBanazadeh) |
| Research repository | [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations) |

### Original archival publication

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22685074.svg)](https://doi.org/10.5281/zenodo.22685074)

---

## 2. Research Overview

This research extends the exhaustive computational verification of the ternary (4k ± 1)/3 Collatz-type map from one billion to one hundred billion starting values.

The previous investigation reported computational verification that every positive integer not exceeding

$$
10^9
$$

eventually reaches the fixed point one.

The present investigation examines every additional starting value in the interval

$$
10^9\lt n\leq10^{11}
$$

The extension comprises exactly

$$
10^{11}-10^9=99{,}000{,}000{,}000
$$

additional starting values.

All additional starting values were reportedly computationally certified using unsigned 128-bit orbit arithmetic, with zero reported arithmetic overflows.

The combined result establishes the reported exhaustive finite computational verification through

$$
\boxed{10^{11}}
$$

The arithmetic map is associated with the stopping-time sequence [OEIS A185023](https://oeis.org/A185023).

The present investigation includes:

- Exhaustive examination of 99 billion additional starting values.
- Certificate-based trajectory termination.
- Exact unsigned 128-bit orbit arithmetic.
- Explicit arithmetic overflow protection.
- Resolution of all 158 previously unresolved 64-bit cases.
- Parallel computation using four POSIX worker threads.
- Aggregate statistics for more than 2.325 trillion arithmetic transformations.
- Maximum certificate entry-time analysis.
- Maximum intermediate-value analysis.
- Computational reproducibility.
- Independent rediscovery and historical OEIS attribution.
- Connection with an infinite family of scaled arithmetic domains.

Version 2 extends the computational verification of the original base map.

It does not introduce a different mathematical transformation.

The unrestricted global convergence conjecture remains open.

---

## 3. Historical Attribution, Independent Rediscovery, and OEIS Registration History

### 3.1. Original Historical OEIS Registration

The currently approved OEIS sequence associated with the arithmetic map investigated in this repository is

**[A185023](https://oeis.org/A185023).**

The original sequence was registered by

**[Michel Lagneau](https://oeis.org/wiki/User:Michel_Lagneau)**

on February 4, 2012.

The historical priority of this original OEIS registration is fully acknowledged.

The research author of the present repository, Farhad Banazadeh, does not claim original authorship of OEIS sequence A185023.

However, original historical registration and independent mathematical rediscovery are distinct scientific concepts.

The present research has its own independent mathematical and computational development history.

### 3.2. Independent Mathematical Origin of the Present Research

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

### 3.3. Initial Independent OEIS Submission Under A399797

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

### 3.4. Subsequent Editorial Identification of the Earlier Sequence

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

### 3.5. Official OEIS Documentary Record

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

### 3.6. Chronological Research History

| Date | Event | Attribution |
|---|---|---|
| February 4, 2012 | Original OEIS registration of A185023 | Michel Lagneau |
| February 6, 2012 | Comment relating the map to the classical Collatz problem | T. D. Noe |
| July 20, 2013 | Mathematica implementation | Harvey P. Dale |
| 2026 | Independent mathematical rediscovery | Farhad Banazadeh |
| 2026 | Original exhaustive computation through 10⁹ | Farhad Banazadeh |
| August 30, 2026 | Date of the original base-map manuscript | Farhad Banazadeh |
| September 1, 2026 | Date of the related scaled-family manuscript | Farhad Banazadeh |
| September 10, 2026 | Date of the extended V2 computational manuscript through 10¹¹ | Farhad Banazadeh |
| September 2026 | Independent OEIS submission and reported initial publication under A399797 | Farhad Banazadeh |
| September 15, 2026 | Officially attributed contributions within A185023 | Farhad Banazadeh |
| September 30, 2026 | Recorded removal of A399797 as a duplicate of A185023 | Alois P. Heinz |
| September 30, 2026 | Additional Maple implementation | Alois P. Heinz |

The initial publication and subsequent editorial correspondence are described according to the author's account and retained correspondence.

The original sequence attribution, contribution dates, and duplicate-removal record are documented in the corresponding OEIS materials.

### 3.7. Current Scientific Attribution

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
| Original base-map article | Farhad Banazadeh |
| Present extended computational article | Farhad Banazadeh |
| Related scaled-family article | Farhad Banazadeh |
| Exact conjugacy analysis | Farhad Banazadeh |
| Current approved OEIS identifier | A185023 |

The scientific role of the research author is therefore described as:

**Independent Rediscoverer, Mathematical Researcher, Computational Investigator, Research Author, and OEIS Contributor.**

### 3.8. Scientific Significance of Independent Rediscovery

Independent rediscovery occurs when separate mathematical investigations arrive at equivalent structures without prior knowledge of one another.

Historical priority remains with the earlier documented work.

Nevertheless, independent reconstruction, new mathematical results, computational extensions, and reproducibility materials constitute distinct research contributions.

The existence of an earlier sequence registration does not, by itself, establish that a subsequent researcher obtained the mathematical construction from that registration.

The present research is evaluated through its independently documented mathematical analysis, computational investigations, structural theorems, and officially attributed OEIS contributions.

No claim is made concerning absolute historical priority for every related mathematical construction in the broader literature.

### 3.9. Historical and Editorial Sources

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

## 4. Mathematical Definition of the Map

Let

$$
\mathbb{N}^{+}=\{1,2,3,\ldots\}
$$

The arithmetic domain is

$$
\boxed{D=\mathbb{N}^{+}}
$$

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

| Residue modulo 3 | Arithmetic transformation | Branch classification |
|---:|---|---|
| 0 | k / 3 | Division |
| 1 | (4k - 1) / 3 | Negative affine |
| 2 | (4k + 1) / 3 | Positive affine |

Every application of one branch counts as one elementary iteration.

Consecutive divisions by three are counted separately.

The definition is identical to that used in Version 1.

---

## 5. Arithmetic Closure and Quotient-Based Representation

The fundamental modular identity is

$$
4\equiv1\pmod3
$$

If the input is congruent to one modulo three, then

$$
4k-1\equiv0\pmod3
$$

If the input is congruent to two modulo three, then

$$
4k+1\equiv0\pmod3
$$

The division branch is integral by its defining residue condition.

Every selected numerator is divisible by three.

Every resulting quotient is positive.

Therefore,

$$
\boxed{T(\mathbb{N}^{+})\subseteq\mathbb{N}^{+}}
$$

Writing

$$
k=3m+r
$$

where

$$
r\in\{0,1,2\}
$$

gives the equivalent quotient-based representation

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

These formulas directly yield the associated OEIS stopping-time recurrences.

---

## 6. Fixed Point and Dynamical Behavior

The map possesses the fixed point

$$
T(1)=\frac{4-1}{3}=1
$$

Consequently,

$$
1\to1\to1\to\cdots
$$

For positive multiples of three,

$$
T(k)=\frac{k}{3}\lt k
$$

For integers congruent to one modulo three,

$$
T(k)-k=\frac{k-1}{3}
$$

This branch is strictly increasing whenever the current state is greater than one.

For integers congruent to two modulo three,

$$
T(k)-k=\frac{k+1}{3}
$$

This branch is strictly increasing throughout its positive domain.

Solving the fixed-point equation separately in each branch gives:

| Branch | Fixed-point equation | Solution |
|---|---|---|
| Division | k / 3 = k | 0 |
| Negative affine | (4k - 1) / 3 = k | 1 |
| Positive affine | (4k + 1) / 3 = k | -1 |

Only one belongs to the positive-integer domain.

Therefore,

$$
\boxed{1\text{ is the unique positive fixed point}}
$$

This exact result does not exclude hypothetical cycles of length greater than one.

---

## 7. Iteration and Orbit Notation

For a positive starting integer n, define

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

The complete forward orbit is

$$
n,T(n),T^2(n),T^3(n),\ldots
$$

The computational objective of Version 2 is to determine whether the orbit reaches the fixed point one, either directly or through entry into a previously verified interval.

---

## 8. Illustrative Trajectories

### Starting value 2

$$
2\to3\to1
$$

### Starting value 4

$$
4\to5\to7\to9\to3\to1
$$

### Starting value 8

$$
8\to11\to15\to5\to7\to9\to3\to1
$$

### Starting value 10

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

The trajectory beginning at ten requires 21 elementary iterations and reaches a maximum value of 129.

These examples illustrate that trajectories may undergo substantial growth before entering a contracting phase.

They are elementary illustrations derived directly from the defining map, rather than additional large-scale computational results.

---

## 9. Association with OEIS A185023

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

The sequence records stopping times, rather than the direct values of the arithmetic map.

The first ten terms are

    0, 2, 1, 5, 4, 3, 3, 7, 2, 21

The offset of the sequence is 1,2.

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

The OEIS sequence concerns full stopping times to one.

The Version 2 certificate computation instead measures entry times into the previously verified base interval.

These quantities must not be confused.

---

## 10. Official OEIS Contributions by Farhad Banazadeh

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

The present Version 2 article is the extended computational research associated with this contribution.

---

## 11. Recursive Stopping-Time Formulas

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

## 12. C Implementation Contributed to OEIS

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

## 13. The Ternary Stop-One Conjecture

The original research formulates the following conjecture.

**Conjecture — Banazadeh's ternary stop-one conjecture.**

Every positive integer eventually reaches the fixed point one under the ternary arithmetic map.

Formally,

$$
\boxed{
\forall n\in\mathbb{N}^{+},
\quad
\exists j\geq0:
\quad
T^j(n)=1
}
$$

The conjecture name follows the terminology used in the original manuscript.

It does not imply a claim of historical priority over earlier formulations of the equivalent arithmetic problem.

This conjecture concerns an infinite domain.

The present research provides exhaustive computational evidence over a large but finite interval.

It does not establish the unrestricted conjecture.

---

## 14. Previous Computational Verification — Version 1

The earlier investigation reported exhaustive computational verification over the interval

$$
1\leq n\leq10^9
$$

Every starting integer in this interval was reported to reach one.

The principal historical records were:

| Computational quantity | Version 1 result |
|---|---:|
| Verified starting values | 1,000,000,000 |
| Maximum full stopping time | 540 |
| Starting value attaining the maximum stopping time | 972,526,420 |
| Peak of the longest trajectory | 18,094,445,548,713 |
| Peak index of the longest trajectory | 92 |
| Largest observed peak | 193,592,042,138,992,737 |
| Starting value attaining the largest peak | 918,487,522 |
| Full stopping time of the highest-peak trajectory | 333 |
| Peak index of the highest-peak trajectory | 163 |

These results provide the verified base interval used in the present extension.

### Earlier publication

**A Ternary (4k ± 1)/3 Collatz-Type Map: Definition, Heuristic Analysis, and Computational Verification up to 10⁹**

[![Version 1 DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22195652.svg)](https://doi.org/10.5281/zenodo.22195652)

Associated Zenodo records:

- [10.5281/zenodo.22195651](https://doi.org/10.5281/zenodo.22195651)
- [10.5281/zenodo.22195652](https://doi.org/10.5281/zenodo.22195652)

---

## 15. Verified Base Interval

Define the base threshold

$$
\boxed{B=10^9}
$$

The earlier computational result reports the finite statement

$$
\forall n\in\{1,2,\ldots,B\},
\quad
\exists j\geq0:
\quad
T^j(n)=1
$$

The verified base interval is therefore

$$
\mathcal{B}=\{1,2,\ldots,10^9\}
$$

Any positive integer whose trajectory enters this interval is certified to reach one, provided that the earlier base verification is valid.

This observation forms the logical foundation of the computational extension.

---

## 16. Certificate Entry Time

For a starting integer greater than B, define the certificate entry time

$$
\boxed{
\tau_B(n)=\min\{j\geq0:T^j(n)\leq B\}
}
$$

whenever this minimum exists.

This quantity measures the number of iterations required to enter the previously verified base interval.

It is distinct from the full stopping time

$$
\sigma(n)=\min\{j\geq0:T^j(n)=1\}
$$

For a certified starting value, the two quantities satisfy

$$
\boxed{
\sigma(n)=\tau_B(n)+\sigma(T^{\tau_B(n)}(n))
}
$$

Consequently,

$$
\tau_B(n)\leq\sigma(n)
$$

The present extension measures certificate entry times rather than complete stopping times to one.

---

## 17. Certificate Extension Principle

Suppose that every positive integer not exceeding B has already been computationally verified to reach one.

Suppose further that a new starting value n satisfies

$$
T^j(n)\leq B
$$

for some nonnegative integer j.

Since the map preserves positivity,

$$
1\leq T^j(n)\leq B
$$

By the verified base result, there exists a nonnegative integer s such that

$$
T^s(T^j(n))=1
$$

Therefore,

$$
T^{j+s}(n)=1
$$

This establishes the certificate implication

$$
\boxed{
\tau_B(n)\lt\infty
\quad\Longrightarrow\quad
\exists j\geq0:T^j(n)=1
}
$$

under the previously verified base-interval premise.

The method avoids unnecessary recomputation of the already verified terminal portions of trajectories.

The certificate extension principle is an exact logical implication.

The validity of its application depends on the correctness of the underlying finite computations.

---

## 18. Exact Extension Interval

The new computational scan covers the inclusive interval

$$
1{,}000{,}000{,}001\leq n\leq100{,}000{,}000{,}000
$$

Its cardinality is

$$
N=100{,}000{,}000{,}000-1{,}000{,}000{,}001+1
$$

Therefore,

$$
\boxed{N=99{,}000{,}000{,}000}
$$

Every integer in this interval is included in the reported exhaustive computation.

The extension increases the upper verification limit by a factor of

$$
\frac{10^{11}}{10^9}=100
$$

Thus, the verified domain is enlarged by two orders of magnitude.

---

## 19. Computational Algorithm

The certificate computation follows the orbit of each starting value until it enters the verified base interval.

The conceptual algorithm is:

```text
For each starting integer n:

    Set k = n
    Set steps = 0
    Set peak = n

    While k > 1000000000:

        Determine k modulo 3

        If the residue is 0:
            k = k / 3

        Otherwise:

            Check the affine numerator for overflow

            If the residue is 1:
                k = (4*k - 1) / 3

            If the residue is 2:
                k = (4*k + 1) / 3

        Increment steps
        Update peak

    Certify n upon entry into the verified base interval
```

If an affine numerator cannot be represented in unsigned 128-bit arithmetic, the trajectory is recorded as unresolved instead of continuing with an invalid arithmetic value.

The actual implementation is supplied in the associated computational package.

---

## 20. Unsigned 128-Bit Arithmetic

The enlarged verification range produces trajectories whose intermediate values exceed the unsigned 64-bit integer limit.

The maximum unsigned 64-bit integer is

$$
U_{64}=2^{64}-1
$$

or exactly

$$
U_{64}=18{,}446{,}744{,}073{,}709{,}551{,}615
$$

The unsigned 128-bit integer limit is

$$
U_{128}=2^{128}-1
$$

or exactly

$$
U_{128}=340282366920938463463374607431768211455
$$

The computational implementation represents evolving orbit states and trajectory peaks using

```c
unsigned __int128
```

Starting values, interval endpoints, and aggregate counters are represented using 64-bit arithmetic.

The use of 128-bit arithmetic substantially enlarges the representable range of intermediate orbit values.

It does not provide unlimited arithmetic precision.

---

## 21. Arithmetic Overflow Protection

The affine branches require evaluation of

$$
4k-1
$$

or

$$
4k+1
$$

These intermediate numerators must remain within the representable arithmetic range before division by three is performed.

The implementation checks for overflow before evaluating the affine numerator.

If an overflow is detected, the corresponding starting integer is recorded in a dedicated overflow file.

The completed 128-bit computation reported

$$
\boxed{N_{\mathrm{overflow}}=0}
$$

The associated overflow-start file was reported to be empty.

This ensures that no starting value in the reported extension remained unresolved because of an unsigned 128-bit overflow.

---

## 22. Computational Implementation

The exhaustive verification program is implemented in C11.

The principal computational features include:

- Exact integer iteration.
- Unsigned 128-bit orbit arithmetic.
- Explicit affine-numerator overflow protection.
- Four POSIX worker threads.
- Fixed contiguous computational subintervals.
- Certificate-based trajectory termination.
- Aggregate branch counters.
- Maximum certificate entry-time tracking.
- Maximum trajectory-peak tracking.
- Separate recording of unresolved overflow starts.
- Machine-readable and plain-text computational summaries.

The principal source file is

```text
ternary_v3_u128.c
```

The internal source-code version designation does not change the publication version of this manuscript, which is organized here as V2.

---

## 23. Exhaustive Computational Results

The final computational run reported:

| Computational quantity | Result |
|---|---:|
| First starting value | 1,000,000,001 |
| Last starting value | 100,000,000,000 |
| Verified base threshold | 1,000,000,000 |
| Total tested starting values | 99,000,000,000 |
| Total certified starting values | 99,000,000,000 |
| Unresolved starting values | 0 |
| Unsigned 128-bit overflows | 0 |
| Worker threads | 4 |
| Total scanned steps | 2,325,729,627,461 |

The reported certification rate is

$$
\frac{99{,}000{,}000{,}000}{99{,}000{,}000{,}000}=1
$$

Thus,

$$
\boxed{\text{Certification rate}=100\%}
$$

Every tested starting value entered the previously verified base interval.

---

## 24. Aggregate Branch Statistics

The exhaustive computation recorded the following branch counts before entry into the verified base interval.

| Branch | Residue class | Total count |
|---|---|---:|
| k / 3 | 0 modulo 3 | 775,245,501,562 |
| (4k - 1) / 3 | 1 modulo 3 | 775,235,824,695 |
| (4k + 1) / 3 | 2 modulo 3 | 775,248,301,204 |
| Total | All residue classes | 2,325,729,627,461 |

The branch totals satisfy the exact arithmetic identity

$$
775245501562+775235824695
$$

$$
+775248301204=2325729627461
$$

All three branch counts are extremely close to one third of the total scanned steps.

The observed near-equidistribution is a descriptive computational property of the extension scan.

It is not used as a proof of convergence or as evidence of independence between successive residue classes.

---

## 25. Empirical Residue-Class Frequencies

As a supplementary arithmetic analysis, define the total number of scanned steps by

$$
S=2325729627461
$$

Let

$$
C_0=775245501562
$$

$$
C_1=775235824695
$$

$$
C_2=775248301204
$$

The empirical branch frequencies are

$$
p_0=\frac{C_0}{S}
$$

$$
p_1=\frac{C_1}{S}
$$

$$
p_2=\frac{C_2}{S}
$$

Their sum is exactly

$$
p_0+p_1+p_2=1
$$

The largest difference between any two branch counts is

$$
C_2-C_1=12{,}476{,}509
$$

Relative to the total number of scanned steps, this difference is approximately

$$
\frac{12476509}{2325729627461}
\approx5.36\times10^{-6}
$$

Thus, the aggregate branch frequencies are extremely close to the uniform distribution.

These statistics concern the scanned certificate segments.

They do not necessarily represent the residue frequencies of every individual trajectory.

---

## 26. Mean Number of Scanned Steps

The aggregate results imply that the mean number of certificate steps per starting value is

$$
\overline{\tau}_B=
\frac{2325729627461}{99000000000}
$$

Numerically,

$$
\boxed{
\overline{\tau}_B\approx23.4922184592
}
$$

This quantity measures the average number of iterations required to enter the verified base interval for the additional 99 billion starting values.

It is derived directly from the aggregate counters reported in the manuscript.

It is not the average full stopping time to one.

---

## 27. Maximum Certificate Entry-Time Record

The largest observed certificate entry time was

$$
\boxed{
\tau_{10^9}(58528894046)=548
}
$$

The corresponding starting integer was

$$
\boxed{n=58{,}528{,}894{,}046}
$$

The largest value encountered along this certificate segment was

$$
\boxed{30{,}589{,}364{,}851{,}501{,}665}
$$

| Record property | Value |
|---|---:|
| Starting integer | 58,528,894,046 |
| Certificate entry time | 548 |
| Maximum value before base entry | 30,589,364,851,501,665 |

The value 548 is the maximum steps-to-base record of the extension scan.

It must not be interpreted as the maximum full stopping time to one.

---

## 28. Largest Observed Trajectory Peak

The largest value observed in the entire extension scan was

$$
\boxed{
P_{\max}=1030251791629144029921
}
$$

In grouped decimal notation,

$$
P_{\max}=1{,}030{,}251{,}791{,}629{,}144{,}029{,}921
$$

This peak was attained by the starting integer

$$
\boxed{n=72{,}496{,}238{,}260}
$$

at iteration

$$
\boxed{j=168}
$$

The corresponding certificate segment contained 364 iterations before entering the verified base interval.

| Record property | Value |
|---|---:|
| Starting integer | 72,496,238,260 |
| Largest observed peak | 1,030,251,791,629,144,029,921 |
| Iteration attaining the peak | 168 |
| Certificate entry time | 364 |

The peak demonstrates that trajectories can reach values many orders of magnitude larger than their starting integers.

---

## 29. Consolidated Version 2 Record Table

| Statistic | Maximum certificate entry-time record | Maximum peak record |
|---|---:|---:|
| Starting integer | 58,528,894,046 | 72,496,238,260 |
| Certificate entry time | 548 | 364 |
| Certificate peak | 30,589,364,851,501,665 | 1,030,251,791,629,144,029,921 |
| Peak iteration | Not specified here | 168 |
| Verified base entry | Yes | Yes |
| Eventual reaching of one | Inherited from V1 | Inherited from V1 |

The two records measure different aspects of the arithmetic dynamics.

The longest certificate segment does not necessarily produce the largest intermediate value.

---

## 30. Arithmetic Significance of the Peak Record

The largest observed peak exceeds the maximum unsigned 64-bit integer:

$$
P_{\max}\gt2^{64}-1
$$

More precisely,

$$
2^{69}\lt P_{\max}\lt2^{70}
$$

Therefore, representing this orbit state requires at least 70 unsigned binary bits.

This provides a concrete mathematical explanation for the failure of unsigned 64-bit arithmetic to represent all trajectories in the enlarged verification interval.

The observed peak is representable in unsigned 128-bit arithmetic.

The required bit length is a direct arithmetic consequence of the reported peak value.

---

## 31. Comparison with the Previous Peak Record

The earlier computation through 10⁹ reported the maximum peak

$$
P_{\mathrm{V1}}=193592042138992737
$$

The extension scan reported

$$
P_{\mathrm{V2}}=1030251791629144029921
$$

The ratio is approximately

$$
\frac{P_{\mathrm{V2}}}{P_{\mathrm{V1}}}
\approx5.32\times10^3
$$

Thus, the largest peak reported in Version 2 is approximately 5,320 times the earlier peak record.

| Record | V1 | V2 |
|---|---:|---:|
| Upper verification limit | 10⁹ | 10¹¹ |
| Largest observed peak | 193,592,042,138,992,737 | 1,030,251,791,629,144,029,921 |
| Starting value of peak record | 918,487,522 | 72,496,238,260 |

The comparison illustrates the importance of expanding the arithmetic range when extending exhaustive trajectory computations.

---

## 32. Resolution of the Earlier 64-Bit Overflow Cases

An earlier unsigned 64-bit implementation processed the same extension interval.

That computation reported 158 unresolved trajectories because of limitations of the unsigned 64-bit arithmetic implementation.

These unresolved cases were arithmetic limitations, not mathematical counterexamples.

The subsequent unsigned 128-bit computation reported:

| Computational property | Earlier 64-bit scan | Final 128-bit scan |
|---|---:|---:|
| Tested starting values | 99,000,000,000 | 99,000,000,000 |
| Unresolved trajectories | 158 | 0 |
| Maximum steps-to-base record | 548 | 548 |
| Starting value of entry-time record | 58,528,894,046 | 58,528,894,046 |

All previously unresolved cases were certified in the final 128-bit computation.

Both implementations agree on the maximum certificate entry-time record.

The 128-bit implementation additionally reveals the much larger trajectory peak that cannot be represented in unsigned 64-bit arithmetic.

---

## 33. Computational Runtime and Performance

The reported wall-clock runtime was

$$
t=45956.016890\text{ seconds}
$$

This corresponds approximately to

**12 hours, 45 minutes, 56 seconds.**

The reported average processing rate was approximately

$$
2{,}154{,}234
$$

starting values per second.

| Performance property | Result |
|---|---|
| Computational platform | MacBook Pro |
| Worker threads | 4 |
| Wall-clock runtime | 45,956.016890 seconds |
| Approximate runtime | 12 h 45 min 56 s |
| Reported average processing rate | 2,154,234 starts/s |
| Total scanned steps | 2,325,729,627,461 |

The reported computation uses certificate-based termination to avoid recomputing previously verified orbit tails.

The aggregate elementary-step throughput derived from the reported counters and runtime is approximately

$$
\frac{2325729627461}{45956.016890}
\approx5.06\times10^7
$$

scanned elementary iterations per second.

This is an aggregate throughput estimate across the computational workers.

---

## 34. Combined Exhaustive Verification Through 10¹¹

The earlier computation reports convergence to one for every positive integer satisfying

$$
1\leq n\leq10^9
$$

The present computation reports entry into the verified base interval for every positive integer satisfying

$$
10^9\lt n\leq10^{11}
$$

The two integer intervals are disjoint, and their union is

$$
[1,10^9]\cup(10^9,10^{11}]=[1,10^{11}]
$$

Combining the two computational results, every positive integer satisfying

$$
1\leq n\leq10^{11}
$$

eventually reaches the fixed point one.

Equivalently,

$$
\boxed{
\forall n\in\{1,\ldots,10^{11}\},
\quad
\exists j\geq0:T^j(n)=1
}
$$

The combined verified domain contains exactly

$$
\boxed{100{,}000{,}000{,}000}
$$

positive starting integers.

The final conclusion depends on the validity of both the earlier base computation and the present exhaustive certificate extension.

This is an exhaustive finite computational result, not a proof of unrestricted global convergence.

---

## 35. Implications for Nontrivial Cycles

The combined finite verification excludes any nontrivial positive cycle containing at least one integer in the verified interval, provided that both computational verifications are correct.

Indeed, every positive integer not exceeding 10¹¹ is computationally certified to reach the fixed point one.

A nontrivial cycle cannot contain such an integer.

Consequently, any hypothetical nontrivial positive cycle must satisfy

$$
\boxed{\min(C)\gt10^{11}}
$$

where C denotes the set of integers belonging to that cycle.

This is a finite computational exclusion criterion.

It does not exclude hypothetical cycles lying entirely above the verified interval.

---

## 36. Implications for Hypothetical Divergent Orbits

Any hypothetical divergent orbit must begin outside the verified interval.

Furthermore, it cannot subsequently enter that interval.

Otherwise, convergence to one would follow from the combined finite verification.

Thus, a hypothetical divergent orbit would necessarily satisfy

$$
\boxed{T^j(n)\gt10^{11}}
$$

for every nonnegative integer j.

The finite computation does not establish that such an orbit is impossible.

---

## 37. Distinction Between Certificate Steps and Full Stopping Times

The following quantities must be distinguished:

| Quantity | Definition |
|---|---|
| Certificate entry time | Number of iterations required to reach the verified base interval |
| Full stopping time | Number of iterations required to reach one |
| Certificate peak | Largest value encountered during the scanned certificate segment |
| Full trajectory peak | Largest value encountered before reaching one |

The Version 1 record of 540 iterations concerns full stopping time.

The Version 2 record of 548 iterations concerns certificate entry time.

These two records therefore measure different dynamical quantities.

The maximum full stopping time over the enlarged interval is not reported by the present certificate scan.

The certificate computation must not be interpreted as a complete tabulation of OEIS A185023 through 10¹¹.

It certifies the existence of finite stopping times throughout the reported interval, conditional on the validity of the base computation.

---

## 38. Exact Bounds for Full Stopping Times

The following supplementary consequence follows from the reported Version 1 and Version 2 records.

For every certified starting value in the extension interval,

$$
\sigma(n)=\tau_B(n)+\sigma(T^{\tau_B(n)}(n))
$$

The maximum reported certificate entry time is

$$
\tau_B(n)\leq548
$$

The maximum reported full stopping time within the base interval is

$$
\sigma(m)\leq540
$$

Consequently,

$$
\sigma(n)\leq548+540
$$

Therefore, conditional on the correctness of both reported computational results,

$$
\boxed{\sigma(n)\leq1088}
$$

for every positive starting value not exceeding 10¹¹.

This is a derived upper bound, not an observed maximum full stopping-time record.

It does not imply that any trajectory actually requires 1,088 iterations.

---

## 39. Exact Relationship Between Certificate Peaks and Full Peaks

Define the certificate peak by

$$
P_B(n)=\max_{0\leq j\leq\tau_B(n)}T^j(n)
$$

Let the certificate entry state be

$$
y=T^{\tau_B(n)}(n)
$$

The full trajectory peak satisfies

$$
\boxed{P(n)=\max(P_B(n),P(y))}
$$

Since y belongs to the previously verified base interval,

$$
P(y)\leq P_{\mathrm{V1}}
$$

The reported maximum certificate peak satisfies

$$
P_{\mathrm{V2}}\gt P_{\mathrm{V1}}
$$

Consequently, if the reported V1 and V2 peak maxima are correct, the maximum full trajectory peak over the combined verified interval is also

$$
\boxed{
1030251791629144029921
}
$$

This conclusion follows because no omitted terminal segment within the verified base interval can exceed the previously reported V1 peak maximum.

Unlike the full stopping-time maximum, the combined full trajectory peak maximum can therefore be recovered from the two reported peak records.

---

## 40. Probabilistic Logarithmic Contraction

The original base-map investigation introduces an approximate multiplicative model.

The three asymptotic branch multipliers are

$$
\frac13,\qquad\frac43,\qquad\frac43
$$

Under an equal-residue assumption, the expected logarithmic increment is

$$
\delta=
\frac13\log\left(\frac13\right)
+
\frac23\log\left(\frac43\right)
$$

Equivalently,

$$
\delta=\frac23\log4-\log3
$$

Numerically,

$$
\boxed{\delta\approx-0.1744160479}
$$

The idealized geometric mean multiplier is

$$
G=\exp(\delta)
$$

Therefore,

$$
\boxed{G=\frac{4^{2/3}}{3}}
$$

and

$$
G\approx0.8399473666
$$

The idealized arithmetic mean multiplier is

$$
E[M]=
\frac13\cdot\frac13+
\frac23\cdot\frac43
$$

Thus,

$$
\boxed{E[M]=1}
$$

The geometric mean nevertheless predicts contraction.

The aggregate near-equidistribution observed in Version 2 is consistent with the equal-residue model.

However, aggregate branch statistics do not prove that every deterministic trajectory exhibits the same residue frequencies.

The logarithmic model remains heuristic.

---

## 41. Critical Growth-Branch Frequency

Let p denote the fraction of affine steps in an idealized orbit segment.

The corresponding division-step fraction is

$$
1-p
$$

The approximate average logarithmic increment is

$$
\mu(p)=p\log4-\log3
$$

The critical balance occurs when

$$
\mu(p)=0
$$

Therefore,

$$
\boxed{
p_c=\frac{\log3}{\log4}
}
$$

Numerically,

$$
p_c\approx0.7924812504
$$

The approximate logarithmic drift is negative whenever

$$
p\lt p_c
$$

The combined empirical affine-branch fraction in Version 2 is

$$
p_{\mathrm{V2}}=
\frac{775235824695+775248301204}
{2325729627461}
$$

This fraction is extremely close to two thirds.

It lies below the idealized critical growth threshold.

This comparison is consistent with the contraction heuristic but is not a proof of universal convergence.

---

## 42. Exact Affine Composition and Cycle Identity

As a supplementary structural result, every elementary step can be written as

$$
3x_{j+1}=b_jx_j+c_j
$$

where

$$
(b_j,c_j)\in\{(1,0),(4,-1),(4,+1)\}
$$

For an orbit segment of length L containing m affine steps, repeated substitution gives

$$
3^Lx_L=
4^mx_0+
\sum_{j=0}^{L-1}
3^jc_j
\prod_{i=j+1}^{L-1}b_i
$$

An empty product is defined to be one.

If the orbit is periodic, then

$$
x_L=x_0
$$

and hence

$$
\boxed{
(3^L-4^m)x_0=
\sum_{j=0}^{L-1}
3^jc_j
\prod_{i=j+1}^{L-1}b_i
}
$$

For every positive cycle length,

$$
3^L\neq4^m
$$

Therefore, each prescribed finite branch word determines at most one candidate initial state for a periodic orbit.

That candidate must satisfy positivity, integrality, and every prescribed residue-class condition.

The cycle identity is an exact necessary condition.

It does not establish the global absence of additional cycles.

---

## 43. Exact Inverse Branches

Let y be a positive target state.

The division predecessor is

$$
x=3y
$$

and exists for every positive target.

The negative affine predecessor is

$$
x=\frac{3y+1}{4}
$$

and exists precisely when

$$
y\equiv1\pmod4
$$

The positive affine predecessor is

$$
x=\frac{3y-1}{4}
$$

and exists precisely when

$$
y\equiv3\pmod4
$$

The complete inverse classification is:

| Target residue modulo 4 | Division predecessor | Additional affine predecessor |
|---:|---|---|
| 0 | 3y | None |
| 1 | 3y | (3y + 1) / 4 |
| 2 | 3y | None |
| 3 | 3y | (3y - 1) / 4 |

Every positive integer has at least one predecessor.

Every odd positive integer has exactly two predecessors.

Every even positive integer has exactly one predecessor.

The map is therefore surjective on the positive integers.

These structural properties are unchanged between Version 1 and Version 2.

---

## 44. Compilation and Reproducibility

The final computational source can be compiled on a compatible system using Clang.

```bash
clang -O3 -march=native -std=c11 -pthread \
  ternary_v3_u128.c -o ternary_v3_u128
```

The implementation requires:

- A compatible C11 compiler.
- Support for unsigned 128-bit integer arithmetic.
- POSIX thread support.
- Sufficient computational resources for exhaustive scanning.

The type

```c
unsigned __int128
```

is a compiler extension rather than a standard ISO C fixed-width integer type.

Compatible Clang and GCC toolchains provide support for this arithmetic type on suitable architectures.

---

## 45. Exact Computational Execution Command

The final exhaustive computation was reportedly executed using the following command:

```bash
./ternary_v3_u128 \
  --start 1000000001 \
  --end 100000000000 \
  --threads 4 \
  --mode certificate \
  --prefix scan_1e9_to_1e11_u128
```

The certificate threshold defaults to

$$
B=10^9
$$

The program stops each successfully certified trajectory upon its first entry into the verified base interval.

Accordingly, the output field

```text
reached_one=0
```

is expected under the documented certificate-mode counting convention.

It does not indicate failure of the convergence verification.

The relevant success criterion is the number of certified starting values entering the verified base interval.

---

## 46. Computational Archive Contents

According to the manuscript, the accompanying computational package contains:

- Final C source code: `ternary_v3_u128.c`.
- Machine-readable computational summaries.
- Plain-text computational summaries.
- Computational interval and threshold information.
- Worker-thread configuration.
- Tested and certified starting-value counts.
- Aggregate branch statistics.
- Runtime information.
- Maximum certificate entry-time record.
- Maximum trajectory-peak record.
- Overflow-start file.

The overflow-start file was reported to be empty.

These materials support examination and independent reproduction of the reported exhaustive computation.

The canonical archival reference is

[Zenodo record 22685074](https://zenodo.org/records/22685074).

---

## 47. Supplementary Python Arbitrary-Precision Reference Implementation

The following independent reference implementation is provided for mathematical consistency checks, representative trajectory verification, certificate entry-time calculations, and individual record verification.

It uses Python arbitrary-precision integers.

It is not the original C11 production implementation.

```python
from fractions import Fraction


BASE = 10 ** 9
LIMIT = 10 ** 11


def step(n):
    if not isinstance(n, int) or n < 1:
        raise ValueError("Expected a positive integer.")

    residue = n % 3

    if residue == 0:
        return n // 3

    if residue == 1:
        return (4 * n - 1) // 3

    return (4 * n + 1) // 3


def orbit_statistics(
    n,
    threshold=1,
    max_steps=1000000
):
    if not isinstance(n, int) or n < 1:
        raise ValueError("Invalid starting value.")

    if not isinstance(threshold, int) or threshold < 1:
        raise ValueError("Invalid threshold.")

    if not isinstance(max_steps, int) or max_steps < 0:
        raise ValueError("Invalid step limit.")

    start = n
    steps = 0
    peak = n
    peak_step = 0

    counts = [0, 0, 0]

    trajectory = [n]
    seen = {n}

    while n > threshold:

        if steps >= max_steps:
            raise RuntimeError(
                "Step limit reached: unresolved orbit."
            )

        residue = n % 3
        counts[residue] += 1

        n = step(n)
        steps += 1

        trajectory.append(n)

        if n > peak:
            peak = n
            peak_step = steps

        if n > threshold and n in seen:
            raise RuntimeError(
                "Repeated state detected."
            )

        seen.add(n)

    return {
        "start": start,
        "threshold": threshold,
        "terminal": n,
        "steps": steps,
        "peak": peak,
        "peak_step": peak_step,
        "peak_bit_length": peak.bit_length(),
        "peak_ratio": Fraction(peak, start),
        "division_steps": counts[0],
        "negative_affine_steps": counts[1],
        "positive_affine_steps": counts[2],
        "trajectory": trajectory,
    }


def stopping_time(n):
    return orbit_statistics(
        n,
        threshold=1
    )["steps"]


def certificate_statistics(n, base=BASE):
    return orbit_statistics(
        n,
        threshold=base
    )


def predecessors(y):
    if not isinstance(y, int) or y < 1:
        raise ValueError("Invalid target.")

    result = {3 * y}

    if y % 4 == 1:
        result.add((3 * y + 1) // 4)

    elif y % 4 == 3:
        result.add((3 * y - 1) // 4)

    return result


def verify_small_examples():

    expected = [
        0, 2, 1, 5, 4,
        3, 3, 7, 2, 21
    ]

    calculated = [
        stopping_time(n)
        for n in range(1, 11)
    ]

    assert calculated == expected

    result = orbit_statistics(10)

    assert result["steps"] == 21
    assert result["peak"] == 129
    assert result["terminal"] == 1

    print("Small trajectory checks passed.")


def verify_oeis_recurrences(limit=1000):

    for n in range(1, limit + 1):

        assert stopping_time(3 * n) == (
            stopping_time(n) + 1
        )

        assert stopping_time(3 * n + 1) == (
            stopping_time(4 * n + 1) + 1
        )

    for n in range(limit + 1):

        assert stopping_time(3 * n + 2) == (
            stopping_time(4 * n + 3) + 1
        )

    print("OEIS recurrence checks passed.")


def verify_inverse_branches(limit=10000):

    for y in range(1, limit + 1):

        pred = predecessors(y)

        assert len(pred) == 1 + (y % 2)

        for x in pred:
            assert step(x) == y

    print("Inverse-branch checks passed.")


def verify_v1_records():

    longest = orbit_statistics(972526420)

    assert longest["steps"] == 540
    assert longest["peak"] == 18094445548713
    assert longest["peak_step"] == 92
    assert longest["terminal"] == 1

    assert longest["division_steps"] == 127
    assert longest["negative_affine_steps"] == 206
    assert longest["positive_affine_steps"] == 207

    highest = orbit_statistics(918487522)

    assert highest["steps"] == 333

    assert highest["peak"] == (
        193592042138992737
    )

    assert highest["peak_step"] == 163
    assert highest["terminal"] == 1

    assert highest["division_steps"] == 84
    assert highest["negative_affine_steps"] == 123
    assert highest["positive_affine_steps"] == 126

    print("Version 1 record checks passed.")


def verify_v2_records():

    longest = certificate_statistics(
        58528894046
    )

    assert longest["steps"] == 548

    assert longest["peak"] == (
        30589364851501665
    )

    assert 1 <= longest["terminal"] <= BASE

    highest = certificate_statistics(
        72496238260
    )

    assert highest["steps"] == 364

    assert highest["peak"] == (
        1030251791629144029921
    )

    assert highest["peak_step"] == 168

    assert highest["peak_bit_length"] == 70

    assert 1 <= highest["terminal"] <= BASE

    print("Version 2 record checks passed.")

    return longest, highest


def verify_certificate_identity(n):

    certificate = certificate_statistics(n)

    entry = certificate["terminal"]

    tail = orbit_statistics(entry)

    full = orbit_statistics(n)

    assert full["terminal"] == 1

    assert full["steps"] == (
        certificate["steps"] + tail["steps"]
    )

    assert full["peak"] == max(
        certificate["peak"],
        tail["peak"]
    )

    return full


def verify_aggregate_counters():

    division = 775245501562

    negative = 775235824695

    positive = 775248301204

    total = 2325729627461

    starts = 99000000000

    assert division + negative + positive == total

    assert LIMIT - BASE == starts

    mean = Fraction(total, starts)

    frequencies = [
        Fraction(division, total),
        Fraction(negative, total),
        Fraction(positive, total),
    ]

    assert sum(frequencies) == 1

    print("Aggregate counter checks passed.")

    print("Mean certificate steps:", float(mean))

    print(
        "Branch frequencies:",
        [float(p) for p in frequencies]
    )


def finite_certificate_scan(
    start,
    end,
    base=BASE
):
    if start <= base or end < start:
        raise ValueError("Invalid scan interval.")

    certified = 0

    total_steps = 0

    branch_counts = [0, 0, 0]

    max_steps = -1
    max_steps_start = None

    max_peak = -1
    max_peak_start = None
    max_peak_step = None

    for n in range(start, end + 1):

        result = certificate_statistics(
            n,
            base
        )

        certified += 1

        total_steps += result["steps"]

        branch_counts[0] += (
            result["division_steps"]
        )

        branch_counts[1] += (
            result["negative_affine_steps"]
        )

        branch_counts[2] += (
            result["positive_affine_steps"]
        )

        if result["steps"] > max_steps:

            max_steps = result["steps"]

            max_steps_start = n

        if result["peak"] > max_peak:

            max_peak = result["peak"]

            max_peak_start = n

            max_peak_step = result["peak_step"]

    assert sum(branch_counts) == total_steps

    return {
        "start": start,
        "end": end,
        "base": base,
        "certified": certified,
        "total_steps": total_steps,
        "branch_counts": branch_counts,
        "maximum_certificate_steps": max_steps,
        "maximum_certificate_steps_start": (
            max_steps_start
        ),
        "maximum_peak": max_peak,
        "maximum_peak_start": max_peak_start,
        "maximum_peak_step": max_peak_step,
    }


if __name__ == "__main__":

    verify_small_examples()

    verify_oeis_recurrences()

    verify_inverse_branches()

    verify_v1_records()

    verify_v2_records()

    verify_aggregate_counters()

    for n in (
        58528894046,
        72496238260
    ):

        result = verify_certificate_identity(n)

        print(
            "Certificate identity verified:",
            n,
            result["steps"],
            result["peak"]
        )

    small_scan = finite_certificate_scan(
        BASE + 1,
        BASE + 1000
    )

    assert small_scan["certified"] == 1000

    print("Small certificate scan:", small_scan)

    print("All requested reference checks completed.")
```

The reference implementation includes explicit repeated-state detection and a finite step limit.

Reaching the step limit is classified as an unresolved computation rather than proof of divergence.

---

## 48. Expected Reference Verification Results

The supplementary reference implementation is designed to check:

- Elementary arithmetic trajectories.
- The first ten stopping-time terms associated with OEIS A185023.
- Recursive stopping-time formulas.
- Exact inverse-branch identities.
- Both Version 1 record-producing trajectories.
- Both Version 2 record-producing certificate segments.
- Exact peak values.
- Peak iteration indices.
- The 70-bit requirement of the Version 2 peak.
- Aggregate branch-count identities.
- Mean certificate entry time.
- Exact decomposition of full stopping times.
- Exact decomposition of full trajectory peaks.
- A small certificate scan above the base threshold.

If all assertions succeed, the expected messages include:

```text
Small trajectory checks passed.
OEIS recurrence checks passed.
Inverse-branch checks passed.
Version 1 record checks passed.
Version 2 record checks passed.
Aggregate counter checks passed.
All requested reference checks completed.
```

Verification of individual record-producing trajectories establishes their individual arithmetic statistics.

It does not independently establish that they are maximum records over the complete 99-billion-start extension interval.

The supplementary implementation is not intended as a performance replacement for the archived production program.

---

## 49. Relationship with the Infinite 4ʳ-Scaled Family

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

## 50. Explicit Scaled Branch Structure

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

## 51. Transfer of the Extended Finite Verification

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

The extended scaled verification set can be defined by

$$
F_r=\{4^rk:1\leq k\leq10^{11}\}
$$

Its cardinality is

$$
\boxed{|F_r|=100{,}000{,}000{,}000}
$$

for every nonnegative integer r.

These results are inherited through exact algebraic conjugacy.

They do not represent separately executed exhaustive scans at every scaling level.

---

## 52. Preservation of Orbit Statistics Under Scaling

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

## 53. Transfer of Certificate Statistics Under Scaling

The verified base threshold at scaling level r is

$$
B_r=4^rB
$$

where

$$
B=10^9
$$

The scaled certificate entry time is

$$
\tau_{B_r}^{(r)}(x)=
\min\{j\geq0:T_r^j(x)\leq B_r\}
$$

For corresponding states,

$$
x=4^rk
$$

the exact conjugacy implies

$$
\boxed{
\tau_{B_r}^{(r)}(4^rk)=\tau_B(k)
}
$$

The corresponding certificate peak satisfies

$$
\boxed{
P_{B_r}^{(r)}(4^rk)=4^rP_B(k)
}
$$

Consequently, the maximum certificate entry-time record remains

$$
548
$$

at every scaling level.

Its corresponding starting value is

$$
4^r\cdot58528894046
$$

The scaled maximum certificate peak is

$$
4^r\cdot1030251791629144029921
$$

Its corresponding starting value is

$$
4^r\cdot72496238260
$$

The peak index remains 168.

The corresponding certificate entry time remains 364.

These are exact transported records, conditional on the correctness of the base computational records.

They are not independent scaled production computations.

The 128-bit arithmetic used in the base computation does not necessarily suffice for arbitrarily large scaling exponents.

---

## 54. Research Contributions

The principal contributions of Version 2 include:

- Extension of the finite verification limit from 10⁹ to 10¹¹.
- Exhaustive examination of 99 billion additional starting values.
- Application of a verified-base certificate strategy.
- Implementation of unsigned 128-bit orbit arithmetic.
- Explicit arithmetic overflow protection.
- Resolution of all 158 previously unresolved 64-bit cases.
- Certification of every additional starting integer.
- Recording of more than 2.325 trillion scanned iterations.
- Determination of the maximum certificate entry-time record.
- Determination of a substantially larger trajectory-peak record.
- Documentation of aggregate residue-dependent branch statistics.
- Provision of computational source code and result summaries.
- Combined exhaustive finite verification through 10¹¹.
- Officially attributed computational contributions within OEIS A185023.
- Transfer of the extended verification to corresponding scaled domains through exact algebraic conjugacy.

The contribution is primarily computational and does not claim a new unrestricted global convergence theorem.

---

## 55. Historical Development of the Research

| Research stage | Verification range | Principal result |
|---|---|---|
| Original OEIS registration, 2012 | Associated stopping-time sequence | A185023 by Michel Lagneau |
| Independent rediscovery, 2026 | Base arithmetic map | Independent investigation by Farhad Banazadeh |
| Version 1 | 1 through 10⁹ | Reported exhaustive computational convergence verification |
| Earlier 64-bit extension | Above 10⁹ through 10¹¹ | 158 unresolved arithmetic overflow cases |
| Version 2 — 128-bit extension | Above 10⁹ through 10¹¹ | All 99 billion additional starts reportedly certified |
| Combined V1 and V2 result | 1 through 10¹¹ | Exhaustive finite convergence verification |
| Independent OEIS submission | Associated stopping-time sequence | Former identifier A399797 |
| Official OEIS contributions | Extended computation and formulas | Incorporated into A185023 |
| Related scaled-family research | Infinitely many scaled domains | Exact algebraic conjugacy |

Version 2 represents an extension of the earlier computational research rather than a change to the underlying mathematical map.

---

## 56. Relationship to the Classical Collatz Problem

The ternary map belongs to the broader class of arithmetic dynamical systems inspired by the classical Collatz problem.

Its defining features include:

- Residue-dependent transformations.
- Contracting and expanding branches.
- Integer-valued iteration.
- Potentially large intermediate orbit values.
- Fixed-point convergence investigations.
- Computational exclusion of nontrivial cycles within finite domains.

Nevertheless, the ternary (4k ± 1)/3 map is a distinct mathematical system.

The computational results presented here do not establish the classical Collatz conjecture.

---

## 57. Research Limitations

The scope of the present result is explicitly finite.

The computation does not establish:

- Global convergence for every positive integer.
- The impossibility of all nontrivial positive cycles.
- The impossibility of divergent trajectories outside the verified domain.
- A universal upper bound for trajectory peaks.
- A universal upper bound for stopping times.
- Independence of successive residue classes.
- An unrestricted probabilistic convergence theorem.
- The maximum full stopping time over the enlarged interval.
- A complete table of all stopping-time values through 10¹¹.

The observed branch statistics and trajectory records are computational results associated with the specified verification range.

They must not be interpreted as unrestricted mathematical conclusions.

The combined verification also depends on the validity of the original base-interval computation.

---

## 58. Mathematical and Computational Status

| Statement | Status |
|---|---|
| Arithmetic well-definedness | Proved |
| Closure of the positive-integer domain | Proved |
| Quotient-based branch identities | Proved |
| Existence of fixed point one | Proved |
| Uniqueness of the positive fixed point | Proved |
| Exact stopping-time recurrences | Proved conditional identities |
| Exact inverse branches | Derived mathematical result |
| Surjectivity | Derived mathematical result |
| Exact affine-composition identity | Derived mathematical result |
| Diophantine cycle identity | Derived necessary condition |
| Certificate extension principle | Exact logical implication |
| Original verification through 10⁹ | Reported finite computation |
| Extension through 10¹¹ | Reported finite computation |
| Certification of 99 billion additional starts | Reported computational result |
| Resolution of 158 earlier overflow cases | Reported computational result |
| Zero final unsigned 128-bit overflows | Reported computational result |
| Maximum certificate entry time of 548 | Reported computational record |
| Maximum full stopping time through 10¹¹ | Not determined by the certificate scan |
| Full stopping-time upper bound of 1088 | Derived conditional finite bound |
| Combined maximum full trajectory peak | Derived from reported peak maxima |
| Near-equidistribution of scanned branches | Empirical computational observation |
| Negative logarithmic drift | Heuristic model |
| Exact scaled-family conjugacy | Proved in related publication |
| Transfer of extended finite verification | Exact conditional consequence |
| Universal convergence | Open |
| Global absence of additional cycles | Open |
| Global absence of divergent trajectories | Open |

The distinction between exact mathematical results, finite computational evidence, and probabilistic heuristics is essential.

---

## 59. Open Mathematical Problems

The following questions remain unresolved within the scope of the present research.

### Global reaching-one property

Does every positive integer eventually reach one?

### Additional periodic orbits

Does any positive periodic orbit other than the fixed point one exist?

### Divergent trajectories

Does any positive starting value generate a nonperiodic trajectory that escapes every finite interval?

### Universal first descent

Does every starting value greater than one eventually have an iterate smaller than itself?

### Deterministic branch frequencies

Can the frequency of division branches be bounded rigorously along arbitrary trajectories?

### Stopping-time bounds

Can a general effective upper bound for stopping times be established?

### Maximum intermediate-value bounds

Can maximum intermediate values be bounded rigorously as a function of the starting value?

### Extended full stopping-time records

What is the exact maximum full stopping time among all starting values not exceeding 10¹¹?

### Further computational extensions

How do certificate entry-time records, peak records, and arithmetic requirements evolve beyond the present verification boundary?

---

## 60. Research Materials and Archival Availability

The Version 2 research materials are organized around the following components:

- Original research manuscript in PDF format.
- Original Zenodo computational archive.
- Revised LaTeX source.
- Comprehensive mathematical and computational documentation.
- Historical OEIS attribution and contribution documentation.
- Supplementary reference implementations and consistency checks.

The original archival publication is available through the permanent DOI:

[10.5281/zenodo.22685074](https://doi.org/10.5281/zenodo.22685074)

The Zenodo publication remains the canonical archival reference for Version 2.

This GitHub directory provides structured research documentation and access to the corresponding research materials as they are incorporated into the repository.

---

## 61. Machine-Readable Research and Attribution Metadata

```json
{
  "research_author": "Farhad Banazadeh",
  "orcid": "0009-0004-7023-0298",
  "research_version": "V2",
  "manuscript_date": "2026-09-10",
  "article_doi": "10.5281/zenodo.22685074",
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
    "research_version": "V1",
    "doi": "10.5281/zenodo.22195652",
    "inclusive_cutoff": 1000000000,
    "starting_values": 1000000000,
    "reported_terminal_state": 1,
    "maximum_full_stopping_time": 540,
    "maximum_full_stopping_time_start": 972526420,
    "maximum_peak": "193592042138992737",
    "maximum_peak_start": 918487522
  },
  "extended_computation": {
    "research_version": "V2",
    "doi": "10.5281/zenodo.22685074",
    "base_threshold": 1000000000,
    "first_start": 1000000001,
    "last_start": 100000000000,
    "tested_starting_values": 99000000000,
    "certified_starting_values": 99000000000,
    "unresolved_starting_values": 0,
    "unsigned_128_bit_overflows": 0,
    "previous_unsigned_64_bit_unresolved": 158,
    "previous_unresolved_cases_resolved": 158,
    "arithmetic_precision": "unsigned 128-bit",
    "programming_language": "C11",
    "worker_threads": 4,
    "source_file": "ternary_v3_u128.c",
    "termination_mode": "certificate",
    "total_scanned_steps": 2325729627461,
    "branch_counts": {
      "division": 775245501562,
      "negative_affine": 775235824695,
      "positive_affine": 775248301204
    },
    "mean_certificate_steps": 23.4922184592,
    "wall_clock_seconds": 45956.016890,
    "reported_starts_per_second": 2154234,
    "maximum_certificate_entry_time": {
      "start": 58528894046,
      "steps": 548,
      "peak": "30589364851501665"
    },
    "maximum_certificate_peak": {
      "start": 72496238260,
      "peak": "1030251791629144029921",
      "peak_step": 168,
      "certificate_steps": 364,
      "peak_bit_length": 70
    }
  },
  "combined_verification": {
    "inclusive_lower_limit": 1,
    "inclusive_upper_limit": 100000000000,
    "total_verified_starting_values": 100000000000,
    "reported_terminal_attractor": 1,
    "maximum_full_stopping_time": null,
    "derived_conditional_full_stopping_time_upper_bound": 1088,
    "derived_combined_maximum_full_peak": "1030251791629144029921",
    "depends_on_validity_of_v1_and_v2": true
  },
  "scaled_family": {
    "doi": "10.5281/zenodo.22228200",
    "scaling_factor": "4^r",
    "parameter": "nonnegative integer",
    "domain": "4^r times the positive integers",
    "fixed_point": "4^r",
    "exact_conjugacy": true,
    "stopping_time_invariance": true,
    "certificate_time_invariance": true,
    "peak_scaling": "4^r",
    "corresponding_verified_cutoff": "4^r * 10^11",
    "inherited_verified_starting_values": 100000000000,
    "global_convergence_status": "open"
  }
}
```

This metadata is provided for research documentation and historical provenance.

It is not represented as an official OEIS data export or an original production-generated JSON file.

---

## 62. Conclusion

The present research extends the exhaustive computational investigation of the ternary (4k ± 1)/3 Collatz-type map from 10⁹ to 10¹¹.

The extension examines exactly

$$
99{,}000{,}000{,}000
$$

additional starting values.

The final unsigned 128-bit computation reports:

$$
\boxed{99{,}000{,}000{,}000\text{ certified starts}}
$$

$$
\boxed{0\text{ unresolved starts}}
$$

$$
\boxed{0\text{ unsigned 128-bit overflows}}
$$

All 158 previously unresolved unsigned 64-bit cases were reportedly resolved.

The computation records

$$
2{,}325{,}729{,}627{,}461
$$

elementary certificate steps.

The maximum certificate entry time is

$$
\boxed{548}
$$

obtained from the starting value

$$
58{,}528{,}894{,}046
$$

The largest observed intermediate value is

$$
\boxed{1030251791629144029921}
$$

obtained from

$$
72{,}496{,}238{,}260
$$

at iteration 168.

The combined Version 1 and Version 2 results report exhaustive finite verification of every positive starting integer satisfying

$$
\boxed{1\leq n\leq10^{11}}
$$

The associated stopping-time sequence is currently recorded as OEIS A185023.

The historical priority of the original sequence registration belongs to Michel Lagneau, whose entry is dated February 4, 2012.

According to the research author's account, the 2026 investigation originated independently, without prior knowledge of the existing OEIS entry.

The independently generated sequence was submitted under A399797 and was reportedly accepted and published before being identified as equivalent to A185023.

The subsequent editorial consolidation retained A185023 as the official sequence identifier.

The duplicate-removal record dated September 30, 2026 documents the relationship between the two identifiers.

The contributions attributed to Farhad Banazadeh on September 15, 2026 include recursive stopping-time formulas, a C implementation, the global convergence conjecture, and extended computational verification through 10¹¹.

The related scaled-family article establishes exact algebraic conjugacy for infinitely many corresponding arithmetic domains.

The present extended finite computation provides substantial evidence supporting the global reaching-one conjecture.

It does not prove universal convergence.

---

## 63. Citation of the Present Extended Computational Research

If this research is used or referenced, please cite the original Version 2 publication.

Banazadeh, Farhad (2026).

**Extended Computational Verification of the Ternary (4k ± 1)/3 Collatz-Type Map up to 10¹¹: A 128-Bit Exhaustive Certification.**

Version 2. Zenodo.

Manuscript dated September 10, 2026.

DOI: [10.5281/zenodo.22685074](https://doi.org/10.5281/zenodo.22685074).

### BibTeX

```bibtex
@misc{banazadeh2026ternary128bitv2,
  author = {Banazadeh, Farhad},
  title = {Extended Computational Verification
           of the Ternary {$(4k \pm 1)/3$}
           Collatz-Type Map up to {$10^{11}$}:
           A 128-Bit Exhaustive Certification},
  year = {2026},
  month = sep,
  publisher = {Zenodo},
  version = {2},
  doi = {10.5281/zenodo.22685074},
  url = {https://doi.org/10.5281/zenodo.22685074},
  note = {Related to OEIS A185023.
          Independent rediscovery and subsequent
          extended computational investigation.
          Former independent submission A399797}
}
```

---

## 64. Citation of the Original Base-Map Research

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

## 65. Citation of the Related Scaled-Family Research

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

## 66. Citation of the Original OEIS Sequence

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

## 67. Citation of the OEIS Editorial Record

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

## 68. References

1. Banazadeh, F. (2026). *Extended Computational Verification of the Ternary (4k ± 1)/3 Collatz-Type Map up to 10¹¹: A 128-Bit Exhaustive Certification*. Version 2. Zenodo. [DOI: 10.5281/zenodo.22685074](https://doi.org/10.5281/zenodo.22685074).

2. Banazadeh, F. (2026). *A Ternary (4k ± 1)/3 Collatz-Type Map: Definition, Heuristic Analysis, and Computational Verification up to 10⁹*. Zenodo. [DOI: 10.5281/zenodo.22195652](https://doi.org/10.5281/zenodo.22195652).

3. Banazadeh, F. (2026). Original base-map research, associated Zenodo record. [DOI: 10.5281/zenodo.22195651](https://doi.org/10.5281/zenodo.22195651).

4. Banazadeh, F. (2026). *A Ternary (4k ± 1)/3 Collatz-Type Map and Its (4n ± 4ʳ)/3 Scaled Family*. Zenodo. [DOI: 10.5281/zenodo.22228200](https://doi.org/10.5281/zenodo.22228200).

5. Lagneau, M. (2012). *OEIS Sequence A185023*. The On-Line Encyclopedia of Integer Sequences. [A185023](https://oeis.org/A185023).

6. OEIS Foundation Inc. (2026). *Deleted Sequences — September 2026*. [Official editorial register](https://oeis.org/wiki/Deleted_sequences#September_2026).

7. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *The American Mathematical Monthly*, 92(1), 3–23. [DOI: 10.2307/2322189](https://doi.org/10.2307/2322189).

8. Banazadeh, F. (2026). *Ternary (4k ± 1)/3 Collatz-Type Map: Supplementary Computational Archive*. Computational materials accompanying the original research article.

9. The On-Line Encyclopedia of Integer Sequences. [A006369](https://oeis.org/A006369).

10. The On-Line Encyclopedia of Integer Sequences. [A006577](https://oeis.org/A006577).

11. The On-Line Encyclopedia of Integer Sequences. [A006666](https://oeis.org/A006666).

---

## 69. Acknowledgments and Historical Research Integrity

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

## 70. Author Information and Research Profiles

**Farhad Banazadeh**

Independent Mathematical Researcher

- ORCID: [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- Email: [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)
- GitHub: [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- Research repository: [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)
- OEIS profile: [Farhad Banazadeh](https://oeis.org/wiki/User:Farhad_Banazadeh)
- Associated OEIS entry: [A185023](https://oeis.org/A185023)
- Historical independent submission: A399797
- Original base-map publication: [22195652](https://zenodo.org/records/22195652)
- Present extended computational publication: [22685074](https://zenodo.org/records/22685074)
- Related scaled-family publication: [22228200](https://zenodo.org/records/22228200)
- DataCite Commons: [Research publications and DOI records](https://commons.datacite.org/)

---

## 71. Keywords

Number theory; Collatz-type maps; generalized Collatz problem; ternary arithmetic dynamics; integer dynamical systems; modular arithmetic; residue-dependent affine transformations; division by three; multiplication by four; independent rediscovery; OEIS A185023; former OEIS A399797; OEIS contribution; historical research provenance; stopping times; total stopping times; certificate entry times; certificate extension principle; maximum intermediate values; record trajectories; peak indices; branch frequencies; logarithmic drift; probabilistic contraction; geometric mean multiplier; critical growth frequency; exact affine composition; Diophantine cycle identities; inverse branches; inverse trees; functional graphs; fixed points; periodic orbits; computational number theory; exhaustive verification; one hundred billion starting values; ninety-nine billion additional certified starting values; unsigned 128-bit arithmetic; overflow protection; resolution of 64-bit overflow cases; C11; POSIX threads; parallel computing; computational reproducibility; algebraic conjugacy; powers of four; infinite scaled families; finite computational certification; global convergence conjecture.

---

## 72. Final Scientific Statement

The original historical authorship of OEIS A185023 belongs to Michel Lagneau.

The independently developed 2026 research, former independent submission A399797, subsequent computational investigations, officially attributed OEIS contributions, and the mathematical development presented in this research are attributed to Farhad Banazadeh.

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

The Version 2 extension covers

$$
\boxed{10^9\lt n\leq10^{11}}
$$

The number of additional certified starting values is

$$
\boxed{99{,}000{,}000{,}000}
$$

The combined reported finite verification covers

$$
\boxed{1\leq n\leq10^{11}}
$$

The total number of scanned certificate steps is

$$
\boxed{2{,}325{,}729{,}627{,}461}
$$

The maximum certificate entry time is

$$
\boxed{548}
$$

The maximum observed trajectory peak is

$$
\boxed{1030251791629144029921}
$$

The final reported number of unresolved starting values is

$$
\boxed{0}
$$

The final reported number of unsigned 128-bit arithmetic overflows is

$$
\boxed{0}
$$

The global reaching-one conjecture states that for every positive integer n, there exists a nonnegative integer j satisfying

$$
\boxed{T^j(n)=1}
$$

The finite computational evidence supports the conjecture.

Universal convergence remains an open mathematical problem.

---

**Research version:** V2

**Manuscript date:** September 10, 2026

**Author:** Farhad Banazadeh

**Original OEIS registration:** [A185023](https://oeis.org/A185023) — Michel Lagneau, 2012

**Independent rediscovery:** Farhad Banazadeh, 2026

**Former independent OEIS submission:** A399797

**Official OEIS contributions:** September 15, 2026

**Recorded duplicate removal:** September 30, 2026

**Original verification limit:** 10⁹

**Extended verification limit:** 10¹¹

**Additional certified starting values:** 99,000,000,000

**Combined verified starting values:** 100,000,000,000

**Total scanned certificate steps:** 2,325,729,627,461

**Arithmetic precision:** Unsigned 128-bit

**Reported unresolved starts:** 0

**Reported unsigned 128-bit overflows:** 0

**Unique positive fixed point:** 1

**Global convergence conjecture:** Open

**DOI:** [10.5281/zenodo.22685074](https://doi.org/10.5281/zenodo.22685074)

---

**Original OEIS registration: A185023 (2012) • Independent rediscovery: Farhad Banazadeh (2026) • Former independent submission: A399797 • Official contributions: September 15, 2026 • Recorded duplicate removal: September 30, 2026 • Original verification: 10⁹ • Extended verification: 10¹¹ • 99 billion additional certified starts • 100 billion combined verified starts • 128-bit arithmetic • Zero reported overflows • Related infinite 4ʳ-scaled family • Global convergence open**

---
