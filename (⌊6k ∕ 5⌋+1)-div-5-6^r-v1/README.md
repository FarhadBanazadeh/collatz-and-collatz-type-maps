A 6ʳ-Scaled Family of the Reduced ⌊6k/5⌋ + 1 Collatz-Type Map — V1
       
Publication
A 6ʳ-Scaled Family of the Reduced ⌊6k/5⌋ + 1 Collatz-Type Map

Exact Algebraic Conjugacy, Floor-Form Representation, 5-Adic Reduction Invariance, Cycle and Inverse-Tree Transport, and Transfer of the 10¹¹ Finite Verification
- Author: Farhad Banazadeh
- Affiliation: Independent Researcher
- Version: V1
- Publication date: October 21, 2026
- Research field: Number Theory and Discrete Dynamical Systems
- Zenodo DOI: 10.5281/zenodo.23533046
- Base publication: 10.5281/zenodo.22856438
- ORCID: 0009-0004-7023-0298
- Manuscript: [PDF](Farhad_Banazadeh_Zenodo23533046_6r_Scaled_Family_Floor_6k_over_5_plus_1_Collatz_Type_Map.pdf)
1. Research Overview
This research develops an infinite family of scaled discrete dynamical systems associated with the fully reduced floor-based Collatz-type map. Its central result is an exact algebraic conjugacy, rather than a heuristic similarity, between the base system and every corresponding scaled system.

The publication establishes residue preservation, exact floor representation, 5-adic valuation invariance, functional-graph isomorphism, cycle and inverse-tree transport, preservation of stopping times and normalized trajectory geometry, and algebraic transfer of the completed base verification through 100 billion starting integers.

The unrestricted global convergence conjecture remains open.
2. Definition of the Base Dynamical Map
For every positive integer $n$, define

\(G_0(n)=\left\lfloor\frac{6n}{5}\right\rfloor+1,\)

\(e_0(n)=\nu_5(G_0(n)),\qquad T_0(n)=\frac{G_0(n)}{5^{e_0(n)}}.\)

Here $\nu_5$ denotes the 5-adic valuation. A macro step applies the growth rule and removes every factor of 5. Its elementary-step count is $1+e_0(n)$.
3. Equivalent Residue-Dependent Form
Write $n=5q+s$, where $0\le s\le4$, and define $c(n)=5-s$.
Residue modulo 5	Correction
0	5
1	4
2	3
3	2
4	1


Then

\(G_0(n)=\frac{6n+c(n)}5.\)
4. Closed Post-Transient Domain
\(D=\{n\in\mathbb Z_{>0}:5\nmid n,\;6\nmid n\}.\)

Every base trajectory enters $D$ after one iteration, and $T_0(D)\subseteq D$.
5. Definition of the Scaled Family
For every integer $r\ge0$, let

\(D_r=6^rD=\{6^rn:n\in D\}.\)

For $x\in D_r$, define

\(H_r(x)=\frac{6x+6^rc(x)}5,\)

\(e_r(x)=\nu_5(H_r(x)),\qquad T_r(x)=\frac{H_r(x)}{5^{e_r(x)}}.\)

The affine correction is selected by the residue of $x$ modulo 5.
Residue	Scaled correction
1	$4\cdot6^r$
2	$3\cdot6^r$
3	$2\cdot6^r$
4	$6^r$


6. Exact Floor-Function Representation
The residue selector satisfies

\(c(x)=5\left(\left\lfloor\frac{6x}{5}\right\rfloor+1\right)-6x.\)

Consequently,

\(H_r(x)=\left\lfloor\frac{6x}{5}\right\rfloor+1+\frac{6^r-1}{5}\left[5\left(\left\lfloor\frac{6x}{5}\right\rfloor+1\right)-6x\right].\)

At $r=0$, the additional correction vanishes and the base floor map is recovered.
7. Exact Residue Preservation
Since $6\equiv1\pmod5$, for every $r\ge0$,

