# Extended Computational Verification of the Ternary (4k±1)/3 Collatz-Type Map up to 10¹¹

## A 128-Bit Exhaustive Certification

**Version 2 — V2**

**Farhad Banazadeh — Independent Mathematical Researcher**

---

## 1. Publication Information

| Publication information | Details |
|---|---|
| Author | Farhad Banazadeh |
| Version | V2 |
| Date | September 10, 2026 |
| Publication platform | Zenodo |
| DOI | 10.5281/zenodo.22685074 |
| ORCID | 0009-0004-7023-0298 |
| Mathematical domain | Ternary Collatz-Type Dynamical Systems |
| Research methodology | Exhaustive Computational Certification |
| Previous verification limit | 10⁹ |
| Extended verification limit | 10¹¹ |
| Orbit arithmetic | Unsigned 128-bit |
| Programming language | C11 |
| Computational architecture | Four POSIX worker threads |

**Original archival publication:**

https://doi.org/10.5281/zenodo.22685074

---

## 2. Research Overview

This research extends the exhaustive computational verification of the ternary (4k ± 1)/3 Collatz-type map from one billion to one hundred billion starting values.

The previous investigation established computationally that every positive integer not exceeding 10⁹ eventually reaches the fixed point 1.

The present investigation examines every additional starting value in the interval

$$
10^9\lt n\leq10^{11}.
$$

The extension comprises exactly

$$
10^{11}-10^9=99,000,000,000
$$

additional starting values.

All additional starting values were computationally certified using unsigned 128-bit orbit arithmetic, with zero reported arithmetic overflows.

The combined result establishes exhaustive finite computational verification through 10¹¹.

The unrestricted global convergence conjecture remains open.

---

## 3. Mathematical Definition of the Map

Let

$$
T:\mathbb{Z}_{\gt0}\longrightarrow\mathbb{Z}_{\gt0}
$$

be defined by

$$
T(k)=
\begin{cases}
\dfrac{k}{3}, & k\equiv0\pmod3,\\[6pt]
\dfrac{4k-1}{3}, & k\equiv1\pmod3,\\[6pt]
\dfrac{4k+1}{3}, & k\equiv2\pmod3.
\end{cases}
$$

Every branch maps positive integers to positive integers.

Writing

$$
k=3q+r,
\qquad r\in\{0,1,2\},
$$

the map can equivalently be expressed as

$$
\begin{aligned}
T(3q)&=q,\\
T(3q+1)&=4q+1,\\
T(3q+2)&=4q+3.
\end{aligned}
$$

The first branch applies to positive multiples of 3.

The other two branches describe affine transformations associated with the nonzero residue classes modulo 3.

---

## 4. Fixed Point and Dynamical Behavior

The map possesses the fixed point

$$
T(1)=\frac{4-1}{3}=1.
$$

Consequently,

$$
1\longrightarrow1\longrightarrow1\longrightarrow\cdots.
$$

The branch associated with multiples of 3 produces a strict decrease:

$$
T(k)=\frac{k}{3}\lt k.
$$

For integers congruent to 1 modulo 3,

$$
T(k)-k=\frac{k-1}{3}.
$$

This branch produces a strict increase whenever the starting value is greater than 1.

For integers congruent to 2 modulo 3,

$$
T(k)-k=\frac{k+1}{3}\gt0.
$$

The interaction between contracting and expanding branches generates nontrivial arithmetic trajectories.

The fixed point 1 is the unique positive fixed point, as follows directly by solving the fixed-point equation separately in each residue class.

---

## 5. Iteration and Orbit Notation

For a positive starting integer n, define

$$
x_0=n
$$

and

$$
x_{j+1}=T(x_j).
$$

Equivalently,

$$
x_j=T^j(n).
$$

The forward orbit is

$$
n,\ T(n),\ T^2(n),\ T^3(n),\ldots.
$$

The computational objective is to determine whether the orbit reaches the fixed point 1, either directly or through a previously verified interval.

---

