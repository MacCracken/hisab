# Architecture Overview

> Equation reference: see [`math.md`](math.md) (CGA operators + a catalogue index
> of the library's other formula families).
>
> hisab v3.7.2 — 38 math modules (3.6.0: `vecval.cyr`, `vecglam.cyr`; `bspline.cyr`) and the allocation scope (`heap.cyr`) in `src/`,
> plus the bundle's `visibility.cyr` marker, 88,896 lines of Cyrius (`lib/` is vendored stdlib only). Compiled by cycc
> 6.7.24; a consumer needs cyrius ≥ 6.7.23 (`f32` returns; the stdlib's `f64_fmod` / `f64_copysign`, ganita 1.5.1; 6.6.3
> through 3.5.0).

## Module Map

`src/visibility.cyr` is not a math module: it is the single `private` line `cyrius distlib` puts
first in `dist/hisab.cyr`, which makes the bundle refuse every name not marked `public` (3.3.0).

```
hisab (Cyrius)
├── Foundation types
│   ├── error.cyr          — Error codes (HSB_ERR_*), epsilon constants
│   ├── heap.cyr           — the allocation scope (3.4.2): hisab_alloc_scope routes every allocation
│   │                        hisab makes to a caller's Allocator; hisab_alloc / hisab_vec_new
│   ├── f64_util.cyr       — hisab_bits, hisab_max/hisab_min, approx_eq (fmod/copysign are the stdlib's since 3.6.0; f64_tan retired in 3.3.4: ganita has it; f64_le/f64_ge are builtins from cyrius 6.6.13)
│   ├── vec2.cyr           — HVec2: 2D f64 vector (heap-allocated)
│   ├── vec3.cyr           — HVec3: 3D f64 vector with cross, reflect, min/max (SIMD f64v)
│   ├── vec4.cyr           — HVec4: 4D f64 vector, Vec3 conversion (SIMD f64v)
│   ├── vecval.cyr         — HVec2f / HVec3f and HVec2d / HVec3d (3.6.0): f32 and f64 records by pointer, no
│   │                        allocation, each result the float nearest its exact value
│   ├── vecglam.cyr        — glam 0.29.3's order (3.6.0): Vec2 / Vec3 products, lengths and normalizations on
│   │                        vecval's records, and HVec4 / HQuat / HMat3 / HMat4 in f32 and f64, glam's scalar
│   │                        path operation for operation, trigonometry correctly rounded
│   ├── quat.cyr           — HQuat: quaternion with slerp, rotation, axis-angle
│   ├── mat3.cyr           — 3x3 matrix: mul, inverse, determinant, from_quat
│   └── mat4.cyr           — 4x4 matrix: inverse, SRT, projections, look-at
│
├── Transforms
│   ├── transforms.cyr     — Transform2D/3D, compose, Euler, screen projection, lerp
│   └── color.cyr          — sRGB/HSV/HSL/Oklab, Porter-Duff (8 ops), tone mapping, SH L2, EV
│
├── Geometry
│   ├── geo.cyr            — 9 primitives, 6 ray tests, closest-point queries
│   ├── geo_advanced.cyr   — GJK/EPA 3D, MPR (penetration; intersect via GJK), SDF+CSG, swept AABB, TOI, CGA 5D, BVH
│   ├── geo_diff.cyr       — Ray/surface JETS for all six primitives: t plus its full
│   │                        gradient from one evaluation, as a post-pass on the shipped primal
│   └── spatial.cyr        — k-d tree, octree, quadtree, spatial hash (BVH lives in geo_advanced)
│
├── Collision
│   ├── collision_core.cyr — sequential-impulse solver
│   └── collision_mesh.cyr — exact orientation signs in 2D and 3D, convex hull 2D (monotone chain), triangulation (ear
│                             clipping), Delaunay (Bowyer-Watson), constrained Delaunay with further points, half-edge
│                             mesh, island detection (union-find)
│
├── Calculus
│   ├── calc.cyr           — Derivative, Simpson/Gauss-Legendre (composite, with a context), Bezier, easing, Perlin 2D
│   ├── calc_ext.cyr       — Gradient/Jacobian/Hessian, adaptive Simpson, B-spline, NURBS,
│   │                         Hermite TCB, monotone cubic, 3D Perlin noise, 3D Perlin and cell noise with a
│   │                         period (3.7.0)
│   ├── bspline.cyr        — B-spline curves and surfaces, with and without weights: place, first and second
│   │                         derivatives, and bounds on the second ones; the caller's arrays, no allocation
│   └── noise_simplex.cyr  — Simplex noise (2D/3D)
│
├── Numerical
│   ├── num.cyr            — Newton/bisection, FFT/IFFT, RK4 (one step, n steps), PCG32, primes, sieve, Kahan sum
│   ├── ode.cyr            — DOPRI45, backward Euler, BDF-2..5, SDE, symplectic, Verlet, Yoshida
│   ├── optimize.cyr       — Gradient descent, CG (Polak-Ribiere+), BFGS, L-BFGS, LM
│   ├── linalg_ext.cyr     — CSR sparse, GMRES, BiCGSTAB, PGS/LCP, SVD, eigen, polynomial least squares (3.6.0), Lyapunov, inertia
│   ├── linalg_precision.cyr — Compensated / high-precision linear algebra
│   └── num_ext.cyr        — Extended GCD, totient, Mobius, factorize, CRT, DST/DCT, 2D-FFT,
│                             Halton/Sobol, tridiagonal solver
│
├── Physics
│   ├── complex.cyr        — Complex numbers + matrices, Pauli, Dirac gamma, matrix exp
│   ├── lie.cyr            — U(1), SU(2) incl. its adjoint action, SU(3) Gell-Mann, SO(3,1) Lorentz
│   ├── lie_ext.cyr        — SE(3)/SO(3), adjoint, exp/log maps, BCH
│   └── diffgeo.cyr        — Christoffel→Einstein, geodesic RK4, Killing, exterior algebra
│
├── Symbolic
│   ├── symbolic.cyr       — Expr tree, evaluate, differentiate, simplify, to_str
│   └── symbolic_ext.cyr   — Symbolic integration, LaTeX rendering, pattern matching + rewrite; solving a tree,
│                             evaluating it over intervals (3.7.0)
│
└── Other
    ├── autodiff.cyr       — Forward-mode duals AND a tape-based reverse mode: one sweep
    │                        for an n-input gradient where forward needs n passes
    ├── interval.cyr       — Interval arithmetic
    ├── tensor.cyr         — N-D dense tensor, Kronecker/Minkowski/Levi-Civita
    └── einsum.cyr         — Einstein-summation contraction (static per-call scratch)
```

## Dependencies

| Dependency | Source | Purpose |
|-----------|--------|---------|
| sakshi | Cyrius stdlib leaf (a `[deps.sakshi]` package through 3.4.1) | Structured logging; nothing calls it |
| alloc, string, fmt, vec, str | Cyrius stdlib | Core data structures |
| math, ganita | Cyrius stdlib | `math`: inclusive cmp, clamp/lerp/min/max/sign, polyfills. `ganita` (6.2.x umbrella): transcendentals + dense matrix + decompositions (subsumes the former `matrix`/`linalg`) |
| tagged, fnptr, callback | Cyrius stdlib | Option/Result types, function pointers, closure-like callback patterns |
| syscalls, io, args | Cyrius stdlib | System interface |
| assert, bench | Cyrius stdlib | Testing, benchmarking |

## Module dependency manifest

Cyrius modules in `src/` carry **no `include` lines** — they are self-contained text that the
bundler concatenates. That makes à-la-carte consumption possible but leaves the required set
implicit, which is why the README's à-la-carte example shipped broken until 2.7.0-H (it named
`lib/` paths and omitted two modules the example needed without ever mentioning them).

