# CBC Workspace — Development Instructions

> ⚠️ **IMPORTANT — Git commits:** **NEVER commit all files blindly.** Always review
> `git status` and `git diff --staged` (in the relevant submodule *and* in the
> superproject) to select only the files relevant to the change. Stage files
> explicitly with `git add <file>`; never use `git add .` or `git add -A`.

## Repository Overview

`cbc-workspace` (`github.com/h-g-s/cbc-workspace`) is a **multi-repository workspace**
for developing the COIN-OR **Cbc** MIP solver together with its direct dependencies.
Unlike a monorepo, each project below is a **separate upstream git repository**,
wired in here as a **git submodule**:

| Submodule path | Upstream repo | Role |
|---|---|---|
| `CoinUtils` | `coin-or/CoinUtils` | Utility types/data structures (base layer, no COIN-OR deps) |
| `Osi` | `coin-or/Osi` | Abstract LP/MIP solver interface (depends on CoinUtils) |
| `Clp` | `coin-or/Clp` | Simplex LP solver + `OsiClp` (depends on CoinUtils, Osi) |
| `Cgl` | `coin-or/Cgl` | Cut generators (depends on CoinUtils, Osi, Clp) |
| `Cbc` | `coin-or/Cbc` | Branch-and-cut MIP solver (depends on all of the above) |

**Dependency / build order (strict):** `CoinUtils → Osi → Clp → Cgl → Cbc`.
Each project is configured/built/installed into a **shared prefix**; later projects
discover earlier ones via `pkg-config` (`.pc` files installed under
`$PREFIX/lib/pkgconfig`).

We are direct developers of these upstream COIN-OR repositories (not working from
personal forks). Each submodule tracks the **official `coin-or/<repo>` remote**.

## Branching Convention

> ⚠️ **Use `master` as the development branch and PR base in every submodule, not `next`/`stable`.**

The workspace itself uses `main`. `.gitmodules` sets `branch = master` for
each submodule, so `git submodule update --remote` selects upstream `master`.
Submodule updates normally leave a detached HEAD; check out `master` before
starting development.

Before starting work in any submodule:
```sh
cd <Project>
git checkout master
git pull --ff-only origin master
```

For review, create a topic branch from `master` and open a PR against `master`.
When a direct upstream push is appropriate:
```sh
cd <Project>
git push origin master
```

After updating a submodule's `master` branch, update the superproject's pointer too:
```sh
cd cbc-workspace
git add <Project>
git commit -m "Bump <Project> to latest master"
```

## Custom Autotools (COIN-OR BuildTools)

> ⚠️ Each of the 5 submodules uses **COIN-OR's patched autotools** (via
> `BuildTools`, checked out separately at `~/dev/BuildTools`), not the
> system's stock `autoconf`/`automake`/`libtool`. **Never run plain
> `autoreconf`/`automake` from `$PATH`** after editing a `configure.ac` or
> `Makefile.am` — it will silently drop COIN-specific macros/patches and
> produce a broken build.

The custom autotools binaries are pre-installed at `~/prog/coin-autotools`
(automake 1.17, autoconf 2.72, libtool). Point `COIN_AUTOTOOLS_DIR` there and
use `BuildTools/run_autotools` to regenerate `configure`/`Makefile.in` after
touching a submodule's `configure.ac`/`Makefile.am`:

```sh
export COIN_AUTOTOOLS_DIR=~/prog/coin-autotools
~/dev/BuildTools/run_autotools /path/to/submodule   # e.g. cbc-workspace/Cbc
```

For convenience, `./regen-autotools <Project>` (workspace root) wraps this
(sets `COIN_AUTOTOOLS_DIR` and calls `run_autotools` for the given submodule).
Run it any time you add/remove a `bin_PROGRAMS`/`noinst_PROGRAMS` entry, a
new source file list, or otherwise edit `Makefile.am`/`configure.ac` in a
submodule — `configure`/`Makefile.in` are checked into git and must stay in
sync with the `.am`/`.ac` sources.

## Build Commands

### Preferred workflow — `config` (all-in-one, multi-repo aware)

`config` is the **single entry point** for configuring, building, and installing
the full CoinUtils → Osi → Clp → Cgl → Cbc stack into one shared prefix.

```sh
# Interactive mode (no arguments) — walks through all options, project by project:
./config

# Non-interactive — configure + build + install everything in one shot:
./config --opt --install

# Debug build with AddressSanitizer:
./config --debug --sanitizer=asan --install

# Debug build with ThreadSanitizer:
./config --debug --sanitizer=tsan --install

# Configure only (requires a previously installed prefix for .pc file discovery):
./config --opt

# Custom prefix, jobs, shared libs:
./config --opt --install --prefix=/opt/cbc --jobs=8 --shared

# Enable AVX2 hand-written SIMD paths (x86_64 only):
./config --opt --avx2 --install

# Target a specific CPU generation (haswell = AVX2+FMA+BMI2, 2013):
./config --opt --arch=haswell --avx2 --install
```

