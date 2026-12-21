# hisab 3.5 has no polynomial least squares: 1.4.0's `least_squares_poly` has no Cyrius counterpart, and ganita's general solver differs and allocates — closed in 3.6.0

**Status:** ✅ **CLOSED in 3.6.0** (2026-12-20). `least_squares_poly(xs, ys, n, degree, out_coeffs, scratch)`, by orthogonal polynomials in double-double: the better-conditioned method the filing preferred.
**Filed:** 2026-11-15, from pramana's Rust → Cyrius port, probe P5 (`pramana/scripts/probes/p5_linalg.cyr` against its
Rust twin on hisab 1.4.0; write-up `pramana/docs/development/port-parity.md` §6.1).
**Reporter:** pramana 2.0.0 port (conversion ledger L5; `pramana/docs/development/pramana-port-plan.md` §10).
**Severity:** **Low–medium.** A port can transcribe 1.4.0's routine, and pramana does. But the polynomial fit is a
basic numerical service that hisab's Rust line offered and its Cyrius line doesn't.

## Summary

pramana 1.3.0's `polynomial_regression` calls `hisab::num::least_squares_poly(x, y, degree)` (hisab 1.4.0): modified
Gram–Schmidt on the raw Vandermonde matrix. hisab 3.5.0 has no polynomial or general least squares (`src/` has
`eigen_symmetric` but no `least_squares*` or `cholesky*`). The nearest Cyrius routine is `ganita_mat_least_squares`, a
Householder QR. On a degree 1–4 fit to 40 points at 10 seeds, against 1.4.0:

| Routine | Elements | Identical | 1 ulp | 2 ulp | 3–16 ulp | More | Max | Left on the bump heap per call |
|---|---|---|---|---|---|---|---|---|
| `ganita_mat_least_squares` (Householder) | 140 | 9 | 4 | 8 | 71 | 48 | 13,619 ulp | 1,296–2,256 B |

The differences are conditioning, not a defect: a raw Vandermonde system is ill-conditioned, and Householder is the
more stable of the two. But a port that keeps a Rust oracle's bits needs 1.4.0's algorithm, and every consumer needs
a call that leaves nothing on the heap.

## Ask

**`least_squares_poly(xs, ys, n, degree, out_coeffs, scratch)`** in hisab: the coefficients, lowest degree first, into
caller storage, with a documented algorithm.
- If hisab keeps 1.4.0's modified Gram–Schmidt, pramana converts with its regression rows unchanged.
- If hisab chooses a better-conditioned method (Householder on a scaled or orthogonal basis), pramana converts with its
  rows re-bounded as an accepted divergence. That is the more useful library either way.

## Meanwhile

pramana transcribes 1.4.0's `least_squares_poly` into its `src/linalg.cyr` with caller scratch (ledger L5,
`UPSTREAM(L5)`), as kimiya did for its own fits.

## Closed in 3.6.0

`least_squares_poly(xs, ys, n, degree, out_coeffs, scratch)`, by orthogonal polynomials in double-double: the better-conditioned method the filing preferred. The CHANGELOG's 3.6.0 entry has the contract, the
proof and the cost; `docs/guides/migration-3.6.md` says how to call it.

**Paired run**, cyrius 6.7.24, x86_64, 2026-12-20: `2026-11-15-no-polynomial-least-squares-repro-3.6.0.cyr`, the same program
against each release's bundle.

| bundle | build | run |
|---|---|---|
| 3.5.0 | refused: undefined function 'least_squares_poly' | - |
| 3.6.0 | 0 warnings | exits 0 |
