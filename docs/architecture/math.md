# Mathematical Reference

> Equation catalogue for hisab's algorithms. The **deep section** is Conformal
> Geometric Algebra (the focus of the 2.5.x arc); the **catalogue index** at the
> end points at where the rest of the library's formula material lives (source
> headers, the threat-model constants table, the architecture overview).
>
> Conventions: all scalars are IEEE 754 `f64`. There is no house tolerance:
> since the 2.14.0–2.15.0 census, guards test exactly what makes an operation
> fail (an exact zero, DBL_MIN for an unbounded numerator, a relative test for
> convergence); `EPSILON_F64 = 1e-12` survives only where a 1e-12 absolute is the
> stated contract. Blades/multivectors are heap arrays of `f64` components
> indexed by blade index (see the layout table). Vector basis is `{e1, e2, e3}`
> for 3D Euclidean and `{e1, e2, e3, n0, ninf}` — the **null basis** — for the 5D
> conformal model. ⚠ Through 2.20.0 this was the orthonormal `{e1, e2, e3, ep, em}`
> basis and this document described it; §1 below records both, because the change
> of basis is how the null-basis product table is derived and verified.

---

## 1. Conformal Geometric Algebra (`geo_advanced.cyr`)

The conformal model of 3D Euclidean space is the geometric algebra **Cl(4,1)**.
Since 2.21.0 it is represented on the **null basis** `{e1, e2, e3, n0, ninf}`:

```
e1² = e2² = e3² = +1,   n0² = ninf² = 0,   n0·ninf = −1
```

`n0` is the point at the origin and `ninf` the point at infinity. The algebra is
the same Cl(4,1) as before; only its coordinates moved. The change of basis from
the orthonormal `{ep, em}` used through 2.20.0 is

```
n0 = (em − ep)/2      ninf = ep + em
ep = (ninf − 2·n0)/2  em   = (ninf + 2·n0)/2
```

Multivectors are 32 = 2⁵ `f64` components (256 bytes). Blade index → basis blade
(lexicographic), with grade and the bit-mask used by the product:

| Grade | Indices | Blades |
|-------|---------|--------|
| 0 | 0 | scalar |
| 1 | 1–5 | e1, e2, e3, n0, ninf |
| 2 | 6–15 | e12, e13, e1n0, e1ninf, e23, e2n0, e2ninf, e3n0, e3ninf, n0ninf |
| 3 | 16–25 | e123, e12n0, e12ninf, e13n0, e13ninf, e1n0ninf, e23n0, e23ninf, e2n0ninf, e3n0ninf |
| 4 | 26–30 | e123n0, e123ninf, e12n0ninf, e13n0ninf, e23n0ninf |
| 5 | 31 | e123n0ninf = **I** (pseudoscalar) |

### 1.0 Why the basis changed

A conformal point embeds as `P = p + (q/2)·ninf + n0` with `q = |p|²`, so **`q`
lives in one coefficient**. In the ep/em basis it was stored as `(q−1)/2` on `ep`
and `(q+1)/2` on `em` — the sum *and* difference of two nearly-equal numbers — and
recovering `q` from them is catastrophic cancellation at both ends of the range.
2.20.0 proved no arithmetic fix exists: at `x = 2^-30` the correctly-rounded
`(q−1)/2` **is** exactly `−1/2`, so the information is gone at construction.

Measured against the shipped 2.20.0 tree, 2000 random full-mantissa points per
binade, median `|P·P| / q`:

| binade | ep/em (2.20.0) | null (2.21.0) |
|---|---|---|
| 2^-30 | **1.0** | 4.48e-17 |
| 2^0 | 1.05e-16 | 4.70e-17 |
| 2^+30 | **1.0** | 4.33e-17 |

A relative error of 1.0 is total loss of the value. ⚠ A conformal point is **not**
bit-exactly null: that is reachable only by removing the Neumaier compensation in
`_cga_scalar_of_geo`, which makes the norm repeat `cga_point`'s own rounding so
the two cancel — and which fabricates a scalar `0` where the answer is `1`. The
claim is the sub-ulp *residual*, not a hard zero.

### 1.1 Products

⛔ **The null basis is not orthogonal, so there is no bit-XOR rule.** `n0·ninf`
is a scalar *and* a bivector, so one basis-blade product can yield **two** terms:
`n0*ninf = −1 + n0∧ninf`. Of the 1024 basis-blade pairs, **128 vanish, 768 give a
single blade and 128 give two**, and **every coefficient is exactly ±1** — so the
basis-blade product introduces no rounding of its own.

