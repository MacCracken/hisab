# Threat Model

## Trust Boundaries

Hisab operates at the **library boundary**. It trusts the calling application to:
- Provide valid numeric inputs (not NaN/Infinity unless documented)
- Provide valid pointers from `alloc()` (not arbitrary addresses)
- Respect dimension constraints (matrix sizes, tensor ranks)

Hisab does NOT trust:
- Input sizes — validates/caps dimensions for matrix, tensor, diffgeo operations
- Input magnitudes — uses EPSILON_F64 thresholds for near-zero detection
- Convergence — all iterative algorithms have max_iter bounds

## Attack Surface

| Module | Risk | Mitigation |
|--------|------|------------|
| tensor_new | Integer overflow in `total * 8` | Overflow guard, max 1M elements, rank cap 8 |
| tensor element access | An out-of-range multi-index reads or writes another allocation: through 3.4.2 `tensor_set(t, [2, 0], v)` on shape [2, 2] overwrote the next tensor's rank and `[−1, 0]` t's own shape[0] (`AU3-F12`) | Since 3.5.0 the only accessors are `tensor_get_checked` / `tensor_set_checked` / `tensor_get2_checked` / `tensor_set2_checked`: every index is range-checked against the shape before any read or write, `Err(HSB_ERR_OUT_OF_RANGE)` or `Err(HSB_ERR_INVALID_INPUT)` otherwise, and nothing is written on a refusal. The unchecked four are retired |
| A 0 handle passed in | 0 is the designed answer of every refused allocation, and through 3.4.2 the vec2/vec3/vec4/quat functions read address 0 for one (SIGSEGV), so a chain of constructors crashed on an exhausted heap (`INS5 F3`) | Since 3.5.0 every one of those functions that takes a handle tests it first: a handle result is the designed 0, a double NaN, a Result `Err(HSB_ERR_INVALID_INPUT)`, an `_into` form NaN into out. Other modules' handle-taking functions were not audited for it; the derived accessors (`HVec3_x`, …) cannot be guarded |
| cmat_new | Integer overflow in `rows * cols * 16` | Overflow guard, max 64K elements |
| christoffel/riemann | `dim^3` / `dim^4` overflow | Dim capped at 16 |
| num_sieve | Unbounded allocation | Capped at 10M |
| num_modpow / num_is_prime / num_pollard_rho / num_crt / num_modinv / num_divisor_sigma | i64 overflow in modular and divisor arithmetic above 2^62 (CWE-190): wrong results returned with success, and two non-terminating calls (`num_pollard_rho` on a semiprime, `num_divisor_sigma(2^63 − 1)`) | Fixed in **3.3.0**. `_num_mulmod` formed `(a + a) % m`, which wraps once a residue reaches 2^62, so `num_is_prime` called the primes 2^63 − 25 and 2^62 + 135 composite and Pollard rho on a semiprime above 2^62 never returned (killed at 120 s). `num_crt` formed its modulus product unchecked: three moduli near 2^22 gave Ok with a negative M. The pre-tag review found two more members of the class: `num_modinv` normalised with `x % m + m`, which wraps, and `num_divisor_sigma` looped on `d * d <= n`. Every sum is now formed through an add-mod that cannot wrap, `num_crt` refuses a product that does not fit, and σ is computed from the factorization. Exact values are pinned in `tests/modules.tcyr` "3.3.0 number theory above 2^62" (29 assertions), with the mutants killed |
| linalg_sort_desc | Out-of-bounds write (CWE-787) through the unchecked `ganita_mat_set`, when a caller's matrix is smaller than the region it swaps | Fixed in **3.3.0**, the release that made it public. As a private helper its three callers sized every matrix. Made public, a 3×2 `col_mat` with n = 3 wrote 8 bytes past the matrix and returned normally. It now refuses a null `vals` or an undersized matrix with `Err` before the loop that writes. A canary test pins it |
| noise_perm (was `_perm`) | Read of address `0 + idx` before the permutation table was built | Fixed in **3.3.0**. Through 3.2.x the lookup was a public `_perm(idx)` that three files called, and it relied on some earlier call having run `_perm_init()`. `noise_perm` builds the table on first use. `tests/edge_cases.tcyr` pins the first touch, and removing the self-init SIGSEGVs that suite |
| mat_new (stdlib) | Integer overflow in `16 + rows*cols*8` | ✅ **RESOLVED 2026-08-03 (v2.6.11)** — upstream fixed in **ganita 1.0.4**: `ganita_mat_new` now returns 0 for non-positive dims and for `rows > GANITA_MAT_MAX_ELEMS / cols` (33_554_430, the ALLOC_MAX-derived ceiling), with null propagated through `ganita_mat_identity` / `ganita_mat_from_array`. **Note the exposure was worse than previously recorded**: the repo's vendored `lib/ganita.cyr` was stale at **1.0.3** while the 6.4.69 pin already shipped 1.0.4, so hisab built against the unguarded copy for the whole 2.6.10 cycle. Severity confirmed by measurement, not inspection — on 1.0.3 `mat_new(-5, 3)` **SIGSEGV (exit 139)**; on 1.0.4 it returns null (same compiler, only `ganita.cyr` swapped). hisab **keeps `mat_new_guarded`** (2.5.3) as the stricter policy cap (16M elems vs upstream 33.5M) for untrusted dims; internal `mat_new` calls use dims from already-allocated matrices (mitigated); raw-dim `cmat_new` is guarded. Prior history: 2026-07-21 byte-identical 6.4.66 → 6.4.69; 2026-07-17 bytes changed, body unchanged; 2026-06-30 byte-identical on 6.3.11; 2026-06-15 moved from `matrix.cyr` to `ganita_mat_new` |
| convex_hull_2d | Monotone-chain pop underflow / index | Fixed in 2.4.0 (sort + `f64_le`/`f64_ge`); `vec_get` traps on OOB rather than corrupting |
| triangulate_polygon | Ear-clip non-termination | `n*n` iteration cap + "no ear → bail" |
| delaunay_2d | Bad-triangle / cocircular degeneracy; **silently incomplete output** | The super-triangle this row used to name as the mitigation *was* the defect — the v2.8.0 audit's headline critical. Bowyer-Watson reduces to the true triangulation only once no super-vertex lies inside any real circumcircle; at `d_max = max(dx, dy) * 10` that fails on **15–37% of uniform-random point sets**, which come back missing at least one triangle with no error signal (proven in exact rationals: the triangles whose circumcircle encloses a super-vertex matched the observed missing set **40 of 40**). No multiplier wins both classes — 1e9 fixes uniform data and *breaks* a 1e-8-span cluster the 10× handles correctly — because the multiplier **is** the coupling to the non-adaptive in-circle determinant's conditioning. **Removed in 2.8.2**: vertices `n`, `n+1`, `n+2` are now symbolic ghosts, the limit of `A + M·u_k` as `M → ∞` (`u = (1,2), (−2,1), (1,−2)`, equal `|u_k|² = 5`, apex `points[0]`), and every predicate touching one is decided by the sign of the leading nonzero coefficient of its determinant expanded in `M` — so no multiplier is ever chosen and nothing is stored for a ghost. Verified against an exact-rational completeness certificate over 769 point sets in 22 classes: **534/769 → 729/769** fully correct, 0 regressions. collinear → empty (no trap), pinned by `tests/modules.tcyr`'s "delaunay_2d: all-collinear -> empty (no trap)" and `tests/abuse.tcyr`'s "delaunay_2d: 4 collinear sites -> no triangles, no hang" |
| halfedge_is_boundary | One-ring walk non-termination | 1000-step guard |
| mpr_intersect/penetration | False positive on separated shapes; non-convergence; a returned "depth" that is not a depth | The 2.4.4 origin-containment early-out this row used to credit is **gone**. 2.8.3: `mpr_penetration` kept a portal whose `v0` is the **interior** point, so the plane it refined against passed through the inside of the Minkowski difference — its distance from the origin can be zero or negative — and its convergence test was unsatisfiable for a body with interior, so it burned all 64 iterations every call; `mpr_intersect`'s false positives had the same root cause. Against an exact reference (15-axis OBB SAT in `Fractions`, closed forms, Nelder-Mead elsewhere) over 862 configurations: penetration agreement **66/455 (216 wrong sign) → 862/862**, `mpr_intersect` false positives **9 → 0**. 2.9.1: both entry points were **still running the pre-2.9.0 containment test** and so disagreed with their identically-documented `gjk_*` siblings on exact tangency — **50 of 7,540** exact-support evaluations wrong, every one a tangency reported as a miss, 0 false positives, and including an **operand-order asymmetry** (`mpr_intersect(box, corner point) = 0`, `mpr_intersect(corner point, box) = 1`), which is a defect under any tangency contract. `mpr_intersect` then delegated its no-portal path to `gjk_intersect_3d` (both in `geo_advanced.cyr` since 3.3.0 moved MPR there) and `mpr_penetration` ran the same `_epa_touch_probe` certificate `gjk_epa_3d` runs: **0 wrong, 0 asymmetric, 0 false positives** on all 7,540. **3.4.0**: `mpr_intersect` answers entirely through `gjk_intersect_3d`'s path (identical answers, about half the time on the box rows), and every entry point applies one band rule under the written support contract (`geo_advanced.cyr`, "THE SUPPORT CONTRACT"): a pair separated by more than ~4·2^-46·M is never a contact, and all five entry points give one verdict per ordered pair; in-band answers can depend on operand order (measured, stated in the contract). **Iteration bounds**: the portal search (`_epa_seed_portal`), the GJK fallback and the touch probe loop at most `GJK_MAX_ITER` (64) times, and `_epa_refine`'s expansion loop (shared with `gjk_epa_3d`) at most `EPA_MAX_ITER` (64); when the expansion ends uncertified, the direction-polish fallback (`_epa_polish`) runs at most `_EPA_POLISH_ITER` (128, private) rounds of at most four support calls each. `GJK_MAX_ITER` and `EPA_MAX_ITER` are `public var`, so a consumer can rewrite them (roadmap **[3.5.0]**, audit `K003`). This row used to name `_COL_MAX_ITER = 64`, MPR's own cap through 2.8.2; nothing read it from 2.8.3 on, and 3.3.2 deletes it |
| mpr_penetration | Both out-params left unwritten on every `0` return (CWE-476) — `alloc()` hands back zeroed pages, so the caller's slot held a NULL `HVec3` that faults on the first accessor | Fixed in 2.9.1 — the sibling hazard `gjk_epa_3d` closed in 2.8.3 and this one never got. Every path now writes a defined placeholder normal and depth 0. Demonstrated rather than assumed: against the pre-2.9.1 body the new tangency group does not merely fail, it **aborts the suite** on exactly that read |
| sequential_impulse | Zero/unbounded normal impulse | Fixed in 2.4.5 (sign + accumulate-into-velocity); impulse clamped ≥ 0, converges. Restitution re-applied per sweep (period-2 orbit at e = 1) fixed in 2.8.3 — e is a one-off bias on the target velocity |
| sequential_impulse | Friction impulse identically 0 — Coulomb cone never enforced because nothing was ever clamped | Fixed in 2.9.0. The branch clamped the zero it had just loaded from its own output slot; measured 0 of 320 configs nonzero. Now `λ_t = clamp(-v_t/inv_mass, ±mu·λ_n)`, accumulate-then-clamp so the bound is on the total; `mu = 0` and `tangent_vel = 0` paths bit-identical |
| num_newton/bisection | Non-convergence | max_iter bound; returns ERR_NO_CONVERGENCE |
| num_modpow | Intermediate multiplication overflow; **SIGFPE at modulus 0**; silent wrong answer on a negative base | Every product goes through `_num_mulmod`, the unchecked core of the public `num_mulmod` (public since 3.3.0). It is exact for every modulus up to 2^63 − 1 in three tiers: the direct product up to m = 3037000500, the Russian-peasant doubling loop up to 2^62, and above that the same loop on an add-mod that never forms the sum. Through 3.2.x the doubling loop ran at every modulus and wrapped once m > 2^62 (the CWE-190 row above). The rest was found by `tests/abuse.tcyr` and fixed in 2.9.0: modulus 0 raised SIGFPE on the unguarded `base = base % modulus` the body opened with — a crash reachable from a public entry point — and a negative base collapsed the accumulator, three wrong answers found alongside the crash. Now guarded by the checks that open `num_modpow` (`HSB_ERR_DIVISION_BY_ZERO` for modulus 0, `HSB_ERR_INVALID_INPUT` for a negative modulus, base or exponent) |
| sectional_curvature | Division by a degenerate plane area (`⟨u,u⟩⟨v,v⟩−⟨u,v⟩² ≈ 0`); null or out-of-range input; cancellation in num or den; the cost of an exact answer | Since 3.5.0 a degenerate plane is decided exactly (u∧v = 0, or a plane an indefinite metric is null on) and answers NaN, as do a null pointer and `dim` outside [1, 16] (2.15.0 to 3.4.2 answered 0, "flat", through a relative guard; they exited 139 before 3.3.1). A plane whose den rounds to 0 but is not 0 gets its curvature. K is within 2^-46 of the exact K of the given doubles for every finite input with |K| ≥ 2^-1022: the plain contraction where its own bound certifies it, double-doubles past that, and an exact integer sum where num or den cancels past about 2^-49 of its terms. ⚠ That last tier's work grows with the operands: on dense tensors it costs 14× the plain path at dim 3 and 61× at dim 16 (114 ms), so a caller feeding adversarial cancellation pays that, bounded by `dim` ≤ 16 |
| weyl_tensor | Division by `(n−2)` for `n < 3` | Early `if (dim < 3) return zero` — the formula is undefined / identically zero there |
| wedge_2_1 / wedge_3_1 / hodge_star_2form_4d | Fixed 4D reduced-basis layout assumed | Documented 4D contract; caller must pass 4D forms (6-/4-component) |
| cga_blade_inverse | Division by zero on a null blade (`⟨B~B⟩₀ ≈ 0`) | Zero guard returns the zero multivector; pinned by the project-onto-null-blade test |
| cga_pseudoscalar_inv | Division by `⟨I~I⟩₀` | Structurally `−1` for the unit pseudoscalar (no external input); cannot be zero |
| cx_div, cx_inv | Division by zero; lost range near both ends | The pole b = 0 + 0i exactly answers C99 G.5.1's infinity in `_Cdivd`'s bits since 3.5.0, (1 + 0i)/0 = +Inf + i NaN (through 3.4.2 `cx_zero()`, the sentinel 2.6.14 documented); a NaN part gives NaN parts; a finite a over an infinite part of b is 0 (C99 G.5.1). Since 3.4.1 a quotient that overflows or underflows on the way is retaken on scaled operands or extended-exponent numbers |
| dual_div/ln/sqrt and ad_div/ln/sqrt | Division by \|b\| < DBL_MIN; ln or sqrt of v <= 0 | One rule in both modes (3.4.1; the 3.4.0 rule fabricated a constant). A domain miss on constants stays (0, +0). A miss with a moving input keeps the value 0 and carries a NaN to the inputs it depends on and to no others: the tangent forward, the miss's own edges on the tape, and a node that descends from it is marked in its i1 word (`_ad_tainted`). No op cuts the NaN off, a constant zero, x^0 and x − x included. A NaN value is not a miss: NaN value and NaN derivative in both modes. Over 20,000 programs of 3 to 5 inputs, 4 of the 21,720 inputs a miss does not reach read NaN on the tape where forward is right; the failure is visible, and it is a [3.5.0] row |
| world_to_screen_checked | Perspective divide by w=0 | `Err` when the EXACT w is 0 (decided with an exact dot product); a nearly-cancelled w divides by its correctly rounded value. 3.4.0: replaces `world_to_screen`, which returned `hvec3_zero()` |
| linearize_depth_reverse_z | Division by ndc=0 | Returns 0 |
| f64_fmod | Division by y=0 | Returns NaN: x's NaN quieted when x is one, else the default NaN `0xFFF8000000000000`, glibc's bits (3.4.0; through 3.3.7 it returned +0) |
| m4_perspective_rh / m4_perspective_reverse_z / se3_log (the tangent) | cos(x)=0 at PI/2 | No double makes cos exactly 0: at the double nearest π/2 the sin/cos quotient is ±1.633e16, finite (cycc 6.6.14). Inlined at these three sites since 3.3.4, when hisab's public `f64_tan` was retired: ganita 1.2.11 (cyrius ≥ 6.6.13) defines its own |
| expr_eval_checked | Undefined variable, a tag no constructor writes, a 0 node | `Err(HSB_ERR_INVALID_INPUT)`; writes nothing (3.4.0). `expr_eval`, retired in 3.4.0, returned 0 and wrote a warning to stderr |
| geo_ray_plane | Ambiguous t=0 hit vs miss | **Changed 2.7.0** — returns **0** for a miss, matching the contract stated twice in `geo.cyr`'s own headers and every sibling intersection routine. The previous `-1` was the raw i64 `0xFFFFFFFFFFFFFFFF`, i.e. a **negative NaN** as an f64: detectable only by integer comparison, and silently poisoning any float arithmetic a consumer performed on it |
| GJK/EPA | Non-convergence on degenerate shapes; **false negative from a collision query** | 64-iteration hard limits: `GJK_MAX_ITER` for GJK and `EPA_MAX_ITER` for EPA's expansion (enum members since 3.5.0, audit `K003`: through 3.4.2 they were `public var`, and a consumer's `GJK_MAX_ITER = 0` stopped GJK library-wide), plus at most `_EPA_POLISH_ITER` (128, private) rounds of the direction-polish fallback `_epa_polish` when EPA's expansion ends uncertified. Completeness is the sharper risk and was closed across 2.8.3/2.9.0: `gjk_epa_3d` reported "no contact" for exact tangency, partly from a **manufactured separating certificate** — GJK's search direction is unnormalised and collapses as the simplex closes on a boundary origin (5.9e-15 by the fifth iteration), and `hvec3_normalize`'s **absolute** 1e-12 floor then hands a support function back the shape's *centre*, a point that is not a support point. New `_epa_touch_probe` re-asks with unit directions and answers off an EXACT ZERO rather than a tolerance: **190/190** tangencies now report a depth-0 contact (was 114/190), 0 of 1,290 strictly separated pairs report contact. `gjk_intersect_3d` was then left disagreeing with its own sibling and missed **134 genuine interior overlaps** of 4,386 evaluations (all at scale 2⁻²⁰) — 0 after 2.9.0, sibling disagreement 390 → 0. The cost is on the no-hit path: **+62% (box) / +57% (sphere)**, re-derived by a same-binary ABBA against the pre-2.9.0 body on cycc 6.6.2 (`docs/audit/2026-09-09-roadmap-verification.md`), and +62% / +58% on 6.6.12 (audit `D041`, 2026-09-30). 2.9.0 quoted "+55% median", which understated it. No live consumer calls any `gjk_*` or `mpr_*` function, so a pre-filter stays caller-side work (roadmap *Consumers*). **Since 3.3.6 a contact can rest on the support function's accuracy**: where GJK cycles on a shallow overlap, `gjk_intersect_3d` and `gjk_epa_3d` answer a contact by proving the origin enclosed from support points, each face clear of the origin by its rounding plus 2^-46 × the shapes' largest coordinate. The proof assumes every support point lies within that margin of the true set. That premise is now stated at the support-function contract in `geo_advanced.cyr`. A support function noisier than that, such as a sphere support routed through an intermediate 2^12–2^20 times the sphere's size, can produce contacts on separated pairs that 3.3.5's cycling exit answered as misses: of 960 near-tangent separated pairs with gaps from 1e-9 to 1e-13 of the radii, 8 / 97 / 180 through 2^12 / 2^16 / 2^20 (an independent rerun at 2^16: 99, with 3.3.5 already answering 4 of them as contacts), and none at gaps of 1e-10 and wider, where the noise is 100× below the gap. The comment at the support-function contract carries the figures [measured: src/geo_advanced.cyr support-function premise (review-D336 sloppy.py) and the 3.3.6 verification rerun, 2026-10-11; cycc 6.6.14] |
| Process-global state | Module globals written at run time with no synchronisation, so two threads calling into hisab can race. Perlin's table is not the only one | **Single-threaded only.** Thread safety is demand-gated until a threaded consumer exists (roadmap *3.x.x — demand-gated*, audit `K005`). cyrius threads are real (`lib/thread.cyr` ships at the 6.6.12 tag), and the stdlib's `alloc()` takes a process-wide lock; hisab's own globals take none. **First-touch tables**: Perlin's permutation table (`_PERM_TABLE`, `calc.cyr`, built by `noise_perm` and `perlin_2d`) stores the table pointer *before* filling it, so a second thread can read an unfilled table; after the first call it is read-only. Simplex noise's gradient table (`_GRAD3_TABLE`, `noise_simplex.cyr`) is a static array since 3.4.0, and `_grad3_init` sets its ready flag `_GRAD3_READY` only *after* filling it, so a race refills it with the same 36 values. **Per-call scratch**: einsum's static scratch (`_EINSUM_SCRATCH`, 173 slots, and its top `_einsum_top`, since 3.4.1, `einsum.cyr`) is reset at the start of every call, so concurrent calls overwrite each other's scratch; the Delaunay exact-path scratch (`collision_mesh.cyr`: the 320-byte orientation expansion buffer `_COL_O2D_BUF`, the 28,992-byte integer-arithmetic buffer `_COL_BI_BUF` and the allocation-failure flag `_COL_DL_NOMEM`) is cleared at every `delaunay_2d` entry and allocated at most once per call, so it no longer outlives `alloc_reset()` (since 3.3.5), but it is shared, so concurrent calls can corrupt each other's exact arithmetic and flip a sign. ⭐ Since 3.6.0 `orient2d_sign`, the same predicate made public, keeps its scratch on its own stack and passes it down, so it shares nothing and is safe on several threads at once (8 threads, 512,000 calls: 0 wrong signs; through the shared scratch, 64,558), the first public function with a threaded consumer (raasta). **Per-call collision state**: `geo_advanced.cyr`'s `_GA_SUP_NONFINITE` (a non-finite support was seen), `_GA_MINK_S`, `_GA_MINK_REDO` and `_GA_MINK_AXES` (the call's power-of-two scale, its rerun request and its per-axis map, since 3.3.5) are saved and restored by each of the five entry points, so a support function may run a collision query of its own (nesting is safe), but two threads share them; `_GA_TETRA_LMAX`, `_GA_TETRA_GAP` and `_GA_TETRA_NAN` carry a portal test's edge and gap to the next statement, with no callback between the write and the read. Since 3.3.6 four more carry a result out of a call that may run support functions: `_GA_NEAR_TETRA` (the enclosing tetrahedron of the last `_toi_near_point` that found the origin on one), `_GA_PORTAL_NUDGED` (whether the last portal kept its nudged interior point), and `_GA_EPA_PROVE` / `_GA_EPA_PROVEN` (a request that `_epa_refine` prove the origin enclosed, and that run's verdict). Since 3.3.7 a fifth, `_GA_PORTAL_APART` (the last `_epa_seed_portal` refused because a support value came out below zero, a separating plane), follows the same rule. Each is written after the call's last support call and read straight after it returns, and `_epa_refine` takes the request on entry, so a support function's own query neither sees the request nor overwrites the answer; two threads share them. Since 3.4.1 `_GA_REFUSED` records a refused allocation for the entry to read last, saved and restored by the five entry points, with a static NaN vector as the stand-in for the refused handle, so a query runs on as a non-finite shape does. **Lazy tables**: the CGA null-basis table (`_CGA_NULL_TBL`, `geo_advanced.cyr`) is assigned only once fully built, so a race builds it twice; the build also writes `_CGA_NULL_COEF_BAD`, a counter that is 0 on a correct build. Since 3.3.7 the list of the 32 blade pairs with a scalar term (`_CGA_SC_I` / `_CGA_SC_J` / `_CGA_SC_S`, static arrays read from that table) is filled before its count `_CGA_SC_N` leaves −1, so a race fills it twice with the same values. **Cached verdict**: `_IVL_SIN_STATE` (`interval.cyr`, since 3.3.5) records once whether `f64_sin` is the x87 `fsin` (cycc below 6.6.9); it is computed in a local and stored once, so a racing reader sees either the untested state, and takes the loose but valid [−1, 1], or the final one. **Instrumentation**: `_GA_EPA_POLISH_COUNT` counts `_epa_refine`'s hand-offs to the direction polish, only on that fallback path; nothing branches on it, so a race corrupts only the count. Separately, the 23 `public var` constants (`GJK_MAX_ITER`, `EPSILON_F64`, …) are process globals any consumer can rewrite (roadmap **[3.5.0]**, audit `K003`) **Solving a tree** (3.7.0): `symbolic_ext.cyr`'s `_SX_SV_E`, `_SX_SV_D`, `_SX_SV_VARS`, `_SX_SV_PAIR` and `_SX_SV_ERR` hold what `num_newton` and `num_bisection` evaluate during one `sym_solve` or `sym_solve_bracket`, so two threads solving at once read each other's tree; they are 0 again when the call returns, and nothing it calls can solve. |
| bspline_* | Hostile arrays and places; a shared record | `bspline_curve_init` / `_surface_init` read every number of the arrays once and refuse knots that go back, counts that don't fit, a weight of 0 or below, NaN, infinity and magnitudes of 2^1021 and more; the record is all 0 after an Err, and every other call refuses that. Nothing is allocated, no global is written, and a call's stack use is fixed (at most about 140 KB, for a bound). The arrays stay the caller's: changing them after the check is the caller's error, and a length that is less than the counts say is read past, as nowhere in hisab can it be seen |
| cdt_* | Hostile points and edges; an endless walk or flip loop; a write past the caller's block | Coordinates and point numbers are checked before anything is built, `cdt_insert` checks the room left before it writes, and after an Err nothing has changed (`cdt_build` leaves a record of zeros). Every decision is an exact sign, so no contradiction can arise from rounding; the walk to a point follows a straight line, and turning edges out of a given edge's way ends by the argument above `_cdt_clear`. The worst shape found, 8,000 edges in the way of one, takes 0.1 s. No heap, no global |
| PCG32 | Signed arithmetic for unsigned ops | Verified safe: & masks discard sign extension |
| m4_get/m4_set | No bounds check | Contract: col/row in [0,3], caller must validate |
| Jacobi eigensolver (`eigen_symmetric`) | Cost growth on large matrices | `eigen_symmetric` wraps ganita's `ganita_mat_eigen_sym`, a classical Jacobi bounded by ganita's own budget of 100·n² rotations (past it: `Err(HSB_ERR_NO_CONVERGENCE)`). Since ganita 1.2.3 (in every cyrius pin from 6.6.1) its pivot search is indexed, so the cost is O(n³) typical and O(n⁴) worst within that budget; ganita documents O(n⁴) through 1.2.2. This row said "O(n^5)" and "not for n > 50"; neither figure was ever measured. `eigen_qr` (`linalg_precision.cyr`) is the shipped O(n^3) alternative — Householder tridiagonalization + implicit symmetric QR with Wilkinson shift; it gained `svd_golub_kahan`'s four guards (null handles, non-positive `n`, shape) in 2.9.0, before which `eigen_qr(0, 3, …)`, `n = -3` and either null out-param all exited **139** |
| `svd_compute_checked` / `svd_truncated` | Precision lost to a squared condition number | **No longer applies.** Both wrap ganita's `ganita_mat_svd`, a one-sided Jacobi SVD since ganita 1.2.4 (in every cyrius pin from 6.6.1, so in every pin that compiles hisab ≥ 3.1.0) that never forms AᵀA. Through ganita 1.2.3 it eigendecomposed AᵀA and squared cond(A), which is what this row described as "SVD via A^T*A". Through 3.3.2 `svd_truncated` discarded `ganita_mat_svd`'s failure return and reported `Ok(0)`; since 3.3.3 it returns `Err`, and `svd_compute` refuses non-finite input with −2 (audit `D012`). `svd_golub_kahan` (`linalg_precision.cyr`) is the hisab-owned alternative — bidiagonalization + implicit QR. Two later repairs on the replacement itself: 2.7.0 balances to unit max magnitude first, since every step squares entries and the usable band was only about 1 .. 1e23 (**40/40** failures at scale 1e-10, i.e. SI metres), and 2.8.3 rejects `m < n`, which previously returned `HSB_ERR_NONE` on numbers that are not singular values — **200 of 200** wide matrices violated `Σσᵢ² == ‖A‖_F²`, 0 of 200 tall ones did |

