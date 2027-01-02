# Hisab — Claude Code Instructions

## Project Identity

**Hisab** (Arabic: calculation/mathematics) — Higher math: linear algebra,
geometry, calculus, numerical methods, spatial structures, Lie groups,
differential geometry, symbolic algebra.

- **Type**: Cyrius library + CLI (math toolkit)
- **License**: GPL-3.0-only
- **Language**: Cyrius (sovereign systems language, compiled by cycc)
- **Toolchain**: Cyrius 6.7.24 (`cyrius.cyml: cyrius = "6.7.24"`)
- **Version**: SemVer, version file at `VERSION` (manifest pulls via `${file:VERSION}`)
- **Status**: kept elsewhere on purpose. Current numbers (suite counts, gates, toolchain,
  consumer pins) live in `docs/development/roadmap.md` § Current and § Consumers, the bundle size
  and compiler limits in `docs/development/dependency-watch.md`, and what each release changed
  and why in `CHANGELOG.md`. **This file holds durable rules only** — do not grow a release
  narrative here (its status line alone reached 95 KB and the file 117 KB before 3.3.0 trimmed it).

## Consumers

Repos pull `dist/hisab.cyr` SHA-locked, directly (`[deps.hisab]`) or transitively through another
dependency; their hisab tags and cyrius pins are in the roadmap's Consumers section. **Read their
`cyrius.cyml` files every release** rather than the paragraph about them, which has been wrong three
releases running. `grep -l '^\[deps\.hisab\]' ~/Repos/*/cyrius.cyml` finds the direct set and
`ls ~/Repos/*/lib/hisab.cyr` every repo carrying a copy (the `# Version:` header names it).

- A consumer compiles the bundle under **its own** cycc. **hisab ≥ 3.6.0 needs cyrius ≥ 6.7.23**
  (`vecval.cyr`'s `: f32` returns, which 6.7.22 refuses; the stdlib's `f64_fmod` / `f64_copysign` and
  ganita 1.5.1 need 6.7.22; 6.6.3 from 3.1.0 to 3.5.0). Build the regenerated bundle and a small
  cross-module program from scratch dirs pinned to every installed pin from 6.7.23 up, not only under
  hisab's pin: no warning on any. `check-miscompile.sh`'s `FLOOR_PIN`
  is the same number.
