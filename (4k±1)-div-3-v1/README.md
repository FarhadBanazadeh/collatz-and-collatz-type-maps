# A Ternary (4k ± 1)/3 Collatz-Type Map — Version 1

![Research](https://img.shields.io/badge/Research-Number%20Theory-blue)
![Version](https://img.shields.io/badge/Version-v1-orange)
![Verification](https://img.shields.io/badge/Verification-up%20to%2010%5E9-green)
![LaTeX](https://img.shields.io/badge/Source-LaTeX-blue)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22195652.svg)](https://doi.org/10.5281/zenodo.22195652)

## Research Overview

**A Ternary (4k ± 1)/3 Collatz-Type Map: Definition, Heuristic Analysis, and Computational Verification up to 10⁹**

**Author:** Farhad Banazadeh  
**Affiliation:** Independent Mathematical Researcher  
**Manuscript date:** August 30, 2026  
**Research version:** v1  
**DOI:** [10.5281/zenodo.22195652](https://doi.org/10.5281/zenodo.22195652)

This research introduces and investigates a ternary Collatz-type dynamical system on the positive integers, based on three residue classes modulo 3.

The manuscript presents the mathematical definition, logarithmic drift heuristic, orbit analysis, computational verification, record trajectories, and a conjecture concerning global convergence to the fixed point 1.

## 1. Mathematical Definition

Let

$$\mathbb{N}_{>0}=\{1,2,3,\ldots\}.$$

Define the map

$$T:\mathbb{N}_{>0}\longrightarrow\mathbb{N}_{>0}$$

by

$$
T(k)=
\begin{cases}
k/3, & k\equiv0\pmod3,\\
(4k-1)/3, & k\equiv1\pmod3,\\
(4k+1)/3, & k\equiv2\pmod3.
\end{cases}
$$

All three branches preserve positive integrality.

The map consists of one decreasing branch and two branches with asymptotic multiplicative growth factor 4/3.

The point 1 is fixed:

$$T(1)=1.$$

## 2. Orbit Structure

For a positive starting integer n, its orbit is defined by

$$n,T(n),T^2(n),T^3(n),\ldots$$

The stopping time is

$$\sigma(n)=\min\{m\geq0:T^m(n)=1\},$$

whenever such an integer m exists.

The maximum altitude of a terminating orbit is

$$P(n)=\max_{0\leq i\leq\sigma(n)}T^i(n).$$

### Selected Examples

```text
2 → 3 → 1

4 → 5 → 7 → 9 → 3 → 1

8 → 11 → 15 → 5 → 7 → 9 → 3 → 1

10 → 13 → 17 → 23 → 31 → 41 → 55 → 73
   → 97 → 129 → 43 → 57 → 19 → 25 → 33
   → 11 → 15 → 5 → 7 → 9 → 3 → 1
```

## 3. Average Logarithmic Drift

Under the heuristic assumption that the three residue classes occur with approximately equal frequency, the average logarithmic drift is

$$
\delta=
\frac13\log\left(\frac13\right)
+\frac23\log\left(\frac43\right).
$$

Equivalently,

$$
\delta=\frac23\log4-\log3
\approx-0.1744.
$$

The negative logarithmic drift suggests a statistical tendency toward decreasing orbit values.

However, the assumed residue-class frequencies have not been established for arbitrary trajectories. Therefore, this calculation is a heuristic rather than a proof of global convergence.

## 4. Exhaustive Computational Verification

The manuscript reports exhaustive computational verification over the complete interval

$$1\leq n\leq10^9.$$

| Computational parameter | Reported result |
|---|---:|
| Starting integers tested | 1,000,000,000 |
| Verification upper bound | 10⁹ |
| Observed terminal fixed point | 1 |
| Starting values reaching 1 | All tested values |
| Maximum stopping time | 540 steps |
| Computation time | 1,608.3 seconds |
| Computational platform | MacBook Pro (2012) |
| Parallel workers | 4 |

The reported computation used a Numba-JIT implementation.

No counterexample to convergence toward 1 was reported within the tested interval.

## 5. Computational Records

### Record 1 — Maximum Stopping Time

| Parameter | Value |
|---|---:|
| Starting integer | 972,526,420 |
| Stopping time | 540 |
| Maximum altitude | 18,094,445,548,713 |
| Peak step | 92 |
| Division branch count | 127 |
| Minus branch count | 206 |
| Plus branch count | 207 |
| Growing-branch proportion | Approximately 76.5% |

Final trajectory segment:

```text
33 → 11 → 15 → 5 → 7 → 9 → 3 → 1
```

### Record 2 — Maximum Orbit Altitude

| Parameter | Value |
|---|---:|
| Starting integer | 918,487,522 |
| Stopping time | 333 |
| Maximum altitude | 193,592,042,138,992,737 |
| Peak step | 163 |
| Division branch count | 84 |
| Minus branch count | 123 |
| Plus branch count | 126 |
| Growing-branch proportion | Approximately 74.8% |

Final trajectory segment:

```text
135 → 45 → 15 → 5 → 7 → 9 → 3 → 1
```

These two records illustrate the distinction between maximum stopping time and maximum orbit altitude.

The manuscript includes logarithmic trajectory profiles, record-evolution figures, and bit-length analysis.

## 6. Banazadeh's Ternary Stop-One Conjecture

**Conjecture.** Every positive integer eventually reaches the fixed point 1 under the ternary map defined above.

Equivalently,

$$
\forall n\in\mathbb{N}_{>0},\quad
\exists m\geq0:\ T^m(n)=1.
$$

The reported exhaustive verification up to 10⁹ provides finite computational evidence supporting this conjecture.

A general mathematical proof remains open.

## 7. Open Mathematical Problems

A complete resolution of the conjecture requires rigorous arguments addressing:

- Global convergence of arbitrary positive integer trajectories.
- Residue-class frequencies along iterated orbits.
- Exclusion of nontrivial periodic cycles.
- Exclusion of divergent trajectories.
- The relationship between local multiplicative growth and long-term contraction.

## 8. Repository Contents

| File type | Description |
|---|---|
| PDF | Original eight-page research manuscript |
| ZIP | Supplementary computational archive |
| TEX | LaTeX manuscript source |
| README.md | Mathematical and computational research overview |

## 9. Computational Reproducibility

According to the manuscript, the supplementary archive contains:

- Deterministic verification code.
- Raw trajectory records.
- Computational milestone information.
- Record trajectory figures.
- Record evolution figures.
- Record summary tables.
- Additional comparative analysis notes.
- SHA-256 integrity hashes.

The manuscript also documents an audit of the verification program and specifies that the corrected checker must explicitly implement the division branch for integers congruent to 0 modulo 3.

The verification program must follow the exact three-branch mathematical definition.

## 10. Scientific Scope and Limitations

This research distinguishes between:

- Exact mathematical definitions and elementary properties.
- Heuristic logarithmic drift analysis.
- Finite computational verification.
- Observed orbit behavior.
- Unresolved global convergence conjectures.

Computational verification over a finite interval does not establish convergence for every positive integer.

The reported results apply specifically to the ternary map defined in Section 1.

## 11. Research Version

This directory preserves Version 1 of the research, corresponding to the computational verification up to 10⁹.

Subsequent research versions and extended computational investigations are maintained separately to preserve the original scientific record and the development of the research.

## 12. OEIS Integration

[![OEIS](https://img.shields.io/badge/OEIS-A185023-green)](https://oeis.org/A185023)

The ternary Collatz-type map investigated in this manuscript is associated with the integer sequence **A185023** in The On-Line Encyclopedia of Integer Sequences (OEIS).

The sequence concerns the number of iterations required for a positive integer to reach the fixed point 1 under the corresponding ternary map.

- **OEIS identifier:** A185023
- **Original sequence author:** Michel Lagneau
- **Research contributor:** Farhad Banazadeh
- **OEIS entry:** https://oeis.org/A185023
- **Related research manuscript:** https://doi.org/10.5281/zenodo.22195652

The original sequence authorship is acknowledged and distinguished from the subsequent mathematical and computational research contributions.

## 13. Publication and Citation

**Banazadeh, Farhad (2026).**

*A Ternary (4k ± 1)/3 Collatz-Type Map: Definition, Heuristic Analysis, and Computational Verification up to 10⁹.*

Zenodo.

**DOI:** https://doi.org/10.5281/zenodo.22195652

### BibTeX

```bibtex
@misc{banazadeh2026ternaryv1,
  author = {Banazadeh, Farhad},
  title = {A Ternary (4k +/- 1)/3 Collatz-Type Map:
           Definition, Heuristic Analysis, and
           Computational Verification up to 10^9},
  year = {2026},
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22195652},
  url = {https://doi.org/10.5281/zenodo.22195652}
}
```

## 14. Author and Research Profiles

**Farhad Banazadeh**  
Independent Mathematical Researcher

- [ORCID — 0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- [DataCite Commons](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- [OEIS Research Profile](https://oeis.org/wiki/User:Farhad_Banazadeh)
- [Zenodo Research Manuscript](https://doi.org/10.5281/zenodo.22195652)
- [Collatz and Collatz-Type Maps Research Repository](https://github.com/FarhadBanazadeh/collatz-and-collatz-type-maps)

## 15. Research Keywords

Number Theory · Collatz-Type Maps · Ternary Collatz Map · Generalized Collatz Conjecture · Integer Dynamics · Modular Arithmetic · Residue Classes · Stopping Times · Orbit Altitude · Logarithmic Drift · Computational Verification · Computational Number Theory · Reproducible Research

---

**Farhad Banazadeh | Independent Mathematical Research | Version 1 | 2026**