### Memory-safety tier — closed in v2.6.14

Recorded here because three of these groups **crashed the process**: reverting `complex.cyr`,
`calc_ext.cyr` or `optimize.cyr` individually makes the suite exit **139 (SIGSEGV)**.

| Module | Risk | Mitigation |
|--------|------|------------|
| `cmat_mul` / `cmat_kronecker` / `cmat_inverse` / `cmat_identity` | `cmat_new` correctly returns 0 above `_CMAT_MAX_ELEMS` (65536); four callers then **stored through that 0** (CWE-476). Reachable from operands that are themselves under the cap — 1000×1 times 1×1000 asks for 1e6; 17×17 ⊗ 17×17 is 83521; `cmat_inverse` doubles width building `[M ǀ I]` | Fixed 2.6.14 — null checks at every store site. Tests pin **both sides** of the 16×16 ⊗ 16×16 = 65536 edge, which is legitimately allowed |
| `opt_bfgs` / `opt_lbfgs` | Working memory sized from an **unbounded** caller dimension: an `n × n` inverse Hessian and an `m × (2n+1)` history ring, with `alloc` returning 0 and the init loop storing through it (CWE-190 → CWE-476) | Fixed 2.6.14 — `_OPT_MAX_DIM = 4096` (the `ALLOC_MAX`-derived hard ceiling is **16384** — ⚠ this row said 5792 until 2.11.1, derived from a 256 MiB `ALLOC_MAX` that cyrius 6.4.51 raised to 2 GiB. The policy cap of 4096 sits below both, so the drift changed no behaviour; it is corrected because a derived constant that goes stale silently is exactly the class this project tracks) + explicit allocation checks in all four solvers + a new `HSB_ERR_ALLOC` (`-11`) so allocation failure is reportable rather than fatal |
| `calc_bspline` / `calc_nurbs` | `degree` itself was never validated, nor the well-formedness rule that a degree-*d* spline needs ≥ *d+1* control points. With `degree >= n_pts` the sentinel-undo produced `k - n_pts` and de Boor indexed `ctrl_pts` at a **negative** offset — a wild-pointer read instead of the documented 0-on-invalid-input | Fixed 2.6.14 — degree and control-point-count validation |
| adaptive Simpson | Capped recursion **depth** at 50 but not **work**: each non-converged node spawns two children, permitting 2^50 (~1e15) integrand evaluations. A NaN integrand takes exactly that path, since every f64 comparison with NaN returns 0, so `ǀerrorǀ < tol` is false forever | Fixed 2.6.14 — explicit non-finite bail plus a stop-when-bisection-stops-progressing check, bounding real work by f64 resolution rather than by a counter |
| `kdtree_build` | `_kd_partition` splits on the axis **value** midpoint, which can only degenerate when every point shares that value — and that case fell to the one-element-per-level clamp, giving O(n) depth. **Measured**, not inferred: fine at 40,000 coincident points, **SIGSEGV at 60,000** | Fixed 2.6.14 — splits positionally in exactly that case, sound because the values are equal (the `split_val` the caller reads is then the common value, so query pruning still compares exactly) |
| `_opt_armijo` (retired 3.4.1 for `_opt_wolfe_search`, which tests the same way) | Tie-breaker written `f64_lt(threshold, f_new) == 0`, which is **also true when `f_new` is NaN** — so a NaN objective was accepted as a valid step and propagated into `x` for `opt_bfgs`, `opt_lbfgs` and `opt_conjugate_gradient` | Fixed 2.6.14 — requires `f_new` to compare equal to itself first |

