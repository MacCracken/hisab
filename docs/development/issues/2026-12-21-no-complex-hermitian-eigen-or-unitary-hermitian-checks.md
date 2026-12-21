# No eigenvalues of a complex Hermitian matrix, and no check that a ComplexMatrix is unitary or Hermitian: 1.4.0 had all three — open

**Status:** 🟡 **OPEN** (feature request) — checked against hisab 3.6.0 (`4b40cac`, cyrius 6.7.24), 2026-12-21.
**Filed:** 2026-12-21, from kana 2.1.1's hisab bridge, on the maintainer's word. kana's side: `kana/docs/development/roadmap.md`, V2.1,
and `kana/docs/adr/0008-hisab-bridge.md`.
**Reporter:** kana (`[deps.hisab]`, test scope, at the tag 3.6.0).
**Related:** `D161`, the roadmap's line "spinors and complex Hermitian eigen/SVD (planned by kana)" under *Rust-era features never ported*,
whose trigger is a consumer asking. **This is the ask, for the eigenvalues.** The two checks are in no row of the roadmap.
**Severity:** **Low–medium.** Nothing is wrong in 3.6.0. kana's bridge ships 14 of the 17 functions that 1.1.1's had, and holds two of its
tests, until these exist.

## Summary

kana 1.1.1's `bridge.rs` calls three functions of hisab 1.4.0 (`src/num/complex_linalg.rs`) that the Cyrius hisab does not have:

| 1.4.0 | Line | What it does | kana's caller |
|---|---|---|---|
| `ComplexMatrix::is_unitary(tol)` | 330 | ‖U†U − I‖_F < tol; false when not square | `is_unitary(op, tol)` |
| `ComplexMatrix::is_hermitian(tol)` | 312 | \|a_rc − conj(a_cr)\|² ≤ tol² for every r ≤ c; false when not square | `is_hermitian(rho, tol)` |
| `eigen_hermitian(a, tol, max_iter)` | 407 | complex Jacobi rotations; real eigenvalues by descending modulus, eigenvectors in columns; `NoConvergence` past the budget | `eigenvalues_hermitian(rho)`, with 1e-12 and 1000, the eigenvalues alone |

No function of 3.6.0's bundle has `unitary` or `hermitian` in its name, and a program that calls `cmat_is_unitary` or `cmat_is_hermitian` is
refused: `refusing to emit binary with 2 reachable undefined function(s)`.

## Ask

Put the three on the roadmap, and move the eigenvalues out of the "never ported" list. The names and shapes are hisab's to choose; these
follow what 3.6.0 has:

1. **`cmat_is_unitary(m, tol)`** and **`cmat_is_hermitian(m, tol)`**, which allocate nothing: a check should not leave a product behind on the
   heap, and with no allocation to refuse, "no" means no.
2. **`cmat_eigen_hermitian(m, tol, max_sweeps, out_vals, out_vecs, scratch)`**, the complex twin of `eigen_symmetric_tol`: its relative
   tolerance, budget, order, caller's scratch and `Err(HSB_ERR_NO_CONVERGENCE)`. **`out_vecs` = 0 for the eigenvalues alone**, which is all
   that kana asks for. It should take every size that `cmat_new` does; kana's largest is 256 × 256.

kana's bridge uses neither spinors nor a complex SVD, in 1.1.1 or now, so the rest of `D161` has no driver in kana.

## Not to carry over from 1.4.0

Both from a transcription of its source in Python, 2026-12-21:

- **`is_hermitian` passes a matrix of NaNs**: it returns false on `diff > tol²`, which a NaN never is. `is_unitary` tests `< tol`, so there a
  NaN is false. That strict `<` also makes it false for the identity at tol = 0, where `is_hermitian` is true.
- **`eigen_hermitian`'s tolerance is absolute**: for 1e-13 · X, whose eigenvalues are ±1e-13, it gives 0 and 0 at tol = 1e-12, with no
  rotation made. This is what `eigen_symmetric_tol`'s relative test repaired for real matrices.

## Rows to hold it to

From kana's two held tests, and closed forms:

- H/√2, the Hadamard matrix, is unitary at 1e-10; |0⟩⟨0| has the eigenvalues 1 and 0.
- [[1, −2i], [2i, 1]] has 3 and −1. A real solver that drops the imaginary parts gives 1 and 1.
- The Hermitian A + iB (A symmetric, B antisymmetric) has the eigenvalues of the real 2n × 2n [[A, −B], [B, A]], each twice.
  `eigen_symmetric_tol` on that form of the row above gives 3, 3, −1, −1 on 3.6.0, so it is an independent check at any n.

## Meanwhile

kana does not work around it: the three stay off its bridge. Its own `kana_density_hermitian_eigenvalues` is public; its unitarity check
is internal. The real 2n × 2n form above would give the eigenvalues today, at four times the storage and with
each one doubled. When a release has the three, kana moves its pin, adds them to `dist/kana-bridge.cyr`, ports
`test_is_unitary_hadamard` and `test_eigenvalues_pure_state`, and puts the eigenvalues in its truth gate.
