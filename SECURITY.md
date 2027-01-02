# Security Policy

## Scope

Hisab is a pure mathematics library written in Cyrius providing linear algebra, geometry, calculus, numerical methods, automatic differentiation, symbolic algebra, interval arithmetic, and tensor operations. The core library performs no I/O, with one exception: `expr_eval` writes a warning to stderr on an undefined variable and on an unknown expression tag (the two `syscall(1, 2, …)` sites in `src/symbolic.cyr`'s `expr_eval`) instead of aborting — see the Symbolic eval row below. No network I/O, no filesystem access, no FFI, no libc.

## Attack Surface

| Area | Risk | Mitigation |
|------|------|------------|
| Allocation overflow | Integer overflow in `rows * cols * 8` could cause undersized allocation (CWE-190) | Overflow guards on tensor, complex-matrix, diffgeo allocations; dimension caps — pinned by regression tests (2026-05-29 audit). Stdlib `mat_new` gained its own upstream guard in **ganita 1.0.4** (cyrius 6.5.6 pin, hisab **2.6.11**) — rejects non-positive dims and element counts over 33,554,430, returning null — and that contract is now pinned by regression tests. Before 2.6.11 the vendored copy was stale at 1.0.3, where `mat_new(-5, 3)` segfaulted; hisab's own usage was mitigated throughout (dims taken from already-allocated matrices), and `mat_new_guarded` is retained as the stricter 16M-element entry point for untrusted dimensions |
| Numerical stability | Catastrophic cancellation, overflow | IEEE 754 f64 throughout; documented precision limits |
| Matrix decompositions | Division by near-zero pivot; a guard that FABRICATES a plausible answer instead of rejecting | Partial pivoting. ⚠ The `EPSILON_F64` threshold guards this row used to name were the defect: 2.14.0's census found **136 such guards, 97 confirmed wrong** (absolute thresholds against quantities in the caller's units), repaired across 2.14.0–2.15.0 onto exact or DBL_MIN-derived tests; the SVD/eigen Householder gates followed in 2.22.0–2.23.0. `docs/audit/2026-09-09-epsilon-census.md` |
| Iterative solvers | Non-convergence on adversarial input; a flushed norm reading as instant convergence | max_iter bounds; `Err(HSB_ERR_NO_CONVERGENCE)`. ⚠ 2.17.0 found every `norm < tol` test could fire on iteration one for a subnormal-scaled problem, returning `Ok` with `x0` — repaired with scale-safe norms |
| FFT | Invalid input length | Requires power-of-2 |
| Integration | Zero step count | `Err(HSB_ERR_ZERO_STEPS)` |
| GJK/EPA, MPR narrowphase | Non-convergence on degenerate shapes; an iteration cap that is not a work bound because the loop allocates | 64-iteration hard limits: `GJK_MAX_ITER` bounds GJK, MPR's portal search and the touch probe, and `EPA_MAX_ITER` bounds EPA's expansion (`_epa_refine`, where `mpr_penetration` also ends); an expansion that ends uncertified hands off to the direction polish (`_epa_polish`), at most `_EPA_POLISH_ITER` (128, private) rounds of at most four support calls. `GJK_MAX_ITER` and `EPA_MAX_ITER` are enum members since 3.5.0 (audit `K003`), so no consumer can rewrite them; through 3.4.2 they were `public var`, and `GJK_MAX_ITER = 0` from a consumer stopped GJK library-wide. (This row used to name `_COL_MAX_ITER`, MPR's own cap through 2.8.2; nothing read it from 2.8.3 on, and 3.3.2 deletes it.) The cap alone was not enough: `mpr_penetration`'s convergence test was **unsatisfiable for a body with interior**, so it burned all 64 iterations every call, and EPA's expansion loop was O(k²) — **8,576 face evaluations and 1.24 MB of never-freed arena per call** at the 2026-08-04 audit. Both rewritten 2.8.3. A first O(k²) repair was **rejected** in 2.8.2 despite hitting 812 evaluations / 99.6 KB, because its flood-fill visible-set search under-reports when rounding splits the visible region into disconnected components (239 of 47,134 cases; a cylinder-vs-rotated-box reproducer 40.7× too small). Arena growth is now pinned per support call by `tests/modules.tcyr` rather than by an absolute bound: `mpr_penetration` **293 B/call over 572 calls** (sibling `gjk_epa_3d` 296 over 552), byte-identical across five processes, sized so an injected 80 B/face/iteration leak overshoots by **123%** where the old absolute bound cleared it by 0.22% |
| Collision algorithms | OOB index / non-termination (convex hull, triangulation, Delaunay, half-edge) | All index access via `vec_get` (traps on OOB, no silent corruption); ear-clip `n*n` cap, half-edge one-ring 1000-step guard. Audited + covered in the 2.4.x arc |
| Sieve of Eratosthenes | Unbounded allocation | Capped at 10M elements |
| Division by zero | NaN/Inf propagation through complex, autodiff, transforms — and a guard that returns a fabricated finite answer instead | Guards on cx_div, cx_inv, dual_div, dual_sqrt, dual_ln, f64_fmod, world_to_screen, linearize_depth_reverse_z. ⚠ **The presence of a guard is not the same as a correct one**: 2.11.0 found four autodiff guards fabricating answers (`dual_div` returned (0,0) for `1/1e-13`; `dual_ln` tested `f64_abs(v)`, not ln's domain, so `ln(-5)` came back as NaN beside a **confident** -0.2 derivative; `dual_sqrt` took the root before its guard), repaired on the rule *guard exactly what makes the division fail and nothing more*. 2.11.1's audit then found the class at ~24 more sites, including `cx_div` returning exactly zero below \|z\| = 1e-12 — **closed 2.14.0–2.15.0**: `cx_div` is Smith's algorithm (no threshold can be right: over 401 decades 1e-12 fails 241, DBL_MIN 93, no guard at all 89, Smith 0), and the census repaired 96 more. Every guard named here has since been mutation-tested against a sweep to the arithmetic floor, not merely bracketed |
| Modular arithmetic | Overflow in multiplication for large moduli (CWE-190) | `num_mulmod` (public since 3.3.0, and what `num_pollard_rho` and `num_crt` call; `num_modpow` and `num_is_prime` call its unchecked core `_num_mulmod`) is exact for every modulus up to 2^63 − 1: the direct product up to m = 3037000500, the Russian-peasant doubling loop up to 2^62, and above that the same loop on an add-mod that never forms the sum. ⚠ Through 3.2.x the doubling loop ran at every modulus and wrapped once m > 2^62, so `num_is_prime` called the primes 2^63 − 25 and 2^62 + 135 composite — fixed in **3.3.0** with `num_crt`, `num_modinv` and `num_divisor_sigma` (threat model, CWE-190 row) |
| Symbolic eval | Process abort on undefined variable or unknown tag | Returns 0 with a stderr warning (no longer aborts) |
| Process-global state | Unsynchronised module globals that two threads calling into hisab can race on — not only Perlin's table | Single-threaded only; documented. The set: Perlin's permutation table and simplex noise's gradient table (static storage since 3.4.0, filled on first use and flagged ready only after the fill), einsum's static scratch (reset at every call), the Delaunay exact-path scratch behind `delaunay_2d` (cleared per call, shared, so a race can flip a sign), the collision entry points' per-call scale state (saved and restored around each call, so nesting is safe but threads are not) and, since 3.3.6, the enclosure-proof request, verdict and tetrahedron handed from one internal call to the next, `ivl_sin`'s cached fsin verdict, the CGA null-basis table (built on the first product; a race builds it twice) and EPA's polish counter (test instrumentation), since 3.3.7 the portal's separating-plane verdict and the CGA scalar-pair list (filled once from that table; a race fills it twice with the same values), since 3.4.0 the collision entry points' per-query support-scale cache and portal memo (saved and restored around each call, so nesting is safe but threads are not), and since 3.4.1 their refused-allocation flag and its static NaN stand-in, on the same terms, and since 3.4.2 the allocation scope: one per process, so a scope set on one thread is every thread's, and since 3.7.0 the tree, bindings and error code a `sym_solve` or `sym_solve_bracket` hands the root finder (five words, 0 again when it returns). Detail in the threat model's *Process-global state* row. Thread safety is demand-gated until a threaded consumer exists (roadmap *3.x.x — demand-gated*, audit `K005`) |
| Capped constructors | A designed `0` (null) return from a dimension cap being **stored through** by the caller (CWE-476) | Closed in two passes: **2.6.14** for `cmat_new`'s four callers and the BFGS/L-BFGS working-memory allocations (`_OPT_MAX_DIM = 4096`, new `HSB_ERR_ALLOC`); **2.7.0** for `cmat_add`/`sub`/`adjoint`/`scale`/`trace`, which `cmat_commutator` feeds directly. Pre-fix mutants exit **139 (SIGSEGV)** |
| Complex matrix multiply | Out-of-bounds read past `b`'s buffer when `cols(a) != rows(b)` (CWE-125) | Conformability check added 2.7.0 |
| Unbounded / non-terminating loops | Work bounds that do not actually bound work | `cmat_exp`'s scaling loop hung forever on a non-finite norm (`+Inf * 0.5 == +Inf`) — capped 2.7.0. Adaptive Simpson capped recursion *depth* but permitted 2^50 integrand evaluations, which a NaN integrand reached exactly — bounded 2.6.14 |
| Recursion depth on degenerate geometry | Coincident points/boxes collapsing a spatial split to one element per level | `kdtree_build` **SIGSEGV measured at 60,000** coincident points — fixed 2.6.14 (positional split). `_bvh_build_rec` was the unfixed sibling: not a crash but **O(n²)** build cost, a resource-exhaustion vector — fixed 2.7.0 (median split), **2.722 s → 15.5 ms** at n=4,000 |
| Spline evaluation | Negative indexing of the control-point array from an unvalidated `degree` | Fixed 2.6.14 — `degree` and control-point-count validation |
| NaN acceptance | A NaN comparing false against every ordered test being read as "passed the check" | `_opt_armijo` accepted a NaN objective as a valid step and propagated it into `x` for three solvers — fixed 2.6.14 (requires `f_new == f_new` first). `geo_ray_capsule` returned NaN for an axis-parallel ray — fixed 2.7.0 |
| Collision query completeness | A query that silently under-reports, or answers with a wrong sign, is worse than one that errors | `time_of_impact` capped its search at 0.64 units of relative travel regardless of `max_t` — a **false negative**. The 2.7.0 step budget spanning the full horizon did not close the class: 2.8.3 found the function still a fixed-step **sampler** walking `t` in equal steps against a *boolean* overlap test, and a boolean carries no information about separation, so the step could only come from the horizon while the overlap window in `t` is only ~`2R/‖v_rel‖` wide. Replaced 2.8.3 with real conservative advancement over a new GJK **distance** sub-algorithm (Voronoi-region simplex closest point). Since 3.3.6 `gjk_intersect_3d` / `gjk_epa_3d` answer shallow overlaps where GJK cycles by proving the origin enclosed from support points, which **assumes the caller's support function is accurate to 2^-46 of the shapes' largest coordinate**; a noisier support can turn a separated near-tangent pair into a contact (the premise is stated at the support-function contract and in the threat model) |
| Narrowphase depth as a wrong answer | A penetration depth that is wrong — frequently negative — is consumed as a physics impulse | `mpr_penetration` refined against a portal whose `v0` is the **interior** point, so its plane passed through the inside of the Minkowski difference and its distance from the origin was not a depth. `mpr_intersect` had false positives from the same root cause; EPA kept coplanar faces while removing their neighbours and used an **absolute** convergence test unreachable at scene scale; GJK's degeneracy tests were absolute on a *squared* length. Fixed 2.8.3, measured against an exact reference (15-axis OBB SAT in `Fractions`, closed forms, independent Nelder-Mead) over 862 configurations in 35 shape classes: `mpr_penetration` **66/455 (216 wrong sign) → 862/862**, `gjk_epa_3d` 415/455 → 862/862, `mpr_intersect` 9 false positives → **0**. Worst relative error after: **1.6e-9**. `gjk_intersect_3d` was the remaining sibling — 134 genuine interior overlaps missed against an exact-rational reference over 4,386 evaluations — closed 2.9.0 at 0 missed, 0 sibling disagreement. The cost is on the no-hit path: **+62% (box) / +57% (sphere)** by a same-binary ABBA on cycc 6.6.2 (`docs/audit/2026-09-09-roadmap-verification.md`), +62% / +58% on 6.6.12 (audit `D041`); 2.9.0's "+55% median" understated it |
| Out-parameter conformance | An out-param whose dimensions are never checked, written through a stride taken from that same out-param — an out-of-bounds write **under a success return code** (CWE-787) | `cqr_decompose` documents `out_R` as `m x n` but nothing checked it, and `cmat_set` takes its stride from `out_R`'s *own* column count, so the `m x m` buffer a caller sizing for a square decomposition allocates took a store past the end for every `j >= m`. Measured on a 2x3 A filled 1..6 into a 2x2 `out_R`: **returns 0 (`HSB_ERR_NONE`) with 2 of 8 guard slots clobbered** — the 16 bytes immediately after the data buffer — where the square 2x2 control over the same code path clobbers 0 of 8. Fixed 2.8.3: `out_Q` (`m x m`) and `out_R` (`m x n`) are both checked, and all three handles are null-checked before any dimension is read (separately a SIGSEGV — `cmat_rows(0)` is `load64(0)`, and `cmat_new` returns its designed `0` above `_CMAT_MAX_ELEMS`). The **shape is rejected, not coerced**; the rectangular case is handled, not rejected. `tests/abuse.tcyr`'s canary group now reads the overrun as a test failure (`got 2, expected 0`) rather than as luck |
| Unwritten out-parameters | A return path that leaves an out-param untouched publishes the zero page into the caller's slot — `alloc()` hands back zeroed memory, so the caller holds a NULL `HVec3` that faults on its first accessor (CWE-476) | `gjk_epa_3d` and `time_of_impact` (two paths) fixed 2.8.3; the sibling `mpr_penetration` was missed and fixed **2.9.1**, on every `0` return. Demonstrated rather than assumed: against the pre-2.9.1 body the new tangency group does not merely fail, it **aborts the suite** on exactly that read. Every path now writes a defined placeholder normal and depth 0, documented as a placeholder rather than a contact normal |

## Known Limitations

- `num_modpow` is NOT constant-time. Do not use for cryptographic applications.
- `eigen_symmetric` wraps ganita's Jacobi eigensolver, `ganita_mat_eigen_sym`: O(n³) typical and
  O(n⁴) worst within ganita's budget of 100·n² rotations (ganita 1.2.3+, in every cyrius pin from
  6.6.1). This line used to say "O(n^5) worst case, not suitable for n > 50"; ganita documents
  O(n⁴) only through 1.2.2, and no size threshold has been measured. `eigen_qr`
  (`linalg_precision`) is the O(n³) Householder + implicit-QR alternative.
- `svd_compute_checked` / `svd_truncated` wrap ganita's `ganita_mat_svd`, a one-sided Jacobi SVD since
  ganita 1.2.4 (every cyrius pin from 6.6.1) that never forms AᵀA, so the condition number is not
  squared. This line used to say it was: through ganita 1.2.3 the stdlib SVD eigendecomposed AᵀA.
  `svd_golub_kahan` (`linalg_precision`, shipped since 2.1.0) is the hisab-owned alternative.
  `svd_truncated` returned `Ok(0)` with output ganita never wrote when `ganita_mat_svd` failed,
  through 3.3.2; since 3.3.3 it returns `Err`. `svd_compute`, which returned −1 / −2 integers, is
  retired in 3.4.0 for `svd_compute_checked`, a `Result` (audit `D012`).
- PCG32 uses signed arithmetic with masking. Verified safe but not cryptographically secure.
- `m4_get`/`m4_set` do not bounds-check col/row arguments. Caller must validate.

## Supported Versions

| Version | Supported |
|---------|-----------|
| hisab 3.x (current: 3.7.x) | Yes |
| hisab 2.24.x (supported 2.x line) | Yes |
| hisab 2.0–2.23 | Best-effort |
| Rust 1.x | Available via pre-2.0 git tags, unsupported |

## Reporting

- Contact: **security@agnos.dev**
- Do not open public issues for security vulnerabilities
- 48-hour acknowledgement SLA
- 90-day coordinated disclosure

## Design Principles

- No `syscall(60, ...)` (process abort) in library code — errors travel as `Err(HSB_ERR_*)` in a `Result<T, E>` (3.0.0; integer return codes before that)
- All public functions document their error conditions
- Allocation sizes are guarded against overflow where inputs are user-controlled
- Bump allocator (no free) — no use-after-free, no double-free. Since 3.4.2 a caller may route
  hisab's allocations to its own `Allocator` (`hisab_alloc_scope`, `src/heap.cyr`): a reset of that
  allocator invalidates every value hisab returned under the scope and every structure it grew there,
  which is the caller's contract, the same as `alloc_reset()`'s, narrowed to what hisab took. Memory from
  a scope is zeroed before hisab reads it, as `alloc`'s is
- No network I/O in core library
- No package dependency: the Cyrius stdlib only, sakshi among its leaves (a `[deps.sakshi]` package
  through 3.4.1)
- P(-1) audit completed 2026-04-15 — see docs/audit/2026-04-15.md
- Full sweep 2026-08-03 (70 findings, 2 critical) — the four P-tiers were repaired across
  2.6.12–2.6.15, but **six findings never appeared in a tier and so were never scheduled**; the
  2026-08-04 re-audit found that gap and 2.7.0 closed all six. That re-audit came back **clean on
  regression** — every 2.6.12–2.6.15 repair holds under execution — and confirmed 42 further
  findings / 8 refuted, no criticals, of which 2.7.0 fixed **35 of its 41 numbered**, each of the
  other six carrying a written reason and a filed spec. See docs/audit/2026-08-03.md,
  docs/audit/2026-08-04.md and docs/development/threat-model.md
- Full sweep of the v2.8.0 tree 2026-08-04 — six dimensions, each swept by an independent agent and
  then **adversarially verified by reproduction** before a finding entered the report:
  **42 confirmed, 0 refuted** (4 critical, 17 high, 16 medium, 5 low). Three of the four criticals
  were in the collision narrowphase. Discharged across 2.8.2–2.8.4, with the low tier — never
  scheduled, worked as one pass — closed 2026-08-05 and the addendum row 2.9.1; the report carries a
  per-finding Disposition column and stands at **42 FIXED, 0 OPEN**. Every one of the 42 lived in
  code that 1801 assertions and 97% function coverage did not catch: coverage counts whether a
  function is *referenced*, not whether its contract is *checked*.
  See docs/audit/2026-08-04-v2.8.0-full.md
- **An audit's finding list is the unit of disposition**, not its tier summaries — closing on a
  deduplicated digest is exactly how the six unscheduled 2026-08-03 findings stayed invisible for
  four releases. Every dated report in docs/audit/ now records a disposition per finding
- Public entry points are exercised under **abuse**, not only under use: `tests/abuse.tcyr` (added
  2.9.0, **2759 assertions** at 3.5.0) drives negative indices, zero and huge dimensions, non-conformable
  operands, the designed-`0` return, degenerate geometry and heap canaries. It surfaced **11 real
  defects on public entry points**, held in a known-defect register rather than deleted. The register
  is discharged: nine repaired into live assertions, the tenth re-measured and reclassified
  `[BY DESIGN]`, and two of its own reproducers corrected in place rather than trusted
- The struct-layout contract has a gate that can fail (3.2.0): all **22** public structs are pinned to
  their exact measured `sizeof` in `tests/abuse.tcyr`, proven to fire on a one-field change (3.6.0's twelve packed records
  are pinned in `tests/modules_d.tcyr`). The 32
  assertions that stood there since 2.9.0 (`> 0`, `% 8 == 0`) could not fail on any layout change
- Fixes are **mutation-proven**: a repair lands only once its source file has been reverted and the
  new assertions confirmed to fail. Where a defect is a cost rather than a wrong answer, that is
  stated explicitly and a benchmark guards it instead — a passing suite is not allowed to imply a
  proof it did not provide
- Hand-encoded IEEE-754 constants are verified against their own comments by
  `scripts/check-constants.sh` (a CI gate since 2.6.12, after seven mis-transcribed tables shipped).
  The gate was itself audited: until 2.7.0 its regex rejected `_` digit separators and it silently
  skipped **35 of 145** declarations while printing "110/110 verified" — one of the skipped constants
  encoded ~1e16 against a documented 1e15. **621/621 verified, 57 skipped** at 3.7.2, function-local constants and one-value expression sites included (616/616 at 3.7.0, 614/614 at 3.6.0, 572/572 at 3.5.0, 325/325 at 3.4.2, 324/324 at 3.4.1, 258/258 at 3.4.0, 211/211 at 3.3.7, where every comment became an exact reading — a decimal must round to the encoded bits — and enum members joined the population; 209/209 at 3.3.6, 203/203 at 3.3.5, 177/177 at 3.3.4, 161/161 at 3.3.3, 155/155 at
  3.3.2, which deleted eight dead hex constants; 163/163 at 3.3.0 and 3.3.1; the live count is in the roadmap's
  *Current* section), and since 2.20.0 the gate also catches a comment on the line above its
  declaration (a shape that had let a mis-transcribed `F64_1E_NEG30`
  through as 158/158)
- **The public surface is enforced (3.3.0).** `dist/hisab.cyr` is `private`, so a consumer that
  names anything not marked `public` is refused at compile time, and no binary is emitted.
  `scripts/check-public-surface.sh` proves on every CI run that the surface is complete and exact.
  It probes with calls, never `&name`: a private fn is reachable through address-of on cycc 6.6.2
  and 6.6.3, fixed upstream in 6.6.4 and below the bundle's floor since 3.6.0. ⚠ Enum constants
  carry no visibility in Cyrius, so a non-public enum's members are `_`-named instead. 6.6.2 and
  6.6.3 also export the declaration right after a `public enum`, so the gate refuses a non-public
  one in that slot. Individual `src/*.cyr` files carry no `private` marker. Only the bundle enforces
  the boundary
- **A green gate is not evidence that it gated.** The release version check was
  `grep -q "$VERSION" CHANGELOG.md` — an unanchored regex, which `2.9.2` satisfied by matching
  `32,942,104 B` in an unrelated line, so a release could ship with no CHANGELOG entry at all.
  Anchored to `grep -qF -- "## [$VERSION]"` in 2.9.2, and CI now additionally asserts
  `src/main.cyr`'s printed version string and `dist/hisab.cyr`'s header against `VERSION`
