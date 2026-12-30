# A program that wants the f32 vectors and orient2d_sign takes all of hisab: 1.8 MB more on aarch64 and Windows — open

**Status:** 🟡 **OPEN** (feature request, for later) — checked against hisab 3.6.0 (`4b40cac`, cyrius 6.7.24), 2026-12-21.
**Filed:** 2026-12-21, from the plan of raasta's Rust → Cyrius port, on the maintainer's word (upstream ledger L3;
`raasta/docs/development/raasta-port-plan.md` §10).
**Reporter:** raasta 2.0.0 port (planned; no code yet).
**Severity:** **Low.** Nothing is wrong in 3.6.0 and nothing waits for this. raasta takes `dist/hisab.cyr`, and a program that needs the
small size can have it today by the way under *Meanwhile*.
**Related:** the filings that 3.6.0 closed for raasta: `archived/2026-12-02-no-f32-value-type-vector-tier.md` and
`archived/2026-12-20-exact-orientation-sign-is-private.md`.

## Summary

raasta needs two things of hisab: the value-type vectors (`src/vecval.cyr`) and `orient2d_sign` (`src/collision_mesh.cyr`). They come in the
one bundle, of 38 modules and 4,434,496 bytes. On x86_64 ELF the compiler drops what is not called. On aarch64 and PE it does not yet
("compaction declined"), so every program built there carries the whole library.

One program, which calls `hvec2f_set`, `hvec2f_distance` and `orient2d_sign`, built with `dce = true`, in bytes. All of them build without a
warning and give the right answers on the three targets (aarch64 under qemu, PE under wine):

| hisab taken as | x86_64 ELF | aarch64 | PE |
|---|---:|---:|---:|
| nothing (a program that prints a line) | 16,880 | 852,456 | 816,640 |
| `dist/hisab.cyr` | 45,600 | 2,621,976 | 2,671,104 |
| the six modules it needs | 37,408 | 983,576 | 949,248 |
| the small bundle below, a prototype | 37,408 | 983,576 | 949,248 |

It builds in 0.88 s with the bundle and 0.33 s with the six modules.

## Ask

A second bundle, by a profile in `cyrius.cyml`. This block is the whole of the prototype, made in a copy of the 3.6.0 tree:

```toml
[lib.vec]
modules = ["src/visibility.cyr", "src/error.cyr", "src/heap.cyr", "src/vec2.cyr", "src/vecval.cyr",
           "src/collision_core.cyr", "src/collision_mesh.cyr"]
```

`cyrius distlib vec` wrote `dist/hisab-vec.cyr`, 320,546 bytes, and a compile-verified sidecar of 6 leaves (`alloc`, `math`, `vec`, `fnptr`,
`ganita`, `result`). The name is hisab's call, and so is whether `vecglam` joins it for sharira.

What it gives over naming the six modules, which the README allows today:
- one line in a consumer's manifest, not six that must be in dependency order and follow `overview.md`'s table from release to release;
- the public surface enforced: `_vv_key` is refused from the small bundle, and is not from `src/vecval.cyr`;
- a sidecar for the stdlib leaves, which single modules do not have.

Not tried: hisab's own gates (`check-public-surface.sh` and the others) on a second bundle.

## What it would not cure

**One program gets one form of hisab.** `cyrius deps` resolves a dependency once, by the closest declaration and then the first, so the
`modules` of that one declaration are what the whole program has. Two libraries, one taking `dist/hisab.cyr` and calling `hvec3_new`, the
other taking the six modules, in one application:

| Listed first | Result |
|---|---|
| the one with the whole bundle | builds, and both work |
| the one with the six modules | refused: `undefined function 'hvec3_new'` |

This is cyrius 6.7.24, hisab's pin and raasta's. By the maintainer's word (2026-12-21) cyrius 6.8.0 repairs it; that was not tried here.
Until the pins are there, a small bundle under the same dependency would do the same. So **a library should keep declaring `dist/hisab.cyr`, and the small bundle is for
applications.** All 17 repositories here with a `[deps.hisab]` take the whole bundle. A line saying this belongs beside the README's
note on individual files, whether or not the bundle is made.

## Meanwhile

An application whose libraries need only these two parts declares hisab itself, and its declaration wins as the closest:

```toml
[deps.hisab]
git = "https://github.com/MacCracken/hisab.git"
tag = "3.6.0"
modules = ["src/error.cyr", "src/heap.cyr", "src/vec2.cyr", "src/vecval.cyr", "src/collision_core.cyr", "src/collision_mesh.cyr"]
```

Tried with a library that declares `dist/hisab.cyr`: the aarch64 program went from 2,228,760 to 524,824 bytes, and answers the same.

If cyrius's compaction reaches aarch64 and PE (`cyrius/docs/development/roadmap_6.md`, "The DCE compaction arc") before this is taken up,
only the build time is left, and this can be closed.
