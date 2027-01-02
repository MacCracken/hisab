# Hisab

> **Hisab** (Arabic: حساب — calculation) — higher mathematics library for AGNOS

Higher math for the AGNOS ecosystem — linear algebra, geometry, calculus, numerical methods, automatic differentiation, symbolic algebra, and more. Written in [Cyrius](https://github.com/MacCracken/cyrius), ported from Rust.

Used by 26 repos that pull `dist/hisab.cyr` SHA-locked, katachi and kiran on 3.6.2, attn11, dhvani, hoosh and vansh on 3.6.1 and the others on 3.6.0 (manifests read 2027-01-01): attn11, badal, brahmanda, dhvani, garjan, ghurni, goonj, hisab-mimamsa, hoosh, katachi, khanij, kimiya, kiran, naad, nidhi, prani, raasta, svara, ushma, vanaspati and vansh, and impetus, kana, prakash, pravash and ranga as a test dependency. ayatsuri, dravya, jalwa, jivanu, shabda, shabdakosh, soorat, tara and tawami carry a copy through one of them.

⚠ [joshua](https://github.com/MacCracken/joshua) (simulation) is **planned**: a Rust repo that waits for its Cyrius port. [aethersafha](https://github.com/MacCracken/aethersafha) (compositor) is ported and declares no hisab dependency.

For expression evaluation and unit conversion, see [abaco](https://github.com/MacCracken/abaco).

## ⛔ 3.6.0 needs cyrius 6.7.23 and renames four colour functions

`srgb_to_linear`, `linear_to_srgb`, `premultiply_alpha` and `unpremultiply_alpha` take a `hisab_` prefix, because ranga
exports the same four names with other meanings. `f64_fmod` and `f64_copysign` are the stdlib's now, with the same bits.
New: value-type vectors, quaternions and matrices that allocate nothing (`hvec2f_*` correctly rounded, `glam_*` in glam
0.29.3's order, f32 and f64), `least_squares_poly`, `eigen_symmetric_tol`, `calc_integral_gauss_legendre`, `num_rk4_steps`,
`orient2d_sign` and the complex `_into` forms.
Read **[docs/guides/migration-3.6.md](docs/guides/migration-3.6.md)**.

## ⛔ 3.5.0 retires 16 names and makes 23 constants enum members

Answers that stood in for "no answer" change, and where a name's meaning changed it is **retired, not
redefined**: 16 public functions (`t2d_apply`, `t2d_compose`, `t3d_compose`, the four `tensor_get` /
`tensor_set` accessors, `ev100_to_luminance`, `luminance_to_ev100`, `m4_look_at_rh`,
`hquat_from_axis_angle`, `hvec3_angle`, `sym_match`, `sym_match_bindings`, `sym_const_eq`, `num_mobius`)
each have a replacement that refuses where the old name answered with a plausible value.
`world_to_screen_checked` takes a fifth parameter, the NDC depth range. The 23 `public var` constants a
consumer could write (`GJK_MAX_ITER`, `F64_POS_INF`, the `GEO_*` tags, `AD_NONE`, …) are enum members
with the same names and values, so assigning one no longer compiles. `spatial_hash_insert` and
`spatial_hash_clear` are `#must_use`. Read **[docs/guides/migration-3.5.md](docs/guides/migration-3.5.md)**.

## ⛔ 3.4.0 retires 27 names for error channels

Functions that returned a legal-looking value when the operation had failed (the identity from a
singular `m3_inverse`, 0 from `hisab_inverse_lerp(a, a, v)`, the last iterate from an unconverged
Krylov solve, NaN from an unreachable quadrature tolerance, …) are **retired, not redefined**: each
has a `<name>_checked` replacement that returns a `Result` (27 names, plus `m3_normal_matrix` →
`m3_normal_matrix_cof`). A consumer still calling an old name fails to compile rather than getting
a different answer. svara's `calc_monotone_cubic` call, the one use in any consumer's source, moved to
`calc_monotone_cubic_checked` by 2026-11-14.
Several names that kept their signature now answer correctly where they did not
(`hquat_rotate_vec3` for non-unit q, `num_bisection`, `lyapunov_max`, `eigen_power`, the collision
entry points under a written support contract). Read
**[docs/guides/migration-3.4.md](docs/guides/migration-3.4.md)**.

## ⛔ 3.3.0 enforces the public surface

`dist/hisab.cyr` is `private` from 3.3.0: every name not marked `public` is refused with
`'X' is private to its file` — except enum constants, which carry no visibility in Cyrius (a
non-public enum's members are `_`-named instead), and, on cycc 6.6.3 only, a private function
reached through `&name` (an upstream defect fixed in 6.6.4). The names that were public by accident are gone (the small
`F64_*` constants in calc/calc_ext/diffgeo, `EPSILON_F32`, `AdPowLimit`, `RenderLayout`, the
raw `GeoJet_*` accessors), and seven internal helpers have real public names (`num_mulmod`,
`num_is_pow2`, `noise_perm`, `lie_norm3`, `linalg_sort_desc`, `sym_const_to_str`,
`sym_const_eq`, retired in 3.5.0). No live consumer references a removed or hidden name — checked across all 14
repos carrying a bundle. Read **[docs/guides/migration-3.3.md](docs/guides/migration-3.3.md)**.

## ⛔ 3.0.0 is breaking

48 functions move from integer `HSB_ERR_*` codes to the stdlib `Result<T, E>`. Read
**[docs/guides/migration-3.0.md](docs/guides/migration-3.0.md)** before upgrading.

**The one thing that will bite you**: a `Result` in *argument* position does not error — it silently
degrades to its tag, and `Ok` tag = 0 = `HSB_ERR_NONE`. An existing `assert_eq(f(...), HSB_ERR_NONE)`
therefore **keeps passing while testing nothing**; 98 lines in hisab's own suites would have gone
vacuous this way. Drive your migration with a grep, not with build errors —
`scripts/check-result-migration.sh` is there to copy.

There is **no deprecation window**, on this migration's own evidence: a dual API would leave exactly
those call sites quietly passing against the old function forever, which is the failure this release
removes. **2.24.0 is the supported 2.x line.**

⚠ **Minimum toolchain: hisab ≥ 3.6.0 requires cyrius ≥ 6.7.23**, which takes `f32` as a return type (the value-type
vectors return one); its stdlib has `f64_fmod` and `f64_copysign` and folds ganita 1.5.1. hisab 3.1.0 to 3.5.0 need 6.6.3 or later, and ⚠ **on 6.7.21 or later those releases drop a NaN in a
ray's box or an SDF** (fixed in 3.6.0). Bump `cyrius` in your manifest before moving the `[deps.hisab]` tag.

⚠ **Since 3.3.7 `dist/hisab.deps` names only the stdlib leaves the bundle needs** (9 since 3.4.2:
alloc, math, vec, fnptr, ganita, result, str, fmt, string). Declare any other leaf your own
code uses (`assert`, `io`, `args`, `syscalls`, `string`, …) in your manifest.

Since 3.3.4 a NaN spatial-hash coordinate goes into cell 0 on every pin, and a query with a NaN
centre or radius returns nothing (3.3.3 returned every entry for a NaN radius).

## Modules

| Module | Files | Description |
|--------|-------|-------------|
| **Core** | f64_util, error, heap | f64 helpers the stdlib does not carry; the `HSB_ERR_*` codes every fallible entry point carries as the `E` of its `Result<T, E>`; the allocation scope (3.4.2): `hisab_alloc_scope(al)` routes every allocation hisab makes to your `Allocator`, so a per-frame or per-step caller resets one arena and keeps nothing |
| **Foundation** | vec2, vec3, vec4, quat, mat3, mat4 | Vector/matrix/quaternion types (f64, heap-allocated; SIMD `f64v_*` hot paths); `_into` forms of the per-step operations (add, sub, scale, cross, quaternion product and rotation, matrix products) that write your storage and allocate nothing |
| **Transforms** | transforms, color | 2D/3D affine transforms, projections, slerp/lerp, Euler angles, sRGB/HSV/HSL/Oklab, Porter-Duff compositing (8 ops), tone mapping (Reinhard, ACES), SH L2, EV/exposure |
| **Geometry** | geo, geo_advanced, geo_diff, spatial | 9 primitives, 6 ray tests, closest-point queries, GJK/EPA 3D, MPR/XenoCollide narrowphase (in `geo_advanced` since 3.3.0), SDF+CSG, swept-AABB/TOI, conformal geometric algebra (5D CGA); spatial structures (BVH, k-d tree, octree, quadtree, spatial hash, whose queries also write caller storage); differentiable ray/surface intersection for **all six** primitives — plane, sphere, triangle, aabb, obb and capsule jets returning the full gradient from one evaluation |
| **Collision** | collision_core, collision_mesh | Sequential-impulse contact solver, convex hull 2D (monotone chain), polygon triangulation (ear clipping), Delaunay (Bowyer-Watson), a constrained Delaunay triangulation that keeps given edges, tells inside from outside and takes further points, exact orientation signs in 2D and 3D, half-edge mesh, island detection (union-find) |
| **Calculus** | calc, calc_ext, bspline, noise_simplex | B-spline curves and surfaces with their derivatives and bounds on them; differentiation, integration (Simpson, Gauss-Legendre, adaptive), Bezier/Catmull-Rom/B-spline/NURBS/Hermite TCB/monotone cubic, easing, Perlin 2D+3D, simplex noise, 3D noise that repeats after a period you choose (Perlin and cells, 3.7.0), gradient/Jacobian/Hessian |
| **Numerical** | num, ode, optimize, linalg_ext, linalg_precision, num_ext | Root finding, FFT/DST/DCT/2D-FFT (DST also through a plan you keep, into your scratch), matrix-free linear CG, ODE (RK4, DOPRI45, BDF, symplectic, SDE), optimization (GD, CG, BFGS, L-BFGS, LM), sparse CSR, GMRES, PGS/LCP, SVD, eigendecomposition, compensated/high-precision linalg, number theory (primes, factorize, CRT, totient, Mobius), PCG32 (since 3.7.2 with a stream, in your own memory), Halton/Sobol, tridiagonal solver |
| **Complex** | complex | Complex numbers + matrices, Pauli/Dirac gamma matrices, matrix exponential |
| **Lie groups** | lie, lie_ext | U(1), SU(2), SU(3) Gell-Mann, SO(3,1) Lorentz, SE(3)/SO(3), exponential/log maps, adjoint, BCH |
| **Diff geometry** | diffgeo | Christoffel symbols, Riemann/Ricci/Einstein tensors, geodesic solver, Killing vectors, exterior algebra |
| **Symbolic** | symbolic, symbolic_ext | Expression tree, evaluate, differentiate, simplify, symbolic integration, LaTeX rendering, pattern matching + rewrite rules; since 3.7.0 solving a tree for a variable (Newton, or a bracket) and evaluating it over intervals |
| **Autodiff** | autodiff | Forward-mode (dual numbers) **and** tape-based reverse mode — one sweep for an n-input gradient where forward needs n passes, measured 11.2x at n = 16. Pairs with `optimize.cyr`'s solvers through a capturing closure, no API change |
| **Interval** | interval | Interval arithmetic for verified numerics, rounded outward: the four operations, sqrt, exp, sin, and since 3.7.0 cos, ln and powers |
| **Tensor** | tensor, einsum | N-dimensional dense tensor, Kronecker delta, Minkowski metric, Levi-Civita, Einstein-summation (einsum) |

## Quick Start

```toml
# cyrius.cyml
[package]
name        = "your-project"
version     = "${file:VERSION}"
language    = "cyrius"
cyrius      = "6.7.24"

[deps]
# `ganita` (Cyrius 6.2.x) provides the transcendentals (acos/asin/atan2/pow/
# sinh/cosh/tanh + inverses; tan from cyrius 6.6.13) AND subsumes `matrix`/`linalg`.
# Do not list those alongside it or you get duplicate-definition collisions. `math`
# stays for clamp/lerp/min/max/sign and the polyfills (and, on cyrius <= 6.6.12, the
# inclusive comparisons, which are compiler builtins from 6.6.13).
# `result` is REQUIRED as of 3.0.0 — every fallible hisab entry point returns
# Result<T, E>, so your own code needs Ok/Err/is_err_result in scope.
stdlib = ["string", "fmt", "alloc", "vec", "str", "math", "ganita", "tagged", "result", "fnptr"]

[deps.hisab]
git     = "https://github.com/MacCracken/hisab.git"
tag     = "3.7.2"
modules = ["dist/hisab.cyr"]   # ~4.6 MB self-contained bundle (all 39 modules)
# `dist/hisab.deps` is tracked as of 2.9.2 -- `cyrius deps` reads that sidecar and
# pulls in the 9 stdlib leaves the bundle needs, so the `stdlib` list above only has
# to name what *your* code uses.
# Or pull individual files for a smaller compilation unit. The per-module include
# sets are tabulated in docs/architecture/overview.md -- derived from the source
# and verified by compiling each of the 39 modules against exactly its listed set.
# ⚠ Individual files carry no `private` marker: only the bundle enforces the public
# surface (3.3.0), so an `_` name in a file you include is not refused -- and not API.
# The example below needs vec2/vec4 even though it never names them:
# modules = ["src/f64_util.cyr", "src/error.cyr", "src/heap.cyr", "src/vec2.cyr", "src/vec3.cyr", ...]
```

```cyrius
include "src/f64_util.cyr"
include "src/error.cyr"
include "src/heap.cyr"
include "src/vec2.cyr"
include "src/vec3.cyr"
include "src/vec4.cyr"
include "src/quat.cyr"
include "src/mat4.cyr"
include "src/transforms.cyr"
include "src/geo.cyr"
include "src/calc.cyr"
include "src/num.cyr"

alloc_init();

# 3D transform with composition
var pos = hvec3_new(f64_from(1), f64_from(2), f64_from(3));
var t = t3d_new(pos, hquat_identity(), hvec3_one());
var world = t3d_apply(t, hvec3_zero());

# Ray-sphere intersection
var ray = geo_ray_new(hvec3_zero(), hvec3_unit_z());
var sphere = geo_sphere_new(hvec3_new(0, 0, f64_from(5)), f64_from(1));
var t_hit = geo_ray_sphere(ray, sphere);  # 4.0

# Numerical integration (Simpson's rule)
# Fallible entry points return Result<T, E>: bind BOTH halves, never `var r = f()`.
fn x_squared(x) { return f64_mul(x, x); }
var result = alloc(8);
var int_t, int_v = calc_integral_simpson(&x_squared, 0, F64_ONE, 100, result);
if (is_err_result(int_t) == 1) { return 1; }
# load64(result) ≈ 0.3333

# Root finding (Newton-Raphson for sqrt(2))
fn f(x) { return f64_sub(f64_mul(x, x), F64_TWO); }
fn df(x) { return f64_mul(F64_TWO, x); }
var root = alloc(8);
var root_t, root_v = num_newton(&f, &df, F64_ONE, EPSILON_F64, 100, root);
if (is_err_result(root_t) == 1) { return 1; }
# load64(root) ≈ 1.41421356...
```

⚠ **`var r = calc_integral_simpson(...)` is a hard compile error** and discarding the return trips
`#must_use`. Passing a call like this straight into another function's argument list is worse — it
compiles, and the callee silently receives the **tag**. See
[docs/guides/migration-3.0.md](docs/guides/migration-3.0.md).

## Building

```sh
cyrius build src/main.cyr build/hisab
cyrius test tests/hisab.tcyr        # 1350 cross-module integration assertions
cyrius test tests/foundation.tcyr   # 1095 vec/quat/mat foundation assertions
cyrius test tests/modules.tcyr      # 2996 per-module assertions (first part)
cyrius test tests/modules_b.tcyr    # 1842 per-module assertions (second part)
cyrius test tests/modules_c.tcyr    # 2215 per-module assertions (third part)
cyrius test tests/modules_d.tcyr    # 2920 per-module assertions (the 3.5.0 repairs, 3.6.0, 3.7.0)
cyrius test tests/modules_e.tcyr    # 257 per-module assertions (3.7.2: B-splines, kept edges, orient3d_sign, pcg32_init)
cyrius test tests/edge_cases.tcyr   # 2055 degenerate-input assertions
cyrius test tests/abuse.tcyr        # 2759 hostile-input assertions (negative indices,
                                    #   zero/huge dimensions, non-conformable operands, canaries)
cyrius bench tests/hisab.bcyr       # 589 benchmarks
cyrius fuzz                         # 5 fuzz targets with invariant checks
```

## Architecture

See [docs/architecture/overview.md](docs/architecture/overview.md) for the full module map, data flow, and design principles, and [docs/architecture/math.md](docs/architecture/math.md) for the equation reference (CGA operators, plus a catalogue index of the other formula families).

## Stats

| Metric | Value |
|--------|-------|
| Version | 3.7.2 |
| Library | 39 modules (38 math, plus the allocation scope), ~88,900 lines of Cyrius |
| Tests | 17489 assertions across 9 suites |
| Benchmarks | 589 operations |
| Fuzz targets | 6 seeded generators with invariant checks (vec3, quat, ray, gcd, m4_inverse, einsum notation), plus the fixed self-test buffers |
| CLI binary | ~307 KB static ELF (`build/hisab` — version smoke test only) |
| Toolchain | Cyrius 6.7.24 |
| Dependencies | the Cyrius stdlib only (sakshi 2.7.1 among its leaves since 3.4.2); no package, no third-party, no FFI/libc |
| Security | No FFI, no libc, no third-party code — the Cyrius stdlib only. Every fallible entry point returns `Result<T, E>`; 366 `#must_use` annotations in `src/`, gated in CI because it is a *compiler* diagnostic a lint grep cannot see. The allocation and abort surfaces were swept in 2.12.0 and the guards are derived, not chosen. **The public API is declared (3.1.0) and enforced (3.3.0)**: every non-underscore top-level declaration carries `public`, the shipped bundle is `private` so a consumer naming anything else is refused at compile time (enum constants excepted: the language gives them no visibility, so a non-public enum's members are `_`-named), and `scripts/check-public-surface.sh` flips every module `private` in a scratch copy on each CI run to prove the surface complete and exact — with calls, never `&name` (a private fn was reachable through address-of on cycc 6.6.2/6.6.3; fixed in 6.6.4, and the gate keeps call probes because consumers build under their own pins). **Three open filings** in [docs/development/issues/](docs/development/issues/) (60 archived), all requests from ports and none a defect: a component-wise `abs` for the value-type vectors, a small bundle for them, and a complex Hermitian eigensolver with the checks beside it. 3.3.7 closed the previous four with paired runs on cyrius 6.6.14 and 6.6.20 — two in cyrius (top-level `fncallN` on a capturing closure crashed; a closure's `return` of a `: stack` value was booked against the enclosing fn; both fixed in 6.6.16) and two in ganita (`ganita_mat_svd` refused rank-deficient and tiny-rotation matrices and accepted non-finite input; both fixed in ganita 1.2.12). ganita's `atan2` filing closed in 3.3.4 when ganita 1.2.11 repaired it. The 3.2.1 benchmark-statistic filing was repaired upstream in cyrius 6.6.9 and closed here in 3.2.2 with a paired measurement. The cycc wrong-code defect 3.2.0 found (the register picker dropping an `f64v_*` destination-slot store, wrong on 6.6.0–6.6.4) was repaired upstream in 6.6.5 and closed here in 3.2.1. `m3_mul_vec3` keeps its hoisted form: every direct consumer pins cyrius 6.7.18 (manifests read 2026-11-14), past the fix, but jalwa, which carries the bundle through dhvani, pins 6.6.3, below it, and 3.3.7 timed the hoist the fastest of three forms. Since 3.2.0 every public struct is pinned to its exact measured `sizeof` — the layout contract's previous 32 assertions could not fail. Dated reports in [docs/audit/](docs/audit/) — the largest is the 2026-08-11 P(-1) sweep (52 reproduced, 21 confirmed, 2 refuted, **28 reproduced but never verified and recorded as such**). |

## License

GPL-3.0-only — see [LICENSE](LICENSE).
