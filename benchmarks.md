# Benchmarks

> **Measurement changes** — read before comparing across a date.
> * **2026-09-30** (hisab 3.2.2, cyrius 6.6.6 → 6.6.12): `lib/bench.cyr` 6.6.9 decides
>   `min`/`max` for the ROW by op count rather than per window, which ends the caveat in
>   the next entry: rows under the resolution bar now print `min = max = avg`, and the
>   per-op line reports `E of W windows eligible`. **The `avg` this table trends did not
>   move**: three binaries interleaved ×4 on a quiet box (6.6.6 compiler + 6.6.6 harness /
>   6.6.12 compiler + 6.6.6 harness / 6.6.12 + 6.6.12) put the harness half at median
>   **+0.00%**, and the whole bump at median +0.25% over 80 rows. Rows with `min > avg`
>   went 13/320 → **0/320**. Two rows moved for real, and the cause is not the
>   instrument: `srgb_to_linear` **+96%** (ganita 1.2.8's fdlibm `pow` — within 1 ulp,
>   ~2× the cost) and `quat_slerp` **−29%** (6.6.9's software `sin`/`cos`, faster than
>   x87 `fsin` at these arguments). `regime` stays `net`. ⚠ The 2026-09-30 rows were
>   taken on **hpet**: the kernel marked the TSC unstable at boot (frequency skew), so
>   `floor_ns` is ≈ 1,328 against ≈ 337 for the 2026-09-22 rows. The same-boot A/B/C
>   above is the comparison; the trend columns straddle two clocksources.
> * **2026-09-21** (hisab 3.2.1, cyrius 6.6.4 → 6.6.6): `lib/bench.cyr` 6.6.5 rewrote
>   16 of its 25 functions — `min`/`max` only from windows that clear a resolution bar
>   (100 × clock read + tick), the raw total netted at read time instead of per-window
>   clamps, the floor re-calibrated at report, ns rounded half-up instead of truncated.
>   **The `avg` this table trends did not move**: three binaries interleaved ×4 on a quiet
>   box (6.6.4 compiler + 6.6.4 harness / 6.6.6 compiler + 6.6.4 harness / 6.6.6 + 6.6.6)
>   put the instrument half at median **+0.00%** (mean +0.31%) and the compiler half at
>   median −0.62% over 80 rows, 1 row past 10% in each and that row (`cx_mul`) inside its
>   own 14.5% same-binary spread — so `regime` stays `net` on a measurement, not on the
>   floor line's presence. ⚠ `min_ns`/`max_ns` are NOT comparable across this date for
>   the seven sub-40 ns rows whose fixed 2000-op window sits under the bar (`vec3_add`,
>   `vec3_cross`, `vec3_normalize`, `vec3_lerp`, `vec2_lerp`, `tonemap_reinhard`,
>   `num_gcd`): under 6.6.5+ only a perturbed window resolves there, so the printed `min`
>   is the minimum OF THE SLOW WINDOWS and sits above `avg` (`vec3_add: 16ns avg
>   (min=39ns …)`). Filed upstream with a self-proving repro
>   (`docs/development/issues/archived/2026-09-21-cyrius-bench-min-above-mean-*.md`).
>   ⚠ Separately, the rows dated 2026-09-14 and earlier were taken on a previous BOOT
>   (kernel 7.2.3, `floor_ns` ≈ 1,340); the box rebooted 2026-09-18 (7.2.6, tsc,
>   `floor_ns` ≈ 337) and the geometry/collision family reads 15–37% slower while the
>   dense kernels read 7–11% faster on the SAME 6.6.4 binary — host state, not code.
>   `floor_ns` is the marker; compare only within one boot.
> * **2026-08-21** (hisab 2.11.2, cyrius 6.5.18 → 6.5.33): `lib/bench.cyr` now
>   MEASURES one clock read on the host and subtracts it from every sample, and
>   `bench_run` sizes its own batches instead of wrapping a clock pair around every
>   iteration. **No hisab source changed.** The floor is re-measured every run and
>   recorded per row in `floor_ns` (~1,340–1,350 ns on this host; upstream measured a
>   230x spread across its four gate hosts, and it moves between reboots, so it is
>   not a constant and is not written down as one).
>   `ease_in_out` 1,407 ns → 7 ns, `cx_mul` 1,459 → 37, `quat_mul` 1,473 → 67,
>   `perlin_2d` 1,461 → 82 — those four were 94–100% instrument. The old numbers
>   also FLATTENED them: four operations spanning **149x** in reality were reported
>   within **1.26x** of each other, so a real regression had room to hide. 44 of 72
>   rows moved more than 10%; **none of it is a speedup**. Rows carry `regime=net`
>   from this date and the trend filter refuses to mix them with `raw` ones.
>   ⚠ `min_ns`/`max_ns` also changed meaning for anything `bench_run` chose to batch:
>   they are now per-CHUNK averages, not per-iteration extremes. That is the honest
>   reading — a single sub-floor iteration has no measurable duration — but it means
>   the spread narrows for reasons unrelated to the code. `estimate_ns` (the avg) is
>   unaffected and remains the column the trend is built on.
> * **2026-08-10**: 17 sub-microsecond benchmarks moved from `bench()` to
>   `bench_batch()`. `bench_run` wraps a `clock_gettime` PAIR around every call
>   (~240 ns, documented in `lib/bench.cyr`), so those rows were **~95% clock
>   overhead**: `ray_sphere` read 1,466 ns and is 79 ns; `vec3_add` read 1,457 ns
>   and is 36 ns. It also FLATTENED them — triangle/sphere measured 1.19x when the
>   true ratio is 3.6x — so a real regression could hide inside the overhead.
>   Their drop at this date is an artefact of the fix, not a speedup.
> * **2026-08-09**: `estimate_ns` changed from each benchmark's MAX to its AVG.
>   The `stat` column records which; rows with no value there are `max`.

Latest: **2026-12-21T04:04:14Z** — commit `5bc7cee`, 3.6.0 uncommitted

Tracking: `a09d228` (baseline) → `5bfb8f4` (mid) → `5bc7cee`, 3.6.0 uncommitted (current)

## vec3_add

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `vec3_add` | 23.00 ns | 16.00 ns **-30%** | 12.00 ns **-48%** |

## vec3_cross

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `vec3_cross` | 63.00 ns | 27.00 ns **-57%** | 15.00 ns **-76%** |

## vec3_normalize

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `vec3_normalize` | 40.00 ns | 34.00 ns **-15%** | 33.00 ns **-18%** |

## vec3_dot_x64

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `vec3_dot_x64` | 593.0 ns | 399.0 ns **-33%** | 322.0 ns **-46%** |

## vec4_dot_x64

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `vec4_dot_x64` | 325.0 ns | 296.0 ns | 301.0 ns |

## m4_mul_x16

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m4_mul_x16` | 2170.0 ns | 1919.0 ns **-12%** | 1666.0 ns **-23%** |

## m4_transform_x64

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m4_transform_x64` | 3263.0 ns | 2725.0 ns **-16%** | 2610.0 ns **-20%** |

## quat_mul

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `quat_mul` | 63.00 ns | 38.00 ns **-40%** | 23.00 ns **-63%** |

## quat_slerp

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `quat_slerp` | 257.0 ns | 239.0 ns | 316.0 ns +23% |

## quat_rotate_vec3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `quat_rotate_vec3` | 63.00 ns | 38.00 ns **-40%** | 29.00 ns **-54%** |

## m4_mul

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m4_mul` | 132.0 ns | 119.0 ns | 102.0 ns **-23%** |

## m4_inverse

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m4_inverse` | 259.0 ns | 246.0 ns | 112.0 ns **-57%** |

