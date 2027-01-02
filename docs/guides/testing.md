# Testing Guide

## Running Tests

```bash
# All test suites
cyrius test tests/hisab.tcyr        # 1350 smoke/integration tests
cyrius test tests/foundation.tcyr   # 1095 exhaustive foundation type tests
cyrius test tests/modules.tcyr      # 2996 per-module tests (first part)
cyrius test tests/modules_b.tcyr    # 1842 per-module tests (second part, split in 3.3.4)
cyrius test tests/modules_c.tcyr    # 2215 per-module tests (third part, split in 3.3.7)
cyrius test tests/modules_d.tcyr    # 2544 per-module tests (fourth part: the 3.5.0 repairs, 3.6.0)
cyrius test tests/modules_e.tcyr    # 257 per-module tests (fifth part: B-splines, kept edges, orient3d_sign, pcg32_init)
cyrius test tests/edge_cases.tcyr   # 2055 edge case + boundary tests
cyrius test tests/abuse.tcyr        # 2759 hostile-input tests

# Benchmarks (392 operations)
cyrius bench tests/hisab.bcyr

# Fuzz self-test — `cyrius fuzz` walks tests/ as of cyrius 6.5.6; before that it
# looked only in fuzz/ (a directory this repo does not have) and silently found
# nothing while still exiting 0. Use the verb on >= 6.5.6; the manual build is
# the fallback on older toolchains.
cyrius fuzz
cyrius build tests/hisab.fcyr build/hisab_fuzz && build/hisab_fuzz
```

### The other two targets (3.6.0)

The suites also build and run on aarch64 and as Windows PE:

```bash
cyrius build --aarch64 tests/hisab.tcyr build/hisab.a64 && qemu-aarch64 build/hisab.a64
cyrius build --win tests/hisab.tcyr build/hisab.exe && wine build/hisab.exe
```

- **aarch64** runs every assertion. Some pin a value of their own there: a NaN the machine makes (0/0, Inf − Inf,
  0 · Inf) has its sign bit clear, and one implicit ODE step takes an evaluation more.
  Integrands whose evaluation counts are pinned use ganita's `_cr` functions, so the count is the same everywhere.
- **Windows** has no `fork` and no pipe. Cases that run in a child process elsewhere run in the suite's own process,
  and 21 assertions are left out, each group with a `SKIP` line: three whose child calls `alloc_reset()`, and two that
  read through a pipe. CI runs x86_64 only.

The allocation-refusal tests use the stdlib's `alloc_push`, so the suites need cyrius 6.7.19 or later.

### Memory the harnesses take (3.5.0)

The allocator reserves its heap in 256 MB grain chunks, mapped `MAP_NORESERVE`. Under
`vm.overcommit_memory` 0 or 1 an untouched chunk costs nothing; under 2 (strict) every private
writable mapping is charged in full against `CommitLimit`. With every mapping granted, the peak
charge of each run, the `cyrius` CLI's own chunk included, is:

| Run | Peak charge | Resident peak |
|-----|-------------|---------------|
| `cyrius test tests/modules_b.tcyr` (the largest suite) | 2,621,960 KB | |
| `cyrius test` of the others | 2,114,056 KB (the compile: cycc 1,851,692 beside the CLI) | |
| `cyrius bench tests/hisab.bcyr` | 13,369,756 KB | 12,968,428 KB |

⚠ **The benchmark harness fills 50 grain chunks and never frees them** (40 through 3.4.2), so it needs about 13 GB of
memory in any mode, not only of commit under mode 2: run it on a machine with that much free.
CI's `scripts/check-overcommit.sh` step says which mode the Test, Fuzz and Bench steps run under,
and in mode 2 fails before them, naming each step the commit room would not cover. With less
room than a run's peak, a refused chunk drops the allocator to its 16 MB grain: `hisab.tcyr`
still passes down to 610,000 KB and fails loudly below it.
[measured: lane L8 commitpeak.py ptrace tracer and getrusage maxrss, this tree, cycc 6.7.18, 2026-11-14]