\(6^r\equiv1\pmod5,\qquad c(6^rn)=c(n).\)

Multiplication by the scale factor preserves the residue branch exactly.
8. Exact Affine Factorization
For corresponding states $x=6^rn$,

\(H_r(6^rn)=\frac{6(6^rn)+6^rc(n)}5=6^rG_0(n).\)
9. Complete 5-Adic Reduction Invariance
Because $\gcd(6^r,5)=1$,

\(\nu_5(6^rm)=\nu_5(m),\qquad e_r(6^rn)=e_0(n).\)

Thus scaling introduces no additional factors of 5 and preserves every valuation in the trajectory word.
10. Exact Algebraic Conjugacy
Define the bijection $\Phi_r:D\to D_r$ by $\Phi_r(n)=6^rn$.

The central theorem is

\(\boxed{T_r(6^rn)=6^rT_0(n)}\)

or equivalently

\(T_r\circ\Phi_r=\Phi_r\circ T_0.\)

In particular, $T_r(D_r)\subseteq D_r$.
11. All-Iterate Correspondence and Functional Graphs
By induction, for every integer $j\ge0$,

\(T_r^j(6^rn)=6^rT_0^j(n).\)

For any two scale levels $r,s\ge0$, the bijection $\Psi_{r,s}(6^rn)=6^sn$ intertwines their maps. Their directed functional graphs are therefore isomorphic.
12. Exact Scaled Four-Cycle
The base cycle $1\to2\to3\to4\to1$ becomes

\(6^r\to2\cdot6^r\to3\cdot6^r\to4\cdot6^r\to6^r.\)
Scale	Exact cycle
0	1 → 2 → 3 → 4 → 1
1	6 → 12 → 18 → 24 → 6
2	36 → 72 → 108 → 144 → 36
3	216 → 432 → 648 → 864 → 216


Every periodic orbit corresponds bijectively to a periodic orbit of the same minimal period. This does not establish absolute uniqueness of the four-cycle.
13. Exact Diophantine Cycle Identity
For a period-$L$ orbit, put $a_i=1+e_r(x_i)$, $c_i=c(x_i)$, $A_j=\sum_{i=0}^{j-1}a_i$, $A_0=0$, and $A=A_L$.

\(5^{a_i}x_{i+1}=6x_i+6^rc_i.\)

Successive substitution yields

\((5^A-6^L)x_0=6^r\sum_{j=0}^{L-1}6^{L-1-j}c_j5^{A_j}.\)

Dividing by $6^r$ recovers the base identity. Positivity requires $5^A>6^L$.
14. Exact Inverse Branches and Predecessor Trees
For an admissible output $y\in D_r$ and full denominator exponent $a\ge1$,

\(x=\frac{5^ay-6^rc}{6},\qquad c\in\{1,2,3,4\}.\)

Writing $y=6^rz$ gives the normalized predecessor

\(n=\frac{5^az-c}{6},\qquad x=6^rn.\)

The candidate must be integral, positive, belong to $D$, and satisfy the residue branch and valuation conditions. Multiplication by $6^r$ transports all admissible predecessor trees bijectively.
15. First-Descent and Elementary-Step Invariance
For a base start $n\ge2$, define

\(\tau_0(n)=\min\{j\ge1:T_0^j(n)<n\}.\)

Whenever a first descent exists,

\(\tau_r(6^rn)=\tau_0(n).\)

The first-lower state is multiplied by $6^r$, while the number of macro steps, explicit divisions by 5, and elementary steps remains unchanged. First descent is not the same statistic as time to enter a cycle.
16. Peak Geometry and Homogeneous Statistics
For matched finite orbit segments $x_j=6^rn_j$,

\(\max_j x_j=6^r\max_j n_j,\qquad \frac{x_j}{x_0}=\frac{n_j}{n_0}.\)

Peak positions and normalized peak/start ratios are invariant. If a trajectory statistic $F$ is homogeneous of degree $d$, then

