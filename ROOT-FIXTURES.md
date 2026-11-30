# Root-node processing fixtures

A companion to `BENCHMARKING-CUT-GENERATORS.md`, generalised from a single cut
generator's call site to CBC's *whole* root-node processing: pre-processing,
the root LP relaxation, the cut-generation loop, and root heuristics. The goal
is the same -- turn a full solve into an offline replay so a strategy sweep
over cut generators / heuristics is a millisecond-per-instance question -- but
here nothing generator-specific is captured: one fixture per instance covers
every strategy you might want to try.

## The one-paragraph version

`CbcRootFixtureDump.hpp` dumps the preprocessed problem + optimal root LP
basis at the exact point CBC is about to enter its cut-generation loop (root,
first pass, before any cut is applied). `gen-root-fixtures` drives this over
every instance in `mip-sanity-data`, using `-maxNodes 1` so a dump-enabled run
costs only what root processing itself costs, not a full solve. `mip-root-replay`
loads a fixture, rebuilds a `CbcModel` directly around it (skipping
pre-processing and the root LP solve, since the fixture already sits at that
exact state), attaches cut generators / heuristics, and runs a few nodes --
reaching root cut generation in milliseconds.

## Fixture format

Written by `CbcRootFixtureDump.hpp`, one set per instance, tag `root`:

| file | contents |
|---|---|
| `<name>.root.mps.gz` | preprocessed matrix, formatType 2 (IEEE hex) |
| `<name>.root.bas`    | optimal root LP basis |
| `<name>.root.sol`    | optimal root LP solution (cross-check) |
| `<name>.root.ctype`  | integer/continuous per column (MPS cannot express a fixed integer column -- see the file's header comment) |
| `<name>.root.meta`   | rows/cols/elements/objValue/objSense/lpOptimal/paddedColumns/integerColumns |
| `<name>.root.debugsol` | **only written when the dumping run was started with `-debugCuts <file>`**: the reference/known solution's values, one `<col-index> <value>` line per column, in the same preprocessed column order as the `.mps.gz`, captured straight from `OsiRowCutDebugger::optimalSolution()`. Absent (not an error) on an ordinary dumping run. See "Debugging invalid cuts..." in `AGENTS.md` for the workflow this enables: `mip-root-replay` auto-loads it and re-attaches the debugger to the replayed solver, so an invalid-cut bug (false infeasibility / a cut that cuts off the true optimum) reproduces offline in a fraction of the original wall time instead of requiring a full solve. |

This is deliberately the same shape as the per-generator fixtures
(`CbcClqFixtureDump.hpp` and friends) minus any generator-specific payload --
loading code is shared with `bkclique-bench.cpp`'s `loadFixture` pattern.

Stored under `~/instances/mip-sanity-data/rootFixtures/` by default
(`$CBC_ROOT_FIXTURE_DIR` to override), alongside the other instance fixture
trees this workspace already keeps under `~/instances/`.

**Not every instance produces a fixture, and that is expected.** Some
instances never reach the dump call site at all:
- pre-processing (bound tightening / row reduction) solves the whole problem
  to integer optimality outright, leaving 0 rows/cols and no cut-generation
  loop to enter (e.g. `wqueens-*`, small graph-coloring/MIS instances);
- pre-processing proves the problem infeasible before any LP is even solved
  (e.g. `trdta5581`), or the root LP itself is infeasible
  (`cttp_infeasible_c10t12_r2-4_sd2`).

Neither case is fixable with a bigger time budget -- `gen-root-fixtures`
distinguishes these ("expected skip") from genuine timeouts/crashes by
checking whether the captured run's own log ever printed a `Result -` /
infeasibility line.

## Generating fixtures — `gen-root-fixtures`

```sh
cd Cbc/test   # or use the ./gen-root-fixtures symlink at the workspace root
./gen-root-fixtures                    # pass 1, every instance
./gen-root-fixtures 'bpc_*' 'cvrp_*'    # only matching instances
./gen-root-fixtures --pass2            # generous budget + LP racing, only
                                        # instances still missing after pass 1
```

Never leaves the workspace's normal `cbc` binary/install altered: fixture
dumping only happens in a build compiled with `-DCBC_DUMP_ROOT_FIXTURE`,
which the script builds into a private, throwaway binary
(`test/.cbc-rootdump-bin`) and then immediately rebuilds + reinstalls the
normal no-dump `cbc` before running anything against the real dataset.

Two passes, both resumable (skip any instance whose `.meta` already exists),
both largest-instance-first (a cheap proxy for "more likely to be slow"):

- **Pass 1** (default): every instance, single-threaded, 600s wall time per
  instance, `nproc` jobs in parallel. Dumping happens right after the root LP
  solve, so this only has to cover pre-processing + the root LP + one
  cut-gen/heuristics round -- normally seconds even for large instances.
- **Pass 2** (`--pass2`): only instances still missing a fixture (the root LP
  or pre-processing itself was hard), 3h wall time, `-lpMethod=racing
  -threads=4` to speed up the hard root LPs, `nproc/4` jobs in parallel so
  each job's racing threads have real cores.

On the current `mip-sanity-data` (500 instances), pass 1 alone produced 442
fixtures; the other 58 are all "expected skip" (preprocessing solved or
proved infeasible), not timeouts -- pass 2 was not needed.

## Replaying — `mip-root-replay`

```sh
cd Cbc/test
./mip-root-replay pk1                       # by instance name (looks up the
                                             # fixture in $CBC_ROOT_FIXTURE_DIR)
./mip-root-replay /path/to/name.root.mps.gz # by any fixture file / stem
./mip-root-replay pk1 --nodes=1             # root only
./mip-root-replay pk1 --nodes=16            # root + first 16 nodes (default)
./mip-root-replay pk1 --no-heur             # cuts only
./mip-root-replay pk1 --no-cuts             # heuristics only
./mip-root-replay pk1 --log=3               # verbose CBC output
```

Loads the fixture (warm-starting the LP -- 0 iterations on a faithful
fixture, which the tool checks and warns about otherwise), builds a fresh
`CbcModel` around it, and attaches cut generators / heuristics via
`CbcStrategyDefault` -- the same mechanism `CbcSolver.cpp` uses for the normal
`cbc` command line's defaults (`CbcStrategyDefault strategy(1,
babModel_->numberStrong(), babModel_->numberBeforeTrust())`). Deliberately
does not call `setupPreProcessing()`: the fixture's solver is already
preprocessed, and `CbcStrategyDefault::setupOther()` only preprocesses when
that is requested, so it is a no-op here beyond setting
`numberStrong_`/`numberBeforeTrust_`.

**Resolved: full CLI heuristic parity.** `mip-root-replay` attaches heuristics
via `doHeuristics(&model, 1, params, ...)` (`CbcSolverHeuristics.hpp`) -- the
exact function `CbcSolver::configureHeuristics()` calls for the real `cbc`
command line -- rather than `CbcStrategyDefault::setupHeuristics()`'s much
smaller fixed set (rounding only). `CbcParameters()`'s default constructor
self-initializes with the real CLI's default parameter values with no
dependency on a `CbcSolver` instance, so this is a faithful baseline
(Feasibility Pump on, RINS/diving/greedy on, Feasibility Jump off, ...), not a
hand-picked subset. Pass `--minimal-heur` to fall back to the old bare-rounding
`CbcStrategyDefault` behavior instead (e.g. to isolate pure cut-generator
effects from any heuristic activity at all).

On top of this real-default baseline, `mip-root-replay` exposes fine-grained
Feasibility Jump (FJ) / Feasibility Pump (FPump) tuning knobs as CLI flags,
each overriding one `CbcParameters` value: `--fpump=on|off`,
`--fj=off|on|before|both`, `--fj-after-fpump=0|1`, `--fj-effort=N`,
`--fj-effort-mult=N`, `--fj-stall=N`, `--fj-max-sol=N`, `--fj-only-no-sol=0|1`,
`--fj-max-calls=N`, `--fj-depth=N` (see `--help` for defaults/meaning of
each). This is what the FJ tuning sweeps below are built on.

### Knapsack separation fixtures

For call-site fixtures, capture immediately before the actual Knapsack
`generateCuts` call during a root replay:

```sh
Cbc/test/mip-root-replay /path/to/instance.root.mps.gz --root-only \
  --capture-knapsack=/path/to/knapsack-fixtures --capture-max=5
Cbc/test/mip-root-replay /path/to/knapsack-fixtures/instance.knp-call-p0002-n0002.mps.gz \
  --knapsack-bench
```

Only calls actually made at the top-level root are captured, including later
passes and repeated calls in a pass; the suffix contains the one-based pass
and capture ordinal. The capture is bounded (default five), opt-in, refuses
existing files, and uses a per-stem reservation against concurrent captures.
Partial files or a stale `.capture-lock` after interruption must be removed
manually before retrying. Capture I/O counts against the replay's time limit.
These are replay-derived calls, not captures from the full `cbc` CLI.

The matrix and bounds are the **current solver** state at the call: rows from
previous passes and any solver mutations by earlier generators in this pass
are included. The `.point` sidecar stores every LP column value at full
double precision, including zeros, independently of the basis; `.sol` also
stores the point in the usual sparse format. Metadata records CglTreeInfo's
pass, formulation rows, level, in-tree flag, parent flag and options, the
wrapper's `fullScan`, generator row-size limit, and the incoming cut
collector's row/column counts. `fullScan` influences whether CBC makes the
call (and negative `fullScan` sets an info option); it is not itself a CGL
argument.

The incoming **cut collector is not the solver matrix**: unapplied cuts from
earlier generators are not in the MPS and are not serialized, only counted.
The benchmark supplies an empty collector, so Knapsack's duplicate filtering
can differ from the original call. It restores the captured point after
warm-starting/reoptimizing the saved model, even if the basis lands at a
different vertex or intervening bound changes made the captured point
nonoptimal. The reported `start`/bound improvement use that separately
reoptimized LP baseline, not the possibly stale captured objective
(`capturedObj`). If the saved model cannot be optimized or its native basis
cannot be read, the benchmark fails. It validates the point against both
sidecars. Only minimization is supported.

The replay setup installs a default `CglKnapsackCover` (with the saved maximum
row size); the benchmark likewise starts a fresh generator. Private generator
state, nondefault tested rows or clique structures, collector contents,
random-generator state and pointer-valued tree info are not serialized.
The current CglKnapsackCover implementation does not read the solver's
`getCGraph()` in `generateCuts`; its optional internal GUB clique machinery
is distinct. **No conflict graph or internal cliques are captured or claimed**,
and the benchmark does not reconstruct or consume one. The fixture therefore
preserves the solver/point/call metadata, not necessarily every influence on
the original cut set. Benchmark repeated runs serially; compare bound
improvement rather than cut counts.

For comparison, `--capture-passes` still captures end-of-pass LP observations:

```sh
Cbc/test/mip-root-replay /path/to/instance.root.mps.gz --root-only \
  --capture-passes=/path/to/knapsack-fixtures --capture-max=5
Cbc/test/mip-root-replay /path/to/knapsack-fixtures/instance.knp-pass0002.mps.gz \
  --knapsack-bench
