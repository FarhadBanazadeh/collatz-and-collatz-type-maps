
# A Ternary (4k ± 1)/3 Collatz-Type Map and Its (4n ± 4ʳ)/3 Scaled Family

## Exact Algebraic Conjugacy, Independent Rediscovery, Orbit Preservation, and Extended Computational Verification

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22228200.svg)](https://doi.org/10.5281/zenodo.22228200)
[![OEIS](https://img.shields.io/badge/OEIS-A185023-blue)](https://oeis.org/A185023)
[![Former OEIS Registration](https://img.shields.io/badge/Former%20OEIS%20Registration-A399797-orange)](https://oeis.org/wiki/Deleted_sequences#September_2026)
[![Independent Rediscovery](https://img.shields.io/badge/Independent%20Rediscovery-2026-purple)](https://github.com/FarhadBanazadeh/sequence-computations)
[![OEIS Contributor](https://img.shields.io/badge/OEIS%20Contributor-Farhad%20Banazadeh-blue)](https://oeis.org/wiki/User:Farhad_Banazadeh)
[![Original Verification](https://img.shields.io/badge/Original%20Verification-10%5E9-brightgreen)](https://doi.org/10.5281/zenodo.22195651)
[![Extended Verification](https://img.shields.io/badge/Extended%20Verification-10%5E11-brightgreen)](https://doi.org/10.5281/zenodo.22685074)
[![Arithmetic](https://img.shields.io/badge/Extended%20Computation-128--Bit-blue)](https://doi.org/10.5281/zenodo.22685074)
[![Conjugacy](https://img.shields.io/badge/Exact%20Conjugacy-Proved-brightgreen)](https://doi.org/10.5281/zenodo.22228200)
[![Global Convergence](https://img.shields.io/badge/Global%20Convergence-Open-orange)](https://doi.org/10.5281/zenodo.22228200)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-black?logo=github)](https://github.com/FarhadBanazadeh)

---

## Research Metadata

| Field | Information |
|---|---|
| Research author | Farhad Banazadeh |
| Research status | Independent mathematical research |
| Manuscript date | September 1, 2026 |
| Research article | A Ternary (4k ± 1)/3 Collatz-Type Map and Its (4n ± 4ʳ)/3 Scaled Family |
| Article DOI | [10.5281/zenodo.22228200](https://doi.org/10.5281/zenodo.22228200) |
| Zenodo record | [22228200](https://zenodo.org/records/22228200) |
| Original computational article | [10.5281/zenodo.22195651](https://doi.org/10.5281/zenodo.22195651) |
| Related structural note | [10.5281/zenodo.22195652](https://doi.org/10.5281/zenodo.22195652) |
| Extended computational article | [10.5281/zenodo.22685074](https://doi.org/10.5281/zenodo.22685074) |
| Associated OEIS sequence | [A185023](https://oeis.org/A185023) |
| Original OEIS author | Michel Lagneau |
| Original OEIS registration | February 4, 2012 |
| Independent rediscovery | Farhad Banazadeh, 2026 |
| Former independent OEIS submission | A399797 |
| Official OEIS contribution date | September 15, 2026 |
| Recorded duplicate removal | September 30, 2026 |
| OEIS editorial documentation | [September 2026 deleted sequences](https://oeis.org/wiki/Deleted_sequences#September_2026) |
| Original computational boundary | 10⁹ |
| Extended computational boundary | 10¹¹ |
| Extended arithmetic precision | 128-bit |
| Base observed attractor | 1 |
| Scaled observed attractor | 4ʳ |
| Scaling parameter | Any nonnegative integer r |
| Exact algebraic conjugacy | Proved |
| Global reaching conjecture | Open |
| ORCID | [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298) |
| Email | [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com) |
| GitHub | [FarhadBanazadeh](https://github.com/FarhadBanazadeh) |
| Research repository | [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations) |

---

## 1. Research Overview

This repository presents a mathematical and computational investigation of a ternary Collatz-type arithmetic dynamical system based on multiplication by four, division by three, and residue-dependent additive corrections.

The base system is associated with the integer sequence [OEIS A185023](https://oeis.org/A185023).

The present research investigates both the original arithmetic dynamics and an infinite family of scaled domains obtained by restricting the state space to positive multiples of powers of four.

For every nonnegative integer r, the corresponding scaled domain is

$$
D_r=4^r\mathbb{N}
$$

The central mathematical result establishes that the scaled system is exactly conjugate to the base system.

The scaling transformation is

$$
S_r(k)=4^r k
$$

The corresponding scaled map satisfies

$$
\boxed{T_r(4^r k)=4^r T(k)}
$$

The exact conjugacy relation is

$$
\boxed{T_r=S_r\circ T\circ S_r^{-1}}
$$

Consequently, every orbit of the scaled system is an exact scaled copy of an orbit of the base system.

The research establishes preservation of:

- Complete orbit structure.
- Fixed points.
- Periodic orbits.
- Minimal cycle periods.
- First hitting times.
- Stopping times.
- Residue-class itineraries.
- Functional graph structure.
- Normalized orbit geometry.
- Relative maximum intermediate values.
- Convergence behavior.

The original computational study verified the reaching-one property through

$$
10^9
$$

A subsequent extended computational publication reports verification through

$$
10^{11}
$$

The exact conjugacy transfers these finite computational results to every corresponding scaled domain.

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
| September 1, 2026 | Date of the present scaled-family manuscript | Farhad Banazadeh |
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
| Present scaled-family article | Farhad Banazadeh |
| Exact conjugacy analysis presented here | Farhad Banazadeh |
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

## 3. Definition of the Base Arithmetic Domain

Let the positive integers be denoted by

$$
\mathbb{N}=\{1,2,3,\ldots\}
$$

The base arithmetic domain is

$$
D_0=\mathbb{N}
$$

Unlike accelerated Collatz-type systems that restrict the state space to odd integers or integers coprime to a particular divisor, the present base map is defined on every positive integer.

All three residue classes modulo three are included.

The arithmetic partition is determined by

$$
n\equiv0\pmod3
$$

$$
n\equiv1\pmod3
$$

$$
n\equiv2\pmod3
$$

Every positive integer belongs to exactly one of these three classes.

---

## 4. Definition of the Ternary Base Map

Define

$$
T:\mathbb{N}\to\mathbb{N}
$$

The division branch is

$$
T(n)=\frac{n}{3}
$$

when

$$
n\equiv0\pmod3
$$

The negative affine branch is

$$
T(n)=\frac{4n-1}{3}
$$

when

$$
n\equiv1\pmod3
$$

The positive affine branch is

$$
T(n)=\frac{4n+1}{3}
$$

when

$$
n\equiv2\pmod3
$$

The complete branch structure is summarized below.

| Residue modulo 3 | Arithmetic branch | Branch type |
|---:|---|---|
| 0 | n / 3 | Division |
| 1 | (4n - 1) / 3 | Negative affine |
| 2 | (4n + 1) / 3 | Positive affine |

The map performs exactly one elementary transformation at each iteration.

Repeated divisions by three are counted as separate iterations.

---

## 5. Arithmetic Well-Definedness

The fundamental congruence is

$$
4\equiv1\pmod3
$$

For the division branch, divisibility follows directly from

$$
n\equiv0\pmod3
$$

For the negative affine branch,

$$
4n-1\equiv n-1\equiv0\pmod3
$$

For the positive affine branch,

$$
4n+1\equiv n+1\equiv0\pmod3
$$

Thus every selected numerator is divisible by three.

Furthermore, every numerator is positive for the relevant positive input.

Therefore,

$$
\boxed{T(\mathbb{N})\subseteq\mathbb{N}}
$$

The base arithmetic map is well-defined and closed on the positive integers.

---

## 6. Quotient-Based Representation

Every positive integer can be expressed in one of the forms

$$
n=3m
$$

$$
n=3m+1
$$

$$
n=3m+2
$$

Substitution into the branch formulas gives

$$
\boxed{T(3m)=m}
$$

$$
\boxed{T(3m+1)=4m+1}
$$

$$
\boxed{T(3m+2)=4m+3}
$$

The first identity applies for positive integers m.

The remaining two identities apply for nonnegative integers m.

These quotient-based identities are useful for arithmetic analysis, recursive stopping-time formulas, inverse branches, and exact computational implementations.

---

## 7. Elementary Numerical Examples

The first values of the base map are:

| n | Residue modulo 3 | T(n) |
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

For example,

$$
T(7)=\frac{28-1}{3}=9
$$

and

$$
T(8)=\frac{32+1}{3}=11
$$

---

## 8. The Fixed-Point Attractor

The base map satisfies

$$
T(1)=\frac{4-1}{3}=1
$$

Therefore,

$$
\boxed{1\to1}
$$

is a fixed-point orbit.

The smallest transient orbit is

$$
2\to3\to1
$$

The computational investigations reported by the research author identify one as the terminal attractor for every starting value in the verified finite ranges.

The existence of this fixed point is an exact mathematical fact.

Universal convergence to this fixed point remains conjectural.

---

## 9. Uniqueness of the Positive Fixed Point

A fixed point satisfies

$$
T(n)=n
$$

In the division branch, this would require

$$
\frac n3=n
$$

which implies

$$
2n=0
$$

There is no positive solution.

In the negative affine branch,

$$
\frac{4n-1}{3}=n
$$

Therefore,

$$
4n-1=3n
$$

and hence

$$
n=1
$$

In the positive affine branch,

$$
\frac{4n+1}{3}=n
$$

which gives

$$
n=-1
$$

This is outside the positive arithmetic domain.

Consequently,

$$
\boxed{1\text{ is the unique positive fixed point}}
$$

This result does not exclude hypothetical periodic orbits of length greater than one.

---

## 10. Representative Base Trajectories

Starting from two,

$$
2\to3\to1
$$

Starting from four,

$$
4\to5\to7\to9\to3\to1
$$

Starting from eight,

$$
8\to11\to15\to5\to7\to9\to3\to1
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

The trajectory beginning at ten requires 21 elementary iterations to reach one.

These examples demonstrate that an orbit may increase substantially before eventually reaching the observed attractor.

---

## 11. Association with OEIS A185023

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

## 12. Official OEIS Contributions by Farhad Banazadeh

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

## 13. Recursive Stopping-Time Formulas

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

## 14. Definition of the Infinite Scaled Family

Let r be an arbitrary nonnegative integer.

Define the scaling factor

$$
q_r=4^r
$$

The scaled arithmetic domain is

$$
\boxed{D_r=4^r\mathbb{N}}
$$

Equivalently,

$$
D_r=\{4^r,2\cdot4^r,3\cdot4^r,\ldots\}
$$

The first scaled domains are:

| r | Scaling factor | Domain |
|---:|---:|---|
| 0 | 1 | Positive integers |
| 1 | 4 | Positive multiples of 4 |
| 2 | 16 | Positive multiples of 16 |
| 3 | 64 | Positive multiples of 64 |
| 4 | 256 | Positive multiples of 256 |
| 5 | 1,024 | Positive multiples of 1,024 |
| 6 | 4,096 | Positive multiples of 4,096 |
| 7 | 16,384 | Positive multiples of 16,384 |
| 8 | 65,536 | Positive multiples of 65,536 |

There is no finite upper bound on the scaling parameter.

---

## 15. Fundamental Modular Scaling Identity

Since

$$
4\equiv1\pmod3
$$

raising both sides to any nonnegative integer power gives

$$
\boxed{4^r\equiv1\pmod3}
$$

Consequently,

$$
\boxed{4^r k\equiv k\pmod3}
$$

Multiplication by a power of four preserves every residue class modulo three.

This identity is the fundamental arithmetic mechanism behind the explicit scaled branch formulas.

---

## 16. The Scaling Bijection

Define

$$
S_r:\mathbb{N}\to D_r
$$

by

$$
\boxed{S_r(k)=4^r k}
$$

The inverse transformation is

$$
\boxed{S_r^{-1}(n)=\frac{n}{4^r}}
$$

for every state in the scaled domain.

The map is injective because multiplication by a positive integer preserves equality only when the original integers are equal.

It is surjective because every element of the scaled domain is a positive multiple of the scaling factor.

Therefore,

$$
S_r^{-1}(S_r(k))=k
$$

and

$$
S_r(S_r^{-1}(n))=n
$$

The scaling transformation is a bijection.

---

## 17. Definition of the Scaled Map

Define

$$
T_r:D_r\to D_r
$$

through the relation

$$
\boxed{T_r(4^r k)=4^r T(k)}
$$

The scaled map first normalizes the state by dividing by the scaling factor.

It then applies the base map.

Finally, it multiplies the resulting state by the same scaling factor.

Equivalently,

$$
T_r(n)=4^r T\left(\frac{n}{4^r}\right)
$$

The scaling parameter remains fixed throughout each trajectory.

---

## 18. Explicit Scaled Branch Formulas

Let

$$
n=4^r k
$$

For the division branch,

$$
T_r(n)=\frac n3
$$

when

$$
n\equiv0\pmod3
$$

For the negative affine branch,

$$
T_r(n)=\frac{4n-4^r}{3}
$$

when

$$
n\equiv1\pmod3
$$

For the positive affine branch,

$$
T_r(n)=\frac{4n+4^r}{3}
$$

when

$$
n\equiv2\pmod3
$$

These formulas apply only to states belonging to the scaled domain.

| Residue modulo 3 | Scaled arithmetic branch |
|---:|---|
| 0 | n / 3 |
| 1 | (4n - 4ʳ) / 3 |
| 2 | (4n + 4ʳ) / 3 |

The correction term is scaled together with the arithmetic state.

The domain restriction is essential.

---

## 19. Explicit Maps at the First Scaling Levels

### Scale r = 0

$$
q_0=1
$$

The map is the original base map, with affine branches

$$
\frac{4n-1}{3}
$$

and

$$
\frac{4n+1}{3}
$$

### Scale r = 1

$$
q_1=4
$$

The affine branches become

$$
\frac{4n-4}{3}
$$

and

$$
\frac{4n+4}{3}
$$

### Scale r = 2

$$
q_2=16
$$

The affine branches become

$$
\frac{4n-16}{3}
$$

and

$$
\frac{4n+16}{3}
$$

### Scale r = 3

$$
q_3=64
$$

The affine branches become

$$
\frac{4n-64}{3}
$$

and

$$
\frac{4n+64}{3}
$$

In every case, the division branch remains

$$
\frac n3
$$

---

## 20. Proof of Arithmetic Closure of the Scaled Domains

Let

$$
n=4^r k\in D_r
$$

By definition,

$$
T_r(n)=4^r T(k)
$$

The base map is closed on the positive integers.

Therefore,

$$
T(k)\in\mathbb{N}
$$

It follows that

$$
4^r T(k)\in4^r\mathbb{N}
$$

Hence,

$$
\boxed{T_r(D_r)\subseteq D_r}
$$

Every scaled trajectory remains inside its corresponding scaled arithmetic domain.

This closure is exact and holds for every nonnegative integer r.

---

## 21. Main Theorem: Exact Algebraic Conjugacy

**Theorem.**

For every nonnegative integer r, the base map and the scaled map are conjugate through the scaling bijection.

The conjugacy relation is

$$
\boxed{T_r\circ S_r=S_r\circ T}
$$

Equivalently,

$$
\boxed{T_r=S_r\circ T\circ S_r^{-1}}
$$

The inverse conjugacy relation is

$$
\boxed{T=S_r^{-1}\circ T_r\circ S_r}
$$

This theorem establishes exact dynamical equivalence between the base system and every scaled system.

It is an algebraic theorem, independent of computational verification.

---

## 22. Proof of the Exact Conjugacy Theorem

Let

$$
q=4^r
$$

and let k be a positive integer.

Since

$$
q\equiv1\pmod3
$$

the integers k and qk select the same residue branch.

### Case 1: Division branch

Suppose

$$
k\equiv0\pmod3
$$

Then

$$
T_r(qk)=\frac{qk}{3}
$$

Therefore,

$$
T_r(qk)=q\frac{k}{3}=qT(k)
$$

### Case 2: Negative affine branch

Suppose

$$
k\equiv1\pmod3
$$

Then

$$
T_r(qk)=\frac{4qk-q}{3}
$$

Factoring q gives

$$
T_r(qk)=q\frac{4k-1}{3}
$$

Hence,

$$
T_r(qk)=qT(k)
$$

### Case 3: Positive affine branch

Suppose

$$
k\equiv2\pmod3
$$

Then

$$
T_r(qk)=\frac{4qk+q}{3}
$$

Factoring q gives

$$
T_r(qk)=q\frac{4k+1}{3}
$$

Hence,

$$
T_r(qk)=qT(k)
$$

All three residue classes satisfy the same scaling identity.

Therefore,

$$
T_r(S_r(k))=S_r(T(k))
$$

Since the scaling transformation is bijective,

$$
\boxed{T_r=S_r\circ T\circ S_r^{-1}}
$$

The theorem is proved.

---

## 23. Exact Iteration Identity

The one-step conjugacy extends to every nonnegative iteration index j.

The resulting identity is

$$
\boxed{T_r^j(4^r k)=4^r T^j(k)}
$$

This formula holds for every positive integer k and every nonnegative integer r.

### Proof by induction

For the initial iteration,

$$
T_r^0(4^r k)=4^r k
$$

and

$$
4^r T^0(k)=4^r k
$$

Assume that

$$
T_r^j(4^r k)=4^r T^j(k)
$$

Then

$$
T_r^{j+1}(4^r k)=T_r(4^r T^j(k))
$$

Applying the one-step conjugacy gives

$$
T_r^{j+1}(4^r k)=4^r T(T^j(k))
$$

Therefore,

$$
T_r^{j+1}(4^r k)=4^r T^{j+1}(k)
$$

Induction completes the proof.

---

## 24. Complete Orbit Correspondence

Let the base orbit be

$$
k_0=k
$$

$$
k_{j+1}=T(k_j)
$$

Define the corresponding scaled orbit by

$$
n_0=4^r k
$$

$$
n_{j+1}=T_r(n_j)
$$

The iterate identity gives

$$
\boxed{n_j=4^r k_j}
$$

for every nonnegative iteration index.

Thus the entire scaled trajectory is obtained by multiplying every base trajectory state by the same factor.

The normalized orbit satisfies

$$
\boxed{\frac{n_j}{4^r}=k_j}
$$

No approximation is involved.

---

## 25. Preservation of Residue-Class Itineraries

For every corresponding pair of orbit states,

$$
n_j=4^r k_j
$$

Since the scaling factor is congruent to one modulo three,

$$
\boxed{n_j\equiv k_j\pmod3}
$$

Therefore, the complete sequence of residue classes is preserved.

The base and scaled trajectories select corresponding arithmetic branches at every iteration.

The scaling transformation preserves:

- Division-branch positions.
- Negative-affine-branch positions.
- Positive-affine-branch positions.
- Complete symbolic branch words.
- The number of occurrences of each branch in corresponding finite orbit segments.

---

## 26. The Scaled Fixed-Point Attractor

The base fixed point satisfies

$$
T(1)=1
$$

By conjugacy,

$$
T_r(4^r)=4^r T(1)
$$

Therefore,

$$
\boxed{T_r(4^r)=4^r}
$$

The corresponding fixed-point orbit is

$$
\boxed{4^r\to4^r}
$$

The first scaled fixed points are:

| r | Fixed point |
|---:|---:|
| 0 | 1 |
| 1 | 4 |
| 2 | 16 |
| 3 | 64 |
| 4 | 256 |
| 5 | 1,024 |
| 6 | 4,096 |
| 7 | 16,384 |
| 8 | 65,536 |
| 9 | 262,144 |
| 10 | 1,048,576 |

Because the base map has exactly one positive fixed point, every scaled map also has exactly one fixed point in its corresponding domain.

---

## 27. Preservation of Periodic Orbits

Suppose a base state belongs to a periodic orbit of period L.

Then

$$
T^L(k)=k
$$

Applying the iterate identity gives

$$
T_r^L(4^r k)=4^r T^L(k)
$$

Therefore,

$$
\boxed{T_r^L(4^r k)=4^r k}
$$

Conversely, if a scaled state is periodic, dividing its orbit by the scaling factor produces a periodic base orbit.

Thus every periodic orbit of the scaled system corresponds to exactly one periodic orbit of the base system.

The scaling construction cannot independently create additional periodic orbits.

However, if an additional periodic orbit exists in the base system, corresponding scaled copies must exist at every scaling level.

---

## 28. Preservation of Minimal Periods

Suppose the minimal period of k under the base map is L.

The corresponding scaled state satisfies

$$
T_r^L(4^r k)=4^r k
$$

Assume that the scaled state has a smaller positive period m.

Then

$$
T_r^m(4^r k)=4^r k
$$

Using the iterate identity,

$$
4^r T^m(k)=4^r k
$$

Dividing by the positive scaling factor gives

$$
T^m(k)=k
$$

This contradicts the minimality of L.

Consequently, the minimal periods are identical.

$$
\boxed{L_r(4^r k)=L_0(k)}
$$

---

## 29. Definition and Preservation of Stopping Time

For a base trajectory that reaches one, define its first hitting time by

$$
\tau_0(k)=\min\{j\geq0:T^j(k)=1\}
$$

For the corresponding scaled trajectory, define

$$
\tau_r(n)=\min\{j\geq0:T_r^j(n)=4^r\}
$$

Using exact conjugacy,

$$
T_r^j(4^r k)=4^r
$$

if and only if

$$
T^j(k)=1
$$

The sets of hitting indices are therefore identical.

Consequently,

$$
\boxed{\tau_r(4^r k)=\tau_0(k)}
$$

The identity also holds with infinite stopping times if neither corresponding trajectory reaches its fixed point.

The stopping-time sequence is preserved exactly under normalization.

---

## 30. Scaled Copies of OEIS A185023

Define the scaled stopping-time function on the domain of multiples of the scaling factor.

For every corresponding starting value,

$$
a_r(4^r k)=a(k)
$$

Hence,

$$
\boxed{a_r(4^r k)=a_0(k)}
$$

The numerical stopping-time sequence remains unchanged when indexed by the normalized positive integer k.

| Normalized starting value | Base stopping time | r = 1 starting value | Scaled stopping time |
|---:|---:|---:|---:|
| 1 | 0 | 4 | 0 |
| 2 | 2 | 8 | 2 |
| 3 | 1 | 12 | 1 |
| 4 | 5 | 16 | 5 |
| 5 | 4 | 20 | 4 |
| 6 | 3 | 24 | 3 |
| 7 | 3 | 28 | 3 |
| 8 | 7 | 32 | 7 |
| 9 | 2 | 36 | 2 |
| 10 | 21 | 40 | 21 |

The scaled family is mathematically related to OEIS A185023 through exact conjugacy.

No separate OEIS registration is claimed for each scaling level.

---

## 31. Representative Scaled Trajectories

Consider the base trajectory

$$
8\to11\to15\to5\to7\to9\to3\to1
$$

At scaling level one,

$$
32\to44\to60\to20\to28\to36\to12\to4
$$

At scaling level two,

$$
128\to176\to240\to80\to112\to144\to48\to16
$$

At scaling level three,

$$
512\to704\to960\to320
$$

$$
320\to448\to576\to192\to64
$$

Every corresponding trajectory has seven elementary iterations.

| r | Starting value | Terminal value | Stopping time | Maximum state |
|---:|---:|---:|---:|---:|
| 0 | 8 | 1 | 7 | 15 |
| 1 | 32 | 4 | 7 | 60 |
| 2 | 128 | 16 | 7 | 240 |
| 3 | 512 | 64 | 7 | 960 |
| 4 | 2,048 | 256 | 7 | 3,840 |
| 5 | 8,192 | 1,024 | 7 | 15,360 |

These examples illustrate exact state scaling and exact stopping-time invariance.

---

## 32. Preservation of First-Descent Times

The following is an additional consequence of the exact orbit identity.

Define the first-descent time as the first positive iteration at which the orbit becomes smaller than its starting value.

For the base map,

$$
\sigma_0(k)=\min\{j\geq1:T^j(k)\lt k\}
$$

For the scaled map,

$$
\sigma_r(n)=\min\{j\geq1:T_r^j(n)\lt n\}
$$

Since multiplication by a positive scaling factor preserves strict inequalities,

$$
T_r^j(4^r k)\lt4^r k
$$

if and only if

$$
T^j(k)\lt k
$$

Consequently,

$$
\boxed{\sigma_r(4^r k)=\sigma_0(k)}
$$

If no first descent exists, both corresponding first-descent times are infinite.

This is a derived structural consequence, rather than an additional independently reported computational record.

---

## 33. Scaling of Maximum Intermediate Values

For a base orbit reaching one, define the maximum intermediate value by

$$
M_0(k)=\max_{0\leq j\leq\tau_0(k)}T^j(k)
$$

For the corresponding scaled orbit,

$$
M_r(n)=\max_{0\leq j\leq\tau_r(n)}T_r^j(n)
$$

By exact orbit correspondence,

$$
M_r(4^r k)=\max_{0\leq j\leq\tau_0(k)}4^r T^j(k)
$$

The positive constant can be taken outside the maximum.

Therefore,

$$
\boxed{M_r(4^r k)=4^r M_0(k)}
$$

The iteration indices at which the maximum is attained are unchanged.

Absolute maximum intermediate values scale linearly with the scaling factor.

---

## 34. Preservation of Normalized Orbit Geometry

For every corresponding orbit state,

$$
\frac{T_r^j(4^r k)}{4^r k}
=
\frac{T^j(k)}{k}
$$

Consequently,

$$
\boxed{\frac{M_r(4^r k)}{4^r k}=\frac{M_0(k)}{k}}
$$

The normalized peak-to-start ratio is invariant.

The scaling changes the absolute numerical size of the orbit but does not change its relative geometry.

Expansion factors, contraction factors, and relative excursions are preserved.

---

## 35. Preservation of Functional Graph Structure

The base map defines a directed functional graph whose vertices are positive integers.

Every vertex has one outgoing edge,

$$
k\to T(k)
$$

The corresponding scaled graph has vertices in the domain of positive multiples of the scaling factor.

Its edges are

$$
4^r k\to T_r(4^r k)
$$

Using conjugacy,

$$
4^r k\to4^r T(k)
$$

Therefore,

$$
k\to T(k)
$$

corresponds exactly to

$$
4^r k\to4^r T(k)
$$

The scaling bijection is a directed functional graph isomorphism.

All incoming and outgoing edge relationships are preserved.

---

## 36. Exact Inverse Branches of the Base Map

The inverse branches can be derived directly from the quotient-based representation.

Let y be a positive target state.

### Division predecessor

From

$$
T(x)=\frac x3=y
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

This is an integer precisely when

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

This is an integer precisely when

$$
y\equiv3\pmod4
$$

The resulting predecessor structure is:

| Target residue modulo 4 | Division predecessor | Additional affine predecessor |
|---:|---|---|
| 0 | 3y | None |
| 1 | 3y | (3y + 1) / 4 |
| 2 | 3y | None |
| 3 | 3y | (3y - 1) / 4 |

These inverse formulas are supplementary deductions from the base branch definitions.

---

## 37. Inverse-Tree Transport to the Scaled Domains

Let the scaled target be

$$
w=4^r y
$$

The division predecessor is

$$
\boxed{x=3w}
$$

The negative affine predecessor is

$$
\boxed{x=\frac{3w+4^r}{4}}
$$

provided that the normalized target satisfies

$$
y\equiv1\pmod4
$$

The positive affine predecessor is

$$
\boxed{x=\frac{3w-4^r}{4}}
$$

provided that

$$
y\equiv3\pmod4
$$

The normalized target conditions are essential for ensuring membership in the scaled domain.

Define the base predecessor set by

$$
P_0(y)=\{k\in\mathbb{N}:T(k)=y\}
$$

Define the scaled predecessor set by

$$
P_r(w)=\{n\in D_r:T_r(n)=w\}
$$

Then

$$
\boxed{P_r(4^r y)=4^r P_0(y)}
$$

Here multiplication of a set by a positive integer means multiplication of every element by that integer.

All inverse trees are transported exactly by the scaling bijection.

---

## 38. Examples of Immediate Predecessors

For the base target one,

$$
P_0(1)=\{1,3\}
$$

For the base target two,

$$
P_0(2)=\{6\}
$$

For the base target three,

$$
P_0(3)=\{2,9\}
$$

For the base target five,

$$
P_0(5)=\{4,15\}
$$

At scaling level one,

$$
P_1(4)=\{4,12\}
$$

$$
P_1(8)=\{24\}
$$

$$
P_1(12)=\{8,36\}
$$

$$
P_1(20)=\{16,60\}
$$

| Base target | Base predecessors | Scaled target at r = 1 | Scaled predecessors |
|---:|---|---:|---|
| 1 | 1, 3 | 4 | 4, 12 |
| 2 | 6 | 8 | 24 |
| 3 | 2, 9 | 12 | 8, 36 |
| 5 | 4, 15 | 20 | 16, 60 |

---

## 39. The Constant-Term Discrepancy of the Unscaled Map

The original map applied directly to a scaled input must be distinguished from the induced scaled map.

In general,

$$
T(4^r k)\neq4^r T(k)
$$

Define

$$
\delta_r=\frac{4^r-1}{3}
$$

Since the numerator is divisible by three, this discrepancy is an integer.

For the division branch,

$$
T(4^r k)=4^r T(k)
$$

when

$$
k\equiv0\pmod3
$$

For the negative affine branch,

$$
\boxed{T(4^r k)=4^r T(k)+\delta_r}
$$

when

$$
k\equiv1\pmod3
$$

For the positive affine branch,

$$
\boxed{T(4^r k)=4^r T(k)-\delta_r}
$$

when

$$
k\equiv2\pmod3
$$

The discrepancy originates from the difference between the original correction of magnitude one and the scaled correction of magnitude 4ʳ.

---

## 40. Derivation of the Constant-Term Discrepancy

For the negative affine branch,

$$
T(4^r k)=\frac{4^{r+1}k-1}{3}
$$

Meanwhile,

$$
4^r T(k)=\frac{4^{r+1}k-4^r}{3}
$$

Subtracting gives

$$
T(4^r k)-4^r T(k)=\frac{4^r-1}{3}
$$

For the positive affine branch,

$$
T(4^r k)=\frac{4^{r+1}k+1}{3}
$$

and

$$
4^r T(k)=\frac{4^{r+1}k+4^r}{3}
$$

Subtracting gives

$$
T(4^r k)-4^r T(k)=-\frac{4^r-1}{3}
$$

The division branch has zero discrepancy.

This establishes the complete constant-term relation.

---

## 41. Failure of Lattice Preservation Under the Original Map

For every positive scaling exponent,

$$
0\lt\delta_r\lt4^r
$$

Consequently, the discrepancy is nonzero and is not divisible by the scaling factor.

For states selecting either affine branch, the original unscaled map therefore leaves the scaled lattice.

For example, at scaling level one,

$$
T(4)=5
$$

but

$$
T_1(4)=4
$$

The original output five is not a multiple of four.

At scaling level two,

$$
T(16)=21
$$

but

$$
T_2(16)=16
$$

The original output 21 is not a multiple of 16.

Therefore, the original map does not preserve the scaled domain for positive scaling exponents.

The induced map preserves the domain exactly.

---

## 42. Numerical Values of the Constant-Term Discrepancy

The discrepancy is

$$
\delta_r=\frac{4^r-1}{3}
$$

| r | Scaling factor | Discrepancy |
|---:|---:|---:|
| 0 | 1 | 0 |
| 1 | 4 | 1 |
| 2 | 16 | 5 |
| 3 | 64 | 21 |
| 4 | 256 | 85 |
| 5 | 1,024 | 341 |
| 6 | 4,096 | 1,365 |
| 7 | 16,384 | 5,461 |
| 8 | 65,536 | 21,845 |
| 9 | 262,144 | 87,381 |
| 10 | 1,048,576 | 349,525 |

For positive r, the discrepancy can also be expressed as a geometric sum.

$$
\boxed{\delta_r=\sum_{i=0}^{r-1}4^i}
$$

The discrepancy sequence satisfies

$$
\delta_{r+1}=4\delta_r+1
$$

with initial value

$$
\delta_0=0
$$

---

## 43. Generalization Beyond Powers of Four

The structural construction can be extended to other positive scaling factors.

Let q be a positive integer satisfying

$$
q\equiv1\pmod3
$$

Define

$$
D_q=q\mathbb{N}
$$

and

$$
S_q(k)=qk
$$

The corresponding induced map is

$$
T_q(qk)=qT(k)
$$

The conjugacy relation is

$$
\boxed{T_q=S_q\circ T\circ S_q^{-1}}
$$

The congruence condition ensures that multiplication by q preserves the original residue-class labels.

The explicit affine branches are

$$
\frac{4n-q}{3}
$$

and

$$
\frac{4n+q}{3}
$$

The division branch remains

$$
\frac n3
$$

The abstract conjugacy construction itself can be defined for any positive integer q.

The condition that q is congruent to one modulo three is needed for preserving the same explicit residue-based branch labels.

The powers of four form the natural multiplicative family emphasized in the present research.

---

## 44. Counting the Scaled Arithmetic Domains

For a positive integer cutoff X, the number of positive multiples of the scaling factor not exceeding X is

$$
\boxed{A_r(X)=\left\lfloor\frac{X}{4^r}\right\rfloor}
$$

For an inclusive normalized cutoff N,

$$
A_r(4^r N)=\left\lfloor\frac{4^r N}{4^r}\right\rfloor
$$

Therefore,

$$
\boxed{A_r(4^r N)=N}
$$

Every corresponding scaled finite set contains exactly the same number of admissible starting values as the base finite set.

The absolute numerical cutoff increases with the scaling factor.

The number of corresponding starting values does not.

---

## 45. Natural Density of the Scaled Domains

The natural density of the positive multiples of the scaling factor is

$$
d(D_r)=\lim_{X\to\infty}\frac{A_r(X)}{X}
$$

Using the exact counting formula,

$$
\boxed{d(D_r)=\frac{1}{4^r}}
$$

| r | Natural density |
|---:|---:|
| 0 | 1 |
| 1 | 1/4 |
| 2 | 1/16 |
| 3 | 1/64 |
| 4 | 1/256 |
| 5 | 1/1,024 |

The scaled domains become progressively sparser within the positive integers.

Nevertheless, every scaled domain is countably infinite and dynamically conjugate to the base domain.

---

## 46. Original Computational Verification Through 10⁹

[![Original Research](https://zenodo.org/badge/DOI/10.5281/zenodo.22195651.svg)](https://doi.org/10.5281/zenodo.22195651)

The earlier computational study reported verification of every positive starting value satisfying

$$
1\leq k\leq10^9
$$

The number of starting values was

$$
\boxed{1{,}000{,}000{,}000}
$$

Every starting value in this reported finite range reached one.

The present scaled-family article uses this earlier computation as its original numerical foundation.

The structural conjugacy theorem is independent of the finite computational cutoff.

---

## 47. Original Maximum Stopping-Time Record

The original computational investigation reported a maximum stopping time of

$$
\boxed{\tau_{\max}=540}
$$

The corresponding starting value was

$$
\boxed{k=972{,}526{,}420}
$$

This record refers to the original verification through one billion positive starting values.

The corresponding scaled starting value is

$$
n_r=4^r\cdot972{,}526{,}420
$$

By stopping-time invariance,

$$
\boxed{\tau_r(n_r)=540}
$$

The record transfers to every corresponding scaled finite verification set.

---

## 48. Original Maximum Intermediate-Value Record

The largest intermediate value reported in the original computation was

$$
\boxed{M_{\max}=193{,}592{,}042{,}138{,}992{,}737}
$$

The corresponding starting value was

$$
\boxed{k=918{,}487{,}522}
$$

The corresponding scaled starting value is

$$
n_r=4^r\cdot918{,}487{,}522
$$

The scaled maximum intermediate value is

$$
\boxed{M_r(n_r)=4^r\cdot193{,}592{,}042{,}138{,}992{,}737}
$$

The maximum stopping-time record and maximum intermediate-value record arise from different starting values.

Both records refer specifically to the original verification through 10⁹.

---

## 49. Consolidated Original Computational Results

| Computational quantity | Reported value |
|---|---:|
| Inclusive verification cutoff | 1,000,000,000 |
| Positive starting values | 1,000,000,000 |
| Reported terminal attractor | 1 |
| Maximum stopping time | 540 |
| Starting value for maximum stopping time | 972,526,420 |
| Maximum intermediate value | 193,592,042,138,992,737 |
| Starting value for maximum intermediate value | 918,487,522 |
| Counterexamples within verified range | None reported |

These results are finite computational observations.

They do not establish the absence of additional periodic orbits or divergent trajectories outside the verified range.

---

## 50. Transfer of the Original Finite Verification

Define the original finite base verification set by

$$
F_0=\{k\in\mathbb{N}:k\leq10^9\}
$$

The corresponding scaled finite set is

$$
F_r=4^r F_0
$$

Equivalently,

$$
F_r=\{n\in D_r:n\leq4^r\cdot10^9\}
$$

The scaling bijection restricts to a bijection between the finite sets.

Therefore,

$$
\boxed{|F_r|=1{,}000{,}000{,}000}
$$

Every starting value in the corresponding scaled finite set reaches the fixed point 4ʳ, provided the reported base verification is correct.

The finite verification transfers algebraically.

No independently executed exhaustive scan is required at every scaling level.

---

## 51. Original Verification Cutoffs Across Scaling Levels

The original corresponding absolute cutoff is

$$
X_r=4^r\cdot10^9
$$

| r | Scaling factor | Inclusive scaled cutoff | Admissible starts |
|---:|---:|---:|---:|
| 0 | 1 | 1,000,000,000 | 1,000,000,000 |
| 1 | 4 | 4,000,000,000 | 1,000,000,000 |
| 2 | 16 | 16,000,000,000 | 1,000,000,000 |
| 3 | 64 | 64,000,000,000 | 1,000,000,000 |
| 4 | 256 | 256,000,000,000 | 1,000,000,000 |
| 5 | 1,024 | 1,024,000,000,000 | 1,000,000,000 |
| 6 | 4,096 | 4,096,000,000,000 | 1,000,000,000 |
| 7 | 16,384 | 16,384,000,000,000 | 1,000,000,000 |
| 8 | 65,536 | 65,536,000,000,000 | 1,000,000,000 |
| 9 | 262,144 | 262,144,000,000,000 | 1,000,000,000 |
| 10 | 1,048,576 | 1,048,576,000,000,000 | 1,000,000,000 |

Every row represents the same normalized finite collection of base trajectories.

These are inherited verification results, not separate independent exhaustive computations.

---

## 52. Transfer of the Original Maximum Stopping-Time Record

The original maximum stopping time remains unchanged at every scaling level.

$$
\boxed{\tau_{r,\max}=540}
$$

The corresponding record-producing starting value scales according to

$$
n_{r,\max}=4^r\cdot972{,}526{,}420
$$

| r | Scaling factor | Corresponding record-producing start | Maximum stopping time |
|---:|---:|---:|---:|
| 0 | 1 | 972,526,420 | 540 |
| 1 | 4 | 3,890,105,680 | 540 |
| 2 | 16 | 15,560,422,720 | 540 |
| 3 | 64 | 62,241,690,880 | 540 |
| 4 | 256 | 248,966,763,520 | 540 |
| 5 | 1,024 | 995,867,054,080 | 540 |
| 6 | 4,096 | 3,983,468,216,320 | 540 |

These records apply to the scaled copies of the original 10⁹ verification set.

---

## 53. Transfer of the Original Maximum Intermediate-Value Record

Let

$$
P=193{,}592{,}042{,}138{,}992{,}737
$$

The corresponding scaled record is

$$
\boxed{P_r=4^r P}
$$

The starting value is

$$
n_r=4^r\cdot918{,}487{,}522
$$

| r | Corresponding starting value | Corresponding maximum intermediate value |
|---:|---:|---:|
| 0 | 918,487,522 | 193,592,042,138,992,737 |
| 1 | 3,673,950,088 | 774,368,168,555,970,948 |
| 2 | 14,695,800,352 | 3,097,472,674,223,883,792 |
| 3 | 58,783,201,408 | 12,389,890,696,895,535,168 |
| 4 | 235,132,805,632 | 49,559,562,787,582,140,672 |
| 5 | 940,531,222,528 | 198,238,251,150,328,562,688 |

The absolute peak values increase with the scaling factor.

The normalized peak-to-start ratio remains unchanged.

---

## 54. Subsequent Extended Computational Verification Through 10¹¹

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
1\leq k\leq10^{11}
$$

The number of positive starting values is

$$
\boxed{100{,}000{,}000{,}000}
$$

The extended verification is also identified in the research author's contributed comment within OEIS A185023.

---

## 55. Comparison of the Original and Extended Verification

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

## 56. Algebraic Transfer of the Extended Verification

Define the extended finite base set by

$$
E_0=\{k\in\mathbb{N}:k\leq10^{11}\}
$$

The corresponding scaled set is

$$
E_r=4^r E_0
$$

Equivalently,

$$
E_r=\{n\in D_r:n\leq4^r\cdot10^{11}\}
$$

For every verified base starting value, there exists a nonnegative iteration index j satisfying

$$
T^j(k)=1
$$

By exact conjugacy,

$$
T_r^j(4^r k)=4^r T^j(k)
$$

Consequently,

$$
\boxed{T_r^j(4^r k)=4^r}
$$

The number of corresponding starting values is

$$
\boxed{|E_r|=100{,}000{,}000{,}000}
$$

The transfer is an exact mathematical consequence of the conjugacy theorem, conditional on the correctness of the reported extended base verification.

---

## 57. Extended Verification Cutoffs Across Scaling Levels

The extended corresponding absolute cutoff is

$$
\boxed{Y_r=4^r\cdot10^{11}}
$$

| r | Scaling factor | Inclusive scaled cutoff |
|---:|---:|---:|
| 0 | 1 | 100,000,000,000 |
| 1 | 4 | 400,000,000,000 |
| 2 | 16 | 1,600,000,000,000 |
| 3 | 64 | 6,400,000,000,000 |
| 4 | 256 | 25,600,000,000,000 |
| 5 | 1,024 | 102,400,000,000,000 |
| 6 | 4,096 | 409,600,000,000,000 |
| 7 | 16,384 | 1,638,400,000,000,000 |
| 8 | 65,536 | 6,553,600,000,000,000 |
| 9 | 262,144 | 26,214,400,000,000,000 |
| 10 | 1,048,576 | 104,857,600,000,000,000 |
| 11 | 4,194,304 | 419,430,400,000,000,000 |
| 12 | 16,777,216 | 1,677,721,600,000,000,000 |

Each row contains exactly one hundred billion corresponding admissible starting values.

The increasing absolute cutoffs do not represent an increasing number of independently verified normalized trajectories.

The inherited verification applies only to the appropriate scaled arithmetic domain and its induced map.

---

## 58. Arithmetic Precision and Computational Limitations

The subsequent extended computational publication identifies its verification methodology as a 128-bit exhaustive certification.

However, the exact conjugacy theorem applies to arbitrarily large scaling exponents.

There is no fixed-width integer type capable of representing every state of the complete infinite scaled family.

Even when all base states in a particular computation fit within a fixed-width representation, sufficiently large scaling factors may produce states outside that representation.

For example, the maximum representable unsigned 128-bit integer is

$$
2^{128}-1
$$

Direct scaled computation requires sufficient arithmetic precision for the scaled states and intermediate affine numerators.

The normalized computational method avoids unnecessary growth caused solely by scaling.

One may compute the base trajectory and multiply its states by the scaling factor only when scaled output is required.

Arbitrary-precision arithmetic is appropriate for general reference implementations.

The absence of a finite upper bound on the mathematical scaling parameter must not be confused with unlimited fixed-width computational capacity.

---

## 59. Supplementary Probabilistic Drift Interpretation

The following is a supplementary heuristic derived from the branch structure.

It is not part of the exact conjugacy proof.

Under a uniform residue-class model, the three residue classes modulo three each have probability

$$
\frac13
$$

The division branch has multiplier

$$
\frac13
$$

The two affine branches have asymptotic multiplier

$$
\frac43
$$

The idealized arithmetic mean multiplier is

$$
\frac13\cdot\frac13+\frac23\cdot\frac43
$$

Therefore,

$$
\boxed{\frac19+\frac89=1}
$$

The idealized geometric mean multiplier is

$$
G=\left(\frac13\right)^{1/3}\left(\frac43\right)^{2/3}
$$

Equivalently,

$$
\boxed{G=\frac{4^{2/3}}{3}}
$$

Numerically,

$$
G\approx0.8399473666
$$

The corresponding logarithmic drift is

$$
\mu=\frac13\log\left(\frac13\right)+\frac23\log\left(\frac43\right)
$$

Hence,

$$
\boxed{\mu=\frac23\log4-\log3}
$$

Numerically,

$$
\mu\approx-0.1744160479
$$

The negative idealized logarithmic drift suggests a tendency toward contraction.

However, deterministic orbit residues need not behave as independent uniform random variables.

The additive corrections also affect the exact multipliers.

Therefore, this heuristic does not establish universal convergence.

---

## 60. Preservation of the Drift Model Under Scaling

For corresponding states,

$$
n=4^r k
$$

The exact one-step ratio satisfies

$$
\frac{T_r(n)}{n}
=
\frac{4^r T(k)}{4^r k}
$$

Consequently,

$$
\boxed{\frac{T_r(n)}{n}=\frac{T(k)}{k}}
$$

The logarithmic increment is also preserved.

$$
\log\left(\frac{T_r(n)}{n}\right)
=
\log\left(\frac{T(k)}{k}\right)
$$

Thus the scaling transformation preserves the exact relative expansion and contraction behavior of corresponding states.

Any probabilistic model based on the normalized branch dynamics transfers to the scaled family.

Its heuristic status remains unchanged.

---

## 61. Strong Global Computational Conjecture

The base reaching-one conjecture states:

For every positive integer k, there exists a nonnegative integer j such that

$$
\boxed{T^j(k)=1}
$$

The corresponding strong scaled-family conjecture states:

For every nonnegative integer r and every positive integer k, there exists a nonnegative integer j such that

$$
\boxed{T_r^j(4^r k)=4^r}
$$

There is no finite upper bound on the scaling exponent.

The conjecture covers the complete infinite family of scaled arithmetic domains.

The reported computational verification through 10¹¹ provides finite evidence for the base conjecture.

It does not constitute a proof of the global statement.

---

## 62. Exact Equivalence of the Base and Scaled Conjectures

Assume the base reaching-one conjecture is true.

For every positive integer k, there exists a nonnegative integer j satisfying

$$
T^j(k)=1
$$

The exact iterate identity then gives

$$
T_r^j(4^r k)=4^r T^j(k)
$$

Therefore,

$$
T_r^j(4^r k)=4^r
$$

Thus the base conjecture implies the scaled conjecture at every scaling level.

Conversely, suppose the reaching-fixed-point conjecture is true for any particular scaled domain.

Then for every positive integer k,

$$
T_r^j(4^r k)=4^r
$$

for some nonnegative integer j.

Dividing the exact iterate identity by the scaling factor gives

$$
T^j(k)=1
$$

Consequently, convergence on any complete scaled domain implies convergence on the base domain.

The conjectures are exactly equivalent.

$$
\boxed{\text{Base convergence}\iff\text{Scaled convergence}}
$$

The scaling family does not introduce an independent unresolved convergence problem at each scaling level.

---

## 63. Finite Exclusion of Additional Periodic Orbits

Suppose a hypothetical periodic orbit of the base map contains a positive state within the verified finite range.

If the reported exhaustive verification is correct, the trajectory beginning at that state reaches one.

A periodic orbit containing such a state must therefore coincide with the fixed-point orbit at one.

Consequently, any additional positive periodic orbit must avoid the entire verified finite range.

The same statement transfers to the corresponding scaled verification sets.

This is a finite exclusion result.

It does not prove that no additional periodic orbit exists outside the verified range.

---

## 64. Mathematical and Computational Status

| Statement | Status |
|---|---|
| Arithmetic well-definedness | Proved |
| Closure of the base domain | Proved |
| Unique positive base fixed point | Proved |
| Closure of every scaled domain | Proved |
| Modular scaling identity | Proved |
| Scaling bijection | Proved |
| Exact one-step conjugacy | Proved |
| Exact iterate identity | Proved |
| Complete orbit correspondence | Proved |
| Preservation of minimal cycle periods | Proved |
| Stopping-time invariance | Proved |
| First-descent-time invariance | Derived exact consequence |
| Scaling of maximum intermediate values | Proved consequence |
| Preservation of normalized orbit geometry | Derived exact consequence |
| Inverse-tree transport | Derived exact consequence |
| Constant-term discrepancy | Proved |
| Generalization to scaling factors congruent to one modulo three | Established algebraically |
| Original verification through 10⁹ | Reported finite computation |
| Extended verification through 10¹¹ | Reported subsequent finite computation |
| Transfer of finite verification | Exact conditional consequence |
| Negative logarithmic drift | Supplementary heuristic |
| Universal convergence | Open |
| Global absence of additional cycles | Open |
| Global absence of divergent trajectories | Open |

The distinction between mathematical proof, finite computational evidence, and probabilistic heuristic is essential.

---

## 65. Python Reference Implementation

The following supplementary reference implementation uses Python arbitrary-precision integers.

It implements the base map, scaled maps, stopping times, orbit statistics, inverse branches, and exact conjugacy checks.

It is intended for independent mathematical consistency checks and small-scale reproducibility.

It is not the original 128-bit production implementation.

```python
from fractions import Fraction


def require_positive_integer(n):
    if not isinstance(n, int) or n < 1:
        raise ValueError("Expected a positive integer.")


def require_scale(r):
    if not isinstance(r, int) or r < 0:
        raise ValueError("Expected a nonnegative integer scale.")


def scaling_factor(r):
    require_scale(r)
    return 4 ** r


def base_map(n):
    require_positive_integer(n)

    residue = n % 3

    if residue == 0:
        return n // 3

    if residue == 1:
        return (4 * n - 1) // 3

    return (4 * n + 1) // 3


def admissible(n, r):
    q = scaling_factor(r)

    return (
        isinstance(n, int)
        and n >= 1
        and n % q == 0
    )


def scaled_map(n, r):
    q = scaling_factor(r)

    if not admissible(n, r):
        raise ValueError("State is outside the scaled domain.")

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


def normalized_scaled_map(n, r):
    q = scaling_factor(r)

    if not admissible(n, r):
        raise ValueError("State is outside the scaled domain.")

    return q * base_map(n // q)


def iterate_base(n, steps):
    require_positive_integer(n)

    if not isinstance(steps, int) or steps < 0:
        raise ValueError("Invalid iteration count.")

    for _ in range(steps):
        n = base_map(n)

    return n


def iterate_scaled(n, r, steps):
    if not admissible(n, r):
        raise ValueError("State is outside the scaled domain.")

    if not isinstance(steps, int) or steps < 0:
        raise ValueError("Invalid iteration count.")

    for _ in range(steps):
        n = scaled_map(n, r)

    return n


def orbit_statistics(n, r=0, max_steps=1000000):
    q = scaling_factor(r)

    if not admissible(n, r):
        raise ValueError("State is outside the scaled domain.")

    if not isinstance(max_steps, int) or max_steps < 0:
        raise ValueError("Invalid step limit.")

    start = n
    peak = n
    peak_step = 0
    first_descent = None
    steps = 0
    trajectory = [n]
    seen = {n}

    while n != q:

        if steps >= max_steps:
            raise RuntimeError("Step limit reached.")

        n = scaled_map(n, r)
        steps += 1
        trajectory.append(n)

        if n > peak:
            peak = n
            peak_step = steps

        if first_descent is None and n < start:
            first_descent = steps

        if n != q and n in seen:
            raise RuntimeError("Additional cycle detected.")

        seen.add(n)

    return {
        "scale": r,
        "scaling_factor": q,
        "start": start,
        "terminal": n,
        "stopping_time": steps,
        "first_descent": first_descent,
        "peak": peak,
        "peak_step": peak_step,
        "peak_ratio": Fraction(peak, start),
        "trajectory": trajectory,
    }


def stopping_time(n, r=0, max_steps=1000000):
    result = orbit_statistics(n, r, max_steps)
    return result["stopping_time"]


def base_predecessors(y):
    require_positive_integer(y)

    result = {3 * y}

    if y % 4 == 1:
        result.add((3 * y + 1) // 4)

    elif y % 4 == 3:
        result.add((3 * y - 1) // 4)

    return result


def scaled_predecessors(w, r):
    q = scaling_factor(r)

    if not admissible(w, r):
        raise ValueError("Target is outside the scaled domain.")

    y = w // q

    result = {3 * w}

    if y % 4 == 1:
        result.add((3 * w + q) // 4)

    elif y % 4 == 3:
        result.add((3 * w - q) // 4)

    return result


def constant_discrepancy(r):
    q = scaling_factor(r)
    return (q - 1) // 3


def verify_constant_discrepancy(k, r):
    q = scaling_factor(r)
    delta = constant_discrepancy(r)

    left = base_map(q * k)
    right = q * base_map(k)

    residue = k % 3

    if residue == 0:
        assert left == right

    elif residue == 1:
        assert left == right + delta

    else:
        assert left == right - delta


def verify_one_step(k, r):
    q = scaling_factor(r)

    assert q % 3 == 1
    assert (q * k) % 3 == k % 3

    assert scaled_map(q * k, r) == q * base_map(k)

    assert scaled_map(q * k, r) == normalized_scaled_map(
        q * k, r
    )


def verify_iterates(k, r, steps):
    q = scaling_factor(r)

    left = iterate_scaled(q * k, r, steps)
    right = q * iterate_base(k, steps)

    assert left == right


def verify_orbit_statistics(k, r):
    q = scaling_factor(r)

    base = orbit_statistics(k)
    scaled = orbit_statistics(q * k, r)

    assert scaled["terminal"] == q

    assert (
        scaled["stopping_time"]
        == base["stopping_time"]
    )

    assert (
        scaled["first_descent"]
        == base["first_descent"]
    )

    assert scaled["peak"] == q * base["peak"]

    assert scaled["peak_step"] == base["peak_step"]

    assert scaled["peak_ratio"] == base["peak_ratio"]

    assert scaled["trajectory"] == [
        q * x for x in base["trajectory"]
    ]


def verify_inverse_branches(y, r):
    q = scaling_factor(r)

    base = base_predecessors(y)
    scaled = scaled_predecessors(q * y, r)

    assert scaled == {q * x for x in base}

    for x in base:
        assert base_map(x) == y

    for x in scaled:
        assert scaled_map(x, r) == q * y


def count_admissible(cutoff, r):
    if not isinstance(cutoff, int) or cutoff < 0:
        raise ValueError("Invalid cutoff.")

    return cutoff // scaling_factor(r)


def scaled_verification_cutoff(base_cutoff, r):
    require_positive_integer(base_cutoff)

    return scaling_factor(r) * base_cutoff


def verify_counting_identity(base_cutoff, r):
    cutoff = scaled_verification_cutoff(
        base_cutoff, r
    )

    assert count_admissible(cutoff, r) == base_cutoff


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


def verify_original_records():
    stopping_record = orbit_statistics(
        972526420
    )

    assert stopping_record["stopping_time"] == 540

    peak_record = orbit_statistics(
        918487522
    )

    assert (
        peak_record["peak"]
        == 193592042138992737
    )

    print("Original record trajectory checks passed.")


def verify_scaled_records(max_scale=8):
    for r in range(max_scale + 1):
        q = scaling_factor(r)

        stopping_record = orbit_statistics(
            q * 972526420, r
        )

        assert (
            stopping_record["stopping_time"]
            == 540
        )

        peak_record = orbit_statistics(
            q * 918487522, r
        )

        assert (
            peak_record["peak"]
            == q * 193592042138992737
        )

    print("Scaled record trajectory checks passed.")


def verify_family(max_start=1000, max_scale=8):
    for r in range(max_scale + 1):

        q = scaling_factor(r)

        assert scaled_map(q, r) == q

        for k in range(1, max_start + 1):

            verify_one_step(k, r)

            verify_iterates(k, r, 20)

            verify_constant_discrepancy(k, r)

            verify_orbit_statistics(k, r)

            verify_inverse_branches(k, r)

        verify_counting_identity(10 ** 9, r)

        verify_counting_identity(10 ** 11, r)

    print("Exact family consistency checks passed.")


def finite_scan(limit):
    require_positive_integer(limit)

    max_steps = -1
    max_steps_start = None

    max_peak = -1
    max_peak_start = None

    for n in range(1, limit + 1):

        result = orbit_statistics(n)

        if result["stopping_time"] > max_steps:
            max_steps = result["stopping_time"]
            max_steps_start = n

        if result["peak"] > max_peak:
            max_peak = result["peak"]
            max_peak_start = n

    return {
        "inclusive_cutoff": limit,
        "starting_values": limit,
        "maximum_stopping_time": max_steps,
        "maximum_stopping_time_start": max_steps_start,
        "maximum_peak": max_peak,
        "maximum_peak_start": max_peak_start,
    }


if __name__ == "__main__":

    verify_oeis_initial_terms()

    verify_original_records()

    verify_scaled_records(max_scale=8)

    verify_family(
        max_start=1000,
        max_scale=8
    )

    print(finite_scan(10000))

    print("All requested reference checks completed.")
```

The reference program uses a finite step limit and explicit repeated-state detection.

Reaching the step limit is treated as an unresolved computation, not as proof of divergence.

---

## 66. Expected Reference Verification Results

The Python reference implementation is designed to check:

- The initial 40 terms of OEIS A185023.
- The original maximum stopping-time trajectory.
- The original maximum intermediate-value trajectory.
- Scaled copies of both original record trajectories.
- One-step conjugacy.
- Exact iterate identities.
- Modular branch preservation.
- Arithmetic closure.
- Stopping-time invariance.
- First-descent-time invariance.
- Maximum intermediate-value scaling.
- Peak-index invariance.
- Normalized peak-ratio invariance.
- Inverse-branch transport.
- Constant-term discrepancy.
- Finite-domain counting identities.

If all assertions succeed, the expected messages include:

    OEIS initial-term check passed.
    Original record trajectory checks passed.
    Scaled record trajectory checks passed.
    Exact family consistency checks passed.
    All requested reference checks completed.

The small finite scan additionally prints its independently calculated record statistics.

Verifying the two published record-producing trajectories confirms their individual trajectory statistics.

It does not independently establish that they are global maxima over the entire original one-billion-start verification range.

The reference checks are not a replacement for the original exhaustive production computations.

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

## 68. Computational Reproducibility

The original research materials are associated with the following public archives:

- [Original computational article and materials](https://doi.org/10.5281/zenodo.22195651).
- [Related scaled-family note](https://doi.org/10.5281/zenodo.22195652).
- [Present structural research article](https://doi.org/10.5281/zenodo.22228200).
- [Extended 128-bit computational research](https://doi.org/10.5281/zenodo.22685074).
- [GitHub research repository](https://github.com/FarhadBanazadeh/sequence-computations).

The present article identifies the availability of the research article, LaTeX source, and computational data/code archive associated with the original investigation.

The supplementary reference implementation included in this README provides an additional transparent method for checking the mathematical identities.

A complete reproduction of the large-scale exhaustive computations should use the corresponding archived production source, documented execution parameters, and computational outputs.

No specific production filenames or command-line parameters are asserted here without inspection of the corresponding archive.

---

## 69. Machine-Readable Research and Attribution Metadata

```json
{
  "research_author": "Farhad Banazadeh",
  "orcid": "0009-0004-7023-0298",
  "manuscript_date": "2026-09-01",
  "article_doi": "10.5281/zenodo.22228200",
  "base_map": {
    "domain": "positive integers",
    "modulus": 3,
    "division_branch": "n/3",
    "negative_affine_branch": "(4*n-1)/3",
    "positive_affine_branch": "(4*n+1)/3",
    "unique_positive_fixed_point": 1
  },
  "scaled_family": {
    "scaling_factor": "4^r",
    "parameter": "nonnegative integer",
    "domain": "4^r times the positive integers",
    "fixed_point": "4^r",
    "exact_conjugacy": true,
    "stopping_time_invariance": true,
    "minimal_period_invariance": true,
    "peak_scaling": "4^r",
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
    "doi": "10.5281/zenodo.22195651",
    "inclusive_cutoff": 1000000000,
    "starting_values": 1000000000,
    "maximum_stopping_time": 540,
    "maximum_stopping_time_start": 972526420,
    "maximum_intermediate_value": "193592042138992737",
    "maximum_intermediate_value_start": 918487522
  },
  "extended_computation": {
    "doi": "10.5281/zenodo.22685074",
    "reported_inclusive_cutoff": 100000000000,
    "reported_starting_values": 100000000000,
    "arithmetic_precision": "128-bit",
    "increase_factor": 100
  }
}
```

This metadata is provided for research documentation and historical provenance.

It is not represented as an official OEIS data export.

---

## 70. Scientific Significance

The central scientific contribution of the present article is the exact structural reduction of an infinite family of arithmetic dynamical systems to a single base system.

The family contains infinitely many numerical domains.

Nevertheless, the conjugacy theorem establishes that their normalized dynamics are identical.

The scaling transformation preserves complete trajectories and all corresponding combinatorial orbit properties.

The result eliminates the mathematical need to establish the same dynamical equivalence separately for every scaling exponent.

The independent computational investigation provides substantial finite evidence for convergence.

The subsequent extension from 10⁹ to 10¹¹ strengthens the available finite computational evidence.

The original OEIS sequence registration provides the historical context of the stopping-time sequence.

The independently developed mathematical and computational research provides additional structural results, computational extensions, and reproducibility materials.

These contributions are scientifically distinct from the original sequence registration.

---

## 71. Open Mathematical Problems

The following questions remain unresolved within the scope of the present research.

### Global convergence

Does every positive integer reach one under the base ternary map?

### Additional periodic orbits

Does any positive periodic orbit other than the fixed point at one exist?

### Divergent trajectories

Can any positive starting value produce an orbit that never reaches one and never enters a periodic cycle?

### Deterministic residue statistics

Can the long-term residue-class behavior of individual trajectories be controlled rigorously?

### Stopping-time bounds

Can a universal upper bound for the stopping time be established as a function of the starting value?

### Maximum intermediate-value bounds

Can the maximum intermediate value be bounded rigorously for every positive starting value?

### Unscaled dynamics on scaled inputs

What additional arithmetic structure arises when the original map is applied directly to multiples of powers of four rather than using the induced scaled map?

### Broader scaled families

Can analogous structural results be developed for other residue-dependent affine arithmetic systems?

A proof of the base reaching-one conjecture would immediately establish the corresponding convergence theorem for every scaled domain.

---

## 72. Conclusion

The present research investigates a ternary Collatz-type arithmetic system and its infinite family of scaled domains.

The original map is based on division by three and two affine branches involving multiplication by four.

The associated stopping-time sequence is currently recorded as OEIS A185023.

The historical priority of the original sequence registration belongs to Michel Lagneau, whose entry is dated February 4, 2012.

According to the research author's account, the 2026 investigation originated independently, without prior knowledge of the existing OEIS entry.

The independently generated sequence was submitted under A399797 and was reportedly accepted and published before being identified as equivalent to A185023.

The subsequent editorial consolidation retained A185023 as the official sequence identifier.

The duplicate-removal record dated September 30, 2026 documents the relationship between the two identifiers.

The contributions attributed to Farhad Banazadeh on September 15, 2026 include recursive stopping-time formulas, a C implementation, the global convergence conjecture, and extended computational verification through 10¹¹.

The present structural article establishes the exact conjugacy

$$
\boxed{T_r=S_r\circ T\circ S_r^{-1}}
$$

and the complete iterate identity

$$
\boxed{T_r^j(4^r k)=4^r T^j(k)}
$$

Consequently, every scaled system is an exact dynamical copy of the base system.

Stopping times and minimal cycle periods are preserved.

Maximum intermediate values scale linearly.

The original finite computational verification through 10⁹ and the subsequent reported extension through 10¹¹ transfer to every corresponding scaled domain.

The global convergence problem remains open.

The mathematical theorem, finite computational evidence, and historical research attribution are maintained as separate but complementary aspects of the investigation.

---

## 73. Citation of the Present Research Article

Banazadeh, Farhad (2026).

**A Ternary (4k ± 1)/3 Collatz-Type Map and Its (4n ± 4ʳ)/3 Scaled Family.**

Zenodo.

Manuscript dated September 1, 2026.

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

## 74. Citation of the Original Computational Research

Banazadeh, Farhad (2026).

**A Ternary (4k ± 1)/3 Collatz-Type Map: Computational Verification up to 10⁹.**

Zenodo.

DOI: [10.5281/zenodo.22195651](https://doi.org/10.5281/zenodo.22195651).

### BibTeX

```bibtex
@misc{Banazadeh2026Ternary4kOriginal,
  author = {Banazadeh, Farhad},
  title = {A Ternary {$(4k \pm 1)/3$}
           Collatz-Type Map:
           Computational Verification up to {$10^9$}},
  year = {2026},
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22195651},
  url = {https://zenodo.org/records/22195651}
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

## 76. Citation of the Original OEIS Sequence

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

## 77. Citation of the OEIS Editorial Record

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

## 78. References

1. Banazadeh, F. (2026). *A Ternary (4k ± 1)/3 Collatz-Type Map: Computational Verification up to 10⁹*. Zenodo. [DOI: 10.5281/zenodo.22195651](https://doi.org/10.5281/zenodo.22195651).

2. Banazadeh, F. (2026). *A Ternary Collatz-Type Map and a Scaled Conjugate Family*. Zenodo. [DOI: 10.5281/zenodo.22195652](https://doi.org/10.5281/zenodo.22195652).

3. Banazadeh, F. (2026). *A Ternary (4k ± 1)/3 Collatz-Type Map and Its (4n ± 4ʳ)/3 Scaled Family*. Zenodo. [DOI: 10.5281/zenodo.22228200](https://doi.org/10.5281/zenodo.22228200).

4. Banazadeh, F. (2026). *Extended Computational Verification of the Ternary (4k ± 1)/3 Collatz-Type Map up to 10¹¹: A 128-Bit Exhaustive Certification*. Zenodo. [DOI: 10.5281/zenodo.22685074](https://doi.org/10.5281/zenodo.22685074).

5. Lagneau, M. (2012). *OEIS Sequence A185023*. The On-Line Encyclopedia of Integer Sequences. [A185023](https://oeis.org/A185023).

6. OEIS Foundation Inc. (2026). *Deleted Sequences — September 2026*. [Official editorial register](https://oeis.org/wiki/Deleted_sequences#September_2026).

7. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *The American Mathematical Monthly*, 92(1), 3–23. [DOI: 10.2307/2322189](https://doi.org/10.2307/2322189).

8. The On-Line Encyclopedia of Integer Sequences. [A006369](https://oeis.org/A006369).

9. The On-Line Encyclopedia of Integer Sequences. [A006577](https://oeis.org/A006577).

10. The On-Line Encyclopedia of Integer Sequences. [A006666](https://oeis.org/A006666).

---

## 79. Acknowledgments and Historical Research Integrity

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

## 80. Author Information and Research Resources

**Farhad Banazadeh**

Independent Mathematical Researcher

- ORCID: [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- Email: [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)
- GitHub: [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- Research repository: [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)
- OEIS profile: [Farhad Banazadeh](https://oeis.org/wiki/User:Farhad_Banazadeh)
- Associated OEIS entry: [A185023](https://oeis.org/A185023)
- Historical independent submission: A399797
- Original computational publication: [22195651](https://zenodo.org/records/22195651)
- Related structural note: [22195652](https://zenodo.org/records/22195652)
- Present structural article: [22228200](https://zenodo.org/records/22228200)
- Extended computational publication: [22685074](https://zenodo.org/records/22685074)

---

## 81. Keywords

Collatz-type map; generalized Collatz problem; ternary arithmetic dynamics; integer dynamical systems; modular arithmetic; residue-dependent affine transformations; division by three; multiplication by four; independent rediscovery; OEIS A185023; former OEIS A399797; OEIS contribution; historical research provenance; algebraic conjugacy; exact scaling; powers of four; invariant arithmetic domains; functional graph isomorphism; inverse trees; periodic orbits; fixed points; minimal periods; stopping-time invariance; first-descent times; maximum intermediate values; normalized orbit geometry; computational number theory; exhaustive verification; 128-bit arithmetic; computational reproducibility; probabilistic contraction; logarithmic drift; convergence conjecture; infinite scaled families.

---

## 82. Final Scientific Statement

The original historical authorship of OEIS A185023 belongs to Michel Lagneau.

The independently developed 2026 research, former independent submission A399797, subsequent computational investigations, officially attributed OEIS contributions, and the mathematical development presented in this scaled-family article are attributed to Farhad Banazadeh.

The exact structural theorem is

$$
\boxed{T_r^j(4^r k)=4^r T^j(k)}
$$

The corresponding global conjecture is

$$
\boxed{T_r^j(4^r k)=4^r}
$$

for some nonnegative iteration index j for every admissible starting value.

The structural equivalence is proved.

The original verification through 10⁹ and subsequent reported verification through 10¹¹ provide finite computational evidence.

Universal convergence remains an open mathematical problem.

---

**Original OEIS registration: A185023 (2012) • Independent rediscovery: Farhad Banazadeh (2026) • Former independent submission: A399797 • Official contributions: September 15, 2026 • Recorded duplicate removal: September 30, 2026 • Original verification: 10⁹ • Extended verification: 10¹¹ • Exact algebraic conjugacy • Infinite 4ʳ-scaled family • Global convergence open**

---