- Workarounds for compiler defects (`m3_mul_vec3`'s hoisted z tail) stay while a consumer that can
  compile the current bundle sits below the fix; their comments say why, not that they are required.
  A workaround for a defect fixed at or below the bundle's own floor protects no one: revert it, or
  keep it only for a reason its comment states (3.3.4 reverted `_cga_build_null_tbl`'s guard form).
- joshua is **not** a consumer — a Rust repo with no `cyrius.cyml`. kiran and hisab-mimamsa are Cyrius ports now and
  declare `[deps.hisab]`, as impetus and kana do (test-scoped). aethersafha is a Cyrius port
  too, but declares no `[deps.hisab]`. abaco calls hisab a sibling, not a dependency.

## Quick Start

```bash
cyrius deps                              # resolve [deps] into lib/ and cyrius.lock
cyrius lib sync                          # vendor the declared stdlib subset into lib/
cyrius build src/main.cyr build/hisab    # build CLI
cyrius test tests/hisab.tcyr             # run a test suite
cyrius bench tests/hisab.bcyr            # run benchmarks
cyrius fuzz                              # run fuzz harnesses (walks tests/, needs >= 6.5.6)
```

## Dependencies

- **Cyrius stdlib** — the 17 leaves in `cyrius.cyml [deps] stdlib`: `syscalls`, `string`,
  `alloc`, `str`, `fmt`, `vec`, `io`, `args`, `assert`, `math`, `ganita`, `tagged`, `result`,
  `fnptr`, `bench`, `callback`, `sakshi`. `ganita` is the math umbrella — transcendentals plus the full
  `matrix`/`linalg` API; do **not** also list `matrix` or `linalg` (duplicate-definition
  collisions). `math` stays for clamp/lerp/min/max/sign, the polyfills and the f64 constants, and
  supplies `f64_le`/`f64_ge`/`f64_trunc` to consumers on cyrius ≤ 6.6.12 (compiler builtins and
  reserved names from 6.6.13). `result` is required since 3.0.0 (`Result<T, E>`).
- **sakshi** — structured logging (first-party), declared as a stdlib **leaf**. Nothing in hisab
  calls it; keep the dependency anyway, but never as a `[deps.sakshi]` package: a package of that
  name makes every consumer that also uses the leaf (`log`, sandhi) resolve with "refusing to
  overwrite stdlib leaf 'sakshi'", which only hisab can silence (3.4.2).

No external deps. No FFI. No libc. All first-party, pinned in
`cyrius.cyml` and SHA-locked in `cyrius.lock`.

## Layout

```
src/main.cyr         — CLI smoke binary (prints version, exits — does NOT
                       include the library; library coverage is in tests/)
src/*.cyr            — the 38 math modules and heap.cyr (the library source).
                       Self-contained (no `include` lines); stdlib resolves via [deps] stdlib
src/heap.cyr         — the allocation scope, second in [lib]: every allocation in
                       src/ goes through hisab_alloc / hisab_vec_new / hisab_allocator(),
                       so a caller's hisab_alloc_scope(al) contains it (3.4.2)
src/visibility.cyr   — one `private` line, FIRST in [lib], so the bundle refuses
                       every non-`public` name. The suites never include it, so
                       they keep white-box access to module internals
lib/                 — vendored stdlib + first-party deps ONLY — no project source.
                       `cyrius lib sync` vendors the declared stdlib subset
                       (sakshi included); `cyrius deps` writes the lock
dist/hisab.cyr       — the full 39-module distlib bundle, regenerated by
                       `cyrius distlib`. Consumers pull this single file via
                       [deps.hisab] modules = ["dist/hisab.cyr"]. Since cyrius 6.6.18
                       it opens with a `# Requires` block of `include "lib/<leaf>.cyr"`
                       lines for the leaves its compile-verify proves it needs
dist/hisab.deps      — sidecar naming those leaves (9, not the manifest's 17); written
                       by `cyrius distlib`, read by a consumer's `cyrius deps`; tracked
examples/            — small demos (basic_math.cyr)
tests/
  hisab.tcyr         — primary assertion suite
  foundation.tcyr    — vec/quat/mat foundations
  modules.tcyr       — per-module coverage (first part)
  modules_b.tcyr     — per-module coverage (second part; split from modules in 3.3.4
                       to stay under cyrlint/cyrfmt's 1028 KB input cap)
  modules_c.tcyr     — per-module coverage (third part; split from modules_b in 3.3.7)
  modules_d.tcyr     — per-module coverage (fourth part: the 3.5.0 repairs, one block per area)
  modules_e.tcyr     — per-module coverage (fifth part: bspline, the triangulation that keeps given edges,
                       orient3d_sign). Short and quick: it includes only what it tests
  edge_cases.tcyr    — degenerate inputs, boundary values
  abuse.tcyr         — negative indices, zero/huge dims, non-conformable
                       operands, the designed-0 return, canary checks
  hisab.bcyr         — benchmark harness
  hisab.fcyr         — fuzz harness
docs/
  architecture/      — module map, math reference
  development/       — roadmap, threat model, dep watch, port audit, issues
  guides/            — testing, 3.0 migration
  audit/             — dated audit reports
scripts/
  bench-history.sh   — run tests/hisab.bcyr, append CSV rows, rebuild benchmarks.md
  check-constants.sh — decode + verify every hand-encoded hex f64 in src/
  check-measurements.sh — every measurement-shaped claim in a comment carries
                       a [measured: …] provenance marker
  measurement-baseline.txt — per-file unmarked-claim counts (ratchet floor)
  check-public-surface.sh — flips every module `private` in a scratch copy and
                       proves the `public` annotations complete and exact
  check-result-migration.sh — no Result-returning call sits in argument position
  check-doc-blocks.sh — every public fn has a comment block (doc-blocks-baseline.txt
                       is the ratchet floor, and names no file since 3.4.1)
  check-heap-globals.sh — no module global keeps a pointer into the heap across calls;
                       its ALLOW table says why each kept value is safe
  check-miscompile.sh — compiles the bundle under consumer pins and disassembles it for
                       a frame slot read and never written (in CI since 3.5.0;
                       `--list-pins` names the toolchains it needs)
  check-test-names.sh — a top-level name in a test harness means one thing: no fn twice,
                       no fn sharing a value's name, no repeat in the declaration zone, no
                       fn left reading a variable later code redeclared, no library name
                       replaced or shadowed unless its ALLOW says why
  check-overcommit.sh — reads vm.overcommit_memory before Test/Fuzz/Bench; in strict mode
                       fails where the commit room does not cover their measured peaks
  mutation-test.sh   — single-operator mutants of src/ in scratch copies; reports
                       survivors (not in CI)
  derive-cga-null-table.sh — re-derives the CGA null-basis table and its FNV
  version-bump.sh    — bump VERSION; checks src/main.cyr prints CYRIUS_PKG_VERSION;
                       prints the remaining steps (CHANGELOG header, distlib). The
                       user's tool: never run it unless the user asks
benchmarks.md        — rendered benchmark trend table (repo root; generated)
bench-history.csv    — benchmark regression history (repo root)
cyrius.cyml          — package manifest (toolchain pin, [lib], [deps])
cyrius.lock          — SHA256 lockfile
VERSION              — single source of truth for version
```

## Development Process

### P(-1): Scaffold Hardening (before any new features)

0. Read roadmap, CHANGELOG, and open issues — know what was intended before auditing what was built
1. Cleanliness sweep: `cyrius lint <file>`, `cyrius fmt <file> --check`, `cyrius vet src/main.cyr`
2. Test + benchmark sweep of existing code: `cyrius test tests/*.tcyr`, fuzz harnesses pass
3. Baseline benchmarks: `./scripts/bench-history.sh`
4. Internal deep review — gaps, optimizations, security, logging/errors, docs
5. External research — domain completeness, missing capabilities, best practices, world-class accuracy
6. Cleanliness re-check — must be clean after review
7. Additional tests/benchmarks from findings
8. Post-review benchmarks — prove the wins
9. Repeat if heavy

### Work Loop (continuous)

1. Work phase — new features, roadmap items, bug fixes
2. Cleanliness check: `cyrius lint <file>`, `cyrius fmt <file> --check`, `cyrius vet src/main.cyr`
3. Test + benchmark additions for new code
4. Run benchmarks: `./scripts/bench-history.sh`
5. Internal review — performance, memory, security, throughput, correctness
6. Cleanliness re-check — must be clean after audit
7. Deeper tests/benchmarks from audit observations
8. Run benchmarks again — prove the wins
9. If audit heavy → return to step 5
10. Documentation — update CHANGELOG, roadmap, docs
11. Version check — **the user decides every release and its number.** Never edit `VERSION`, add a
    `## [X.Y.Z]` CHANGELOG header, run `version-bump.sh` or tag on your own; record changes under
    `## [Unreleased]` and ask if a version question comes up. Once the user has set a version, check
    that VERSION matches the CHANGELOG header (cyrius.cyml auto-syncs via `${file:VERSION}`)
12. Return to step 1

### Task Sizing

- **Low/Medium effort**: batch freely — multiple items per work loop cycle
- **Large effort**: small bites only — break into sub-tasks, verify each before moving to the next
- **If unsure**: treat it as large

### Refactoring

- Refactor when the code tells you to — duplication, unclear boundaries, performance bottlenecks
- Never refactor speculatively. Wait for the third instance before extracting an abstraction
- Refactoring is part of the work loop, not a separate phase. If a review reveals structural issues, refactor before moving on
- Every refactor passes the same cleanliness + benchmark gates as new code

## Key Principles

- **Numbers don't lie.** Never claim a performance improvement without before/after benchmark numbers. The CSV history is the proof
- **Tests + benchmarks are the way.** Aim for 80%+ coverage
- **Own the stack.** First-party deps only — sakshi for logging, cyrius stdlib for everything else
- **No magic.** Every operation is measurable, auditable, traceable
- **Direct syscalls** — no libc wrappers
- **Manual struct layout** when needed — `alloc()` + `load64`/`store64` with named offset constants
- **Bump allocator** for long-lived data; **freelist** for individually-lifecycled data
- **Allocate through the scope.** In `src/`, allocate only with `hisab_alloc`, `hisab_vec_new`
  and an `_a` stdlib call given `hisab_allocator()`, never `alloc`, `vec_new`, `default_alloc` or a
  stdlib call that takes the global heap. Otherwise a caller's `hisab_alloc_scope` cannot contain
  it. `check-heap-globals.sh`'s scope rule refuses a direct one; `SCOPE_EXEMPT` names the three
  ganita calls the scope cannot reach (3.4.2; four until ganita 1.5.1)
- **str_builder** for formatting — avoid temporary allocations
- **Enums for constants** — an enum member is an immediate folded at compile time; a `var`
  global is a memory load needing a **relocation per reference** (the saving is in `fixup_table`
  and `code_size`, not in `var_table`). Check it with
  `CYRIUS_STATS=1 cyrius check --with-deps dist/hisab.cyr`
- **Source files only need project includes** — stdlib + first-party deps auto-resolve from `cyrius.cyml`
- **Every buffer is a contract**: a bare `var buf[N]` is N **bytes** in a function and N **i64 slots**
  (N·8 bytes) at top level — the language's documented, scope-dependent meaning (cyrius guide,
  "Arrays: byte vs slot sizing"). Say what you mean with `var a: T[N]`, exactly N·sizeof(T) in
  every scope: `u8[N]` for bytes, `i64[N]` for slots
- **Programs call `main()` at top level**: `var exit_code = main(); sys_exit_group(exit_code);`
  — `sys_exit_group`, never `syscall(60, …)`/`syscall(SYS_EXIT, …)`: SYS_EXIT ends only the
  *calling thread*. Test harnesses **clamp** first (`if (r > 0) { r = 1; }`) — `assert_summary()`
  returns the raw failure count and a wait status is 8 bits, so 256/512/768 failures would exit 0
- **`cyrius build` handles everything** — never shell out to `cycc` directly

## Rules learned the hard way

The pattern behind most of them: every defect of consequence was cheap to find and invisible because
nothing looked — in modules with no coverage, or behind gates nobody had aimed at their own output.
The release in parentheses holds the evidence in `CHANGELOG.md`.

**Measuring**
- **Check the probe before believing the probe.** A paired toolchain probe runs from a scratch dir
  whose `cyrius.cyml` pins the version under test — `versions/<v>/bin/cyrius` re-execs to the cwd's
  pin, and `cyrius build -v`'s `compiler:` line is the measurement (3.0.1). The tool shell is zsh,
  and `grep` there is a ugrep wrapper: never read `$?` after a pipe, quote `"${tag}:path"`, run a
  bash script's regexes under `bash -c`, use `grep -F` for literal code (`num_fft(`), and back every
  zero-count search with a positive control.
- **Measure the "before" on the tree that shipped** — the previous tag built in its own directory,
  never a model of it — and confirm the two binaries really differ (a `cd` persists between
  commands) (2.21.0, 2.22.0).
- **Write a number, a cost or a `[measured: …]` marker only after the run that produced it**, and
  state measured costs as plainly as wins (2.20.0, 2.22.0).
- **Fan-out work is not done until its failure count is checked.** A partial fan-out reads exactly
  like a complete one (30 of 41 agents lost once). Each finding is verified by an independent
  skeptic told to refute it; a finding reproduced but never verified is not acted on (2.11.1,
  2.14.0).
- **A number taken from a dependency is a measurement, and it goes stale silently** — compiler caps,
  `ALLOC_MAX`, ganita's accuracy. Re-derive it on every bump, from the tag (2.11.1, 2.11.3).
- **Performance claims need a same-boot, same-binary control.** Compare a row against its own
  spread, check the machine's load, never treat one adjacent run as a baseline, and register a new
  benchmark last (adding one shifted another by 31%). `floor_ns` changes with a reboot or a
  clocksource change. Never compare a per-op `net` against `floor_ns` — the floor is one clock pair
  and `bench_run` sizes batches so the clock is ~1% of the window (2.11.4, 2.19.0, 2.20.0, 3.2.2).
- **A correctness repair gets an A/B against the previous tag before release.** 3.3.0's
  overflow-free `mulmod` made `num_is_prime` 2.2x slower, and only the 80-row A/B showed it. The
  shipped form is faster than 3.2.2 (3.3.0).
- **For a quantity that diverges, report the median per bin, not the maximum**, and derive a test's
  tolerance on the exact sample sequence the test runs (2.18.0, 2.20.0).
- **A relative comparison is not a correctness test until it rejects NaN** — every f64 comparison
  involving NaN returns 0 (2.18.0).

**Testing**
- **Assert bit-exact values, never through `f64_to`** — it truncates, and 27% of assertion sites hid
  four defects that way (2.13.0). A zero's sign is part of its bits: compare with `f64_eq(x, 0)` only
  where the sign is incidental, and say so in the message (3.2.2).
- **Mutation-prove every new assertion**: prove the mutant is installed (grep for it), take the
  verdict from the suite's failure count (never the last output line), and verify the restore. A
  surviving mutant often points at a second defect; an equivalent one is recorded with its reason
  (2.12.0, 2.14.0). **Run the unmutated control first**: in 3.4.2 all 52 mutants read as killed
  because the suite under them did not compile. A mutant that stops compilation is invalid, not
  killed (3.4.2).
- **An assertion can be pinning hisab's own defect.** When a repair fails one, settle the true value
  independently — a closed form, continuity with a non-degenerate neighbour, a second code path —
  before changing either side (2.13.0, 2.14.0).
- **The author's tests inherit the author's list of cases.** Commission an independent enumeration
  for finished feature code, run a new feature's oracle (scale, finite differences, reverse vs
  forward) against the EXISTING primitives first, and interrogate every guard directly at the input
  where it fires — an oracle sweep skips the NaN samples where guards trigger (2.10.x, 2.11.0).
- **Precision fixtures use full mantissas**, never powers of two (x² becomes exact) or Pythagorean
  shapes (|(3,4)t| = 5t is exact). Build scale factors as `(1023 + e) << 52`, not `1 << k` — x86
  masks a shift count of 64 or more silently (2.20.0, 2.23.0).
- **A boundary fixture must sit ON the boundary.** At m = 3037000501, (m − 1)(m − 2) still fits
  in i64 and (m − 1)² does not, so a fast path one modulus too wide survived the first fixture (3.3.0).
- **A consequence test cannot see a defect the consequence smooths over** (a Krylov solve on 2I
  converges whatever the residual norm reads); test guards and helpers directly (2.17.0).
- **When a repair has several parts, mutate each separately**, and revert any part that moves no
  number (2.18.0, 2.21.0).
- **A gate that cannot fail is not a gate.** Plant a defect and watch each new gate fire before
  trusting it green. A grep or regex over `src/` declarations must accept the `public ` prefix
  (`^var` misses `public var`), strip comments before matching, and carry a population floor so an
  edit cannot empty it while it still reports N/N (2.9.2, 2.19.0, 3.1.0).
- **A test pinned to a dependency's defect fails when upstream repairs it** — or, if it compares
  through a tolerance, silently stops testing anything. Re-derive it and make the replacement
  discriminating (2.11.3, 2.11.4, 3.2.2).
- **A sweep proves only what it reaches.** Derive its depth from where the arithmetic flushes, not
  from the thresholds a repair might choose (2.14.0, 2.17.0).
- **A `Result` in argument position degrades to its tag**, and `Ok` = 0 = `HSB_ERR_NONE`, so
  `assert_eq(f(...), HSB_ERR_NONE)` builds clean and tests nothing. `check-result-migration.sh`
  guards it (3.0.0).

**Repairing**
- **Grep for the shape before sizing anything.** Roadmap rows undercounted their class seven
  releases running — one row named 2 sites and the grep found 51 (2.14.0–2.22.0).
- **Guard exactly what makes the operation fail, and nothing more.** A threshold that needs a scale
  chosen for it is the defect. A guard that returns a plausible answer (the identity, 0, (0,1,0)) is
  the fabricated-answer class `complex.cyr` has tracked since 2.6.14. The order of the guard is the
  guard (2.10.2, 2.14.0–2.17.0).
- **Repair recipes that held**: never form a norm as a naive sum of squares (it flushes below
  ~2^-511 and overflows above ~2^511 — scale by the largest component, or use Smith's algorithm for
  complex division); recover a small angle with `atan2` of the sine, never `acos` of a cosine near
  1; a BOUNDED numerator needs an exact-zero test; a sort comparator must be exact (epsilon-equality
  is not transitive); sparsity is structural and convexity is a sign; a threshold's degree must
  match the quantity's (a squared cross product is degree four) (2.14.0–2.17.0).
- **NaN-safe guard shapes**: a zero test is `f64_eq(x, 0)` — `f64_gt(x, 0) == 0` is TRUE for NaN.
  A non-finite guard is one `f64_lt(|x|, +Inf) == 0`, which catches ±Inf and NaN together; do not
  split it (2.18.0, 2.22.0).
- **Caller-sized allocations are guarded against a DERIVED bound before allocating** —
  `VEC_CAP_MAX`, `ALLOC_MAX / 8`, `(ALLOC_MAX / 8) / m` written as a division — returning the
  designed-0 handle or an `Err`, never crashing or writing silently. Bound the loop that writes
  first, and give a canary an n that reaches PAST the buffer (2.12.0).
- **Repair both sides of a pair** — a guard fixed on one side only is a new defect (2.18.0).
- **A public name whose meaning changes is retired, not redefined**, because consumers compile under
  their own pins (2.11.5).
- **A repair that moves no number points at a second defect** (2.17.0, 2.18.0).
- **Repair in the release that finds it — and the user decides anything that is not repaired.** Report
  what needs its own before/after or is blocked upstream to the user with its evidence; whether it is
  deferred or filed, and where, is theirs to decide. Never file or defer one on your own.

**Toolchain**
- **The user decides when the toolchain pin moves and to which version — never bump it unasked.**
  **Bump procedure**, once asked: capture every suite's output under the old pin first; set the pin;
  `cyrius lib sync` (the declared subset — never `--full`); `cyrius deps`; byte-compare every
  `lib/*.cyr` against the cyrius **tag** (`git -C ~/Repos/cyrius show "<pin>:lib/<f>"`) and
  `sakshi.cyr` against its tag's `dist/` — never against `~/.cyrius/versions/<pin>/lib`, which is
  mutable, and never old pin against new pin; `cyrius deps --verify`; diff the suites' output;
  diff the comment-stripped bodies of every changed stdlib function hisab calls (same-arity
  redefinitions are invisible to a build); re-derive the compiler caps (`dependency-watch.md`); read
  the consumers' manifests; re-run each open upstream filing's repro from pinned dirs (3.0.1, 3.2.2).
- **Never swap a vendored `lib/` file in place for an experiment**: a bare `cyrius build` re-vendors
  any file whose hash mismatches `cyrius.lock`, silently. Include a renamed copy explicitly and
  confirm from the instrument's own output which variant ran (3.2.1).
- **Ask the user before filing anything.** A language, compiler, stdlib or ganita problem is reported
  to the user with its repro first; nothing is filed — upstream or in hisab — until they approve.
  Once approved, upstream defects are filed upstream with a self-proving repro: cyrius in
  `~/Repos/cyrius/docs/development/issues/`, ganita in `~/Repos/ganita/docs/development/issues/`.
  hisab keeps only a record of its exposure in `docs/development/issues/`. When a bump fixes one,
  close it here with a paired before/after — the upstream agents never edit hisab.
- **A first-bad-version is evidence about visibility, not origin** (2.11.5).
- **`iv_add`, `iv_sub`, `iv_mul` are reserved SIMD intrinsic names** — `modules.tcyr`'s
  `iv_sum`/`iv_diff`/`iv_prod` rename is load-bearing; never revert it (2.6.9).
- **`cyrius fmt <file>` rewrites in place** (since 6.5.28): `fmt f > tmp && mv tmp f` truncates the
  file to 0 bytes. Check with `cyrius fmt <file> --check`, which signals through its exit code.

**Language**
- **`var buf[N]` is a value — pass `&buf` where a pointer is expected.** A bare `buf` passes its first
  8 bytes as an address. Before filing a toolchain defect, check how `lib/` writes the same
  construct: the stdlib is the specification (2.10.2).
- **cycc's `#inline` takes at most 2 parameters**, so a 3+-parameter helper is a real call/ret.
  Don't route hot inner loops through one, or extract one from a hot loop, without benchmark numbers
  — the deprecated 3- and 4-arg `mat_*` forwarders cost the SVD and eigen loops 28% (2.11.4).
- **`f64v_axpy` / `f64v_fmadd` are not bit-identical across targets**: mul+add on x86, a fused `fmla`
  on aarch64. Don't use them where a SIMD path must match its scalar form; no test here can catch
  it (3.2.0).

**Documents**
- **A comment, filing or doc sentence is a claim like any other.** Check it against the code; a
  stale "this workaround is required" or a wrong call graph costs the next reader the same
  investigation twice.
- **A table that says "derived and verified" is re-derived whenever its inputs change.** The
  include table in `overview.md` was wrong in five rows when 3.3.0 re-derived it by compilation
  (3.3.0).
- **Manifests are not ledgers, and neither is this file.** `cyrius.cyml` says what a section is and
  why its order matters; standing measurements go to `dependency-watch.md`, history to CHANGELOG.

## CI / Release

- **Toolchain pin**: `cyrius = "6.7.24"` in `cyrius.cyml`. CI and release both grep the manifest;
  no versions are hardcoded in YAML
- **Toolchain install**: both workflows pipe the pin into the **upstream installer**
  (`curl -sSf .../cyrius/main/scripts/install.sh | CYRIUS_VERSION="$PIN" sh`), which verifies the
  `.sha256` fail-closed and an Ed25519 signature over `SHA256SUMS`. **Never hand-roll the tarball
  extraction.** A verify step then asserts `cyrius version` equals the pin and
  `~/.cyrius/versions/<pin>/lib` exists
- **Tag filter**: release triggers on tags `v[0-9]+.[0-9]+.[0-9]+` and `[0-9]+.[0-9]+.[0-9]+` (with or
  without a `v` prefix)
- **Version gates**: release asserts `VERSION == git tag`. CI's docs job asserts the manifest pulls
  `${file:VERSION}`, `CHANGELOG.md` carries a literal `## [$VERSION]` header (`grep -qF --`, so it
  cannot match a number elsewhere), `src/main.cyr` prints `CYRIUS_PKG_VERSION` with no literal, and
  `dist/hisab.cyr`'s `# Version:` header matches. The build job runs `build/hisab` and compares its
  output to `VERSION`
- **Lint gate**: `cyrius lint <file>` over `src/`, `examples/` and every `tests/*.{tcyr,bcyr,fcyr}` —
  warnings are errors, and lint exits 0 with warnings, so CI's grep for `warn` lines is the
  load-bearing half. 120-character line limit
- **Fmt gate**: `cyrius fmt <file> --check` over the same set — drift is signalled by the exit code
  (the report goes to stdout); the file is not rewritten
- **Vet gate**: `cyrius vet src/main.cyr`
- **Constant gate**: `./scripts/check-constants.sh` (+ `--selftest`) decodes every hand-encoded hex
  f64 declaration in `src/` and checks it against its own comment. Run it after touching ANY constant.
  Since 3.5.0 it also reads function-local constants, fails a bare hex f64 with no comment unless
  `UNCOMMENTED_ALLOW` names it, and reads a hex f64 inside an expression whose trailing comment is,
  whole, one value; `EXPR_KNOWN` lists the disagreements found there and not yet settled
- **Public-surface gate**: `./scripts/check-public-surface.sh` flips all 39 modules `private` in a
  scratch copy and proves naming completeness (every non-`_` declaration `public`, no `_` one, and
  `_` names for the members of a non-public enum — enum constants carry no visibility in Cyrius),
  per-FILE internal completeness (not the bundle — it is one file, so `private` inside it can never
  fail), a generated consumer reaching every public item, every non-public item refused, the examples
  clean, and (since 3.3.0) that the SHIPPED `dist/hisab.cyr` carries its `private` marker ahead of
  every declaration, refuses a private read, and never puts a non-public declaration right after a
  `public enum` (cycc 6.6.2/6.6.3 export that slot). All claims read declarations through one
  comment- and string-stripping, brace-depth scanner — a line regex was bypassed seven ways. Probes
  are calls, never `&name`. **No module may reach another's `_` name** — a cross-module helper is
  public API with a real name
- **Result-migration gate**: `./scripts/check-result-migration.sh` (+ `--selftest`)
- **Bare-fncall gate** (inline in `ci.yml`, no script): no line in `src/` may start with a `fncallN(`
  statement. cycc 6.6.2–6.6.4 crash on a bare `fncallN` whose callee is a capturing closure, so bind
  the result (`var r = fncall3(...)`). 3.4.2's `num_cg` shipped two bare calls to CI because this
  gate has no script and was not run locally
- **Doc-block gate**: `./scripts/check-doc-blocks.sh --ratchet` (+ `--selftest`): every public fn
  has a comment block directly above it. It reads presence, not accuracy
- **Heap-pointer gate**: `./scripts/check-heap-globals.sh` (+ `--selftest`): a caller's `alloc_reset()`
  hands the first chunk out again, so no module global keeps a pointer into it across calls. A new
  global written a pointer, or a new reader of an allowed one, fails until its ALLOW entry is
  reasoned out. Since 3.4.2 it also enforces the scope rule (above): no direct global-heap stdlib
  call in `src/` outside `heap.cyr`
- **Distlib gate**: `cyrius distlib` regenerates `dist/hisab.cyr` **and** `dist/hisab.deps`; CI fails
  on drift in either. Run it after changing any `[lib]` module, `[lib]` itself, or `VERSION` (the
  bundle header is stamped from it)
- **Consumer-build, `#must_use` and duplicate-symbol gates**: `cyrius check --with-deps` on the bundle
  (and the examples), failing on a compile error, a discarded `#must_use` result (a *compiler*
  diagnostic lint cannot see) or a `duplicate symbol` / `duplicate fn` warning (a duplicate fn was
  invisible to the gate until 3.3.4, when hisab's `f64_tan` silently replaced ganita 1.2.11's)
- **CGA derivation gate**: `./scripts/derive-cga-null-table.sh`
- **Miscompile gate** (3.5.0): `./scripts/check-miscompile.sh` (+ `--selftest --require-controls`)
  builds the bundle as a consumer does under the floor pin 6.7.23 and the manifest pin and fails on a
  frame slot read and never written (3.4.0 shipped one, the octree_insert crash). CI installs the
  pins `--list-pins` prints beside the manifest pin, unactivated, through the same verified installer
- **Test-names gate** (3.5.0): `./scripts/check-test-names.sh` (+ `--selftest`, which compiles the
  language rules it rests on, so it runs in the build job). A var redeclared after a harness's first
  statement is shadowing, the language's rule, and passes unless an earlier fn is reached after it
- **Overcommit gate** (3.5.0): `./scripts/check-overcommit.sh` (+ `--selftest`) says which
  `vm.overcommit_memory` mode the Test, Fuzz and Bench steps run under; in mode 2 it fails when
  `CommitLimit - Committed_AS` does not cover each step's measured peak (the bench harness's is the
  largest: it fills 50 grain chunks and never frees them; the figures are in `docs/guides/testing.md`)
- **Measurement gates**: every push to `main` and every pull request fails on a broken
  `[measured: …]` marker; pull requests also run
  `./scripts/check-measurements.sh --diff origin/<base>` (every measurement-shaped claim a branch adds
  to a comment names its source) and `--selftest`
- **Lock gate**: `cyrius deps --verify` against the committed `cyrius.lock`
- **Build/ELF, Test, Fuzz, Bench gates**: `cyrius build src/main.cyr build/hisab` plus the ELF magic;
  every `tests/*.tcyr`, `*.fcyr` and `*.bcyr` runs; the published per-suite counts in
  `docs/guides/testing.md` must match the live suites and sum to their total
- **Docs + security jobs**: README, CHANGELOG, VERSION, CONTRIBUTING, SECURITY, LICENSE and
  `cyrius.cyml` present, version consistency (above), and a scan for dangerous patterns in `src/`
- **Concurrency**: CI uses `cancel-in-progress: true` keyed on workflow + ref
- **Before calling CI green, run the workflow itself**: extract every `run:` block of
  `.github/workflows/ci.yml` and run each with `bash --noprofile --norc -eo pipefail`, with
  `RUNNER_TEMP` set to a scratch dir (the security scan writes there). A hand-picked list of the
  scripts above misses the inline steps (3.4.2). The dist-drift step diffs against git, so before a
  commit it reports the regenerated bundle as stale; that is expected

## DO NOT

- **Do not commit or push** — the user handles all git operations (commit, push, tag)
- **NEVER use `gh` CLI** — use `curl` to GitHub API only
- Do not add external dependencies — first-party only (sakshi + cyrius stdlib)
- Do not skip benchmarks before claiming performance improvements
- Do not skip fuzz verification before claiming a parser works
- Do not hardcode toolchain versions in CI YAML — read `cyrius.cyml`
- Do not commit `build/` — it's regenerated per-build
- Do not re-vendor stdlib or first-party deps into `src/` — `cyrius deps` (git deps) and
  `cyrius lib sync` (declared stdlib subset) manage `lib/`. Sync the declared subset, never a
  full snapshot — that over-vendors unused platform variants and breaks `deps --verify`
- Do not shell out to `cycc` directly — always go through `cyrius <subcommand>`
- Do not use `sys_system()` with unsanitized input — command injection risk

## Documentation Structure

```
Root files (required):
  README.md          — quick start, features, dependency stack, consumers, license
  CHANGELOG.md       — per-version changes (Added/Changed/Fixed/Removed)
  CLAUDE.md          — this file (development process, principles, DO NOTs)
  CONTRIBUTING.md    — fork, branch, cleanliness, PR workflow
  SECURITY.md        — supported versions, scope, reporting
  CODE_OF_CONDUCT.md — Contributor Covenant
  LICENSE            — GPL-3.0-only
  VERSION            — current semver
  cyrius.cyml        — package manifest (toolchain pin, deps, build)
  benchmarks.md      — rendered benchmark trend table (regenerated by
                       scripts/bench-history.sh; NOT hand-edited)
  bench-history.csv  — benchmark regression history, one row per run per
                       benchmark. The `stat` column names which statistic
                       `estimate_ns` holds; rows written before 2.9.2 have no
                       value there and are `max`

docs/ (required):
  doc-health.md      — living doc-currency ledger (fresh/stale/read-through/dated
                       per file); refreshed every release, not on each doc edit
  architecture/
    overview.md      — module map, data flow, consumers, dependency stack
    math.md          — (when applicable) mathematical reference for algorithms/formulas
  development/
    roadmap.md       — the open backlog + demand-gated/parked items, plus a short
                       Current section (counts, gates) and the Consumers table.
                       Completed work is removed at closeout, not struck through —
                       its record is CHANGELOG.md

docs/ (when earned — not scaffolded empty):
  adr/
    NNN-title.md     — architectural decision records (when non-obvious choices are made)
  development/
    threat-model.md  — attack surface, mitigations (when security-relevant)
    dependency-watch.md — deps to monitor for updates / CVEs
    port-audit.md    — Rust-era → Cyrius parity audit
    issues/          — one file per real bug (in-tree or upstream toolchain);
                       shipped ones move to issues/archived/
  guides/
    usage.md         — patterns, philosophy, code examples (NOT YET EARNED —
                       guides/ holds testing.md and migration-3.0.md; see doc-health.md)
    testing.md       — test count, coverage, testing patterns
  audit/
    YYYY-MM-DD.md    — dated audit reports (security, perf, correctness)
```

Benchmarks live at the repo root (`benchmarks.md`, `bench-history.csv`), not under
`docs/` — there is no `docs/benchmarks/`. Do not create a second benchmark surface. The one
exception is `docs/benchmarks-rust-v-cyrius.md`, a Rust-vs-Cyrius comparison whose Cyrius
column is copied from `bench-history.csv`.

ADR format:

```
# NNN — Title
## Status: Accepted/Superseded
## Context: Why this decision was needed
## Decision: What we chose
## Consequences: Trade-offs, what changes
```

## CHANGELOG Format

Follow [Keep a Changelog](https://keepachangelog.com/):

```markdown
# Changelog

## [Unreleased]
### Added — new features
### Changed — changes to existing features
### Fixed — bug fixes
### Removed — removed features
### Security — vulnerability fixes
### Performance — benchmark-proven improvements (include numbers)

## [X.Y.Z] - YYYY-MM-DD
### Added
- **module_name** — what was added and why
### Changed
- item: old behavior → new behavior
### Fixed
- issue description (root cause → fix)
### Performance
- benchmark_name: before → after (−XX%)
```

Rules:
- Every PR/commit that changes behavior gets a CHANGELOG entry
- Performance claims MUST include benchmark numbers
- Breaking changes get a **Breaking** section with migration guide
- Group by module when multiple changes in one release
- Link to ADR if a change was driven by an architectural decision