This table is **derived and verified, not hand-maintained**. Each row was produced with the
compiler as the oracle: compile the module alone, map every undefined name it reports to its
defining module, add that module, and repeat until the build is clean. Then each row was checked
twice: it builds with **0 undefined names** against exactly its listed set, and dropping any ONE
listed module breaks the build. Both checks hold for all 36 rows (re-derived 2026-09-30 on 3.3.0;
re-checked by the same two checks 2026-10-31 on 3.3.7, which found five rows stale: `complex`, and
through it `linalg_ext` and `linalg_precision`, need `f64_util` for `f64_copysign`, and `mat4` and
`transforms` stopped needing it when 3.3.4 retired hisab's `f64_tan`; each module's own `# Requires`
comment said the same and is corrected too; re-checked again 2026-10-31 on 3.4.0, which found
`symbolic` needing `error` for `expr_eval_checked`'s codes, and `symbolic_ext` through it; re-derived
2026-11-01 on 3.4.1, which found `collision_core` no longer needing `vec2` now that the hull and the
ear clipping live in `collision_mesh`, and `linalg_ext`, and `linalg_precision` through it, needing `num`;
re-derived 2026-11-14 on 3.4.2, which found every module but `error` and `f64_util` needing the new
`heap`, whose `hisab_alloc` and `hisab_vec_new` every allocation now goes through, and nothing else moved;
re-checked 2026-12-20 on 3.6.0, which found `vec3`, `interval` and every module above `vec3` needing `f64_util` for
`hisab_max` / `hisab_min`, `tensor` and `einsum` needing `error` since 3.5.0's `_checked` accessors, `diffgeo` needing `f64_util` for
`hisab_bits`, and `complex` needing it no longer, since `f64_copysign` is the stdlib's; the three changed modules re-checked
2027-01-01 on 3.7.0, whose solvers and interval walk make `symbolic_ext` need `f64_util`, `interval` and `num`).
[measured: scratch derive.py, cyrius check --with-deps per row and per row minus each member, 2026-11-14]
Undefined *functions* count even when nothing calls them. A function is only a warning until
something reaches it, and a set that leaves one out is a trap for whoever calls it next.

