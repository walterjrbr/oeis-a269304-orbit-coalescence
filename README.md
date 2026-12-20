# Computational Observation on Orbit Coalescence — OEIS A269304

## 1. Overview

This repository documents a computational experiment concerning the functional graph associated with OEIS A269304.

The transformation is defined by

$$
T(n)=n+\frac{n}{\operatorname{gpf}(n)}+1,
$$

where \(\operatorname{gpf}(n)\) denotes the greatest prime factor of \(n\), with

\[
\operatorname{gpf}(1)=1.
\]

The experiment investigates orbit intersections with the reference orbit starting at \(1\).

**This repository presents finite computational evidence, not a proof of the conjecture.**

## 2. Main observation

Four initial values were found to reach the same orbit value:

\[
T^{54}(4923)=7315,
\]

\[
T^{54}(4926)=7315,
\]

\[
T^{54}(4931)=7315,
\]

\[
T^{54}(4940)=7315.
\]

The reference orbit also reaches this value:

\[
T^{259}(1)=7315.
\]

Consequently, all four tested initial values belong to the same orbit-equivalence class as \(1\).

## 3. Intermediate coalescence

The trajectories exhibit an additional structure.

The first three initial values meet after one iteration:

\[
T(4923)=T(4926)=T(4931)=4933.
\]

The fourth trajectory joins them at:

\[
T^{12}(4940)=T^{12}(4923)=
T^{12}(4926)=T^{12}(4931)=5545.
\]

All four trajectories subsequently coincide.

## 4. Pairwise coalescence

The minimum meeting time is defined as

\[
\tau(a,b)=
\min\{i+j:T^i(a)=T^j(b)\}.
\]

The observed pairwise results are:

| Initial values | Meeting value | \(i\) | \(j\) | \(\tau\) |
|---|---:|---:|---:|---:|
| 4923, 4926 | 4933 | 1 | 1 | 2 |
| 4923, 4931 | 4933 | 1 | 1 | 2 |
| 4926, 4931 | 4933 | 1 | 1 | 2 |
| 4923, 4940 | 5545 | 12 | 12 | 24 |
| 4926, 4940 | 5545 | 12 | 12 | 24 |
| 4931, 4940 | 5545 | 12 | 12 | 24 |

## 5. Finite coverage experiment

The program also tested every initial value in the interval

\[
1\leq n\leq5000.
\]

Configuration:

- SPF sieve limit: 200,000.
- Reference orbit: first 20,000 terms.
- Maximum search depth: 20,000 iterations per initial value.
- Exact trial-division fallback for values exceeding the SPF limit.

Observed results:

| Quantity | Result |
|---|---:|
| Initial values tested | 5,000 |
| Reference-orbit hits | 5,000 |
| Unmatched values | 0 |
| Maximum observed entry time | 54 |
| Initial values attaining maximum | 4923, 4926, 4931, 4940 |
| Common meeting value | 7315 |

These results concern only the specified finite interval and computational limits.

## 6. Repository contents

- `verify_a269304.py`: complete verification program.
- `results/trajectory_4923.csv`: trajectory and factorization data.
- `results/trajectory_4926.csv`: trajectory and factorization data.
- `results/trajectory_4931.csv`: trajectory and factorization data.
- `results/trajectory_4940.csv`: trajectory and factorization data.
- `results/reference_orbit_to_7315.csv`: reference orbit data.
- `results/pairwise_coalescence.csv`: pairwise meeting results.
- `results/finite_coverage_1_to_5000.csv`: finite coverage experiment.

## 7. Reproducibility

The program uses Python's standard library and does not require external packages.

Run:

```bash
python3 verify_a269304.py
```

The program checks the principal orbit identities using assertions and generates the CSV result files.

## 8. Mathematical interpretation

The observation provides a concrete example of multiple orbit coalescence in the functional graph of \(T\).

It may be useful for testing algorithms and investigating the structure of inverse trees and orbit-equivalence classes.

It does not establish that every positive integer orbit intersects the reference orbit.

## 9. Acknowledgment

This computational experiment is shared for independent verification and mathematical discussion within the OEIS A269304 research community.