## m4_transform_point

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m4_transform_point` | 122.0 ns | 93.00 ns **-24%** | 86.00 ns **-30%** |

## t3d_compose

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `t3d_compose` | 217.0 ns | 147.0 ns **-32%** | 144.0 ns **-34%** |

## jet_sphere

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `jet_sphere` | 271.0 ns | 192.0 ns **-29%** | 168.0 ns **-38%** |

## jet_plane

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `jet_plane` | 173.0 ns | 100.0 ns **-42%** | 46.00 ns **-73%** |

## jet_triangle

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `jet_triangle` | 772.0 ns | 471.0 ns **-39%** | 319.0 ns **-59%** |

## jet_aabb

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `jet_aabb` | 291.0 ns | 180.0 ns **-38%** | 125.0 ns **-57%** |

## jet_obb

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `jet_obb` | 819.0 ns | 539.0 ns **-34%** | 343.0 ns **-58%** |

## jet_capsule

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `jet_capsule` | 991.0 ns | 690.0 ns **-30%** | 565.0 ns **-43%** |

## grad_fwd_16

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `grad_fwd_16` | 58180.0 ns | 43644.0 ns **-25%** | 44452.0 ns **-24%** |

## grad_rev_16

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `grad_rev_16` | 5856.0 ns | 4498.0 ns **-23%** | 4977.0 ns **-15%** |

## ray_obb

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_obb` | 443.0 ns | 282.0 ns **-36%** | 137.0 ns **-69%** |

## ray_aabb_diag

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_aabb_diag` | 115.0 ns | 63.00 ns **-45%** | 38.00 ns **-67%** |

## ray_capsule_diag

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_capsule_diag` | 740.0 ns | 509.0 ns **-31%** | 386.0 ns **-48%** |

## ray_capsule

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_capsule` | 535.0 ns | 376.0 ns **-30%** | 255.0 ns **-52%** |

## ray_sphere

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_sphere` | 90.00 ns | 58.00 ns **-36%** | 49.00 ns **-46%** |

## ray_aabb

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_aabb` | 93.00 ns | 42.00 ns **-55%** | 30.00 ns **-68%** |

## ray_triangle

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_triangle` | 246.0 ns | 141.0 ns **-43%** | 55.00 ns **-78%** |

## srgb_to_linear

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `srgb_to_linear` | 82.00 ns | 96.00 ns +17% | 102.0 ns +24% |

## tonemap_reinhard

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `tonemap_reinhard` | 30.00 ns | 22.00 ns **-27%** | 16.00 ns **-47%** |

## calc_derivative

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `calc_derivative` | 94.00 ns | 91.00 ns | 53.00 ns **-44%** |

## calc_integral_simpson

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `calc_integral_simpson` | 5164.0 ns | 4830.0 ns | 2964.0 ns **-43%** |

## num_gcd

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_gcd` | 25.00 ns | 25.00 ns | 15.00 ns **-40%** |

## num_is_prime

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_is_prime` | 19829.0 ns | 19712.0 ns | 1314.0 ns **-93%** |

## cx_mul

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cx_mul` | 35.00 ns | 23.00 ns **-34%** | 17.00 ns **-51%** |

## ease_in_out

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ease_in_out` | 7.00 ns | 6.00 ns **-14%** | 4.00 ns **-43%** |

## perlin_2d

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `perlin_2d` | 79.00 ns | 75.00 ns | 46.00 ns **-42%** |

## convex_hull_2d_2k

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `convex_hull_2d_2k` | 1909.0 µs | 1646.0 µs **-14%** | 1251.0 µs **-34%** |

## halfedge_2k_tris

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `halfedge_2k_tris` | 827300.0 ns | 719974.0 ns **-13%** | 592807.0 ns **-28%** |

## bvh_degenerate_4k

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bvh_degenerate_4k` | 3304.0 µs | 2366.0 µs **-28%** | 1304.0 µs **-61%** |

## bvh_query_ray_200x4k

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bvh_query_ray_200x4k` | 1769.0 µs | 1084.0 µs **-39%** | 590622.0 ns **-67%** |

## kdtree_build_4k

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `kdtree_build_4k` | 2371.0 µs | 2393.0 µs | 1693.0 µs **-29%** |

## kdtree_build_octave_512

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `kdtree_build_octave_512` | 548166.0 ns | 533836.0 ns | 355263.0 ns **-35%** |

## einsum_matmul_2x2

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `einsum_matmul_2x2` † | 1102.0 ns | 965.0 ns | 694.0 ns **-37%** |

† `einsum_matmul_2x2` moves 1,004-1,165 ns over code layouts of one source (review INS6 F2): a step under 16% is not marked here, and is not evidence on its own.

## einsum_trace_2x2

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `einsum_trace_2x2` | 463.0 ns | 424.0 ns | 305.0 ns **-34%** |

## kdtree_radius_4k

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `kdtree_radius_4k` | 1035.0 ns | 669.0 ns **-35%** | 238.0 ns **-77%** |

## delaunay_2d_400

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `delaunay_2d_400` | 1583.0 µs | 1384.0 µs **-13%** | 1102.0 µs **-30%** |

## delaunay_2d_circle_150

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `delaunay_2d_circle_150` | 383609.0 ns | 361407.0 ns | 420052.0 ns |

## triangulate_600gon

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `triangulate_600gon` | 1616.0 µs | 1544.0 µs | 1224.0 µs **-24%** |

## triangulate_comb_600

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `triangulate_comb_600` | 5737.0 µs | 5238.0 µs | 1712.0 µs **-70%** |

## triangulate_hex_6

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `triangulate_hex_6` | 1463.0 ns | 1180.0 ns **-19%** | 813.0 ns **-44%** |

## svd_golub_kahan_12

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `svd_golub_kahan_12` | 158752.0 ns | 118022.0 ns **-26%** | 93410.0 ns **-41%** |

## eigen_qr_12

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_qr_12` | 119270.0 ns | 87540.0 ns **-27%** | 66144.0 ns **-45%** |

## gjk_epa_3d_cyl_box

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_epa_3d_cyl_box` | 109327.0 ns | 81676.0 ns **-25%** | 72800.0 ns **-33%** |

## mpr_penetration_boxes

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `mpr_penetration_boxes` | 17377.0 ns | 12734.0 ns **-27%** | 10084.0 ns **-42%** |

## gjk_epa_boxes

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_epa_boxes` | 17450.0 ns | 13088.0 ns **-25%** | 10459.0 ns **-40%** |

## gjk_epa_spheres

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_epa_spheres` | 536604.0 ns | 408757.0 ns **-24%** | 272409.0 ns **-49%** |

## gjk_epa_sphere_box

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_epa_sphere_box` | 111531.0 ns | 79614.0 ns **-29%** | 63246.0 ns **-43%** |

## gjk_intersect_box_miss

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_intersect_box_miss` | 659.0 ns | 457.0 ns **-31%** | 533.0 ns **-19%** |

## gjk_intersect_sph_miss

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_intersect_sph_miss` | 905.0 ns | 661.0 ns **-27%** | 760.0 ns **-16%** |

## gjk_intersect_box_hit

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_intersect_box_hit` | 1608.0 ns | 998.0 ns **-38%** | 1428.0 ns **-11%** |

## gjk_intersect_tangent

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_intersect_tangent` | 1840.0 ns | 1148.0 ns **-38%** | 1653.0 ns **-10%** |

## mpr_intersect_box_miss

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `mpr_intersect_box_miss` | 1372.0 ns | 959.0 ns **-30%** | 530.0 ns **-61%** |

## mpr_intersect_box_hit

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `mpr_intersect_box_hit` | 4898.0 ns | 3401.0 ns **-31%** | 1375.0 ns **-72%** |

## mpr_intersect_tangent

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `mpr_intersect_tangent` | 4997.0 ns | 3520.0 ns **-30%** | 1672.0 ns **-67%** |

## bvh_scatter_4k

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bvh_scatter_4k` | 5806.0 µs | 4681.0 µs **-19%** | 3498.0 µs **-40%** |

## spatial_hash_query_2k

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `spatial_hash_query_2k` | 428040.0 ns | 407888.0 ns | 345116.0 ns **-19%** |

## num_dct_1024

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_dct_1024` | 293904.0 ns | 275070.0 ns | 232007.0 ns **-21%** |

## num_dst_1024

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_dst_1024` | 6615.0 µs | 6516.0 µs | 4726.0 µs **-29%** |

## num_dct_1023

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_dct_1023` | 1565.0 µs | 1568.0 µs | 1217.0 µs **-22%** |

## num_dst_1023

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_dst_1023` | 448728.0 ns | 437633.0 ns | 311654.0 ns **-31%** |

## jac_rev_shared_256

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `jac_rev_shared_256` | — | 1105.0 µs | 1119.0 µs |

