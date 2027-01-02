# A triangulation that keeps given edges and takes further points, and which side of a plane a point is on, exactly — closed in 3.7.2

**Status:** ✅ **CLOSED in 3.7.2** (2027-01-01), by `cdt_*` and `orient3d_sign` in `src/collision_mesh.cyr`. Checked against hisab 3.7.1 (`c577ad2`, cyrius 6.7.24), 2027-01-01.
**Filed:** 2027-01-01, by nomi 0.5.0, on the maintainer's word (nomi's plan, R5).
**Severity:** nothing is wrong in 3.7.1, and nobody waits: nomi 0.6.0 makes the first for itself for now and drops it when a release of hisab has it. The second is wanted for nomi 0.9.0.

## Summary

A face of an exact solid is a stretch of a surface with a border of any shape, with holes. To draw it, the region in the plane of the surface's two parameters is filled with triangles. Every piece of the
border has to stay an edge, or the faces wouldn't fit together. `delaunay_2d` takes points only, and `triangulate_polygon` one simple outline without holes and without further points.

## Ask

1. **A constrained Delaunay triangulation**: points, and pairs of them whose edge has to be there. An edge that runs through a third point becomes two. Two that cross are an error and no triangulation.
2. **Which triangles are inside** of the border, when an odd number of its edges lies between them and far out. So a hole is a second outline, whichever way it goes.
3. **Points put in afterwards**, one at a time, with the triangulation kept as it should be: nomi puts one where a triangle is too far from the surface, and looks again. So the triangles, their neighbours
   and which edges are fixed have to last between two calls, in memory that can be given back.
4. **`orient3d_sign`**, as `orient2d_sign` is for the plane: on which side of the plane through a, b and c the point d is, exactly, for any finite coordinates.

## How nomi does it for now

[`scripts/probes/src/fill.cyr`](https://github.com/MacCracken/nomi/blob/main/scripts/probes/src/fill.cyr), about 270 lines: places are whole numbers up to 2^27, so that the side of a line fits a word and
the test with the circle 128 bits. Points go in one by one (Lawson's flips), edges by turning those in their way (Sloan 1993, *A fast algorithm for generating constrained Delaunay triangulations*). The
region of a cylinder with two holes and 63,000 triangles takes 0.1 s, and the bits are the same on x86_64, aarch64 and Windows. It is a probe: turning edges out of the way gives up after 100,000 steps
instead of proving that it ends.

## What matters to nomi

- The same triangles on every target. Four points on one circle are the normal case there and not the exception: a rule that depends on rounding would differ.
- Tens of thousands of points in some 0.1 s.
- Flat arrays in and out, no globals that two callers share, and memory that can be given back.

## What was built

In `src/collision_mesh.cyr`, beside `delaunay_2d` and `orient2d_sign`.

```
cdt_words(most)                                                 Ok(words): the memory for up to `most` points
cdt_build(m: *CdtMesh, mem, most, xy, n, edges, n_edges)        Ok(0)
cdt_keep_edge(m: *CdtMesh, a, b, border)                        Ok(0)
cdt_mark_inside(m: *CdtMesh)                                    Ok(k): k triangles are inside
cdt_insert(m: *CdtMesh, x: f64, y: f64, near)                   Ok(v): the point's number
cdt_grow(m: *CdtMesh, mem, most)                                Ok(0)
orient3d_sign(ax, ay, az, bx, by, bz, cx, cy, cz, dx, dy, dz)   Ok(-1), Ok(0) or Ok(1); all twelve are f64
```

Each returns a `Result`, and after an Err of any but `cdt_build` nothing has changed.

| Asked | Done |
|---|---|
| Points, and edges that have to be there | Yes. An edge through further points becomes as many, two that cross are `HSB_ERR_INVALID_INPUT` and no triangulation. Two that meet at a point of the set don't cross. |
| Which triangles are inside | `m.inside[t]`, after `cdt_mark_inside`. A border that is open somewhere is an error, and so is never guessed at. Two outlines may share an edge: each gives it, and both are inside. |
| Points put in afterwards | `cdt_insert`, which keeps the edges, and `inside` too. On a kept edge it makes two. With the triangle the point is in as `near` it costs 1 µs. |
| Flat arrays, no globals, memory that can be given back | All of it is in the caller's block, 232 bytes a point: `m.xy`, `m.corner`, `m.across`, `m.kept`, `m.inside`, `m.at`. `cdt_grow` moves it to a larger one. |
| The same triangles on every target | One digest over 400 sets with edges and further points on x86_64, on aarch64 under qemu and on Windows under Wine. |
| Tens of thousands of points in some 0.1 s | 32,000 points in 71 ms. nomi's case, a border of 400, two round holes of 200 and a lattice, 63,550 triangles: 68 ms. |
| Whatever the set looks like | No set of points and no fan of edges is a slow one by its shape: 20,000 points on a line with one point far from it, and 20,000 edges from one point, take 0.2 s each on a busy machine. |
| An end that is proven | Yes: the comment above `_cdt_clear` says why. 8,000 edges in the way of one, between two arcs, the worst shape found: 0.11 s. |

`orient3d_sign` is +1 when d is on the side of the plane from which a, b, c go round counter-clockwise, the side that
(b - a) x (c - a) points to. Shewchuk's `orient3d` has the opposite sign. All of 33,000 cases agree with Python fractions in each of its
three steps: points nudged by units of the last place, whole numbers in one plane, coordinates from 2^-1074 to 2^1020. Where the
answer is plain it costs 50 ns, for four points in one plane about 330 ns.

What is different from the probe: places are f64 of any size, not whole numbers up to 2^27, and every question about them is
answered exactly. There is no square around everything: outside of the hull are triangles with the point -1, so a loop over
all triangles leaves out those with a corner of -1 (`inside` is 0 for them). A line that is to be kept but is no border, such as
one along a crease of the surface, is `cdt_keep_edge(m, a, b, 0)`.

Checked in Python fractions: 0 of 8,400 sets with 17,000 kept edges broke a rule, in six kinds, lattices, points on a few circles, points
on a few lines and coordinates from 2^-1000 to 2^1000 among them.
[measured: scratch cdt1.py, cslow.cyr, cspd.cyr, cdig.cyr, on a Ryzen 7 5800H with a load of 9 to 25, 2027-01-01]