The product is therefore a **table** (`_cga_null_tbl`), built once at first use by
integer arithmetic only, via the change of basis above applied to the orthonormal
rule (sign `(−1)^s · μ`, where `s` counts the transpositions needed to merge the
bit-masks and `μ = −1` once for each shared `em`; result blade `bits(a) XOR
bits(b)`). `scripts/derive-cga-null-table.sh` derives all 1024 entries
independently in CI and the Cyrius table must reproduce its FNV-1a
**`0xF4A98C5706D5CF5B`** over blade-index space exactly.

⚠ **Two index spaces, and confusing them is the documented hazard**: the
derivation runs in bit-mask space (bit0 = e1 … bit3 = n0, bit4 = ninf) while the
implementation is called with blade indices, and blade index 4 is bit-mask 8.

⚠ The scalar part of `a*b` no longer comes only from the diagonal. Of the 32 pairs
that produce blade 0, **16 are `i == j` and 16 are not** — the complementary
(n0-side, ninf-side) pairs. `_cga_scalar_of_geo` sums all pairs for that reason;
a diagonal-only sum made every sampled point non-null.

For general multivectors the product distributes over components
(`cga_geometric_product`).

Grade-selected products keep only the terms of a target grade:

| Product | Symbol | Result grade kept | Function |
|---------|--------|-------------------|----------|
| Outer (wedge) | a ∧ b | `g(a) + g(b)` | `cga_outer_product` |
| Left contraction | a ⌋ b | `g(b) − g(a)` | `cga_left_contraction` |
| Right contraction | a ⌊ b | `g(a) − g(b)` | `cga_right_contraction` |

A negative target grade selects nothing (the contraction is then zero) — e.g.
`g(a) > g(b)` ⟹ `a ⌋ b = 0`. **Identities** (pinned in `tests/hisab.tcyr`):

- `e1 ⌋ e12 = e2`  (grade 2 → 1)
- `v ⌋ v = |v|²`  for a vector `v` (a scalar; e.g. `(2e1+3e2) ⌋ self = 13`)
- `e1 ⌋ e23 = 0`  (orthogonal blades)
- `s ⌋ B = sB`  for a scalar `s` (contraction by grade-0 is scaling)
- `e12 ⌊ e1 = −e2`  (handedness sign)

### 1.2 Reverse, norm, inverse

The **reverse** `~A` negates grades where `k(k−1)/2` is odd — i.e. grades 2 and 3
(`cga_mv_reverse`). The **scalar norm²** is `⟨A ~A⟩₀` (`cga_norm_sq`), and
`‖A‖ = √|⟨A ~A⟩₀|` (`cga_norm`).

The **blade inverse** (`cga_blade_inverse`) is

```
B⁻¹ = ~B / ⟨B ~B⟩₀
```

with a RELATIVE null test: if `|⟨B ~B⟩₀| ≤ _CGA_NULL_TOL · T`, where
`T = Σᵢ |bᵢ|·|b_π(i)|` is the sum of the magnitudes of the terms the scalar part is
summed from (`π(i)` is the one blade whose product with blade `i` has a scalar part:
`i` itself, or `i` with `n0` and `ninf` swapped), the blade is null to working
precision — e.g. a conformal point — and the function returns the zero multivector
rather than dividing by zero. `_CGA_NULL_TOL = 2⁻⁴⁹ ≈ 1.78e-15` (16 u) is measured
against `T`: constructed conformal points reach about 1 u and rotated ones about
5 u (two samples). A translated point can exceed any bound, and since 3.3.4 it
then inverts where 3.3.3 mostly returned the zero multivector (see `_CGA_NULL_TOL`).
A norm² below `DBL_MIN` also returns the zero multivector.

⚠ Through 3.3.3 the test was `|⟨B ~B⟩₀| ≤ _CGA_NULL_TOL · Σ bᵢ²`. In the ep/em
basis each blade is its own scalar partner, so `Σ bᵢ²` *was* `T`; the null basis
pairs `n0` with `ninf`, and `Σ bᵢ²` then counts `n0²` and `ninf²`, which are in no
term. For a sphere of centre `c` and radius `r` it is `|c|² + 1 + ((|c|² − r²)/2)²`,
degree four in the geometry's scale against a norm² `r²` of degree two, so a unit
sphere from distance ~6.9e3 on and every origin sphere with `r` below ~4.2e-8 or
above ~4.7e7 was called null. `T` is degree two under a change of weight and under
a dilation, so the test is covariant under both; under a translation it is limited
by the representation itself, which stores `(|c|² − r²)/2` in one double: a unit
sphere inverts out to ~2^24 and is null beyond. A point *translated* to near the
origin can carry a residual far above `16 u · T` — its coefficients are those of a
small origin sphere — and it inverts as the non-null blade it numerically is.