## jac_rev_pertape_256

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `jac_rev_pertape_256` | — | 178560.0 ns | 162280.0 ns |

## cga_first_product_cold

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cga_first_product_cold` | — | 202546.0 ns | 174824.0 ns |

## cga_point_product

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cga_point_product` | — | 1219.0 ns | 640.0 ns |

## cga_norm_sq_k5

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cga_norm_sq_k5` | — | 1287.0 ns | 232.0 ns |

## cga_norm_sq_k32

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cga_norm_sq_k32` | — | 27390.0 ns | 333.0 ns |

## vec3_lerp

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `vec3_lerp` | — | — | 17.00 ns |

## vec2_lerp

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `vec2_lerp` | — | — | 14.00 ns |

## m3_mul

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m3_mul` | — | — | 69.00 ns |

## m3_inverse

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m3_inverse` | — | — | 58.00 ns |

## m3_mul_vec3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m3_mul_vec3` | — | — | 39.00 ns |

## ivl_mul

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ivl_mul` | — | — | 122.0 ns |

## ivl_sin

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ivl_sin` | — | — | 181.0 ns |

## ivl_width

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ivl_width` | — | — | 9.00 ns |

## calc_adaptive_simpson

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `calc_adaptive_simpson` | — | — | 5750.0 ns |

## calc_bspline_cubic_8

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `calc_bspline_cubic_8` | — | — | 271.0 ns |

## calc_nurbs_cubic_8

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `calc_nurbs_cubic_8` | — | — | 397.0 ns |

## calc_hessian_4

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `calc_hessian_4` | — | — | 1607.0 ns |

## perlin_3d

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `perlin_3d` | — | — | 115.0 ns |

## christoffel_symbols_4d

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `christoffel_symbols_4d` | — | — | 4429.0 ns |

## riemann_tensor_4d

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `riemann_tensor_4d` | — | — | 22271.0 ns |

## geodesic_rk4_4d_100

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `geodesic_rk4_4d_100` | — | — | 154946.0 ns |

## su2_exp

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `su2_exp` | — | — | 130.0 ns |

## su2_log

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `su2_log` | — | — | 130.0 ns |

## lorentz_boost

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `lorentz_boost` | — | — | 169.0 ns |

## so3_exp

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `so3_exp` | — | — | 182.0 ns |

## so3_log

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `so3_log` | — | — | 154.0 ns |

## se3_exp

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `se3_exp` | — | — | 631.0 ns |

## se3_log

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `se3_log` | — | — | 607.0 ns |

## simplex_2d

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `simplex_2d` | — | — | 50.00 ns |

## simplex_3d

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `simplex_3d` | — | — | 89.00 ns |

## ode_dopri45_step

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ode_dopri45_step` | — | — | 139.0 ns |

## ode_dopri45_trajectory

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ode_dopri45_trajectory` | — | — | 19430.0 ns |

## ode_bdf2_step

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ode_bdf2_step` | — | — | 2815.0 ns |

## ode_yoshida4_step

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ode_yoshida4_step` | — | — | 42.00 ns |

## opt_lbfgs_rosenbrock

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `opt_lbfgs_rosenbrock` | — | — | 20239.0 ns |

## opt_bfgs_rosenbrock

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `opt_bfgs_rosenbrock` | — | — | 10859.0 ns |

## opt_lm_expfit_32

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `opt_lm_expfit_32` | — | — | 9251.0 ns |

## expr_eval

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `expr_eval` | — | — | 381.0 ns |

## expr_diff_simplify

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `expr_diff_simplify` | — | — | 741.0 ns |

## sym_integrate

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sym_integrate` | — | — | 265.0 ns |

## sym_rewrite_default

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sym_rewrite_default` | — | — | 1790.0 ns |

## csr_spmv_256

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `csr_spmv_256` | — | — | 2806.0 ns |

## solve_gmres_64

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `solve_gmres_64` | — | — | 61961.0 ns |

## solve_bicgstab_64

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `solve_bicgstab_64` | — | — | 22985.0 ns |

## eigen_symmetric_12

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_symmetric_12` | — | — | 98026.0 ns |

## f64_fmod

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `f64_fmod` | — | — | 11.00 ns |

## f64_fmod_gap2097

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `f64_fmod_gap2097` | — | — | 547.0 ns |

## num_is_prime_2e63

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_is_prime_2e63` | — | — | 297624.0 ns |

## num_pollard_rho_2e63

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_pollard_rho_2e63` | — | — | 60656.0 µs |

## num_crt_2e63

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_crt_2e63` | — | — | 740.0 ns |

## num_modinv_2e63

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_modinv_2e63` | — | — | 22.00 ns |

## num_divisor_sigma_720720

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_divisor_sigma_720720` | — | — | 161.0 ns |

## num_divisor_sigma0_2e63

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_divisor_sigma0_2e63` | — | — | 295455.0 ns |

## dual_pow_x3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `dual_pow_x3` | — | — | 116.0 ns |

## hvec3_angle

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `hvec3_angle` | — | — | 367.0 ns |

## perlin_2d_2e63

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `perlin_2d_2e63` | — | — | 46.00 ns |

## delaunay_2d_mixed_100

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `delaunay_2d_mixed_100` | — | — | 671260.0 ns |

## bvh_query_ray_oblique_200x4k

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bvh_query_ray_oblique_200x4k` | — | — | 461802.0 ns |

## cga_blade_inverse_sphere

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cga_blade_inverse_sphere` | — | — | 655.0 ns |

## cga_blade_inverse_tiny

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cga_blade_inverse_tiny` | — | — | 679.0 ns |

## eigen_power_3x3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_power_3x3` | — | — | 3542.0 ns |

## eigen_power_12x12

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_power_12x12` | — | — | 10685.0 ns |

## eigen_power_2x2_wide

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_power_2x2_wide` | — | — | 487.0 ns |

## mpr_intersect_near_tangent

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `mpr_intersect_near_tangent` | — | — | 8131.0 ns |

## gjk_intersect_near_tangent

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_intersect_near_tangent` | — | — | 8042.0 ns |

## gjk_intersect_box_miss_2e600

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_intersect_box_miss_2e600` | — | — | 654.0 ns |

## gjk_intersect_box_hit_2e600

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_intersect_box_hit_2e600` | — | — | 2685.0 ns |

## gjk_epa_boxes_separated

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_epa_boxes_separated` | — | — | 581.0 ns |

## gjk_epa_spheres_separated

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_epa_spheres_separated` | — | — | 800.0 ns |

## mpr_penetration_boxes_separated

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `mpr_penetration_boxes_separated` | — | — | 1039.0 ns |

## time_of_impact_sph_hit

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `time_of_impact_sph_hit` | — | — | 78635.0 ns |

## time_of_impact_box_miss

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `time_of_impact_box_miss` | — | — | 1701.0 ns |

## calc_integral_gauss5_x2

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `calc_integral_gauss5_x2` | — | — | 29.00 ns |

## calc_integral_trapez_x2_16

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `calc_integral_trapez_x2_16` | — | — | 90.00 ns |

## num_bisection_x2m2

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_bisection_x2m2` | — | — | 319.0 ns |

## ray_sphere_near_surface

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_sphere_near_surface` | — | — | 116.0 ns |

## ray_aabb_face_origin

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_aabb_face_origin` | — | — | 49.00 ns |

## ray_obb_face_origin

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_obb_face_origin` | — | — | 151.0 ns |

## gjk_intersect_sep_capsule_1e14

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_intersect_sep_capsule_1e14` | — | — | 202403.0 ns |

## solve_gmres_64_m4

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `solve_gmres_64_m4` | — | — | 34162.0 ns |

## cga_dense_product

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cga_dense_product` | — | — | 14470.0 ns |

## num_fft_256

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_fft_256` | — | — | 28102.0 ns |

## num_fft_4096

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_fft_4096` | — | — | 657927.0 ns |

## kdtree_nearest_4k

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `kdtree_nearest_4k` | — | — | 1315.0 ns |

## sh_evaluate_l2

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sh_evaluate_l2` | — | — | 29.00 ns |

## lorentz_is_valid

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `lorentz_is_valid` | — | — | 432.0 ns |

## levi_civita_4

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `levi_civita_4` | — | — | 17.00 ns |