⚠ **Re-deriving it found the published table wrong in five rows.** Three were already wrong in
3.2.2, which the same procedure run on that tree confirms:
- `f64_util` was listed as needing `error` and needs nothing;
- `mat3` and `mat4` were missing `quat`.

The other two were wrong for 3.2.2 and are changed by 3.3.0:
- `collision_core` was listed as `error vec3`. On 3.2.2 it really needed `error geo geo_advanced
  quat vec2 vec3`, because MPR called geo_advanced's EPA helpers.
- `collision_mesh` inherited all of that. 3.3.0 moved MPR into `geo_advanced`, so both rows are
  small now.

The sets are minimal in the sense that they contain no module that is not reached; they are the
transitive closure, so they are what you must include, not merely what the module names directly.

Consumers pulling the whole `dist/hisab.cyr` bundle can ignore this table entirely.

The stdlib half of the dependency set stopped being implicit in 2.9.2. `dist/hisab.deps` — the
sidecar `cyrius distlib` writes beside the bundle, which a consumer's `cyrius deps` reads to
auto-resolve stdlib leaves — is now **tracked** rather than gitignored. Through 3.3.6 it named all 16
leaves the fold had in scope: `syscalls`, `io`, `string`, `alloc`, `str`, `fmt`, `vec`, `args`, `assert`,
`math`, `ganita`, `tagged`, `result` (since 3.0.0), `fnptr`, `bench`, `callback`. It was worth
ignoring until cyrius 6.5.10
for the same reason this section exists: the sidecar was built by scanning bundled sources for
literal `include "lib/X.cyr"` lines, and hisab's 35 `[lib]` modules have none, so it reported 2.
6.5.10 unions in the declared `[deps] stdlib`, which is what takes it from 2 to 16.
Since 3.3.7 (`cyrius distlib` ≥ 6.6.18) it is a **compile-verified fixpoint** instead: the leaves
the bundle actually needs, also written as a `# Requires` block of `include "lib/<leaf>.cyr"` lines at
the top of `dist/hisab.cyr`. Through 3.4.1 that was 7 (`math`, `alloc`, `vec`, `ganita`, `result`,
`str`, `fmt`); since 3.4.2 it is 9 (`alloc`, `math`, `vec`, `ganita`, `result`, `fnptr`, `str`,
`fmt`, `string`), the two added by the compile-verify once the allocation scope (`alloc_via`,
`realloc_via` through a vtable) and `_sym_str_from_buf` (`memcpy`) were in the bundle. A consumer that
took any of the others through hisab's sidecar must declare it.