⚠ Through 2.14.0 the test was `|⟨B ~B⟩₀| < EPSILON_F64`, an absolute 1e-12 against
a norm SQUARED — degree two in the blade's scale — so it was asking two different
questions ("can I divide by this" and "is this blade null") with one wrong number.

### 1.3 Dual

The unit pseudoscalar is `I = e1∧e2∧e3∧n0∧ninf` (blade [31]). It differs from the
orthonormal `e1∧e2∧e3∧ep∧em` by a sign (`n0∧ninf = −ep∧em`), which squares away:

```
I² = −1   ⟹   I⁻¹ = −I        (verified on the shipped tree, not assumed)
```

`cga_pseudoscalar_inv` computes `I⁻¹ = ~I / ⟨I ~I⟩₀`; the denominator
`⟨I ~I⟩₀ = −1` is a structural constant of the unit pseudoscalar (no external
input), so the division is always defined. The **dual** is

```
x* = x · I⁻¹            (cga_dual)
```

Because `I` is the top blade, this geometric product is exactly the contraction
onto the pseudoscalar. It maps **grade k → grade 5 − k**, and in this metric the
involution is

```
dual(dual(x)) = x · I⁻² = −x
```

**Identities** (pinned): `I·I⁻¹ = 1`; `dual(1) = −I` (0→5); `dual(I) = 1` (5→0);
`dual(e1) = −e23n0ninf` (1→4); `dual(dual(e1)) = −e1`.

### 1.4 Projection and rejection

The projection of a blade `X` onto a blade `B` and its orthogonal complement:

```
project(X, B) = (X ⌋ B) ⌋ B⁻¹        (cga_project)
reject(X, B)  = X − project(X, B)     (cga_reject)
```

The projection **preserves grade(X)** (the inner contraction lowers by `g(X)`,
the outer raises it back), so the rejection-by-subtraction is grade-consistent.
**Identities** (pinned): `project(B,B) = B`; `project + reject = X`; idempotence
`project(project(X,B),B) = project(X,B)`; `reject = X` when `X ⊥ B`; and
`project = 0` (no trap) when `B` is null.

### 1.5 Conformal embedding (existing constructors)

A 3D point `(x,y,z)` embeds as `P = p + (q/2)·ninf + n0`; spheres are
`S = P − (r²/2)·ninf` and planes `π = n̂ + d·ninf` (grade-1 dual form), each
touching **one** `ninf` slot where the ep/em basis had to spread them across a
pair. `q/2` and `r²/2` are formed so that they are finite whenever the true value
is (to `|p|, r < 2^512.5`), up to the sum's rounding at the overflow edge:
`cga_point` sums the squares in a copy scaled by a power of two outside
`[2^-484, 2^511)`, and `cga_sphere` halves `r` before squaring it (3.3.4). A
subnormal `q/2` is formed exactly — the squares summed in one fixed-point integer
and rounded once to nearest-even — so it is correctly rounded (3.3.5; until then
it was the scaled sum rounded again onto the subnormal grid, one step off near a
tie). When `q/2` and `r²/2` both overflow from finite input, `cga_sphere` forms
`ninf` on a power-of-two copy (3.3.5).
A translator is `T = 1 − ½·t·ninf`, i.e. blades 9, 12 and 14 only.
Spheres/planes are grade-1 (dual)
or grade-4 (direct) blades; rigid motions are versors applied by the sandwich
`V x ~V` (`cga_sandwich`). See `cga_point` / `cga_sphere` / `cga_plane` /
`cga_translator` / `cga_rotor` in `geo_advanced.cyr`.

### References

- L. Dorst, D. Fontijne, S. Mann — *Geometric Algebra for Computer Science: An
  Object-Oriented Approach to Geometry*, Morgan Kaufmann, 2007. (Contraction,
  duality, projection conventions §3.) 
- D. Hestenes, G. Sobczyk — *Clifford Algebra to Geometric Calculus*, 1984.
- C. Doran, A. Lasenby — *Geometric Algebra for Physicists*, CUP, 2003.

---

## 2. Differential Geometry (`diffgeo.cyr`)