## Test Suites

| Suite | Assertions | Covers |
|-------|-----------|--------|
| `foundation.tcyr` | 1095 | Vec2/3/4, Quat, Mat4 — construction, arithmetic, products, norms, interpolation, rotation, inverse, determinant, SRT, projections |
| `modules.tcyr` | 2996 | Per-module — geo, calc, num, complex, Lie, diffgeo, symbolic, autodiff (forward-mode duals AND the 2.11.0 reverse-mode tape), interval, tensor, einsum, mat3, noise, color, arena, spatial (BVH, kd-tree, spatial hash), differentiable geometry (`geo_diff` — ray/surface jets for all six primitives; plane/sphere/triangle in 2.10.0, aabb/obb/capsule in 2.10.1, the OBB rotation partial in 2.10.2) and collision (convex hull, triangulation, Delaunay, half-edge, GJK/EPA, MPR, time-of-impact, island detection, sequential-impulse); since 3.3.0, number theory above 2^62 (the three `mulmod` tiers and their boundaries) and the helpers 3.3.0 made public, called as API |
| `modules_b.tcyr` | 1842 | The second part of the per-module suite, split from `modules.tcyr` in 3.3.4 because the single file (1.15 MB) passed `cyrius lint` / `cyrius fmt`'s 1028 KB input cap, so CI could not lint or format-check it. Same includes, tolerances and helpers; it runs every group from "2.7.3 coverage" up to "3.3.5: perlin_2d / perlin_3d past 2^63" — Delaunay, GJK/EPA/MPR, time-of-impact, spatial hash and BVH arenas among them |
| `modules_c.tcyr` | 2215 | The third part, split from `modules_b.tcyr` in 3.3.7 at the "3.3.5: perlin_2d / perlin_3d past 2^63" group (908 KB against the same cap; each half about 450 KB at the split). Same includes and helpers; perlin and simplex noise, `calc_ext` (adaptive Simpson, monotone cubic), the 2.14.0–2.17.0 scale-covariance groups (collision, optimizers, solvers, Lie, complex, rays), the optimizer and `eigen_power` wide-range groups, and the 3.2.0 / 3.3.5 coverage groups; since 3.4.2 the release's own groups: the allocation scope, the `_into` value operations, the spatial hash's queries into caller storage and its one radius order, `num_dst_into` against `num_dst` bit for bit, and `num_cg` against a transcription of 1.4.0's loop; and `num_fft` / `num_ifft` against the recorded-twiddle transform bit for bit |
| `modules_d.tcyr` | 2920 | The fourth part, new in 3.5.0 (632 KB then, 873 KB now, against the same 1028 KB cap); since 3.6.0 also that release's groups, the complex `_into` forms, `num_rk4_steps`, the value-type vectors, glam's order, the polynomial fit and the budgeted Jacobi among them; and 3.6.2's: the f64 value vectors where terms cancel or tie, every expected value from exact integers in Python; and 3.7.0's: noise with a period against a Python reference, cell noise against a brute force over 343 cells, the new interval functions against exact rationals and 60-digit decimals, the solvers, and trees over random boxes with every allocation refused in turn. 3.5.0's: the release's own groups, one block per area of its roadmap — rays, planes, triangles and jets; collision entries, CGA, half-edge boundaries, the octree and quadtree centres, kd-tree range, SDFs; the condition number's exact tier and `eigen_power`'s certificate; exact symbolic folding, sharing, the matcher's channel and hand-set tapes; certified implicit ODE steps, conjugate gradients, splines and `num_mobius_checked`; the retired foundation names' replacements, look-at, the screen ray, normalize, slerp and the tensor accessors; complex special values, `cx_ln` near the unit circle and the Lie/diffgeo refusals. Then eight blocks for the rows those left open: sphere certificates past the limits and at flushed radii; capsules on spread exponents and near a long axis; the rim ring, the deep snap and the collision refusal sweep; the certified extended inverse, `cmat_inverse` and `eigen_power`'s rounding bound; the ODE certificate's slope; autodiff misses, cut edges and the memo walks; `sectional_curvature`'s three tiers, `se3_log` and `cx_ln`'s band; and a 0 handle passed to the vec/quat foundations (each case in a child process). Same includes and tolerances as `modules_c.tcyr`; each block's names carry its `_v35L<n>_` or `_w2W<n>_` prefix |
| `modules_e.tcyr` | 257 | The fifth part, new in 3.7.2: B-spline curves and surfaces against formulas (a quarter of a cylinder, a ball and a ring as quotients with whole coefficients, a cubic over several spans) and against Python fractions, each term of the bound on the second derivatives shown to be needed; the triangulation that keeps given edges, with a checker of its own in whole numbers, over lattices, circles, scattered sets and edges, holes, further points and refused memory; `orient3d_sign` against determinants in i64, each of its steps; `pcg32_init` against the reference's numbers. It includes only the modules it tests, so it builds and runs in under a second |
| `hisab.tcyr` | 1350 | Cross-module integration — ODE, optimization, sparse, PGS/LCP, ray-sphere, Newton, Euler identity, CGA (contraction/dual/projection), mat_new_guarded, diffgeo (sectional/Weyl/transport/Jacobi/forms), decomposition (SVD, QR, eigen), Krylov (GMRES) |
| `edge_cases.tcyr` | 2055 | Degenerate inputs (zero-length normalize, singular inverse, parallel ray, division by zero, undefined variables) plus pinned invariants (bit-math/overflow/determinism, allocation-overflow guards — including the **upstream stdlib `mat_new`** CWE-190 contract, added 2.6.11), and `noise_perm` building its table on first use — this is the one suite with no other noise call |
| `abuse.tcyr` | 2759 | Hostile input, added 2.9.0 — negative indices and counts, zero/one/overflow-prone dimensions, non-conformable operands, the designed-0 return of every capped constructor, degenerate geometry (zero extents/radii, coincident points, NaN/±Inf coordinates), bounded-work guarantees, and **canary checks** (a guard block allocated immediately after each out-buffer, asserted untouched — the only way a write-past-the-end shows up as a failure rather than as luck). Its known-defect register holds 11 entries: 10 crash-class defects in ten public functions, all repaired in 2.9.0 and asserted in the file, and `cmat_get` / `cmat_set`, a raw-accessor precondition kept unguarded by design. They are recorded rather than deleted |
| **Total** | **17489** | |