## 6. Illustrative Trajectories

The following elementary examples illustrate the action of the three residue-dependent branches.

### Starting value 2

$$
2\longrightarrow3\longrightarrow1.
$$

### Starting value 4

$$
4\longrightarrow5\longrightarrow7
\longrightarrow9\longrightarrow3
\longrightarrow1.
$$

### Starting value 8

$$
8\longrightarrow11\longrightarrow15
\longrightarrow5\longrightarrow7
\longrightarrow9\longrightarrow3
\longrightarrow1.
$$

### Starting value 10

$$
10\longrightarrow13\longrightarrow17
\longrightarrow23\longrightarrow31
\longrightarrow41\longrightarrow55
\longrightarrow73\longrightarrow97
\longrightarrow129\longrightarrow43
\longrightarrow57\longrightarrow19
\longrightarrow25\longrightarrow33
\longrightarrow11\longrightarrow15
\longrightarrow5\longrightarrow7
\longrightarrow9\longrightarrow3
\longrightarrow1.
$$

These examples illustrate that trajectories may undergo substantial growth before entering a contracting phase.

They are elementary illustrations derived directly from the defining map, rather than additional large-scale computational results.

---

## 7. The Ternary Stop-One Conjecture

The global convergence conjecture asserts that every positive integer eventually reaches the fixed point 1.

Formally,

$$
\boxed{
\forall n\in\mathbb{Z}_{\gt0},
\quad
\exists j\geq0:
\quad T^j(n)=1
}
$$

This conjecture concerns an infinite domain.

The present research provides exhaustive computational evidence over a large but finite interval.

It does not establish the unrestricted conjecture.

---

## 8. Previous Computational Verification — Version 1

The earlier investigation reported exhaustive computational verification over the interval

$$
1\leq n\leq10^9.
$$

Every starting integer in this interval was reported to reach 1.

The principal historical records were:

| Computational quantity | Version 1 result |
|---|---:|
| Verified starting values | 1,000,000,000 |
| Maximum full stopping time | 540 |
| Starting value attaining the maximum stopping time | 972,526,420 |
| Largest observed peak | 193,592,042,138,992,737 |
| Starting value attaining the largest peak | 918,487,522 |

These results provide the verified base interval used in the present extension.

**Earlier publication:**

*A Ternary (4k ± 1)/3 Collatz-Type Map: Computational Verification up to 10⁹*

Associated Zenodo records:

- https://doi.org/10.5281/zenodo.22195651
- https://doi.org/10.5281/zenodo.22195652

---

## 9. Verified Base Interval

Define the base threshold

$$
B=10^9.
$$

The earlier computational result establishes the finite statement

$$
\forall m\in[1,B]\cap\mathbb{Z},
\quad
\exists j\geq0:
\quad T^j(m)=1.
$$

The verified base interval is therefore

$$
\mathcal{B}=\{1,2,\ldots,10^9\}.
$$

Any positive integer whose trajectory enters this interval is certified to reach 1, provided that the earlier base verification is valid.

This observation forms the logical foundation of the computational extension.

---

## 10. Certificate Entry Time

For a starting integer n greater than B, define the certificate entry time

$$
\tau_B(n)=\min\lbrace j\geq 0:T^j(n)\leq B\rbrace
$$

whenever this minimum exists.

This quantity measures the number of iterations required to enter the previously verified base interval.

It is distinct from the full stopping time

$$
\sigma(n)=\min\lbrace j\geq 0:T^j(n)=1\rbrace
$$

For a certified starting value, the two quantities satisfy

$$
\sigma(n)=\tau_B(n)+\sigma(T^{\tau_B(n)}(n))
$$

Consequently,

$$
\tau_B(n)\leq\sigma(n)
$$

The present extension measures certificate entry times rather than complete stopping times to 1.

---

## 11. Certificate Extension Principle

Suppose that every positive integer not exceeding B has already been computationally verified to reach 1.

Suppose further that a new starting value n satisfies

$$
T^j(n)\leq B
$$