```

The capture runs at the `generatedCuts` event, before the current pass's cuts
are applied. Its matrix includes active cuts from **previous** passes; current
pass cuts are not included. It is an end-of-pass observation, not necessarily
the exact state at the earlier Knapsack generator call: another generator may
have changed bounds in the same pass. These are replay-derived states, not
captures from a full CLI solve, and synchronous file I/O counts against the
replay's time limit. Do not use capture runs to measure solver performance.

The writer refuses to overwrite an existing fixture. It records the zero-based
cut pass and formulation row count in `.meta`; the existing matrix, basis,
solution and column-type files retain the normal root-fixture format.
`--capture-max` defaults to 5 and limits files, not CBC's cut passes.

The benchmark runs the default generator once and resolves the LP, reporting
separation time, violation, applied cuts and bound improvement. It refuses a
missing/mismatched basis, types, LP point or objective; currently only
minimization fixtures are supported. `--knapsack-cheap` disables the existing
expensive cuts and `--knapsack-max=N` changes its row-size limit.
For the experimental separator the limit counts unfixed nonzero entries, not
fixed entries; fixed terms are still included in the conservative row arithmetic.

The opt-in `--knapsack-experimental` selects an experimental separator, not
CBC's default. `--knapsack-cover=ratio|fractional|weight|dp|sparse|all` selects
greedy ordering, dense/sparse integer DP, or tries all five in that order.
The `all` mode deduplicates minimalized covers by column and complement before
lifting; `--knapsack-covers=N` bounds distinct covers attempted per row side
(default 5), including covers which produce no violated cut.
`--knapsack-row-cuts=N` bounds emitted experimental cuts across both row sides,
while `--knapsack-max-cuts=N` bounds the entire call. `--knapsack-no-lift` disables
sequence-independent lifting, and `--knapsack-no-minimalize` retains nonminimal
covers. `--knapsack-max-cuts=N` limits output. DP uses a conservative
integer relaxation with scale `2^N` (`--knapsack-dp-scale-bits=N`, 0--20)
and a per-row work limit (`--knapsack-dp-states=N`); `dpBudgetSkips` reports
rows abandoned for exceeding that budget. Integerization may miss covers.
Both methods verify the cover against the real-weight row before lifting.
`--knapsack-extra-covers=N` (off by default) tries up to N additional distinct
covers per row-side variant, after the ordinary cover searches: their original
nonminimal covers and one-for-one swaps of equal-weight literals whose LP values
differ by at most ten primal tolerances. It shares the normal cut caps but has
its own per-variant lifting work budget and a bounded number of swap attempts.
It is a heuristic, not exhaustive tied-cover enumeration.
`--knapsack-tied-combinations=N` optionally tries at most N combinations per
row-side variant from groups of equal-weight literals whose LP values are
within ten primal tolerances of their group's representative. The number of
selected literals in each group is unchanged; combinations from multiple groups
can therefore exchange several cover members at once. This search has its own
lifting work budget and shares the cut limits; `tiedAttempts` counts attempts,
including duplicates.
`--knapsack-reduced-cover` (off by default; requires `--knapsack-lift=updown`
or `all`) temporarily fixes all at-one literals and greedily finds a cover
among fractional literals under the reduced capacity. It lifts this cover up
and down even when the reduced cover inequality is not violated. It does not
minimize the union with the at-one literals. The configured at-one policies
are tried separately when distinct, each with a fresh lifting work budget;
this search runs after the ordinary and extra-cover searches, and emitted cuts
still share their row and global cut limits. `reducedCovers` counts seeds tried.
This greedy search is not exhaustive.
On the 2,617 collected root-call fixtures, enabling it on top of extra covers
produced stronger bounds on 20 calls, equal bounds on 2,591 and weaker bounds
on 6, using the comparison tolerance `1e-7 + 1e-8 * max(abs(gains))`.
Against default, 271 were stronger, 2,333 equal and 13 weaker. The six
lower gains are observed replay results, not established measurement noise.
Of 47,011 cut occurrences, 25,290 were checked against feasible references.
On the 24-fixture interleaved serial sample (minimum of two runs), summed
separation times were 0.224 s for default, 18.639 s for extra covers, and
19.087 s with reduced covers. These sample timings are not population-wide
estimates; the experimental mode remains much slower than default.
Benchmark logs and the frozen replay binary are in
`knapsackFixtures/reduced-cover-20261127/`.
With `--knapsack-extra-covers=8` and the unfixed-entry row-size limit, a replay
of all 2,617 collected calls was weaker than the default on 14 calls, versus
47 for the prior substitution-enabled configuration. Relative to that prior
configuration, 122 calls improved, 2,495 were unchanged and none weakened
under the comparison tolerance. Of 46,486 generated cut occurrences, 25,011
were checked against feasible references. On the existing 24-fixture
stratified serial sample, summed best-of-two separation times were 0.224 s
for default, 7.512 s for the experimental configuration without extra covers,
and 18.630 s with eight extra covers. These are sample timings, not estimates
for the full corpus; the quality-oriented configuration is not yet
competitive with default. Results, logs and frozen replay binaries are in
`knapsackFixtures/cover-extra-20261126/`.
`--knapsack-variable-bounds` additionally tries a strengthened version of each
row side, combining it with helper sides containing one unfixed nonbinary
column and one unfixed binary column. It selects a bound that improves on the
column's simple bound at the current LP point, and skips substitutions without
finite bounds on the nonbinary column. The combination is rounded outward and
coefficient rounding is relaxed over the column bounds. This option is off by
default; `variableBoundRows` and `variableBoundSubstitutions` report its work.
With `--knapsack-rows=FIRST:END`, helper discovery still sees all model rows.
`--knapsack-equal-variable-bounds` additionally tries a second substitution
variant including helper bounds exactly as tight as the simple column bound at
the LP point. The original variant is retained. The second variant is skipped
if it adds no equal-bound substitution; `equalBoundRows` and
`equalBoundSubstitutions` report it. Both variants use the same conservative
combination and outward-rounding logic. Row and global cut caps and the
generator time limit are shared, so enabling extra searches can prevent later
rows from being processed when those limits are reached.
On the 2,617 collected root-call fixtures, with reduced covers already enabled,
the following results use `--knapsack-tied-combinations=32` and comparison
tolerance `1e-7 + 1e-8 * max(abs(gains))`:

| Additional mode | Stronger / equal / weaker vs previous | Weaker vs default | Serial sample separation time |
|---|---:|---:|---:|
| None | — | 13 | 19.078 s |
| Equal variable bounds | 2 / 2,614 / 1 | 12 | 19.576 s |
| Tied combinations | 25 / 2,592 / 0 | 13 | 37.610 s |
| Both | 27 / 2,589 / 1 | 12 | 38.029 s |

Default took 0.223 s on the same interleaved 24-fixture sample (minimum of two
per fixture); sample timings are not population-wide estimates. The one weaker
case, `atlanta-ip` call 6, retained all 99 baseline cuts and added two, yet its
resolved gain fell from 0.00075862 to 0.00071672. Its cause is not established.
With both options, 26,881 of 77,203 cut occurrences were checked against
feasible references; 103,265,971 tied combinations were attempted across the
corpus, so this quality-oriented setting is expensive. `neos-873061` call 1
recovers both the default bound and the previously missing five-variable cut.
Benchmark logs and the frozen replay binary are in
`knapsackFixtures/equal-tied-20261127/`.

#### Search and default-separator study

The default separator first filters for nearly tight rows. It tries a greedy
cover, pseudo John--Ellis and reduced-row John--Ellis covers, then an exact
Horowitz--Sahni branch-and-bound search for rows of at most 20 entries or an
LP-relaxation-based search for larger rows. Its sequence-independent lifting
is Gu--Nemhauser--Savelsbergh; it also uses sequential up/down lifting. It does
not implement Souli--Letchford lifting.

The following four configurations were replayed on all 2,617 verified calls.
The times are sums of the faster of two interleaved serial runs on a
non-random 26-fixture sample (the previous 24 plus `p0548` and
`neos-873061`); they are not corpus-wide estimates.

| Configuration | Stronger / equal / weaker vs default | Sample separation time |
|---|---:|---:|
| Default | 0 / 2,617 / 0 | 0.284 s |
| Experimental all searches, equal bounds, 32 tied combinations | 272 / 2,333 / 12 | 38.382 s |
| Default + ratio-greedy/Souli experimental separator | 130 / 2,485 / 2 | 0.957 s |
| Default + all-cover/Souli experimental separator | 238 / 2,375 / 4 | 2.332 s |
| Default + tight-row-filtered full experimental separator | 251 / 2,364 / 2 | 11.108 s |
| Default with Souli on greedy/exact/LP covers (prototype) | 1 / 2,616 / 0 | 0.293 s |

The last two timings use a separate serial sweep (whose default total was
0.290 s). The native Souli prototype is a research-only shadow build: its
numerical margin does not reconstruct the full rounding history of the
default's variable-bound substitutions. It does not apply Souli to the
John--Ellis up/down covers. Its sole stronger call,
`radiationm40-10-02` pass 1, lacks a feasible reference, so this is not a
validity proof or a production-ready change. Separately running the
experimental separator also explores different rows and covers; its gains
cannot be attributed solely to the lifting formula.

#### Ratio-cover lifting ablation

On all 2,617 verified fixture calls, a frozen replay ran default cuts plus
the same experimental ratio-greedy/minimal-cover search, changing only
`--knapsack-lift=none`, `gns`, or `souli`. A separate shadow binary tested
the union of Souli and GNS cuts on each cover; its only algorithm change is
limiting `all` to those two methods. Variable bounds, extra covers and
reduced-cover search were off. No experimental cut cap was hit, and all
three methods and the union reported exactly the same cover count per call
(11,948,774 in total). The GNS implementation skipped 332 covers on its
conservative numerical checks; the affected covers are not emitted as basic
cuts by that variant.

| Variant | Stronger / equal / weaker vs default | Cuts / reference-checked cuts | Sample separation time |
|---|---:|---:|---:|
| Default | 0 / 2,617 / 0 | 19,814 / 11,488 | 0.289 s |
| Default + ratio, no lifting | 106 / 2,505 / 6 | 25,723 / 15,386 | 0.908 s |
| Default + ratio/GNS | 129 / 2,486 / 2 | 25,671 / 15,259 | 1.005 s |
| Default + ratio/Souli | 130 / 2,485 / 2 | 25,382 / 15,185 | 0.953 s |
| Default + ratio/Souli and GNS | 130 / 2,485 / 2 | 25,925 / 15,338 | 1.060 s |

Paired against ratio/GNS, ratio/Souli was stronger on 24 calls, equal on
2,590 and weaker on three; eight of the stronger calls had checked feasible
references. The **union** was stronger than ratio/GNS on 25 calls across 13
instances, equal on 2,592 and weaker on none. Eight stronger calls across four
instances had checked references. Against ratio/Souli, the union was stronger
on four calls, equal on 2,613 and weaker on none. "Equal" uses
`1e-7 + 1e-8 * max(abs(gains))`; the counts are calls, not independent
instances or full solves.

On reference-checked `binkar10_1` call 6, GNS improved the LP bound by
0.14439 versus 0.21733 with Souli or the union. On reference-checked
`dws008-01` call 2, those gains were 0.28239, 0.31236 and 0.31236. In the
latter, a Souli cut `x0 + x28 + x117 + x118 <= 1` is stronger than the
GNS cut with coefficients approximately 0.777, 0.827, 1, 1 and the same rhs.
The union preserved both individual cut pools in four audited
reference-checked examples. The largest observed gains were on
`physiciansched3-3`, which has no checked reference.

Times are sums of the faster of two interleaved serial runs on the same
non-random 26-call sample, not end-to-end solver times or corpus estimates.
The union took approximately 5.5% more separation time than GNS on that
sample. Both two weaker results versus default were `atlanta-ip` calls;
combined pools can produce numerically different reoptimized bounds even
when they retain all default cuts, as noted below. The reference checks are
not proofs of cut validity. These experiments support investigating the union,
not replacing the default lifting or enabling the prototype in CBC.
Configurations, binary/source hashes, complete logs, paired results,
timings and the union-pool audit are in
`knapsackFixtures/ratio-lifting-ablation-20261127/` and
`knapsackFixtures/ratio-lifting-union-20261127/`.

#### Ratio-ordering speedup

Separator-only Callgrind profiles of four hard calls on ARM64 showed that
software `long double` multiplication alone accounted for 22--37% of
experimental separator instructions; subtraction and conversion were also
significant. These are instruction counts, not wall-time shares. The profiles
exclude the default separator.

The experimental ratio comparator now avoids extended-precision arithmetic
for two exact cases: both literal values are zero or one, and (where the
`long double` exponent range guarantees a normal product) one value is one.
Values are clamped to [0,1] and weights are finite and positive before
sorting. Other comparisons retain the original arithmetic and tie-break.
This changes neither capacity margins nor lifting, and does not enable the
experimental separator in CBC.

The union shadow build described above was rebuilt with and without this
change using identical compiler and linker flags. Three interleaved serial
repeats of the same non-random 26-call sample yielded:

| Separation time, summed across calls (mean of 3 runs) | Before | After |
|---|---:|---:|
| Default pass | 0.293 s | 0.293 s |
| Experimental ratio/Souli/GNS pass | 0.779 s | 0.614 s |
| Combined | 1.072 s | 0.907 s |

This is a 21% reduction for the experimental pass and 15% for the
combination, which still costs about 3.1 times the default pass. For example,
experimental time fell from 80.8 to 59.4 ms on `uccase9`, and from 68.0
to 55.0 ms on `neos-5195221-niemur`. Individual small timings can be noisy;
these are selected replay calls, not end-to-end solver speed.

Across all 2,617 verified fixture calls, baseline and optimized shadow
replays produced exactly identical ordered cut dumps, counters and resolved
bounds; 1,588 calls had reference checks. An additional comparator
differential test matched two million random input pairs and 14,400 edge
pairs across four rounding modes. The existing exhaustive/randomized
experimental separator tests and fixture-backed knapsack replay test passed.
The broader replay self-test has six unrelated failures: five use an
ambiguous `minDrop` parameter and one expects an outdated patience default;
both conditions also occur in the frozen pre-change replay.

Profiles, binaries, source snapshots, comparison scripts, corpus results,
serial timings and hashes are in `knapsackFixtures/ratio-speed-20261127/`.

#### Predicting unproductive ratio-cover work

An instrumented Souli/GNS union shadow replay recorded **23,874,822 prepared
row sides** from the 2,617 verified calls (330 instances). Before searching
each side it recorded literal counts, fractional-value and weight summaries,
normalized slack/capacity, and complement counts; afterward it recorded
covers and cuts actually inserted into the collector. Call features included
dimensions, pass, fractional binary counts and the default separator's cut
count. Feature collection reproduced the frozen ordered cut pools and bounds
for every call. Row features are available only **after normalization**;
their collection and processing are not free.

Trees used at most three features. Ten-fold validation kept every call from
an instance in the same fold: the existing MIPLIB partitions were used for
314 instances and the other 16 were assigned deterministically to balance
folds. Training sampled at most 250 negative row sides per call, retained
all positive sides and used inverse sampling weights. Feature selection for
the three-feature tree was performed separately within each training fold.
The reported counts below are pooled held-out predictions, not wall-time
savings; the corpus and hyperparameter comparisons are exploratory.

| Held-out gate | Skipped work | Missed extra cuts | Calls with missed cuts |
|---|---:|---:|---:|
| Row tree, depth 2, penalty 1,000 | 22,985,480 / 23,874,822 sides | 328 / 6,111 | 82 |
| Row tree, depth 2, penalty 10,000 | 22,702,769 / 23,874,822 sides | 294 / 6,111 | 60 |
| Row tree, depth 3, at most 3 features | 22,850,440 / 23,874,822 sides | 294 / 6,111 | 60 |
| Whole-call tree, penalty 5 | 1,974 / 2,617 calls | 406 / 6,111 | 58 |
| Whole-call tree, penalty 100 | 441 / 2,617 calls | 35 / 6,111 | 12 |

The latter whole-call tree skipped five calls that were stronger than
default. A counterfactual replay of the depth-2, penalty-10,000 row tree
produced weaker bounds than the ungated union on 25 calls; only 108 calls
remained stronger than default, versus 130 without the gate. For example,
`unitcal_7` call 1's gain fell from 21,572.1 to 2,883.7. Thus these
learned rules are **not lossless and are not enabled**. Counterfactual
replay uses precomputed out-of-fold row masks; it measures bound effects,
not the runtime cost of computing features or making predictions.

As simple retrospective checks, 82 calls had no fractional binary variables
at tolerance `1e-6` and none produced an extra cut, but this is not a
general guarantee. Zero default cuts is not a safe whole-call gate: 59 of
1,980 such calls still produced extra cuts. Nor is testing only clamped
literal values: three exactly integral-looking row sides produced cuts.
Their original LP values were respectively `-1.93e-5`, `-1.08e-5` and
`1.00002`, which normalization clamped to binary bounds.

An isolated, more conservative row prototype checks that each **original**
binary value is exactly 0 or 1 and that an upward-rounded sum of the active
literal weights does not exceed the relaxed capacity. For a valid cut this
is a feasible integral knapsack assignment and cannot be cut off. It skipped
12,904,505 row sides and 6,014,576 cover searches; all 2,617 calls retained
identical ordered cut pools and resolved bounds, including the three
out-of-bounds exceptions. On the non-random 26-call serial sample, three
interleaved matched-build runs averaged 0.613 to 0.542 s for the
experimental pass and 0.906 to 0.833 s combined. `neos-5195221-niemur`
improved from 55.4 to 44.7 ms. The full-variant experimental validity
suite also passed with this shadow guard. This is a promising **prototype**,
not a proof of numerical behavior on all inputs and not a production change.
It still performs row normalization and does not skip the entire separator.

Feature traces, fold models, held-out masks and replays, scripts, hashes and
matched serial timings are in `knapsackFixtures/row-gating-20261127/`.

#### Integrated exact-integral guard and remaining overhead

The experimental separator now exposes `setSkipIntegralPoints(bool)`, off by
default; replay enables it with `--knapsack-skip-integral` (requires
`--knapsack-bench --knapsack-experimental`). It checks the original binary
values for exact 0/1 and uses an upward-rounded active-weight sum against
the relaxed capacity. For a valid cut, a feasible integral assignment cannot
be separated. This does not prove identical floating-point behavior on every
input, and the guard remains opt-in; normal CBC is unchanged.

The integrated guard was compared off/on on all 2,617 fixture calls using a
shadow build whose `all` lifting means Souli plus GNS, not the full five
variants. Ordered cuts, resolved bounds and stable counters matched; 1,588
calls checked a reference. It skipped 12,904,505 sides and 6,014,576 cover
searches. The guard-off results also matched the frozen prior baseline.
Focused and randomized Cgl tests cover all lifting modes and boundary cases;
the real replay binary additionally matched off/on for six calls each with
Souli, GNS and the full `all` lifting. Search-work counters can change.

Three interleaved repetitions of the selected 26 calls, using the integrated
Souli/GNS shadow build, gave the following mean sums:

| Separation time | Guard off | Guard on |
|---|---:|---:|
| Experimental pass | 0.610 s | 0.540 s |
| Default plus experimental | 0.904 s | 0.830 s |

This is about 11% less experimental time and 8% less combined time in this
non-random replay sample, not a full-solver speedup. `neos-5195221-niemur`
fell from 54.1 to 44.9 ms; `supportcase42` remained at 42.9 ms.

For pass 1 of `neos-873061`, 87,512 of 87,610 successfully prepared sides
were skipped; the remaining sides produced no experimental cuts, while the
default produced two. For `supportcase42`, none of 20,490 finite sides
prepared: 16,384 had an unbounded contribution and 4,106 had no binary
terms. Separator-only ARM64 Callgrind profiles recorded 322.8M and 332.5M
instructions respectively; the software quad-precision multiply routine
accounted for 33.9% and 45.0% of instructions, and the addition routine
for 11.9% in both. These are exclusive instruction counts, not time shares.
`rowMargin()` performs extended-precision arithmetic before `processRow()`
can reject sides; earlier safe rejection may help, but needs careful
validation for bound substitution, fixed and unbounded columns, signs and
numerical margins. No such shortcut has been enabled.

Integrated corpus results, serial records, profiling logs, source snapshots
and scripts are in `knapsackFixtures/integral-integrated-20261127/`.

#### Deferring the row margin until after normalization

The experimental separator now calls `CoinKnapsackRow::processRow()` before
calculating `rowMargin()`, and calculates the same margin only if the
normalized side is bounded and has binary terms. No new rejection rule or
margin approximation is used; this also applies to variable-bound
substitution variants. A finite separator time limit can still change which
rows are reached because the separator runs faster.

On the same non-random 26-call sample, with the integral guard enabled,
three interleaved runs of the matched Souli/GNS shadow builds averaged:

| Separation time | Before | After |
|---|---:|---:|
| Experimental pass | 0.542 s | 0.464 s |
| Default plus experimental | 0.836 s | 0.759 s |
| `supportcase42`, experimental | 42.9 ms | 1.79 ms |
| `app1-2`, experimental | 39.5 ms | 20.0 ms |
| `neos-873061`, experimental | 41.7 ms | 35.6 ms |

These are serial fixture measurements, not end-to-end solver speedups.
Across all 2,617 fixture calls, with the guard both off and on, the
Souli/GNS shadow build matched the frozen baseline's ordered cut digests,
bounds and non-timing counters; 1,588 calls had reference checks. Three
fixtures additionally matched using the real five-variant `all` lifting
with guard off/on and with no, ordinary, and equally tight variable-bound
substitution. The experimental Cgl test suite and fixture-backed replay
test passed. Time-limited runs and numerical behavior outside the tested
inputs are not covered by this corpus comparison.

Scripts, result records, binaries and source snapshots are in
`knapsackFixtures/margin-defer-20261127/`.

#### Remaining hard calls and Atlanta numerical sensitivity

After both speedups, separator-only ARM64 Callgrind profiles with the
integral guard enabled identified the following work. Phase counts come
from separately instrumented builds: sorting is the ratio sort, and lifting
counts cover only the corresponding Souli or GNS block. They are instruction
counts, not elapsed-time shares; the remaining work includes normalization,
cover construction and cut handling.

| Fixture call | Full experimental instructions | Sort | Souli | GNS | Extra cuts |
|---|---:|---:|---:|---:|---:|
| `uccase9` pass 10 | 374.1M | 129.6M | 28.9M | 39.1M | 8 |
| `neos-5195221-niemur` pass 7 | 344.8M | 58.0M | 20.0M | 45.8M | 0 |
| `physiciansched3-3` pass 3 | 317.9M | 64.7M | 37.9M | 78.0M | 31 |

`neos-5195221-niemur` still searches 9,864 covers despite producing no
extra cuts; `uccase9` and `physiciansched3-3` demonstrate that skipping
similar work indiscriminately would lose cuts. Software extended-precision
multiplication remains prominent. The phase-instrumented builds matched
non-timing replay fields and resolved bounds, but are not timing builds.

The two `atlanta-ip` calls that were weaker than default retained **every
default cut in order**, with 29 and 6 extra cuts respectively. An isolated
replay changed both Clp primal and dual tolerances *after cut generation*,
so the compared cut pools remained identical:

| Pass | Tolerance | Default objective | Combined objective |
|---|---:|---:|---:|
| 7 | default (`1e-6`) | 81.377664688 | 81.377640689 |
| 7 | `1e-10` | 81.377745168 | 81.377746064 |
| 9 | default (`1e-6`) | 81.382342382 | 81.382338000 |
| 9 | `1e-10` | 81.382325783 | 81.382325928 |

Both comparisons reverse at tighter tolerances. At default tolerance, a
long-double recomputation found maximum original-row violations up to
`5.57e-4`/`1.84e-3` and column-bound violations up to
`1.95e-4`/`1.78e-4` for pass 7 (default/combined); Clp's own infeasibility
counters reported zero. This strongly suggests tolerance/scaling effects,
but the tighter results are not exact LP certificates and do not establish
general cut validity. The captured starting LP objective also changes on
reoptimization, so tiny reported bound gains should not be overinterpreted.

For an initial full-solve check, a separate shadow CBC wraps the normal
knapsack generator and runs the experimental ratio/Souli/GNS union on the
same point **at the root only**, with the exact-integral guard on. Its
control uses the identical binary with the shadow disabled; the installed
CBC and defaults are unchanged. Across the full 508-instance
`mip-sanity-data` suite both runs passed validation with no failures or
overtimes. Confirmed optimal counts were 402 and 403; five previously
optimal instances were no longer proved, and six others became optimal.
`compare-results` reported 11 wider gaps and 27 narrower gaps. These are
single, heavily parallel runs, not evidence that the extra cuts caused
every difference. Its average gap is not meaningful here: near-zero
objectives produced enormous percentages.

A preliminary 30-second PDI screen used the six selected MIPLIB instances,
two seeds and two interleaved controls per seed, with serial CBC threads
and saved solutions checked by `cbc_validate_sol`. Mean PDI was 1.3420 /
1.3423 / 1.3420 for control / shadow / control at seed 1 and 1.3430 /
1.3434 / 1.3430 at seed 2. The CSV reported four instances without an
incumbent within the 30-second PDI horizon; on `uccase9` the CSV recorded
an incumbent just after it. Some hard instances had not yet reached useful root knapsack
separation, so this screen is inconclusive, not a basis for enabling the
shadow. Reference objective checks were available for `atlanta-ip` and
`p0548`; validation of a stopped run without a solution does not prove
feasibility or correctness.

A repeated 120-second screen used the same six instances, two seeds and
control/shadow/control order. The progress-CSV mean PDI was 1.1919 /
1.1930 / 1.1921 for seed 1 and 1.0878 / 1.0862 / 1.0919 for seed 2.
There was one optimum in every arm; the CSV reported three instances
without an incumbent by the horizon for seed 1 and two for seed 2. All 36
saved solutions passed validation, including stopped runs with no integer
solution (for which feasibility is not checked).

**These PDI values are not reliable measurements of incumbent timing.**
For example, the seed-1 shadow `atlanta-ip` log reports a feasibility-pump
solution at 69.0 seconds, but its progress CSV reports that incumbent only
at 120.026 seconds, after the analysis horizon. Its saved solution is
feasible, yet the CSV-based analysis assigns it PDI 2 and counts it as
having no incumbent at the horizon. Other heuristic events may likewise
be delayed. Also, the shadow runs for `atlanta-ip` and `physiciansched3-3`
never reached a knapsack cut summary within 120 seconds; the other four
instances did. On `uccase9` seed 2 the variation between the two controls
(+0.0147 PDI) exceeded the observed shadow-versus-first-control difference
(-0.0049). This small, noisy screen does not establish an end-to-end win,
and timely heuristic progress reporting needs investigation before using
these CSVs to judge PDI.

The same root-only union is now available in the ordinary CBC build as
`-knapsackExtraCuts on` (default `off`). It augments the existing knapsack
generator, follows `-knapsackCuts` scheduling, and does not run when that
generator is off. Cgl must provide the experimental separator; otherwise
requesting this option reports an error. On 26 selected call fixtures, the
integrated `SouliAndGns` lifting mode matched the shadow's ordered cuts and
non-timing results. On `p0548`, the original default and new default each
generated 98 knapsack cuts; the opt-in and shadow each generated 124.
These checks do not establish general cut validity or an end-to-end win.

#### Souli as a replacement for default lifting

A separate, session-only shadow build replaced the default's independent
lifting on its own greedy/exact/LP covers with Souli. A second variant also
replaced both John--Ellis up/down paths: it joined the reduced cover with the
at-one variables, minimized that full cover, and applied Souli. This is a
specific full-cover approximation, **not** Souli combined with sequential
down-lifting. The independent variant kept the original up/down cuts. The
prototype follows the default's unconditional insertion for independent cuts;
up/down candidates must be violated. Unlike the default, the replacement
does not abort the row after an independent lifting failure. Its numerical
margin does not account for the full variable-bound substitution history.
None of these variants is production code.

All three matched binaries ran on the same 2,617 verified fixture calls;
the freshly linked control matched the earlier default bounds on all calls
at the comparison tolerance. The serial timing is the sum of the faster of
two interleaved runs on the same non-random 26-fixture sample.

| Variant | Stronger / equal / weaker vs default | Cuts / reference-checked cuts | Sample separation time |
|---|---:|---:|---:|
| Default | 0 / 2,617 / 0 | 19,814 / 11,488 | 0.285 s |
| Replace independent lifting | 1 / 2,611 / 5 | 19,131 / 10,915 | 0.294 s |
| Replace independent and up/down lifting | 11 / 2,581 / 25 | 18,368 / 10,606 | 0.286 s |

Equal bounds do not imply equal cut pools or identical behavior in a full
solve. Comparison tolerance is `1e-7 + 1e-8 * max(abs(gains))`. Parallel
quality-run timings are not performance measurements, and the sample is too
small to establish a general speed difference.

The independent-only losses have different causes:

- On `physiciansched3-3` call 1, default GNS produced four cuts with fractional
  coefficients (e.g. 0.5 or 2/3) that this integer-coefficient Souli prototype
  did not reproduce. For row 8524, the GNS cut contains additional nonnegative
  binary terms with coefficient 0.5, so it dominates the prototype's cut on
  the binary domain. Full-pool gain fell from 5,524.98 to 5,316.44. This call
  lacks a checked feasible reference.
- On reference-checked `beasleyC3` call 10, row 1468's cover weight was
  0.2379382518 against capacity 0.2379367509. The prototype's conservative
  relaxed capacity was 0.2379467509, so it skipped the cover; default emitted
  a cut. That cut alone improved the bound by 0.45959. This does not justify
  dropping the margin: the rounding history still needs to be established.

For `p0548` call 4, the all-replacement prototype missed two reduced-cover
up/down cuts (rows 169 and 180); default's row 180 cut alone improved the
bound by 0.31153, while the full-cover Souli candidate was not violated.
Full-pool gain fell from 1.19586 to 0.20480. This call has no checked
reference. On reference-checked `binkar10_1` call 4, default's row 829
up/down cut was also missed; its full-pool gain fell from 0.94285 to 0.94039.
These cases rule out this simple replacement, not every possible hybrid of
Souli and sequential down-lifting.

The prototype's independent and reconstructed full-cover cuts passed exhaustive
assignment checks on 1,000 random small binary rows (1,302 emitted cuts,
including 302 from the reconstructed up/down path). Reference checks and
small-row enumeration are not a general validity proof, especially for
variable-bound substitutions. The 7,851-run campaign, source, binaries,
job log, reference-checked results, serial timings, diagnostics and hashes are
in `knapsackFixtures/souli-replacement-20261127/`.

Combined pools do not guarantee identical reoptimized bounds numerically.
In three audited `atlanta-ip` calls and `co-100` pass 7, all default cuts
were present in the combined pool despite the observed lower gain; the
cause is not established. The `co-100` fixture has no feasible reference.
For all-cover/Souli, 20,283 of 32,176 cut occurrences were checked against
feasible references. No configuration reached its 10,000-cut cap.

The same sample compared greedy, dense and sparse DP at scales 0, 4 and 8,
and bounded depth-first and best-first cover-search prototypes. With a 2,000
state/node budget and otherwise identical up/down lifting, sparse DP,
depth-first and best-first took 2.962, 5.838 and 9.589 seconds respectively;
their counts weaker than default were 3, 1 and 1. At a 10,000 budget, they
took 3.152, 9.585 and 24.757 seconds, with 2, 1 and 1 weaker calls. Both
tree searches often exhausted their budgets; they are not claimed exact in
those cases. Each matched exhaustive optima on 1,000 small random rows when
not budget-limited. These prototype results do not establish superiority on
the corpus.

Separator-only Callgrind profiles of `net12`, `mc11` and
`neos-4387871-tavua` counted 48.5M, 44.3M and 42.9M instructions for default,
versus 3,744.7M, 883.0M and 1,502.9M for the full experimental configuration.
These are instruction counts, not time measurements. Repeated lifting and
ARM64 software `long double` operations are prominent; for example, `mc11`
attributes 34.5% of self instructions to `ldexpl`. On `uccase9` pass 10,
the full mode made 113,071 tied attempts and 9,115,542 lifting-budget
fallbacks to emit 83 cuts. A conservative faster ratio-comparison prototype
matched sampled outputs but did not improve sample runtime and was not
adopted.

Artifacts, configurations, source snapshots, reference checks and cut-pool
audits are in `knapsackFixtures/search-screen-20261127-v3/`,
`search-prototypes-20261127/`, `search-profiles-20261127-v2/` and
`search-quality-20261127-v2/`. Replay does not restore the incoming collector
or conflict graph, so these results do not substitute for solver-level
benchmarks.
On 2,617 collected root-call fixtures, enabling this option over all-cover,
all-lifting adaptive mode improved the resolved LP bound on 120 calls, matched
2,495, and gave a lower bound on two (both by less than `3e-5` in absolute
terms). Of the 26,196 generated cuts, 16,113 were checked against a feasible
reference; the remaining fixtures had no reference. This is a replay result,
not an end-to-end solver benchmark or a proof of cut validity. The separator
still fell short of the default bound on 47 calls. Its pool contained a
numerically equivalent cut for 12,292 of the default separator's 19,814 cut
occurrences; the remainder may be dominated or collectively implied.
On a stratified 24-fixture sample, paired serial separation times summed over
the better of two repeats were 7.278 seconds without substitution and 7.518
seconds with it; this is not a population-wide timing estimate.
Artifacts and the exact comparison tolerances are in
`knapsackFixtures/vub-final-20261126/`.
`--knapsack-lift=none|souli|gns|updown|souli-up|gns-up|all` selects the
basic cover, Souli sequence-independent, GNS fractional, sequential up/down,
or sequential refinement after Souli/GNS; `all` emits separate distinct
candidates, not a sum of inequalities. Applying the sequence-independent
formulas after an arbitrary lifted cut, or mixing their coefficients, is not
implemented: those formulas assume the original cover inequality.
`--knapsack-lift-order=value|weight`
changes the sequential order. Exact lifting subproblems use a conservative
integer relaxation (`--knapsack-lift-scale-bits=N`, default 0) and a per-row-side
DP work limit (`--knapsack-lift-work=N`, default 200000) shared across all
covers and lifting variants on that side. `--knapsack-lift-adaptive-bits=N`
optionally chooses the highest exponent up to N (at least the base exponent)
that fits both the remaining work and a per-subproblem share of the total
budget. It is a budget heuristic, not a test of whether a coefficient improves;
`adaptiveRefinements` counts selected higher-precision subproblems.
`--knapsack-at-one=tolerant|exact|both` controls the up/down partition:
the default treats literal LP values within primal tolerance of one as at one;
exact requires the clamped value to equal one; both tries the two partitions
as separate deduplicated cuts. It affects up/down lifting, not sequential
refinement of Souli or GNS. A fractional-knapsack
dual upper bound is used when exact DP cannot be used; reported budget,
fractional-coefficient and overflow fallback counters distinguish why.
The DP limit does not bound the cost of the fractional fallback sorts.
`gnsSkips` and `liftNumericalSkips` count candidates skipped for numerical
or applicability concerns. GNS is skipped for nonminimal or ambiguous covers.
For comparable scope, set `--knapsack-max` explicitly for both generators;
their defaults differ. Time repeated runs serially and compare bound
improvements, not cut counts. The experimental separator and its numerical
validity safeguards require further validation before production use.
`--knapsack-combined --knapsack-experimental` runs the default generator first,
then the experimental generator against the same unchanged LP point and cut
collector. Experimental duplicates of existing cuts are suppressed, and its
limits apply only to new cuts. Both batches are reference-checked before
applying the combined collector. `defaultRowCuts`, `defaultColCuts`,
`experimentalRowCuts`, `defaultSeconds` and `experimentalSeconds` report
the components; resolving once reports their combined bound.

In a two-repeat serial screen of 15 reference-bearing call fixtures, with
`--knapsack-max=50`, only the three `binkar10_1` calls had nonzero bound
improvements. Representative improvements (one repeat; the other agreed to
numerical precision) were:

| Mode | Call 1 | Call 2 | Call 3 | Sum of separation time across 15 calls, mean |
|---|---:|---:|---:|---:|
| Default | 8.769 | 9.243 | 0.593 | 0.050 s |
| Ratio cover, all liftings | 7.810 | 13.058 | 0.711 | 0.961 s |
| All covers, all liftings | 8.759 | 13.392 | 1.044 | 1.221 s |
| All covers, all liftings, adaptive max 6 | 8.759 | 14.071 | 1.090 | 1.836 s |
| Previous mode, both at-one partitions | 8.759 | 14.071 | 1.090 | 2.177 s |
| Default plus previous mode | 8.769 | 14.071 | 1.090 | 2.288 s |

Every cut was checked against its feasible fixture reference. The screen is
small and replay-derived, and does not establish a general solver improvement;
the additional lifting and fallback work is notably more expensive, including
on calls which did not improve the LP. Timing varies with machine load.
The experimental separator is not enabled in the normal solver. A separate
no-Nauty full-suite run passed 508/508 with 401 optimal solves, matching its
no-Nauty baseline's status and optimal counts. `compare-results` nevertheless
reported seven wider gaps and six narrower gaps, largely on limited runs; this
is not a clean performance result. For `markshare2`, the reported extreme
relative gap comes from a bound near zero (`-1.81899e-12` versus `0` in the
baseline). The other differences are not established to be noise.

#### Separator profiling before optimization (ARM64)

A serial three-repeat sweep of the same 15 reference-checked calls compared
individual cover and lifting strategies. Times below are sums of the
per-fixture median separation times, not solver times:

| Configuration | Separation time | binkar gains, calls 1 / 2 / 3 |
|---|---:|---|
| Default generator | 0.050 s | 8.769 / 9.243 / 0.593 |
| Dense DP cover + Souli | 0.105 s | 7.778 / 8.649 / 1.011 |
| Sparse DP cover + Souli | 0.170 s | 7.778 / 8.649 / 1.011 |
| All covers + Souli | 0.316 s | 8.759 / 8.649 / 1.011 |
| All covers + all liftings, fixed scale | 1.220 s | 8.759 / 13.392 / 1.044 |
| All covers + all liftings, adaptive max 6 | 1.830 s | 8.759 / 14.071 / 1.090 |
| Previous configuration + both partitions | 2.179 s | 8.759 / 14.071 / 1.090 |
| All covers + all liftings, work limit 1 | 2.131 s | 8.759 / 14.071 / 1.090 |

`--knapsack-lift-work=1` is slower than the 200000-work fixed-scale mode
here: exhausting the exact DP budget increases the number of fractional
fallback sorts, which the budget does not limit. The equal gains for dense
and sparse DP are observed only on these fixtures; neither cut-set identity
nor general superiority follows.

A separate timing-instrumented shadow build, checked against the normal replay
for matching counts, reference checks and resolved bounds, attributes
approximately 87% of `air04` call 1's adaptive/both time to lifting
subproblems, of which 65% of total time is inside fractional fallback.
No cut was emitted on that call. On binkar call 2 those figures are roughly
64% and 39%; cover search costs roughly 14%, including sparse DP at 8%.
These nested timings are not additive, and instrumentation and scheduling
noise are material on the short binkar run.

Callgrind self-instruction counts for those two separator-only calls attribute
39% and 27%, respectively, to `__multf3`, the software implementation of
128-bit `long double` multiplication on this ARM64 build. Instruction counts
are not wall-time shares; architecture matters. The profiler's inclusive
call costs were inconsistent and were not used.

Promising follow-ups are to reuse or incrementally maintain fractional-fallback
ordering, reduce unnecessary long-double comparisons without weakening the
conservative bound, precheck violation before constructing a packed cut, and
avoid redundant cover searches where a sound equivalence test exists. Any
budget- or productivity-based pruning is a change in separation behavior and
must be benchmarked for bound quality. Preserve directed-rounding safeguards
and validate every proposed change against cuts, references and full regression
tests; no speedup is established by profiling alone.

#### Output-preserving optimizations

The sparse cover DP now merges sorted state vectors rather than copying and
updating a tree. Nonviolated candidates are screened before allocating their
packed cuts, with borderline cases checked by the original Osi violation
routine. Fractional lifting reuses the ratio order between subproblems only
when the platform's `long double` can represent all finite `double` cross
products exactly; otherwise it retains the original full sort. The
conservative dual arithmetic is unchanged.

A paired serial comparison on the same 15 reference-bearing calls used three
repeats and sums the minimum separation time per fixture. Each pair checked
identical textual cut dumps, relevant counters and resolved LP bounds, and
validated all cuts against the reference:

| Configuration | Before | After | Speedup |
|---|---:|---:|---:|
| Sparse cover + Souli | 0.169 s | 0.091 s | 1.85× |
| All covers + all liftings, fixed scale | 1.213 s | 0.770 s | 1.57× |
| All covers + all liftings, work limit 1 | 2.126 s | 0.959 s | 2.22× |
| Adaptive max 6 + both partitions | 2.173 s | 1.272 s | 1.71× |
| Default + adaptive/both | 2.221 s | 1.320 s | 1.68× |

This is a small ARM64 replay screen, not an end-to-end solver speedup. It
includes many calls with no emitted cuts, and the original default generator
took about 0.050 s across the same 15 calls. A separate 4,000-case randomized
differential test also produced identical cut dumps and statistics.

After those optimizations, a separator-only instruction profile still showed
substantial work in lifting DP. The DP now checks whether the sum of its
nonnegative integral profits fits in `int` once per subproblem; when it does,
individual states cannot overflow, so the inner-loop check is unnecessary.
Otherwise the original checked updates and fractional fallback remain in use.
Each row side also prepares its literals once, rather than repeating the same
normalization for every cover method.

On the same 15 ARM64 calls, a serial paired comparison with three repeats
checked identical cut dumps, counters, bounds and feasible references. Times
are sums of per-fixture medians:

| Configuration | Before | After | Speedup |
|---|---:|---:|---:|
| All covers, no lifting | 0.221 s | 0.210 s | 1.06x |
| Sparse cover + Souli | 0.091 s | 0.091 s | 1.00x |
| All covers + all liftings, fixed scale | 0.770 s | 0.730 s | 1.06x |
| Adaptive max 6 + both partitions | 1.278 s | 1.110 s | 1.15x |
| Default + adaptive/both | 1.324 s | 1.169 s | 1.13x |

These are isolated call timings, not solver-level improvements; the
experimental separator remains disabled in normal CBC.

For a cut-by-cut comparison, capture a root fixture from a solve started with
`-debugCuts <reference.sol>`, then capture Knapsack calls from that root replay.
The `.debugsol` sidecars carry the remapped reference in fixture-column order.
The benchmark checks the complete reference against fixture bounds,
integrality and rows, then checks every generated row and column cut against
it, with absolute tolerance `1e-4`. `--knapsack-require-reference` fails if the
sidecar is missing; the benchmark reports `referenceChecked=0` when it is not
checked. A feasible reference is not a proof of cut validity or optimality.

```sh
python3 Cbc/test/knapsack-cut-audit.py /path/to/instance.knp-call-p0002-n0002.mps.gz \
  --lifts souli gns updown souli-up gns-up all --output /path/to/new-audit.json
