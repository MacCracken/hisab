# hisab has no f32 value-type vector tier in glam's operation order, so every port of glam-based code carries its own — open

**Status:** 🟡 **OPEN** (feature request) — checked against hisab 3.5.0 (cyrius 6.7.18), 2026-12-02.
**Filed:** 2026-12-02, from sharira's Rust → Cyrius port (port plan D16; ADR 006, "The glam scalar path and the vector
layer"; conversion ledger L8, `sharira/docs/development/sharira-port-plan.md` §10).
**Reporter:** sharira 2.0.0 port.
**Severity:** **Low–medium.** A port can carry its own vector layer, and sharira does. But the AGNOS rule is to depend
on the AGNOS library that owns a capability, and four libraries now carry private value-type layers instead.
**Related:** `issues/archived/2026-11-09-allocator-scoped-calls.md` (impetus and pravash; closed in 3.4.2 by
`hisab_alloc_scope`). impetus's ADR 0012 calls its glam transcription a stopgap until hisab can serve it.

## Summary

sharira 1.2.0 (Rust) computes every geometric result through glam 0.29.3, which it reached through hisab 1.4: forward
kinematics, both IK solvers, joint limits through Euler angles, pose blending, centres of mass. It calls about 25
operations, in f32:
- `Vec3`: `length`, `dot`, `cross`, `normalize`, `try_normalize`, `normalize_or_zero`, arithmetic; `Vec2` in the hull;
- `Quat`: `from_axis_angle`, `from_euler(XYZ)`, `to_euler(XYZ)`, `from_mat3`, `inverse`, `slerp`, `Quat * Quat`,
  `Quat * Vec3`;
- `Mat4`: `from_rotation_translation`, `col`, `truncate`, `transform_point3`, `Mat4 * Mat4`; `Mat3::from_cols`.

hisab 3.5.0, the Cyrius line, is a different design, and it can't serve a port of that code:

| What a port of glam code needs | hisab 3.5.0 |
|---|---|
| f32 values | f64 only |
| no allocation per value: forward kinematics composes three operations per bone, per frame | every value is a handle: `hvec3_new` allocates 24 bytes and each result is a new handle (`HQuat` 32, `Mat4` 128); the `_into` forms take handles too. Since 3.4.2, `hisab_alloc_scope` sends these allocations to a caller's per-step arena, so memory no longer grows, but each value is still an allocation |
| glam's operation order, so the port reproduces its Rust oracle's formulas | hardened algorithms (scaled lengths, exact cross products, certified inverses), each in its own order |
| correctly rounded trigonometry, so results are the same on every target | the quaternion constructors call the stdlib's `f64_sin` / `f64_cos` (within 1 ulp, not correctly rounded) |

These are good choices for hisab's own consumers, but they rule hisab out for this work. So each library that needs
small vectors by value carries its own layer, three of them in glam's order:
- **impetus** `src/math3.cyr`, `src/vec.cyr`: glam 0.29.3's f64 `DVec3`, `DQuat` and `DMat3` as value structs, in
  glam's order (its ADR 0012);
- **pravash** `src/vec3.cyr`: glam's `DVec3`, in its exact order;
- **sharira** `src/vecmath.cyr` (M1b): f32 records passed by pointer, results through out pointers, each operation
  transcribed from glam 0.29.3's scalar path with its source file and line (`src/f32/vec3.rs`,
  `src/f32/scalar/{quat,vec4,mat4}.rs`, `src/f32/mat3.rs`, `src/euler.rs`). A Python transcription of the same
  operations (`sharira/scripts/oracle/glam.py`) checks it bit for bit (probe P4);
- **soorat** `src/math.cyr`: f32 records by pointer with out pointers, each formula evaluated in f64 and rounded once
  (soorat's Rust used its own `math_util`, not glam).

## Why glam's order, and which one

glam has no single order. With default features its x86_64 `Quat`, `Vec4` and `Mat4` are SSE2 types, aarch64 takes
NEON, and everything else, `Vec3` included, takes the portable scalar path. The SIMD paths sum in other orders, so
glam's own results differ by target. The scalar path is the one order a Cyrius library can reproduce on every
target, and a port that follows it can check itself against a transcription of glam's source rather than any
compiled run.

glam defines one function differently at each precision. f32 `slerp` uses `acos_approx`, a 7-degree polynomial
(DirectXMath's `XMScalarAcos`). f64 `DQuat::slerp` uses the true `acos` (glam `src/f64/math.rs:116`).

## Cost of value types today

(sharira probe P9, `sharira/scripts/probes/p9_cost.bcyr`, x86_64, 6.7.18; out-pointer helpers over packed f32
records, no allocation):

| Operation | ns |
|---|---|
| `Quat * Quat` | 21 |
| `Mat4::from_rotation_translation` | 25 |
| `Mat4 * Mat4` | 111 |
| a 100-bone forward-kinematics pass (1.2.0's `fk_chain_100`) | 17,300 (Rust 1.2.0: 1,431) |

The matrix product is scalar float arithmetic as the compiler emits it (cyrius
`issues/2026-11-11-struct-values-and-f64v4-lanes-cost-in-pair-loops.md` has sharira's numbers). A heap handle per
result would add three allocations per bone to that loop.

## Ask

A value-type tier beside hisab's hardened one:
1. **Packed records, passed by pointer, results through caller-owned out pointers.** No allocation. Every input is
   read before any output is written, so an out pointer may alias an input.
2. **f32 and f64.** sharira needs f32 first, and its 2.1.0 adds an f64 tier on glam's `DVec3` / `DQuat` / `DMat4`
   (scalar only in glam), which is what impetus and pravash transcribe today.
3. **glam 0.29.3's scalar-path order for each operation**, citing glam's file and line as sharira's transcription
   does. Where glam defines an operation differently by precision (`slerp`), follow each definition.
4. **Trigonometry through a correctly rounded tier** at each precision (ganita's
   `issues/2026-11-09-correctly-rounded-exp-sin-cos-hypot.md`: `sincos`, `acos`, `atan2`).

The names and module layout are hisab's call. sharira would then drop `src/vecmath.cyr` and depend on hisab, with
P4's bit-for-bit rows and every class C row through the vector layer as its conversion check. impetus's and pravash's
f64 layers could convert the same way.
