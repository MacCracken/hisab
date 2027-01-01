# No cell noise in 3D, and no 3D noise that repeats after a chosen number of cells — closed in 3.7.0

**Status:** ✅ **CLOSED in 3.7.0** (2027-01-01). `cell_noise_3d`, `perlin_3d_periodic` and the octave sums `cell_fbm_3d` and `fbm_3d_periodic`, each with a period for each axis.
**Checked before:** against hisab 3.6.2 (`a8e1866`, cyrius 6.7.24), 2026-12-31, by reading.
**Filed:** 2026-12-31, from kiran. The maintainer decided the same day that volumetric clouds get no library of their own; this is hisab's part.
**Severity:** **Low.** Nothing is wrong in 3.6.2 and nothing waits for this today.
**Needed by:** soorat's clouds, and with them kiran 2.8.0.

## Summary

Clouds are usually drawn from two noises in space: a soft one for the body, and one by cells (Worley, 1996) for the round, cauliflower-like edges. They
are worked out once into a texture of, say, 128 × 128 × 128 texels, which is then repeated across the sky. So each has to go over into itself at
its borders.

| What | Today |
|---|---|
| Soft noise in 3D | `perlin_3d`, `simplex_3d`, and sums of octaves of both |
| after how many cells it repeats | 256, the period of `noise_perm`'s table. No caller can choose fewer |
| Cell noise | none. hada has one for flat textures, `hada_cells`, which repeats after `across` by `down` cells |

A texture that holds 4 cells of `perlin_3d` along each side therefore has a visible seam where it meets its copy.

## Ask

1. **Cell noise in 3D**: the distance to the nearest point, and to the second nearest, with a period along each axis and a seed.
2. **`perlin_3d` with a period** along each axis, from 1 to 256, under a name of its own. At 256 it gives the bits of today's.
3. Sums of octaves of both, where each octave doubles the period along with the frequency.

Nothing that exists changes its bits. Speed matters little, as the texture is made once, but 2 million texels with several octaves each are a
wait at the start of a game: a row in the benchmarks would tell.

## Closed in 3.7.0

| Asked | Call |
|---|---|
| Cell noise in 3D, nearest and second nearest, a period for each axis, a seed | `cell_noise_3d(x, y, z, px, py, pz, seed, out)` |
| `perlin_3d` with a period for each axis, 1 to 256 | `perlin_3d_periodic(x, y, z, px, py, pz, out)` |
| Sums of octaves of both | `cell_fbm_3d(x, y, z, px, py, pz, seed, octaves, persistence, out)` and `fbm_3d_periodic(x, y, z, px, py, pz, octaves, persistence, out)` |

All are in `src/calc_ext.cyr`, return a `Result`, and write to `out`: one f64 for Perlin's, two for the cells'. To fill a texture of n
texels that holds p cells, read texel i at i · p / n. At a period of 256 Perlin's give the bits of `perlin_3d` and `fbm_3d_checked`.
No existing bit moves. The CHANGELOG's 3.7.0 entry has the times: between 0.6 s and 5.7 s of one busy core for 128 × 128 × 128.

**Paired run**, x86_64, 2027-01-01: `2026-12-31-no-cell-noise-in-3d-and-no-noise-that-repeats-repro-3.7.0.cyr`, the same program
against each release's bundle, under cyrius 6.7.23 and 6.7.24 alike.

| bundle | build | run |
|---|---|---|
| 3.6.2 | refused: undefined function 'perlin_3d_periodic' | - |
| 3.7.0 | 0 warnings | exits 0 |
