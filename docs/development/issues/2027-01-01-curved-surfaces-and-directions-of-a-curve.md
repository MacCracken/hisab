# B-spline surfaces, and the directions of a curve: nothing in hisab gives either — built

**Status:** 🟢 **BUILT**, not released (`src/bspline.cyr`, [Unreleased] in the CHANGELOG). Checked against hisab 3.7.1 (`c577ad2`, cyrius 6.7.24), 2027-01-01.
**Filed:** 2027-01-01, by nomi 0.5.0, on the maintainer's word (nomi's plan, R4).
**Severity:** nothing is wrong in 3.7.1, and nobody waits: nomi 0.6.0 makes its own for now, and drops it when a release of hisab has this.

## Summary

nomi begins its half for CAD: solids with exact surfaces. 2.2 % of the 6,575 exact faces in NIST's 28 STEP files are B-spline surfaces, some of them rational, in 10 of the files. hisab has
`calc_bspline` and `calc_nurbs`, which give one point of a curve, in new memory for each call. It has no surface, and no derivatives of either.

## Ask

1. **A curve with its directions**: point, first and second derivative at `t`, for B-spline curves with and without weights.
2. **A surface with its directions**: at (`u`, `v`) the point, both first and the three second derivatives, with and without weights.
3. **How far it can bend**: an upper bound for the lengths of the second derivatives (`uu`, `uv`, `vv`) over a range of `u` and `v`. That bound says how large a triangle may be and still be
   nowhere farther from the surface than asked (Filip, Magedson and Markot 1986, *Surface algorithms using bounds on derivatives*). It may be too large, and never too small.

## What matters to nomi

- **Into memory that the caller gives**, and no heap: a part has many thousand places to ask for.
- **Flat arrays of f64** in: control points as 3 for each, weights or 0 for none, knots. Files have them as distinct knots with how often each occurs; either form is fine.
- **Any degree that files have.** The curves of today keep their scratch on the stack to degree 20 and 15.
- At a knot with a kink: the side on which the derivative is asked for should be said, or documented. At both ends of the range there is an answer.
- **The same bits** on x86_64, aarch64 and Windows, and safe on several threads at once.
- Refused, and not guessed: knots that go back, too few of them, a weight of 0 or below, a number that isn't one.

## To test against

- A quarter of a cylinder, a ball and a ring as rational surfaces have exact places and directions by formula.
- A polynomial of the same degree, as a B-spline with several spans, has the derivatives of the polynomial.
- The sum of the basis functions is 1, and that of their derivatives 0.

Source of the methods: Piegl and Tiller, *The NURBS Book*, 2nd edition, Springer 1997, chapters 2 to 4.

## What was built

`src/bspline.cyr`. A record says where the caller's arrays are, and is checked once; every other call only reads.

```
bspline_curve_init(c: *BsplineCurve, degree, ctrl, weights, n_points, knots, n_knots)
bspline_curve_derivs(c: *BsplineCurve, t: f64, side, out)                       out: 9 f64
bspline_curve_second_bound(c: *BsplineCurve, t0: f64, t1: f64, out)             out: 1 f64
bspline_surface_init(s: *BsplineSurface, degree_u, degree_v, ctrl, weights, n_u, n_v, knots_u, n_knots_u, knots_v, n_knots_v)
bspline_surface_derivs(s: *BsplineSurface, u: f64, v: f64, side_u, side_v, out)                    out: 18 f64
bspline_surface_second_bound(s: *BsplineSurface, u0: f64, u1: f64, v0: f64, v1: f64, out)          out: 3 f64
```

Each returns a `Result`: Ok(0), or for a bound Ok(k), k the number of knots inside the range at which there may be a corner.

| Asked | Done |
|---|---|
| A curve, and a surface, with first and second derivatives, with and without weights | Yes. Without weights within 1 unit of 2^-53 of the span's size, each derivative times (2 degree / width) for each order; with weights from e^-1 to e within 24. |
| How far it can bend | Yes, and never too small, rounding included: 0 of 17,280 bounds over boxes of random surfaces, flat ones among them, were below the exact length. Without weights it is mostly the length itself. With weights between e^-1 and e it is 1.1 times the length at the median box, and about 10 times or more in one box of ten, those that take in a whole patch; with weights from 1/8 to 8 a whole patch often has 40 times. |
| Into the caller's memory, no heap | Yes, and no global: one record serves any number of threads. |
| Flat arrays, knots either way | Each knot as often as it counts. Point (i, j) is number i * n_v + j, as in a STEP file. |
| Any degree that files have | Up to 31. Open CASCADE stops at 25. Above 31: refused. |
| The side at a knot with a kink | Said by the caller, for each direction. At both ends there is one answer. |
| The same bits everywhere | One digest over 4,000 random surfaces on x86_64, on aarch64 under qemu and on Windows under Wine. |
| Refused, not guessed | Knots that go back or span nothing, wrong counts, a weight of 0 or below, NaN and infinity: when the record is made. Also, as out of range, weights more than 2^400 apart and magnitudes from 2^1021 on. |

One bicubic place takes about 1.3 µs, one on a cylinder 0.8 µs, and a bound 5 µs, with weights 10 µs, on a busy machine.
[measured: scratch acc.py and bnd.py against Python fractions, dig.cyr, spd.cyr on a Ryzen 7 5800H, 2027-01-01]

**For nomi:** the bound holds for a box of parameters, so give the box around a triangle's three corners; where Ok(k) has a k
above 0, cut the box at that knot, unless the surface is known to be smooth there.