Tensors are flat `f64` arrays: metric `g[i·n+j]`, Christoffel `Γ[(a·n+μ)·n+ν]`,
Riemann `R[((ρ·n+σ)·n+μ)·n+ν]` (dim `n` capped at 16). Index helpers `_dg_idx2/3/4`.

### 2.1 Curvature tensors

```
Γ^a_{μν} = ½ g^{aλ} (∂_μ g_{λν} + ∂_ν g_{λμ} − ∂_λ g_{μν})
R^ρ_{σμν} = ∂_μ Γ^ρ_{νσ} − ∂_ν Γ^ρ_{μσ} + Γ^ρ_{μλ}Γ^λ_{νσ} − Γ^ρ_{νλ}Γ^λ_{μσ}
```

`R^ρ_{σμν}` is antisymmetric in the **last two** indices (μ,ν). **Sign convention**
(load-bearing for everything below): a sphere has *positive* curvature — verified
numerically, `R^θ_{φθφ} = +1` at the equator of the unit 2-sphere. Then

```
Ricci   R_{μν} = R^λ_{μλν}            (contract 1st & 3rd)
scalar  R      = g^{μν} R_{μν}
Einstein G_{μν} = R_{μν} − ½ R g_{μν}
```

### 2.2 Sectional curvature (`sectional_curvature`)

```
K(u,v) = R(u,v,v,u) / (⟨u,u⟩⟨v,v⟩ − ⟨u,v⟩²),   R(u,v,v,u) = R_{ασμν} u^α v^σ u^μ v^ν
```

with the first index lowered `R_{ασμν} = g_{αρ} R^ρ_{σμν}` and `⟨a,b⟩ = g_{ij}a^i b^j`
(`_dg_inner`). A degenerate plane (`|denominator| < EPSILON`) returns 0. For a
constant-curvature space form `K = K₀` on every plane; a radius-`r` sphere gives
`K = 1/r²`. **Pinned:** space-form `K=1` (axis + skew planes), radius-2 sphere `1/4`,
flat `0`, degenerate `0`.

### 2.3 Weyl conformal-curvature tensor (`weyl_tensor`)

The trace-free part of Riemann (conformally invariant), for `n ≥ 3`:

```
C_{ρσμν} = R_{ρσμν}
         − 1/(n−2) (g_{ρμ}R_{σν} − g_{ρν}R_{σμ} − g_{σμ}R_{ρν} + g_{σν}R_{ρμ})
         + R/((n−1)(n−2)) (g_{ρμ}g_{σν} − g_{ρν}g_{σμ})
```

Returns all-zero for `n ≤ 2` (the `1/(n−2)` factor guards it). **Pinned:** vanishes
for 3D and 4D space forms (conformally flat, Riemann ≠ 0), nonzero for a
non-space-form Riemann, and trace-free `g^{ρμ} C_{ρσμν} = 0`.

### 2.4 Geodesic deviation / Jacobi (`geodesic_deviation`)

```
D²J^ρ/dτ² = −R^ρ_{σμν} u^σ J^μ u^ν
```

