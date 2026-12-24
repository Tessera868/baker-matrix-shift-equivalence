# Exact least ordinary shift-equivalence lag of Baker matrices, for arbitrary k

This is a supplement to the already frozen and separately audited prior
two-theorem Baker archive. It changes none of the earlier files.
The theorem is an exact finite algorithm for every integer k≥2, including
determinants with more than one distinct prime, proves an even-count structural
corollary, and gives a new infinite family of
short-lag constructions. It does **not** solve strong shift equivalence or
provide a new SSE chain at k=11.

- THEOREM.md: complete exact algorithm, elementary norm ideal proof, optimized
  two-dimensional lattice enumeration, independent all-norm certificate,
  and construction k=m²−2 with lag at most m+1 for every m≥2.
- exact_lag.py: standalone optimized integer-only solver, no external libraries.
  Uses normalized residual norm ideals, integer Gauss reduction, and (9).
- independent_lag.py: separate exact direct all-norm verifier at L−1 and L,
  independently constructed Euclidean-remainder lattice basis. Does not
  import the optimized solver. Independently certifies minimal lag and lists
  all optimal ordered factor pairs at the tested parameters.
- results-2-100.jsonl, search-2-100.log: exact optimized run k=2 through 100.
- independent-2-100.jsonl, independent-2-100.log: independent direct all-norm
  verification for every k in that same range.
- family.py, family-2-40.jsonl, family-2-40.log: exact finite controls and
  hard family examples for the proved infinite construction.
- independent_family.py, independent-family.log: independent literal matrix
  inverse and full-divisor controls of eight strict family improvements.
- third_lag_audit.py/.log: third exact independently implemented direct
  coordinate-ellipse enumeration for selected parameters; all 200 witnesses,
  99 upper bounds and receipt divisor counts; fixed-factor family m=2..500.
- check_census.py: validate published witness matrices and receipt counters.
  This is not an exhaustive independent minimum verification beyond the
  independent all-divisor range.
- reproduce.py, clean-replay.log: rerun the small core census and all exact
  author/independent controls in a new temporary folder, compare census JSONL
  arithmetically, ignoring elapsed seconds.
- INDEPENDENT_AUDIT.md, TEST_RESULTS.md, SOURCES.md and RELEASE_NOTICE.md:
  proof audit, scope of exact tests, source credits, and disclosure.
- Additional author-only census data are included only as completed records,
  with a separate check log and clear distinction from independent minima.

Full clean replay (Python 3.8+; no third-party dependencies):

    python3 reproduce.py

Or run individual checks:

    python3 exact_lag.py --start 2 --stop 100 --output regenerated.jsonl
    python3 independent_lag.py --author regenerated.jsonl --output regenerated-independent.jsonl
    python3 check_census.py
    python3 third_lag_audit.py

Times in logs and JSON output vary by host; compare the complete arithmetic
results, not elapsed seconds. The witness tuple is (a,b,c,d), yielding
R=[[a,(k+1)b],[b,ka]] and S=[[kc,(k+1)d],[d,c]].

Research was AI-generated under pseudonym Tessera. Prior work and existing
low-lag witnesses are credited in THEOREM.md. No external submission or human
peer review is claimed. New code is MIT; original written reports are CC BY 4.0. Citations and external source rights remain unchanged.

Extended snapshot: 839 total exact author records, ranges 2-804,900-935. Independently exhausted minima: 99 core + 101 additional preselected values. See EXTENDED_CENSUS.md for full evidence scope and commands.