\(F(x_0,\ldots,x_J)=6^{rd}F(n_0,\ldots,n_J).\)
17. Exact Residue Density and Multiplicative Drift
The base natural-residue law is

\(\Pr(e=k)=\frac4{5^{k+1}},\quad k\ge0,\qquad \mathbb E[e]=\frac14.\)

The same relative density holds on corresponding scaled lattices after normalization. The normalized one-step multiplier is identical pointwise:

\(\frac{T_r(6^rn)}{6^rn}=\frac{T_0(n)}n.\)

The approximate large-state multiplier $M=6/5^{e+1}$ has arithmetic mean 1 and negative logarithmic mean

\(\mathbb E[\log M]=\log6-\frac54\log5<0.\)

Independence or sufficient mixing of successive orbit states remains heuristic. Negative drift does not prove global convergence.
18. Transfer of the Exhaustive Verification Through 10¹¹
The base publication reports exhaustive first-descent verification for every positive integer through $10^{11}$. Strong induction establishes entry into the base four-cycle for all those starts.

For fixed $r$, define

\(S_r(10^{11})=\{6^rn:1\le n\le10^{11}\}.\)

The verification transfers to these corresponding scaled starts. For the full set, including transient starts outside $D_r$, use the same affine formula on $6^r\mathbb Z_{>0}$ with $c(x)=5$ when $5\mid x$. The factorization and valuation argument holds on this extended lattice, and one iteration enters $D_r$.

Every corresponding start enters the scaled four-cycle, and every start with $n\ge2$ has first descent within 422 macro steps.

This is an algebraic transfer of a completed base computation, not a new independent 100-billion-start scan at every scale.
19. Principal Inherited Computational Records
Quantity	Base result	Scaled result
Corresponding starts	100,000,000,000	Same count
Maximum first-descent time	422	422
First start attaining maximum	55,335,461,598	Base start × 6ʳ
Maximum elementary count	470	470
Maximum extra valuation	16	16
Mean first-descent time	6.18073627485	Unchanged
Largest pre-descent state	8,669,800,813,122,806,007,604	Base peak × 6ʳ
Peak-producing start	37,266,730,278	Base start × 6ʳ


These records are inherited from the base publication and are not newly computed here.
20. Extremal Trajectory Transport
The longest first-descent trajectory begins at $6^r(55,335,461,598)$ and retains 422 macro steps and 470 elementary steps.

The largest inherited pre-descent peak is

\(6^r\cdot8,669,800,813,122,806,007,604.\)

The deepest observed extra valuation is 16, inherited from the base start $88,717,666,380$, whose corresponding scaled start is $6^r(88,717,666,380)$.
21. Why the Scaled Domain Is Essential
The affine expression can be evaluated outside the scaled lattice, but such states are not necessarily scaled copies of positive-integer base states.

For example, at $r=1$ and $x=1$,

\(H_1(1)=\frac{6+24}{5}=6,\qquad 6T_0(1)=12.\)

The conjugacy requires corresponding states $x=6^rn$. It is not a claim about arbitrary unscaled starting integers.
22. Counting at Corresponding Cutoffs
Let $A_0(X)$ count states of $D$ below $X$ and $A_r(Y)$ count states of $D_r$ below $Y$. Then

\(A_r(6^rX)=A_0(X),\qquad A_r(Y)=A_0(Y/6^r).\)

Exact transfer concerns corresponding normalized cutoffs, not equal absolute cutoffs.
23. Relationship to the Base Publication and OEIS A401144
The underlying base system is documented in Zenodo record 22856438. The related OEIS A401144 counts reduced iterations until the first repeated trajectory value, rather than first strict descent.

By conjugacy, corresponding scaled trajectories have the same first-repeat count whenever a repeat occurs. This is a consequence of the bijection, not a claim that a separate scaled sequence has been registered with OEIS.
24. Python Reference Implementation
The following standalone illustrative implementation uses exact integer arithmetic and supports the extended scaled lattice, including transient starts.
def reduce5(y):
    e = 0
    while y % 5 == 0:
        y //= 5
        e += 1
    return y, e