Key options (mirrors MIPster's `configster`, adapted for 5 independent projects):

| Option | Default | Description |
|---|---|---|
| `--opt` / `--debug` | `--opt` | Build mode |
| `--sanitizer=none\|asan\|tsan\|valgrind` | `none` | Sanitizer (debug only) |
| `--arch=native\|generic\|<preset>` | `native` | Target CPU: `native` (`-march/-mtune=native`), `generic` (no arch flags), or a named milestone preset (see below) |
| `--march-native` / `--no-march-native` | — | Legacy aliases for `--arch=native` / `--arch=generic` |
| `--avx2` / `--no-avx2` | off | `-DCOIN_AVX2=4` hand-written SIMD (x86_64 only, independent of `--arch`) |
| `--lapack` / `--no-lapack` | on if found | LAPACK/BLAS (prefers OpenBLAS when available) — CoinUtils |
| `--amd` / `--no-amd` | on if found | SuiteSparse AMD ordering (Clp dense/CHOLMOD Cholesky) — Clp |
| `--zlib` / `--no-zlib` | on if found | `.gz` compressed MPS/LP file I/O — CoinUtils |
| `--bz2` / `--no-bz2` | on if found | `.bz2` compressed MPS/LP file I/O — CoinUtils |
| `--nauty` / `--no-nauty` | on if found | Graph automorphism for symmetry cuts — Cbc |
| `--static` / `--shared` / `--both` | `--static` | Library type |
| `--prefix=PATH` | `~/prog/cbc` | Shared install prefix for all 5 projects |
| `--jobs=N` | `nproc` | Parallel make jobs (used for every project) |
| `--install` | off | Build + install after configure |
| `--dry-run` | off | Show commands without running |

`--arch` presets (3 milestones per architecture, besides `native`/`generic`):

| Architecture | Presets |
|---|---|
| x86_64 | `sandybridge` (AVX, 2011) · `haswell` (AVX2+FMA+BMI2, 2013) · `skylake-avx512` (AVX-512, 2017) |
| aarch64 | `cortex-a72` (ARMv8.0, e.g. Raspberry Pi 4) · `neoverse-n1` (ARMv8.2, e.g. AWS Graviton2) · `neoverse-v1` (ARMv8.4+SVE, e.g. AWS Graviton3) |

> **`-ffp-contract=off` is always added**, regardless of `--arch`, for reproducible
> floating-point results (no silent FMA contraction across build modes or CPU
> generations). This is a deliberate difference from `configster`, which only adds
> it conditionally.

**Behaviour:** with **no arguments**, `config` enters interactive mode by default
(prompts for build mode, sanitizer, target arch, AVX2, prefix, jobs, library type).
**With any argument**, it skips the interactive prompts and goes straight to
configuring (and building/installing if `--install`/`--build` is given).

> **Important:** `config` always processes the 5 projects **in dependency order**
> and, when `--install` is given, interleaves configure → build → install **per
> project** (same rationale as `configster`): each project's `.pc` files must be in
> `$PREFIX/lib/pkgconfig` before the next project's `configure` runs, since
> dependency discovery is pkg-config based (`AC_COIN_CHK_PKG` in each `configure.ac`).

Debug builds install to a suffixed prefix based on sanitizer: `$PREFIX-asan`,
`$PREFIX-tsan`, `$PREFIX-vg` (valgrind), or plain `$PREFIX-dbg` (no sanitizer),
matching `configster`'s `derive_prefix` convention.

> **Note:** NEON hand-written SIMD support was evaluated and dropped — it showed
> no measurable speedup, so `config` (unlike `configster`) does not offer a
> `--neon` option. AVX2 is still offered since it is useful on x86_64.

### Optional dependencies (LAPACK/OpenBLAS, AMD, zlib, bz2, Nauty)

`config` auto-detects these optional libraries and only exposes toggles for the
ones actually found on the system (undetected ones aren't shown at all, since
there's nothing to toggle). Detection is **Homebrew-aware**: if the compiler
that will be used for the build (`$CC`, falling back to `cc`) resolves to a
path inside a Homebrew prefix, Homebrew's copy of each library is preferred
over the system one (when installed); otherwise the system's libraries are
used, matching plain autoconf auto-detection. This mirrors — but is stricter
than — `configster`'s Homebrew-preference logic, which always prefers Homebrew
regardless of which compiler is selected.

- **LAPACK/OpenBLAS** (CoinUtils): OpenBLAS is preferred over a bare reference
  LAPACK/BLAS when found, since it's a faster drop-in replacement.
- **AMD** (Clp): SuiteSparse's Approximate Minimum Degree ordering, used by
  Clp's dense/CHOLMOD-based Cholesky factorisation. BSD-3-Clause licensed, so
  it's safe to bundle in redistributed binaries.
- **zlib / bz2** (CoinUtils): enable reading/writing compressed `.gz`/`.bz2`
  MPS/LP files.
- **Nauty** (Cbc): graph automorphism library used for symmetry-detection cuts.

In the interactive TUI, these appear as a checklist step (debug/opt- and
arch-independent) right after the AVX2 prompt, defaulting to "on" for whatever
was detected. In plain-text mode, the fallback is one y/N prompt per
detected dependency.

### Incremental rebuilds — `build`

After the initial `config` run has configured every project, use `build` for
day-to-day incremental builds:

```sh
./build              # rebuild whatever changed (+ dependents), install, use all cores
./build --force       # force a full rebuild+install of all 5 projects regardless of diffs
./build CoinUtils     # rebuild only this project and everything that depends on it
```

> ⚠️ **Critical — cross-project rebuilds are NOT automatic.** These are five
> independent autotools projects linked via installed `.pc`/library files, not a
> single Makefile with real header/library dependencies. If `CoinUtils` changes,
> `make` inside `Clp`/`Cgl`/`Cbc` has **no idea** anything changed — it will happily
> link against a stale installed `libCoinUtils`. **`build` compensates for this
> by tracking each submodule's git commit (+ dirty-tree state) and force-cleaning
> and rebuilding every downstream dependent whenever an upstream project's sources
> changed**, using this dependency map:
>
> | Changed project | Forces rebuild of |
> |---|---|
> | `CoinUtils` | `Osi`, `Clp`, `Cgl`, `Cbc` |
> | `Osi` | `Clp`, `Cgl`, `Cbc` |
> | `Clp` | `Cgl`, `Cbc` |
> | `Cgl` | `Cbc` |
> | `Cbc` | *(itself only)* |
>
> **Every rebuilt project is always `make install`-ed immediately after `make`**
> (there is no `--no-install` opt-out). Downstream projects discover their
> dependencies through the shared prefix's installed headers/libs/`.pc` files,
> not the in-tree build output — so building-without-installing would leave the
> *next* project in the same `build` run configured against stale artifacts,
> silently defeating the whole point of the dependents-rebuild logic above.
>
> Never hand-roll a partial rebuild (e.g. `cd Cbc && make`) after touching
> `CoinUtils`/`Osi`/`Clp`/`Cgl` — use `build`, or you will silently test against
> stale dependency libraries.

State is tracked in `.build-state` (gitignored) at the workspace root.

### Removing build artifacts — `clean`

Counterpart to `build`. Cleans in **reverse** dependency order
(`Cbc` → `Cgl` → `Clp` → `Osi` → `CoinUtils`), with three levels:

```sh
./clean                 # make clean — objects/libs/binaries; tree stays configured
./clean Cbc Cgl         # ...only these projects
./clean --distclean     # also configure output; you must re-run ./config afterwards
./clean --deep          # git clean -xfd — everything untracked (asks first)
./clean --deep --dry-run  # list exactly what --deep would delete, delete nothing
./clean --prefix        # also rm -rf the install prefix (derived from the Makefile)
./clean --state         # also remove .build-state, forcing a full rebuild
./clean --all           # --deep + --prefix + --state
```

> ⚠️ **`make clean` is only as complete as each project's Makefile, and
> `Clp`/`Cgl` do not gitignore their build output at all** (only `CoinUtils`,
> `Osi` and `Cbc` do). So a "clean-looking" `git status` in `Clp`/`Cgl` means
> nothing, and `--deep` is the only level guaranteed to leave a pristine tree.
> Since it is also the only level that can delete something you wanted,
> `--deep` prints a per-project count and prompts before deleting (`--yes`
> to skip, `--dry-run` to preview the full list).

**`--deep` never touches the 42 MB `Cbc/test/mip-sanity-data` submodule.** It
passes a single `-f`, which makes `git clean` refuse to recurse into a nested
git checkout (`Skipping repository test/mip-sanity-data`); the script never
passes `-ff`. Tracked files are likewise safe, including the shipped
`configure`/`Makefile.in` — so no level of `clean` can force an autotools
regeneration, and you never need `./regen-autotools` just because you cleaned.

**Reconfiguring after a dependency upgrades is the main reason to reach for
`--distclean`/`--deep`.** `configure` bakes absolute library paths into each
`Makefile`, so a Homebrew version bump (e.g. `suite-sparse` 7.12.2 → 7.12.3)
leaves stale `-I`/`-L` paths behind and the next build fails with
`amd.h: No such file or directory` or `cannot find -lamd`, even though nothing
in the source changed. `./clean --distclean && ./config ...` fixes it;
`make clean` alone will not, because it preserves the Makefile holding the
dead path.

### Packaging relocatable distribution bundles — `package`

After `./config --install`, `./package` turns an installed prefix into a
self-contained, relocatable tarball (`.tar.gz`, or `.zip` on Windows) suitable
for CI artifact upload / release distribution:

```sh
./config --opt --install --prefix=/tmp/cbc-build
./package --prefix=/tmp/cbc-build --name=cbc-linux-x86_64 --out=dist
```

It copies the installed `bin/`/`lib/`/`include/`/`share/` tree, then for every
binary and shared library bundles any non-baseline-OS runtime dependency
(OpenBLAS, AMD/CHOLMOD, zlib, bz2, Nauty, libgfortran, etc.) alongside it and
rewrites rpath/RUNPATH (Linux: `patchelf`) or install names (macOS:
`install_name_tool`) to `$ORIGIN`/`@rpath`-relative paths — so the resulting
tarball runs on a bare target machine without the build system's `-dev`
packages installed. On Windows (MSYS2/MinGW) DLL dependencies are copied next
to the `.exe` instead, since Windows has no rpath concept.



Exploit all cores of the machine. Every script in this workspace (`config`,
`build`) defaults its job count to `$(nproc)` and never hardcodes a lower value.

- **`GNU parallel`** should be used for dispatching independent solver runs
  (benchmarking Cbc across many instances), same pattern as MIPster.
- Builds already parallelize internally (`make -j$(nproc)` per project).

## Testing

### Cbc's mip-sanity-data regression suite — `./test`

Cbc's main regression suite solves real MIP instances from the
[`h-g-s/mip-sanity-data`](https://github.com/h-g-s/mip-sanity-data) dataset
(365 instances across 16 problem families, each with a certified best-known/
optimal objective in `bks.tsv` and suggested node/time limits in
`limits.tsv`) and validates every saved solution. This suite is **entirely
self-contained in the `Cbc` repository** (on `master`) — `mip-sanity-data` is
wired in as a submodule at `Cbc/test/mip-sanity-data`, and the orchestration
script/validator live at `Cbc/test/run-mip-sanity-tests` /
`Cbc/test/cbc_validate_sol.cpp` — so it works from a standalone `Cbc` clone,
not just from within this workspace. `./test` at the cbc-workspace root is
just a convenience symlink to `Cbc/test/run-mip-sanity-tests`.

```sh
./config --opt --install     # build everything first
./test                        # run the full suite (all instances, nproc jobs)
./test 'jssp_*' 'cvrp_*'      # only instances matching these glob patterns
./test --jobs=4               # override parallelism
./test --update-data          # refresh the mip-sanity-data submodule first
```

How it works, per instance:
1. Runs `cbc <instance>.mps.gz -threads 1 -sec <time_limit> -maxNodes <node_limit>
   -solve -solu <instance>.sol` (one Cbc thread per instance; up to `--jobs`
   instances run concurrently via GNU parallel), using the suggested limits
   from `limits.tsv` (falls back to unlimited nodes / 120s / 180s hard-kill
   for instances not listed there).
2. Runs `cbc_validate_sol` against the saved `.sol` file, which:
   - parses Cbc's solution header to classify the run's status (proven
     optimal, proven infeasible, stopped-with-a-solution, or
     stopped-with-**no** integer solution — in which case the listed values
     are the fractional LP relaxation and are *not* checked for
     integrality/row feasibility, since Cbc saves that fractional solution
     when no integer-feasible one was found);
   - for genuine integer-feasible solutions: checks variable bounds,
     integrality, and every row's activity (tolerance `1e-4`), and
     recomputes the objective from the solution vector;
   - if optimality is claimed, cross-checks the objective against `bks.tsv`
     (tolerance `max(1e-4 absolute, 0.01% relative)`) — a mismatch is a hard
     error;
   - if infeasibility is claimed, cross-checks against `bks.tsv`'s expected
     status — a false infeasibility claim is a hard error.
3. Prints colored pass/fail progress per instance, then a summary; full Cbc
   log + validator output is printed for every failure.

The dedicated CI workflow (`.github/workflows/sanity-tests.yml` in Cbc)
currently runs on pushes/PRs to `next`, not `master`. Run the relevant regression
tests locally for `master` changes; changing the workspace's development branch
does not change that workflow's triggers.

### Testing the C interface directly — `mip-c-solve`

`Cbc/test/mip-c-solve.cpp` (built via `Cbc/test/Makefile.am`, binary
`Cbc/test/mip-c-solve`) drives a MIP solve **purely through Cbc's C API**
(`Cbc_C_Interface.h` — `Cbc_newModel`/`Cbc_readMps`/`Cbc_readLp`,
`Cbc_setMaximumSeconds`/`Cbc_setMaximumNodes`, `Cbc_solve`, then
`Cbc_status`/`Cbc_isProvenOptimal`/`Cbc_getObjValue`/`Cbc_bestSolution`/
`Cbc_savedSolution`/...), so it doubles as a quick way to confirm the C
interface behaves the same as the `cbc` command line for a given instance.
It reports the whole solution pool's feasibility/objective consistency and,
when a best-known reference is available, cross-checks optimality claims
against it. Two invocation forms:

```sh
# Generic form — any MPS/MPS.gz/LP file, explicit limits, no lookup:
Cbc/test/mip-c-solve <instanceFileName> <timeLimit> <nodesLimit>
# e.g. mimicking `cbc file.mps.gz -sec 30 -maxNodes 5000 -solve`:
Cbc/test/mip-c-solve myinstance.mps.gz 30 5000

# mip-sanity-data instance-name form — applies limits.tsv/bks.tsv automatically:
Cbc/test/mip-c-solve 10teams
```

`nodesLimit` of `0` means unlimited. See `mip-c-solve --help` for the full
option list (`--threads`, `--log-level`, `--verbose`, `--expected-status`,
`--expected-obj`, `--data-dir`, ...). Exit code `0` = OK, `1` = a
feasibility/objective/optimality mismatch was found, `2` = usage/file error.

### Checking for regressions/improvements — `./compare-results`

`./test` always saves a per-instance results table to a TSV file — default
`Cbc/test/sanity-results/results.tsv`, overridable with
`--results-tsv=PATH` — with columns `instance status elapsed_s nodes
gap_pct is_optimal obj bound` (`status` is the validator outcome:
PASS/FAIL/OVERTIME/ERROR; `is_optimal` is 1 only for a confirmed/validated
optimum). **Whenever you implement a solver change (new cut, heuristic,
branching rule, etc.), always benchmark it against a baseline** using
`./compare-results` (a symlink to `Cbc/test/compare-mip-sanity-results`):

```sh
./test --results-tsv=/tmp/baseline.tsv        # run the suite before your change
# ...implement the change, rebuild with ./build...
./test --results-tsv=/tmp/after.tsv           # run the suite again after
./compare-results /tmp/baseline.tsv /tmp/after.tsv
```

`compare-results` prints an aggregate table (Passed/Failed/Overtime/Error
counts, confirmed-optimal count, average gap — each with a baseline/new/delta
column) plus a per-instance breakdown:
- **Regressions** — any instance whose validated status got strictly worse
  (e.g. `PASS -> FAIL/OVERTIME/ERROR`), or whose gap widened by more than
  `--gap-tol` (default `0.01` percentage points). This is what to watch for:
  more errors/overtimes, or wider gaps, indicate the change hurt performance
  or correctness.
- **Improvements** — the inverse: a status that got better, or a gap that
  narrowed by more than `--gap-tol`.

It exits `0` if no regressions were found and `1` otherwise, so it can gate
a script/CI step. Instances present in only one of the two files (e.g. after
`--update-data`, or when comparing a subset run against a full run) are
reported separately and excluded from the aggregate/per-instance comparison.
See `Cbc/test/compare-mip-sanity-results --help` for the full option list.

### Ranking N≥2 large-scale benchmark experiments — `./compare-benchmarks`

`./compare-benchmarks` (a symlink to `Cbc/test/compare_benchmarks.py`) is a
Python port of mipster's `compare_multi_experiments.py` data model, for
comparing **large-scale benchmark runs** (e.g. a full MIPLIB sweep, not just
`mip-sanity-data`) across two or more experiment directories — for example,
deciding between two solver parameter settings (`-trust 5` vs `-trust 10`):

```sh
./compare-benchmarks trust5=/path/to/exp_trust5 trust10=/path/to/exp_trust10
./compare-benchmarks --verify a=/path/to/before b=/path/to/after   # + data-quality cross-check
./compare-benchmarks --weights=my_weights.json a=... b=...          # tune cost weights
```

It auto-detects, per directory, either a mipster-style `summary.tsv` (self-
contained best-known-solution column) or cbc-workspace's own `./test`
`results.tsv` (BKS looked up from `Cbc/test/mip-sanity-data/bks.tsv`), then:

- **Classifies every run** into `OPTIMAL` / `INFEASIBLE_CONFIRMED` /
  `TIMEOUT_WITH_SOL` / `TIMEOUT_NO_SOL` / `OVERTIME` / `ERROR` / `WRONG`,
  trusting the harness's own `solution_found`/`proven_infeasible`/
  `timed_out` flags rather than "was an objective number printed" — Cbc
  still prints an objective line for a **fractional LP relaxation** when no
  integer-feasible solution was found ("Stopped ... (no integer solution -
  continuous used)"), so that check alone is not reliable. `--verify`
  cross-checks these flags against each other and warns on any
  inconsistency (a problem with the *input files*, not with Cbc).
- **Computes primal gap and dual gap against BKS separately** (never
  folded into one number): primal = objective vs BKS, dual = dual bound vs
  BKS — a run with a great incumbent but a weak proof, or vice versa, looks
  very different under the two.
- **Assigns a cost per instance and ranks the experiments** by average
  cost (lower = better; ties broken by confirmed-optimal/-infeasible
  count). Costs are **not hardcoded** — they come from
  `Cbc/test/compare_benchmarks_weights.json` (`cost_solved`, `gap_cap`,
  `cost_no_solution`, `cost_overtime`, `cost_error`, `cost_wrong`), so you
  can re-run with `--weights=<file>` to see how sensitive a ranking is to,
  e.g., how harshly "no solution found" is penalized relative to a real
  gap, without touching any code.
- Prints a per-experiment ranking table and a "biggest cost divergence"
  instance spotlight (`--top-n`, default 20).

`Cbc/test/compare_benchmarks_selftest.py` (`python3
Cbc/test/compare_benchmarks_selftest.py`) unit-tests the classification/gap/
cost logic against constructed edge cases (the fractional-relaxation trap
above, an `OVERTIME` run with a transient-but-never-persisted incumbent, a
validator-caught wrong answer) and, when a real large-scale benchmark
experiment directory is present on the machine, cross-checks its own
`n_solved` count against that experiment's independently-computed
`report.txt` "solved/proved" line. See `./compare-benchmarks --help` (or the
module docstring) for the full option list.

### Detailed time/efficiency breakdown for ONE experiment — `./stats-analysis`

`./stats-analysis` (a symlink to `Cbc/test/stats_analysis.py`) is a
from-scratch port of mipster's `stats_analysis.py`, for drilling into
**where the time went** inside a single benchmark experiment (as opposed to
`compare-benchmarks`, which ranks *N≥2* experiments against each other).
It reads the per-instance CSVs written by Cbc's own
`-csvStatistics <file> -writeStatistics` (`./test --cut-stats` writes these;
see `Cbc/src/CbcSolverStatistics.cpp`), either a single combined `stats.csv`
or a directory of per-instance `*.stats.csv` files (auto-combined):

```sh
./stats-analysis --outdir /path/to/exp_trust5/
./stats-analysis --statsfile /path/to/exp_trust5/stats.csv --top 20 --no-color
./stats-analysis --outdir /path/to/exp_trust5/ --cut-breakdown   # + per-instance table
```

⚠️ **This is NOT a drop-in port** — mipster's version targets its own Cbc
fork's stats-CSV schema, which differs from upstream Cbc's in ways that
required real adaptation, not just column renaming:

- **Cut generator columns are named `<GenName>_cuts`/`<GenName>_time`
  directly** (e.g. `Clique_cuts`, `Gomory(2)_time`) — no `cut_` prefix, no
  lowercasing, and **no `_calls`/`_avgnz` column exists at all** for any
  generator (mipster's fork has these; upstream Cbc's `CbcSolverStatistics`
  does not track them). `CUT_GENERATORS` in `stats_analysis.py` lists the
  17 canonical names `CbcSolverStatistics::writeCsv` always writes,
  independent of which generators actually fired for a given instance —
  keep this list in sync with `canonicalGeneratorNames()` in
  `Cbc/src/CbcSolverStatistics.cpp` if a generator is ever added/renamed
  there (the same list is separately hardcoded in bash in
  `run-mip-sanity-tests`'s `--cut-stats` aggregation — see below).
- **No per-heuristic data exists upstream at all** (no `heur_*_time/_sols/
  _execs` columns) — mipster's fork instruments individual heuristics;
  this Cbc build does not. Rather than silently reporting "0s used" (which
  would misleadingly imply heuristics are free), the Heuristics/Wasted-
  heuristics sections detect the absence of these columns and print an
  explicit "not available in this Cbc build" message; heuristic time is
  simply folded into the time-budget's "Other" bucket. The code still
  reads real `heur_*` columns if present, so a future Cbc build that adds
  this instrumentation is picked up automatically with zero code changes.
- **New "Presolve / tightening phases" section, not in mipster's version**,
  covering columns this Cbc build tracks that mipster's schema doesn't:
  conflict-graph construction (`cgraph_time`/`cgraph_density`), clique
  strengthening (`clqstr_extended`/`clqstr_dominated`/`clqstr_time`),
  coefficient tightening (`coefstr_changed`/`coefstr_rows`/`coefstr_time`),
  and row reduction (`rowred_fixed`/`rowred_duplicate`/`rowred_parallel`/
  `rowred_time`). These times are also folded into the time-budget
  breakdown as their own bucket (not absorbed into "Other"). Note some
  real older experiment directories (e.g. the `trust5`/`trust10` data used
  to validate this port) predate the `rowred_*` columns entirely — the
  loader treats genuinely-missing columns as 0 rather than erroring, so
  older stats.csv files still analyze cleanly, just without that phase's
  numbers broken out.
- **No `rich` dependency** — mipster's version renders its tables with the
  `rich` package (not installed in this environment); this port reimplements
  plain/ANSI-colored fixed-width tables itself (`Report`/`Colors` classes),
  matching the style already used by `compare_benchmarks.py`, so the only
  dependency is `pandas` (already required elsewhere in this repo).

This overlaps with, but does not duplicate, `run-mip-sanity-tests`'s own
`--cut-stats`/`cut-stats.tsv` aggregation (a bash/awk one-shot summary of
just the cut-generator columns, computed inline during a `./test` run for a
quick at-a-glance total): `stats_analysis.py` is the deeper, standalone,
re-runnable tool — full time-budget accounting across every phase, worst-
instance ranking, wasted-time detection with instance-level drill-down —
meant to be run separately, after the fact, against any stats.csv.

`Cbc/test/stats_analysis_selftest.py` (`python3
Cbc/test/stats_analysis_selftest.py`) unit-tests the column-handling edge
cases above (missing `rowred_*` columns, missing heuristic columns, the
`obj` "no solution" sentinel of `1.0e50` in `CbcSolverStatistics::obj`,
per-row wasted-cut-time detection) and, when the real trust5 experiment
directory is present on the machine, cross-checks that the time-budget
buckets sum back to the raw CSV's own `time` column total and that
`Probing` (this dataset's known largest cut-generator time consumer, per
manual inspection) ranks above `Gomory`. See `./stats-analysis --help` (or
the module docstring) for the full option list.

### Experiments on solver behaviour — primal-dual integral (PDI)

**The preferred metric for judging a change is the PDI, to be MINIMIZED
(lower is better).** Also track the **number of proven-optimal solves** (to be
MAXIMIZED) and the number of instances with no solution; a change should lower
the PDI without losing optimal solves.

`PDI = (1/T) · ∫₀ᵀ gap(t) dt`, the average gap over the time horizon `T`
(0 = optimal from the start, 2 = no incumbent the whole time). `gap(t)` is 2
with no incumbent, 1 with an incumbent but no dual bound (or bounds of opposite
sign), else `|p−d| / max(|p|,|d|)`; maximization is negated internally. It
rewards finding good solutions *early* and proving bounds *early*, which final
gap or solve time alone cannot. Figure: `Cbc/doc/pdi-explained.png` (made by
`cbc_pdi.py explain`): top = incumbent/bound over time, bottom = `gap(t)` with
the PDI area shaded.

Tool: `Cbc/test/cbc_pdi.py` (`run`, `analyze`, `compare`, `plot`, `explain`,
`credit`; see its docstring).

- **Horizon:** a proven-optimal/infeasible run has gap 0 after it ends; an
  early stop (node limit) *holds its last gap* until `T`; a run longer than `T`
  is truncated. To compare runs with different limits, `analyze --sec <T>` all
  of them with the same `T` (`compare` warns when horizons differ).
- **Event source:** `-progressCsv` is a consumer of `CbcEventHandler::progress`
  (also what drives the C `Cbc_setProgressCallback`, which can ask Cbc to stop;
  the old `Cbc_addProgrCallback` was removed): fired, serialised on the base
  model, on every incumbent, on a significant dual-bound change
  (`-progressMinChange`) and as a `tick` heartbeat after `-progressInterval`
  seconds (default 1, 0 disables) without either.
  It is complete for any `-threads` in current binaries. CSVs from older
  binaries can be thin with multiple threads, so `analyze --events auto`
  (default) reads the timestamped log for runs with `-threads` greater than 1.
  Use `--events csv` with `analyze` or `run-miplib-pdi` to force CSVs from
  current binaries. Do not mix sources when comparing.
- **Noise:** results under heavy parallelism are noisy (two identical controls
  differ by ≈0.0003 PDI; single instances can swing much more). For benchmark
  sets with hundreds of instances, run each binary/parameter setting once over
  the same instances; repeated full-set controls are not required by default.
  For small instance sets or ambiguous results, repeat with different
  `-randomCbcSeed`/`-randomSeed` values. Use matching seeds for all variants.
  Do not trust per-class conclusions from classes with <~15 instances.
- **Method:** freeze the binaries (copy `cbc`) so later rebuilds do not alter
  running experiments; screen one-factor variants, combine winners, then
  confirm on the full set. Tune by class hierarchy: most specific
  `CbcProblemClassifier` class first, then broader. Keep every tuned value a
  user-overridable parameter with an `auto` default. Long, highly parallel runs
  belong on `hal`.

`cbc_pdi.py compare` reports both mean PDI and solve-time **SGM**. SGM uses
the standard 1-second shift, counts time to proof for optimal/infeasible runs,
and charges unresolved runs their common horizon `T`; compare experiments with
the same time limit and report the proven-optimal and no-solution counts too.

### Full MIPLIB experiments on hal

The full benchmark set is `/home/haroldo/inst/miplib/2017+spp` (404
`*.mps.gz` instances as of December 2026). Use `./run-miplib-pdi` to run
and analyze it; it writes per-instance logs/progress CSVs and `pdi.tsv`, then
reports mean PDI and solve SGM:

**Resource limits:** use `-maxNodes 15000000` per instance by default for
experiments to limit branch-and-bound tree growth and reduce the risk of
memory exhaustion. This is not a hard memory cap: monitor available RAM and
reduce concurrency if necessary. On `hal`, use a **5-hour (18000-second)
per-instance time limit** by default, since its cores are slower than typical
desktop cores. Keep both limits identical across compared settings.

```sh
./run-miplib-pdi --name rins-before --cbc /path/to/frozen/cbc \
  --sec 18000 --threads 4 --jobs 32 \
  --args "-randomSeed 1 -randomCbcSeed 1"
python3 Cbc/test/cbc_pdi.py compare \
  before=/home/haroldo/experiments/cbc/miplib/rins-before \
  after=/home/haroldo/experiments/cbc/miplib/rins-after
```

For long runs on `hal`, launch detached after creating the parent directory:

```sh
mkdir -p /home/haroldo/experiments/cbc/miplib
nohup ./run-miplib-pdi --name rins-after --cbc /path/to/frozen/cbc \
  --sec 18000 --threads 4 --jobs 32 \
  --args "-randomSeed 1 -randomCbcSeed 1" \
  > /home/haroldo/experiments/cbc/miplib/rins-after.driver.log 2>&1 </dev/null &
```

**Isolation is mandatory:** never build in or write experiment outputs under
`/home/haroldo/dev/cbc-workspace`; it may contain unrelated active work. Make a
fresh source/build tree under `/home/haroldo/experiments/cbc/<topic>`, apply
only the patch being tested, and install to a prefix inside that tree. Freeze
each resulting binary in a separate experiment directory before launching
runs. Use the same binary settings, seeds, thread count, node limit, and horizon
for before and after; default concurrency is 32 instances × 4 CBC threads
(up to 128 solver threads),
but lower `--jobs` if memory use requires it. Each `--name` must be new because
the runner refuses to reuse an existing output directory. Monitor the driver
log and per-instance progress files periodically.

**Memory-aware dispatch:** `./run-miplib-pdi --measure-memory` records each CBC
process's peak RSS in `resources/<instance>.tsv` (not separate child processes).
Build a reservations table from one or more measured experiments with
`python3 Cbc/test/cbc_pdi.py memory-estimates --factor 1.5 --out estimates.tsv EXP1 EXP2`.
Choose the factor for the experiment; a short run or timeout may underestimate
later memory growth. The table includes sample and partial-sample counts.
Pass `--memory-budget-gib`, `--memory-estimates estimates.tsv`,
`--unknown-memory-gib` and `--min-available-gib` together to use the Linux
memory-aware dispatcher instead of GNU parallel. It runs up to `--jobs`, admits
jobs only if their estimated reservations fit the budget and available-memory
reserve, and writes `dispatch.tsv` and per-minute live RSS, available-memory
and load-average samples in `memory-samples.tsv`;
the resolved estimates are in
`parallel-config.json`. Unknown instances use the explicitly provided estimate.
Reservations are **not caps**: running jobs can exceed them, and are not
stopped when memory falls. Monitor actual use and select conservative estimates.
The runner records the host and frozen binary checksum in `hardware.json`.
PDI runs do not independently validate solutions; perform validation separately.

On 2026-12-02, `hal` had 128 single-threaded Neoverse-N1 cores, 250 GiB RAM,
and no swap; `artemis` had 16 Ryzen 9950X3D2 cores / 32 logical CPUs, 91 GiB
RAM, and 8 GiB swap. Both have the 404-instance set and systemd user lingering.
These are shared machines: inspect current availability before a run. Do not
assume equivalent performance across hosts, and account for differing load and
dispatch when comparing PDI or SGM.

**Experiment sequences:** `Cbc/test/cbc_experiments.py` runs the first JSON
configuration as baseline, then each following configuration sequentially.
For example, after building `Cbc/test/cbc_validate_sol` and obtaining a
conservative estimates table, create a JSON manifest:

```json
{
  "binary": "/path/to/frozen/cbc",
  "validator": "/path/to/cbc_validate_sol",
  "data_dir": "/path/to/reference-data",
  "instances_dir": "/home/haroldo/inst/miplib/2017+spp",
  "output": "/home/haroldo/experiments/cbc/example-sequence",
  "seconds": 18000, "nodes": 15000000, "threads": 0, "jobs": 100,
  "memory": {
    "estimates": "/path/to/estimates.tsv",
    "budget_gib": 160, "unknown_gib": 20, "min_available_gib": 40
  },
  "common_args": ["-randomSeed", "1", "-randomCbcSeed", "1"],
  "configs": [
    {"name": "baseline", "args": ["-knapsackConflict", "off"]},
    {"name": "variant", "args": ["-knapsackConflict", "both"]}
  ]
}
```

Budget values above are illustrative, not validated recommendations.
For gradual, live-memory admission, add `"mode": "live"`,
`"max_large_jobs": 3`, `"resume_available_gib": 60` and
`"launch_interval_seconds": 1` to `memory`. In this mode, `budget_gib`
limits projected *additional* growth, not RSS already reflected in
`MemAvailable`. Each active worker reserves the greater of `unknown_gib` or
its estimate minus its current process-tree RSS; a new worker reserves its
full estimate. Estimates above `unknown_gib` identify suspected large jobs.
Admissions pause at `min_available_gib` and resume at `resume_available_gib`;
one job starts per interval. RSS is checked approximately once per second,
but even this mode cannot prevent sudden growth from exhausting memory.
Before reusing a manifest, regenerate per-instance estimates from completed
measured baseline and variant runs; use the maximum observed peak across
configurations with an explicit safety factor. Unknown/short-run estimates
are not reliable upper bounds. In the December 2026 knapsack sequence,
`ivu06-big` peaked near 33 GiB despite a 6 GiB estimate, the two large
protein-design instances peaked near 28/22 GiB despite 8 GiB estimates,
and `neos-631710` reached 19 GiB with the 1 GiB unknown estimate.

Do not diagnose underfilled concurrency from `MemAvailable` alone. The live
policy reserves at least `unknown_gib` of *future growth for every active
worker*, including workers already above their estimates. With 90 workers
and `unknown_gib=1`, that is at least 90 GiB in addition to the host reserve.
The knapsack sequence averaged about 87 active jobs while work was pending,
despite never falling below 83 GiB available; replaying the samples showed
the growth-reservation test, not the three-large-job cap, usually blocked
admission. Diagnose the blocking condition before changing limits.
`unknown_gib` also determines which estimates count as large jobs, so lowering
it changes more than the growth floor. Keep the host reserve and hysteresis
unless new measurements justify changing them. When monitoring growth,
compare samples from the same wave and PID, not only the instance name.

Set BLAS/OpenMP thread limits explicitly for serial benchmark waves, and
keep them unchanged across all configurations.
`data_dir/bks.tsv` must include `instance`, `status`, `objective`, `sense`
columns, with the sense supplied even when the objective is unknown. A
`best_known` reference is not assumed to be a proven optimum. Relative paths
resolve relative to the manifest. `instances` optionally lists selected names.
The manager checksums the selected MPS files, reference data, estimates,
binary, validator and runner; interleaves
high- and low-reservation instances; collects stats, solutions and peak RSS;
validates each solution; and writes `comparison.txt` plus per-instance
`instance-comparison.tsv`. `tightened` is CBC's root-after-cuts statistic,
and objective comparisons remain claims when a certified reference is absent.
By default it stops dispatching on failure but lets already-running jobs finish.
For independent benchmark waves, explicitly use `--continue-on-failure` to
preserve failed-instance markers, drain the current wave and attempt later
waves. Failures are not silently retried or converted to validated results;
an incomplete sequence still exits nonzero and withholds automatic comparison.
Infrastructure/checksum errors remain fatal. Resume
with `python3 Cbc/test/cbc_experiments.py MANIFEST --resume`; failed jobs
require `--resume --retry-failed`. Partial attempts are archived. Checksum
changes or altered completed artifacts block resumption. For a persistent
server launch, run the manager under a uniquely named `systemd-run --user`
unit and inspect its journal. Memory reservations are not hard limits, and
validation memory is not included in the solver RSS estimates. Shared
libraries and files referenced only by CBC arguments are not checksummed;
freeze and record those separately.

### Other projects

Each of the other 4 projects has its own test suite (`make check` / `test/`
directory, depending on the project). Run tests for a project after building
it, e.g.:
```sh
cd Osi/test && make -j$(nproc) && make test
```
Prefer testing the specific project(s) whose code changed rather than the whole
stack, unless the change is in a lower layer (`CoinUtils`, `Osi`, `Clp`) that could
affect everything downstream — in that case re-test all downstream projects too
(including Cbc's `./test`).

### Fetching "official" CI builds — `./fetch-ci-build`

`coin-or/Cbc`'s `next-release.yml` GitHub Actions workflow ("Next branch
release builds") builds relocatable `next`-branch binaries for 5 platforms
(Linux x86_64/aarch64, macOS arm64/x86_64, Windows x86_64) using **this
repo's own `config`/`package` scripts** (cloned at ref `main` inside the
workflow), so it's a convenient way to test against an "official",
independently-built binary — e.g. to confirm a `config`/`package` change
behaves the same in CI as it did locally, or to sanity-check a change without
doing a full local build.

```sh
./fetch-ci-build                       # trigger + wait + install to ~/prog/cbc-ci
./fetch-ci-build --prefix=/tmp/cbc-ci  # install elsewhere
./fetch-ci-build --no-trigger          # skip triggering; use the latest existing run
./fetch-ci-build --run-id=12345678     # fetch a specific already-completed run
./fetch-ci-build --dry-run             # show what would happen, do nothing
```

It: (a) triggers `next-release.yml` via `gh workflow run` (`workflow_dispatch`)
on `coin-or/Cbc@next`; (b) detects the local machine's OS/architecture and
polls **only the matching job** (not the full 5-platform matrix, so it
doesn't block on the slowest platform) until it completes; (c) downloads that
platform's artifact and installs it into `--prefix` (default `~/prog/cbc-ci`,
replaced wholesale on each run), recording provenance (run ID/URL, commit SHA,
fetch timestamp) in `<prefix>/.cbc-ci-build.info`. Requires `gh` (authenticated)
and `jq`. See `./fetch-ci-build --help` for the full option list
(`--repo`, `--workflow`, `--ref`, `--poll-interval`, `--timeout`, `--keep-tmp`).

## Code Formatting

`Cbc` (only — no other submodule currently has one) ships a `.clang-format`
file at its root (`Cbc/.clang-format`, WebKit-derived: 2-space indent, no
column limit, `SpacesInAngles: Always` so template args are written
`std::vector< std::pair< std::string, double > >`, etc.). This is the
project's canonical style, previously applied wholesale in commit
`8b713420` ("apply the formatting available in .clang-format for this
repository").

> ⚠️ **After any refactor that touches `Cbc/src/CbcSolver*` (or adds new
> files there), run `clang-format -i` over every changed file before
> committing** — manual edits/refactors drift from the config (missing
> angle-bracket spaces, inconsistent brace/indent style) and this has
> caused real inconsistency in the past. Example:
> ```sh
> cd Cbc
> clang-format -i src/CbcSolver.cpp src/CbcSolver.hpp src/CbcSolverHeuristics.cpp ...
> ```
> Formatting-only changes should be committed separately from functional
> changes, and validated with a rebuild + a quick `./test` subset (e.g.
> `./test 'bpc_*' 'kna*'`) to confirm the reformat didn't alter behavior.

## Benchmarking and improving cut generators

`BENCHMARKING-CUT-GENERATORS.md` documents the process for measuring and
improving a cut generator: dumping fixtures at the call site (preprocessed
matrix + optimal basis + the generator's auxiliary structures), replaying them
offline in a standalone benchmark instead of paying for a full CBC run per
experiment, and the metric hierarchy that decides whether a change helped —
**bound improvement on reoptimizing, never cut count**.

It is worth reading before optimizing any generator, because most of it is a
list of measurement traps that each produced a false result once: timing under
a parallel harness, probing a different structure than the real call site,
isolating a cost by changing a strategy, and comparing binaries that never
linked the change. Written from the `CglBKClique` work (2.99x on the slowest
fixture, byte-identical cuts) and generalised — the fixture format is
generator-agnostic apart from its payload, and the existing 357 preprocessed
instances plus 237 clique fixtures under `~/instances/miplib/2017+spp/` are
reusable as-is.

## Measuring and improving preprocessing

`PREPROCESSING.md` covers `CglPreProcess`: `-preprocTimes on` (time per
phase and per pass, with the LP objective after each pass), what the default
path actually runs, how to measure a change (paired timing, output
equivalence, root bound on the hard set), the traps that each produced a
false result once, and the open experiments on the per-pass LP re-solve.

## Set partitioning heuristic with slacks — SppGrasp

`SPP-GRASP.md` covers `CbcHeuristicSppGrasp` (`-sppGrasp`, `-sppGraspWork`,
`-sppGraspNoImprove`, `-sppGraspTime`).
It is a GRASP+LNS heuristic for set partitioning/packing models where every
partitioning row has a slack column (rmp*, eil*, ds, irp, ivu06). It runs on
the original model before preprocessing, because preprocessing destroys the
structure. When it applies, it switches the feasibility pump off unless the
user set `-feas`. Each call stops deterministically: after a work budget
(counted operations) or a number of LNS iterations without improvement;
the time limit is only a safety cap. The document also covers the offline tuning driver
`Cbc/test/spp-grasp-bench`, the tuning results, and open problems (rmp18).

## Conflict-aware knapsack covers — `-knapsackConflict`

`KNAPSACK-CONFLICT-COVER.md` covers the cover by disjoint cliques extension
of `CglKnapsackCover` (`-knapsackConflict off|post|pre|both`,
`-knapsackConflictTol`). Knapsack items whose literals form a clique are
merged into one virtual item with the lightest member's weight, and the
existing cover finders and lifting run unchanged on that virtual knapsack.
The document also covers the validation (unit test, exact Python-MIP oracle,
random knapsack-with-conflicts instances) and the results.

`-knapsackExtraCuts on` (default `off`, see `ROOT-FIXTURES.md`) adds root-only
ratio-greedy covers with Souli/GNS lifting from
`CglKnapsackCoverExperimental`. It is independent of `-knapsackConflict`; the
conflict settings apply to either knapsack generator.

## Debugging invalid cuts, false infeasibility, and missing optimal solutions

A distinct class of bug from ordinary crashes: a cut generator emits a row cut
that is mathematically wrong (cuts off a real, better-or-equal-feasible
solution) rather than merely a weak one. Symptoms range from Cbc reporting
`INFEASIBLE` on a known-feasible instance, to silently returning a suboptimal
"optimal" solution, to eventually hitting an internal `debugger->invalidCut()`
assertion. These bugs are almost always in a specific cut generator's
coefficient/rhs derivation (a sign error, an off-by-one in a tableau-row
substitution, a bound-selection mistake for a particular column-type
combination), not in `CbcModel`'s bookkeeping — so the goal of debugging is
always to isolate the exact cut, the exact call, and the exact
row/column indices involved, then re-derive the arithmetic by hand.

**`-debugCuts <reference.sol>` is the primary tool.** Passed on the `cbc`
command line alongside a known feasible/optimal solution file (same format as
`-mipstart`), it loads the reference solution, matches it to the model by
column NAME (so it survives preprocessing's renumbering — see
`CbcParam::DEBUGCUTS` in `CbcSolver.cpp`), and attaches an `OsiRowCutDebugger`
to the solver. From that point on, every `debugger->invalidCut()` check
already wired throughout `CbcModel.cpp`/`CbcCutGenerator.cpp`/`CbcNode.cpp`/
etc. (search either file for `invalidCut`) fires against this reference
solution, and CBC aborts (via `CoinAssert`) at the exact point an invalid cut
is generated — with the model state (row/column indices, coefficients)
inspectable at that point via a debugger or ad-hoc `printf`/`fprintf(stderr,
...)` instrumentation added temporarily to the offending generator.

**The reproduction is usually the expensive part, not the fix.** A hard
instance can take many minutes to hours of wall time to reach the specific
node/pass where the invalid cut fires, which makes iterating on a candidate
fix (edit → rebuild → rerun → wait → inspect) prohibitively slow if done
against the full `cbc` command line every time. **Use the root-fixture
infrastructure (`ROOT-FIXTURES.md`) to make this instant instead** —
**but only once pre-processing itself has been ruled out as the source.**
A root fixture captures the state *after* `CglPreProcess` has already run
(bound tightening, row reduction, clique/coefficient strengthening, ...), and
`mip-root-replay` never re-executes any of it — so if the bug could plausibly
be a bad transformation *inside* pre-processing (rather than in a cut
generator called afterwards), a fixture-based replay is structurally blind to
it: it starts from a state already downstream of the suspect code. Confirm
first (e.g. by re-running the real `cbc -debugCuts` command line with
`-preprocess off` to see whether the invalid-cut/false-infeasibility symptom
survives without pre-processing, or by instrumenting `CglPreProcess` directly
against the reference solution) that the bug reproduces with pre-processing's
output otherwise intact, before reaching for the fixture/replay shortcut.
Once that is established:

1. Build a `-DCBC_DUMP_ROOT_FIXTURE`-enabled `cbc` (see `ROOT-FIXTURES.md`/
   `gen-root-fixtures` for the exact build incantation — do not leave this
   flag on the normal workspace binary).
2. Run it ONCE on the failing instance with `-debugCuts <reference.sol>
   -maxNodes 1 -solve -quit` (add `-lpMethod=racing -threads=N` and a
   generous `-sec` if the root LP itself is slow/ill-conditioned — see
   `gen-root-fixtures --pass2`'s defaults for numerically hard instances).
   This writes the usual root-fixture set (`.mps.gz`/`.bas`/`.sol`/`.ctype`/
   `.meta`) **plus a `.debugsol` sidecar** — the reference solution's values
   in the exact preprocessed column order the fixture uses, captured directly
   from `OsiRowCutDebugger::optimalSolution()` via
   `cbcRootFixtureWriteDebugSol()` in `CbcRootFixtureDump.hpp`. This sidecar
   is written automatically whenever `-debugCuts` was active on the dumping
   run; it is silently skipped (not an error) otherwise.
3. Rebuild the normal (non-dump) `cbc` immediately after, so the workspace
   binary is never left with dump code enabled.
4. Replay with `Cbc/test/mip-root-replay <instance> --nodes=<N> --no-heur
   --log=2`. `mip-root-replay` auto-detects the `.debugsol` sidecar and
   calls `si.activateRowCutDebugger(values)` on the loaded fixture's solver
   *before* building the `CbcModel` around it (the debugger is carried
   through via `OsiSolverInterface`'s copy constructor) — so every
   `invalidCut()` check already in `CbcModel`/`CbcCutGenerator`/`CbcNode`
   fires exactly as it would on the real solve, at whatever pass/node the
   bug is at, in a fraction of the original wall time (no re-preprocessing,
   no re-solving the root LP, heuristics skippable with `--no-heur`).
   Increase `--nodes` and re-run if the bug is deeper in the tree than the
   first replay reaches; the fixture only needs to be dumped once per
   instance and is reused for every subsequent replay/candidate fix.
5. Once the invalid cut reproduces, add temporary, targeted `fprintf(stderr,
   ...)` instrumentation inside the suspect generator (guarded by a
   locally-scoped macro, never committed) to print the exact row/column
   indices and coefficients at the point of construction, and re-derive the
   arithmetic by hand against the reference solution's values for those same
   columns — this is what actually finds the bug; the fixture/replay
   machinery only makes each iteration of that loop cheap.

**Mandatory before considering any candidate fix correct: full-suite
regression testing, not just the reproduction case.** A fix that resolves the
one observed invalid cut can still be mathematically wrong and silently break
many other cuts elsewhere (this happened once already — a fix that appeared
correct for the reproduction case caused 30 regressions across
`mip-sanity-data` when tested properly). Always: build a true "before"
baseline (revert the fix, rebuild, run the full `./test` suite), apply the
fix, rebuild, run the full suite again, and compare — never trust a fix based
on the single reproduction case or a subset of instances alone. See
`./compare-results` for automating this comparison.

## Related Work

This workspace complements — but is independent from — `h-g-s/mipster`, a separate
monorepo fork of Cbc (with CoinUtils/Clp/Cgl embedded and rebranded). Use
`cbc-workspace` for upstream COIN-OR development on `master` branches; use `mipster`
for the divergent rebranded fork. Do not cross-apply MIPster-specific instructions
(e.g. `CbcSolver` API refactor, removed GLPK/ASL support) to the upstream Cbc code
here — they do not apply.