(J and the second `u` occupy Riemann's antisymmetric pair). For a space form this
is `−(|u|² J − ⟨u,J⟩ u)`. **Pinned:** unit sphere `J⊥u → J'' = −J` (geodesics
converge), `J∥u → 0`, `|u|²` scaling, flat `0`, linear in `J`.

### 2.5 Parallel transport (`parallel_transport`)

```
dV^a/dt = −Γ^a_{μν} V^μ ẋ^ν     (RK4; Γ held constant for the whole path, like geodesic_rk4)
```

Linear in V (`dV/dt = M·V` for fixed `ẋ`). Metric-compatible: `⟨V,V⟩` is preserved.
**Pinned:** flat space leaves V unchanged; a unit-sphere latitude circle (θ=π/4)
preserves `⟨V,V⟩` and rotates the vector.

### 2.6 Exterior algebra (`wedge_*`, `hodge_star_2form_4d`)

Forms use the **reduced strictly-increasing basis**: in 4D a 1-form is `[0,1,2,3]`,
2-form `[01,02,03,12,13,23]`, 3-form `[012,013,023,123]`, 4-form `[0123]`.

```
(α∧β)_{i<j}     = α_i β_j − α_j β_i                         (wedge_1_1)
(ω∧α)_{i<j<k}   = ω_{ij}α_k − ω_{ik}α_j + ω_{jk}α_i          (wedge_2_1, 2∧1→3)
(β∧α)_{0123}    = β_{012}α_3 − β_{013}α_2 + β_{023}α_1 − β_{123}α_0   (wedge_3_1, 3∧1→4)
```

Graded antisymmetry `α∧β = (−1)^{pq} β∧α`, nilpotence `α∧α = 0` (odd degree),
repeated factor → 0. `hodge_star_2form_4d` dualises a 4D 2-form under
eta = diag(+1,-1,-1,-1); its `sign` argument is an overall multiplier on that
Lorentzian dual (+1 standard, -1 for the opposite signature convention), NOT a
Euclidean/Lorentzian selector — no value of it yields the Euclidean dual, whose
sign pattern differs per component rather than globally. `wedge_2_1` / `wedge_3_1` / the Hodge star are 4D-specific.

### References

- M. do Carmo — *Riemannian Geometry*, Birkhäuser, 1992.
- J. M. Lee — *Introduction to Riemannian Manifolds*, 2nd ed., Springer, 2018.
- R. M. Wald — *General Relativity*, Univ. of Chicago Press, 1984.
- C. Misner, K. Thorne, J. Wheeler — *Gravitation*, Freeman, 1973.

---

## 3. Catalogue index — where the rest of the equation material lives

hisab's other formula families are documented at their source (header comments)
and in the references below. This index keeps them findable from one place.

| Area | Formulas | Where |
|------|----------|-------|
| Quaternions / rotation | slerp, axis-angle, `q v q⁻¹`, to/from matrix | `quat.cyr`, `mat3.cyr` (`m3_from_quat`) |
| Transforms / projection | SRT compose, Euler orders, perspective/ortho, world↔screen | `transforms.cyr`, `mat4.cyr` |
| Geometry | 6 ray tests, closest-point, GJK/EPA simplex, MPR portal refinement | `geo.cyr`, `geo_advanced.cyr` (MPR since 3.3.0; `collision_core.cyr` before) |
| Collision algorithms | monotone-chain hull, ear-clipping, Bowyer-Watson in-circle predicate, sequential-impulse `Δλ = −(1+e)v_eff/m`, PGS/LCP | `collision_core.cyr`, `collision_mesh.cyr`, `linalg_ext.cyr` (`solve_pgs_checked`) |
| Calculus | Simpson / Gauss-Legendre nodes, Bezier/B-spline/NURBS bases, gradient/Jacobian/Hessian, Perlin/simplex, cell noise (Worley) | `calc.cyr`, `calc_ext.cyr`, `noise_simplex.cyr` |
| B-spline curves and surfaces | first and second derivatives of a quotient of splines (Piegl and Tiller, ch. 2 to 4), and upper bounds for the second ones on a Bezier patch with its linear part taken out | `bspline.cyr` |
| ODE | RK4, DOPRI45 / BDF-2..5 tableaux, symplectic (Verlet/Yoshida), SDE (Euler-Maruyama/Milstein) | `ode.cyr` (BDF coefficients verified in the threat-model) |
| Numerical LA | CSR, GMRES/BiCGSTAB, SVD (Golub-Kahan), eigen (power/Jacobi), Lyapunov, inertia | `linalg_ext.cyr`, `linalg_precision.cyr` |
| Number theory | extended GCD, totient, Möbius, CRT, Pollard-rho, `num_mulmod` (public since 3.3.0): exact to m = 2^63 − 1 in three tiers — direct product to 3037000500, Russian-peasant doubling to 2^62, a non-wrapping add-mod above; through 3.2.x the doubling loop ran at every modulus and wrapped above 2^62 | `num.cyr`, `num_ext.cyr` |
| Complex / physics | matrix exponential, Pauli/Dirac γ, einsum contraction | `complex.cyr`, `einsum.cyr` |
| Lie groups | U(1)/SU(2)/SU(3) generators, SO(3,1), SE(3)/SO(3) exp/log, adjoint, BCH | `lie.cyr`, `lie_ext.cyr` |
| Differential geometry | Christoffel → Riemann/Ricci/Einstein, sectional/Weyl curvature, geodesic deviation, parallel transport, exterior algebra | **§2 above** + `diffgeo.cyr` |
| Tensors | Kronecker δ, Minkowski η, Levi-Civita ε, einsum | `tensor.cyr`, `einsum.cyr` |
| Verified constants | `EPSILON_F64`, `F64_PI`, `F64_E`, BDF-5 coefficients (IEEE-754 verified) | [`../development/threat-model.md`](../development/threat-model.md) |

Module map and data flow: [`overview.md`](overview.md).