## dual_ln

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `dual_ln` | — | — | 58.00 ns |

## dual_sqrt

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `dual_sqrt` | — | — | 16.00 ns |

## dual_abs

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `dual_abs` | — | — | 14.00 ns |

## num_bisection_stall

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_bisection_stall` | — | — | 428.0 ns |

## expr_eval_unbound

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `expr_eval_unbound` | — | — | 421.0 ns |

## num_bisection_wide

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_bisection_wide` | — | — | 7848.0 ns |

## eigen_power_tri5

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_power_tri5` | — | — | 1167.0 ns |

## eigen_power_tiny2

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_power_tiny2` | — | — | 1206.0 ns |

## eigen_power_wide3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_power_wide3` | — | — | 141536.0 ns |

## lyapunov_4x4_k50

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `lyapunov_4x4_k50` | — | — | 65046.0 ns |

## svd_compute_checked_3x3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `svd_compute_checked_3x3` | — | — | 2169.0 ns |

## calc_integral_simpson_x2_16

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `calc_integral_simpson_x2_16` | — | — | 212.0 ns |

## ode_backward_euler_step

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ode_backward_euler_step` | — | — | 739.0 ns |

## fbm_2d_4oct

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `fbm_2d_4oct` | — | — | 201.0 ns |

## opt_cg_quad3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `opt_cg_quad3` | — | — | 922.0 ns |

## opt_lbfgs_quad3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `opt_lbfgs_quad3` | — | — | 4696.0 ns |

## gjk_epa_face_1e9

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_epa_face_1e9` | — | — | 21949.0 ns |

## gjk_intersect_sep_edge_1e12

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_intersect_sep_edge_1e12` | — | — | 106725.0 ns |

## gjk_intersect_cap_1e3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_intersect_cap_1e3` | — | — | 28711.0 ns |

## time_of_impact_box_edge

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `time_of_impact_box_edge` | — | — | 140567.0 ns |

## gjk_epa_small_edge_1e14

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_epa_small_edge_1e14` | — | — | 103325.0 ns |

## gjk_intersect_small_edge_1e11

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_intersect_small_edge_1e11` | — | — | 28671.0 ns |

## gjk_intersect_box_ee_1e3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_intersect_box_ee_1e3` | — | — | 5326.0 ns |

## mpr_intersect_band_1e6

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `mpr_intersect_band_1e6` | — | — | 7554.0 ns |

## ray_capsule_far_axis

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_capsule_far_axis` | — | — | 1449.0 ns |

## ray_capsule_near_barrel

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_capsule_near_barrel` | — | — | 985.0 ns |

## ray_capsule_thin_2e168

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_capsule_thin_2e168` | — | — | 1542.0 ns |

## ray_capsule_half_infinite

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_capsule_half_infinite` | — | — | 190.0 ns |

## barycentric_colinear

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `barycentric_colinear` | — | — | 1165.0 ns |

## barycentric_thin

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `barycentric_thin` | — | — | 2528.0 ns |

## m3_normal_matrix_cof

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m3_normal_matrix_cof` | — | — | 68.00 ns |

## m3_inverse_near_singular

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m3_inverse_near_singular` | — | — | 149.0 ns |

## m4_inverse_singular_rank3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m4_inverse_singular_rank3` | — | — | 1629.0 ns |

## m4_inverse_near_singular

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m4_inverse_near_singular` | — | — | 352.0 ns |

## m4_transform_point_w0

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m4_transform_point_w0` | — | — | 94.00 ns |

## quat_rotate_vec3_q1000

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `quat_rotate_vec3_q1000` | — | — | 61.00 ns |

## quat_inverse_checked

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `quat_inverse_checked` | — | — | 29.00 ns |

## quat_normalize_checked

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `quat_normalize_checked` | — | — | 29.00 ns |

## inverse_lerp_checked

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `inverse_lerp_checked` | — | — | 7.00 ns |

## world_to_screen_checked

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `world_to_screen_checked` | — | — | 93.00 ns |

## m4_inverse_view_projection

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m4_inverse_view_projection` | — | — | 353.0 ns |

## m4_inverse_exact

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m4_inverse_exact` | — | — | 9498.0 ns |

## m4_transform_point_exact_w

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m4_transform_point_exact_w` | — | — | 832.0 ns |

## ray_capsule_thin_far_miss

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_capsule_thin_far_miss` | — | — | 162.0 ns |

## ray_capsule_thin_2e600

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_capsule_thin_2e600` | — | — | 11099.0 ns |

## ray_sphere_c_one_bit

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_sphere_c_one_bit` | — | — | 116.0 ns |

## ray_capsule_seam_graze

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_capsule_seam_graze` | — | — | 23299.0 ns |

## jet_capsule_half_infinite

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `jet_capsule_half_infinite` | — | — | 466.0 ns |

## ray_sphere_graze_close

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_sphere_graze_close` | — | — | 333.0 ns |

## quat_slerp_near

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `quat_slerp_near` | — | — | 334.0 ns |

## vec3_lerp_wide

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `vec3_lerp_wide` | — | — | 38.00 ns |

## m3_normal_matrix_cof_near_rank1

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m3_normal_matrix_cof_near_rank1` | — | — | 789.0 ns |

## m3_normal_matrix_cof_rows

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m3_normal_matrix_cof_rows` | — | — | 85.00 ns |

## cubic_bezier_ease_css

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cubic_bezier_ease_css` | — | — | 142.0 ns |

## cubic_bezier_ease_flat

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cubic_bezier_ease_flat` | — | — | 89.00 ns |

## num_newton_lin

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_newton_lin` | — | — | 24.00 ns |

## calc_gradient_4

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `calc_gradient_4` | — | — | 115.0 ns |

## calc_hermite_tcb_8

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `calc_hermite_tcb_8` | — | — | 69.00 ns |

## opt_lm_rosenbrock_ls

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `opt_lm_rosenbrock_ls` | — | — | 10990.0 ns |

## simplex_fbm_2d_4oct

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `simplex_fbm_2d_4oct` | — | — | 237.0 ns |

## f64_approx_eq

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `f64_approx_eq` | — | — | 5.00 ns |

## num_factorize_84

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_factorize_84` | — | — | 116.0 ns |

## mpr_penetration_corner_tiny

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `mpr_penetration_corner_tiny` | — | — | 119380.0 ns |

## cga_norm_motor_2e536

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cga_norm_motor_2e536` | — | — | 524.0 ns |

## cga_norm_k32

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cga_norm_k32` | — | — | 609.0 ns |

## sdf_capsule_unit

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sdf_capsule_unit` | — | — | 119.0 ns |

## sdf_capsule_2e512

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sdf_capsule_2e512` | — | — | 128.0 ns |

## time_of_impact_cap_1e3_t0

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `time_of_impact_cap_1e3_t0` | — | — | 148298.0 ns |

## ray_triangle_scaled_tiny

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_triangle_scaled_tiny` | — | — | 258.0 ns |

## ray_triangle_exact

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_triangle_exact` | — | — | 1044.0 ns |

## ray_plane_subnormal

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_plane_subnormal` | — | — | 142.0 ns |

## jet_capsule_scaled_tiny

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `jet_capsule_scaled_tiny` | — | — | 669.0 ns |

## jet_sphere_subnormal

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `jet_sphere_subnormal` | — | — | 456.0 ns |

## segment_closest_tiny

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `segment_closest_tiny` | — | — | 117.0 ns |

## sphere_sphere_tiny

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sphere_sphere_tiny` | — | — | 70.00 ns |

## eigen_power_tri30_cert

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_power_tri30_cert` | — | — | 280990.0 ns |

## eigen_symmetric_30

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_symmetric_30` | — | — | 1804.0 µs |

## matrix_condition_number_8

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `matrix_condition_number_8` | — | — | 10477.0 ns |

## cmat_inverse_6

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cmat_inverse_6` | — | — | 8765.0 ns |

## solve_pgs_frame3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `solve_pgs_frame3` | — | — | 1282.0 ns |

## b41_sectional_curvature_4d

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41_sectional_curvature_4d` | — | — | 3595.0 ns |

## b41_so3_log_near_pi

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41_so3_log_near_pi` | — | — | 176.0 ns |

## b41_se3_exp_theta39

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41_se3_exp_theta39` | — | — | 361.0 ns |