### Closed in v2.7.0

| Module | Risk | Mitigation |
|--------|------|------------|
| `cmat_mul` | Never checked `cols(a) == rows(b)` and ran the inner product over `cols(a)` while indexing `b` by that bound — an **out-of-bounds read** (CWE-125) past a buffer allocated at exactly `rows(b)*cols(b)*16` bytes. A 2×3 times a 2×2 read two complex numbers of adjacent heap | Conformability check returns 0 |
| `cmat_add` / `sub` / `adjoint` / `scale` / `trace` | Dereferenced the **designed-0** return of `cmat_new`/`cmat_mul` (CWE-476) — the 2.6.14 null-propagation fix stopped one call-link short, and `cmat_commutator` feeds exactly that in by passing two `cmat_mul` results straight to `cmat_sub`. Both pre-fix mutants **SIGSEGV** | Null guards, and shape guards on the rest; `cmat_trace` returns the designed 0 rather than `cx_zero()`, since zero is a valid trace. Its own shape guard landed only in 3.4.1: until then a non-square m was read past its buffer, though this row claimed the guard |
| `sym_rewrite`, `sym_rule`, `sym_match` | A rule set that grows without end doubled the tree until the stack overflowed (the 50-pass bound did not bound work), and a shared input, pattern or template was walked as a tree, so 60 doublings never came back | 3.4.1: the call counts what it stores, at most `ALLOC_MAX` bytes plus its bindings vec, and the tree a template naming a wildcard twice adds, at most `ALLOC_MAX` bytes. Past 2^20 visits a per-call table keeps each shared node's answer: its own `ALLOC_MAX` allowance, so one call allocates at most 2 × `ALLOC_MAX` plus its vec, and it overwrites rather than refuses, bounded by `_SX_MEMO_LOST`. The table is frame or per-call heap and no pointer to it outlives the call |
| `cmat_exp` | Scaling loop halves the Frobenius norm until it drops below 1 — but `+Inf * 0.5` is still `+Inf`, so **a single overflowing entry hung the process forever**. Measured: 1 s with the fix, >110 s without | `_CMAT_EXP_MAX_SCALING = 64`; `exp` overflows f64 above 709, so no larger scaling parameter can describe a representable result |
| `_bvh_build_rec` | Fell back to a 1-vs-(n−1) split whenever no center sorted below the midpoint — precisely what coincident or clustered AABBs do. Because each level re-merges its whole range for `bounds`, build cost was **O(n²)** in time and arena: a resource-exhaustion vector on attacker-chosen geometry. Measured 2.722 s at n=4,000 | Median fallback restores O(n log n) — `bvh_degenerate_4k` **2.722 s → 15.5 ms**. Guarded by benchmark, not assertion: both forms return the same tree |
| `time_of_impact` | **False negative from a collision query.** The advancement loop was bounded by `GJK_MAX_ITER` — a cap on GJK's *simplex refinement*, not on time sampling — while stepping a fixed `0.01/speed`, so it covered `64 × 0.01 = 0.64` units of relative displacement and returned 0 regardless of the `max_t` the caller asked for | Dedicated `_GA_TOI_MAX_STEPS` budget spanning the full horizon, with the tolerance step as a floor |
| `geo_ray_capsule` | A ray **parallel to the capsule axis** makes `d_perp` exactly zero, so `a == 0`, `b == 0` and the discriminant is exactly `+0.0` — which does not satisfy the `disc < 0` test guarding the cap-sphere fallback. Execution reached `0.5 / 0 = +Inf` and returned NaN from a function documented to return 0 on a miss, propagating into caller arithmetic | The parallel case now joins the cap-sphere path, which is the whole answer for it |
| `f64_copysign` | Branched on `f64_lt(y, 0)`, an **ordered** comparison: `-0.0` compares equal to `+0.0`, so the sign of a negative zero was invisible and the function could never return `-0.0` at all | Replaced with the IEEE-754 sign-bit splice `(x & ~signmask) ǀ (y & signmask)` |
| `f64_fmod` | Used `f64_floor` on the quotient where IEEE-754 `fmod` truncates, so the result carried the sign of the **divisor** rather than the **dividend**: `fmod(-7, 3)` returned `+2` where C returns `-1` | `f64_trunc` |


## Known Non-Cryptographic Functions

- `num_modpow` — NOT constant-time. Do not use for cryptographic key operations.
- `pcg32` — fast PRNG, not cryptographically secure. Use for simulation/testing only.

## Numerical Precision

All math uses f64 (IEEE 754 double precision, ~15 significant digits).

| Constant | Value | Hex | Verified |
|----------|-------|-----|----------|
| EPSILON_F64 | 1e-12 | 0x3D719799812DEA11 | Yes |
| F64_PI | π | 0x400921FB54442D18 | Yes (stdlib) |
| F64_E | e | 0x4005BF0A8B145769 | Yes (stdlib) |

BDF-5 coefficients (300/137, etc.) were recomputed exact and verified via IEEE 754 encoding during the 2026-04-15 audit.

That per-audit spot check is no longer the mechanism: since 2.6.12 the whole class is a CI gate.
`scripts/check-constants.sh` re-decodes **every** hand-encoded hex f64 literal in `src/` and asserts
it against the value written in its own comment — **159/159 verified, 1 skipped** on the 3.2.0 tree
and **163/163** at 3.3.0 and 3.3.1 (153/153 at 2.9.2; the population floor and the line-above
comment shape were added after 2.20.0 found the gate blind to a mis-transcribed `F64_1E_NEG30`).
The live count is in the roadmap's *Current* section.
It is itself a cautionary case (see the 2026-08-04 re-audit entry below): its first version's regex
rejected `_` digit separators, so it skipped 35 of 145 declarations while printing a confident
"110/110 verified".

