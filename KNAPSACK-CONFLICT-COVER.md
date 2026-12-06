# Conflict-aware knapsack cover cuts (`-knapsackConflict`)

`CglKnapsackCover` can use the conflict graph to separate stronger cover cuts.
These are the cover by disjoint cliques (CDC) cuts of Luiz, Santos and Uchoa,
"Cover by disjoint cliques cuts for the knapsack problem with conflicting
items", Operations Research Letters 49 (2021) 844-850.

## Idea

Take a canonical knapsack row `sum_i a_i y_i <= b`, where `y_i` is a literal:
`x_j` or its complement `1 - x_j`. Partition its items into disjoint cliques
`S_k` of the conflict graph. Then:

- `X_k = sum_{i in S_k} y_i` is binary;
- with `w_k = min_{i in S_k} a_i`, the virtual knapsack `sum_k w_k X_k <= b`
  is a relaxation of the row;
- every valid cut `pi X <= pi0` for the virtual knapsack, including lifted
  covers, gives the valid cut `sum_k pi_k sum_{i in S_k} y_i <= pi0`.

Example: the cover `x1 + x2 + x3 <= 2` of `4x1 + 4x2 + 4x3 + 4x4 <= 10`
becomes `x1 + (x2 + x4) + x3 <= 2` when `x2` and `x4` conflict.

So the existing finders and lifting code run unchanged on the virtual
knapsack, with the value of `X_k` being the sum of its members' LP values
(clipped at 1). The resulting cuts are then expanded back to the original
variables. Conflicts between complemented literals are handled because the
conflict graph is queried on literals.

## Implementation (`Cgl/src/CglKnapsackCover/CglKnapsackCover.cpp`)

- `separateCanonicalKnapsack`: the four original finder + lifting blocks.
  They were extracted unchanged; with `conflictMode 0` the cuts are
  byte-identical to the old code on all sanity instances.
- `separateConflictAware`: builds a dense conflict matrix over the row's
  literals, then runs these passes:
  - **post** (bit 1): greedy cover seeds; each seed absorbs conflicting
    items as the lightest member of its group;
  - **pre** (bit 2): groups formed by decreasing LP value, with
    `conflictWeightTol` as the maximum relative weight spread
    (`max/min - 1`), then again with the spreads 0.5, 2 and unlimited.
    Loose spreads merge more fractional items but can make the virtual point
    integral (0.76 + 0.24) or hide a heavy item's weight, so several are tried.
- Items with LP value 0 are never absorbed into groups.
- **Conflict lifting** after expansion: for groups with `pi_k > 0`, in
  decreasing order of `pi_k`, an item `j` alone in its group gets coefficient
  `pi_k` when `a_j >= w_k` and `j` conflicts with all members of group `k`
  and with the items already lifted into `k`. This is valid because
  `y_j = 1` can be mapped to `X_k = 1` and the mapped point stays feasible
  for the virtual knapsack.

API: `setConflictMode(0 off | 1 post | 2 pre | 3 both)`,
`setConflictWeightTolerance(double)`, `numberConflictCuts()`. The conflict
graph is obtained from `si.getCGraph()`.

Cbc parameters: `-knapsackConflict off|post|pre|both` (default `off`) and
`-knapsackConflictTol` (default 0). The optional
`-knapsackConflictMinRootGain` (default 0, disabled) suppresses conflict
separation in the tree if the total root-cut bound improvement is smaller than
the specified fraction of `max(1, abs(initial root bound))`. Ordinary knapsack
cuts and root conflict separation remain enabled. The bound gain includes all
root cuts, not only knapsack cuts.

## Validation

- **Unit test** `conflictAwareUnitTest` in `CglKnapsackCoverTest.cpp`: the
  paper's example (n = 8, b = 15) with complement masks `{0, 0x92, 0xff}`.
  Every cut is checked by brute force. Plain covers reach a bound of 23; the
  conflict-aware cuts reach 22, the optimum.