| Module | Also include |
|---|---|
| `error` | *(standalone)* |
| `f64_util` | *(standalone)* |
| `heap` | *(standalone)* |
| `vecval` | *(standalone)* |
| `vecglam` | `vecval` |
| `bspline` | `error` `f64_util` |
| `interval` | `f64_util` `heap` |
| `tensor` | `error` `heap` |
| `symbolic` | `error` `heap` |
| `autodiff` | `error` `heap` |
| `complex` | `error` `heap` |
| `diffgeo` | `error` `f64_util` `heap` |
| `einsum` | `error` `heap` `tensor` |
| `num` | `error` `heap` |
| `ode` | `error` `heap` |
| `optimize` | `error` `heap` |
| `symbolic_ext` | `error` `f64_util` `heap` `interval` `num` `symbolic` |
| `vec2` | `error` `heap` |
| `vec3` | `error` `f64_util` `heap` |
| `collision_core` | `error` `heap` |
| `linalg_ext` | `complex` `error` `f64_util` `heap` `linalg_precision` `num` (3.3.4: `svd_golub_kahan` is the SVD fallback) |
| `num_ext` | `error` `heap` `num` |
| `quat` | `error` `f64_util` `heap` `vec3` |
| `vec4` | `error` `f64_util` `heap` `vec3` |
| `calc` | `error` `f64_util` `heap` `vec2` `vec3` |
| `collision_mesh` | `collision_core` `error` `heap` `vec2` |
| `color` | `error` `f64_util` `heap` `vec3` `vec4` |
| `geo` | `error` `f64_util` `heap` `quat` `vec3` |
| `mat3` | `error` `f64_util` `heap` `quat` `vec3` |
| `calc_ext` | `calc` `error` `f64_util` `heap` `vec2` `vec3` |
| `geo_advanced` | `error` `f64_util` `geo` `heap` `quat` `vec3` |
| `geo_diff` | `error` `f64_util` `geo` `heap` `quat` `vec3` |
| `linalg_precision` | `complex` `error` `f64_util` `heap` `linalg_ext` `num` (`linalg_sort_desc` orders every S / eigenvalue vector) |
| `noise_simplex` | `calc` `error` `f64_util` `heap` `vec2` `vec3` |
| `spatial` | `error` `f64_util` `geo` `heap` `quat` `vec3` |
| `mat4` | `error` `f64_util` `heap` `quat` `vec3` `vec4` |
| `transforms` | `error` `f64_util` `heap` `mat4` `quat` `vec2` `vec3` `vec4` |
| `lie` | `complex` `error` `f64_util` `heap` `mat3` (3.2.0: `MAT3_BYTES`) `mat4` `quat` `vec3` `vec4` |
| `lie_ext` | `complex` `error` `f64_util` `heap` `lie` `mat3` `mat4` `quat` `vec3` `vec4` |

**Shape of the graph.** Three modules are fully standalone (`error`, `f64_util`, `heap`; through
3.4.1 `interval`, `symbolic` and `tensor` were too, before `heap` took every allocation); the deepest
is `lie_ext` at 10. Every edge but one runs from a derived module
to its base, which is the layering the module *names* already declare. The exception, since 3.3.4,
is `linalg_ext`→`linalg_precision` (`svd_golub_kahan`, the SVD fallback). With
`linalg_precision`→`linalg_ext` (`linalg_sort_desc`) it makes the graph's **one cycle**, so the two
are included together.
**Since 3.3.0 no module reaches another module's `_` internals.** Through 3.2.x nine pairs did.
Eight of them now go through public names or plain literals:

- `calc_ext`→`calc` and `noise_simplex`→`calc`;
- `collision_mesh`→`collision_core`;
- `geo_diff`→`geo`;
- `lie_ext`→`lie`;
- `num_ext`→`num`;
- `symbolic_ext`→`symbolic` (since 3.7.0 also →`num` and →`interval`, by public names);
- `linalg_precision`→`linalg_ext`.

