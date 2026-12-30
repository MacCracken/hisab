# The value-type vectors have no component-wise abs, the one vector operation of raasta's that 3.6.0 does not cover — open

**Status:** 🟡 **OPEN** (feature request, for later) — checked against hisab 3.6.0 (`4b40cac`, cyrius 6.7.24), 2026-12-21.
**Filed:** 2026-12-21, from the plan of raasta's Rust → Cyrius port, on the maintainer's word (upstream ledger L4;
`raasta/docs/development/raasta-port-plan.md` §10).
**Reporter:** raasta 2.0.0 port (planned; no code yet).
**Severity:** **Low.** raasta has one call, and can write it as three operations.
**Related:** `archived/2026-12-02-no-f32-value-type-vector-tier.md`, closed in 3.6.0. raasta's part of that filing listed the operations it
needs and left this one out: the omission is raasta's, not 3.6.0's.

## Summary

raasta 1.1.0 calls `Vec3::abs` once, in `src/mesh3d.rs:67`. `contains_point` takes the absolute value of a polygon's normal, component by
component, to find the axis to drop before it tests the point in 2D. The handle tier has it, `hvec3_abs` (`src/vec3.cyr`). The value types
that 3.6.0 added, `HVec2f`, `HVec3f`, `HVec2d` and `HVec3d`, do not:

```cyrius
include "dist/hisab.cyr"
fn main(): i64 {
    alloc_init();
    var n: HVec3f;
    var o: HVec3f;
    hvec3f_set(&n, -1.0, 2.0, -3.0);
    hvec3f_abs(&o, &n);
    return 0;
}
var r = main();
sys_exit_group(r);
```

```
warning: undefined function 'hvec3f_abs' (reachable call site)
error: refusing to emit binary with 1 reachable undefined function(s) (pass --allow-undef to downgrade)
```

## Ask

`hvec3f_abs(out, a)`, and its three twins `hvec2f_abs`, `hvec2d_abs` and `hvec3d_abs` so that the tiers stay level. raasta calls the first
alone. They are `hvec3f_neg` with the sign bit cleared where that flips it, so the contract is that function's:
- exact, and nothing allocated;
- `out` may be `a`; `out` = 0 returns 0; `a` = 0 writes NaN components and returns 0;
- a NaN keeps its payload and loses its sign bit, as `hvec3_abs` clears it. glam 0.29.3's `Vec3::abs` is the same, one `abs` a component
  (`src/f32/vec3.rs:370`), so one name serves both orders and `vecglam` needs none.

**Not asked for:** component-wise `min` and `max`. The handle tier has them and the value types do not, but raasta takes minima and maxima
of scalars only.

## Rows to hold it to

- (−1, 2, −3) gives (1, 2, 3).
- (−0, 0, −0) gives +0 in every component, by bits.
- (−∞, NaN with the sign bit set, −2⁻¹⁴⁹) gives +∞, the same NaN with the sign bit clear, and 2⁻¹⁴⁹.
- `hvec3f_abs(&a, &a)` gives what a separate `out` gives.

## Meanwhile

raasta compares the three absolute values in `mesh3d` itself, as scalars. When a release has the function, that is one line to change.