- **Validity on RCPSP**: 1,326 conflict cuts in 5 root rounds on 15
  `rcpsp_*`/`j3041_1` instances, all valid against their optimal solutions.
- **Exact oracle**: a Python-MIP model of the paper's exact separation
  (equations (3)-(12)). Run it with `env -u PMIP_CBC_LIBRARY` so it uses the
  current cbcbox. On random knapsack-with-conflicts instances it was run at
  the heuristic's intermediate points. The heuristic matched or exceeded the
  exact violation at 58 of 69 points, and the exact model never found a
  violated cut where the heuristic missed one. At terminal points the exact
  model still finds violated CDC cuts.

Percent of the LP-to-optimum gap closed on the random instances:

| class | plain | conflict-aware | exact CDC + all maximal cliques |
|---|---|---|---|
| n25 d10 c0 | 30.0 | 44.4 | 47.9 |
| n25 d10 c50 | 35.9 | 50.4 | 61.1 |
| n25 d30 c0 | 32.6 | 38.1 | 48.0 |
| n25 d30 c50 | 19.4 | 37.8 | 43.6 |
| n45 d10 c0 | 12.4 | 12.4 | 24.5 |
| n45 d10 c50 | 24.2 | 24.3 | 42.7 |
| n45 d30 c0 | 25.8 | 27.6 | 40.8 |
| n45 d30 c50 | 27.2 | 31.2 | 36.4 |

The exact column also has every maximal clique in the LP, and those cliques
alone close 0-27% of the gap. The larger instances are probably limited by
`maxInKnapsack_` (50) and the row-length limits.

## Root bound on RCPSP

Standalone root loop (clique + knapsack cuts) with an early version:
`j3041_1` 0.364 -> 0.472, `rcpsp_n10_r2_s7` 22.2 -> 24.5.

## mip-sanity-data (hal, `-knapsackConflict both` vs `off`)

- Correctness: with `./test`, all 511 instances PASS in both modes, with no
  invalid optimum or infeasibility claims.
- Timing: the two `./test` runs ran concurrently and saw different load, so
  their times are not comparable. Instead, all 1,022 (instance, mode) runs
  went into one shuffled GNU parallel list (48 jobs, `limits.tsv` limits).
  - Solve-time SGM: 8.13 s off, 8.12 s both (-0.2%).
  - Proven optimal: 408 in both modes.
  - The 413 runs with identical node counts have the same time (ratio
    0.998), so the separation overhead is negligible.
  - Per family, within noise: cvrp -5.7%, steiner -3.9%, tsp -3.0%,
    upms -3.0%; qap +11.1% (19 instances).
- The sanity RCPSP instances are solved in a few seconds either way, so they
  do not show the root-bound gain.

Because of this neutral result, the default stays `off` until it has been
measured on MIPLIB.

## Lifting correctness: rococoC10-001000

The experimental root-only `-knapsackExtraCuts on` mode exposed a false
optimality claim of 11465 on hal; a validated solution has value 11460. A
captured on-path tree-node call reproduced an invalid cut from the ordinary
sequence-independent knapsack lifting path, not conflict-aware or Souli
separation. A lifting weight exceeded a breakpoint by rounding error, so its
coefficient was increased from 1 to 2. The reference solution satisfies the
captured node rows and bounds but violates the resulting cut.

The lifting breakpoint now includes a conservative capacity and rounding
margin. The regression test checks every feasible binary assignment of a
reduced reproducer, including perturbations around the breakpoint. On hal,
the original binary with preprocessing disabled found 11460 but timed out
before proving it; preprocessing has therefore not independently been ruled
out. With preprocessing enabled, the isolated fixed build with `-debugCuts`
returned 11460 and reported no invalid cuts.

