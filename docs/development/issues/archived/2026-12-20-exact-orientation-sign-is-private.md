# hisab decides 2D orientation exactly but keeps the function private, so a consumer can't ask which side of a line a point is on — closed in 3.6.0

**Status:** ✅ **CLOSED in 3.6.0** (2026-12-20). `orient2d_sign(ax, ay, bx, by, cx, cy)` is public, exact, on the caller's stack, with `Err(HSB_ERR_INVALID_INPUT)` for a non-finite coordinate.
**Filed:** 2026-12-20, from the plan of raasta's Rust → Cyrius port.
**Reporter:** raasta 2.0.0 port (upstream ledger L2; `raasta/docs/development/raasta-port-plan.md` §10).
**Severity:** **Medium.** It gates raasta's navmesh milestone (M4), not its start. The maintainer, 2026-12-20, wants what raasta
needs from hisab repaired before the port begins.
**Related:** `docs/development/threat-model.md`, "Process-global state": thread safety waits for a threaded consumer (`K005`).
raasta is one, for this function.

## Summary

`_col_orient2d_sign(ax, ay, bx, by, cx, cy)` (`src/collision_mesh.cyr`) gives −1, 0 or +1 for the winding of three points, exactly
over the whole double range. `convex_hull_2d`, `triangulate_polygon` and `delaunay_2d` stand on it. A consumer can't call it:

```
error: '_col_orient2d_sign' is private to its file
```

raasta asks that question in eight places: a point in a convex polygon, erosion, the side of a portal, string pulling, a ray at a
vertex, the convexity test when polygons merge, ear clipping, and collinear edges. A wrong sign there changes the structure of a
mesh, not a last digit. 1.1.0 answers in f32, and a point on an edge shared by two polygons is then in neither of them in 3 to 4 %
of cases (`raasta/docs/audit/2026-12-20-accuracy-of-1.1.0/mesh.md`, M6).

**Plain f64 is not enough, even for points whose coordinates are all f32.** It gave no wrong sign in 300,000 near-collinear
triples, so this is rare, but it is not never:

```cyrius
include "src/hisab.cyr"
# Plain f64: the sign of (b - a) x (c - a).
fn plain_sign(ax: f64, ay: f64, bx: f64, by: f64, cx: f64, cy: f64): i64 {
    var d: f64 = (bx - ax) * (cy - ay) - (by - ay) * (cx - ax);
    if (d > 0.0) { return 1; }
    if (d < 0.0) { return 0 - 1; }
    return 0;
}
fn main(): i64 {
    alloc_init();
    # a = (2^-40, 0), b = (2^20, 2^20), c = (-2^20, -2^20): each one is also an f32.
    var t: f64 = 0.0000000000009094947017729282379150390625;
    var m: f64 = 1048576.0;
    print("plain f64: ", 11);
    fmt_int(plain_sign(t, 0.0, m, m, -m, -m));
    println("");
    var v = vec_new();
    vec_push(v, hvec2_new(t, 0.0));
    vec_push(v, hvec2_new(m, m));
    vec_push(v, hvec2_new(-m, -m));
    print("corners of convex_hull_2d: ", 27);
    fmt_int(vec_len(convex_hull_2d(v, 3)));
    println("");
    return 0;
}
var r = main();
sys_exit_group(r);
```

```
plain f64: 0
corners of convex_hull_2d: 3
```

The determinant is 2⁻¹⁹, so the sign is +1. Plain f64 says collinear, and hisab's own hull, which decides exactly, finds a triangle.
The output is the same on x86_64 ELF, aarch64 (qemu) and PE (wine). The hull is the only public way to the answer today, and it
builds a `vec` and three `HVec2` for each question.

## Ask

A public function over `_col_orient2d_sign`: six coordinates in, −1, 0 or +1 out. The name is hisab's call (`orient2d_sign`, say).

**Its scratch can't stay where it is.** When the filter can't decide, `_col_o2d_exact_raw` and the `_col_bi_*` path work in
`_COL_O2D_BUF` and `_COL_BI_BUF`, which are process globals. Called outside a builder, which is what a public call would be:
- the first hard case allocates the buffers from `hisab_alloc`. Under an allocation scope the pointers stay set after the scope's
  arena is reset;
- a refused allocation answers **0**, which reads as "collinear";
- two threads share the buffers. raasta's `parallel` module runs navmesh searches on several threads, and each tests containment.

`_col_scratch_call` puts the buffers in its own frame but still publishes them through the globals, so it cures the first two and
not the third. Passing the scratch down as a parameter cures all three. These three are by reading, not from a failing run.

A NaN or infinite coordinate needs a stated answer too. raasta refuses non-finite points before it asks.

## Checked, and not asked for

- **`triangulate_polygon`** gave a complete triangulation, its area exact in rationals, for all eleven valid outlines that raasta
  1.1.0 gets wrong or that resemble them: an L at 0, 10⁴ and 10⁶, a plus, a 0.01-wide pentagon, stars of radius 0.01 and of radius 1
  at 10⁴, collinear vertices, and clockwise input. An outline with the same vertex twice in a row comes back partial, as its contract
  allows; raasta drops such vertices first.
- **The bundle's weight.** With `dce = true` on 6.7.24, a program that makes one `HVec2` is 45,592 bytes against 16,880 without hisab.

## Meanwhile

raasta has written no code yet. If it reaches its navmesh before this lands, it carries its own copy under `UPSTREAM(L2)`.

## Closed in 3.6.0

`orient2d_sign(ax, ay, bx, by, cx, cy)` is public, exact, on the caller's stack, with `Err(HSB_ERR_INVALID_INPUT)` for a non-finite coordinate. The CHANGELOG's 3.6.0 entry has the contract, the
proof and the cost; `docs/guides/migration-3.6.md` says how to call it.

**Paired run**, cyrius 6.7.24, x86_64, 2026-12-20: `2026-12-20-exact-orientation-sign-is-private-repro-3.6.0.cyr`, the same program
against each release's bundle.

| bundle | build | run |
|---|---|---|
| 3.5.0 | refused: undefined function 'orient2d_sign' | - |
| 3.6.0 | 0 warnings | exits 0 |
