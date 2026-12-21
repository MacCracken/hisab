# Migrating to hisab 3.6.0

> 3.6.0 moves hisab to the current toolchain. A consumer can see four things so far:
>
> - **The minimum toolchain is cyrius 6.7.23** (6.6.3 through 3.5.0): it takes `f32` as a return type.
> - **Four colour functions are renamed** with a `hisab_` prefix, so hisab and ranga build in one program.
> - **`f64_fmod` and `f64_copysign` are the stdlib's**, under the same names and with the same bits.
> - **Last digits move** in anything built on sine, cosine, exp, ln, pow or the inverse tangents, which are correctly
>   rounded now and give the same bits on every target.

## What to do

1. Set `cyrius = "6.7.23"` or later in your manifest, re-vendor `lib/` with `cyrius deps`, then move the hisab tag.
   Below 6.7.21 the bundle still compiles, with a warning for each stdlib function that is missing, and a program that
   reaches one is refused (`refusing to emit binary with 1 reachable undefined function(s)`).
2. Rename the colour calls, if you have any:

   | 3.5 | 3.6 |
   |---|---|
   | `srgb_to_linear(c)` | `hisab_srgb_to_linear(c)` |
   | `linear_to_srgb(c)` | `hisab_linear_to_srgb(c)` |
   | `premultiply_alpha(r, g, b, a)` | `hisab_premultiply_alpha(r, g, b, a)` |
   | `unpremultiply_alpha(r, g, b, a)` | `hisab_unpremultiply_alpha(r, g, b, a)` |

   The old names are gone, not deprecated: an alias would keep the collision. `srgb_to_linear_vec3` and
   `linear_to_srgb_vec3` keep theirs. ⚠ If your program also holds ranga, a call you forget to rename still builds and
   reaches **ranga's** function: `srgb_to_linear` takes a byte there and returns f32 bits. Search for the four names.
3. Keep your `f64_fmod` and `f64_copysign` calls. They reach the stdlib's, which gives hisab's bits on every one of
   12,001,600 pairs tested, on x86_64, aarch64 and Windows.

## Does this affect me?

Of the 15 repositories that declared `[deps.hisab]` on 2026-12-20, all pin cyrius 6.7.18, so each moves its pin when
it takes this tag. None calls a renamed colour function. garjan (2 calls) and naad (1) call `f64_fmod`.

## Answers that change

- **Last digits, from correctly rounded transcendentals.** If you pin hisab results bit for bit, expect these to move by an
  ulp or two, and re-derive each from an exact value rather than copying the new output:
  - `num_fft` and `num_ifft` **from 2,048 points up**. At every power of two to 1,024 they keep 3.5.0's bits;
  - `num_dct`, `num_idct`, `num_dst` and their planned forms, at nearly every length (of the powers of two only 8 and 16
    keep their bits). Short lengths that are not a power of two gain the most: the error fell about sevenfold;
  - rotations from an angle (`hquat_from_rotation_*`, the axis-angle builders, `t2d_*`), `hquat_slerp`, the `su2`, `so3`,
    `se3` and Lorentz maps, the perspective builders;
  - `cx_exp`, `cx_ln`, `cx_sin`, `cx_cos`, `cx_powf`, `cx_from_polar`, `cx_arg`; `dual_*` and `ad_*` sin, cos, exp, ln, pow;
    evaluated expressions; sRGB and EV100 conversions; `hvec3_angle_checked`.
  - Eigenvalues, singular values, linear solves, geometry, splines at ordinary scales and ODE right-hand sides do not move.
- **`ivl_exp` and `ivl_sin` return narrower intervals** that still contain the exact range.

- **A NaN is kept again on cyrius 6.7.21 and later.** The stdlib's `f64_min` / `f64_max` began ignoring a NaN operand in
  6.7.21, so under such a pin hisab 3.5.0 reported a hit on a box with a NaN corner and `sdf_union(1, NaN)` was 1. Both
  are NaN, as they were on 6.7.18. If you pinned a value on 6.7.21 or later with a NaN input, it moves back.

