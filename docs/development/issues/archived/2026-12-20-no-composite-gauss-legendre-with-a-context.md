# hisab 3.5 has no composite Gauss-Legendre rule: 1.4.0's `integral_gauss_legendre` has no Cyrius counterpart, and an integrand with parameters has to be a closure — closed in 3.6.0

**Status:** ✅ **CLOSED in 3.6.0** (2026-12-20). `calc_integral_gauss_legendre(f, ctx, a, b, points, panels, out)`, 5 or 16 points, no heap, its order of operations documented.
**Filed:** 2026-12-20, from the plan of brahmanda's Rust → Cyrius port.
**Reporter:** brahmanda 2.0.0 port (upstream ledger L2; `brahmanda/docs/development/brahmanda-port-plan.md` §9).
**Severity:** **Medium.** It gates brahmanda's port: the maintainer, 2026-12-20, keeps hisab as brahmanda's source of
quadrature and wants hisab updated before any porting.

## Summary

brahmanda 1.0.1 calls `hisab::calc::integral_gauss_legendre(f, a, b, panels)` (hisab 1.4.0), the composite 5-point rule, for
every σ(R), its slope and the σ₈ normalization. hisab 3.5.0 has only `calc_integral_gauss5(f, a, b)`, the same rule on one
interval. Three things are missing:

1. **The composite rule.** Each consumer writes its own loop over panels, and so fixes its own order of summation.
2. **A context word.** `f` takes `x` alone. brahmanda's integrands need a cosmology, a radius and a transfer function, so each
   has to be a capturing closure, whose environment stays on the bump heap: **16 bytes for one capture, for every integral,
   never freed**. `num_cg(apply, ctx, …)` already has the shape that avoids this.
3. **A higher order.** The port has to converge these integrals close to rounding, and 5 points take about five times as many
   evaluations as 16 to do it for σ(R), and two and a half times as many for a distance.

badal (`src/stability.rs`) and khanij (`src/hydrology.rs`) also call 1.4.0's composite function, and neither is ported yet.

## Measured

**The heap.** A consumer of the released 3.5.0 bundle on cyrius 6.7.24, with one captured pointer, 100,000 integrals of one panel
each. The output is the same on x86_64 ELF, aarch64 (qemu) and PE (wine):

```cyrius
fn chi(c: *Cos, b: f64, panels): f64 {
    var f = |x| integrand(c, x);                 # the cosmology reaches the integrand by capture
    ...                                          # sum of calc_integral_gauss5(f, lo, hi) over the panels
}
```

```
heap bytes kept by 100000 integrals = 1600000
```

**The order.** C in `double`, not hisab's code, against a converged `__float128` value; Planck 2018. σ² and its slope
d ln σ/d ln R are split at kR = 1, in ln k below and in kR above, to kR = 200. Evaluations in brackets:

| Integral | 5 points | 5 points, more panels | 16 points |
|---|---|---|---|
| σ²(R = 1 Mpc/h) | [1,360] 1.2e-9 | [4,895] 6.6e-15 | [1,008] 8.0e-15 |
| σ²(R = 30 Mpc/h) | [1,295] 3.4e-9 | [4,725] 1.4e-13 | [960] 2.4e-12 |
| slope at R = 8 Mpc/h | [1,320] 1.2e-10 | [4,790] 2.9e-15 | [976] 5.6e-16 |
| comoving distance and lookback time, z = 1100, the worse of the two over 5 cosmologies | [130] 8.3e-14 | [320] 1.1e-15 | [128] 1.0e-15 |

One halo abundance match evaluates about 400 of the σ integrals, so the factor of five is most of its time.

## Ask

**A composite Gauss-Legendre rule with a context word**, in the shape of `num_cg`. The name and the signature are hisab's to
choose; for example

```
calc_integral_gauss_ctx(f, ctx, a, b, points, panels, out)      # f is called as fncall2(f, ctx, x)
```

What brahmanda needs of it:

- **16 points at least**, and 5 for 1.4.0's rule. Other orders are welcome and not needed. A fixed 16-point function beside a
  5-point one would do as well as a `points` argument.
- **Nodes and weights that are the correctly rounded binary64 of the exact ones.**
- **No allocation**, on any path.
- **Nesting**: an integrand may itself call the rule with another context (distances inside an angular power spectrum).
- **The order of operations written down**: how a panel's midpoint and half-width are formed, the order of the samples and of
  the sums, and whether the sum over panels is compensated. brahmanda's gate holds the port to an independent binary64 model bit
  for bit, so the model has to follow it, and a later change of it is a change of observable behaviour.
- **The same bits on x86_64 ELF, aarch64 and PE.**
- **Edges as the rest of `calc.cyr` has them**: a zero width gives +0 without calling `f`, `b < a` gives the oriented integral, a
  NaN sample gives a NaN, and a panel count below 1 is `HSB_ERR_INVALID_INPUT`.

`calc_integral_gauss5` can stay as it is.

## What brahmanda will check on the release

The nodes and weights against MPFR; σ(R), a distance and an age against its `__float128` values; the same bits on three targets; no
heap growth over 100,000 integrals; and a consumer build on cyrius 6.7.24 with no warning. 3.5.0 gives 32 there, which 3.6.0's
changelog already reports fixed.

## Meanwhile

Nothing is transcribed. brahmanda's port waits for the hisab release that has this.

## Closed in 3.6.0

`calc_integral_gauss_legendre(f, ctx, a, b, points, panels, out)`, 5 or 16 points, no heap, its order of operations documented. The CHANGELOG's 3.6.0 entry has the contract, the
proof and the cost; `docs/guides/migration-3.6.md` says how to call it.

**Paired run**, cyrius 6.7.24, x86_64, 2026-12-20: `2026-12-20-no-composite-gauss-legendre-with-a-context-repro-3.6.0.cyr`, the same program
against each release's bundle.

| bundle | build | run |
|---|---|---|
| 3.5.0 | refused: undefined function 'calc_integral_gauss_legendre' | - |
| 3.6.0 | 0 warnings | exits 0 |
