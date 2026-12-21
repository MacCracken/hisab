# `eigen_symmetric` takes no tolerance or iteration budget and allocates per call; its values differ from 1.4.0's by up to 14 ulp — closed in 3.6.0

**Status:** ✅ **CLOSED in 3.6.0** (2026-12-20). `eigen_symmetric_tol(A, n, tol, max_sweeps, out_vals, out_vecs, scratch)`: a relative tolerance, a budget in sweeps with convergence reported, `n^2` words of the caller's scratch, the order documented.
**Filed:** 2026-11-15, from pramana's Rust → Cyrius port, probe P5 (`pramana/scripts/probes/p5_linalg.cyr` against its
Rust twin on hisab 1.4.0; write-up `pramana/docs/development/port-parity.md` §6.1).
**Reporter:** pramana 2.0.0 port (conversion ledger L6; `pramana/docs/development/pramana-port-plan.md` §10).
**Related:** `2026-10-31-ganita-eigen-sym-absolute-stop.md` (the stopping rule, here and in ganita).
**Severity:** **Low–medium.** pramana's PCA can transcribe 1.4.0's Jacobi, and does. The gaps are the API and the
allocation.

## Summary

pramana 1.3.0's `pca` calls `hisab::num::eigen_symmetric(&cov, 1e-12, 1000)` (hisab 1.4.0): a cyclic Jacobi that
rotates every off-diagonal element above tol² (1e-24 here) and stops after a sweep with none, or after the caller's
sweep budget, then sorts the pairs by descending magnitude. hisab 3.5.0's `eigen_symmetric(A, n, out_vals,
out_vecs)` takes neither the tolerance nor the budget, so a caller can't trade accuracy for time or bound the work.
On SPD matrices BᵀB + n·I for n = 2, 3, 4, 6, 8, 10 at 10 seeds, against 1.4.0:

| Routine | Eigenvalues | Identical | 1 ulp | 2 ulp | 3–16 ulp | Max | Left on the bump heap per call |
|---|---|---|---|---|---|---|---|
| hisab 3.5 `eigen_symmetric` | 330 | 61 | 77 | 68 | 124 | 14 ulp | 80–1,680 B (≈ 16n²) |
| `ganita_mat_eigen_sym` | 330 | the same as hisab 3.5's on every element | | | | 14 ulp | 64–896 B (≈ 9n²) |

Both are accurate; 1.4.0's cyclic order and absolute 1e-24 test just give other last bits. One caveat for any port:
1.4.0 takes each rotation's angle from glibc's `atan`, `cos` and `sin`, so even a faithful transcription on correctly
rounded primitives differs wherever glibc misrounds.

## Ask

1. **A tolerance and a sweep budget:** `eigen_symmetric_tol(A, n, tol, max_sweeps, out_vals, out_vecs, scratch)`,
   reporting whether it converged (1.4.0 returned its last sweep's values without saying).
2. **Caller scratch,** so a call leaves nothing on the heap.
3. **The order of the pairs documented** (1.4.0: descending magnitude; pramana then re-sorts by value).

## Meanwhile

pramana transcribes 1.4.0's Jacobi into its `src/linalg.cyr` with caller scratch (ledger L6, `UPSTREAM(L6)`). Its PCA
rows are class D (relative 1e-12) for the reason above.

## Closed in 3.6.0

`eigen_symmetric_tol(A, n, tol, max_sweeps, out_vals, out_vecs, scratch)`: a relative tolerance, a budget in sweeps with convergence reported, `n^2` words of the caller's scratch, the order documented. The CHANGELOG's 3.6.0 entry has the contract, the
proof and the cost; `docs/guides/migration-3.6.md` says how to call it.

**Paired run**, cyrius 6.7.24, x86_64, 2026-12-20: `2026-11-15-eigen-symmetric-no-tolerance-budget-or-caller-scratch-repro-3.6.0.cyr`, the same program
against each release's bundle.

| bundle | build | run |
|---|---|---|
| 3.5.0 | refused: undefined function 'eigen_symmetric_tol' | - |
| 3.6.0 | 0 warnings | exits 0 |
