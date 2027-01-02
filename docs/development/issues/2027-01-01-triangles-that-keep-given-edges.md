# A triangulation that keeps given edges and takes further points, and which side of a plane a point is on, exactly — open

**Status:** 🟡 **OPEN** (feature request). Checked against hisab 3.7.1 (`c577ad2`, cyrius 6.7.24), 2027-01-01.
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