## New public names

- `hisab_max(a, b)` and `hisab_min(a, b)`: b unless a is strictly greater (less), so a NaN b is kept.
- `cx_mul_into(out, a, b)`, `cx_div_into(out, a, b)`, `cx_scale_into(out, a, s)`: the allocating forms' bits into 16 bytes of
  yours, no heap. out may be an operand.
- `num_rk4_steps(f, ctx, t0, y0, t_end, n)`: n steps of RK4 with a compensated sum; f is called as `f(ctx, t, y)`. Bind both
  halves of its Result: `var t, y = num_rk4_steps(...)`. ⚠ If you are porting from hisab 1.4.0's `rk4`, its digits move, and the
  new ones are the right ones: 1.4.0 added its correction again at every step.
- `HVec2f`, `HVec3f` and the `hvec2f_*` / `hvec3f_*` operations: f32 vectors as records you declare (`var v: HVec2f;`),
  passed by pointer, each result the f32 nearest its exact value. Scalars come back as `f32`, so bind them typed:
  `var d: f32 = hvec2f_dot(&a, &b);`. This is what needs cyrius 6.7.23. `HVec2d`, `HVec3d` and `hvec2d_*` /
  `hvec3d_*` are the same in f64, scalars returned as `f64`.
- `glam_vec2f_*`, `glam_vec3f_*`, and `HVec4f`, `HQuatf`, `HMat3f`, `HMat4f` with `glam_vec4f_*`, `glam_quatf_*`,
  `glam_mat3f_*`, `glam_mat4f_*` (and every one in f64, `HVec4d` .. `glam_mat4d_*`): glam 0.29.3's own order of operations,
  for a port whose reference results came from Rust on glam. Use these where your golden rows are glam's bits, and the
  `hvec*` names where you want the nearest value: on (1, 2^-24, 2^-50) . (1, 1, 2^-50) `glam_vec3f_dot` gives 1 and
  `hvec3f_dot` 1 + 2^-23. A Vec2 or Vec3 add, sub, scale, div, neg or perp has one name, `hvec*`, in either order. If your
  port carries a transcription of glam (sharira's `src/vecmath.cyr`, impetus's `src/math3.cyr`, pravash's
  `src/vec3.cyr`), its rows should match these bit for bit; glam's sin, cos, acos and atan2 are correctly rounded here.
- `least_squares_poly(xs, ys, n, degree, out_coeffs, scratch)`: 1.4.0's polynomial fit, coefficients lowest degree first, into
  your storage. Its digits are not 1.4.0's: each coefficient is the double nearest the exact one, so re-bound golden rows
  taken from Gram-Schmidt. Fewer than degree + 1 distinct xs is `Err(HSB_ERR_SINGULAR_MATRIX)`.
- `eigen_symmetric_tol(A, n, tol, max_sweeps, out_vals, out_vecs, scratch)`: Jacobi with your budget and storage. ⚠ From
  1.4.0's `eigen_symmetric(a, tol, max_iter)`: vectors are COLUMNS here, rows there; tol is relative, so pass 0 where you
  passed 1e-12 (which meant |a_pq| <= 1e-24); and a spent budget is `Err(HSB_ERR_NO_CONVERGENCE)`, the values still written.
- `calc_integral_gauss_legendre(f, ctx, a, b, points, panels, out)`: the composite rule hisab 1.4.0 had as
  `integral_gauss_legendre(f, a, b, panels)`, now with a context word and 5 or 16 points. Its digits are not 1.4.0's: the
  sums are compensated and the order of operations is documented in its comment.
- `orient2d_sign(ax, ay, bx, by, cx, cy)`: the exact orientation, `Ok(-1 | 0 | +1)`, safe on several threads. Bind both
  halves; a non-finite coordinate is `Err(HSB_ERR_INVALID_INPUT)`.
- `hisab_bits(b)`: the double whose bit pattern is b, for a small pattern meant as one.