for some nonnegative integer j.

Since the map preserves positivity,

$$
1\leq T^j(n)\leq B.
$$

By the verified base result, there exists a nonnegative integer s such that

$$
T^s\left(T^j(n)\right)=1.
$$

Therefore,

$$
T^{j+s}(n)=1.
$$

This establishes the certificate implication

$$
\boxed{
\tau_B(n)\lt\infty
\quad\Longrightarrow\quad
\exists m\geq0:T^m(n)=1
}
$$

under the previously verified base-interval premise.

The method avoids unnecessary recomputation of the already verified terminal portions of trajectories.

---

## 12. Exact Extension Interval

The new computational scan covers the inclusive interval

$$
1,000,000,001
\leq n\leq
100,000,000,000.
$$

Its cardinality is

$$
\begin{aligned}
N
&=100,000,000,000\\
&\quad-1,000,000,001+1\\
&=99,000,000,000.
\end{aligned}
$$

Every integer in this interval is included in the reported exhaustive computation.

The extension increases the upper verification limit by a factor of

$$
\frac{10^{11}}{10^9}=100.
$$

Thus the verified domain is enlarged by two orders of magnitude.

---

## 13. Computational Algorithm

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

## 14. Unsigned 128-Bit Arithmetic

The enlarged verification range produces trajectories whose intermediate values exceed the unsigned 64-bit integer limit.

The maximum unsigned 64-bit integer is

$$
M_{64}=2^{64}-1
$$

or exactly

$$
M_{64}=18,446,744,073,709,551,615.
$$

The unsigned 128-bit integer limit is

$$
M_{128}=2^{128}-1
$$

or exactly

$$
M_{128}=
340282366920938463463374607431768211455.
$$

The computational implementation represents evolving orbit states and trajectory peaks using

```c
unsigned __int128
```

Starting values, interval endpoints, and aggregate counters are represented using 64-bit arithmetic.

The use of 128-bit arithmetic substantially enlarges the representable range of intermediate orbit values.

---

## 15. Arithmetic Overflow Protection

The affine branches require evaluation of

$$
4k-1
$$

or

$$
4k+1.
$$

These intermediate numerators must remain within the representable arithmetic range before division by 3 is performed.

The implementation checks for overflow before evaluating the affine numerator.

If an overflow is detected, the corresponding starting integer is recorded in a dedicated overflow file.

The completed 128-bit computation reported

$$
\boxed{N_{\mathrm{overflow}}=0}.
$$

The associated overflow-start file was reported to be empty.

This ensures that no starting value in the reported extension remained unresolved because of an unsigned 128-bit overflow.

---

## 16. Computational Implementation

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

## 17. Exhaustive Computational Results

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
\frac{99,000,000,000}
{99,000,000,000}=1.
$$

Thus the reported certification rate is exactly 100%.

Every tested starting value entered the previously verified base interval.

---

## 18. Aggregate Branch Statistics

The exhaustive computation recorded the following branch counts before entry into the verified base interval.

| Branch | Residue class | Total count |
|---|---|---:|
| k/3 | 0 modulo 3 | 775,245,501,562 |
| (4k − 1)/3 | 1 modulo 3 | 775,235,824,695 |
| (4k + 1)/3 | 2 modulo 3 | 775,248,301,204 |
| **Total** | | **2,325,729,627,461** |

The branch totals satisfy the exact arithmetic identity

$$
\begin{aligned}
&775245501562\\
&+775235824695\\
&+775248301204\\
&=2325729627461.
\end{aligned}
$$

All three branch counts are extremely close to one third of the total scanned steps.

The observed near-equidistribution is a descriptive computational property of the extension scan.

It is not used as a proof of convergence or as evidence of independence between successive residue classes.

---

## 19. Mean Number of Scanned Steps

The aggregate results imply that the mean number of certificate steps per starting value is

$$
\overline{\tau}_B=
\frac{2325729627461}
{99000000000}.
$$

Numerically,