## Supply Chain

- No third-party runtime dependencies — only the cyrius stdlib and first-party
  **sakshi** (a stdlib leaf since 3.4.2, a git package before). No FFI, no libc. Third-party-CVE
  attack surface is zero.
- Integrity enforced by the SHA-locked `cyrius.lock`: 36 entries, none commit-pinned since 3.4.2
  (sakshi's git row went with its package), and since cyrius 6.6.4 a `cyrius\t<pin>` trailer;
  `cyrius deps --verify` → 36 verified / 0 failed; `cyrius vet` → 2 deps, 0 untrusted, 0 missing
  (verified 2026-12-20 on the 6.7.24 pin). All 36 vendored `lib/*.cyr` files, `sakshi.cyr` among
  them, byte-match the **cyrius git tag** for the pin (`git -C ~/Repos/cyrius show "6.7.24:lib/<f>"` —
  quoted, or zsh reads `:l` as a modifier); `lib/sakshi.cyr` is also sakshi 2.7.1's `dist/`. On 2026-09-30 the six installed slots the 6.6.12 bump used
  (6.6.2, 6.6.3, 6.6.6, 6.6.9, 6.6.10, 6.6.12) also byte-matched their tags (103–104 files each),
  so the 6.6.4 repairs below hold on this box;
  the rule below stays because the reference must be immutable, not merely currently right.
  ⛔ The reference is the TAG, never `~/.cyrius/versions/<pin>/lib/`: that directory is
  mutable. First seen 2026-08-07 (the 6.5.9 slot refreshed in place after 2.9.1 shipped),
  then decisively at 3.0.1 (2026-09-13): the installed "6.6.2" slot held 6.6.3's twelve
  refolded stdlibs, and a bare `cyrius build` under the UNCHANGED 6.6.2 pin re-vendored
  `lib/ganita.cyr` 1.2.4 → 1.2.5 and re-locked it while printing what a no-op prints.
  Both halves were filed upstream and repaired in 6.6.4: `install.sh --refresh-only`
  refuses a released slot, and a stdlib leaf whose snapshot hash moves under an unchanged
  pin is now REFUSED (`cyrius deps --relock` is the explicit accept). The tag rule stays
  regardless — consumers on older pins get neither guard.
- No CVEs/advisories exist for the Cyrius/cycc toolchain (niche sovereign
  project, not indexed in public CVE databases).

## Audit History

- **2026-08-03**: P(-1) full sweep of the v2.6.11 tree — **70 findings confirmed / 7 refuted** (2 critical, 23 high, 23 medium, 22 low; 64 sites in 27 files). See [docs/audit/2026-08-03.md](../audit/2026-08-03.md). Headline was not a memory-safety issue but a **correctness** one: seven hand-encoded IEEE-754 constant tables did not encode their documented values, four of them published numerical-method tableaux falsified by their own mathematical invariants — DOPRI45 had 23 of 30 coefficients wrong and Σb = 0.636, so it was **not a consistent integrator at any order**. Root cause identified as coverage: 8 shipped modules were included by no test suite and held 35 of 65 source defects. Repaired across **2.6.12–2.6.15**; the constant class is now a CI gate (`scripts/check-constants.sh`).
- **2026-08-04**: Re-audit of the repaired tree (v2.6.15) — see [docs/audit/2026-08-04.md](../audit/2026-08-04.md). **Regression verification CLEAN**: every 2.6.12–2.6.15 repair holds under execution, verified against mathematical invariants with the pre-fix files re-run as controls. 42 new findings confirmed / 8 refuted (4 high, 21 medium, 17 low; **no criticals**). Two corrections to the record, both process failures rather than code defects, and both recorded because the failure mode is what matters: (1) the 2026-08-03 audit was **not** fully discharged — six of the 70 findings were never scheduled, because repair work was driven from this roadmap's deduplicated P0–P4 *digest* rather than from the audit's **finding list**, and "all tiers closed" was then read as "all findings closed"; (2) `scripts/check-constants.sh` — the gate added to prevent the headline defect recurring — had a **25% blind spot**, its regex rejecting `_` digit separators so it skipped 35 of 145 declarations while printing a confident "110/110 verified". Fixing the gate immediately exposed a real mis-encoded constant. **A gate that reports its own coverage must have that coverage checked.**
- **2026-08-04**: v2.7.0-A/B repair batches. Ten findings closed (the 6 carried over, the 3 high, 1 medium) plus one found while fixing. Security-relevant closures are tabled above under *Closed in v2.7.0*: an out-of-bounds read (`cmat_mul`), a null-dereference family that **SIGSEGVs** (`cmat_add`/`sub`/`adjoint`/`scale`/`trace`), a **non-terminating loop** on non-finite input (`cmat_exp`), an **O(n²) resource-exhaustion** path on attacker-chosen geometry (`_bvh_build_rec`), and a **false negative from a collision query** (`time_of_impact`). Every fix except the BVH one is **mutation-proven** — the source file was reverted and the new assertions confirmed to fail. The exception is labelled rather than glossed: both forms of `_bvh_build_rec` return the same tree, so the defect is a *cost* and is guarded by a benchmark instead. Suite 1127 → **1181**; all gates green.
- **2026-08-04**: 2.7.x close-out — a **disposition record**, not a new sweep, superseding `2026-08-04.md`: [docs/audit/2026-08-04-2.7.0-closeout.md](../audit/2026-08-04-2.7.0-closeout.md). **35 of 41** numbered findings fixed across the 2.7.x line; the six open ones each carry a written reason (three are performance rewrites that regress another input class, one is `_col_in_circumcircle`'s conditioning — latent, 0/180 under `delaunay_2d`'s real geometry — one is the coverage target, and the sixth is the commitment to a new dated audit, which that file itself discharges). Four defects were found not by review but by **checking that a repair preserved behaviour**, which is the transferable part: `kdtree_within_radius` was wrong on 274/400 queries because `split_val` came from `items[split]` while the partition was made at `mid_val`, leaving **3,412** points on the wrong side of an ancestor's plane — shipped three releases, and the 2.6.14 kd-tree assertions pass on such a tree. Three corrections to the auditor's own analysis are recorded in that file, each of which had contradicted a finding and each of which was wrong; the rule kept from it is **gates beat greps**.
- **2026-08-04**: Full sweep of the v2.8.0 tree (v2.8.1, an audit release — no library code changed). Six dimensions — memory-safety, numerical, api-consistency, performance, test-quality, and a regression check on the 2.6.12–2.8.0 repairs — each swept by an independent agent and then **adversarially verified** by a second that reproduced every finding with its own harness before it entered the report. **42 confirmed / 0 refuted** (4 critical, 17 high, 16 medium, 5 low). See [docs/audit/2026-08-04-v2.8.0-full.md](../audit/2026-08-04-v2.8.0-full.md). The zero-refutation rate is not a compliment to the finders: verifiers had to reproduce **by execution**, so speculative findings died inside the verify step instead of arriving as refutations. The headline was a defect in what 2.8.0 had just shipped and verified across 298 fixtures — `delaunay_2d` silently incomplete on 15–37% of ordinary uniform-random input, with the 10× super-triangle rather than the rewrite as the cause (tabled above) — and **three of the four criticals were in the collision narrowphase**: `mpr_penetration` returning a wrong and frequently negative depth (65 of 81 box/box configurations disagree with the exact MTV, 27 with the wrong sign) and `gjk_epa_3d` O(k²) in EPA iterations, 8,576 face evaluations and **1.24 MB of never-freed arena per call**. The regression dimension re-verified the 2.6.12–2.8.0 repairs by execution and found them all holding, one apparent SE(3) failure being the verifier's own test bug. Standing lesson: **all 42 lived in code that 1801 assertions and 97% function coverage did not catch**, because coverage counts whether a function is *referenced*, not whether its contract is *checked* — "a floor, not a correctness proof". Sharpest illustration: every ODE test integrand is autonomous, so the entire DOPRI45 abscissa row is certified by nothing.
- **2026-08-04 → 08-05**: v2.8.2–2.8.4 repair arc. 2.8.2 deleted the super-triangle rather than retuning it, and is also the only place in this repo's history where **two critical repairs were implemented, adversarially verified, and rejected for regressing other input classes** — both had been reported FIXED by their implementer. The `gjk_epa_3d` O(k²) repair works (face evaluations 8,576 → 812, 4.36 ms → 0.70 ms, arena 1.23 MB → 99.6 KB, all three metrics quadratic → linear) but its flood-fill visible-set search **under-reports when rounding splits the visible region into disconnected components** — 239 of 47,134 cases, with a deterministic cylinder-vs-rotated-box reproducer returning a depth **40.7× too small**; the `mpr_penetration` rewrite was rejected on the same grounds. The pattern recorded with them: an optimisation that replaces a full scan with a smarter search inherits an invariant the full scan never needed, and the full scan is slow precisely because it assumes nothing. 2.8.3 then discharged the bulk of the audit across eight parallel repair tracks (suite 1818 → **2263**, constant gate 147 → 153). Beyond the exact-MTV narrowphase repair and the `gjk_epa_3d` out-param contract tabled above: `sequential_impulse`'s restitution period-2 orbit (an **even** `iterations` returned zero impulse and an **odd** one twice the right answer, so the result depended on the parity of a convergence parameter); `halfedge_from_triangles` **aborting the process** instead of returning its documented 0; `calc_monotone_cubic` leaving its own `[y_k, y_k+1]` box on **58,647 of 100,000** random sets, overshooting by up to 57.6, in a function that previously had **no assertions at all**; `svd_golub_kahan` accepting wide matrices; `ivl_div` returning a finite `[-1e9, +1e9]` for a zero-straddling divisor, which is not an enclosure; `bvh_query_ray` reading a `t = 0` hit — the ray origin inside the box — as a miss and discarding whole subtrees; `num_halton` raising SIGFPE at base 0 and never returning at base 1; plus NULL-handle and bounds guards across `calc_ext`, `complex`, `linalg_ext`, `num_ext`, `tensor` and `spatial`. One integration defect is recorded because **no textual conflict revealed it**: two tracks changed `spatial_hash` in ways that merged cleanly and crashed, one replacing the per-bucket vecs with an intrusive chain while the other added a full scan that read those slots as vecs — `vec_len` on a chain head is a wild pointer. 2.8.4 changed no security-relevant behaviour.
- **2026-08-05**: v2.9.0 — the abuse harness. `tests/abuse.tcyr` is a **fifth** suite (732 assertions over negative indices, zero/huge dimensions, non-conformable operands, the designed-0 return, degenerate geometry and canary checks); it surfaced **11 real defects on public entry points**, held in a known-defect register rather than deleted, and all were then repaired. Headline: `cqr_decompose` **overran its output buffer while returning `HSB_ERR_NONE`** — `cmat_set` takes its stride from `out_R`'s *own* column count, so the `m x m` `out_R` a caller sizing for a square decomposition allocates took a store past the end for every `j >= m`; measured on a 2x3 `A`, **2 of 8 guard slots clobbered** with a success code on top, against 0 of 8 for the square control. Beside it: `eigen_qr` had **none** of the four guards its own file-mate `svd_golub_kahan` already had — `eigen_qr(0, 3, …)`, `n = -3`, a null `out_vecs` and a null `out_vals` *on a matrix that converges*, each exit **139**; `eigen_power` and `lyapunov_max` did not bound `n` at all; `kdtree_build`/`bvh_build` `count == 0` half-guards; `num_modpow` SIGFPE at modulus 0, with three silent **wrong answers** found alongside it. Also here, both tabled above: `gjk_intersect_3d` missing 134 genuine interior overlaps, and the friction impulse being identically zero at every μ. Two mechanisms earned their place and are the reason the tail was visible at all — a Disposition column on the 2026-08-04 audit (**36 FIXED / 6 OPEN / 0 REFUTED** of 42) which caught a finding marked FIXED when only half of it was, and a **54-mutation sweep on the integrated tree**, 45 caught, which found that the delaunay ghost-direction invariant — the property the 2.8.2 critical was rebuilt around — **had zero assertions**, its own documented failing set passing every suite. Suite 1818 → **3294**.
- **2026-08-06**: v2.9.1 — the deferred tier. Four latent predicate defects — three in the ghost in-circle family, plus both `mpr_*` entry points still running the pre-2.9.0 containment test (tabled above) — every one found by **deriving an exact-rational oracle rather than by a failing test**, and the `mpr_*` pair only because they were re-measured *before* being touched, which changed the answer. Only `_col_dl_ic_g1`'s M¹ tie-break was wrong on *reachable* CCW input (228 of 463,086 probes, whenever the edge is parallel to `u_k`); `_col_dl_ic_g2`'s tie branch applied the winding twice (**24,156 wrong** anti-cyclic against **0** cyclic, of 343,734 decided trials per orientation) and `_col_dl_ic_g3` returned the *winding* of the ghost triple instead of the in-circle answer (**243 of 243** CW-presented triples wrong, 0 of 243 cyclic). The latter two are unreachable through `delaunay_2d`, which stores every triangle CCW and rotates by even permutations — latent, not live, and recorded because a suite that only ever reaches the cyclic half kept a 100%-wrong branch green for two releases. The security-relevant repair is `mpr_penetration`'s NULL out-param. A **fourth** non-reproducing measurement of the arc was corrected across four files, and `_col_in_circumcircle` was re-measured against exact integer arithmetic over every point quadruple of the suite's own delaunay fixtures — **0 wrong of 1,528,820**, a strict superset of the calls `delaunay_2d` can make — and deliberately left alone; it remains non-robust in isolation (36 of 400 at the original filing's magnitude range), what changed is that nothing can hand it that input. Suite **3351** across five harnesses.

- **2026-04-15**: P(-1) audit — 31 issues found, 25 fixed. See [docs/audit/2026-04-15.md](../audit/2026-04-15.md).
- **2026-05-29**: P(-1) hardening (v2.4.6) — security/CVE/supply-chain review closing the 2.4.x collision arc. No new vulnerability; 6 allocation-guard regression tests added; `mat_new` upstream item reconfirmed. See [docs/audit/2026-05-29.md](../audit/2026-05-29.md).
- **2026-05-29**: 2.5.x closeout (v2.5.4) — P(-1)/security review of the CGA operators + `mat_new_guarded`. Posture solid (fixed-size allocs, bounded loops, guarded/structural divisions); no fix needed. Earned `architecture/math.md` (equation catalogue). See [docs/audit/2026-05-29-cga-arc-closeout.md](../audit/2026-05-29-cga-arc-closeout.md).
- **2026-05-30**: 2.6.x closeout (v2.6.5) — P(-1)/security review of the new diffgeo functions (sectional/Weyl/Jacobi contractions, parallel transport, higher-form wedges). Posture solid (bounded loops, guarded divisions, dims inherit the `dim ≤ 16` cap); no fix needed. Grew `math.md §2` (differential geometry). See [docs/audit/2026-05-30.md](../audit/2026-05-30.md).
- **2026-06-15**: Cyrius 6.0.14 → 6.2.11 toolchain bump (v2.6.6). No new attack surface (no shell/FFI/syscall change). Stdlib reorg: transcendentals + matrix/linalg → `ganita`; `f64_le`/`f64_ge` adopted from stdlib `math` (NaN-correct, supersedes hisab's negation-based locals — a strict robustness improvement). Re-verified the `mat_new` overflow item: unchanged and still unguarded upstream (now `ganita_mat_new`), `mat_new_guarded` mitigation intact. 3 of 5 tracked toolchain bugs fixed on the new pin (archived). 957/957 tests, all gates green.
- **2026-06-30**: Cyrius 6.2.11 → 6.3.11 toolchain bump (v2.6.7) + sakshi 2.1.0 → 2.4.2. No new attack surface (no shell/FFI/syscall change; no library source change). `ganita.cyr` byte-identical on the new pin → `mat_new` overflow item unchanged, `mat_new_guarded` mitigation intact. Vendored `lib/result.cyr` picked up the 6.3.11 `_die` agnos-portability fix: the prior bare `syscall(60, 1)` no-op'd on agnos (undefined syscall number), so unwrap-on-`Err` **failed open** and continued with garbage; now a target-guarded abort — a robustness improvement on agnos, no change on the Linux x86_64 build path. Tracked-issue re-verify: for-empty-clauses still open on 6.3.11; no new fixes. 957/957 tests, all gates green.
- **2026-07-17**: Cyrius 6.3.11 → 6.4.66 toolchain bump (v2.6.9) + sakshi 2.4.2 → 2.4.6. No new attack surface (no shell/FFI/syscall change; no library source change). `ganita.cyr` changed bytes on the new pin but `ganita_mat_new`'s body is unchanged (still `16 + rows*cols*8`, unguarded) → `mat_new` overflow item unchanged, `mat_new_guarded` mitigation intact. The much larger 6.4.66 stdlib snapshot (new `async`/`tls`/`sandhi`/`net`/`http`/`regex` modules) is **not** pulled into hisab's build — the declared `[deps] stdlib` subset is unchanged, so no new upstream surface enters the bundle. Fixed a pre-existing `tests/modules.tcyr` compile failure (cycc identifier-lexer bug, not security-relevant); filed `issues/archived/2026-07-17-cyrius-interval-ident-lex.md`. Tracked-issue re-verify: for-empty-clauses still open on 6.4.66. 957/957 tests, all gates green.
- **2026-07-21**: Cyrius 6.4.66 → 6.4.69 toolchain bump (v2.6.10); sakshi unchanged at 2.4.6. No new attack surface (no shell/FFI/syscall change; no library source change). `ganita.cyr` byte-identical on the new pin → `mat_new` overflow item unchanged, `mat_new_guarded` mitigation intact. The 3-file stdlib delta is all upstream **hardening**, net-positive for hisab's posture: `fmt` (hex high-bit rendering + a `fmt_float_buf` non-finite guard that stops garbage output on Inf/NaN — a robustness improvement on the `symbolic` render path, byte-identical for finite inputs), `math` (float-parse exponent saturation — closes an upstream O(exp) algorithmic-complexity DoS on `"1e100000000"`-style input; hisab does not parse untrusted floats via that path, so no direct exposure, but the hardening is inherited), and an agnos-only `sys_reboot` widening (not on hisab's Linux x86_64 build path). Tracked-issue re-verify on 6.4.69 (minimal repros): interval-ident-lex **and** for-empty-clauses both still live; no new fixes. 957/957 tests, all gates green.
- **2026-08-03**: Cyrius 6.4.69 → **6.5.6** toolchain bump (v2.6.11) + sakshi 2.4.6 → **2.4.7**. A minor jump across 24 releases; no executable library change (the only `src/` edit is the `mat_new_guarded` doc comment). **This bump closes a real, previously-understated exposure.** The audit-history entries above (2026-06-15 through 2026-07-21) all recorded `mat_new` as "unguarded upstream, mitigated by `mat_new_guarded`" — correct about upstream, but they compared the *toolchain snapshots* to each other and never byte-checked the **vendored** `lib/ganita.cyr` against the pin. It was stale at **1.0.3** while 6.4.69 already shipped **1.0.4** *with* the CWE-190 guard, so hisab spent the 2.6.10 cycle building against a copy that was not merely unguarded but crash-prone: measured on this bump, `mat_new(-5, 3)` **SIGSEGV (exit 139)** under 1.0.3 and returns null under 1.0.4, with the compiler held constant and only `ganita.cyr` swapped. Re-vendoring fixes it; `mat_new_guarded` is retained as the stricter 16M-element cap. **Process change:** the vendoring check is now `lib/*.cyr` byte-compared against `~/.cyrius/versions/<pin>/lib/` (which surfaced this), not toolchain-vs-toolchain. Two further **defensive** fixes, both toolchain-driven: all four `.tcyr` harnesses exited with `assert_summary()`'s raw failure count, so exactly 256/512/768 failures truncated to 0 in the 8-bit wait status and **scored PASS** — demonstrated with a 256-failure probe, then clamped (this was a CI-gate integrity hole, not a library vulnerability); and the `sys_exit_group` epilogue replaced `syscall(SYS_EXIT, …)`, which terminates only the calling thread (no impact on single-threaded hisab, correctness-by-construction going forward). `cyrius fuzz` now discovers `tests/*.fcyr` — the harness had never actually executed under `cyrius fuzz` and passes on first real run. Remaining stdlib delta (`io`, `vec` +`vec_sort_by`/`vec_select_nth`, two syscall peers) adds no surface hisab links. Tracked-issue re-verify on 6.5.6 (minimal repros): interval-ident-lex **and** for-empty-clauses both still live; cli-arg-clobber not re-tested (destructive); no new fixes. **961/961** tests (edge_cases 163 → 167: +4 assertions pinning the upstream `mat_new` contract, mutation-proven — reverting `lib/ganita.cyr` to 1.0.3 crashes the suite at exit 139 instead of passing), fuzz 1/1, all gates green.
- **2026-08-05**: Cyrius 6.5.6 → **6.5.8** toolchain bump (v2.9.0) + sakshi 2.4.7 → **2.4.8**. **This entry records a hole in the trail, not a finding.** Unlike every dedicated bump release above, this one and the 6.5.9 one below were taken *inside* feature releases, and **no stdlib delta was itemised for either** — the CHANGELOG's 2.9.0 section names the new pin and says nothing about `lib/`, and the tracked toolchain issues were not re-verified until 6.5.9 the following day. Measured here from the pin-bump commit rather than left blank: 11 vendored files changed (`alloc`, `fmt`, `io`, `string`, `syscalls` and six per-platform `syscalls_*` variants), so unlike the "no syscall change" bumps above the delta **does** touch hisab's Linux x86_64 arm — spot-checked, `syscalls_x86_64_linux.cyr`'s change is the addition of `SYS_FCHOWNAT = 260` and a `sys_fchownat` wrapper, which hisab does not call. The `alloc`/`fmt`/`io`/`string` changes carry no recorded analysis. Nothing is suspected; the point is that a bump folded into a feature release does not get the scrutiny a bump release gets, and the scrutiny is the mitigation.
- **2026-08-06**: Cyrius 6.5.8 → **6.5.9** toolchain bump (v2.9.1); sakshi unchanged at 2.4.8. Also unitemised at the time, and reconstructed here from the pin-bump commit: two vendored files changed — `syscalls_x86_64_agnos.cyr` (agnos only, not on hisab's build path) and `alloc.cyr`, which is on a path hisab uses — 6.5.9 gave the arena an **exhaustion policy** and growable chunks, taking the header from 24 to 56 bytes. The upstream defect behind it is worth recording because hisab is exposed to the same shape: the primitives already returned 0 correctly on exhaustion, but with no option type and no error channel through the `_a` families a `Str` of 0 is indistinguishable from a valid one, so "arena too small" surfaced as a SIGSEGV several layers from the allocation — and threading a route onto an arena, a change whose whole purpose is to stop leaking, turned a leak into a crash. The default is unchanged (`ARENA_FULL_NULL`), so every existing arena behaves exactly as before; hisab's arena use is confined to `einsum.cyr`, and the header-layout change is invisible behind the API. Tracked-issue re-verify on 6.5.9 (2026-08-06): for-empty-clauses and cli-arg-clobbers-source both **still live**; interval-ident-lex **substantially resolved** — the reservation stands by design, but the misleading diagnostic that was the actual complaint is fixed.
- **2026-08-09**: Cyrius 6.5.9 → **6.5.16** toolchain bump (v2.9.2) + sakshi 2.4.8 → **2.4.10**. Seven releases; **no library source change** — the `dist/hisab.cyr` diff is the version header alone. Re-vendored via `cyrius lib sync`; all 30 vendored files byte-match the 6.5.16 snapshot, `cyrius.lock` 30 deps, verify 30/30. Stdlib delta 10 files plus the transitive `result.cyr`: `alloc` (6.5.10 inlined the two accessor loads in `alloc_via`/`realloc_via`/`free_via`/`reset_via` and removed the arena shims — hisab makes **zero** calls to `alloc_via`/`allocator_new`/the removed shims, and the four allocator functions it does call are byte-identical, so cyrius's own "5.1 ns of 15.1 ns" figure is a measurement of a path hisab does not take and is not restated as a hisab number), four **non-Linux-x86_64** `syscalls_*` variants carrying the 6.5.15/6.5.16 macOS work (vendored for snapshot parity, no impact on the build target), and minor changes to `io`/`args`/`fnptr`/`tagged`/`result`. `sakshi.cyr` at 2.4.10 is byte-identical to what 6.5.16 folds into its own `lib/`, and its one behaviour change reaches nothing here — hisab declares sakshi but calls it from no file in `src/`, `tests/` or `examples/` and registers no emit hook. The pin crossed **6.5.13, whose upstream CHANGELOG section is an empty header** though it shipped a distinct `cycc` binary and one agnos-only stdlib file; recorded because the audit trail has a hole in it, not because anything is suspected. **The bump's security content is three gates that were green while checking nothing, none of them found by a test failing.** (1) `cyrius distlib`'s bundle self-check — repaired in 6.5.14 after never once having run, since it compiled to `/dev/null`, whose `.tmp.<pid>` sibling cannot be created — now **rejects any bundle that references a stdlib global or enum constant**. It compiles the bundle alone under `_cc_allow_undef`, a flag read in exactly two places in cycc, both in the *fixup* stage, both gating `reachable undefined function(s)`; an unresolved **name** dies far earlier, in the frontend (`parse_expr.cyr:585-593` prints `undefined variable '…'` and calls `syscall(SYS_EXIT, 1)`), so the suppression cannot reach it **by construction**. hisab's bundle reads `F64_ONE` at `dist/hisab.cyr:111` — the ordinary way to write `1.0` in a language with no float literals — so both `ci.yml` and `release.yml` ran a bare `distlib` under `bash -e` and **aborted before the drift check they exist to run**: the release gate was red on a correct bundle. Both now tolerate exactly that signature and fail on any other `distlib` failure, and the coverage the broken self-check was meant to give is replaced by the stronger `cyrius check --with-deps dist/hisab.cyr`, which compiles the bundle with the stdlib actually in scope, the way a consumer builds it, with no error category suppressed. Sandbox-tested across the 69 repos on this machine carrying a `[lib]` block: **44 fail** once pinned to 6.5.16. Filed at [`issues/archived/2026-08-09-cyrius-distlib-selfcheck-rejects-stdlib-globals.md`](issues/archived/2026-08-09-cyrius-distlib-selfcheck-rejects-stdlib-globals.md). (2) **CI's version-consistency gate passed vacuously** — `grep -q "$VERSION" CHANGELOG.md` is an unanchored regex whose dots are wildcards, and `2.9.2` matched `32,942,104 B` in an unrelated benchmark line at `CHANGELOG.md:498`, so the gate would have gone green on a release whose CHANGELOG section was never written. Now `grep -qF -- "## [$VERSION]"`, with CI additionally asserting `src/main.cyr`'s printed version string and `dist/hisab.cyr`'s header against `VERSION` (the CLI string was a hand-edited literal that `scripts/version-bump.sh` rewrote. ⚠ The reason given here — *"Cyrius has no build-time interpolation"* — was true on the date of this entry, 2026-08-09, and went **false four days later**: cyrius 6.5.21, 2026-08-13, shipped `CYRIUS_PKG_VERSION`, and the sentence then stood for a further four weeks. **A claim about a dependency is a measurement and it goes stale silently** — this repo's own recorded lesson, in its own threat model. 2.19.0 adopted the symbol after re-probing it on 6.6.2, so the literal is gone and the drift this gate existed to catch is structurally impossible; the end-to-end check is now CI's *Verify printed version*, which runs `build/hisab` and compares its output to `VERSION`). This is the same class as the 256/512/768 exit-code truncation closed on the 6.5.6 bump: a CI-gate integrity hole, not a library vulnerability. (3) **`scripts/bench-history.sh` recorded the MAX of each benchmark, not the average, in every row it has ever written** — 44 of 55 rows in the most recent run. It matters here because `bench-history.csv` is the evidence base for the resource-exhaustion rows tabled above (`_bvh_build_rec` 2.722 s → 15.5 ms; the two 2.6.15 O(n²) paths): a baseline built on a single worst sample cannot distinguish a 2× slowdown from a scheduler hiccup — consecutive max-based rows swung **−93% to +742%**, against a measured `avg` spread of **3.5% median** (worst 6.9%, 0 of 55 above 20%) across three back-to-back runs of the same binary. The parser now anchors on the harness's named fields, a non-matching line is a hard error rather than a silent skip, and `benchmarks.md` compares only rows sharing the newest run's `stat`. **No performance claim is made in 2.9.2**; it establishes the first correct baseline. Also: `dist/hisab.deps` is now tracked, so consumers auto-resolve hisab's 15 stdlib leaves instead of hand-declaring them with no error on under-declaration. Tracked-issue re-verification on 6.5.16 is recorded separately, in the roadmap's *Toolchain* paragraph at the 2.9.2 tag (`git show 2.9.2:docs/development/roadmap.md`; the roadmap no longer carries it); this entry states no verdict of its own. Suite **3351** across five harnesses, constant gate 153/153, lint 0 warnings and fmt 0 drift across all 43 sources, vet 2 deps / 0 untrusted / 0 missing, fuzz 1/0, `cyrius coverage` 588/591 functions (99%) over 35/35 files; all gates green.
- **2026-09-14 (consolidating a gap: 6.5.16 → 6.6.4 across 2.10.0–3.2.0, seven bumps, none itemised
  here at the time)**. Security-relevant facts from that arc, each recorded in CHANGELOG.md with its
  measurement: **2.12.0** — eight public entry points could end the caller's process on hostile
  sizes, one of them (`sequential_impulse`, `iterations = 0`) writing ~16 KB past a 64-byte buffer
  and returning success (CWE-787); every parameter-sized allocation is now bounded by a DERIVED cap.
  **2.19.0** — `#must_use` on the 44 (now 249) fallible declarations, gated in CI because it is a
  compiler diagnostic the lint grep cannot see; the `HSB_ERR_*` codes became an enum after a mutant
  made two of them COLLIDE with no test noticing. **3.0.0** — fallible entry points return
  `Result<T, E>`; the hazard is a `Result` in argument position degrading silently to its tag
  (`Ok` = 0 = `HSB_ERR_NONE`), so `scripts/check-result-migration.sh` gates it and the migration
  guide leads with it. **3.0.1** — the supply-chain finding above (installed pin snapshot mutable,
  silent re-lock), filed and fixed upstream in 6.6.4. **3.1.0 / 6.6.4** — the API boundary is
  declared (`public`) and, from 6.6.4, enforced by cycc on every resolution path (`&_private_fn`
  and the `public enum` leak were hisab filings). ⛔ **Two wrong-code compiler defects found by
  hisab's own suites in this arc**, both filed upstream with self-proving repros: 2.11.3's
  `f64v_*` destination slot read from a stack slot nothing wrote (all 21 SIMD handlers; repaired
  in 6.6.2), and 3.2.0's register picker dropping an intrinsic's destination-slot store when a
  derived setter's value reads the same object through its getter (wrong on 6.6.0–6.6.4;
  **repaired in 6.6.5 and closed in 3.2.1** with a paired measurement, `m3_mul_vec3` keeping its
  hoisted form because every live consumer then compiled the bundle under a pin below the fix; by
  2026-09-30 prakash (6.6.6) and dhvani (6.6.10) pinned above it, and six consumers on 6.6.3 still
  sat below it). A
  miscompile is a supply-chain risk this threat model had not named. 3.2.0 audited every suite
  binary once, by hand with objdump, for unwritten destination slots (0 in the shipped tree), and the
  shape is documented in CONTRIBUTING.md's code-style rules. Since 3.3.6 the audit is a script,
  `scripts/check-miscompile.sh`, run by hand at a release and at every pin bump (not in CI, which
  installs one toolchain): it builds the shipped bundle under the lowest live consumer pin (cyrius
  6.6.3) and the manifest pin from pinned scratch dirs, as a consumer does, and checks in every
  function that each frame slot read is written somewhere in it and each packed-SIMD operand's base
  comes from a written slot; `--suites` repeats it on the six suite binaries, and `--selftest` shows
  it finding the 3.2.0 slot under 6.6.4 and nothing under 6.6.5. It cannot see a slot that is
  written but by the wrong variable, a slot written only on another path, or values kept in
  registers: it detects one known class and does not prove a build correct.
- **2026-09-21**: Cyrius 6.6.4 → **6.6.6** toolchain bump (v3.2.1), crossing 6.6.5; ganita
  1.2.5 → 1.2.6, sakshi 2.5.2 unchanged. No library source change; 4429/4429 with byte-identical
  suite output on both compilers. Security-relevant upstream content, checked for exposure rather
  than assumed: 6.6.6's Windows `O_APPEND`/`O_TRUNC` silent corruption (hisab opens no files),
  CVE-44 (installer staged its tarball and signature at fixed `/tmp` names — hisab's CI pipes the pin
  into the upstream installer, which now stages in a private dir) and CVE-45 (an included file or
  macro body could forge the `#@file` marker `private` visibility is enforced against — hisab has
  no `#define` and its public-surface gate probes calls, so a forged marker would have shown up as a
  refused public item or an accepted private one; 891 / 458 probes unchanged). One new upstream
  filing from this bump, **not security-relevant**: `lib/bench.cyr` 6.6.5 reports a benchmark `min`
  above its own `avg` for sub-40 ns fixed-batch rows (a statistic, not a code path; hisab's recorded
  `avg` unmoved). ⛔ **A consumer-facing constraint found here, undocumented since 3.1.0**: cycc
  6.6.2 refuses every 3.1.0+ bundle (`public struct` + `#derive`), so a consumer on 6.6.2 that
  bumps `[deps.hisab]` past 3.0.1 gets a build failure, not a silent one — stated in README and the
  migration guide.
- **2026-09-30**: Cyrius 6.6.6 → **6.6.12** toolchain bump (v3.2.2), crossing 6.6.7–6.6.11;
  ganita 1.2.6 → 1.2.9, sakshi 2.5.2 → 2.5.6. The vendored tree byte-matches the tags, and the lock
  is 32/32.
  - **Security content, checked for exposure rather than assumed.** These releases fix **CVE-46 to
    CVE-58**. hisab is not exposed to any of them:
    - CVE-46–48, `defer`/`secret var`: none in hisab.
    - CVE-49, `cyrius self` staging in shared `/tmp`: CI does not call it.
    - CVE-50, 53, 54, 56, 57: http, ws, the resolver and `log_info_kv` buffers. hisab does no
      networking or logging.
    - CVE-51 (macOS) and CVE-58 (cxvm): targets hisab does not build.
    - CVE-52, a stray `@` accepted: none outside comments.
    - ⭐ **CVE-55, a visibility bypass.** A multi-line string literal shifted file attribution, so a
      call to another file's `private` fn compiled. hisab has no multi-line string, and its
      public-surface gate probes calls, so a bypass would show as an accepted private item. It reads
      891 public / 458 non-public refused, unchanged.
  - **The change that matters here is correctness.** 6.6.8's IEEE `f64_neg` and saturating `f64_to`,
    6.6.10's float typing of builtin results, and ganita 1.2.8's `pow` changed 14 assertions'
    results, each checked (CHANGELOG 3.2.2).
  - **One upstream filing from this bump, not security-relevant.** ganita's `atan2` ignores a zero's
    sign and answers NaN at x = ±0 with −π/2. It was filed in ganita with a repro and is pinned here
    as a tripwire.
  - **The 2026-09-21 bench filing closed.** It was fixed in 6.6.9 and verified as a pair.
- **2026-09-30**: v3.3.0 — **the public surface is enforced, not just declared.** `dist/hisab.cyr`
  is `private` (`src/visibility.cyr`, first in `[lib]`), so a consumer naming anything not marked
  `public` is refused at compile time and no binary is emitted.
  - **59 names left the reachable surface**:
    - 25 `_` internals that other modules reached, which 3.1.0 had to mark `public`;
    - 15 names that were public by accident;
    - 19 for `GeoJet`: the struct, its 9 derived getters, and 9 setters that let a caller replace
      any slot. The vector slots are still returned by reference, so their components stay
      writable through `HVec3_set_*`. 3.3.0 said `kind`, `t`, `ss` and `face` no longer were.
      ⛔ **That was false.** Type names carry no visibility in Cyrius, so
      `var j: _GeoJet = geo_jet_sphere(...); j.kind = 77;` compiled against the 3.3.0 bundle and
      rewrote the field (exit 42 under 6.6.3 and 6.6.12, probed 2026-09-30). 3.3.1 replaces the
      struct with a manual offset layout: that statement no longer compiles ("no struct type in
      scope"). A raw `store64` through the jet pointer can still write any slot; no bundle can
      prevent a write through a pointer the caller holds.
  - **Verified from pinned dirs on the final bundle.** Under 6.6.3, 6.6.6, 6.6.10 and 6.6.12, a
    consumer-shaped program runs correctly. All 511 non-public probes are refused under 6.6.3, 6.6.4
    and 6.6.12. 6.6.2 still refuses the bundle with the known `#derive` error. ⚠ Two 6.6.3 caveats:
    - `&_private_fn` reaches a private function there; that is upstream, fixed in 6.6.4.
    - The first draft LEAKED `_SYM_EPS` there (510 / 511). It sat right after a `public enum`, the
      slot 6.6.2 and 6.6.3 export. Gate claim 5 now refuses that shape in the shipped bundle.
  - **No consumer is broken.** A word grep of all 14 repos carrying a bundle finds none of the 59
    names. The control finds `svara`'s `num_fft` call, and the same alternation matches 389 lines
    of the 3.2.2 tree.
  - ⚠ **Enum constants carry no visibility in Cyrius** — "always public", by design. A non-public
    enum's members stay readable, so the gate now requires them to be `_`-named. That was found
    when the gate's exactness claim caught `FLOAT_RENDER_BUF` leaking. The modules themselves are
    not flipped, so a consumer that `include`s `src/` files directly sees no boundary, which is
    documented in README and the migration guide.
  - **Three defects tabled above**: integer overflow in modular and divisor arithmetic above 2^62,
    including two non-terminating calls; the `_perm` read-before-init; and `linalg_sort_desc`'s
    out-of-bounds write.
  - **A pre-tag adversarial review** ran 8 agents, a reviewer and a refuting skeptic for each of
    four dimensions. It confirmed 17 of 18 findings, and all 17 were repaired before tagging. Among
    them: the 6.6.3 leak above, a mis-encoded tolerance constant, and seven ways to pass the
    public-surface gate while a non-`_` name stayed readable from the private bundle.
- **2026-09-30**: v3.3.1 — **inputs that ended the caller's process, gates that could not fail,
  and two 3.3.0 safety claims that were false.** Every item was reproduced on the shipped 3.3.0
  bundle first, from a dir pinned to cycc 6.6.12.
  - **Process-ending inputs closed** (CWE-476 / CWE-190 / CWE-129 shapes):
    - `delaunay_2d` and `detect_islands` aborted (`vec: index out of bounds`, exit 1) on an `n`
      past `vec_len`, and SIGSEGVed on a null vec;
    - `calc_gradient` / `calc_jacobian` / `calc_hessian` / `calc_partial_derivative` stored
      through `alloc`'s designed 0 at n = 3e8;
    - `opt_levenberg_marquardt` let `n_residuals * n_params * 8` wrap to 16 bytes;
    - seven diffgeo entry points read null pointers.

    All now return their designed error value, each asserted in `tests/abuse.tcyr`, and each
    assertion was mutation-proved.
  - **The CI security scan could not fire.** 3 of its 6 patterns (raw execve, raw fork,
    `sys_system`) were invalid basic regexes, and grep's exit 2 went to `/dev/null`. A planted
    `syscall(59, …)` in `src/` passed. The scan is ERE now, a grep error fails it, and every
    pattern must fire on a planted file before `src/` is scanned.
  - **The lock gate passed with no lockfile.** `cyrius deps` writes a fresh `cyrius.lock` when
    none exists, and the verify ran only `if [ -f cyrius.lock ]`. Deleting the lock turned CI and
    release green ("32 verified"). The committed lock is now required before `cyrius deps` runs.
    A tampered hash in a committed lock was always caught.
  - **3.3.0's `_GeoJet` protection did not hold** (see the 3.3.0 entry above). The struct is now
    a manual offset layout, so typed field writes no longer compile. A raw `store64` through the
    pointer still can write a slot.
  - **The documented autodiff closure recipe SIGSEGVed** inside `opt_lbfgs` on cycc 6.6.3, the
    pin of six direct consumers. A capturing closure called as a bare `fncall2(...);` statement is
    lowered wrongly by cycc 6.6.2–6.6.4. hisab binds every such call now, and CI fails on a new
    bare one.
  - **Three of hisab's own gates lost coverage silently, and now have floors:**
    - `check-constants.sh`'s duplicate-global arm matched 0 of 221 declarations;
    - its population floor lagged by 4;
    - `check-public-surface.sh` read `#inline fn` lines as comments, so 18 private accessors went
      unprobed (511 → 493) with the gate green. Found during this release.
  - Suites **4575**, constants 163/163, public surface 704 declarations / 847 probes, 511 of 511
    non-public probes refused. 6.6.2 still refuses the bundle; 6.6.3, 6.6.6, 6.6.9, 6.6.10 and
    6.6.12 run consumer-shaped programs correctly.
- **2026-10-01**: v3.3.2 — **stale claims settled, dead code out, and three defects found on the
  way.** Each defect was reproduced on the shipped 3.3.1 bundle under cycc 6.6.12.
  - **A heap overwrite closed** (CWE-190 → CWE-787): `num_tridiag_solve` formed `n * 8` with
    nothing bounding `n`, so n = 2^61 + 1 wrapped it to 8 bytes and the forward sweep wrote past
    both workspaces (6–8 nonzero words in a fresh `alloc(64)` after the call; exit 139 with large
    caller arrays). It now returns `Err(HSB_ERR_ALLOC)` above `ALLOC_MAX / 8`, asserted at both
    wrap points with a canary.
  - **Two fabricated answers removed**: `cx_div(a, NaN+0i)` and `cx_inv(NaN+0i)` returned the
    pole sentinel `0+0i` (since 2.15.0); `sym_const_to_str` rendered 21 negative near-integers in
    (−8, −1) one too high.
  - **Known, not repaired** (the maintainer's decision): `simplex_2d` / `simplex_3d` jump by about
    0.57 where the containing simplex changes. A correctness defect in noise output, not a
    memory-safety one.
  - **Documents**: SECURITY's Known Limitations and this model no longer describe `svd_compute`
    as going through AᵀA or the Jacobi eigensolver as O(n⁵), or name a dead global as the MPR
    iteration limit. The process-global state row above now lists every module global written at
    run time.
  - Suites **4606**, constants 155/155, public surface 704 declarations / 847 probes, 492 of 492
    non-public probes refused (19 dead private names deleted). 6.6.2 still refuses the bundle;
    6.6.3, 6.6.6, 6.6.9, 6.6.10 and 6.6.12 run consumer-shaped programs correctly.
- **2026-10-01**: v3.3.3 — **silent wrong answers in linalg, num and calc, and the NaN-true guard
  class.** The [3.3.3] rows plus the 3.3.2 leftovers, under one release criterion that two
  adversarial reviews enforced: no input comes out worse than on 3.3.2.
  - **Silent wrong answers made right or loud** (CWE-682): `cqr_decompose` wiped subnormal blocks
    with rc OK; `svd_golub_kahan` / `eigen_qr` returned rc OK with NaN or invented values on finite
    wide-span input (450 rows of 14,784; now 0, loud); `eigen_power` answered A[0][0] for every
    diagonal or triangular matrix; `svd_truncated` reported Ok on ganita's failure; BiCGSTAB's
    breakdown tests were scale-dependent; `num_divisor_sigma`, `num_extended_gcd` and `num_sobol`
    wrapped or truncated silently; `time_of_impact` fabricated its normal on every swept impact.
  - **Fabricated answers for NaN input** (the class `complex.cyr` has tracked since 2.6.14): 48
    `f64_gt(x, 0) == 0` guards and the wider `!= 1` spelling audited site by site; the reachable
    launderings in geo, cga, lie, solve_pgs, delaunay_2d, time_of_impact and the geo_jet builders
    now propagate NaN or refuse. Two documented contracts reversed (2.10.2, 2.17.0).
  - **A crash removed** (CWE-369): `num_continued_fraction_rational` raised SIGFPE on two inputs.
  - **A gate that could not fail**: `check-constants.sh` accepted any value for a constant at
    ±DBL_MAX (tolerance +Inf); it now takes the step below.
  - **Found, carried to [3.3.4]** (not reached before the cut): interval arithmetic rounds to nearest,
    not outward; geo_aabb_aabb's NaN reading; ganita's SVD non-convergence and non-finite input.
  - Suites **6038**, constants 161/161, public surface 704 declarations / 847 probes, 520 of 520
    non-public probes refused. 6.6.2 still refuses the bundle; 6.6.3, 6.6.6, 6.6.9, 6.6.10 and
    6.6.12 run consumer-shaped programs correctly.
- **2026-10-03**: v3.3.4 — cyrius 6.6.12 → **6.6.14** (ganita 1.2.9 → 1.2.11), the roadmap's [3.3.4]
  rows, and the closure of hisab's `atan2` filing.
  - **Supply chain.** 31/31 stdlib files byte-match the 6.6.14 tag, sakshi 2.5.6 its tag, lock 32/32.
    6.6.13 made `f64_le`/`f64_ge`/`f64_trunc` compiler builtins (a consumer bumping must re-vendor
    `lib/math.cyr`, or the old file is refused loudly). 6.6.13/6.6.14 fix CVE-59…CVE-67: eight in
    the TLS/libssl layer, which hisab never vendors or calls, and CVE-62 (a `[deps.NAME]` header with
    `/` or `..` cloned outside the dep cache), which hisab's one dependency name, `sakshi`, cannot reach.
  - **A silent override closed.** ganita 1.2.11 added `f64_tan`; hisab's own public `f64_tan` replaced
    it program-wide under last-definition-wins, and CI's duplicate gate (`duplicate symbol` only) could
    not see a `duplicate fn`. hisab's is retired and the gate now fails on `duplicate fn` too.
  - **Fabricated answers for NaN or extreme input repaired**: the ray/box slab tests laundered a NaN
    into a finite hit with a real face (`D034`); `geo_aabb_aabb`, the quadtree/octree inserts and the
    BVH ray leaf test turned NaN input into contacts and stored points (`D058`); inverted boxes broke
    the BVH walk's pruning; the spatial hash put +Inf in −Inf's cell under the six consumers' 6.6.3,
    and a NaN radius returned every entry; the Lie maps and normalize returned the identity or zero
    for subnormal input (`D086`, `D087`); `hvec3_angle` returned 0 for perpendicular vectors
    (`D089`); `time_of_impact` reported impacts from flushed arithmetic (`D045`); the collision entry
    points disagreed on non-finite shapes; `cga_blade_inverse` returned zero for non-null blades
    (`D052`); `solve_pgs` dropped NaN; interval endpoints sat inside the exact bound.
  - **Injection**: `sym_to_latex` wrote variable names raw, so `%`, `{` or `$` broke the output and a
    name such as `\input{f}` became a TeX command (CWE-74). The ten TeX specials are escaped.
  - **Two cyrius and two ganita defects filed upstream** with the maintainer's approval (records in
    `issues/`); hisab is unexposed to the cyrius pair and answers or refuses the ganita pair itself.
  - **Carried, not repaired** (roadmap [3.3.5]): among them, finite collision shapes near DBL_MAX are
    now misses (a right → wrong this release introduced), `ivl_sin` does not enclose below cyrius 6.6.9,
    and Delaunay is wrong on mixed-magnitude sets at scale 1.
  - Suites **7073**, constants 177/177, public surface 703 declarations / 846 probes, 616 of 616
    non-public probes refused. 6.6.2 still refuses the bundle; 6.6.3, 6.6.6, 6.6.9, 6.6.10, 6.6.12,
    6.6.13 and 6.6.14 run a cross-module consumer program.
- **2026-10-31**: v3.3.7 — cyrius 6.6.14 → **6.6.20** (ganita 1.2.11 → 1.2.14, sakshi 2.5.6 → 2.5.7),
  the roadmap's [3.3.7] rows, and the four open filings closed.
  - **Supply chain.** 32/32 stdlib files byte-match the 6.6.20 tag (new: `lib/poison.cyr`, which
    `alloc.cyr` includes only under `#ifdef CYRIUS_POISON`), `lib/sakshi.cyr` matches sakshi 2.5.7's
    `dist/`, and the lock verifies 33/33. `cyrius lib sync` left `lib/atomic.cyr` at its 6.6.14
    content and the lock kept sakshi 2.5.6's commit row; each was settled by the documented remedy
    (compared with the tag and accepted with `deps --relock`; the lock deleted and regenerated). The
    bundle now names its own stdlib (a `# Requires` block, 7 leaves in `dist/hisab.deps`).
  - **Crashes become refusals**: `svd_golub_kahan`, `calc_bspline`, `calc_nurbs` and
    `calc_monotone_cubic` stored through a refused allocation (exit 139); they return
    `Err(HSB_ERR_ALLOC)` or the designed 0. 238 of 364 allocation sites are still unchecked
    (roadmap [3.3.8]).
  - **Fabricated answers refused**: a σ finite only by rounding past the overflow line (all three
    SVD entry points), `eigen_power` below an isolated diagonal entry, `num_bisection` on a same-sign
    bracket whose product underflows, `lyapunov_max` on non-finite input or an overflowing Z.
  - Suites **9023**, constants 211/211, public surface 703 declarations / 846 probes, 854 of 854
    non-public probes refused. 6.6.2 still refuses the bundle; 6.6.3, 6.6.6, 6.6.9, 6.6.10, 6.6.12,
    6.6.13, 6.6.14 and 6.6.20 run a cross-module consumer program.
- **2026-10-31**: v3.4.0 — cyrius 6.6.20 → **6.7.9** (ganita 1.2.14 → 1.2.15, sakshi 2.5.7 → 2.5.8),
  the roadmap's [3.3.8] and [3.4.0] rows, and the D102/D103 audits
  (`docs/audit/2026-10-31-v3.4.0-full.md`).
  - **Supply chain.** 32/32 stdlib files byte-match the 6.7.9 tag and `lib/sakshi.cyr` sakshi 2.5.8's
    `dist/`; the lock verifies 33/33. `atomic.cyr` and `boxed.cyr` (comment-only changes at the tag)
    were accepted with `deps --relock`, and the stale sakshi 2.5.7 lock row was removed by
    regenerating the lock. sakshi 2.5.10 also pins 6.7.9 but makes every build warn that `./lib/`
    shadows the pinned 2.5.8, so 2.5.8 is vendored.
  - **Crashes become refusals**: the allocation census found 286 of 449 sites unchecked tree-wide;
    every unchecked site now returns its function's designed failure except einsum's arena requests
    (which cannot be refused once the arena exists) and two with no failure channel (documented).
    (Since 3.4.1 einsum has no arena: its scratch is static.)
    `svd_golub_kahan` no longer writes past an undersized out-param; `solve_*` and six linalg entry
    points refuse null and n ≤ 0 handles; `bvh_build` and the BVH queries fail cleanly at every
    exhaustion point (the stdlib `vec_push` exits the process on refusal, so pushes go through a
    checked path).
  - **Fabricated answers become `Err` or the right value**: 27 public names retired for `_checked`
    replacements (`docs/guides/migration-3.4.md`); `expr_eval`'s write to fd 2, the only I/O in
    library code, is gone.
  - **The collision support contract** (`geo_advanced.cyr`): a support function owes noise
    ≤ 2^-46·M; a pair separated by more than ~4·2^-46·M is never answered as a contact; the five
    entry points give one verdict per ordered pair.
  - Suites **10593**, constants 258/258, public surface 703 declarations / 846 probes, 1053 of 1053
    non-public probes refused. 6.6.2 still refuses the bundle; 6.6.3, 6.6.6, 6.6.9, 6.6.10, 6.6.12,
    6.6.13, 6.6.14, 6.6.20 and 6.7.9 run a cross-module consumer program, bit-identical except
    `cx_powf(·, ±Inf)` on 6.6.3 / 6.6.6.
- **2027-01-01**: unreleased after v3.7.1, no toolchain move. `bspline.cyr`, the `cdt_*` functions and `orient3d_sign`.
  - **No heap and no module global is used**, so none of them adds to the process-global state above: the records and the
    triangulation are the caller's memory, and the exact steps' scratch is on the stack (29 KB at most).
  - **An independent review found a read past the caller's knots** (a last knot repeated more often than it has to be, when corners
    are counted) and a bound of 0 where one weight vanished beside another. Both are repaired: the count stops at the array's end, and
    weights more than 2^400 apart are refused when the record is made.
  - **Work that grew with the square of the input by its shape alone** (a line with one far point, many edges from one point) is gone. What
    is left is the edge that thousands of others cross, which the caller's own points have to make.
- **2027-01-01**: v3.7.0, no toolchain move. 3D noise with a period, `ivl_cos` / `ivl_ln` / `ivl_pow`, `sym_solve`,
  `sym_solve_bracket`, `sym_eval_interval`.
  - **No caller's number sizes a buffer or a loop without a bound.** The cell search looks at 125 cells at most, whatever the periods;
    periods and octaves are checked before anything is formed from them (a period above 2^52, or one the last octave takes there, is
    refused, since an index past it is no longer exact). The noises allocate nothing. `fbm_3d_periodic` runs as many octaves as it is
    told, as `fbm_3d_checked` does, and the solvers as many steps.
  - **A refused allocation is an `Err` at every point**: each of the three symbolic entry points, with its allocations refused one
    after another, answers `HSB_ERR_ALLOC` with `out` untouched until nothing is refused. They take no global heap under a scope.
  - **A tree from outside**: `sym_eval_interval` walks any depth on its own stack and a shared node about once, so x doubled 60
    times is 60 nodes. An exactness test in `ivl_pow` that wrapped an i64 was found and repaired before release.
  - Suites **17217**, constants 616/616, public surface 954 declarations / 1180 probes, 1856 of 1856 non-public probes
    refused.
- **2026-12-30**: v3.6.2, no toolchain move. `vecval.cyr`'s f64 sums that cancel or tie are exact sums of doubles.
  - **The buffers are bounded by the callers' constants.** `_vd_xsum` works in place on 6 words (3 products), 18 (three
    squares of a difference held in two doubles) or 22 (the same and a midpoint's square), all on the call's stack, and its
    expansion never holds more words than terms it has read. Component counts are 2 or 3 and are not the caller's.
  - A cross product the integers took 25 µs over takes 0.3 µs, so with components in [2⁻⁴⁰⁰, 2⁴⁰⁰) no choice of input makes a
    dot, cross product, length or distance slow. Outside it the integer tier stands (61 µs for (3, 4, 0)·2¹⁰⁰⁰).
  - Suites **16841**, constants 614/614, public surface 944 declarations / 1170 probes, 1822 of 1822 non-public probes
    refused.
- **2026-12-30**: v3.6.1, no toolchain move. `num_fft`'s loops exchanged and its points read through raw pointers.
  - **The accesses are the same words.** A stage touches each of the n points once, as before, and n is checked before the
    first one; `data` must hold 16 n bytes, as the comment says. Nothing is allocated and no state is kept.
  - Suites **16814**, constants 614/614, public surface 944 declarations / 1170 probes, 1819 of 1819 non-public probes
    refused.
- **2026-12-20**: v3.6.0, toolchain 6.7.24 (ganita 1.5.1, sakshi 2.7.1), floor 6.7.23. The port gates and every open filing.
  - **More storage is the caller's, and hisab cannot check its length**: the packed records (`HVec2f` to `HMat4d`), the
    complex `_into` forms, `eigen_symmetric_tol` (`n^2` words of scratch) and `least_squares_poly` (8 n + 12 (degree + 1)).
    Each length is in the function's comment, and `tests/modules_d.tcyr` pins it with a canary after the buffer.
  - **No new process-global state**: every function added here is safe on several threads at once. `orient2d_sign` answers
    from its own stack frame, where the predicate behind `delaunay_2d` shares two buffers.
  - **NaN is not dropped on the new toolchain**: from 6.7.21 `f64_max` and `f64_min` return the other operand, so earlier
    releases reported a hit on a box with a NaN corner. hisab's slab, SDF and interval code uses `hisab_max` / `hisab_min`.
  - **Refusals instead of doubtful answers**: a polynomial fit double-double cannot certify, and a Jacobi whose budget
    ran out, are errors.
  - Suites **16808**, constants 614/614, public surface 944 declarations / 1170 probes, 1818 of 1818 non-public probes
    refused. 6.7.22 refuses the bundle; 6.7.23 and 6.7.24 build a cross-module program with no warning, same output.
- **2026-11-14**: v3.5.0, no toolchain move. The [3.5.0] rows: constants and conventions, and the
  answers that stood in for "no answer".
  - **Constants a consumer could write are gone**: the 23 `public var` constants (`GJK_MAX_ITER`,
    `EPA_MAX_ITER`, the `GEO_*` tags, `F64_POS_INF`, …) are enum members. Through 3.4.2 a consumer's
    `GJK_MAX_ITER = 0` stopped GJK library-wide and `GEO_JET_SPHERE = 9` made the jet accessors refuse
    sphere jets; assigning one is now a compile error.
  - **A 0 handle passed in is a designed answer, not a read of address 0**, in every vec2, vec3, vec4
    and quat function that takes one (50), and in `geo_closest_point_on_plane`, `lorentz_is_valid`,
    `se3_new` and `ode_bdf_checked`. Other modules' handle-taking functions are not audited (roadmap).
  - **The tensor accessors are range-checked**: the four `_checked` forms refuse an out-of-range or
    malformed multi-index and write nothing, where `tensor_set` wrote into the next allocation.
  - **`ad_grad` refuses a hand-set tape it cannot read** and writes NaN to every adjoint, where it wrote
    past `adj`. The cut-node record (i2 = −4) a hand-set tape may now carry is read as one edge.
  - **Error channels for allocation refusals**: the collision entries' `_checked` forms, `sym_match_checked`
    and `expr_eval_checked` report `Err(ALLOC)` where a refusal read as "apart", "no match" or invalid
    input; `_epa_polish`'s refusal no longer hands a 0 normal to the support function (a SIGSEGV).
  - Two refusal sweeps in `tests/modules_d.tcyr` held 9.6 GB resident through the global heap; they
    serve from an arena now (874 MB peak). `check-overcommit.sh` reads the overcommit mode before the
    steps that need the most memory.
  - Suites **16483**, constants 572/572, public surface 729 declarations / 887 probes, 1692 of 1692
    non-public probes refused. 6.6.2 refuses the bundle; every pin from 6.6.3 to 6.7.18 builds a
    cross-module program with no warning and runs it with the same output.
- **2026-11-14**: v3.4.2, no toolchain move. It repairs the five consumer filings.
  - **The allocation scope** (`src/heap.cyr`) is new attack surface of a narrow kind. A caller's
    `Allocator` now receives hisab's allocations, so:
    - a reset of it invalidates what hisab returned or grew under it, which is the caller's contract;
    - memory from it is zeroed before hisab reads it, as `alloc`'s is, so a re-issued arena block
      leaks no earlier contents into an answer;
    - a size past `ALLOC_MAX` is refused before the allocator is asked, as `alloc` refuses it, so
      hisab's derived bounds hold under any scope.
  - `check-heap-globals.sh` gained the scope rule. Its closure had gone blind to the scope's
    function-pointer call (912 → 240 fns), and its floor caught it.
  - **Caller storage:**
    - `spatial_hash_query_*_into`, `num_dst_into` and `num_cg` write only within the counts they
      return or document. Canaries pin `out[cap ..]` untouched.
    - A plan for another n, a buffer that is not a plan, a negative cap, and a null `out` with
      `cap` above 0 are refused before anything is written.
  - **Supply chain:** sakshi moves from a git package to a stdlib leaf, the same bytes. The lock
    loses its only commit-pinned row.
  - Suites **14303**, constants 325/325, public surface 725 declarations / 868 probes, 1515 of 1515
    non-public probes refused. 6.6.2 refuses the bundle; 6.6.3 to 6.7.18 run a cross-module program.
- **2026-11-01**: v3.4.1 — cyrius 6.7.9 → **6.7.18** (ganita 1.2.15, sakshi 2.5.8 → 2.5.10), the roadmap's
  [3.4.1] rows. No public name, signature or error code changes, and answers change on purpose.
  - **A refused allocation is a designed failure everywhere**: a sweep refusing every allocation of every
    suite call in turn found 24 entries taking SIGSEGV; on the final tree 851,336 runs over all 431
    entries that can allocate give no fault and no exit. The stdlib's first-chunk exit in `alloc_init` stays.
  - **No module global keeps a heap pointer across calls**: `_einsum_arena` read a zeroed or re-issued
    header after a caller's `alloc_reset()` (since 2.3.2). `scripts/check-heap-globals.sh` now gates the rule.
  - **Bounds that did not bound**: `sym_rewrite`, `sym_rule` and `sym_match` on growing or shared input, and
    `octree_insert`, which crashed under cycc 6.6.3 and 6.6.4 on 3.4.0.
  - **Fabricated answers removed**: a moving domain miss in autodiff, an uncertified ODE continuation root,
    Ok at a maximum in BFGS and L-BFGS. Each now carries a certificate or a visible NaN, and each states
    what it cannot see (CHANGELOG 3.4.1, *Fixed* and *Costs*).
