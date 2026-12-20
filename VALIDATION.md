# Validation and Reproducibility

## 1. Purpose

This document records the computational configuration and observed results for the OEIS A269304 orbit-coalescence experiment.

The objective is to make the finite computations reproducible and clearly distinguish computational evidence from mathematical proof.

## 2. Transformation

The program implements

\[
T(n)=n+\frac{n}{\operatorname{gpf}(n)}+1,
\]

with

\[
\operatorname{gpf}(1)=1.
\]

The greatest prime factor is calculated using an SPF (Smallest Prime Factor) table whenever the input is within the sieve range.

For larger values, exact trial division is used.

No floating-point approximation is used for prime factorization.

## 3. Execution environment

The reported execution was performed in Google Colab using Python.

Configuration:

| Parameter | Value |
|---|---:|
| SPF sieve limit | 200,000 |
| Reference orbit length | 20,000 terms |
| Starting interval | 1–5,000 |
| Maximum search depth | 20,000 iterations |
| External Python packages | None |

The program uses Python's standard library.

## 4. Principal assertions

The execution confirmed:

```python
T^54(4923) = 7315
T^54(4926) = 7315
T^54(4931) = 7315
T^54(4940) = 7315

T^259(1) = 7315
```

The intermediate coalescence assertions were also confirmed:

```python
T(4923) = T(4926) = T(4931) = 4933

T^12(4923) = 5545
T^12(4926) = 5545
T^12(4931) = 5545
T^12(4940) = 5545
```

All assertions in the executed program passed.

## 5. Pairwise meeting times

For two initial values \(a,b\), define

\[
\tau(a,b)=
\min\{i+j:T^i(a)=T^j(b)\},
\]

when a meeting exists.

The program found:

| Pair | Meeting value | Iteration indices | \(\tau\) |
|---|---:|---:|---:|
| 4923, 4926 | 4933 | (1,1) | 2 |
| 4923, 4931 | 4933 | (1,1) | 2 |
| 4926, 4931 | 4933 | (1,1) | 2 |
| 4923, 4940 | 5545 | (12,12) | 24 |
| 4926, 4940 | 5545 | (12,12) | 24 |
| 4931, 4940 | 5545 | (12,12) | 24 |

## 6. Finite coverage results

The program tested all 5,000 starting values in the interval

\[
[1,5000].
\]

Observed result:

- 5,000 starting values tested.
- 5,000 intersections with the stored reference orbit found.
- No unmatched starting values.
- Maximum observed number of iterations until reference-orbit entry: 54.

The four initial values attaining this maximum were 4923, 4926, 4931 and 4940.

## 7. Scope and limitations

The experiment is finite.

The results do not establish:

\[
\forall n\geq1,\quad
\exists i,j\geq0:\ T^i(n)=T^j(1).
\]

They also do not establish any universal upper bound for the orbit-entry time.

The reference orbit is stored only for the first 20,000 terms, and the finite coverage experiment considers only starting values up to 5,000.

The experiment therefore provides computational evidence for a bounded range, not a proof of the global conjecture.

## 8. Independent verification status

The reported execution confirms the assertions in the supplied Python program.

This should not be described as an independent implementation-level verification: a second implementation using a different factorization strategy would be desirable.

Further independent checks are welcome.

## 9. Reproduction

From the repository root, run:

```bash
python3 verify_a269304.py
```

The program generates the CSV files in the `a269304_results` directory.

For a clean reproduction, use the same script version and configuration values documented above.

## 10. Conclusion

The computation provides a reproducible finite example of multiple orbit coalescence and confirms that all starting values from 1 through 5,000 intersect the stored reference orbit under the stated limits.

No claim of a proof of OEIS A269304 is made.