$$
\boxed{
\overline{\tau}_B\approx23.4922184592
}
$$

This quantity measures the average number of iterations required to enter the verified base interval for the additional 99 billion starting values.

It is derived directly from the aggregate counters reported in the manuscript.

It is not the average full stopping time to 1.

---

## 20. Maximum Certificate Entry-Time Record

The largest observed certificate entry time was

$$
\boxed{
\tau_{10^9}(58528894046)=548
}
$$

The corresponding starting integer was

$$
n=58,528,894,046.
$$

The largest value encountered along this certificate segment was

$$
30,589,364,851,501,665.
$$

| Record property | Value |
|---|---:|
| Starting integer | 58,528,894,046 |
| Certificate entry time | 548 |
| Maximum value before base entry | 30,589,364,851,501,665 |

The value 548 is the maximum steps-to-base record of the extension scan.

It must not be interpreted as the maximum full stopping time to 1.

---

## 21. Largest Observed Trajectory Peak

The largest value observed in the entire extension scan was

$$
\boxed{
P_{\max}=1030251791629144029921
}
$$

In decimal notation,

$$
P_{\max}=
1,030,251,791,629,144,029,921.
$$

This peak was attained by the starting integer

$$
n=72,496,238,260
$$

at iteration

$$
j=168.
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

## 22. Arithmetic Significance of the Peak Record

The largest observed peak exceeds the maximum unsigned 64-bit integer:

$$
P_{\max}\gt2^{64}-1.
$$

More precisely,

$$
2^{69}\lt P_{\max}\lt2^{70}.
$$

Therefore, representing this orbit state requires at least 70 unsigned binary bits.

This provides a concrete mathematical explanation for the failure of unsigned 64-bit arithmetic to represent all trajectories in the enlarged verification interval.

The observed peak is representable in unsigned 128-bit arithmetic.

The required bit length is a direct arithmetic consequence of the reported peak value.

---

## 23. Comparison with the Previous Peak Record

The earlier computation through 10⁹ reported the maximum peak

$$
P_{\mathrm{V1}}=
193592042138992737.
$$

The extension scan reported

$$
P_{\mathrm{V2}}=
1030251791629144029921.
$$

The ratio is approximately

$$
\frac{P_{\mathrm{V2}}}{P_{\mathrm{V1}}}
\approx5.32\times10^3.
$$

Thus the largest peak reported in Version 2 is approximately 5,320 times the earlier peak record.

| Record | V1 | V2 |
|---|---:|---:|
| Upper verification limit | 10⁹ | 10¹¹ |
| Largest observed peak | 193,592,042,138,992,737 | 1,030,251,791,629,144,029,921 |
| Starting value of peak record | 918,487,522 | 72,496,238,260 |

The comparison illustrates the importance of expanding the arithmetic range when extending exhaustive trajectory computations.

---

## 24. Resolution of the Earlier 64-Bit Overflow Cases

An earlier unsigned 64-bit implementation processed the same extension interval.

That computation reported 158 unresolved trajectories because their orbit values exceeded the representable unsigned 64-bit range.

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

## 25. Computational Runtime and Performance

The reported wall-clock runtime was

$$
t=45956.016890
\quad\text{seconds}.
$$

This corresponds approximately to

```text
12 hours, 45 minutes, 56 seconds
```

The reported average processing rate was approximately

$$
2,154,234
$$

starting values per second.

| Performance property | Result |
|---|---:|
| Computational platform | MacBook Pro |
| Worker threads | 4 |
| Wall-clock runtime | 45,956.016890 seconds |
| Approximate runtime | 12 h 45 min 56 s |
| Reported average processing rate | 2,154,234 starts/s |
| Total scanned steps | 2,325,729,627,461 |

The reported computation uses certificate-based termination to avoid recomputing previously verified orbit tails.

---

## 26. Combined Exhaustive Verification Through 10¹¹

The earlier computation establishes convergence to 1 for every positive integer satisfying

```math
1 \leq n \leq 10^9
```

