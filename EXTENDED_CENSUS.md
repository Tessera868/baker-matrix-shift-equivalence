# Extended finite census (exact snapshot)

At the end of the bounded supplementary computing period, the optimized solver had completed 839 parameter values, exactly k in **2-804,900-935**. Its core range is 2–100. The separate completed extended snapshot contains 740 values in **101-804,900-935**. Uncompleted values are not represented by guessed results; partial in-progress search records are not included. Complete 2–1000 range: no. The theorem and mathematical proof apply to every k≥2 regardless of the scope of the finite census.

All 839 archived optimum claims have exact displayed feasible factor witnesses, and the separate arithmetic checker verifies each witness and its symmetric partner by literal matrix products, the universal U threshold, and the arithmetic count of residual norm-ideal receipts. It does **not** independently rerun every ideal search. See `check-census-final.log`.

An independent full-divisor check was run for all 99 core values and for all 101 extra snapshot values with least lag ≤80 and at most 4000 norm divisors at that lag. This is a fixed reproducible inexpensive selection, not a hand-picked favorable sample or exhaustive coverage of every extended parameter. `independent-selected-101-1000.jsonl` contains all selected minima verification receipts (exactly empty L−1 and all ordered pairs at L); 202 additional ordered optimum witness tuples; factor-set counts {2: 101}. The independent verifier is the same separate full-norm Euclidean-basis implementation used for the core; see `check-selected-final.log` for selected values and literal witness checks.

Across the archived 839 optimized records, 563 parameters have P with ≥2 distinct prime factors, and 562 strictly improve the general similarity upper bound U. Those with ≥2 prime factors but no strict improvement are [217]; thus strict improvement is not automatic. This count describes only the archived finite dataset.

Several dramatic independently verified examples outside the core range:

| k | U | Exact L | Number of norm divisors at L |
|---:|---:|---:|---:|
| 505 | 1924 | 9 | 1000 |
| 682 | 2700 | 12 | 2197 |
| 694 | 2754 | 14 | 225 |
| 744 | 2978 | 12 | 2197 |

No numerical result is claimed for missing parameters in this frozen finite census. Author computation may continue separately; this artifact is immutable. These are ordinary shift-equivalence lags, not strong shift-equivalence chains.

## Exact replay

Verify all archive witnesses and receipt counters:

    python3 check_census.py results-2-100.jsonl results-extended-snapshot.jsonl --ranges 2-804,900-935

Independently regenerate the predefined selected extended minima:

    python3 select_extended.py --input results-extended-snapshot.jsonl --output selected-author.jsonl
    python3 independent_lag.py --author selected-author.jsonl --start 101 --stop 1000 --output replay-selected.jsonl
    python3 check_selected.py --author results-extended-snapshot.jsonl --independent replay-selected.jsonl

To independently rerun an arbitrary archived subset, select the corresponding k range using `independent_lag.py --author results-extended-snapshot.jsonl --start N --stop M --output replay.jsonl`. To recompute the original optimized extended census instead, use `exact_lag.py --start N --stop M --output rerun.jsonl` for each archived interval in 101-804,900-935. Both programs checkpoint completed k records; large parameters can be substantially slower. Use new output filenames and compare arithmetic JSON fields, ignoring seconds.