## b41_minkowski_interval

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41_minkowski_interval` | — | — | 37.00 ns |

## b41_minkowski_interval_plain

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41_minkowski_interval_plain` | — | — | 9.00 ns |

## b41_spatial_hash_radius

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41_spatial_hash_radius` | — | — | 2944.0 ns |

## b41_linearize_depth

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41_linearize_depth` | — | — | 6.00 ns |

## b41_unpremultiply_alpha

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41_unpremultiply_alpha` | — | — | 15.00 ns |

## cx_div

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cx_div` | — | — | 20.00 ns |

## cx_div_wide

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cx_div_wide` | — | — | 35.00 ns |

## dual_div

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `dual_div` | — | — | 17.00 ns |

## ad_div_grad

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ad_div_grad` | — | — | 107.0 ns |

## expr_to_str

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `expr_to_str` | — | — | 901.0 ns |

## sym_to_latex

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sym_to_latex` | — | — | 732.0 ns |

## expr_eval_deep1000

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `expr_eval_deep1000` | — | — | 15998.0 ns |

## m3_normal_matrix_cof_r1sr2

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m3_normal_matrix_cof_r1sr2` | — | — | 227.0 ns |

## m3_normal_matrix_cof_exact

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m3_normal_matrix_cof_exact` | — | — | 2158.0 ns |

## triangulate_square_1e9

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `triangulate_square_1e9` | — | — | 449.0 ns |

## triangulate_square_2e600

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `triangulate_square_2e600` | — | — | 2580.0 ns |

## delaunay_2d_square_edge

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `delaunay_2d_square_edge` | — | — | 7118.0 ns |

## sequential_impulse_64x8_mixed

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sequential_impulse_64x8_mixed` | — | — | 7209.0 ns |

## sequential_impulse_16x4_overflow

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sequential_impulse_16x4_overflow` | — | — | 10531.0 ns |

## ray_triangle_exact_edge

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_triangle_exact_edge` | — | — | 604.0 ns |

## ray_triangle_exact_dense

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_triangle_exact_dense` | — | — | 2254.0 ns |

## triangle_unit_normal

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `triangle_unit_normal` | — | — | 132.0 ns |

## triangle_unit_normal_flush

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `triangle_unit_normal_flush` | — | — | 310.0 ns |

## b41l2_minkowski_gauss

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41l2_minkowski_gauss` | — | — | 10.00 ns |

## b41l2_minkowski_photon

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41l2_minkowski_photon` | — | — | 80.00 ns |

## b41l2_minkowski_lightlike

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41l2_minkowski_lightlike` | — | — | 46.00 ns |

## b41l2_reinhard_extended

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41l2_reinhard_extended` | — | — | 28.00 ns |

## b41l2_levi_civita_3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41l2_levi_civita_3` | — | — | 6.00 ns |

## b41l2_spatial_hash_insert

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41l2_spatial_hash_insert` | — | — | 65.00 ns |

## b41l2_quadtree_insert

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41l2_quadtree_insert` | — | — | 223.0 ns |

## b41l2_octree_insert

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41l2_octree_insert` | — | — | 227.0 ns |

## cond_singular_dup30

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cond_singular_dup30` | — | — | 78785.0 ns |

## cond_singular_rank1_30

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cond_singular_rank1_30` | — | — | 57683.0 ns |

## cond_singular_wide30

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cond_singular_wide30` | — | — | 78765.0 ns |

## cmat_inverse_singular10

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cmat_inverse_singular10` | — | — | 323551.0 ns |

## eigen_power_blocks4

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_power_blocks4` | — | — | 1569.0 ns |

## eigen_power_2x2_cancel90

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_power_2x2_cancel90` | — | — | 1177.0 ns |

## co3_cga_norm_point

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co3_cga_norm_point` | — | — | 175.0 ns |

## co3_cga_inverse_sphere

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co3_cga_inverse_sphere` | — | — | 655.0 ns |

## co3_cga_project_sphere

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co3_cga_project_sphere` | — | — | 1550.0 ns |

## co3_gjk_epa_cyl_side

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co3_gjk_epa_cyl_side` | — | — | 54445.0 ns |

## co3_gjk_epa_deep_corner

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co3_gjk_epa_deep_corner` | — | — | 356346.0 ns |

## co3_toi_corner_1e6

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co3_toi_corner_1e6` | — | — | 25246.0 ns |

## co3_gjk_intersect_band_pair

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co3_gjk_intersect_band_pair` | — | — | 45054.0 ns |

## sym_rewrite_lin64

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sym_rewrite_lin64` | — | — | 2215.0 µs |

## m3_normal_matrix_cof_wide

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m3_normal_matrix_cof_wide` | — | — | 400.0 ns |

## m3_normal_matrix_cof_wide_ovf

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m3_normal_matrix_cof_wide_ovf` | — | — | 426.0 ns |

## sequential_impulse_16x4

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sequential_impulse_16x4` | — | — | 961.0 ns |

## sequential_impulse_16x1

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sequential_impulse_16x1` | — | — | 283.0 ns |

## sequential_impulse_16x4_subnormal_cone

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sequential_impulse_16x4_subnormal_cone` | — | — | 9562.0 ns |

## sequential_impulse_16x4_underflow_cone

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sequential_impulse_16x4_underflow_cone` | — | — | 7965.0 ns |

## triangle_unit_normal_certified

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `triangle_unit_normal_certified` | — | — | 131.0 ns |

## triangle_unit_normal_declined

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `triangle_unit_normal_declined` | — | — | 553.0 ns |

## barycentric_colinear_far

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `barycentric_colinear_far` | — | — | 1711.0 ns |

## barycentric_sliver

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `barycentric_sliver` | — | — | 2231.0 ns |

## ray_plane_small_cancel

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_plane_small_cancel` | — | — | 380.0 ns |

## co5_gjk_epa_cyl_cap_deep

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co5_gjk_epa_cyl_cap_deep` | — | — | 26915.0 ns |

## co5_gjk_epa_spheres_deep

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co5_gjk_epa_spheres_deep` | — | — | 329253.0 ns |

## co5_cga_norm_point_frac

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co5_cga_norm_point_frac` | — | — | 243.0 ns |

## co5_cga_norm_culprit

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co5_cga_norm_culprit` | — | — | 665.0 ns |

## co5_sdf_capsule_near40

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co5_sdf_capsule_near40` | — | — | 588.0 ns |

## co5_sdf_capsule_near56

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co5_sdf_capsule_near56` | — | — | 762.0 ns |

## co5_sdf_capsule_thin

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co5_sdf_capsule_thin` | — | — | 539.0 ns |

## co6_gjk_epa_cyl_rim

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co6_gjk_epa_cyl_rim` | — | — | 25292.0 ns |

## co6_sequential_impulse_top

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co6_sequential_impulse_top` | — | — | 259.0 ns |

## co6_cga_norm_tier

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co6_cga_norm_tier` | — | — | 244.0 ns |

## co6_sdf_capsule_exact

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co6_sdf_capsule_exact` | — | — | 2307.0 ns |

## cx_div_lowrange

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cx_div_lowrange` | — | — | 162.0 ns |

## cx_inv_lowrange

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cx_inv_lowrange` | — | — | 101.0 ns |

## sym_rewrite_deep400

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sym_rewrite_deep400` | — | — | 18927.0 µs |

## sym_rewrite_refuse_1m

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sym_rewrite_refuse_1m` | — | — | 2443.0 µs |

## ad_grad_cancel

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ad_grad_cancel` | — | — | 209.0 ns |

## b41l3_minkowski_level1

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41l3_minkowski_level1` | — | — | 38.00 ns |

## b41l3_minkowski_mix

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41l3_minkowski_mix` | — | — | 17.00 ns |

## b41l3_minkowski_exact

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41l3_minkowski_exact` | — | — | 280.0 ns |

## b41l3_minkowski_far

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41l3_minkowski_far` | — | — | 218.0 ns |

## b41l3_kdtree_nearest_2e600

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b41l3_kdtree_nearest_2e600` | — | — | 1090.0 ns |

## cubic_bezier_ease_easein_1m2^-53

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cubic_bezier_ease_easein_1m2^-53` | — | — | 64.00 ns |