The present computation establishes entry into the verified base interval for every positive integer satisfying

```math
10^9 < n \leq 10^{11}
```

The two intervals are disjoint and their union is

```math
[1,10^9] \cup (10^9,10^{11}] = [1,10^{11}]
```

Combining the two computational results, every positive integer satisfying

```math
1 \leq n \leq 10^{11}
```

eventually reaches the fixed point 1. Equivalently,

```math
\exists j \geq 0 : T^j(n)=1
```

The combined verified domain contains exactly

```math
100,000,000,000
```

positive starting integers.

The final conclusion depends on the validity of both the earlier base computation and the present exhaustive certificate extension.

This is an exhaustive finite computational result, not a proof of unrestricted global convergence.

---

## 27. Implications for Nontrivial Cycles

The combined finite verification excludes any nontrivial positive cycle containing at least one integer in the verified interval.

Indeed, every positive integer not exceeding 10¹¹ is computationally certified to reach the fixed point 1.

A nontrivial cycle cannot contain such an integer.

Consequently, any hypothetical nontrivial positive cycle must satisfy

$$
\boxed{
\min(C)\gt10^{11}
}
$$

where C denotes the set of integers belonging to that cycle.

This is a finite computational exclusion criterion.

It does not exclude hypothetical cycles lying entirely above the verified interval.

---

## 28. Implications for Hypothetical Divergent Orbits

Any hypothetical divergent orbit must begin outside the verified interval.

Furthermore, it cannot subsequently enter that interval.

Otherwise, convergence to 1 would follow from the combined finite verification.

Thus a hypothetical divergent orbit would necessarily satisfy

$$
T^j(n)\gt10^{11}
$$

for every nonnegative integer j.

The finite computation does not establish that such an orbit is impossible.

---

## 29. Distinction Between Certificate Steps and Full Stopping Times

The following quantities must be distinguished:

| Quantity | Definition |
|---|---|
| Certificate entry time | Number of iterations required to reach the verified base interval |
| Full stopping time | Number of iterations required to reach 1 |
| Certificate peak | Largest value encountered during the scanned certificate segment |
| Full trajectory peak | Largest value encountered before reaching 1 |

The Version 1 record of 540 iterations concerns full stopping time.

The Version 2 record of 548 iterations concerns certificate entry time.

These two records therefore measure different dynamical quantities.

The maximum full stopping time over the enlarged interval is not reported by the present certificate scan.

---

## 30. Compilation and Reproducibility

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

The type `unsigned __int128` is a compiler extension rather than a standard ISO C fixed-width integer type.

Compatible Clang and GCC toolchains provide support for this arithmetic type on suitable architectures.

---

## 31. Exact Computational Execution Command

The final exhaustive computation was executed using the following command:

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
B=10^9.
$$

The program stops each successfully certified trajectory upon its first entry into the verified base interval.

Accordingly, the output field

```text
reached_one=0
```

is expected in this certificate-mode extension.

It does not indicate failure of the convergence verification.

---

## 32. Computational Archive Contents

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

---

## 33. Research Contributions

The principal contributions of Version 2 include:

1. Extension of the finite verification limit from 10⁹ to 10¹¹.
2. Exhaustive examination of 99 billion additional starting values.
3. Application of a verified-base certificate strategy.
4. Implementation of unsigned 128-bit orbit arithmetic.
5. Explicit arithmetic overflow protection.
6. Resolution of all 158 previously unresolved 64-bit cases.
7. Certification of every additional starting integer.
8. Recording of more than 2.325 trillion scanned iterations.
9. Determination of the maximum certificate entry-time record.
10. Determination of a substantially larger trajectory-peak record.
11. Documentation of aggregate residue-dependent branch statistics.
12. Provision of computational source code and result summaries.
13. Combined exhaustive finite verification through 10¹¹.

The contribution is primarily computational and does not claim a new unrestricted global convergence theorem.

---

## 34. Historical Development of the Research

