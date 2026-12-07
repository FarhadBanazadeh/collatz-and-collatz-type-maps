
# A 5ʳ-Scaled Family of the Reduced Ternary (5k ± 1)/4 Collatz-Type Map — V1

[![Research](https://img.shields.io/badge/Research-Number%20Theory-purple)](https://doi.org/10.5281/zenodo.22714150)
[![Conjugacy](https://img.shields.io/badge/Algebraic%20Conjugacy-Exact-brightgreen)](https://doi.org/10.5281/zenodo.22714150)
[![Scaling](https://img.shields.io/badge/Scaling-5%5Er-blue)](https://doi.org/10.5281/zenodo.22714150)
[![Verification](https://img.shields.io/badge/Inherited%20Verification-10%5E10-green)](https://doi.org/10.5281/zenodo.22709065)
[![Verified Starts](https://img.shields.io/badge/Inherited%20Starts-5%20Billion-brightgreen)](https://doi.org/10.5281/zenodo.22709065)
[![Attractors](https://img.shields.io/badge/Observed%20Attractors-2-orange)](https://doi.org/10.5281/zenodo.22714150)
[![OEIS](https://img.shields.io/badge/Base%20OEIS-A400174-red)](https://oeis.org/A400174)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22714150.svg)](https://doi.org/10.5281/zenodo.22714150)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0004--7023--0298-A6CE39?logo=orcid)](https://orcid.org/0009-0004-7023-0298)
[![GitHub](https://img.shields.io/badge/GitHub-FarhadBanazadeh-181717?logo=github)](https://github.com/FarhadBanazadeh)

## Publication

**A 5ʳ-Scaled Family of the Reduced Ternary (5k ± 1)/4 Collatz-Type Map**

**Exact Algebraic Conjugacy, Cycle Preservation, Orbit-Statistic Invariance, and Transfer of the 10¹⁰ Finite Verification**

- **Author:** [Farhad Banazadeh](https://orcid.org/0009-0004-7023-0298)
- **Affiliation:** Independent Researcher
- **Manuscript date:** September 11, 2026
- **Version:** V1
- **Research fields:** Number Theory, Computational Mathematics, Arithmetic Dynamics, and Discrete Dynamical Systems
- **Zenodo record:** [22714150](https://zenodo.org/records/22714150)
- **DOI:** [10.5281/zenodo.22714150](https://doi.org/10.5281/zenodo.22714150)
- **Base publication:** [10.5281/zenodo.22709065](https://doi.org/10.5281/zenodo.22709065)
- **Related base OEIS entry:** [A400174](https://oeis.org/A400174)
- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)

## 1. Research Overview

This research develops the complete nonnegative-integer-parameter family of scaled arithmetic dynamical systems associated with the reduced ternary (5k ± 1)/4 Collatz-type map.

The generalized first-compression form is

$$
\frac{5k\pm5^r}{4},\qquad r\geq0.
$$

The parameter r is a nonnegative integer.

The principal result is an exact algebraic conjugacy between the original reduced map and every corresponding scaled map.

The scaling transformation is

$$
\Phi_r(y)=5^r y.
$$

The fundamental identity is

$$
T_r(5^r y)=5^r T_0(y).
$$

This identity holds for every nonnegative integer r and every positive odd integer y.

It is not an asymptotic approximation or an empirical observation.

It establishes that the entire scaled family consists of algebraically equivalent copies of the original arithmetic dynamical system.

The principal contributions include:

- Definition of the full 5ʳ-scaled family.
- Exact preservation of the branch residue modulo 4.
- Exact preservation of complete two-adic valuations.
- Algebraic conjugacy for every nonnegative integer scaling parameter.
- Exact correspondence of all forward iterates.
- Preservation of periodic orbits and minimal periods.
- Transport of the fixed point and the observed three-cycle.
- Preservation of the Diophantine periodic-orbit equation.
- Invariance of capture times.
- Invariance of first-descent stopping times.
- Preservation of valuation and correction words.
- Scaling of reduced and raw affine peaks.
- Invariance of normalized peak ratios.
- Preservation of peak iteration indices.
- Exact transport of inverse branches and predecessor forests.
- Preservation of basin membership and corresponding finite basin proportions.
- Preservation of the two-adic valuation law and logarithmic drift model.
- Transfer of the exhaustive base verification of five billion odd starting values.
- Equivalence of the global convergence conjectures across the entire scaled family.

The scaling theorem does not prove unrestricted global convergence of the original system.

## 2. Relationship to the Base Research

The present work is a structural extension of the author's preceding research:

**Ternary (5k ± 1)/4 Collatz-Type Map with Two Observed Attractors: Exhaustive Computational Verification up to 10¹⁰ and Algebraic Structure.**

Base publication:

https://doi.org/10.5281/zenodo.22709065

Related OEIS registration:

https://oeis.org/A400174

The base study investigated:

- The reduced odd-to-odd arithmetic map.
- Two observed periodic attractors.
- Exact cycle equations.
- Two-adic valuation distributions.
- Negative logarithmic drift.
- Inverse-branch arithmetic.
- Basin structure.
- Exhaustive verification below 10¹⁰.

The present research establishes that all these structures have exact scaled counterparts.

The original computational results remain attributed to the base publication.

No new five-billion-start production scan is claimed for each scaling parameter.

## 3. Base Arithmetic Domain

Define the positive odd state space by

$$
S=\{1,3,5,7,9,\ldots\}.
$$

Equivalently,

$$
S=\{y\in\mathbb{Z}_{>0}:2\nmid y\}.
$$

Every admissible base state satisfies one of the two residue conditions:

$$
y\equiv1\pmod4
$$

or

$$
y\equiv3\pmod4.
$$

The branch selection depends exclusively on these residue classes.

The natural density of S among the positive integers is

$$
\frac12.
$$

## 4. Base Sign Selector

Define the residue-dependent correction function by the following rule:

| Residue modulo 4 | Correction |
|---:|---:|
| 1 | −1 |
| 3 | +1 |

Thus,

$$
\varepsilon(y)\in\{-1,+1\}.
$$

The base affine numerator is

$$
M_0(y)=5y+\varepsilon(y).
$$

Explicitly:

| Base residue | Affine numerator |
|---|---|
| y ≡ 1 mod 4 | 5y − 1 |
| y ≡ 3 mod 4 | 5y + 1 |

The sign is deterministic.

It is uniquely determined by the current odd state.

## 5. Base Two-Adic Reduction

For a positive integer n, let its complete two-adic valuation be

$$
\nu_2(n)=\max\{a\geq0:2^a\mid n\}.
$$

Define the odd-part reduction by

$$
R_2(n)=\frac{n}{2^{\nu_2(n)}}.
$$

The base reduced map is

$$
T_0(y)=R_2(M_0(y)).
$$

Equivalently,

$$
T_0(y)=\frac{5y+\varepsilon(y)}{2^{\nu_2(5y+\varepsilon(y))}}.
$$

The branch selector guarantees

$$
4\mid M_0(y).
$$

Therefore,

$$
\nu_2(M_0(y))\geq2.
$$

Every reduced step removes at least two factors of 2.

All additional factors of 2 are also removed.

Consequently,

$$
T_0(S)\subseteq S.
$$

## 6. The Scaled Arithmetic Domain

For each nonnegative integer r, define

$$
S_r=5^r S.
$$

Equivalently,

$$
S_r=\{5^r y:y\in S\}.
$$

The first scaled domains are:

| Parameter | Scaling factor | Initial domain elements |
|---:|---:|---|
| 0 | 1 | 1, 3, 5, 7, 9, 11, ... |
| 1 | 5 | 5, 15, 25, 35, 45, 55, ... |
| 2 | 25 | 25, 75, 125, 175, 225, 275, ... |
| 3 | 125 | 125, 375, 625, 875, 1125, 1375, ... |
| 4 | 625 | 625, 1875, 3125, 4375, 5625, 6875, ... |

Every state in the scaled domain has a unique representation

$$
x=5^r y,\qquad y\in S.
$$

The domains are nested:

$$
S_{r+1}\subseteq S_r.
$$

The scaling parameter specifies both the affine correction magnitude and the admissible state space.

Membership in the scaled domain does not require the exact five-adic valuation of x to equal r. Additional factors of 5 are allowed.

## 7. Definition of the Scaled Affine Map

For every admissible scaled state, define

$$
M_r(x)=5x+5^r\varepsilon(x).
$$

The two branches are:

| Residue modulo 4 | Scaled affine numerator |
|---|---|
| x ≡ 1 mod 4 | 5x − 5ʳ |
| x ≡ 3 mod 4 | 5x + 5ʳ |

The first-compression map is

$$
G_r(x)=\frac{5x+5^r\varepsilon(x)}4.
$$

The fully reduced map is

$$
T_r(x)=\frac{M_r(x)}{2^{\nu_2(M_r(x))}}.
$$

Equivalently,

$$
T_r(x)=R_2(G_r(x)).
$$

The mandatory division by 4 is included in the complete two-adic valuation.

The first-compression map alone is not necessarily odd-to-odd.

Complete removal of every additional factor of 2 is essential.

For r = 0, the scaled map reduces exactly to the base map.

## 8. Preservation of Residues Modulo 4

The scaling factor satisfies

$$
5\equiv1\pmod4.
$$

Consequently,

$$
5^r\equiv1\pmod4
$$

for every nonnegative integer r.

Therefore,

$$
5^r y\equiv y\pmod4.
$$

It follows immediately that

$$
\varepsilon(5^r y)=\varepsilon(y).
$$

This identity establishes exact preservation of the branch selector.

Corresponding base and scaled states always use the same signed branch.

No probabilistic assumption is required.

## 9. Exact Affine Scaling

**Lemma — Affine scaling identity.**

For every nonnegative integer r and every admissible base state,

$$
M_r(5^r y)=5^r M_0(y).
$$

**Proof.**

Using residue preservation,

$$
M_r(5^r y)=5(5^r y)+5^r\varepsilon(y).
$$

Factoring out the scaling coefficient gives

$$
M_r(5^r y)=5^r(5y+\varepsilon(y)).
$$

Hence,

$$
M_r(5^r y)=5^r M_0(y).
$$

This identity also establishes exact scaling of the first-compression map:

$$
G_r(5^r y)=5^r G_0(y).
$$

The affine correction and the principal multiplicative term scale together.

## 10. Exact Two-Adic Valuation Invariance

The scaling coefficient is odd:

$$
\nu_2(5^r)=0.
$$

For every nonzero integer n,

$$
\nu_2(5^r n)=\nu_2(n).
$$

Applying this identity to the affine numerator gives

$$
\nu_2(M_r(5^r y))=\nu_2(M_0(y)).
$$

Therefore, the complete number of factors of 2 removed during a corresponding step is identical in the base and scaled systems.

This includes:

- The two mandatory factors of 2.
- Every additional factor of 2.
- The total valuation accumulated over any matched finite trajectory segment.

The scaling changes the absolute magnitude of the affine numerator without changing its two-adic structure.

## 11. Arithmetic Closure of the Scaled Domain

**Proposition — Scaled-domain closure.**

For every nonnegative integer r,

$$
T_r(S_r)\subseteq S_r.
$$

**Proof.**

Let

$$
x=5^r y,\qquad y\in S.
$$

The affine and valuation identities imply

$$
T_r(x)=\frac{5^r M_0(y)}{2^{\nu_2(M_0(y))}}.
$$

Therefore,

$$
T_r(x)=5^r T_0(y).
$$

Since the base map returns a positive odd integer, the scaled output belongs to S_r.

Thus every scaled trajectory remains inside its admissible scaled domain.

## 12. The Scaling Bijection

Define

$$
\Phi_r:S\to S_r
$$

by

$$
\Phi_r(y)=5^r y.
$$

Its inverse is

$$
\Phi_r^{-1}(x)=\frac{x}{5^r}.
$$

The transformation is bijective.

It preserves:

- Positivity.
- Odd parity.
- Residue modulo 4.
- Ordering.
- Equality and strict inequalities.
- Branch selection.

The transformation provides the exact correspondence between base and scaled states.

## 13. Fundamental Algebraic Conjugacy Theorem

**Theorem — Exact one-step conjugacy.**

For every nonnegative integer r and every positive odd integer y,

$$
\boxed{T_r(5^r y)=5^r T_0(y)}
$$

Equivalently,

$$
T_r\circ\Phi_r=\Phi_r\circ T_0.
$$

The scaled map can also be expressed as

$$
T_r=\Phi_r\circ T_0\circ\Phi_r^{-1}.
$$

**Proof.**

From exact affine scaling,

$$
M_r(5^r y)=5^r M_0(y).
$$

From valuation invariance,

$$
\nu_2(M_r(5^r y))=\nu_2(M_0(y)).
$$

Substitution into the definition of the reduced map gives

$$
T_r(5^r y)=\frac{5^r M_0(y)}{2^{\nu_2(M_0(y))}}.
$$

Hence,

$$
T_r(5^r y)=5^r T_0(y).
$$

This proves the conjugacy for every admissible scaling parameter simultaneously.

The result is exact and independent of computational verification.

## 14. Exact Conjugacy of All Iterates

**Theorem — All-iterates identity.**

For every nonnegative integer j,

$$
\boxed{T_r^j(5^r y)=5^r T_0^j(y)}
$$

**Proof by induction.**

For j = 0, both sides equal the initial scaled state.

Assume that the identity holds for j.

Then

$$
T_r^{j+1}(5^r y)=T_r(5^r T_0^j(y)).
$$

Applying the one-step conjugacy,

$$
T_r^{j+1}(5^r y)=5^r T_0(T_0^j(y)).
$$

Therefore,

$$
T_r^{j+1}(5^r y)=5^r T_0^{j+1}(y).
$$

The result follows by induction.

Every complete scaled trajectory is precisely the 5ʳ-multiple of its corresponding base trajectory.

## 15. Mutual Conjugacy Between Scaled Systems

As a direct consequence of the base conjugacy, any two members of the scaled family are mutually conjugate on their respective domains.

For nonnegative integers r and s, define

$$
\Psi_{r,s}(x)=5^{s-r}x,\qquad x\in S_r.
$$

Even when s is smaller than r, the resulting value is an integer because x belongs to S_r.

The transformation satisfies

$$
\Psi_{r,s}:S_r\to S_s.
$$

Furthermore,

$$
T_s\circ\Psi_{r,s}=\Psi_{r,s}\circ T_r.
$$

Consequently,

$$
T_s^j(\Psi_{r,s}(x))=\Psi_{r,s}(T_r^j(x)).
$$

The parameter r therefore creates no independent dynamical system up to algebraic conjugacy.

## 16. Functional-Graph Isomorphism

Let the base functional graph have vertex set S and directed edges

$$
y\to T_0(y).
$$

The scaled functional graph has vertex set S_r and directed edges

$$
x\to T_r(x).
$$

The scaling bijection maps every base edge to exactly one scaled edge:

$$
y\to T_0(y)
$$

corresponds to

$$
5^r y\to5^r T_0(y).
$$

Thus the two directed functional graphs are isomorphic.

The correspondence preserves:

- Forward paths.
- Predecessor relationships.
- Periodic vertices.
- Minimal cycle lengths.
- Connected-component structure.
- Basin membership.
- Preperiodic depth.
- First-entry times into corresponding cycles.

Only the numerical labels of the vertices are multiplied by the scaling factor.

## 17. Preservation of Branch and Valuation Words

Consider a base trajectory

$$
y_j=T_0^j(y).
$$

Its corresponding scaled trajectory is

$$
x_j=5^r y_j.
$$

Define the base correction and valuation words by

$$
\varepsilon_j=\varepsilon(y_j)
$$

and

$$
a_j=\nu_2(M_0(y_j)).
$$

The scaled trajectory satisfies

$$
\varepsilon(x_j)=\varepsilon_j
$$

and

$$
\nu_2(M_r(x_j))=a_j.
$$

Consequently, the complete correction word is invariant.

The complete valuation word is also invariant.

For every finite segment of length m, the accumulated valuation satisfies

$$
A_m=\sum_{j=0}^{m-1}a_j.
$$

The same accumulated valuation occurs in both systems.

Thus the total number of individual divisions by 2 is preserved over corresponding reduced trajectory segments.

## 18. The Scaled Fixed Point

The base map satisfies

$$
T_0(1)=1.
$$

By exact conjugacy,

$$
T_r(5^r)=5^r T_0(1).
$$

Therefore,

$$
\boxed{T_r(5^r)=5^r}
$$

The fixed point of the scaled system is 5ʳ.

This can also be verified directly.

Since

$$
5^r\equiv1\pmod4,
$$

the negative branch applies:

$$
M_r(5^r)=5^{r+1}-5^r.
$$

Factoring gives

$$
M_r(5^r)=4\cdot5^r.
$$

Because 5ʳ is odd, the complete valuation is exactly two.

Therefore,

$$
T_r(5^r)=\frac{4\cdot5^r}{4}=5^r.
$$

## 19. Uniqueness of the Scaled Fixed Point

The following elementary consequence follows from the map definition and the conjugacy.

Suppose

$$
T_r(x)=x,\qquad x\in S_r.
$$

Write

$$
x=5^r y.
$$

The conjugacy implies

$$
T_0(y)=y.
$$

For some integer a of at least two,

$$
2^a y=5y+\varepsilon(y).
$$

Hence,

$$
(2^a-5)y=\varepsilon(y).
$$

The right-hand side has absolute value one.

Since y is a positive integer, it follows that

$$
y=1.
$$

Consequently,

$$
x=5^r.
$$

Thus 5ʳ is the unique fixed point inside S_r.

This does not exclude additional periodic orbits of greater length.

## 20. The Scaled Three-Cycle

The base map has the exact three-cycle

$$
7\to9\to11\to7.
$$

The scaled cycle is therefore

$$
\boxed{7\cdot5^r\to9\cdot5^r\to11\cdot5^r\to7\cdot5^r}
$$

The transitions can also be verified directly.

For the first state,

$$
M_r(7\cdot5^r)=36\cdot5^r.
$$

Since

$$
36=2^2\cdot9,
$$

we obtain

$$
T_r(7\cdot5^r)=9\cdot5^r.
$$

For the second state,

$$
M_r(9\cdot5^r)=44\cdot5^r.
$$

Since

$$
44=2^2\cdot11,
$$

we obtain

$$
T_r(9\cdot5^r)=11\cdot5^r.
$$

For the third state,

$$
M_r(11\cdot5^r)=56\cdot5^r.
$$

Since

$$
56=2^3\cdot7,
$$

we obtain

$$
T_r(11\cdot5^r)=7\cdot5^r.
$$

The three states remain distinct for every admissible r.

The minimal period is exactly three.

## 21. Explicit Scaled Attractors

| r | Scaling factor | Fixed point | Three-cycle |
|---:|---:|---:|---|
| 0 | 1 | 1 | 7 → 9 → 11 → 7 |
| 1 | 5 | 5 | 35 → 45 → 55 → 35 |
| 2 | 25 | 25 | 175 → 225 → 275 → 175 |
| 3 | 125 | 125 | 875 → 1125 → 1375 → 875 |
| 4 | 625 | 625 | 4375 → 5625 → 6875 → 4375 |
| 5 | 3125 | 3125 | 21875 → 28125 → 34375 → 21875 |
| 6 | 15625 | 15625 | 109375 → 140625 → 171875 → 109375 |

These cycles are exact algebraic consequences of the base cycle.

They are not independent numerical discoveries.

The combined displayed attractor set is

$$
\mathcal{A}_r=\{5^r,7\cdot5^r,9\cdot5^r,11\cdot5^r\}.
$$

It contains four distinct periodic states.

## 22. General Periodic-Orbit Bijection

**Theorem — Exact cycle preservation.**

Let

$$
C=(c_0,c_1,\ldots,c_{L-1})
$$

be a periodic orbit of the base map.

Then

$$
5^r C=(5^r c_0,5^r c_1,\ldots,5^r c_{L-1})
$$

is a periodic orbit of the scaled map.

Conversely, every periodic orbit inside S_r corresponds to a base periodic orbit.

**Proof.**

If

$$
T_0^L(c_0)=c_0,
$$

then

$$
T_r^L(5^r c_0)=5^r T_0^L(c_0)=5^r c_0.
$$

Conversely, suppose

$$
T_r^L(x)=x.
$$

Writing x as 5ʳ times its unique base representative and dividing by 5ʳ gives the corresponding base periodicity relation.

Because the scaling transformation is bijective, the minimal period is preserved.

No additional periodic orbit can occur inside S_r unless a corresponding base periodic orbit exists.

This statement does not assert that the two displayed base attractors are the only periodic orbits globally.

## 23. Valuation and Correction Words of the Three-Cycle

The base three-cycle has the valuation word

$$
(2,2,3).
$$

Its correction word is

$$
(+1,-1,+1).
$$

Both words are invariant under scaling.

| Cycle state | Correction | Complete valuation | Next state |
|---|---:|---:|---|
| 7·5ʳ | +1 | 2 | 9·5ʳ |
| 9·5ʳ | −1 | 2 | 11·5ʳ |
| 11·5ʳ | +1 | 3 | 7·5ʳ |

The accumulated valuation over one complete period is

$$
A=2+2+3=7.
$$

The mean valuation is

$$
\frac{A}{L}=\frac73.
$$

Both quantities are independent of r.

## 24. General Finite-Orbit Identity

For a base trajectory, the exact recurrence is

$$
2^{a_i}y_{i+1}=5y_i+\varepsilon_i.
$$

For the corresponding scaled trajectory,

$$
2^{a_i}x_{i+1}=5x_i+5^r\varepsilon_i.
$$

Define the accumulated valuation by

$$
A_m=\sum_{i=0}^{m-1}a_i.
$$

Define the partial valuation sums by

$$
S_j=\sum_{i=0}^{j-1}a_i,\qquad S_0=0.
$$

Successive substitution gives

$$
2^{A_m}x_m=5^m x_0+5^r\sum_{j=0}^{m-1}5^{m-1-j}\varepsilon_j2^{S_j}.
$$

Dividing the entire identity by 5ʳ recovers the corresponding base identity.

Thus every finite affine orbit relation is transported exactly.

## 25. Exact Scaled Diophantine Cycle Equation

Suppose a scaled periodic orbit has length L.

Define

$$
A=\sum_{i=0}^{L-1}a_i.
$$

Since the trajectory is periodic,

$$
x_L=x_0.
$$

The finite-orbit identity becomes

$$
\boxed{(2^A-5^L)x_0=5^r\sum_{j=0}^{L-1}5^{L-1-j}\varepsilon_j2^{S_j}}
$$

Equivalently,

$$
x_0=5^r\frac{\sum_{j=0}^{L-1}5^{L-1-j}\varepsilon_j2^{S_j}}{2^A-5^L}.
$$

The denominator is nonzero because positive powers of 2 and 5 cannot be equal.

Dividing by the scaling factor gives

$$
y_0=\frac{\sum_{j=0}^{L-1}5^{L-1-j}\varepsilon_j2^{S_j}}{2^A-5^L}.
$$

This is exactly the base periodic-orbit equation.

Inside the prescribed scaled domain, the scaling introduces no independent integrality condition.

A candidate periodic orbit must still satisfy positivity, admissibility, correct signs, exact valuations, and periodic closure.

## 26. Verification of the Scaled Cycle Equations

### Fixed point

For the scaled fixed point,

$$
L=1,\qquad A=2,\qquad\varepsilon_0=-1.
$$

The cycle equation becomes

$$
(2^2-5)x_0=-5^r.
$$

Therefore,

$$
x_0=5^r.
$$

### Three-cycle

For the scaled three-cycle,

$$
L=3,\qquad A=7.
$$

The partial valuation sums are

$$
S_0=0,\qquad S_1=2,\qquad S_2=4.
$$

The signed correction sum is

$$
25-20+16=21.
$$

The scaled cycle equation becomes

$$
(128-125)x_0=21\cdot5^r.
$$

Hence,

$$
3x_0=21\cdot5^r.
$$

Therefore,

$$
x_0=7\cdot5^r.
$$

Both displayed attractors satisfy the general scaled cycle identity exactly.

## 27. Capture-Time Invariance

Define the base capture time as the first entry into the displayed base attractor set.

$$
\tau_0(y)=\min\{j\geq0:T_0^j(y)\in\mathcal{A}_0\}.
$$

Similarly, define the scaled capture time by

$$
\tau_r(x)=\min\{j\geq0:T_r^j(x)\in\mathcal{A}_r\}.
$$

The all-iterates identity implies

$$
\boxed{\tau_r(5^r y)=\tau_0(y)}
$$

whenever capture occurs.

If the base trajectory never enters the displayed attractor set, neither does its scaled counterpart.

Consequently, the following quantities are preserved on corresponding finite captured sets:

- Individual capture times.
- Complete capture-time histograms.
- Mean capture times.
- Maximum capture times.
- Relative frequencies of capture times.
- Record-holder ordering.

Starting states already belonging to a displayed attractor have capture time zero.

## 28. First-Descent Stopping-Time Invariance

The first-descent stopping time is distinct from the capture time.

Define

$$
\sigma_0(y)=\min\{j\geq1:T_0^j(y)\lt y\}
$$

whenever such an iteration exists.

For the scaled system,

$$
\sigma_r(x)=\min\{j\geq1:T_r^j(x)\lt x\}.
$$

Multiplication by a positive scaling coefficient preserves strict inequalities.

Therefore,

$$
T_r^j(5^r y)\lt5^r y
$$

if and only if

$$
T_0^j(y)\lt y.
$$

Consequently,

$$
\boxed{\sigma_r(5^r y)=\sigma_0(y)}
$$

whenever the first-descent time exists.

The existence or nonexistence of a first descent is also preserved.

## 29. Scaling of First-Lower Values

For a base state possessing a finite first-descent time, define

$$
L_0(y)=T_0^{\sigma_0(y)}(y).
$$

The corresponding scaled first-lower value is

$$
L_r(5^r y)=T_r^{\sigma_r(5^r y)}(5^r y).
$$

Using stopping-time invariance and exact conjugacy,

$$
\boxed{L_r(5^r y)=5^r L_0(y)}
$$

Thus the first-descent iteration index is unchanged, while the first-lower state is multiplied by 5ʳ.

The normalized first-lower ratio is invariant:

$$
\frac{L_r(5^r y)}{5^r y}=\frac{L_0(y)}{y}.
$$

## 30. Reduced Odd Peak Scaling

For a matched finite trajectory segment of length m, define

$$
P_0(y;m)=\max_{0\leq j\leq m}T_0^j(y).
$$

The corresponding scaled peak is

$$
P_r(5^r y;m)=\max_{0\leq j\leq m}T_r^j(5^r y).
$$

By the all-iterates identity,

$$
\boxed{P_r(5^r y;m)=5^r P_0(y;m)}
$$

The same relation applies to peaks measured through first attractor entry.

All absolute reduced peak values are multiplied by the scaling coefficient.

The ordering of corresponding peak records is unchanged.

## 31. Raw Affine Peak Scaling

For a nonempty finite trajectory segment, define the raw affine peak by

$$
Q_0(y;m)=\max_{0\leq j\lt m}M_0(T_0^j(y)).
$$

The scaled raw affine peak satisfies

$$
Q_r(5^r y;m)=\max_{0\leq j\lt m}M_r(T_r^j(5^r y)).
$$

Exact affine scaling gives

$$
\boxed{Q_r(5^r y;m)=5^r Q_0(y;m)}
$$

Therefore, both reduced and raw affine peak statistics are homogeneous of degree one under the scaling transformation.

They must nevertheless be distinguished because raw affine peaks are measured before complete two-adic reduction.

## 32. Normalized Orbit Geometry

For corresponding trajectories,

$$
x_j=5^r y_j.
$$

Dividing by the respective initial states gives

$$
\boxed{\frac{x_j}{x_0}=\frac{y_j}{y_0}}
$$

This equality holds at every iteration.

Consequently, the normalized reduced-peak/start ratio is invariant:

$$
\frac{P_r(5^r y)}{5^r y}=\frac{P_0(y)}{y}.
$$

The normalized raw affine peak ratio is also invariant.

The scaling transformation preserves:

- Relative growth.
- Relative contraction.
- Normalized trajectory profiles.
- Normalized peak amplification.
- Relative first-lower values.
- All matched state ratios.

The normalized orbit geometry is identical throughout the scaled family.

## 33. Peak Iteration-Index Invariance

Multiplication by 5ʳ preserves the ordering of all states in a matched trajectory.

Consequently, a base peak occurring at iteration j occurs at the same iteration in the scaled trajectory.

If the maximum is attained at several indices, the entire set of maximizing indices is preserved.

In particular, the first peak-attainment index is invariant.

The same statement holds for raw affine peak indices.

Scaling changes peak magnitudes but not their positions in iteration time.

## 34. Basin Membership and Basin Transport

Let the basin of a base cycle C be

$$
B_0(C)=\{y\in S:\exists j\geq0,\ T_0^j(y)\in C\}.
$$

The corresponding scaled basin is

$$
B_r(5^r C)=\{x\in S_r:\exists j\geq0,\ T_r^j(x)\in5^r C\}.
$$

Exact conjugacy implies

$$
\boxed{B_r(5^r C)=5^r B_0(C)}
$$

Therefore,

$$
5^r y\in B_r(5^r C)
$$

if and only if

$$
y\in B_0(C).
$$

The scaling transformation preserves basin membership exactly.

In particular, the basin of the base fixed point corresponds to the basin of 5ʳ.

The basin of the base three-cycle corresponds to the basin of the scaled three-cycle.

Basin counts and basin proportions are identical on corresponding finite sets.

## 35. Exact Two-Adic Valuation Distribution

The base map forces

$$
a=\nu_2(M_0(y))\geq2.
$$

Under the natural distribution of odd residue classes,

$$
\Pr(a=k)=2^{-(k-1)},\qquad k\geq2.
$$

The tail distribution is

$$
\Pr(a\geq k)=2^{-(k-2)}.
$$

The first valuation probabilities are:

| Complete valuation | Probability | Percentage |
|---:|---:|---:|
| 2 | 1/2 | 50% |
| 3 | 1/4 | 25% |
| 4 | 1/8 | 12.5% |
| 5 | 1/16 | 6.25% |
| 6 | 1/32 | 3.125% |
| 7 | 1/64 | 1.5625% |
| 8 | 1/128 | 0.78125% |

The valuation distribution is inherited exactly by the scaled domain when frequencies are measured on corresponding sets.

This is a residue-class statement.

It does not establish statistical independence of consecutive valuations along deterministic trajectories.

## 36. Expected Valuation and Mean Multipliers

The expected complete valuation under the natural residue model is

$$
\mathbb{E}[a]=\sum_{k=2}^{\infty}k2^{-(k-1)}=3.
$$

The expected additional valuation after the mandatory division by 4 is

$$
\mathbb{E}[a-2]=1.
$$

Define the idealized multiplicative factor by

$$
M=\frac5{2^a}.
$$

The arithmetic expectation is

$$
\mathbb{E}[M]=\frac56.
$$

The geometric mean multiplier is

$$
\exp(\mathbb{E}[\log M])=\frac58.
$$

| Quantity | Exact model value | Approximate value |
|---|---:|---:|
| Mean complete valuation | 3 | 3.0000000000 |
| Mean additional valuation | 1 | 1.0000000000 |
| Arithmetic mean multiplier | 5/6 | 0.8333333333 |
| Geometric mean multiplier | 5/8 | 0.6250000000 |

Every member of the scaled family inherits these same residue-model quantities.

## 37. Preservation of Negative Logarithmic Drift

The exact normalized one-step ratio is

$$
\frac{T_r(5^r y)}{5^r y}=\frac{T_0(y)}{y}.
$$

For the base map,

$$
\frac{T_0(y)}{y}=\frac{5+\varepsilon(y)/y}{2^a}.
$$

For the scaled map,

$$
\frac{T_r(x)}{x}=\frac{5+5^r\varepsilon(x)/x}{2^a}.
$$

Since x equals 5ʳ times y, these expressions agree exactly.

For large normalized states, the logarithmic increment is approximated by

$$
\Delta\log\approx\log5-a\log2.
$$

Using the residue-model expectation,

$$
\mathbb{E}[\Delta\log]\approx\log5-3\log2.
$$

Hence,

$$
\boxed{\mathbb{E}[\Delta\log]\approx\log(5/8)}
$$

Numerically,

$$
\log(5/8)\approx-0.4700036292.
$$

The drift heuristic is identical for every scaling parameter.

The relevant large-state approximation concerns the normalized state y, not merely the absolute magnitude of x when r is large.

Negative expected logarithmic drift does not constitute a deterministic global convergence proof.

## 38. Critical Average Valuation

For a trajectory segment of length m, the principal multiplicative factor is

$$
\frac{5^m}{2^{A_m}}.
$$

The critical average valuation is

$$
a_{\mathrm{crit}}=\log_2 5.
$$

Numerically,

$$
a_{\mathrm{crit}}\approx2.3219280949.
$$

The residue-model expectation exceeds this critical value:

$$
3-\log_2 5\approx0.6780719051.
$$

Because the complete valuation word is invariant, the principal multiplicative factor and its critical threshold are also invariant under scaling.

The threshold describes the principal multiplicative contribution.

Exact finite-state contraction additionally depends on the signed affine corrections.

## 39. Exact Logarithmic Orbit Identity

For corresponding scaled states,

$$
\frac{x_{i+1}}{x_i}=\frac5{2^{a_i}}\left(1+\frac{5^r\varepsilon_i}{5x_i}\right).
$$

Multiplying over a finite segment gives

$$
\frac{x_m}{x_0}=\frac{5^m}{2^{A_m}}\prod_{i=0}^{m-1}\left(1+\frac{5^r\varepsilon_i}{5x_i}\right).
$$

Taking logarithms yields

$$
\log\frac{x_m}{x_0}=m\log5-A_m\log2+\sum_{i=0}^{m-1}\log\left(1+\frac{5^r\varepsilon_i}{5x_i}\right).
$$

Since

$$
\frac{5^r\varepsilon_i}{5x_i}=\frac{\varepsilon_i}{5y_i},
$$

the complete logarithmic identity agrees exactly with its base counterpart.

Both the principal multiplicative contribution and the finite-state correction are preserved.

## 40. Exact Periodic-Orbit Logarithmic Balance

For a periodic orbit of length L, the total logarithmic change is zero.

Therefore,

$$
0=L\log5-A\log2+\sum_{i=0}^{L-1}\log\left(1+\frac{5^r\varepsilon_i}{5x_i}\right).
$$

Rearranging gives

$$
\frac AL=\log_2 5+\frac1{L\log2}\sum_{i=0}^{L-1}\log\left(1+\frac{5^r\varepsilon_i}{5x_i}\right).
$$

This identity is invariant under scaling.

A hypothetical additional scaled cycle must satisfy exactly the same normalized arithmetic balance as its corresponding base cycle.

Increasing r alone does not make the finite-state correction smaller, because both the state and the affine correction scale together.

## 41. Exact Scaled Inverse Branches

Suppose

$$
T_0(y)=z.
$$

For some complete valuation a of at least two,

$$
2^a z=5y+\varepsilon.
$$

The base inverse candidates are

$$
y=\frac{2^a z-\varepsilon}{5}.
$$

For the scaled system, let

$$
w=5^r z.
$$

Then the corresponding predecessor satisfies

$$
2^a w=5x+5^r\varepsilon.
$$

Solving for x gives

$$
\boxed{x=\frac{2^a w-5^r\varepsilon}{5}}
$$

The two inverse branches are:

| Forward correction | Scaled predecessor candidate |
|---:|---|
| −1 | (2ᵃw + 5ʳ)/5 |
| +1 | (2ᵃw − 5ʳ)/5 |

The candidate must belong to S_r and satisfy the corresponding branch condition.

Dividing by 5ʳ recovers the base predecessor formula.

## 42. Modular Arithmetic of Inverse Branches

For a normalized target z, integrality of a base predecessor requires

$$
2^a z\equiv\varepsilon\pmod5.
$$

The multiplicative order of 2 modulo 5 is four:

$$
\mathrm{ord}_5(2)=4.
$$

The powers of 2 modulo 5 are:

| a mod 4 | 2ᵃ mod 5 |
|---:|---:|
| 0 | 1 |
| 1 | 2 |
| 2 | 4 |
| 3 | 3 |

The corresponding inverse exponent classes are:

| Normalized target z mod 5 | Correction −1: a mod 4 | Correction +1: a mod 4 |
|---:|---:|---:|
| 0 | None | None |
| 1 | 2 | 0 |
| 2 | 1 | 3 |
| 3 | 3 | 1 |
| 4 | 0 | 2 |

Only exponents of at least two are permitted.

The modular restrictions apply to the normalized target, not directly to the absolute scaled target.

For r of at least one, every scaled target is divisible by 5. This does not imply that it has no predecessors.

The correct condition is determined by the residue of the normalized target modulo 5.

Thus the admissible inverse exponent structure is independent of the scaling parameter.

## 43. Exact Predecessor-Forest Isomorphism

Define the predecessor set of a base target z by

$$
P_0(z)=\{y\in S:T_0(y)=z\}.
$$

For a scaled target w, define

$$
P_r(w)=\{x\in S_r:T_r(x)=w\}.
$$

Exact conjugacy gives

$$
\boxed{P_r(5^r z)=5^r P_0(z)}
$$

Repeated application of this identity establishes isomorphism of the complete inverse structures at every depth.

For the base fixed point, one predecessor chain is

$$
1\leftarrow3\leftarrow5.
$$

For r = 1, the corresponding chain is

$$
5\leftarrow15\leftarrow25.
$$

For r = 2,

$$
25\leftarrow75\leftarrow125.
$$

For the base three-cycle, one inverse chain is

$$
9\leftarrow29\leftarrow23.
$$

Its r = 1 counterpart is

$$
45\leftarrow145\leftarrow115.
$$

The complete predecessor forests of the displayed attractors are transported bijectively.

The scaled inverse forests contain no independent arithmetic branching structure beyond that of the base system.

## 44. Counting Functions and Domain Density

For a positive integer cutoff X, define the base counting function by

$$
A_0(X)=\left|\{y\in S:y\lt X\}\right|.
$$

Then

$$
A_0(X)=\left\lfloor\frac X2\right\rfloor.
$$

For a positive real cutoff Y, define

$$
A_r(Y)=\left|\{x\in S_r:x\lt Y\}\right|.
$$

The scaling bijection gives

$$
A_r(5^r X)=A_0(X).
$$

More generally, extending the base counting function to real cutoffs,

$$
A_r(Y)=A_0\left(\frac{Y}{5^r}\right).
$$

An exact formula valid for positive real Y is

$$
A_r(Y)=\left\lceil\frac{Y/5^r-1}{2}\right\rceil.
$$

The natural density of the scaled domain among all positive integers is

$$
d(S_r)=\frac1{2\cdot5^r}.
$$

Its relative density among positive odd integers is

$$
d_{\mathrm{odd}}(S_r)=\frac1{5^r}.
$$

| r | Scaling factor | Density among all positive integers |
|---:|---:|---:|
| 0 | 1 | 1/2 |
| 1 | 5 | 1/10 |
| 2 | 25 | 1/50 |
| 3 | 125 | 1/250 |
| 4 | 625 | 1/1250 |
| 5 | 3125 | 1/6250 |

These counting identities are elementary consequences of the scaled-domain definition.

They do not imply any new global basin-density theorem.

## 45. Exhaustive Base Verification

The preceding base publication exhaustively tested every positive odd starting value strictly below 10¹⁰.

The total number of tested starts was

$$
5{,}000{,}000{,}000.
$$

The inherited base summary is:

| Quantity | Reported base result |
|---|---:|
| Exclusive upper bound | 10¹⁰ |
| Positive odd starting values | 5,000,000,000 |
| Basin of fixed point 1 | 3,599,424,753 |
| Basin of three-cycle | 1,400,575,247 |
| Fixed-point basin percentage | 71.988495060% |
| Three-cycle basin percentage | 28.011504940% |
| Unresolved trajectories | 0 |
| Mean capture time | 43.775639881800 |
| Maximum capture time | 174 |
| Maximum capture-time start | 8,793,787,045 |
| Maximum reduced odd peak | 11,134,926,214,451 |
| Reduced peak-holder start | 9,250,534,785 |
| Maximum raw affine peak | 55,674,631,072,256 |
| Maximum observed complete valuation | 34 |
| Maximum normalized peak ratio | 3673.419845666274 |

These are inherited numerical results from the original base publication.

They are not newly measured statistics of each scaled system.

## 46. Definition of the Verified Scaled Sets

For each nonnegative integer r, define the corresponding finite verified set by

$$
F_r=\{5^r y:y\in S,\ 1\leq y\lt10^{10}\}.
$$

Equivalently,

$$
F_r=\{x\in S_r:1\leq x\lt5^r10^{10}\}.
$$

The cardinality is invariant:

$$
|F_r|=5{,}000{,}000{,}000.
$$

Every verified scaled set contains exactly five billion admissible starting values.

The absolute upper bound increases with r, while the number of corresponding tested starts remains unchanged.

| r | Scaling factor | Exclusive absolute upper bound | Inherited starts |
|---:|---:|---:|---:|
| 0 | 1 | 10,000,000,000 | 5,000,000,000 |
| 1 | 5 | 50,000,000,000 | 5,000,000,000 |
| 2 | 25 | 250,000,000,000 | 5,000,000,000 |
| 3 | 125 | 1,250,000,000,000 | 5,000,000,000 |
| 4 | 625 | 6,250,000,000,000 | 5,000,000,000 |
| 5 | 3125 | 31,250,000,000,000 | 5,000,000,000 |
| 6 | 15625 | 156,250,000,000,000 | 5,000,000,000 |

The scaled verification concerns the structured domain S_r.

It does not concern every positive odd integer below the expanded absolute upper bound.

## 47. Finite Transfer Theorem

**Theorem — Exact transfer of the base finite verification.**

For every nonnegative integer r, every state in F_r enters one of the two displayed scaled attractors:

$$
5^r\to5^r
$$

or

$$
7\cdot5^r\to9\cdot5^r\to11\cdot5^r\to7\cdot5^r.
$$

**Proof.**

The base computation reports capture for every admissible base state below 10¹⁰.

For each corresponding scaled state,

$$
x=5^r y.
$$

The all-iterates identity gives

$$
T_r^j(x)=5^r T_0^j(y).
$$

Thus the verified base capture event is transported to the corresponding scaled attractor at exactly the same iteration.

The transfer follows from the algebraic theorem and the reported base computation.

No new exhaustive scan is required for each r.

The finite transfer remains conditional on the correctness and computational conditions of the original base verification.

## 48. Inherited Basin Counts and Proportions

The exact finite basin counts are preserved for every r.

| Scaled attractor | Inherited number of starts | Percentage |
|---|---:|---:|
| Fixed point 5ʳ | 3,599,424,753 | 71.988495060% |
| Scaled three-cycle | 1,400,575,247 | 28.011504940% |
| Total | 5,000,000,000 | 100% |

The exact count identity is

$$
3{,}599{,}424{,}753+1{,}400{,}575{,}247=5{,}000{,}000{,}000.
$$

The inherited finite basin-frequency vector is

$$
(0.71988495060,\ 0.28011504940).
$$

The approximately 72/28 split is identical on every corresponding finite scaled set.

These are finite exhaustive frequencies.

They do not establish the existence or exact values of limiting natural basin densities.

## 49. Inherited Capture-Time Records

The maximum capture time is invariant:

$$
\tau_{\max,r}=174.
$$

A corresponding record-holder start is

$$
x_{\mathrm{record},r}=5^r\cdot8{,}793{,}787{,}045.
$$

The mean capture time remains

$$
\overline{\tau}_r=43.775639881800.
$$

| r | Record-holder start | Maximum capture time |
|---:|---:|---:|
| 0 | 8,793,787,045 | 174 |
| 1 | 43,968,935,225 | 174 |
| 2 | 219,844,676,125 | 174 |
| 3 | 1,099,223,380,625 | 174 |
| 4 | 5,496,116,903,125 | 174 |

The entire capture-time distribution is inherited unchanged.

These values are theorem-level transfers of the reported base records, not independent computational measurements.

## 50. Inherited Reduced and Raw Peak Records

The maximum reduced odd peak on F_r is

$$
P_{\max,r}=5^r\cdot11{,}134{,}926{,}214{,}451.
$$

A corresponding starting value is

$$
x_{\mathrm{peak},r}=5^r\cdot9{,}250{,}534{,}785.
$$

The maximum raw affine peak is

$$
Q_{\max,r}=5^r\cdot55{,}674{,}631{,}072{,}256.
$$

Selected exact scaled records are:

| r | Maximum reduced odd peak | Maximum raw affine peak |
|---:|---:|---:|
| 0 | 11,134,926,214,451 | 55,674,631,072,256 |
| 1 | 55,674,631,072,255 | 278,373,155,361,280 |
| 2 | 278,373,155,361,275 | 1,391,865,776,806,400 |
| 3 | 1,391,865,776,806,375 | 6,959,328,884,032,000 |
| 4 | 6,959,328,884,031,875 | 34,796,644,420,160,000 |

The corresponding reduced peak-holder starts are:

| r | Peak-holder start |
|---:|---:|
| 0 | 9,250,534,785 |
| 1 | 46,252,673,925 |
| 2 | 231,263,369,625 |
| 3 | 1,156,316,848,125 |
| 4 | 5,781,584,240,625 |

The absolute records grow geometrically with the scaling parameter.

Their normalized orbit geometry remains unchanged.

## 51. Inherited Extreme Valuation and Peak Ratio

The maximum observed complete two-adic valuation remains

$$
a_{\max,r}=34.
$$

This follows from exact stepwise valuation invariance.

The maximum normalized reduced-peak/start ratio remains

$$
R_{\max,r}=R_{\max,0}.
$$

Its reported decimal value is

$$
R_{\max,r}\approx3673.419845666274.
$$

The corresponding normalized amplification is independent of the scaling parameter.

A large absolute scaled peak does not imply a larger normalized excursion.

The complete valuation distribution and all valuation-word records are inherited without modification.

## 52. Consolidated Scaling Rules

| Quantity | Transformation under 5ʳ scaling |
|---|---|
| Starting state | Multiplied by 5ʳ |
| Every forward iterate | Multiplied by 5ʳ |
| Affine numerator | Multiplied by 5ʳ |
| First-compression value | Multiplied by 5ʳ |
| Branch selector | Unchanged |
| Complete valuation | Unchanged |
| Valuation word | Unchanged |
| Correction word | Unchanged |
| Accumulated valuation | Unchanged |
| Fixed point | Multiplied by 5ʳ |
| Periodic orbit states | Multiplied by 5ʳ |
| Minimal cycle length | Unchanged |
| Capture time | Unchanged |
| First-descent stopping time | Unchanged |
| First-lower state | Multiplied by 5ʳ |
| Reduced odd peak | Multiplied by 5ʳ |
| Raw affine peak | Multiplied by 5ʳ |
| Peak iteration index | Unchanged |
| Normalized peak ratio | Unchanged |
| Normalized trajectory profile | Unchanged |
| Basin membership | Transported bijectively |
| Basin counts on corresponding sets | Unchanged |
| Basin proportions on corresponding sets | Unchanged |
| Capture-time histogram | Unchanged |
| Mean capture time | Unchanged |
| Maximum capture time | Unchanged |
| Number of inherited verified starts | Unchanged |
| Exclusive absolute verification bound | Multiplied by 5ʳ |
| Logarithmic drift model | Unchanged |
| Critical average valuation | Unchanged |
| Global convergence status | Equivalent |

The scaled family preserves the complete normalized dynamics.

## 53. Explicit Numerical Trajectories

The following examples are derived directly from the map definition and the scaling theorem.

### Example A — Capture by the fixed point

Base trajectory:

$$
17\to21\to13\to1.
$$

For r = 1:

$$
85\to105\to65\to5.
$$

For r = 2:

$$
425\to525\to325\to25.
$$

For r = 3:

$$
2125\to2625\to1625\to125.
$$

The capture time is three in every case.

The complete valuation word is

$$
(2,3,6).
$$

### Example B — Capture by the three-cycle

Base trajectory:

$$
23\to29\to9.
$$

For r = 1:

$$
115\to145\to45.
$$

For r = 2:

$$
575\to725\to225.
$$

For r = 3:

$$
2875\to3625\to1125.
$$

The capture time is two in every case.

The complete valuation word is

$$
(2,4).
$$

### Example C — Direct capture

The base transition is

$$
3\to1.
$$

Its general scaled counterpart is

$$
3\cdot5^r\to5^r.
$$

Indeed,

$$
M_r(3\cdot5^r)=16\cdot5^r.
$$

The complete valuation is four for every r.

These examples illustrate exact state scaling and invariant iteration counts.

## 54. Importance of the Scaled Domain Restriction

The conjugacy theorem applies to

$$
S_r=5^r S.
$$

It does not assert that the generalized affine formula has identical dynamics on all positive odd integers.

For example, consider r = 1 and the odd state x = 1.

This state does not belong to S_1.

The generalized negative affine branch gives

$$
5\cdot1-5=0.
$$

The complete positive-integer odd-part reduction is undefined at zero.

Therefore, the generalized expression does not automatically define a positive odd-to-odd map on the entire odd domain.

The restriction to S_r guarantees:

- Positivity of the affine numerator.
- Existence of the normalized base representative.
- Exact affine factorization.
- Exact valuation preservation.
- Arithmetic closure.
- Applicability of the conjugacy theorem.

The domain restriction is an essential mathematical hypothesis, not merely a computational convenience.

## 55. Global Two-Attractor Conjecture

The base conjecture asserts that every positive odd starting value eventually enters either the fixed point 1 or the three-cycle

$$
7\to9\to11\to7.
$$

The scaled conjecture asserts that every state in S_r eventually enters either the fixed point 5ʳ or the scaled three-cycle

$$
7\cdot5^r\to9\cdot5^r\to11\cdot5^r\to7\cdot5^r.
$$

Equivalently,

$$
\forall x\in S_r,\ \exists j\geq0:T_r^j(x)\in\mathcal{A}_r.
$$

This remains an open global convergence conjecture.

The finite transfer theorem does not establish this statement over the entire infinite scaled domain.

## 56. Equivalence of the Global Conjectures

**Theorem — Global equivalence.**

For any fixed nonnegative integer r, the scaled two-attractor conjecture holds if and only if the base two-attractor conjecture holds.

**Proof.**

The scaling bijection transports every forward trajectory in both directions.

The all-iterates identity preserves entry into the corresponding attractor sets.

Therefore, every base trajectory is captured if and only if every corresponding scaled trajectory is captured.

Consequently, the following statements are equivalent:

- Global two-attractor convergence for the base map.
- Global two-attractor convergence for any fixed scaled map.
- Global two-attractor convergence for every member of the scaled family.

The parameter r does not create an independent global convergence problem.

It also does not resolve the original problem.

## 57. Propagation of Hypothetical Counterexamples

If a base trajectory never enters either displayed attractor, then its scaled counterpart never enters either corresponding scaled attractor.

If an additional base periodic orbit exists, then a corresponding scaled periodic orbit exists for every r.

If a base trajectory tends to infinity, then its scaled trajectory also tends to infinity.

If a base trajectory is unbounded, its scaled trajectory is unbounded.

Conversely, any counterexample inside a scaled domain corresponds to a base counterexample.

Thus the entire family shares exactly the same unresolved global dynamical status.

Scaling cannot remove or create an independent counterexample within the prescribed conjugate domains.

## 58. OEIS Relationship — A400174

The original reduced ternary (5k ± 1)/4 arithmetic system is associated with the OEIS entry supplied for the base research:

[![OEIS](https://img.shields.io/badge/Base%20OEIS-A400174-red)](https://oeis.org/A400174)

**Related base OEIS identifier:** A400174

https://oeis.org/A400174

### OEIS and Publication Resources

| Resource | Link |
|---|---|
| Related base sequence | [OEIS A400174](https://oeis.org/A400174) |
| Internal OEIS format | [A400174/internal](https://oeis.org/A400174/internal) |
| Base mathematical publication | [Zenodo 22709065](https://zenodo.org/records/22709065) |
| Scaled-family publication | [Zenodo 22714150](https://zenodo.org/records/22714150) |

The present paper establishes exact algebraic transport of the base dynamics to the complete 5ʳ-scaled family.

The OEIS identifier is included as a reference to the associated base research.

No independent OEIS registration for every scaled member is asserted.

For the precise published sequence definition, offset, indexing convention, and terms, consult the official OEIS entry.

The OEIS registration does not establish global convergence of the underlying arithmetic dynamical system.

## 59. Python Reference Implementation

The following standalone Python code implements the base and scaled maps using arbitrary-precision integer arithmetic.

It provides:

- Domain membership validation.
- Residue-dependent branch selection.
- Complete two-adic reduction.
- Exact affine scaling checks.
- Exact valuation-invariance checks.
- One-step and all-iterates conjugacy checks.
- Periodic-attractor verification.
- Capture-time comparison.
- First-descent comparison.
- Reduced and raw affine peak comparison.
- Exact normalized peak-ratio comparison.
- Inverse-branch transport checks.
- Selected inherited record checks.

```python
from fractions import Fraction


def admissible(x, r=0):
    if not isinstance(r, int) or r < 0:
        return False

    if not isinstance(x, int) or x < 1:
        return False

    return x % 2 == 1 and x % (5**r) == 0


def epsilon(x):
    if not admissible(x):
        raise ValueError("positive odd integer required")

    return -1 if x % 4 == 1 else 1


def reduce2(n):
    if not isinstance(n, int) or n < 1:
        raise ValueError("positive integer required")

    a = 0

    while n % 2 == 0:
        n //= 2
        a += 1

    return n, a


def valuation2(n):
    return reduce2(n)[1]


def affine(x, r=0):
    if not admissible(x, r):
        raise ValueError("state outside scaled domain")

    return 5 * x + (5**r) * epsilon(x)


def step(x, r=0):
    return reduce2(affine(x, r))


def T(x, r=0):
    return step(x, r)[0]


def scale(y, r):
    if not admissible(y) or r < 0:
        raise ValueError("invalid base state or scale")

    return (5**r) * y


def normalize(x, r):
    if not admissible(x, r):
        raise ValueError("state outside scaled domain")

    return x // (5**r)


def attractor_set(r=0):
    s = 5**r

    return {s, 7*s, 9*s, 11*s}


def classify(x, r=0):
    y = normalize(x, r)

    if y == 1:
        return "fixed_point"

    if y in (7, 9, 11):
        return "three_cycle"

    return None


def verify_one_step(y, r):
    s = 5**r
    x = s * y

    assert admissible(x, r)

    assert x % 4 == y % 4

    assert epsilon(x) == epsilon(y)

    base_raw = affine(y, 0)
    scaled_raw = affine(x, r)

    assert scaled_raw == s * base_raw

    base_next, base_a = step(y, 0)
    scaled_next, scaled_a = step(x, r)

    assert scaled_a == base_a

    assert scaled_next == s * base_next

    assert admissible(scaled_next, r)


def verify_iterates(y, r, iterations=20):
    s = 5**r
    x = s * y

    for _ in range(iterations):
        verify_one_step(y, r)

        y = T(y, 0)
        x = T(x, r)

        assert x == s * y


def verify_attractors(r):
    s = 5**r

    assert T(s, r) == s

    cycle = (7*s, 9*s, 11*s)

    assert len(set(cycle)) == 3

    valuations = []

    for i, x in enumerate(cycle):
        next_x, a = step(x, r)

        expected = cycle[(i + 1) % 3]

        assert next_x == expected

        valuations.append(a)

    assert valuations == [2, 2, 3]


def orbit_statistics(start, r=0, cap=10**6):
    if not admissible(start, r):
        raise ValueError("inadmissible starting state")

    x = start

    orbit = [x]
    seen = {x}

    valuations = []
    corrections = []

    peak = x
    peak_step = 0
    raw_peak = 0

    for j in range(cap + 1):
        basin = classify(x, r)

        if basin is not None:
            return {
                "start": start,
                "scale": r,
                "basin": basin,
                "capture_time": j,
                "entry_state": x,
                "peak": peak,
                "peak_step": peak_step,
                "raw_peak": raw_peak,
                "peak_ratio": Fraction(peak, start),
                "valuation_word": valuations,
                "correction_word": corrections,
                "total_valuation": sum(valuations),
                "max_valuation": max(valuations, default=0),
                "orbit": orbit
            }

        if j == cap:
            break

        corrections.append(epsilon(x))

        raw = affine(x, r)

        raw_peak = max(raw_peak, raw)

        x, a = reduce2(raw)

        assert a >= 2
        assert admissible(x, r)

        valuations.append(a)
        orbit.append(x)

        if x > peak:
            peak = x
            peak_step = j + 1

        if x in seen:
            raise RuntimeError("additional cycle detected")

        seen.add(x)

    raise RuntimeError("capture limit reached")


def first_descent(start, r=0, cap=10**6):
    if not admissible(start, r):
        raise ValueError("inadmissible starting state")

    x = start
    seen = {x}

    for j in range(1, cap + 1):
        x = T(x, r)

        if x < start:
            return j, x

        if x in seen:
            return None

        seen.add(x)

    raise RuntimeError("first-descent limit reached")


def verify_statistics(y, r):
    s = 5**r

    base = orbit_statistics(y, 0)
    scaled = orbit_statistics(s*y, r)

    assert scaled["basin"] == base["basin"]

    assert (
        scaled["capture_time"]
        == base["capture_time"]
    )

    assert (
        scaled["entry_state"]
        == s * base["entry_state"]
    )

    assert scaled["peak"] == s * base["peak"]

    assert (
        scaled["raw_peak"]
        == s * base["raw_peak"]
    )

    assert (
        scaled["peak_step"]
        == base["peak_step"]
    )

    assert (
        scaled["peak_ratio"]
        == base["peak_ratio"]
    )

    assert (
        scaled["valuation_word"]
        == base["valuation_word"]
    )

    assert (
        scaled["correction_word"]
        == base["correction_word"]
    )

    assert (
        scaled["total_valuation"]
        == base["total_valuation"]
    )

    assert (
        scaled["max_valuation"]
        == base["max_valuation"]
    )

    assert scaled["orbit"] == [
        s * n for n in base["orbit"]
    ]

    base_descent = first_descent(y, 0)

    scaled_descent = first_descent(s*y, r)

    if base_descent is None:
        assert scaled_descent is None

    else:
        j, lower = base_descent

        assert scaled_descent == (j, s*lower)


def predecessors(w, r=0, max_a=20):
    if not admissible(w, r):
        raise ValueError("inadmissible target")

    s = 5**r
    result = []

    for a in range(2, max_a + 1):
        for e in (-1, 1):

            numerator = (2**a)*w - s*e

            if numerator <= 0:
                continue

            if numerator % 5 != 0:
                continue

            x = numerator // 5

            if not admissible(x, r):
                continue

            if epsilon(x) != e:
                continue

            next_x, actual_a = step(x, r)

            if next_x == w and actual_a == a:
                result.append((x, a, e))

    return sorted(result)


def verify_predecessors(z, r, max_a=20):
    s = 5**r

    base = predecessors(z, 0, max_a)

    scaled = predecessors(s*z, r, max_a)

    expected = sorted(
        (s*x, a, e)
        for x, a, e in base
    )

    assert scaled == expected


def verify_record_trajectories(r):
    s = 5**r

    capture = orbit_statistics(
        s * 8793787045,
        r
    )

    assert capture["capture_time"] == 174

    peak = orbit_statistics(
        s * 9250534785,
        r
    )

    assert (
        peak["peak"]
        == s * 11134926214451
    )

    assert (
        peak["raw_peak"]
        == s * 55674631072256
    )

    return capture, peak


def run_verification(
    max_r=5,
    base_limit=10000,
    iterations=12
):
    checked_pairs = 0
    checked_steps = 0

    for r in range(max_r + 1):
        verify_attractors(r)

        for y in range(1, base_limit, 2):
            verify_iterates(y, r, iterations)

            checked_pairs += 1
            checked_steps += iterations

        for y in range(1, 100, 2):
            verify_statistics(y, r)

            verify_predecessors(y, r)

        verify_record_trajectories(r)

    print("All conjugacy checks passed")
    print("Checked state-scale pairs:", checked_pairs)
    print("Checked iteration steps:", checked_steps)
    print("Attractor preservation verified")
    print("Orbit-statistic invariance verified")
    print("Inverse-branch transport verified")
    print("Selected inherited records verified")


if __name__ == "__main__":
    run_verification()
```

### Expected Verification Output

With the default parameters, the expected output is:

```text
All conjugacy checks passed
Checked state-scale pairs: 30000
Checked iteration steps: 360000
Attractor preservation verified
Orbit-statistic invariance verified
Inverse-branch transport verified
Selected inherited records verified
```

This reference implementation is intended for transparent mathematical inspection and finite consistency checks.

The expected output is not presented as a newly executed verification log.

The code does not repeat the original five-billion-start exhaustive production computation.

Checking selected record trajectories does not independently establish their extremality over the complete base interval.

The mathematical proof of conjugacy is independent of the verifier.

## 60. Reproducibility Archive

The publication describes an accompanying supplementary archive containing:

| Archive component | Purpose |
|---|---|
| LaTeX source | Complete mathematical manuscript |
| Compiled PDF | Published research paper |
| Python verifier | Finite checks of exact scaling identities |
| Machine-readable JSON | Scaling rules and inherited base statistics |
| Inherited base summary | Original finite computational evidence |
| README | Documentation and reproducibility instructions |
| SHA-256 checksums | Archive integrity verification |

The supplementary verifier checks:

- Exact affine scaling.
- Complete valuation invariance.
- Exact one-step conjugacy.
- Correspondence of multiple forward iterates.

These checks support reproducibility but are not substitutes for the algebraic proof.

The original archive should be obtained from the Zenodo publication record.

Companion files are not assumed to be present in this GitHub directory unless separately uploaded.

## 61. Relationship to Other Scaled-Family Research

The present construction belongs to a broader program investigating exact scaling symmetries of reduced Collatz-type maps.

A related publication is:

**A 4ʳ-Scaled Family of the Ternary (4k − 1(2))/3 Collatz-Type Map: Exact Algebraic Conjugacy, Cycle Preservation, and Transfer of the 10⁹ Finite Verification.**

https://doi.org/10.5281/zenodo.22671949

The common structural principle is that a suitable scaling coefficient must preserve the branch-selection arithmetic and the valuations associated with the reduction primes.

In the present 5ʳ family, the essential identities are

$$
5^r\equiv1\pmod4
$$

and

$$
\gcd(5^r,2)=1.
$$

Together, these identities preserve the complete branch and reduction structure.

Each related family requires its own precise domain definition and algebraic verification.

## 62. Mathematical Status and Logical Classification

| Mathematical statement | Status |
|---|---|
| Definition of the scaled domain | Exact |
| Uniqueness of the normalized representative | Proved |
| Preservation of residues modulo 4 | Proved |
| Preservation of branch selection | Proved |
| Exact affine scaling | Proved |
| Complete two-adic valuation invariance | Proved |
| Arithmetic closure of S_r | Proved |
| One-step algebraic conjugacy | Proved |
| All-iterates conjugacy | Proved |
| Mutual conjugacy of scaled systems | Direct consequence |
| Functional-graph isomorphism | Direct consequence |
| Preservation of valuation words | Proved |
| Preservation of correction words | Proved |
| Scaled fixed point | Proved |
| Uniqueness of the scaled fixed point | Elementary consequence |
| Scaled three-cycle | Proved |
| Preservation of minimal cycle length | Proved |
| General periodic-orbit bijection | Proved |
| Scaled Diophantine cycle equation | Proved |
| Capture-time invariance | Proved |
| First-descent invariance | Proved |
| Scaling of first-lower values | Proved |
| Reduced odd peak scaling | Proved |
| Raw affine peak scaling | Proved |
| Normalized peak-ratio invariance | Proved |
| Peak iteration-index invariance | Proved |
| Basin membership transport | Proved |
| Inverse-branch transport | Proved |
| Complete inverse-forest isomorphism | Proved |
| Counting-function transport | Direct consequence |
| Scaled-domain density | Elementary consequence |
| Residue-model valuation law | Inherited |
| Expected valuation of three | Inherited residue model |
| Arithmetic multiplier 5/6 | Inherited model |
| Geometric multiplier 5/8 | Inherited model |
| Negative logarithmic drift | Inherited heuristic |
| Base exhaustive verification below 10¹⁰ | Reported completed computation |
| Number of inherited starts per scale | 5,000,000,000 |
| Transfer of finite verification | Proved conditional on base computation |
| Maximum inherited capture time | 174 |
| Maximum inherited valuation | 34 |
| Inherited normalized peak ratio | Approximately 3673.419845666274 |
| Equivalence of global convergence conjectures | Proved |
| Global absence of additional cycles | Open |
| Global absence of noncaptured trajectories | Open |
| Exact limiting basin densities | Open |
| Universal two-attractor convergence | Conjectural |

The exact algebraic results, inherited computational evidence, and probabilistic interpretations must remain logically distinct.

## 63. Conclusion

The generalized reduced arithmetic family

$$
T_r(x)=\frac{5x+5^r\varepsilon(x)}{2^{\nu_2(5x+5^r\varepsilon(x))}}
$$

defined on

$$
S_r=5^r S
$$

is exactly conjugate to the original reduced ternary (5k ± 1)/4 map.

The fundamental theorem is

$$
\boxed{T_r(5^r y)=5^r T_0(y)}
$$

and its all-iterates extension is

$$
\boxed{T_r^j(5^r y)=5^r T_0^j(y)}
$$

The algebraic reason is that powers of 5 preserve residues modulo 4 and introduce no additional factors of 2.

Consequently:

- Every scaled trajectory is an exact multiple of a base trajectory.
- Every branch and valuation word is preserved.
- Every periodic orbit corresponds bijectively.
- Minimal cycle lengths remain unchanged.
- The fixed point becomes 5ʳ.
- The three-cycle becomes the 5ʳ-multiple of the base three-cycle.
- Capture and first-descent times remain unchanged.
- Absolute reduced and raw peaks scale by 5ʳ.
- Normalized orbit geometry remains invariant.
- Inverse forests are transported exactly.
- Basin memberships and corresponding finite proportions are preserved.

The exhaustive base verification of five billion positive odd starting values below 10¹⁰ transfers exactly to every corresponding scaled finite set below the absolute bound

$$
5^r10^{10}.
$$

The maximum capture time remains 174.

The maximum complete valuation remains 34.

The maximum normalized reduced-peak/start ratio remains approximately 3673.419845666274.

The global convergence problem remains unresolved.

Proving the base two-attractor conjecture would prove the corresponding conjecture simultaneously for the entire scaled family.

Conversely, any counterexample in one member would correspond to a base counterexample and propagate throughout the family.

The parameter r is therefore an exact algebraic scaling symmetry, not a source of independent normalized dynamics.

## 64. Citation

Banazadeh, Farhad (2026). *A 5ʳ-Scaled Family of the Reduced Ternary (5k ± 1)/4 Collatz-Type Map: Exact Algebraic Conjugacy, Cycle Preservation, Orbit-Statistic Invariance, and Transfer of the 10¹⁰ Finite Verification*. Zenodo.

**DOI:** [10.5281/zenodo.22714150](https://doi.org/10.5281/zenodo.22714150)

**Base DOI:** [10.5281/zenodo.22709065](https://doi.org/10.5281/zenodo.22709065)

**Related base OEIS entry:** [A400174](https://oeis.org/A400174)

### BibTeX

```bibtex
@misc{Banazadeh2026Scaled5r,
  author = {Banazadeh, Farhad},
  title = {A {$5^r$}-Scaled Family of the Reduced
           Ternary {$(5k\pm1)/4$} Collatz-Type Map:
           Exact Algebraic Conjugacy,
           Cycle Preservation,
           Orbit-Statistic Invariance,
           and Transfer of the {$10^{10}$}
           Finite Verification},
  year = {2026},
  month = sep,
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22714150},
  url = {https://zenodo.org/records/22714150}
}
```

### Base Publication BibTeX

```bibtex
@misc{Banazadeh2026Ternary5k,
  author = {Banazadeh, Farhad},
  title = {Ternary {$(5k\pm1)/4$} Collatz-Type Map
           with Two Observed Attractors:
           Exhaustive Computational Verification
           up to {$10^{10}$} and Algebraic Structure},
  year = {2026},
  publisher = {Zenodo},
  doi = {10.5281/zenodo.22709065},
  url = {https://zenodo.org/records/22709065}
}
```

## 65. References

1. Lagarias, J. C. (1985). The 3x + 1 problem and its generalizations. *The American Mathematical Monthly*, 92(1), 3–23. [DOI: 10.1080/00029890.1985.11971528](https://doi.org/10.1080/00029890.1985.11971528).

2. Matthews, K., and Watts, A. (1985). A Markov approach to the generalized Syracuse algorithm. *Acta Arithmetica*, 45(1), 29–42. [DOI: 10.4064/aa-45-1-29-42](https://doi.org/10.4064/aa-45-1-29-42).

3. Carnielli, W. (2015). Some natural generalizations of the Collatz problem. *Applied Mathematics E-Notes*, 15, 207–215.

4. Banazadeh, F. (2026). Ternary (5k ± 1)/4 Collatz-Type Map with Two Observed Attractors: Exhaustive Computational Verification up to 10¹⁰ and Algebraic Structure. Zenodo. [DOI: 10.5281/zenodo.22709065](https://doi.org/10.5281/zenodo.22709065).

5. Banazadeh, F. (2026). A 4ʳ-Scaled Family of the Ternary (4k − 1(2))/3 Collatz-Type Map: Exact Algebraic Conjugacy, Cycle Preservation, and Transfer of the 10⁹ Finite Verification. Zenodo. [DOI: 10.5281/zenodo.22671949](https://doi.org/10.5281/zenodo.22671949).

6. Banazadeh, F. (2026). A 5ʳ-Scaled Family of the Reduced Ternary (5k ± 1)/4 Collatz-Type Map. Zenodo. [DOI: 10.5281/zenodo.22714150](https://doi.org/10.5281/zenodo.22714150).

7. The On-Line Encyclopedia of Integer Sequences. Related base entry [A400174](https://oeis.org/A400174).

## 66. Researcher Profiles and Resources

**Author:** Farhad Banazadeh

- **ORCID:** [0009-0004-7023-0298](https://orcid.org/0009-0004-7023-0298)
- **GitHub:** [FarhadBanazadeh](https://github.com/FarhadBanazadeh)
- **Research repository:** [sequence-computations](https://github.com/FarhadBanazadeh/sequence-computations)
- **DataCite Commons:** [Researcher Profile](https://commons.datacite.org/orcid.org/0009-0004-7023-0298)
- **Scaled-family publication:** [Zenodo 22714150](https://zenodo.org/records/22714150)
- **Base publication:** [Zenodo 22709065](https://zenodo.org/records/22709065)
- **Related base OEIS entry:** [A400174](https://oeis.org/A400174)
- **Email:** [fn.bana@hotmail.com](mailto:fn.bana@hotmail.com)

## 67. Keywords

Collatz-type maps, generalized Collatz problem, Syracuse algorithm, ternary arithmetic maps, (5k ± 1)/4, (5k ± 5ʳ)/4, 5ʳ-scaled family, exact algebraic conjugacy, scaling symmetry, positive odd integers, scaled arithmetic domains, residue-dependent affine maps, modular arithmetic, residue preservation, two-adic valuation, valuation invariance, arithmetic closure, scaling bijection, all-iterates conjugacy, functional-graph isomorphism, fixed points, three-cycles, periodic-orbit preservation, minimal periods, Diophantine cycle equations, signed corrections, valuation words, capture-time invariance, first-descent stopping times, first-lower values, reduced odd peaks, raw affine peaks, normalized orbit geometry, peak-ratio invariance, basin membership, basin proportions, inverse branches, predecessor forests, inverse-tree isomorphism, domain counting functions, natural density, negative logarithmic drift, critical average valuation, arithmetic mean multiplier, geometric mean multiplier, exhaustive finite verification, inherited computational evidence, five billion odd starting states, 10¹⁰ finite verification, finite transfer theorem, global convergence equivalence, computational number theory, arithmetic dynamics, discrete dynamical systems, OEIS A400174, reproducible mathematical research.

---

Original mathematical research and computational methodology by Farhad Banazadeh.

**Exact 5ʳ scaling symmetry • Algebraic conjugacy • Cycle preservation • Two-adic valuation invariance • Orbit-statistic invariance • Inverse-forest transport • Related base OEIS A400174 • Inherited verification of 5,000,000,000 odd starting states • Global convergence equivalence**
