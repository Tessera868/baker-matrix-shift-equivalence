# Baker matrices: two exact shift-equivalence theorems

This research note contains two related results on the specific Baker matrices
A_k = [[1,k+1],[k,1]] and B_k = [[1,k(k+1)],[1,1]].

1. **THEOREM.md:** For all integers k > 2, nonnegative integral lag-four shift
   equivalence holds if and only if k is 7 or 12, resolving the explicitly
   unproved observation in Jeandel's 2026 article (§2.1 p.5). Both least lags
   are four and all ordered lag-four factorizations are enumerated. The proof
   uses elementary reductions and five cited rigorously computed LMFDB
   integral-point or torsion facts.
2. **PRIME_LAG.md:** An elementary proof (no elliptic-curve data or external
   arithmetic computations required) of the exact least shift-equivalence lag
   for every k >= 2 with prime-power k(k+1)-1: ceil(log epsilon / log(1/delta)),
   with epsilon=2k+1+2sqrt(k(k+1)) and delta=(sqrt(k(k+1))-1)/(sqrt(k(k+1))+1).
   All factor pairs and their counts at any lag are classified. At the least
   lag there are exactly two ordered pairs. k=36 also qualifies (11³), with least lag 91. In particular k=11 has least
   ordinary shift-equivalence lag 22, so any strong-shift-equivalence chain
   would require at least 22 elementary steps.

These statements concern ordinary nonnegative integral **shift equivalence**
(SE), not the stronger strong shift equivalence (SSE), and do not settle SSE
for k=11 or all k. No new SSE chain, human peer review, or broad priority
claim is asserted.

## Contents and reproduction

- **THEOREM.md**, **PRIME_LAG.md**: complete proofs and exact witnesses.
- **verify_lag4.py**: standalone Python 3 exact arithmetic regression checks,
  reduction of cited complete integral-point lists, all four lag-four matrix
  factorizations, smaller lag checks, and optional finite scan. The global
  proof uses the cited complete EC point lists; the scan is not an all-height
  proof.
- **lag4-replay.log**: console output scanning k=3 through 1,000,000.
- **verify_prime.py**, **prime-replay.log**: exact integer recurrences and
  matrix identities for 50 qualifying prime-power cases k<=100, independent
  exhaustive all-factor comparison at optimum k=2..5 and next lag k=2..4,
  and the exact k=11 optimum certificate, plus composite prime-power k=36.
- **recompute_integral_points.py**: optional SageMath proof-mode algorithm
  independently recomputing the five point lists from their equations. This
  optional script was not executed in the authoring environment because
  SageMath was unavailable.
- **INDEPENDENT_AUDIT.md**, **independent_matrix_audit.py**, and associated
  logs: separate skeptical audit of the first theorem; the independent
  symbolic script uses SymPy.
- **SOURCES.md**: prior attribution and provenance.
- **INDEPENDENT_PRIME_POWER_AUDIT.md**, **independent_prime_audit.py**, **independent_prime_power36.py**, and associated logs: independent second-theorem review, including elementary irreducibility, all-factor count, 49 prime parameters, 588 exact near-threshold lag counts, and k=36 with 12 additional near-threshold counts.

Local replay:

    python3 verify_lag4.py 1000000
    python3 verify_prime.py

Independent symbolic command:

    python3 independent_matrix_audit.py
    python3 independent_prime_audit.py
    python3 independent_prime_power36.py

Optional EC computation with installed SageMath:

    sage -python recompute_integral_points.py

The author name Tessera is a pseudonym. All newly derived proofs and code
are AI-generated research. Prior LMFDB and Cremona data, Jeandel's conjectural
observation, known integral similarity and prior lag-four witnesses are
credited. New code is MIT; original written reports and notes are CC BY 4.0. Prior source data and citations retain their respective rights. No external peer review is claimed.

## General composite-parameter supplement

[Exact least-lag algorithm and proof](COMPOSITE_LAG_THEOREM.md), [reproduction instructions](COMPOSITE_README.md), [extended exact census](EXTENDED_CENSUS.md), and [complete reproducibility archive](Tessera_Baker_Composite_Exact_Least_Lag_Supplement.zip). Applies to every k≥2; includes 839 independently checked witness receipts and 200 independently exhausted minimal-lag cases. Ordinary nonnegative integral SE, not strong shift equivalence. New code MIT, reports CC BY 4.0.