| Research stage | Verification range | Principal result |
|---|---|---|
| Version 1 | 1 through 10⁹ | Exhaustive computational convergence verification |
| Earlier 64-bit extension | 10⁹ to 10¹¹ | 158 unresolved arithmetic overflow cases |
| Version 2 — 128-bit extension | 10⁹ to 10¹¹ | All 99 billion additional starts certified |
| Combined V1 and V2 result | 1 through 10¹¹ | Exhaustive finite convergence verification |

Version 2 represents an extension of the earlier computational research rather than a change to the underlying mathematical map.

---

## 35. Relationship to the Classical Collatz Problem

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

## 36. Research Limitations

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

The observed branch statistics and trajectory records are computational results associated with the specified verification range.

They must not be interpreted as unrestricted mathematical conclusions.

---

## 37. Research Materials and Archival Availability

The Version 2 research materials are organized around the following components:

- Original research manuscript in PDF format.
- Original Zenodo computational archive.
- Revised LaTeX source.
- Comprehensive mathematical and computational documentation.

The original archival publication is available through the permanent DOI:

**https://doi.org/10.5281/zenodo.22685074**

The Zenodo publication remains the canonical archival reference for Version 2.

This GitHub directory provides structured research documentation and access to the corresponding research materials as they are incorporated into the repository.

---

## 38. Citation

If this research is used or referenced, please cite the original Version 2 publication.

Banazadeh, F. (2026). *Extended Computational Verification of the Ternary (4k ± 1)/3 Collatz-Type Map up to 10¹¹: A 128-Bit Exhaustive Certification*. Version 2. Zenodo.

https://doi.org/10.5281/zenodo.22685074

### BibTeX

```bibtex
@misc{banazadeh2026ternary128bitv2,
  author       = {Banazadeh, Farhad},
  title        = {Extended Computational Verification
                  of the Ternary (4k +/- 1)/3
                  Collatz-Type Map up to 10^11:
                  A 128-Bit Exhaustive Certification},
  year         = {2026},
  month        = sep,
  publisher    = {Zenodo},
  version      = {2},
  doi          = {10.5281/zenodo.22685074},
  url          = {https://doi.org/10.5281/zenodo.22685074}
}
```

---

## 39. References

### Reference 1

Lagarias, J. C. (1985).

The 3x + 1 Problem and Its Generalizations.

*The American Mathematical Monthly*, 92(1), 3–23.

https://doi.org/10.2307/2322189

### Reference 2

Banazadeh, F. (2026).

*A Ternary (4k ± 1)/3 Collatz-Type Map: Computational Verification up to 10⁹.*

Associated Zenodo records:

- https://doi.org/10.5281/zenodo.22195651
- https://doi.org/10.5281/zenodo.22195652

### Reference 3

Banazadeh, F. (2026).

*Extended Computational Verification of the Ternary (4k ± 1)/3 Collatz-Type Map up to 10¹¹: A 128-Bit Exhaustive Certification.*

Version 2. Zenodo.

https://doi.org/10.5281/zenodo.22685074

---

## 40. Author and Research Profiles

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

## 41. Keywords

Number Theory · Collatz-Type Maps · Ternary Collatz Map · (4k ± 1)/3 Map · Arithmetic Dynamical Systems · Ternary Stop-One Conjecture · Integer Iteration · Exhaustive Computational Verification · Computational Certification · Unsigned 128-Bit Arithmetic · Overflow Protection · Residue Classes · Modular Arithmetic · Certificate Entry Time · Stopping Time · Trajectory Peaks · Computational Number Theory · Parallel Computing · C11 · POSIX Threads · Finite Verification · Reproducible Research

---

**Research version:** V2

**Publication date:** September 10, 2026

**Verified upper limit:** 100,000,000,000

**Additional certified starting values:** 99,000,000,000

**Reported unsigned 128-bit overflows:** 0

**Global convergence conjecture:** Open

**Author:** Farhad Banazadeh

**DOI:** 10.5281/zenodo.22685074