The ninth, `collision_core`→`geo_advanced`, ran UP the layering: MPR called EPA's helpers. The
paragraph that stood here listed seven pairs and missed both `geo_diff`→`geo` and this one, which
was removed by moving MPR into `geo_advanced` beside them. `scripts/check-public-surface.sh`
claims 0 and 1 enforce the rule: claim 0 refuses a `_` name that carries `public`, and claim 1
flips every module `private` and includes each one as its own
file.

## Design Principles

- **Pure math** — no I/O in library code
- **f64 everywhere** — all math is IEEE 754 double precision. ⚠ There is no house tolerance: the 2.14.0 census found 97 of 136 `EPSILON_F64` guards wrong (an absolute 1e-12 against a quantity in the caller's units), and guards are now exact, DBL_MIN-derived, or relative — *guard exactly what makes the division fail and nothing more*
- **Heap-allocated types** — multi-field structs via `alloc(sizeof(T))` + `#derive(accessors)`; every public struct's exact `sizeof` is pinned in `tests/abuse.tcyr` (3.2.0), so a layout change fails a test rather than a consumer
- **`Result<T, E>`** (3.0.0) — the 48 fallible entry points return `Ok(0)` / `Err(HSB_ERR_*)` and carry `#must_use`; callers bind both halves and test `is_err_result`. The `HSB_ERR_*` codes (namespaced from bare `ERR_*` in 2.6.8) are the `E`; a `Result` passed straight into an argument list silently degrades to its tag
- **Out-parameters** — results written via `store64(out, value)` pointers
- **No abort** — library code never calls `syscall(60, ...)` / `sys_exit_group` (warnings only)
- **Overflow guards** — allocation sizes checked against caps for user-controlled dimensions
- **Function pointers** — callbacks via `fncall1`/`fncall2` from fnptr.cyr

## Data Flow — Collision Pipeline

```
Scene objects
      │
      ▼
┌─────────┐
│  BVH /  │  (bvh_build, bvh_query_ray/aabb; k-d tree, octree, spatial hash)
│ spatial │
└────┬────┘
     ▼
Candidate pairs
     │
     ▼
┌────────────────────┐
│  Narrowphase:      │  GJK/EPA  (gjk_intersect_3d, gjk_epa_3d)
│  GJK/EPA  or  MPR  │  MPR      (mpr_intersect, mpr_penetration — XenoCollide)
└────┬───────────────┘
     ▼
Penetration { normal, depth }  →  contact_new()
     │
     ▼
┌──────────────────────────────┐
│  Constraint solve:           │  sequential_impulse()  (accumulate-clamp impulses)
│  sequential_impulse / PGS    │  solve_pgs_checked()   (projected Gauss-Seidel LCP)
└──────────────────────────────┘
     │
     ▼
detect_islands()  (union-find — partitions the contact graph)
```

## Data Flow — ODE Solving

```
dy/dt = f(t, y)
      │
      ├── Explicit ─── num_rk4, num_rk4_steps, ode_dopri45
      ├── Implicit ─── ode_backward_euler, ode_bdf2..5
      ├── Symplectic ─ ode_symplectic_euler, ode_verlet, ode_yoshida4
      └── Stochastic ─ ode_euler_maruyama, ode_milstein
```

## Consumers

Twenty-nine repos pull `dist/hisab.cyr` SHA-locked today, and nine more carry a copy through one of them; the roadmap's
*Consumers* section has each one's tag and cyrius pin (manifests read 2027-01-01). The table below is what each project was **planned** to
use. kiran, joshua and hisab-mimamsa are Cyrius ports now and among the twenty-nine. aethersafha is a Cyrius port and abaco a
Cyrius repo, and neither declares `[deps.hisab]`; abaco's README calls hisab a sibling.

| Planned project | What it would use |
|---------|-------------|
| **kiran** | Projections, frustum, BVH, ray tests, easing |
| **joshua** | DOPRI45, BDF, symplectic, optimization, PCG32 |
| **aethersafha** | Projections, compositing, tone mapping, color |
| **abaco** | Symbolic algebra, interval arithmetic, since 3.7.0 `sym_solve` and `sym_eval_interval` — a plan on hisab's side only: abaco's README calls hisab a sibling, not a consumer |
| **hisab-mimamsa** | Tensors, Lie groups, diffgeo, complex LA, CGA |