```

The audit compares each default row cut with the five cover methods; `--lifts`
crosses them with selected lifting methods and both sequential orders,
both for the whole call and on its source row. It replays row subsets to find
sources and fails if a default cut cannot be attributed, if column cuts need
attribution, or if the reference fails validation. Equality means matching
one-sided inequalities up to positive scaling within `1e-8`; a distinct cut
may still dominate, or be implied by, another. This is not a dominance test.
`--knapsack-rows=FIRST:END` and `--knapsack-dump-cuts` expose the underlying
diagnostics. Restricting the experimental generator deletes other rows in a
solver copy, so these runs are for attribution, not timing. The default row
subset replay uses `setTestedRowIndices`; the current build has its optional
GUB clique code disabled. Collector contents, generator state and conflict
graphs remain subject to the call-fixture limitations above.

For exact default-generator branch attribution, build a **separate** replay
against Cgl compiled with `CGL_KNAPSACK_AUDIT_TRACE`, then pass its path as
`--trace-replay`. The audit checks that its cuts match the normal replay and
that each traced row agrees with subset replay. Restore the ordinary Cgl/Cbc
build after making that diagnostic binary; do not time the trace build.

On 15 reference-bearing call fixtures from five models, an attribution screen
using an inherited Nauty-enabled build at `--knapsack-max=50` found 44
default cuts (all on three binkar10_1 calls). Across five cover strategies,
both sequential orders and all lifting
choices including the basic cover, 22 of those cuts matched exactly on their
source rows, versus 18 with the previous Souli-only screen. Two new matches
were basic covers and two were sequential up/down cuts. The remaining 22
include seven fractional independent-lifting cuts and 15 up/down cuts;
different inequalities are not necessarily weaker. These fixtures do not
isolate whether remaining differences come from cover selection or lifting:
the default tries several cover constructions, including exact real-weight
cover search, while each experimental configuration selects one cover and
its DP uses integerized weights. All 44 traced cuts used the ordinary row
sides, not the default generator's variable-bound substitution attempts.
All cuts in the screen preserved their checked reference solutions.

An isolated diagnostic replay subsequently traced the selected covers and
forced each missing default cover and, for up/down lifting, its exact
at-one partition and down-lifting order:

- All seven fractional cuts used a cover already selected by at least one
  experimental method. GNS produced the same inequality apart from smaller
  coefficients (maximum coefficient differences `2.1e-6` to `6.2e-5`).
  Disabling the experimental safety margin **only in the diagnostic build**
  reproduced all seven. On the variable box, the default inequalities
  dominate those slightly relaxed candidates; this does not establish that
  removing the margin is numerically safe.
- Of the 15 up/down cuts, six used covers not chosen by the five experimental
  methods. Forcing the cover alone reproduced five with the ordinary
  experimental at-one policy and 4-bit lifting DP. The sixth also has the
  infeasible-conditional difference below.
- Two other cuts used a cover already found, but required the default's
  different partition of near-one LP values into fixed and free literals.
  Another required a tighter lifting subproblem: with the default partition,
  4-bit integerization differed, while 6 bits or conservative real-weight
  enumeration reproduced it.
- The remaining seven also differed in an intentional lifting choice. When
  an up-lifted item cannot fit with the fixed-at-one items, default sets its
  coefficient to zero; the experimental method assigns `rhs+1`, then lifts
  down. A diagnostic counterfactual using the default zero rule, its cover
  and partition, and conservative enumeration reproduced all seven. On the
  variable box, one experimental counterfactual cut dominated the default;
  the other six were incomparable. Reproducing the default is therefore not
  automatically an improvement.

These are classifications of 22 cut *occurrences*, not independent instances.
The forced covers and zero-margin/zero-coefficient counterfactuals were used
only in an isolated replay, not added to the generator. Reference checks are
not a proof of validity, and no safety margin should be removed based on this
screen.

In a serial two-repeat screen with Nauty disabled, the same full-call cut
counts and bounds were obtained. On the three binkar10_1 calls, ratio/Souli
improved the LP bound by
7.810/8.362/0.572 versus the default's 8.769/9.243/0.593; ratio/all
gave 7.810/13.058/0.711. Across all 15 fixtures, total separation time
averaged over two runs was about 0.113s for ratio/Souli, 0.973s for ratio/all,
and 0.050s for default. These are small serial screens, not general
performance conclusions; no choice is enabled in normal CBC.

Reports, per replay: rows/cols/warm-start iterations/load time, then nodes
explored, proven-optimal/infeasible, best possible bound, best solution value
(if any) and gap, wall time for the branch-and-bound call, and (if
`--data-dir`'s `bks.tsv` has an entry) the best-known objective for comparison.

### Root-cut budget screening

`mip-root-replay` and the production CLI now share
`resolveRootCutSettings()` for `passCuts`, `minDrop`, the
`cutPassSmall/Medium/Large` tiers and `sizeSmallRows/Cols/sizeLargeCols`
thresholds. These settings can be overridden through `--param=NAME=VALUE`,
including the numeric parameters' `auto` value. `--pass-cuts=N` overrides
the resolved pass budget; `--min-drop-scale=X` scales the resolved drop.
Negative pass budgets ignore minimum drop, but other termination conditions
can still end cutting earlier.

`rootCutDropPatience` defaults to 2 (1 restores the previous stopping
behavior); `rootCutFilterScore` and `rootCutFilterScope` default to 1
(global selection; scope 0 restores per-generator filters only). Values
above 1 require that many consecutive rounds below `minDrop` before the
root loop stops for insufficient progress; a round meeting the threshold
resets the counter. Existing progress-history exceptions can still keep
cutting. Empty and zero-LP-iteration rounds also get this retry allowance,
so a temporarily dormant generator can fire again. This setting does not
affect tree nodes, heuristic subproblems, negative pass budgets or
nonpositive `minDrop`; it does not remove pass/time budgets or infeasibility
termination. Use `--param=rootCutDropPatience=3` in replay, or
`-rootCutDropPatience 3` on the CLI. At log level 2, `[root-drop]` records
report each round's improvement, threshold and consecutive-miss counter.

`rootCutFilterScore` selects an experimental score for the generic
per-generator root filter: 0 retains legacy fitness, 1 uses scale-invariant
efficacy (violation divided by coefficient L2 norm), and 2 divides efficacy
by total nonzeros to penalize dense rows. Modes 1/2 keep the per-column
winner contest and greedy parallelism filtering, with deterministic ties.
They retain mandatory, ranged and equality rows and leave original cut
coefficients/metadata unchanged. Tree/subproblem filtering and clique
generators' internal filters remain unchanged. This is not a global
cross-generator selector; compare scores at fixed parallelism and cut-length
limits before changing either mechanism.

Score modes 3/4 use efficacy/sparse efficacy respectively but omit the
best-per-column contest, retaining candidates that may complement the
column winners. Parallelism filtering still applies; at parallelism 1
these modes retain all finite-score candidates. This ablation isolates
the column contest from the score and angular filter.

`rootCutFilterScope` selects the combined-round filter (default 1; full runs on 393 instances: avg cost 50.75 vs 51.44 for the old defaults): 0 retains
per-generator selection, 1 replaces the generic root per-generator filter
with one combined-round filter, and 2 applies both. Global modes require
nonzero `rootCutFilterScore`. The existing eligibility gates and
parallelism threshold apply to the combined candidate batch. Mandatory,
branch, and must-call-again generator cuts are protected, and generator
attribution is compacted with the surviving rows. Generator-internal
clique filters remain unchanged; pool retention/reuse is not altered.
Tree/subproblem selection stays unchanged. `[root-selection]` at log
level 2 reports candidate and retained counts per round, overall and per
generator (`name=kept/candidates`).

Interpreting per-instance losses: replay root bounds are deterministic
(three repeats identical, and `--seed` changes nothing at root), but the
cut loop is chaotic. Moving `cutFilterMaxParallelism` from 0.900 to
0.899/0.901 changes about 40 of ~280 completed roots in both directions,
with 7-8 losses above 1% gap closed and a worst loss of 21.6%. Judge a
selection change against that noise floor, not against zero losses. On
the same screen, scope 1 with efficacy at 0.9 gave 53/14 gains/losses
above 1% gap closed. A tested union of legacy per-generator and global
survivors was worse (36/18 above 1%) and was removed.

`rootCutReusePeriod` defaults to 0, preserving the existing fallback that
rechecks removed root cuts only when generators produce nothing. Positive
k additionally scans that collection on rounds divisible by k while new
cuts are present. Candidates must exceed the existing violation tolerance,
are ranked by violation/L2 norm, deduplicated against the current batch,
and limited by `rootCutReuseMaxCuts` (default 20). These are previously
applied, removed cuts, not rejected candidates; no new persistent pool
is created. Root budgets and tree/subproblem behavior are unchanged.
`[root-reuse]` at log level 2 reports pool, candidate and reactivation counts.

`Cbc/test/root-cut-score-test.cpp` exercises positive-rescaling invariance,
sparsity preference, mandatory/ranged-cut retention and eligibility gates.
It can be built without an autotools regeneration:
`g++ -std=c++11 -I Cbc/src Cbc/test/root-cut-score-test.cpp
Cbc/src/CbcCutPoolFilter.cpp $(pkg-config --cflags --libs osi)
-o /tmp/root-cut-score-test`, then run `/tmp/root-cut-score-test`.
Set `PKG_CONFIG_PATH` to the workspace install prefix's `lib/pkgconfig`.

`zeroHalfRootPeriod` defaults to 0 (unchanged adaptive scheduling).
Positive k tries ZeroHalf on rounds 1, 1+k, 1+2k, replacing its adaptive
backoff with a fixed cadence. Shutdown remains independent: combine
`--param=zeroHalfRootPeriod=4 --param=cutSwitchOff=zeroHalf:0` to retain
it after barren calls. Tree/subproblem scheduling is unchanged. Root
termination may occur before the next scheduled call; cadence does not
force extra rounds. At log level 2, `[root-cadence]` identifies actual calls.
Sweep configurations `zerohalf_k1/k2/k4/k8` compare fixed cadence with
shutdown disabled; `shutdown_zerohalf` retains adaptive backoff with
shutdown disabled, separating these two effects.

For cut-only experiments use `--no-heur --root-only --adaptive-skip`.
The adaptive skip flag is explicit because it remains off by default in
replay (unlike the CLI); `--no-adaptive-skip` disables it for an ablation.
`--root-only` captures the solved LP at the `afterRootCuts` event and stops
before branching, rather than inferring the root bound from the final
search frontier. It emits `[root-settings]`, `[root-pass]`,
`[root-generator]` and `[root-result]` records. A root interrupted by the
time limit is marked `completed=0` and must not enter bound comparisons.
Pass records at the `generatedCuts` event describe the LP *before* applying
that round's cuts, with cumulative separation CPU time; they are not
separate measurements of LP reoptimization wall time.

The first-stage driver compares the baseline with positive and negative
pass caps, minimum-drop scales, adaptive skipping, generator shutdown and
patience 2/3/5. `half_patience3` combines patience 3 with half the baseline
minimum drop, isolating whether accepting smaller gains adds value beyond
tolerating temporary stalls:

```sh
python3 Cbc/test/root-cut-sweep-selftest.py /path/to/rootFixtures
python3 Cbc/test/root-cut-sweep.py \
  --fixture-dir=/path/to/rootFixtures --data-dir=/path/to/instances \
  --out=/path/to/new-experiment --sample=70 --sec=30 --jobs="$(nproc)"