def T0(n):
    if n < 1:
        raise ValueError('positive start required')
    return reduce5(6 * n // 5 + 1)[0]


def Tr(x, r):
    if r < 0 or x < 1 or x % (6 ** r):
        raise ValueError('positive corresponding scaled state required')
    c = 5 - x % 5
    return reduce5((6 * x + 6 ** r * c) // 5)[0]


for r in range(6):
    for n in range(1, 10001):
        assert Tr(6 ** r * n, r) == 6 ** r * T0(n)
This example checks the one-step identity over a small range; it does not reproduce the exhaustive base scan.
25. Computational Consistency and Reproducibility
The manuscript describes a companion verifier that compares residue branches, affine and floor forms, valuations, and reduced outputs. Its documented command is:
python3 src/verify_scaled_family.py --limit 10000 --max-r 5 \
  --out data/verification_results.json
The manuscript reports a passing run with 300,000 assertions. It also describes machine-readable definitions, base provenance records, and SHA-256 checksums. These companion materials are described in the publication; their presence in this GitHub directory is not assumed. The proof of conjugacy is algebraic and does not depend on the verifier.
26. Research Files and Archival Record
This directory is intended to preserve the published PDF and its research README. The DOI-linked Zenodo record is the scholarly reference for the manuscript and its associated materials.
27. Mathematical Status and Open Conjecture
Result	Status
Generalized floor representation	Proved
Residue and valuation invariance	Proved
Exact conjugacy and functional-graph isomorphism	Proved
Cycle and predecessor-tree transport	Proved
Stopping-time and normalized peak invariance	Proved
Finite verification through corresponding scaled cutoffs	Inherited from base computation
Multiplicative drift interpretation	Model-based
Global convergence equivalence across scales	Proved
Unrestricted global convergence	Open
Absolute uniqueness of the four-cycle	Open


Global convergence on $D$ holds if and only if global convergence holds on $D_r$ for any fixed $r$. Nontrivial cycles and nonconvergent trajectories would likewise transport bijectively. Scaling neither proves nor disproves the base conjecture.
28. Citation
Banazadeh, Farhad (2026). A 6ʳ-Scaled Family of the Reduced ⌊6k/5⌋ + 1 Collatz-Type Map: Exact Algebraic Conjugacy, Floor-Form Representation, 5-Adic Reduction Invariance, Cycle and Inverse-Tree Transport, and Transfer of the 10¹¹ Finite Verification. Version 1. Zenodo. https://doi.org/10.5281/zenodo.23533046
@misc{Banazadeh2026ScaledFamily,
  author = {Banazadeh, Farhad},
  title = {A {$6^r$}-Scaled Family of the Reduced
           {$\lfloor 6k/5\rfloor+1$} Collatz-Type Map},
  year = {2026},
  month = oct,
  publisher = {Zenodo},
  version = {1},
  doi = {10.5281/zenodo.23533046},
  url = {https://doi.org/10.5281/zenodo.23533046}
}
29. Researcher Profiles
- ORCID: https://orcid.org/0009-0004-7023-0298
- GitHub: https://github.com/FarhadBanazadeh
- DataCite Commons: https://commons.datacite.org/orcid.org/0009-0004-7023-0298
- OEIS: https://oeis.org/wiki/User:Farhad_Banazadeh
30. Keywords
Collatz-type maps, scaled dynamical systems, algebraic conjugacy, floor-affine maps, 5-adic valuation, residue preservation, functional graphs, inverse trees, periodic orbits, Diophantine cycle identities, first descent, normalized trajectory geometry, finite verification transfer, computational number theory, OEIS A401144, reproducible research.
Original mathematical research by Farhad Banazadeh.

Exact algebraic conjugacy • 5-adic invariance • Finite verification transfer • Computational reproducibility