Both full 511-instance sanity runs passed, with 407 optimal results each.
The comparison flagged six wider gaps; five were time-limited differences,
and `markshare2` had the same objective and nodes but a near-zero bound
that distorted the gap calculation. In a six-case repeat, one time-limited
UPMS gap remained wider. At a fixed 9,000-node limit that instance had
identical objectives, bounds and iteration counts, with no knapsack cuts in
either run; the timed difference is consistent with search-progress noise.

## Preliminary MIPLIB experiment: Off versus Both (hal)

The first two completed waves of `knapsack-zerohalf-20261204` compare
ordinary knapsack separation (Off) against conflict-aware separation plus
experimental root-only Souli/GNS covers (Both). Both uses
`-knapsackConflict both -knapsackExtraCuts on
-knapsackConflictMinRootGain 0.001`; Off disables both enhancements.
This is evidence for the combined configuration, not an attribution of
the improvement to either enhancement individually. The remaining waves
were canceled at the user's request after this comparison: Souli-only has
172 validated results but is incomplete; conflict-only was not started.
Partial single-factor results are excluded from the table below.

| Group | Instances | PDI Off | PDI Both | PDI change | SGM Off (s) | SGM Both (s) | SGM change | Optimal Off | Optimal Both |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| All | 403 | 0.48846 | 0.48402 | -0.91% | 3310.76 | 3271.93 | -1.17% | 142 | 143 |
| MIPLIB 2017 benchmark | 239 | 0.60714 | 0.59937 | -1.28% | 7079.68 | 7065.62 | -0.20% | 71 | 72 |
| MIPLIB 3.0 (tested subset) | 20 | 0.05595 | 0.05540 | -0.98% | 42.76 | 43.14 | +0.89% | 18 | 18 |

Lower PDI and SGM are better; higher proven-optimal counts are better.
The MIPLIB 2017 group uses the 240-instance benchmark catalog; its
`irish-electricity` run hit the harness hard timeout in both configurations
and is excluded. The MIPLIB 3.0 group contains only the 20 benchmarked
members of the [official 65-instance catalog](https://miplib2010.zib.de/miplib3/miplib3.html),
not the full collection. Eight instances belong to both version groups,
so the group rows are not a partition of All. All also includes additional
collections.

The same frozen binary, containing the ZeroHalf memory fix, was used in
both waves: ARM64 hal, serial `-threads 0`, 18,000-second horizon,
15,000,000-node limit, `-randomSeed 1 -randomCbcSeed 1`, and up to 100
concurrent instances with live memory admission. PDI uses progress CSVs
and the same horizon for every run. Solve-time SGM uses a one-second shift,
time to proof for optimal/infeasible runs, and the full horizon for
unresolved runs. Optimal counts agree with the validated completion
markers; every recorded artifact checksum was verified for the 403
common instances in each wave.

The waves ran sequentially, so load/timing differences confound small
SGM gains; these results are preliminary, not evidence to change defaults.
The MIPLIB 3.0 timing result is slightly worse. Numeric BKS entries are
not necessarily certified optima; stale-reference warnings for `rmp11`
and `rmp16` affect reference-based integrals, not this PDI/SGM table.
The paired implementation and integration PRs are coin-or/Cgl#156 and
coin-or/Cbc#870. A complete four-wave comparison is not available.

Reproducible per-instance PDI tables, grouped metrics, membership flags,
and membership provenance are saved on hal under
`/home/haroldo/experiments/cbc/knapsack-zerohalf-20261204/results/partial-off-both/`
(`off/pdi.tsv`, `both/pdi.tsv`, `grouped-metrics.tsv`,
`group-membership.tsv`, and `membership-provenance.json`).

## Open work

- Conflict lifting of grouped items (needs `w_k <= w_l`).
- Other grouping orders, e.g. keeping heavy fractional items as singletons.
- Larger row-length limits for rows with conflicts.
- Complete the four-wave MIPLIB comparison, including root-bound gain and
  generator time wasted producing no cuts, before deciding on defaults.