```

The output directory must be new. Each run retains its command settings,
binary hash, raw log and structured result, plus a combined `results.tsv`.
The deterministic sample includes known root regressions and spans the
three size tiers. Supply `--instances=FILE` for a fixed population or
`--sample=0` for all fixtures. Each worker has a configurable address-space
cap (`--memory-gb`, default 2); resource failures remain explicit errors.
Cold starts, incomplete roots and bounds contradicting a finite reference
are reported separately from comparable completed roots.

GNU parallel uses all available cores by default. These timings are only
for screening: confirm finalists with isolated paired runs, then normal
heuristics and full-solve regression comparisons before changing defaults.
The driver does not change production settings.
Use `--base-param=rootCutDropPatience=2` to keep patience 2 fixed for every
configuration, including the baseline. The `cap_double` and `cap_large100`
configurations raise positive tier budgets without changing the negative
small-problem budget; `skip_delay` and `skip_short` test adaptive backoff,
and `shutdown_zerohalf`/`shutdown_lift` disable shutdown for just that
generator. These are experimental controls, not recommended defaults.
Use `--configs=baseline,drop_half,drop_fifth --repeats=3 --jobs=1` with a
fixed `--instances=FILE` for isolated confirmation. Paired timing ratios
then use the median time per configuration/instance, and bound comparisons
use the weakest observed completed bound across repeats. All repeats must
be valid for an instance to enter that paired comparison.

## Workflow for a cut generator / heuristic experiment

1. `./gen-root-fixtures` once (see above) to populate the fixture set.
2. Iterate: `./mip-root-replay <instance> [options]` per instance, or drive a
   sweep script over many instances/strategies the same way
   `compare_benchmarks.py` / `stats_analysis.py` do for full-suite runs --
   each replay costs milliseconds to load plus whatever the strategy under
   test costs, not a full solve.
3. Judge changes the same way `BENCHMARKING-CUT-GENERATORS.md` prescribes:
   bound improvement on reoptimizing (never cut count) for cut generators;
   primal bound / time-to-first-solution for heuristics.

## Fixture collections: quick-sanity vs. hard set

Two distinct instance collections are used for root-fixture experiments, and
picking the right one for the question at hand matters:

- **`mip-sanity-data`** (`Cbc/test/mip-sanity-data`, 500 instances, `bks.tsv`
  schema `instance status objective sense source`): fast, self-contained,
  good for pipeline smoke-testing and quick iteration -- but mostly *easy*
  instances, so heuristic/cut effects that only show up under real
  difficulty (e.g. "can we even find a feasible solution at all?") are
  under-represented. 442/500 produce root fixtures via pass 1 alone (the
  other 58 are expected skips).
- **The "hard set"**, `~/inst/miplib/2017+spp/` (385 real MIPLIB-derived
  instances, `bks.tsv` schema `instance bks` -- note the *different* column
  layout from mip-sanity-data's, see the BKS-lookup note below): this is the
  representative set for judging root/first-16-node dual/primal-bound
  improvements, per the standing direction to focus on hard instances rather
  than quick sanity checks. `gen-root-fixtures` hardcodes its data directory
  layout to `$DATA_DIR/mips`, so point it at a new collection via a
  `mips -> <collection>` symlink wrapper directory (e.g.
  `Cbc/test/.miplib2017spp-datadir/mips -> ~/inst/miplib/2017+spp`) rather
  than modifying the script. Fixtures are stored in a
  `rootFixtures/` subfolder of the collection itself (e.g.
  `~/inst/miplib/2017+spp/rootFixtures/`) so they are naturally reused across
  every future experiment on this set without regenerating.
  Pass 1 (600s/instance) got 257/385; `--pass2` (3h + LP racing) recovered 81
  more (338/385 total); the remaining ~47 are either expected skips (root
  LP/preprocessing solves the problem outright) or 7 true stragglers where
  even the pass-2 budget wasn't enough (root LP/preprocessing itself too
  hard) -- rerun `--pass2` again only if a future need justifies an even
  larger budget for those specific 7.

**BKS schema is not uniform across collections** -- always check
`head -1 bks.tsv` for a new collection before trusting column positions.
`mip-root-replay`'s BKS lookup detects the objective column by header name
(`"bks"` or `"objective"`), falling back to column index 1 only for an
unlabeled 2-column file.

## Methodology for a rigorous strategy-sweep experiment

This is the pattern used for the Feasibility Jump (FJ) tuning experiment
(2026-09, see results below) and is meant to be reused for future root/
first-16-node cut-generator or heuristic studies:

1. **Validate the pipeline on `mip-sanity-data` first.** Any bug in the
   sweep/summarize scripts is far cheaper to catch on a 442-fixture, few-
   minutes-per-config run than mid-way through an hours-long hard-set sweep.
   Only move to the hard set once found-rate/gap numbers look sane (e.g. a
   `no_heur` config should score much worse than the real-CLI-default
   baseline; gap stats should not be `nan`/blow up to absurd magnitudes).
2. **Stage the sweep, one question per stage, each gated on the previous
   stage's winner:**
   - *Stage 1 -- "when/whether to trigger":* compare on/off and
     alternative-trigger-point variants (e.g. FJ at root vs. FJ as an
     FPump-failure fallback vs. FJ replacing FPump entirely) at `--nodes=1`
     (root only), isolating the heuristic-trigger question from any B&B
     tree effects.
   - *Stage 2 -- "how much effort per call":* fix the stage-1 winner, sweep
     effort-budget and iteration-count/repeat-count knobs, still at
     `--nodes=1`.
   - *Stage 3 -- "where else in the tree":* fix the stage-1/2 winners,
     switch to `--nodes=16` (the "first 16 nodes" target), and sweep
     tree-recursion knobs (e.g. call the heuristic again every N levels,
     gated on "no incumbent yet" vs. unconditionally).
3. **Metrics, in priority order for primal-bound/heuristic work** (mirrors
   the user's stated priorities: reach root fast, strong dual bound, good
   primal bound, and -- specifically called out as important -- *some*
   feasible solution at all, since without one there is no upper bound and
   the whole search degrades):
   - `found_pct` -- fraction of instances with *any* incumbent after the
     replay. This is the primary metric when the baseline's found-rate is
     well under 100% (as it is on the hard set) -- a config that raises
     found-rate from 46% to 66% matters more than one that shaves 2% off an
     already-found solution's gap.
   - `avg_gap_bks_pct` -- **only averaged over instances where a solution was
     found** (never conflate "no solution" with "0% gap" or drop those rows
     silently either -- report `n_gap_samples` alongside so a reader can see
     the denominator). Use a **normalized/bounded gap formula**,
     `100 * |obj-bks| / max(|obj|,|bks|,eps)`, not a pure
     relative-to-bks-only formula (`100*|obj-bks|/|bks|`) -- the latter
     explodes to absurd magnitudes (seen: >13,000% average) on instances
     with a near-zero BKS (e.g. the `markshare` family, bks in {1,14};
     `mushroom-best`, bks~0.055). This is the same convention
     `compare_benchmarks.py` already uses elsewhere in this repo, for
     consistency across tools.
   - `n_optimal` -- how many replays proved optimality within the node/time
     budget (rare at `--nodes<=16`, but worth tracking; a config that
     silently *drops* a previously-proven-optimal instance is a red flag).
   - `avg_bbtime_s` / `total_bbtime_s` -- efficiency check: a config that
     wins on found-rate/gap but multiplies runtime is a much weaker result
     than one that wins for free or even runs faster (e.g. finding an
     incumbent earlier can tighten cutoffs and shorten the remaining B&B).
4. **Always run detached (`nohup ... & disown`), never a plain background
   shell job**, for any sweep expected to take more than a few minutes --
   session interruptions must not lose hours of compute. Log to a file and
   poll it, do not rely on capturing the terminating shell's stdout.
5. **Never edit a sweep script while an already-launched instance of it is
   still running.** GNU parallel workers re-read the script file from disk
   as they spawn; editing it mid-run can corrupt the currently-executing
   invocation's control flow (observed: a stray extra pass through all
   configs, printing garbage/`command not found` errors, after an in-place
   edit to `fj-tune-sweep.sh` while its outer loop was still alive). Let a
   running sweep finish (or kill it first, explicitly, by PID) before
   changing the script, then relaunch.
6. **Guard every per-instance worker call with a hard wall-clock `timeout`**
   (e.g. `timeout --kill-after=10 "$((SECS+60))s" ...`) in addition to
   whatever time limit the tool itself claims to enforce
   (`--sec=`/`setMaximumSeconds()`). A tool's own time check only fires
   between polling points (e.g. between B&B node evaluations); a single
   heuristic call on a large/numerically hard fixture can overrun it
   substantially (observed: one instance ran 9+ minutes against a 10s
   `--sec` budget), stalling an entire parallel sweep. `timeout` gives
   generous headroom above the requested budget rather than killing right
   at the target, so genuinely-slow-but-finishing runs still get recorded.

## FJ tuning results (2026-09, hard-set: `~/inst/miplib/2017+spp`, 259-300
## fixtures depending on stage/pass-2 progress at run time)

Baseline throughout: the real CLI default heuristic set via `doHeuristics()`
(Feasibility Pump on, Feasibility Jump off).

**Stage 1 -- when/whether to trigger FJ** (`--nodes=1`):

| config | found% | optimal | avg_gap_bks% | avg_time(s) |
|---|---|---|---|---|
| baseline (FPump only) | 46.3 | 3 | 19.0 | 14.9 |
| `--fj=on` | 64.5 | 4 | 23.1 | 15.7 |
| `--fj=on --fj-after-fpump=1` | **66.0** | 4 | 23.3 | 15.9 |
| `--fj=on --fpump=off` | 64.9 | 4 | 23.0 | 16.2 |
| `--fj=off --fpump=off` (no heuristics) | 46.3 | 3 | 18.7 | 15.9 |

FJ is the dominant lever for the "no feasible solution at root" problem on
hard instances: FPump alone performs no better than no heuristics at all
(46.3% found both), while adding FJ (any variant) raises found-rate by
+18-20pp. The FPump-failure fallback (`--fj-after-fpump=1`, seeding FJ from
FPump's best failed rounded iterate) is the best variant and is the winner
carried into stages 2/3.

**Stage 2 -- effort budget / iteration count** (`--nodes=1`, on top of the
stage-1 winner; grid: `--fj-effort-mult` in {256,512,1024,2048,4096} x
`--fj-max-sol` in {1,2,4}):

Found-rate rises marginally 256->512->1024 (64.5%->64.9%->65.65%) then is
**exactly flat** at 1024/2048/4096 (identical found-rate, gap, and timing) --
FJ already converges within its default 1024x-NNZ effort budget on this
instance set; more budget never helps. `--fj-max-sol` (1 vs. 2 vs. 4) has
**zero effect** at every effort level tested. Conclusion: the shipped
defaults (`effort_mult=1024`, `max_sol=1`) are already at or past the point
of diminishing returns for these two knobs -- no retuning indicated.

**Stage 3 -- tree-recursive FJ calls** (`--nodes=16`, on top of the stage-1/2
winners; grid: `--fj-depth` in {0(root-only),2,4,8} x
`--fj-only-no-sol` in {0,1}):

| config | found% | optimal | avg_gap_bks% | avg_time(s) |
|---|---|---|---|---|
| root-only (`--fj-depth=0`) | 62.0 | 9 | 25.9 | 37.4 |
| depth=2/4/8, gated (only-no-sol=1) | 63.0 | 9 | 26.2-26.7 | 37.7-38.5 |
| depth=2/4, ungated | 63.0 | 9 | 26.9 | 36.1-36.6 |
| depth=8, ungated | 62.0 | 9 | 25.8 | 33.9 |

Calling FJ again at fixed tree depths only adds +1pp found-rate over
root-only, with no clear winner among depths/gating -- noise-level given
n=300. Most of FJ's value is already captured by the single root-level call;
tree-recursive calls in the first 16 nodes are not worth the added
complexity on this evidence.

**Overall**: no changes to CBC's shipped FJ/FPump defaults are indicated by
this sweep -- they were already well-tuned for this metric/instance set. The
clear, actionable result is the FPump-fallback wiring itself (point (d) in
the FJ integration plan), which is what raises found-rate from ~46% to ~66%
at root and is already committed.

Reproduce or extend: `Cbc/test/fj-tune-sweep.sh --configs=<tsv> --outdir=<dir>
--fixture-dir=<fixtures> --data-dir=<collection> --nodes=<1|16> --sec=<N>
--jobs=<N>`, then `Cbc/test/fj-tune-summarize.py <outdir> <configs.tsv>`. See
`Cbc/test/fj-configs-stage{1,2,3}.tsv` for the exact configs above.

**Follow-up (2026-09-11): seed FJ from FPump's least-fractional pass, not its
last one.** The FPump->FJ fallback (`feasibilityJumpAfterFPump`) originally
seeded FJ from whatever rounded candidate FPump's very last major pass
produced (`CbcHeuristicFPump.cpp`, near the end of `solutionInternal()`).
That is not necessarily FPump's *best* attempt -- later passes can end up
more fractional than an earlier one once the cutoff tightens or the
neighborhood objective bounces around near the end of a retry. Fixed by
tracking, pass-by-pass, the rounded candidate corresponding to the
least-fractional LP solution seen across the whole call
(`bestRoundedAttempt_`, replacing the old `lastRoundedAttempt_`) and handing
*that* to FJ on failure instead.

Verified on the same hard set (338 root fixtures now available, `--nodes=1
--sec=20`, real-CLI defaults i.e. `--fj=on --fj-after-fpump=1`): found-rate
is unchanged (215/338 with both the old last-pass seed and the new
least-fractional seed -- built and A/B'd both binaries directly, not just
via the sweep script), and of the 2 instances where the seed choice actually
changed FJ's result, **both improved**: `neos-5052403-cygnet` 193 -> 187
(bks 182), `stdc6262p` -1348612.5 -> -1358902.5 (bks -1390607.5). No
regressions. Confirms the least-fractional seed is a strict (if narrow, on
this sample) improvement over the last-pass seed at no found-rate cost.

**Follow-up (2026-09-12): FJ was still running *before* FPump, contradicting
the fallback design's intent.** A real CLI run on `etDecsi.mps.gz` showed FJ
finding an incumbent while FPump appeared to not run at all. Investigation
(`CbcSolverHeuristics.cpp`'s registration order, `CbcModel.cpp`'s heuristic
loop) confirmed this was by design, not a bug: FJ is registered *before*
FPump ("LP-free and fast, cheapest way to get some incumbent early"), and
heuristics execute in registration order, so FJ's standalone attempt always
gets first crack at the root, before FPump's failure-fallback path is even
reachable. FPump *did* still run afterwards and failed near-instantly on
this small preprocessed instance, but its failure is never printed in the
"Root node heuristics" table (`CbcModel.cpp` special-cases FPump to log only
on success via `noteFPSolution()`) -- confirmed via `-log 3` showing
`Heuristic feasibility pump: 0.000s (no good)`. Net effect: the "FJ only
runs if FPump fails" behavior the fallback wiring was meant to provide could
in practice only trigger when FJ's own standalone attempt *also* failed --
not the intended "give FPump first crack, use FJ only as a rescue" ordering.

**Fix**: `feasibilityJumpAfterFPump` extended from a boolean-ish 0/1 to
0/1/2. New value `2` ("fallback-only"): FJ is still constructed and wired
into FPump's failure-fallback path exactly as before, but is *not* given a
standalone turn on its own schedule at all -- so FPump always gets to run
first. Implementation note: this needed an extra fix inside
`CbcHeuristicFeasibilityJump::solution()` itself, because the base
`CbcHeuristic::shouldHeurRun()` does *not* consult `when()` (only the
`whereFrom_` bitmask and hotstart/no-rows checks) -- so merely calling
`setWhen(0)` on the registered clone was silently a no-op for blocking its
normal per-round schedule; `solution()` now checks `when()==0` explicitly at
its top (mirroring how `CbcHeuristicFPump::solutionInternal()` already
gates itself), while `solveFromSeed()` (the direct fallback entry point
FPump calls) continues to bypass this and `shouldHeurRun()` entirely, by
design.

**A/B result on all 338 root fixtures** (`--nodes=1 --sec=20`,
`Cbc/test/fj-tune-sweep.sh`, config `--fj-after-fpump=1` i.e. old FJ-first
ordering vs. `--fj-after-fpump=2` i.e. new FPump-first/FJ-fallback-only):

| config | found | found % | avg gap (found, w/ bks) |
|---|---|---|---|
| `--fj-after-fpump=1` (old default, FJ-first) | 214/338 | 63.31% | 21.75pp (n=50) |
| `--fj-after-fpump=2` (new, FPump-first) | 220/338 | 65.09% | 26.30pp (n=52) |

Net +6 instances found (12 newly found by the fallback-only ordering, 6 lost
that the FJ-first ordering used to find). Among the 208 instances both
configs found *and* which have a `bks.tsv` entry, per-instance objective
distance to BKS is more often worse under the new ordering (55 instances
farther from BKS, 30 closer, 122 tied) -- so this is a genuine trade-off:
**more instances get *some* incumbent, but the incumbent is on average not
as tight**. This matches the original recollection driving this whole
investigation ("we could obtain better results with FJ by executing it only
if FPump failed") -- found-rate at the root, not incumbent quality, is the
relevant metric here, since a root-node incumbent this early is mostly
useful as *any* starting bound/warm start for the tree, not as a final
answer.

**Shipped default changed**: `feasibilityJumpAfterFPump` default flipped
from `1` to `2` in `CbcParameters.cpp`. Value `1` (old FJ-first-then-
fallback-if-both-fail) remains available for anyone who wants FJ's cheap,
eager standalone attempt regardless of FPump's outcome. Full
`mip-sanity-data` regression suite (`./test`) re-run after rebuilding with
the new default to confirm no regressions; the `bpc_*`/`10teams`/`noswot`/
`pk1` targeted subset plus all supplementary C-API/LP-relaxation/lazy-
constraint/MIP-start/coefficient-tightening/row-activity test suites also
re-run and pass.

Reproduce: `Cbc/test/fj-tune-sweep.sh --configs=<tsv with
--fj-after-fpump=1/--fj-after-fpump=2 rows> --outdir=<dir>
--fixture-dir=/home/haroldo/inst/miplib/2017+spp/rootFixtures`.

## Cut-pool filtering for Gomory/MIR2/Twomir/Probing (2026-09,
## mip-sanity-data, 442 instances)

`CglBKClique`'s own clique-cut generator already filters its candidate cuts
through a `CoinCutPool` (see `Cgl/src/CglBKClique/CglBKClique.cpp`'s
`insertCuts()`): candidates compete for a best-fitness-per-column slot, and
the loser is dropped, so a round that would otherwise flood the LP with many
redundant/dominated cuts only keeps the strongest ones. This experiment
generalizes that same filter to four other generators known to sometimes
produce many cuts per round -- Gomory, MixedIntegerRounding2, Twomir, and
Probing (row cuts only; Probing's column-bound tightening is untouched) --
via a new `cbcFilterGeneratedCuts()` helper (`Cbc/src/CbcCutPoolFilter.cpp`)
called once per generator round from `CbcCutGenerator::generateCuts()`.

**Mechanics**: cuts produced by one `generateCuts()` call are fed into a
fresh `CoinCutPool` (tagging each with its original `OsiCuts` index via a new
`CoinCut::tag()`/`CoinCutPool::cutTag()` field, so pool compaction can be
mapped back cleanly); a cut is normalized to the pool's single-sided
`ax <= rhs` model (negating a `>=`-only cut, skipping genuine ranged/equality
cuts unfiltered) before being scored. Cuts that lose the best-fitness contest
are erased from the caller's `OsiCuts` collection; survivors keep their
original `OsiRowCut` identity/metadata untouched. Gated the same way as
`CglBKClique`'s own filter -- small models (`numCols < cutFilterMinCols`,
default 500) and small candidate counts
(`< cutFilterMinCandidates`, default 20) are exempt, since
filtering only pays for itself with many candidates to choose among. An
optional parallelism/orthogonality secondary filter
(`cutFilterMaxParallelism`, default **0.7**) and an
always-filter override (`-cutFilterAlways on`, bypasses both gates,
for A/B testing) round out the surface. These started as
`CBC_CUTPOOL_FILTER_*` env vars, the same pattern as `CglBKClique`'s
`CBC_CLIQUE_POOL_*` vars, and both are now cbc parameters: the ones named
here, and `cliqueFilter*` for the clique generators. Unlike `CglBKClique`'s own
clique-cut parallelism filter (disabled by default, since an earlier sweep
found no net win there), `0.7` ships enabled by default here, since the
sweep below found it the single best-performing variant for these four
generators specifically.

**Sweep**: `Cbc/test/cutfilter-sweep` (forked from `cutskip-sweep`, same
full-CLI-per-(config,instance) approach) against `Cbc/test/cutfilter-configs.tsv`,
`--sec=180 --jobs=128`, all 442 `mip-sanity-data` instances (3 errors,
consistent across every config -- pre-existing, unrelated to this change).

| config | mean dual gap closed | mean primal gap closed | mean bbTime(s) | geomean dual eff | geomean primal eff |
|---|---|---|---|---|---|
| today (shipped gates: cols>=500, candidates>=20) | 50.45% (base) | 82.24% (base) | 11.42 (base) | 42.30% (base) | 59.56% (base) |
| `MIN_CANDIDATES=5` (cols gate off) | 49.50% (-0.94pp) | 82.37% (+0.13pp) | 11.08 (-0.33s) | 45.21% (+2.91pp) | 67.00% (+7.44pp) |
| `MIN_CANDIDATES=20` (cols gate off) | 50.10% (-0.35pp) | 82.38% (+0.15pp) | 11.11 (-0.31s) | 44.72% (+2.43pp) | 64.82% (+5.26pp) |
| `MIN_CANDIDATES=50` (cols gate off) | 50.31% (-0.14pp) | 81.96% (-0.27pp) | 11.35 (-0.07s) | 43.29% (+0.99pp) | 61.53% (+1.96pp) |
| `MIN_COLS=100` (candidates gate default) | 50.15% (-0.30pp) | 82.27% (+0.03pp) | 11.22 (-0.20s) | 44.47% (+2.18pp) | 64.03% (+4.46pp) |
| `ALWAYS=1` (both gates off) | 50.14% (-0.29pp) | 82.68% (+0.44pp) | 11.06 (-0.38s) | 46.17% (+4.93pp) | 67.91% (+9.12pp) |
| `ALWAYS=1, MAX_PARALLELISM=0.7` | 49.43% (-1.00pp) | 83.03% (+0.80pp) | 10.73 (-0.71s) | 47.51% (+6.27pp) | 70.31% (+11.52pp) |
| `ALWAYS=1, MAX_PARALLELISM=0.5` | 49.39% (-1.04pp) | 82.01% (-0.23pp) | 10.58 (-0.85s) | 46.92% (+5.68pp) | 68.56% (+9.77pp) |
| `ALWAYS=1, CLI:-passCuts=200` (reinvest saved time) | 48.69% (-1.74pp) | 82.23% (-0.01pp) | 10.48 (-0.95s) | 57.38% (+16.14pp) | 95.39% (+36.60pp) |

**Findings**:
- Filtering is a consistent, if modest, net win on this instance set: every
  variant tested cuts `bbTime` (root+first-16-nodes) while leaving primal
  gap closed roughly flat-to-better; the dual-gap-closed cost is small
  (<1pp) except under the most aggressive settings.
- `mip-sanity-data` is mostly *small* instances (per its own quick-sanity
  caveat above), so the shipped `MIN_COLS=500` gate suppresses filtering for
  most of this set -- `ALWAYS=1` (gates off) beats every gated variant on
  efficiency, confirming the gate is costing real benefit here, though it
  remains the conservative, `CglBKClique`-consistent choice for production
  (avoids any risk on tiny models where cuts are cheap regardless, matching
  the existing "always try everything, it's cheap" rationale for small
  problems elsewhere in `CbcSolver.cpp`).
- `MAX_PARALLELISM=0.7` gave the single best primal-gap/efficiency
  combination of any variant tried, unlike `CglBKClique`'s own 442-instance
  parallelism sweep (which found no net win for clique cuts specifically) --
  the four generators here apparently produce more directionally-redundant
  cuts than clique cuts do, so orthogonality filtering has more to remove.
- **`CLI:-passCuts=200` (reinvesting the time filtering saves into more root
  cut-generation rounds) is the standout result**: +16pp dual efficiency,
  +37pp primal efficiency, with primal gap closed essentially unchanged
  (-0.01pp) and a still-modest dual-gap cost (-1.74pp) -- confirms the
  user's "perhaps extend rounds to compensate" hypothesis was directionally
  correct and is the most promising follow-on to validate on the hard set
  before considering a shipped-default change to `passCuts`.
- **Shipped defaults**: `MIN_COLS=500`/`MIN_CANDIDATES=20` are kept
  unchanged, matching `CglBKClique`'s own precedent -- these are gates, not a
  tunable "how aggressive" knob, and the conservative small-model exemption
  is deliberate regardless of instance mix. `MAX_PARALLELISM`, however, *is*
  updated to **0.7** (from the initial 1.0/disabled default this section
  originally shipped with): the sweep evidence for it was unambiguous (best
  primal-gap/efficiency combination of every variant tried, with a modest
  and acceptable dual-gap cost), so there's no reason to leave a proven
  win as an opt-in env var -- unlike `passCuts=200` below, which still
  needs hard-set confirmation before being promoted to a default since it
  changes global cut-generation round budgets well beyond this filter's
  scope. `mip-sanity-data`'s small/easy instance mix under-represents the
  large/many-cut-candidate instances this feature specifically targets, so
  a hard-set (`~/inst/miplib/2017+spp`) re-check of `MAX_PARALLELISM=0.7`
  remains worthwhile follow-up, but is not a precondition for shipping a
  change already validated as a net win on 442 instances.

Reproduce or extend: `Cbc/test/cutfilter-sweep [--configs=cutfilter-configs.tsv]
[--sec=180] [--jobs=N] [--out=DIR] [--instances=FILE] [--data-dir=PATH]`; see
`Cbc/test/cutfilter-configs.tsv` for the exact configs above and
`Cbc/src/CbcCutPoolFilter.{hpp,cpp}` for the filter implementation.

## Extending the small-model gate with a "medium problem" `nz`-based
## secondary threshold (2026-09/10, mip-sanity-data, 442 instances)

Follow-up to the section above: could the `cols<500` small-model exemption
be safely widened to a "medium problem" zone using a *static, offline*
feature -- i.e. without ever reading live wall-clock/CPU timing back into a
running solve to steer behavior, which would make cut selection
non-reproducible across machines/load (an explicit hard constraint for this
investigation, not just a style preference)?

**Offline-only instrumentation**: `CbcModel::lastCutRoundResolveTime()`
(`Cbc/src/CbcModel.{hpp,cpp}`) times every root cut-generation round's
post-cuts LP `resolve()` call and stores the last value; it is purely
diagnostic and is never read back by any live decision. Setting
`CBC_LOG_ROOT_RESOLVE_TIME=1` additionally logs one line per root round
(`pass=N rows=R cols=C resolveTime=T`) to stderr, used only to build an
offline dataset.

**Methodology**:
1. Collected per-round resolve times for all 442 instances
   (`cbc <inst> -sec 45 -maxNodes 0 -threads 1 -solve` with the env var
   above), summarized to per-instance max/sum resolve time.
2. Joined with `Cbc/test/mip-sanity-data/features.tsv` static features and
   ran 5-fold cross-validated `sklearn` models to find which static feature
   best predicts "this instance will have an expensive reoptimization
   round" -- **framed as classification** (is-slow, yes/no above a
   threshold), not regression (exact time magnitude): the regression
   framing was noisy and unreliable under cross-validation (R² near
   zero/negative, worse with deeper trees -- a real overfitting trap, not
   a usable signal), while the classification framing was stable (AUC
   0.82-0.94, low variance across folds). This reframing -- predicting
   the actionable yes/no decision rather than the continuous magnitude --
   is itself the main methodological takeaway for any future offline
   feature-based tuning here: check whether the decision you actually need
   is discrete before fitting a regressor to a noisy continuous target.
3. `nz` (constraint-matrix nonzero count) emerged as the single best
   feature (a simple `nz >= ~2000` rule alone reaches AUC ~0.82-0.86 with
   94-100% recall for genuinely slow instances), beating `cols`/`rows`
   alone.
4. Derived a threshold via a "k × reference cost" argument (as suggested
   mid-investigation): using the currently-exempt `cols<500` group's own
   observed max-resolve-time distribution as the accepted cost bar
   (p90=0.034s, worst=0.72s), the largest `numElements` (`nz`) cutoff that
   stays within that bar is **8000** (p90=0.032s, worst=0.16s at
   `nz<=8000`) -- i.e. this zone is genuinely as cheap to reoptimize as
   the group already trusted to skip filtering.

**Implementation**: added `cutFilterMinElements` (default 0/off)
to `cbcFilterGeneratedCuts()` (`Cbc/src/CbcCutPoolFilter.{hpp,cpp}`,
`CbcCutGenerator.cpp` call site passing `solver->getNumElements()`);
`smallModel` becomes `numCols < minCols || numElements <= minElements`.

**Validation sweep and the noise pitfall**: a first apples-to-apples
single-seed sweep (`Cbc/test/cutfilter-nz-configs.tsv`: `today` vs.
`old_cols_only_gate` = `MIN_ELEMENTS=0`, same binary, only this one env var
varied) came back genuinely mixed on the newly-implied zone
(`cols>=500, nz<=8000`, n=93): bbTime worse (+0.28s/+12%), dual/primal gap
closed each up slightly (+0.4pp/+0.8pp), and a per-instance breakdown
showed 32 instances improved, 22 got worse, 39 unchanged -- a roughly
symmetric spread, not a directional effect. **This turned out to be almost
entirely branching tie-break noise**, not real signal: CBC's B&B is
otherwise deterministic single-threaded, but changing which cuts get kept
shifts fractional-solution/tie-break landscapes enough to send the search
down a materially different node sequence even over just 16 nodes.

To separate that noise from a real effect, `cutfilter-sweep` gained a
`--repeats=N` option: it runs each config `N` times with `-randomSeed`
1..N and averages nodes/obj/bound/elapsed per instance across the repeats
before comparing. (This also caught and fixed a real, unrelated bug: the
sweep's parallel-worker env reset was missing
`CBC_CUTPOOL_FILTER_MIN_ELEMENTS`, so a stale export from a previous
worker sharing the same GNU-parallel-dispatched shell could in principle
leak into the next config's run.) Re-running the same 2-config sweep with
`--repeats=5` and averaging:

| zone (n) | bbTime delta | dual gap delta | primal gap delta |
|---|---|---|---|
| `cols<500` (both same gate; n=253) | +0.003s | +0.00pp | +0.00pp |
| `cols>=500, nz<=8000` (newly-exempted; n=93) | +0.047s | +0.00pp | +0.00pp |
| `cols>=500, nz>8000` (filter active both; n=96) | +0.053s | -0.03pp | +0.00pp |

Averaging over 5 independent seeds collapsed the earlier "32 improved / 22
worse" split entirely: net dual/primal gap-closed delta in the candidate
zone is **0.00pp**, and the bbTime cost shrinks to a negligible +0.047s
(from a noisy-looking +0.28s single-seed reading) -- confirming the
single-run comparison's mixed result was branching noise, not a real
effect in either direction.

**Conclusion**: no benefit was demonstrated for extending the gate to
`nz<=8000`, so `cutFilterMinElements` **ships OFF (0)** --
harmlessness isn't the question here (a 5-repeat-averaged run shows it's
essentially free either way), but there's no measured upside to justify
shipping the added gate/complexity as a new default. The parameter and the
`nz` feature/threshold derivation remain available for future revisiting
(e.g. against a harder/larger instance set, or if a future generator shows
a real `nz`-correlated cost). **Reusable takeaways for future
offline-feature-based experiments on this project**:
- Frame the ML question as the actual binary decision needed
  (classification), not the noisy continuous quantity behind it
  (regression) -- check cross-validated stability before trusting either.
- Derive thresholds from an existing trusted reference cost
  (`k × reference`), not an arbitrary round number.
- Never compare sweep data generated under different shipped defaults
  (an earlier confounded comparison here, mixing a `MAX_PARALLELISM`
  default change with this one, produced a false "clean win" signal) --
  always re-run a fresh apples-to-apples sweep with only the one variable
  under test changed.
- When a candidate change's effect is small relative to typical
  instance-to-instance bbTime variance, **average over multiple
  `-randomSeed` repeats before trusting a single sweep run's per-instance
  breakdown** -- a single run's "improved/worsened" split can look like a
  real, roughly-50/50 effect that's actually pure branching-tie-break
  noise; `cutfilter-sweep --repeats=N` automates this.

Reproduce: `Cbc/test/cutfilter-sweep --configs=cutfilter-nz-configs.tsv
--sec=180 --jobs=N --repeats=5 --out=sanity-results/cutfilter-nz-validate-r5`;
`CBC_LOG_ROOT_RESOLVE_TIME=1` for the diagnostic per-round resolve-time log
used to derive the `nz<=8000` threshold in the first place.

## Finding a dominating cut-pool-filter config: extensive parameter
## sweep (2026-09/10, mip-sanity-data, 442 instances)

Goal: sweep the cut-pool filter's remaining tunables (`MAX_PARALLELISM`,
`MIN_CANDIDATES`, `MIN_COLS`, `-passCuts`) broadly to find a config that
**dominates** the shipped defaults -- improves (or holds) both dual and
primal gap closed while keeping `bbTime` essentially flat -- rather than
trading one for the other. Every config below runs on top of the current
shipped baseline (`MIN_COLS=500`, `MIN_CANDIDATES=20`,
`MAX_PARALLELISM=0.7`, `MIN_ELEMENTS=0`), varying one or two knobs at a
time, using `cutfilter-sweep --repeats=N` (see previous section) throughout
to keep the noise found in earlier single-seed sweeps from producing a
false read.

**Stage 1 -- 19-variant grid, `--repeats=3`**
(`cutfilter-extensive-configs.tsv`, `sanity-results/cutfilter-extensive-r3`):

| variant | dual gap Δ | primal gap Δ | bbTime Δ |
|---|---|---|---|
| `par03` (MAX_PARALLELISM=0.3) | -0.04pp | +0.14pp | -0.10s |
| `par04` | +0.02pp | +0.19pp | +0.04s |
| `par05` | -0.03pp | -0.06pp | -0.10s |
| `par06` | -0.00pp | +0.68pp | +0.08s |
| `par08` | +0.18pp | +0.24pp | +0.09s |
| `par09` | +0.23pp | +0.57pp | +0.08s |
| `par10` (filter effectively off) | +0.49pp | +0.03pp | +0.17s |
| `passcuts150/200/250/300` (MIN_CANDIDATES/MIN_COLS untouched) | -0.9pp to -0.94pp | -0.04 to -0.20pp | **-0.58 to -0.65s** |
| `par05_passcuts200`, `par09_passcuts200`, `par07_passcuts300` | -0.70 to -0.94pp | -0.04 to +0.47pp | -0.52 to -0.74s |
| `cand10` (MIN_CANDIDATES=10) | **+0.31pp** | **+0.33pp** | **-0.02s** |
| `cand50` | +0.42pp | +0.18pp | +0.11s |
| `mincols300` | -0.22pp | +0.04pp | -0.13s |
| `mincols750` | +0.01pp | -0.07pp | +0.02s |

**Findings from stage 1**:
- `MAX_PARALLELISM` shows a **real, repeat-averaged monotonic trend**
  across the 0.3-1.0 range: higher values (less aggressive
  orthogonality/parallelism filtering) consistently improve dual gap
  closed, at a small, roughly-proportional bbTime cost. The previously
  shipped `0.7` (chosen from a less thorough, single-config-family sweep
  in the earlier section) was leaving value on the table -- `0.9` gives a
  clearly better dual/primal combination than `0.7` for a still-small
  time cost.
- **`-passCuts=N` overrides alone (with the shipped `MIN_CANDIDATES`/
  `MIN_COLS` gates still in effect) are a consistent net loss here**:
  dual gap closed drops ~0.9pp across every value tried (150/200/250/300),
  despite bbTime dropping meaningfully (~0.6s faster). This is the
  opposite of the earlier section's "standout" `filter_reinvest200`
  result -- but that earlier config paired `-passCuts=200` with
  `-cutFilterAlways on` (filter forced on regardless of the small-
  model gates), so its gain came from filtering *far more* rounds than
  today's gated default touches, freeing up much more time to reinvest.
  `-passCuts` alone, without also loosening the filter gates, mostly just
  cuts off cut generation earlier without buying back enough bound
  quality -- a reminder that these two knobs are **not independently
  transferable**; a result found under one gate configuration doesn't
  necessarily hold under a different one.
- **`MIN_CANDIDATES=10` (`cand10`) is the standout single-knob result**:
  it *strictly dominates* the shipped baseline -- both bound metrics
  improve *and* mean bbTime is slightly better, not just flat. Relaxing
  this gate lets filtering kick in for more (smaller) cut-candidate
  rounds that were previously exempt, and it turns out this pays for
  itself rather than costing anything.
- `MIN_COLS` boundary tuning (`mincols300`/`mincols750`) showed no
  meaningful signal in either direction -- the existing `500` default is
  fine as-is.

**Stage 2 -- combining the two winners, `--repeats=5`**
(`cutfilter-combo-configs.tsv`, `sanity-results/cutfilter-combo-r5`, higher
repeat count since the individual effects are sub-1pp):

| variant | dual gap Δ | primal gap Δ | bbTime Δ |
|---|---|---|---|
| `cand10` | +0.30pp | +0.33pp | -0.04s |
| `par09` | +0.21pp | +0.57pp | +0.07s |
| `par10` | +0.49pp | +0.03pp | +0.15s |
| **`cand10_par09`** (MIN_CANDIDATES=10, MAX_PARALLELISM=0.9) | **+0.22pp** | **+0.70pp** | **+0.03s** |
| `cand10_par10` | +0.26pp | +0.15pp | +0.25s |

Both stage-1 findings replicate cleanly at 5 repeats (`cand10`:
+0.30/+0.33/-0.04s vs. +0.31/+0.33/-0.02s at 3 repeats; `par09`:
+0.21/+0.57/+0.07s vs. +0.23/+0.57/+0.08s), confirming these are real
effects, not 3-repeat noise. **`cand10_par09` is the dominating
configuration**: better dual gap closed, meaningfully better primal gap
closed (+0.70pp, the best of any single or combo variant tried), for a
bbTime cost (+0.03s) indistinguishable from measurement noise -- clearly
better than either individual knob alone or the `par10` alternative
(which trades away primal gain and adds much more bbTime for a bit more
dual gain).

**Shipped defaults updated**: `cutFilterMinCandidates`
**10** (was 20) and `cutFilterMaxParallelism` **0.9** (was
0.7) in `Cbc/src/CbcCutPoolFilter.cpp`. `MIN_COLS` (500) and
`MIN_ELEMENTS` (0, off) are unchanged -- no sweep evidence justified
moving either. Full sanity suite (`./test`) re-run after rebuilding with
the new defaults to confirm no regressions.

Reproduce: `Cbc/test/cutfilter-sweep --configs=cutfilter-extensive-configs.tsv
--sec=180 --jobs=N --repeats=3`, then
`Cbc/test/cutfilter-sweep --configs=cutfilter-combo-configs.tsv --sec=180
--jobs=N --repeats=5` for the higher-confidence combo re-check.