⛔ **2.21.0 — THREE OF THOSE FIVE ROWS HAD BEEN STALE FOR RELEASES AND THE TABLE
COULD NOT ANNOUNCE IT.** They summed to **3574** against a published total of
**3989**: `foundation` read 351 for 413, `modules` 1798 for 2072, `hisab` 416 for
497. The total was being updated on each release and the rows were not, so the
document was internally inconsistent and externally wrong at the same time.
⭐ CI now asserts **each row against the live suite AND that the rows sum to the
total**, so neither half can drift alone; verified fail-closed against a stale
row, a total that does not sum, and a deleted row.

## Benchmarks (145 operations)

| Category | Benchmarks |
|----------|-----------|
| Vec/Quat/Mat | vec3_add, vec3_cross, vec3_normalize, vec3_lerp, vec2_lerp (3.2.0 — the SIMD pair hybrid, registered last), quat_mul, quat_slerp, quat_rotate_vec3, m4_mul, m4_inverse, m4_transform_point, t3d_compose |
| SIMD batches | vec3_dot_x64, vec4_dot_x64, m4_mul_x16, m4_transform_x64 (amplified — single-op timings sit below the harness floor) |
| Geometry | ray_sphere, ray_aabb, ray_aabb_diag, ray_obb, ray_triangle, ray_capsule, ray_capsule_diag |
| Scale covariance (not a benchmark — a test shape) | ⚠ 2.10.2's four threshold repairs are all asserted by *scale covariance*: the same scene in different units must give the same answer. A single-scale fixture cannot see a bad threshold however many samples it takes, and every other geometry fixture in the suite is single-scale |
| Differentiable geometry | jet_sphere, jet_plane, jet_triangle, jet_aabb, jet_obb, jet_capsule — each paired with a primal row **at the same fixture**, so the ratio is readable straight off the CSV. ⚠ 2.10.1 added `ray_aabb_diag`, `ray_obb` and `ray_capsule_diag` precisely for that: the axis-aligned `ray_aabb` row skips two of three slabs, and `ray_capsule` lands on a cap while `jet_capsule` lands on the barrel — dividing across fixtures would have reported the capsule jet at 2.6x when it is 1.38x |
| Color | srgb_to_linear (`hisab_srgb_to_linear` since 3.6.0), tonemap_reinhard |
| Calculus | calc_derivative, calc_integral_simpson |
| Numerical | num_gcd, num_is_prime, cx_mul |
| Tensor | einsum_matmul_2x2, einsum_trace_2x2 |
| Autodiff | grad_fwd_16, grad_rev_16 — the SAME 16-input gradient by n forward passes and by one reverse sweep. ⚠ The forward row computes all 16 partials; timing one dual pass against a full sweep would flatter reverse mode 16x for free. jac_rev_shared_256, jac_rev_pertape_256 — a 256-residual Jacobian through one shared tape vs one tape per residual (the `ad_grad` O(m²) trap, 2.20.0); ⚠ registered 19th/20th they shifted the heap under `kdtree_radius_4k` by 31%, which is why new rows go LAST |
| Hull / mesh | convex_hull_2d_2k, halfedge_2k_tris, delaunay_2d_400, delaunay_2d_circle_150, triangulate_600gon, triangulate_comb_600, triangulate_hex_6 |
| Spatial indices | bvh_degenerate_4k, bvh_scatter_4k, bvh_query_ray_200x4k, kdtree_build_4k, kdtree_build_octave_512, kdtree_radius_4k, spatial_hash_query_2k |
| Narrowphase | gjk_epa_boxes, gjk_epa_spheres, gjk_epa_sphere_box, gjk_epa_3d_cyl_box, gjk_intersect_box_hit, gjk_intersect_box_miss, gjk_intersect_sph_miss, gjk_intersect_tangent, mpr_intersect_box_hit, mpr_intersect_box_miss, mpr_intersect_tangent, mpr_penetration_boxes |
| Decomposition | svd_golub_kahan_12, eigen_qr_12 |
| Conformal GA (2.24.0) | cga_point_product, cga_norm_sq_k5, cga_norm_sq_k32, cga_first_product_cold — the last runs at n = 1 because a row that warms up cannot see the lazy table build, and its cold-entry guard exits 1 if the table is already built |
| Transforms | num_dct_1024, num_dst_1024, num_dct_1023, num_dst_1023 |
| Other | ease_in_out, perlin_2d |
| 3.3.6 additions (65, registered last; each checks its path once before timing and exits 1 on a wrong one) | **Modules that had no row**: calc_adaptive_simpson, calc_bspline_cubic_8, calc_nurbs_cubic_8, calc_hessian_4, christoffel_symbols_4d, riemann_tensor_4d, geodesic_rk4_4d_100, ivl_mul, ivl_sin, ivl_width, su2_exp, su2_log, so3_exp, so3_log, se3_exp, se3_log, lorentz_boost, m3_mul, m3_inverse, m3_mul_vec3, simplex_2d, simplex_3d, ode_dopri45_step, ode_dopri45_trajectory, ode_bdf2_step, ode_yoshida4_step, opt_bfgs_rosenbrock, opt_lbfgs_rosenbrock, opt_lm_expfit_32, expr_eval, expr_diff_simplify, sym_integrate, sym_rewrite_default. **linalg_ext / f64_util**: solve_gmres_64, solve_bicgstab_64, csr_spmv_256, eigen_symmetric_12, eigen_power_3x3, eigen_power_12x12, eigen_power_2x2_wide, f64_fmod, f64_fmod_gap2097. **Number theory above 2^62**: num_is_prime_2e63, num_pollard_rho_2e63, num_crt_2e63, num_modinv_2e63, num_divisor_sigma0_2e63, num_divisor_sigma_720720, dual_pow_x3. **3.3.5's scratch-only costs**: hvec3_angle, perlin_2d_2e63, perlin_3d, delaunay_2d_mixed_100, bvh_query_ray_oblique_200x4k, cga_blade_inverse_sphere, cga_blade_inverse_tiny, gjk_intersect_near_tangent, mpr_intersect_near_tangent, gjk_intersect_box_hit_2e600, gjk_intersect_box_miss_2e600. **Separated pairs and time of impact**: gjk_epa_boxes_separated, gjk_epa_spheres_separated, mpr_penetration_boxes_separated, time_of_impact_box_miss, time_of_impact_sph_hit |
| 3.3.7 additions (11, registered last, after the 3.3.6 rows; `_b7_setup` checks each path once before timing, and the 3.3.6 `gjk_intersect_near_tangent` row's too) | calc_integral_gauss5_x2, calc_integral_trapez_x2_16, num_bisection_x2m2, ray_sphere_near_surface, ray_aabb_face_origin, ray_obb_face_origin, gjk_intersect_sep_capsule_1e14, solve_gmres_64_m4, cga_dense_product, then num_fft_256 and num_fft_4096 last of all |
| 3.4.0 additions (53, registered last, after the 3.3.7 rows, in one block per lane; each block checks its rows' paths once before timing and exits 1 on a wrong one. The 3.3.6 `eigen_power_2x2_wide` row now uses an irreducible 2×2 that takes the wide path its name says, so its numbers before 3.4.0 are a different fixture) | kdtree_nearest_4k, sh_evaluate_l2, lorentz_is_valid, levi_civita_4, dual_ln, dual_sqrt, dual_abs, num_bisection_stall, expr_eval_unbound, num_bisection_wide, eigen_power_tri5, eigen_power_tiny2, eigen_power_wide3, lyapunov_4x4_k50, svd_compute_checked_3x3, calc_integral_simpson_x2_16, ode_backward_euler_step, fbm_2d_4oct, opt_cg_quad3, opt_lbfgs_quad3, gjk_epa_face_1e9, gjk_intersect_sep_edge_1e12, gjk_intersect_cap_1e3, time_of_impact_box_edge, gjk_epa_small_edge_1e14, gjk_intersect_small_edge_1e11, gjk_intersect_box_ee_1e3, mpr_intersect_band_1e6, ray_capsule_far_axis, ray_capsule_near_barrel, ray_capsule_thin_2e168, ray_capsule_half_infinite, barycentric_colinear, barycentric_thin, m3_normal_matrix_cof, m3_inverse_near_singular, m4_inverse_singular_rank3, m4_inverse_near_singular, m4_transform_point_w0, quat_rotate_vec3_q1000, quat_inverse_checked, quat_normalize_checked, inverse_lerp_checked, world_to_screen_checked, m4_inverse_view_projection, m4_inverse_exact, m4_transform_point_exact_w, ray_capsule_thin_far_miss, ray_capsule_thin_2e600, ray_sphere_c_one_bit, ray_capsule_seam_graze, jet_capsule_half_infinite, ray_sphere_graze_close |
| 3.4.1 additions (166, registered after every older row, in blocks by area, each with a setup check that its fixture reaches the path it names) | One row per repaired path that had none: the near-tangent and far capsule rays, the cylinder rim and core fits, `sequential_impulse`'s top binade, the certified ODE continuation, the numerics' worst cases, the exact determinant tiers, `sym_rewrite` on shared inputs, and `hvec3_mul`, `hvec4_add`, `hvec4_sub`, `hvec4_scale`, `hquat_dot` |
| 3.4.2 additions (17, registered after every older row; `_b342_setup` checks each path, and that the scoped rows take no global heap, before any is timed) | Each new form beside the allocating form it replaces on a per-step path: vec3_add_x64 / vec3_add_x64_scoped / vec3_add_into_x64, quat_rotate_vec3_x64 / quat_rotate_vec3_into_x64, m3_mul_vec3_into_x64, m4_mul_into_x16, gjk_epa_spheres_scoped, num_dst_14 / num_dst_into_14 (the direct path), num_dst_62 / num_dst_into_62 (Bluestein), num_dst_into_1023 (beside num_dst_1023), num_cg_poisson_16x16, spatial_hash_query_cell_into_2k (beside spatial_hash_query_2k), spatial_hash_radius_scan_200 / spatial_hash_radius_into_scan_200 (the flat scan, which since 3.4.2 sorts its matches) |
| 3.7.2 additions (16, registered last; `_bsp_setup`, `_cdt_setup` and `_o3d_setup` check each value and path, and that the first two take no heap) | bsp_surface_bicubic, _surface_bicubic_weights, _surface_cylinder, _curve_cubic: one place with all its derivatives, another each call; bsp_bound_bicubic, _bound_bicubic_weights, _bound_cylinder: the bounds over a small box; cdt_build_random_2000, _build_lattice_2000, _build_region_3936 (a border, two round holes and a lattice), cdt_insert_1000; o3d_clear, _plane_whole, _plane_tenths, _far_apart, each named for the step that decides; pcg32_init |
| 3.7.0 additions (11, registered before those; `_b370_setup` checks each value and that the bracket row bisects) | b370_perlin_line128, _perlin_fbm4_line128, _cell_line128, _cell_fbm3_line128: one line of 128 texels of a 128³ texture over 4 cells, the next line each call, so 16,384 times the row is the texture; b370_ivl_cos, _ivl_ln, _ivl_pow_2, _ivl_pow_3 (over [−1.5, 0.5]); b370_sym_solve (x² − 2 from 1.5), _sym_solve_bisect (from 0, where Newton cannot start), _sym_eval_interval (cos x + eˣ x³) |
| 3.6.2 additions (6, registered before 3.7.0's; `_b362_setup` checks each value, that the certificate refuses each, and that none takes heap) | b362_v3d_dot_square ((0.5, 0.25, 0)·(0.25, −0.5, 3)), _dot_near_square, _cross_parallel ((0.123, 0.456, 0.789) and its double), _cross_one_cancels, _length_squared_tie, _distance_axis (0.1 to −0.3 along x): what 3.6.1 took from its integers |
| 3.6.0 part 6a-2 additions (10, registered after part 6's; `_b367_setup` checks each value and path, the integer tier's rows included, and that none takes heap) | b367_v2d_dot / _dot_plain, _length / _length_plain (the f64 formula beside each), _distance; b367_v3d_dot, _dot_cancel (2^400 - 2^400 + (1 + 2^-52)), _length_huge ((3, 4, 0) 2^1000, the integers), _normalize, _cross |
| 3.6.0 part 6 additions (10, registered after part 5's; `_b366_setup` checks each value and path, the cancelling row's expansion, and that none takes heap) | b366_v2f_dot, _length, _distance, _add; b366_v3f_dot, _dot_cancel (the exact-expansion path), _normalize, _cross; and b366_v2f_dot_f64once / _distance_f64once, raasta's recipe as written (f64, rounded once), the cost of making it exact |
| 3.6.0 part 5 additions (6, registered after part 4's; `_b365_setup` checks each path, the orientation rows' tiers and that none takes heap) | b365_gl16_x8 and b365_gl5_x8 (1/(1 + x²) over [0, 1], 8 panels), b365_orient_filter / _expansion / _integer (one row per tier), b365_builders_expansion (the builders' predicate on the expansion's triple) |
| 3.6.0 additions (6, registered last; `_b36_setup` checks each path, and that the `_into` rows take no heap, before any is timed) | b36_cx_mul_into (cx_mul's operands), b36_cx_div_into (cx_div's), b36_cx_scale / b36_cx_scale_into, b36_rk4_steps_100 beside b36_rk4_loop_100 (100 calls of `num_rk4` on the same equation) |

`./scripts/bench-history.sh` appends one CSV row per benchmark to `./bench-history.csv`
and `./benchmarks.md` renders the trend. Each harness line reads
`name: <avg> avg (min=<min> max=<max>) [N iters]`; the script parses all four and records
`stat=avg`. Through 2.9.1 it took the *last* number on the line, so 44 of 55 rows tracked
**max**, not average — every row it ever wrote. ⚠ **A second measurement defect was fixed in 2.10.0**: `bench_run` wraps a `clock_gettime` PAIR around every call (~240 ns), so 17 sub-microsecond benchmarks were ~95% instrumentation — all 17 recorded 1,445–1,765 ns against true costs of 27–287 ns, flattening a 10x spread into 1.2x. They now use `bench_batch(…, 2000, 200)`; `benchmarks.md` carries a dated *Measurement changes* header, emitted by the generator so it survives regeneration. **Reach for `bench_batch` for anything under ~1 us** — `bench()` cannot see it. Rows are only compared against rows sharing
the newest run's `stat`, and the significance threshold is ±10%: three back-to-back runs of
the same binary put the median avg spread at 3.5% (worst 6.9%, none over 20%), against
−93%…+742% swings on the old max-based rows.

## Fuzz Targets (5)

| Target | Input bytes | Invariant checked |
|--------|------------|-------------------|
| vec3 ops | 48 | normalize length finite |
| quat rotation | 56 | rotation preserves length |
| ray intersections | 72 | no crash |
| num_gcd | 16 | gcd divides both inputs |
| m4_inverse | 128 | M * M^-1 ≈ I when det > 0 |

## Testing Patterns

### The suites are white-box on purpose (3.3.0)

`dist/hisab.cyr` is `private`, so a consumer reaches only names marked `public`. The suites do
not use the bundle. They `include` the `src/*.cyr` modules one at a time, and those modules carry
no `private` line, so a test can read `_` internals directly: Delaunay predicates, spatial node
layouts, and the counters that mutation-proven guards depend on. Flipping the modules too would
break 68 such names at 390 sites (measured on 3.3.0). The roadmap carries that as an optional item.
What keeps the boundary honest is `scripts/check-public-surface.sh`, which flips every module in a
scratch copy on every CI run. **A test may read another module's `_` name. A module may not.**

### ⭐ Compare floats bit-exactly unless you can say why not (2.13.0)

`f64_to` **truncates**. `assert_eq(f64_to(v), 3)` accepts every `v` in **[3, 4)** — an absolute error
of up to 1.0. That was 27.1% of this suite until 2.13.0, and the cost was concrete: `hvec2_add` could
return `a + b + 0.9` and **all 3572 assertions passed**.

| use | when |
|---|---|
| `assert_eq(x, f64_from(3), …)` | **the default.** The value is exact — most are, and 809 of 813 converted sites proved it by passing unchanged |
| `assert_f64_eq(x, y, …)` / `_ab_f64_eq` | a transcendental or an iteration makes exactness untrue. Every suite now has one |
| `assert_eq(f64_to(f64_round(x)), n, …)` | you are deliberately testing the rounding |

⭐ **A conversion to bit-exact is self-verifying**: any site whose value was not already exact fails
the moment you convert it. That is what turned this migration into a search — the four sites that
failed were four different real defects, all of which had been passing for the life of the file.

⚠ **And prove the mutant is installed before believing a mutation count.** Two numbers here were
nearly published wrong when a harness's `replace` silently no-op'd and the run returned `0 failing`
— which reads exactly like *"the suite is blind"*. The harness now greps for a marker first.

### ⚠ An assertion written against a defect stops testing anything once the defect is fixed

Added 2.11.4, from two live examples. When a test pins a *dependency's* bug as expected behaviour,
the upstream repair is what breaks it — and how it breaks depends entirely on how the assertion
compares:

| assertion style | what happens when upstream fixes the defect |
|---|---|
| exact / bit compare | **FAILS loudly.** You are told. |
| tolerance, round, or truncate | **KEEPS PASSING**, silently, while the property it claimed to test evaporates |

2.11.3 caught two assertions of the first kind (`f64_pow(-2,4)` read 15, upstream made it 16;
`cx_exp(-inf)` returned NaN, upstream made it +0). 2.11.4 found two of the second kind that had been
green the whole time:

- `tests/abuse.tcyr` asserted `(-2)^3 -> -8` and labelled it *"truncation-discriminating: the stdlib
  path gives -7"*. ganita 1.2.4's binary exponentiation makes the stdlib return exactly −8, so the
  pair discriminates **nothing** — but it compares through `f64_to`, so it still passed.
- `tests/modules.tcyr` compared `dual_pow(2,3)` against 8 through `LOOSE_TOL_M`, with a comment
  explaining that `f64_pow` goes through exp/ln so the value is 7.999…. It is now exactly 8. The
  tolerance hid the improvement **and** would have admitted any future regression up to the
  tolerance.

**The rule:** if an assertion's comment explains *why* the value is imprecise, that comment is a
dependency claim with an expiry date. Prefer a bit-exact compare wherever the value is genuinely
exact, and when a tolerance is truly needed, say what sets its size — so the next reader can tell a
loosened bound from a required one. Neither of these was found by running the suite; both were found
by re-reading the rationale beside them.

⚠ Related and already measured: the 2026-08-11 audit found **836 of 3510 assertions (23.8%) compare
through `f64_to`, which TRUNCATES**. That is the same hazard at scale.

### Approximate equality — only where exactness is genuinely untrue

```cyrius
# Every suite carries an assert_f64_eq (or _ab_f64_eq) helper: a stated tolerance,
# a message, and a NaN arm — a bare `f64_lt(diff, tol)` is FALSE for NaN and reads
# as a pass, which is how 2.17.0's "0 of 999 lost" figure was wrong.
assert_f64_eq(actual, expected, tolerance, "message (say what sets the tolerance)");
```

⚠ The old "multiply by 1000, round, compare as an integer" idiom is the truncation hazard from the
section above in a different coat; use it only when the rounding itself is the property under test.

### Function pointer tests

```cyrius
# Define helpers BEFORE alloc_init() to avoid compiler issues
fn _test_x2(x) { return f64_mul(x, x); }
fn _test_df(x) { return f64_mul(F64_TWO, x); }

alloc_init();

var out = alloc(8);
# Bind BOTH halves of the Result (3.0.0). A bare `num_newton(...)` trips #must_use;
# `var r = num_newton(...)` is a compile error; and passing the call straight into
# assert_eq's argument list compiles and compares the TAG (Ok = 0), testing nothing.
var nt, nv = num_newton(&_test_x2, &_test_df, F64_ONE, EPSILON_F64, 100, out);
assert_eq(is_err_result(nt), 0, "newton converged");
```

### Mathematical property tests

```cyrius
# Euler's identity: |e^(iπ) + 1| ≈ 0. The tolerance is the claim: a bound of 1
# here would pass for e^(iπ) = 0, so it is 1e-10 (what cx_exp's polynomial earns).
var eipi = cx_exp(cx_new(0, F64_PI));
var euler = cx_add(eipi, cx_one());
assert(f64_lt(cx_abs(euler), f64_div(F64_ONE, f64_from(10000000000))) == 1, "euler identity");

# Quaternion rotation preserves length
var len_before = hvec3_length(v);
var rotated = hquat_rotate_vec3(q, v);
var len_after = hvec3_length(rotated);
# |len_before - len_after| < epsilon
```

## Performance Comparison

See [docs/benchmarks-rust-v-cyrius.md](../benchmarks-rust-v-cyrius.md) for the Rust-era vs Cyrius comparison: 90 Rust rows (frozen, pre-2.0 tags) against the matching rows of the current harness, refreshed 3.2.0.