## cubic_bezier_ease_one_near1

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cubic_bezier_ease_one_near1` | — | — | 75.00 ns |

## cubic_bezier_ease_flat_half-18ulp

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cubic_bezier_ease_flat_half-18ulp` | — | — | 85.00 ns |

## cubic_bezier_ease_easeout_1e-13

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cubic_bezier_ease_easeout_1e-13` | — | — | 73.00 ns |

## calc_nurbs_cubic_8_far

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `calc_nurbs_cubic_8_far` | — | — | 588.0 ns |

## calc_nurbs_d1_wide_gauge

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `calc_nurbs_d1_wide_gauge` | — | — | 241.0 ns |

## ode_bdf2_continuation_exp

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ode_bdf2_continuation_exp` | — | — | 7096.0 ns |

## ode_backward_euler_fail_mn3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ode_backward_euler_fail_mn3` | — | — | 766.0 ns |

## opt_bfgs_extros10_f2^-35

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `opt_bfgs_extros10_f2^-35` | — | — | 73398.0 ns |

## opt_lbfgs_quad6_x2^-27.5

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `opt_lbfgs_quad6_x2^-27.5` | — | — | 287164.0 ns |

## barycentric_ordinary

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `barycentric_ordinary` | — | — | 157.0 ns |

## barycentric_offplane

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `barycentric_offplane` | — | — | 193.0 ns |

## barycentric_declined

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `barycentric_declined` | — | — | 2954.0 ns |

## ray_plane_small_fast

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_plane_small_fast` | — | — | 146.0 ns |

## vec3_mul

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `vec3_mul` | — | — | 13.00 ns |

## vec4_add

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `vec4_add` | — | — | 13.00 ns |

## vec4_sub

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `vec4_sub` | — | — | 13.00 ns |

## vec4_scale

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `vec4_scale` | — | — | 13.00 ns |

## quat_dot

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `quat_dot` | — | — | 5.00 ns |

## m3_normal_matrix_cof_wide_lossy

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m3_normal_matrix_cof_wide_lossy` | — | — | 593.0 ns |

## ray_capsule_far_thin_exact

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_capsule_far_thin_exact` | — | — | 5341.0 ns |

## ray_capsule_far_certified

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_capsule_far_certified` | — | — | 5062.0 ns |

## ray_sphere_graze_comp

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_sphere_graze_comp` | — | — | 403.0 ns |

## ray_capsule_seam_exact

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_capsule_seam_exact` | — | — | 5673.0 ns |

## ray_capsule_thin_tangent

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_capsule_thin_tangent` | — | — | 4325.0 ns |

## cond_singular_gram30

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cond_singular_gram30` | — | — | 318373.0 ns |

## cond_singular_lap10

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cond_singular_lap10` | — | — | 11364.0 ns |

## cond_singular_unlucky6

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cond_singular_unlucky6` | — | — | 14014.0 ns |

## eigen_power_2x2_ordinary

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_power_2x2_ordinary` | — | — | 476.0 ns |

## eigen_power_2x2_fullrange

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_power_2x2_fullrange` | — | — | 490.0 ns |

## eigen_power_2x2_tie

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_power_2x2_tie` | — | — | 1266.0 ns |

## eigen_power_n1_block

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_power_n1_block` | — | — | 2981.0 ns |

## eigen_power_tri60_cert

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `eigen_power_tri60_cert` | — | — | 1198.0 µs |

## inertia_sphere_unit

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `inertia_sphere_unit` | — | — | 41.00 ns |

## inertia_sphere_wide

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `inertia_sphere_wide` | — | — | 63.00 ns |

## inertia_box_unit

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `inertia_box_unit` | — | — | 52.00 ns |

## inertia_box_wide

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `inertia_box_wide` | — | — | 194.0 ns |

## ray_capsule_near_parallel

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_capsule_near_parallel` | — | — | 564.0 ns |

## ray_capsule_dd_refused

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_capsule_dd_refused` | — | — | 4632.0 ns |

## ray_sphere_k_bound

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `ray_sphere_k_bound` | — | — | 1921.0 ns |

## opt_bfgs_backoff_2^46

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `opt_bfgs_backoff_2^46` | — | — | 3441.0 ns |

## cubic_bezier_ease_ext_slope_overflow

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cubic_bezier_ease_ext_slope_overflow` | — | — | 31.00 ns |

## co7_gjk_epa_cyl_tilted

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co7_gjk_epa_cyl_tilted` | — | — | 56066.0 ns |

## co7_gjk_epa_cyl_rim_1e11

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co7_gjk_epa_cyl_rim_1e11` | — | — | 691484.0 ns |

## co7_sequential_impulse_fv

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co7_sequential_impulse_fv` | — | — | 183.0 ns |

## cond_singular_block30

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cond_singular_block30` | — | — | 380551.0 ns |

## cond_singular_chain30

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cond_singular_chain30` | — | — | 315343.0 ns |

## cx_div_zero_num

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cx_div_zero_num` | — | — | 25.00 ns |

## cx_div_self

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cx_div_self` | — | — | 25.00 ns |

## cx_div_real_quot

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `cx_div_real_quot` | — | — | 24.00 ns |

## dual_div_far

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `dual_div_far` | — | — | 64.00 ns |

## sym_rewrite_noop_dag16

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sym_rewrite_noop_dag16` | — | — | 1279.0 µs |

## sym_rewrite_noop_dag60

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sym_rewrite_noop_dag60` | — | — | 10155.0 µs |

## co8_gjk_epa_ball_in_rim

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co8_gjk_epa_ball_in_rim` | — | — | 716730.0 ns |

## co8_gjk_epa_ball_past_rim

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `co8_gjk_epa_ball_past_rim` | — | — | 226780.0 ns |

## vec3_add_x64

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `vec3_add_x64` | — | — | 715.0 ns |

## vec3_add_x64_scoped

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `vec3_add_x64_scoped` | — | — | 1288.0 ns |

## vec3_add_into_x64

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `vec3_add_into_x64` | — | — | 309.0 ns |

## quat_rotate_vec3_into_x64

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `quat_rotate_vec3_into_x64` | — | — | 1386.0 ns |

## quat_rotate_vec3_x64

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `quat_rotate_vec3_x64` | — | — | 1733.0 ns |

## m3_mul_vec3_into_x64

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m3_mul_vec3_into_x64` | — | — | 563.0 ns |

## m4_mul_into_x16

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `m4_mul_into_x16` | — | — | 1763.0 ns |

## gjk_epa_spheres_scoped

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `gjk_epa_spheres_scoped` | — | — | 303962.0 ns |

## num_dst_14

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_dst_14` | — | — | 1581.0 ns |

## num_dst_into_14

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_dst_into_14` | — | — | 419.0 ns |

## num_dst_62

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_dst_62` | — | — | 118331.0 ns |

## num_dst_into_62

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_dst_into_62` | — | — | 20979.0 ns |

## num_dst_into_1023

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_dst_into_1023` | — | — | 96419.0 ns |

## num_cg_poisson_16x16

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `num_cg_poisson_16x16` | — | — | 244824.0 ns |

## spatial_hash_query_cell_into_2k

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `spatial_hash_query_cell_into_2k` | — | — | 233384.0 ns |

## spatial_hash_radius_scan_200

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `spatial_hash_radius_scan_200` | — | — | 11297.0 ns |

## spatial_hash_radius_into_scan_200

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `spatial_hash_radius_into_scan_200` | — | — | 11355.0 ns |

## b35L1_ray_plane_ordinary

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L1_ray_plane_ordinary` | — | — | 15.00 ns |

## b35L1_ray_plane_cancel

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L1_ray_plane_cancel` | — | — | 266.0 ns |

## b35L1_jet_plane_cancel

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L1_jet_plane_cancel` | — | — | 571.0 ns |

## b35L1_triangle_normal

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L1_triangle_normal` | — | — | 131.0 ns |

## b35L1_triangle_normal_exact

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L1_triangle_normal_exact` | — | — | 306.0 ns |

## b35L1_triangle_area

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L1_triangle_area` | — | — | 133.0 ns |

## b35L1_unit_normal_checked

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L1_unit_normal_checked` | — | — | 155.0 ns |

