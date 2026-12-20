# hisab's colour functions share four names with ranga's: one bundle with both fails to compile, or silently returns wrong colours

**Status:** ✅ **CLOSED in 3.6.0** (2026-12-20): the four names take a `hisab_` prefix. The paired run is at the end.
Filed as an API name collision, consumer-blocking.
**Filed:** 2026-11-15, from soorat's Cyrius-port probe P11:
- the probe: `soorat/scripts/probes/bundle/p11_full/`, reproduced by `bundle/run.sh p11`;
- the logs: `bundle/out/p11_*.log`;
- the write-up: `soorat/docs/development/port-parity.md` §1.4, ledger row L18 in `soorat-port-plan.md`.

The companion note in ranga is `ranga/docs/development/issues/2026-11-15-color-names-collide-with-hisab.md`.
**Placement:** `src/color.cyr`: `srgb_to_linear` (line 29), `linear_to_srgb` (40), `premultiply_alpha` (68),
`unpremultiply_alpha` (76), and through them `srgb_to_linear_vec3` / `linear_to_srgb_vec3`.
**Severity:** **High.** No consumer can work around it, because a consumer can't rename a dependency's
functions.
**Affects:**
- hisab 3.5.0, and 3.4.1 (P11 checked that the same names exist there).
- ranga 2.4.0.
- Any program whose bundle holds both. In soorat's case hisab arrives as a production dependency of goonj and
  ushma, and ranga directly.

## Summary

Cyrius has one flat namespace, and a duplicate fn resolves as **last definition wins**. hisab and ranga each
export four names with the same spelling and different meanings:

| Name | hisab 3.5.0 (`src/color.cyr`) | ranga 2.4.0 |
|---|---|---|
| `srgb_to_linear` | `(c)`: f64 in, f64 out (IEC 61966-2-1, one channel in [0, 1]) | `(c)`: a **byte** 0–255 in, **f32 bits** out (`src/color.cyr:316`) |
| `linear_to_srgb` | `(c)`: f64 in, f64 out | `(c)`: f32 bits in, a byte out (`src/color.cyr:338`) |
| `premultiply_alpha` | `(r, g, b, a)` → a fresh `HVec4` | `(buf)`: a whole `PixelBuffer`, in place (`src/composite.cyr:183`) |
| `unpremultiply_alpha` | `(r, g, b, a)` → a fresh `HVec4` | `(buf)`, in place (`src/composite.cyr:205`) |

What a bundle with both does (cyrius 6.7.18, soorat's full set of dependencies):
- **The two alpha functions are a compile error**:
  `duplicate fn 'premultiply_alpha' disagrees about arity: this one takes 4, the one in lib/ranga.cyr takes 1`,
  and the same for `unpremultiply_alpha`.
- **The two sRGB functions agree in arity, so they compile and silently swap.** With the alpha pair renamed
  in a generated copy (a measurement aid), hisab's definitions came last and won:
  - ranga's `srgba_to_lin_rgba(128).r` returned **`0xa`** where ranga's own kernel gives `0x3e5d0a8b`;
  - ranga's round trip returned 129 instead of 128;
  - the same call in a ranga-only build gives `0x3e5d0a8b` and 128.
  
  With the include order reversed, ranga's would win instead, and hisab's `srgb_to_linear_vec3` /
  `linear_to_srgb_vec3` would pass f64 channels to a function that reads a byte.

ranga already met this. `ranga/src/spectral.cyr` (around line 50) keeps hisab out of ranga's own bundles for
exactly this reason, and says a consumer that needs both "must then rename around the collision". A consumer
cannot do that, because the names belong to its dependencies.

## Who calls these

A search of every Cyrius project in the ecosystem (sources and tests, excluding vendored `lib/`, `dist/` and
`rust-old/`) finds **no caller of hisab's four colour functions outside hisab itself**. ranga's are used by
ranga's own colour and composite code, and they are ranga's documented public API: its migration guide maps
Rust's `ranga::color::srgb_to_linear` to the same name.

## Suggested fix (in hisab)

Prefix the colour module's names, at least the four that collide, and preferably the module's other generic
colour names too (`composite_*`, `tonemap_*`, `lerp_srgb_vec3`), because colour is ranga's domain:
`hisab_srgb_to_linear`, `hisab_linear_to_srgb`, `hisab_premultiply_alpha` and `hisab_unpremultiply_alpha`.
Update `srgb_to_linear_vec3` / `linear_to_srgb_vec3` to call the new names.

- This breaks no known caller (see above).
- Do **not** keep the old names as deprecated aliases: an alias keeps the collision.
- It is an API change, so hisab's next major, or a minor release with a Breaking note. hisab's call.
- ranga could rename instead, but those are its documented public API and colour is its subject.

## Measure / close

From `soorat/scripts/probes/bundle/`, `sh run.sh p11` compiles the full bundle. Close when:
- it reports no `duplicate fn` for these four names;
- `tests/p11_full.tcyr` gives ranga's `srgba_to_lin_rgba(128).r` as `0x3e5d0a8b`, with hisab and ranga in the
  same compile.

A one-file check: a test that includes `dist/hisab.cyr` and ranga's `dist/ranga.cyr` together and calls
both libraries' colour functions.

## Closed (hisab 3.6.0, 2026-12-20): the paired run

One program including ranga 2.4.0's `dist/ranga.cyr` and then hisab's bundle, the order that swapped the functions, under
cyrius 6.7.24:

| hisab's bundle | build | ranga's `srgba_to_lin_rgba(128).r` | ranga's round trip of 128 | hisab's own four |
|---|---|---|---|---|
| 3.5.0 | **refused** (`premultiply_alpha` disagrees about arity), both sRGB names duplicated | | | |
| 3.6.0 | no duplicate, no warning | `0x3e5d0a8b` | 128 | right, beside ranga's |

[measured: scratch p2a/rg/rg.tcyr, 8 assertions, 2026-12-20]

- A scan of hisab's 791 public names against the whole 6.7.24 stdlib and every sibling's `dist/` found these four, the two
  the stdlib took up (`f64_fmod`, `f64_copysign`, removed in the same release) and two in sankhya's bundle
  (`EPSILON_F64`, `f64_approx_eq`), which no repository combines with hisab today; the roadmap carries those.
- soorat's own probe (`run.sh p11`) was not run: it writes in soorat's repository.
