
# The Reduced (5k + 1(3))/4 Collatz-Type Domain with Four Observed Attractors — OEIS A401143 — V1

[![OEIS](https://img.shields.io/badge/OEIS-A401143-blue)](https://oeis.org/A401143)
[![Research](https://img.shields.io/badge/Research-Number%20Theory-purple)](https://doi.org/10.5281/zenodo.22726453)
[![Dynamics](https://img.shields.io/badge/Dynamics-Collatz--Type-blue)](https://doi.org/10.5281/zenodo.22726453)
[![Reduction](https://img.shields.io/badge/Reduction-Complete%202--Adic-blue)](https://doi.org/10.5281/zenodo.22726453)
[![Attractors](https://img.shields.io/badge/Observed%20Attractors-4-orange)](https://doi.org/10.5281/zenodo.22726453)
[![Fixed Point](https://img.shields.io/badge/Fixed%20Points-1-brightgreen)](https://doi.org/10.5281/zenodo.22726453)
[![Cycles](https://img.shields.io/badge/Observed%203--Cycles-3-orange)](https://doi.org/10.5281/zenodo.22726453)
[![Verification](https://img.shields.io/badge/Exhaustive%20Verification-10%5E10-brightgreen)](https://doi.org/10.5281/zenodo.22726453)
[![Verified Starts](https://img.shields.io/badge/Verified%20Starts-5%20Billion-brightgreen)](https://doi.org/10.5281/zenodo.22726453)
[![Unresolved](https://img.shields.io/badge/Unresolved%20Starts-0-brightgreen)](https://doi.org/10.5281/zenodo.22726453)
[![Arithmetic](https://img.shields.io/badge/Arithmetic-128--bit-blue)](https://doi.org/10.5281/zenodo.22726453)
[![Convergence](https://img.shields.io/badge/Global%20Convergence-Open-yellow)](https://doi.org/10.5281/zenodo.22726453)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22726453.svg)](https://doi.org/10.5281/zenodo.22726453)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39?logo=orcid)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-181717?logo=github)](https://github.com/FarhadBanazadeh)

## Publication and Research Information

**The Reduced 5k + 1(3)/4 Collatz-Type Domain with Four Observed Attractors**

**Algebraic Structure, Basin Statistics, Probabilistic Contraction, and Exhaustive Verification up to 10¹⁰**

- **Author:** [Farhad Banazadeh](https://orcid.org/0009-0004-7023-0298)
- **Affiliation:** Independent Researcher
- **Manuscript date:** September 10, 2026
- **Version:** V1
- **OEIS registration:** [A401143](https://oeis.org/A401143)
- **Zenodo record:** [22726453](https://zenodo.org/records/22726453)
- **DOI:** [10.5281/zenodo.22726453](https://doi.org/10.5281/zenodo.22726453)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)
- **Research fields:** Number Theory, Arithmetic Dynamics, Computational Mathematics, and Discrete Dynamical Systems

---

## 1. Research Overview

This research investigates a residue-dependent additive Collatz-type transformation on the positive odd integers, designated as the reduced (5k + 1(3))/4 domain.

The associated OEIS entry is [A401143](https://oeis.org/A401143).

Unlike the classical 3x + 1 transformation, this arithmetic system uses a multiplier of five and two strictly positive affine corrections.

The correction is selected deterministically according to the residue of the current state modulo four.

Every affine numerator is divisible by at least four. All remaining powers of two are then removed, producing a closed odd-to-odd dynamical system.

The map has four explicitly verified periodic attractors:

- The fixed point 1.
- The period-three cycle (31, 39, 49).
- The period-three cycle (37, 47, 59).
- The period-three cycle (61, 77, 97).

The original production computation exhaustively examined five billion positive odd starting values below 10¹⁰.

Every tested trajectory entered one of the four displayed attractors.

The principal contributions include:

- Exact formulation of the residue-dependent affine branches.
- Proof of arithmetic closure.
- Explicit verification of four periodic attractors.
- Exact Diophantine identities for arbitrary periodic orbits.
- Strict necessary inequalities for positive cycles.
- Complete two-adic valuation distribution.
- Negative logarithmic drift in the natural residue model.
- Exact inverse-branch formulas and modular restrictions.
- Arithmetic inverse-forest structure.
- Weighted inverse-branch interpretation of unequal basin frequencies.
- Exhaustive deterministic verification of five billion starts.
- Stopping-time and transient-growth records.
- Formulation of the global Four-Attractor Conjecture.

The exact algebraic results, finite computational verification, probabilistic interpretations, and unresolved global conjectures are kept logically distinct.

## 2. Definition of the Arithmetic Domain

Let D be the set of positive odd integers:

$$
D=\{1,3,5,7,9,11,\ldots\}.
$$

Every admissible state belongs to exactly one of two residue classes:

$$
x\equiv1\pmod4
$$

or

$$
x\equiv3\pmod4.
$$

The natural density of D among all positive integers is

$$
d(D)=\frac12.
$$

Even integers are not independent states of the reduced dynamical system.

## 3. Residue-Dependent Additive Correction

The correction function is defined by the following deterministic rule:

| Residue of x modulo 4 | Correction c(x) | Affine numerator |
|---:|---:|---|
| 1 | 3 | 5x + 3 |
| 3 | 1 | 5x + 1 |

Equivalently,

$$
\boxed{c(x)=4-(x\bmod4)}
$$

For every admissible state,

$$
c(x)\in\{1,3\}.
$$

Both corrections are strictly positive.

There is no arbitrary sign selection or random branch choice.

This positivity is fundamental to the arithmetic restrictions on periodic orbits.

## 4. Affine Numerator and Mandatory Division