## b35L1_ray_aabb_far_exit

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L1_ray_aabb_far_exit` | — | — | 161.0 ns |

## b35L1_ray_capsule_far

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L1_ray_capsule_far` | — | — | 7937.0 ns |

## b35L1_ray_sphere_bigd

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L1_ray_sphere_bigd` | — | — | 635.0 ns |

## b35L2_kd_nearest_2e600

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L2_kd_nearest_2e600` | — | — | 948.0 ns |

## b35L2_kd_nearest_unit512

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L2_kd_nearest_unit512` | — | — | 556.0 ns |

## b35L2_kd_radius_2e600

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L2_kd_radius_2e600` | — | — | 6974.0 ns |

## b35L2_kd_radius_nan_4k

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L2_kd_radius_nan_4k` | — | — | 35.00 ns |

## b35L2_gjk_checked

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L2_gjk_checked` | — | — | 1791.0 ns |

## b35L2_epa_checked

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L2_epa_checked` | — | — | 17123.0 ns |

## b35L2_sdf_smooth_blend

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L2_sdf_smooth_blend` | — | — | 12.00 ns |

## b35L2_sdf_smooth_far

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L2_sdf_smooth_far` | — | — | 8.00 ns |

## b35L2_octree_512

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L2_octree_512` | — | — | 90001.0 ns |

## b35L2_quadtree_512

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L2_quadtree_512` | — | — | 81019.0 ns |

## b35L2_halfedge_grid

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L2_halfedge_grid` | — | — | 568380.0 ns |

## b35L2_he_boundary_64

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L2_he_boundary_64` | — | — | 3167.0 ns |

## b35L3_eigen_power_chain_wide

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L3_eigen_power_chain_wide` | — | — | 767376.0 ns |

## b35L3_eigen_power_chain_refused

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L3_eigen_power_chain_refused` | — | — | 643822.0 ns |

## b35L3_cond_lost_pivot_2x2

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L3_cond_lost_pivot_2x2` | — | — | 3759.0 ns |

## b35L3_cond_lost_pivot_7x7

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L3_cond_lost_pivot_7x7` | — | — | 155606.0 ns |

## b35L3_m3_cof_cliff_above

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L3_m3_cof_cliff_above` | — | — | 1795.0 ns |

## b35L3_m3_cof_cliff_below

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L3_m3_cof_cliff_below` | — | — | 1546.0 ns |

## b35L3_m3_cof_cliff_cancel

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L3_m3_cof_cliff_cancel` | — | — | 6744.0 ns |

## b35L4_simp_diff_chain600

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L4_simp_diff_chain600` | — | — | 5400.0 µs |

## b35L4_simp_diff_chain4k

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L4_simp_diff_chain4k` | — | — | 35300.0 µs |

## b35L4_eval_dbl40

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L4_eval_dbl40` | — | — | 23559.0 µs |

## b35L4_int_lnest5k

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L4_int_lnest5k` | — | — | 20448.0 µs |

## b35L4_int_ln_free

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L4_int_ln_free` | — | — | 245.0 ns |

## b35L4_rewrite_noop_sin600

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L4_rewrite_noop_sin600` | — | — | 5135.0 µs |

## b35L4_match_checked

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L4_match_checked` | — | — | 245.0 ns |

## b35L4_ad_grad_into

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L4_ad_grad_into` | — | — | 247.0 ns |

## b35L5_be_newton_cert

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L5_be_newton_cert` | — | — | 749.0 ns |

## b35L5_be_robertson

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L5_be_robertson` | — | — | 2094.0 ns |

## b35L5_be_near_eq

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L5_be_near_eq` | — | — | 303.0 ns |

## b35L5_cg_flat_tail

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L5_cg_flat_tail` | — | — | 2047.0 ns |

## b35L5_cg_quad_1e5

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L5_cg_quad_1e5` | — | — | 586.0 ns |

## b35L5_mobius_30030

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L5_mobius_30030` | — | — | 61.00 ns |

## b35L6_hvec3_add

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_hvec3_add` | — | — | 12.00 ns |

## b35L6_tonemap_reinhard

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_tonemap_reinhard` | — | — | 16.00 ns |

## b35L6_linearize_depth

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_linearize_depth` | — | — | 6.00 ns |

## b35L6_ev100_avg_luminance

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_ev100_avg_luminance` | — | — | 99.00 ns |

## b35L6_t3d_compose_commuting

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_t3d_compose_commuting` | — | — | 144.0 ns |

## b35L6_t3d_compose_general

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_t3d_compose_general` | — | — | 1087.0 ns |

## b35L6_t2d_compose_commuting

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_t2d_compose_commuting` | — | — | 139.0 ns |

## b35L6_t2d_compose_general

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_t2d_compose_general` | — | — | 428.0 ns |

## b35L6_look_at_checked

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_look_at_checked` | — | — | 685.0 ns |

## b35L6_look_at_near_parallel

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_look_at_near_parallel` | — | — | 692.0 ns |

## b35L6_screen_ray

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_screen_ray` | — | — | 257.0 ns |

## b35L6_screen_ray_inf_far

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_screen_ray_inf_far` | — | — | 1580.0 ns |

## b35L6_world_to_screen_z01

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_world_to_screen_z01` | — | — | 94.00 ns |

## b35L6_tensor_get_checked

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_tensor_get_checked` | — | — | 8.00 ns |

## b35L6_hvec3_angle_checked

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_hvec3_angle_checked` | — | — | 372.0 ns |

## b35L6_axis_angle_unit

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_axis_angle_unit` | — | — | 123.0 ns |

## b35L6_axis_angle_nonunit

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_axis_angle_nonunit` | — | — | 153.0 ns |

## b35L6_slerp_identical

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_slerp_identical` | — | — | 38.00 ns |

## b35L6_screen_ray_far_oor

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L6_screen_ray_far_oor` | — | — | 5624.0 ns |

## b35L7_cx_ln_series

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L7_cx_ln_series` | — | — | 133.0 ns |

## b35L7_cx_ln_band

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L7_cx_ln_band` | — | — | 157.0 ns |

## b35L7_cx_ln_out

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L7_cx_ln_out` | — | — | 143.0 ns |

## b35L7_cx_exp_ovf

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L7_cx_exp_ovf` | — | — | 160.0 ns |

## b35L7_cx_sin_ovf

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L7_cx_sin_ovf` | — | — | 209.0 ns |

## b35L7_cx_mul_x

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L7_cx_mul_x` | — | — | 157.0 ns |

## b35L7_cx_div_pole

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L7_cx_div_pole` | — | — | 24.00 ns |

## b35L7_cx_powf_zero_neg

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L7_cx_powf_zero_neg` | — | — | 32.00 ns |

## b35L7_su2_axis_zero

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b35L7_su2_axis_zero` | — | — | 126.0 ns |

## bw2W1_ray_sphere_r400_tangent

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W1_ray_sphere_r400_tangent` | — | — | 410.0 ns |

## bw2W1_ray_sphere_past_tangent

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W1_ray_sphere_past_tangent` | — | — | 518.0 ns |

## bw2W1_ray_sphere_past_ordinary

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W1_ray_sphere_past_ordinary` | — | — | 191.0 ns |

## bw2W1_ray_sphere_tiny_tangent

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W1_ray_sphere_tiny_tangent` | — | — | 710.0 ns |

## bw2W1_ray_sphere_tiny_miss

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W1_ray_sphere_tiny_miss` | — | — | 533.0 ns |

## bw2W2_cap_band

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W2_cap_band` | — | — | 502.0 ns |

## bw2W2_cap_dperp_q

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W2_cap_dperp_q` | — | — | 575.0 ns |

## bw2W2_cap_long

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W2_cap_long` | — | — | 5456.0 ns |

## bw2W2_cap_axis

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W2_cap_axis` | — | — | 751.0 ns |

## bw2W3_rim_cap_intersect

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W3_rim_cap_intersect` | — | — | 357274.0 ns |

## bw2W3_rim_cap_epa

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W3_rim_cap_epa` | — | — | 338614.0 ns |

## bw2W3_rim_cap_apart

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W3_rim_cap_apart` | — | — | 745199.0 ns |

## bw2W3_par_concentric_epa

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W3_par_concentric_epa` | — | — | 353049.0 ns |

## bw2W3_par_deep_snap

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W3_par_deep_snap` | — | — | 128076.0 ns |

## bw2W4_cond_lost24

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W4_cond_lost24` | — | — | 3963.0 µs |

## bw2W4_cond_lost24_coupled

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W4_cond_lost24_coupled` | — | — | 4301.0 µs |

## bw2W4_cond_lost6_retry

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W4_cond_lost6_retry` | — | — | 137872.0 ns |

## bw2W4_cinv_lost4

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W4_cinv_lost4` | — | — | 240967.0 ns |

## bw2W4_eigen_power_cancel30

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W4_eigen_power_cancel30` | — | — | 53937.0 ns |

## bw2W4_eigen_power_nonnormal24

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W4_eigen_power_nonnormal24` | — | — | 1811.0 µs |

## bw2W4_eigen_power_dd4

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W4_eigen_power_dd4` | — | — | 361051.0 ns |

## bw2W5_be_slope_refuse

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W5_be_slope_refuse` | — | — | 2240.0 ns |

## bw2W5_be_tri_cert

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W5_be_tri_cert` | — | — | 4854.0 ns |

## bw2W5_be_neg_cert

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W5_be_neg_cert` | — | — | 760.0 ns |

## bw2W6_eval_memo_1m

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W6_eval_memo_1m` | — | — | 94516.0 µs |

## bw2W6_simp_memo_1m

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W6_simp_memo_1m` | — | — | 98416.0 µs |

## bw2W6_diff_memo_1m

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W6_diff_memo_1m` | — | — | 150184.0 µs |

## bw2W6_ad_grad_cut

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W6_ad_grad_cut` | — | — | 597.0 ns |

## bw2W6_ad_grad_norm_ss

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W6_ad_grad_norm_ss` | — | — | 63739.0 ns |

## bw2W6_ad_grad_norm_ss1

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W6_ad_grad_norm_ss1` | — | — | 132090.0 ns |

## bw2W6_ad_grad_cut_400

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W6_ad_grad_cut_400` | — | — | 174413.0 ns |

## bw2W6_dual_pow_1_5

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W6_dual_pow_1_5` | — | — | 212.0 ns |

## sectional_curvature_dd_3d

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sectional_curvature_dd_3d` | — | — | 4510.0 ns |

## sectional_curvature_exact_3d

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sectional_curvature_exact_3d` | — | — | 9043.0 ns |

## se3_log_w_negative

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `se3_log_w_negative` | — | — | 617.0 ns |

## sectional_curvature_dd_4d

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sectional_curvature_dd_4d` | — | — | 11146.0 ns |

## sectional_curvature_exact_dense_4d

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `sectional_curvature_exact_dense_4d` | — | — | 54123.0 ns |

## bw2W8_vec2_dot_x64

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W8_vec2_dot_x64` | — | — | 204.0 ns |

## bw2W8_vec3_distance_x64

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W8_vec3_distance_x64` | — | — | 856.0 ns |

## bw2W8_vec3_cross

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W8_vec3_cross` | — | — | 15.00 ns |

## bw2W8_vec3_neg

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W8_vec3_neg` | — | — | 13.00 ns |

## bw2W8_quat_conjugate

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `bw2W8_quat_conjugate` | — | — | 14.00 ns |

## b36_cx_mul_into

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b36_cx_mul_into` | — | — | 10.00 ns |

## b36_cx_div_into

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b36_cx_div_into` | — | — | 14.00 ns |

## b36_cx_scale

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b36_cx_scale` | — | — | 12.00 ns |

## b36_cx_scale_into

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b36_cx_scale_into` | — | — | 5.00 ns |

## b36_rk4_steps_100

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b36_rk4_steps_100` | — | — | 6439.0 ns |

## b36_rk4_loop_100

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b36_rk4_loop_100` | — | — | 2966.0 ns |

## b365_gl16_x8

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b365_gl16_x8` | — | — | 1773.0 ns |

## b365_gl5_x8

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b365_gl5_x8` | — | — | 715.0 ns |

## b365_orient_filter

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b365_orient_filter` | — | — | 19.00 ns |

## b365_orient_expansion

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b365_orient_expansion` | — | — | 359.0 ns |

## b365_orient_integer

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b365_orient_integer` | — | — | 30938.0 ns |

## b365_builders_expansion

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b365_builders_expansion` | — | — | 346.0 ns |

## b366_v2f_dot

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b366_v2f_dot` | — | — | 18.00 ns |

## b366_v2f_dot_f64once

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b366_v2f_dot_f64once` | — | — | 3.00 ns |

## b366_v2f_length

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b366_v2f_length` | — | — | 29.00 ns |

## b366_v2f_distance

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b366_v2f_distance` | — | — | 44.00 ns |

## b366_v2f_distance_f64once

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b366_v2f_distance_f64once` | — | — | 5.00 ns |

## b366_v2f_add

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b366_v2f_add` | — | — | 23.00 ns |

## b366_v3f_dot

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b366_v3f_dot` | — | — | 49.00 ns |

## b366_v3f_dot_cancel

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b366_v3f_dot_cancel` | — | — | 140.0 ns |

## b366_v3f_normalize

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b366_v3f_normalize` | — | — | 57.00 ns |

## b366_v3f_cross

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b366_v3f_cross` | — | — | 45.00 ns |

## b367_v2d_dot

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b367_v2d_dot` | — | — | 80.00 ns |

## b367_v2d_dot_plain

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b367_v2d_dot_plain` | — | — | 3.00 ns |

## b367_v2d_length

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b367_v2d_length` | — | — | 110.0 ns |

## b367_v2d_length_plain

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b367_v2d_length_plain` | — | — | 3.00 ns |

## b367_v2d_distance

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b367_v2d_distance` | — | — | 136.0 ns |

## b367_v3d_dot

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b367_v3d_dot` | — | — | 104.0 ns |

## b367_v3d_dot_cancel

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b367_v3d_dot_cancel` | — | — | 16412.0 ns |

## b367_v3d_length_huge

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b367_v3d_length_huge` | — | — | 61636.0 ns |

## b367_v3d_normalize

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b367_v3d_normalize` | — | — | 220.0 ns |

## b367_v3d_cross

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b367_v3d_cross` | — | — | 244.0 ns |

## b368_qf_mul

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b368_qf_mul` | — | — | 18.00 ns |

## b368_qf_mul_vec3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b368_qf_mul_vec3` | — | — | 21.00 ns |

## b368_qf_slerp

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b368_qf_slerp` | — | — | 403.0 ns |

## b368_qf_from_euler

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b368_qf_from_euler` | — | — | 296.0 ns |

## b368_qf_to_euler

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b368_qf_to_euler` | — | — | 290.0 ns |

## b368_m4f_from_rt

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b368_m4f_from_rt` | — | — | 53.00 ns |

## b368_m4f_mul

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b368_m4f_mul` | — | — | 83.00 ns |

## b368_m4f_tp3

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b368_m4f_tp3` | — | — | 13.00 ns |

## b368_v3f_dot

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b368_v3f_dot` | — | — | 17.00 ns |

## b368_v3f_normalize

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b368_v3f_normalize` | — | — | 43.00 ns |

## b368_qd_mul

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b368_qd_mul` | — | — | 18.00 ns |

## b368_qd_slerp

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b368_qd_slerp` | — | — | 458.0 ns |

## b368_m4d_from_rt

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b368_m4d_from_rt` | — | — | 49.00 ns |

## b368_m4d_mul

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b368_m4d_mul` | — | — | 84.00 ns |

## b37_lsq_40_4

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b37_lsq_40_4` | — | — | 95504.0 ns |

## b37_lsq_ganita_40_4

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b37_lsq_ganita_40_4` | — | — | 7518.0 ns |

## b37_eig_tol0_12

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b37_eig_tol0_12` | — | — | 73753.0 ns |

## b37_eig_tol1e5_12

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b37_eig_tol1e5_12` | — | — | 51570.0 ns |

## b37_eig_symmetric_12

| Benchmark | Baseline (`a09d228`) | Mid (`5bfb8f4`) | Current (`5bc7cee`, 3.6.0 uncommitted) |
|-----------|------|------|------|
| `b37_eig_symmetric_12` | — | — | 98358.0 ns |

---

Generated by `./scripts/bench-history.sh`. History in `bench-history.csv`.
