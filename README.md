# whitney-lean

A Lean 4 formalization of the basic notions around Whitney's inequality

    E_{n-1}(f; I) ≤ K ω_n(f; I),

where `f` is a real continuous function on `I`, `E_{n-1}(f; I)` is the error of
its best uniform approximation by polynomials of degree at most `n - 1`, and
`ω_n(f; I)` is its `n`th modulus of continuity on the whole set `I`.

The main results so far are two bounds for the third constant of the interval,

    W 3 ≤ 2 / 3    and    W 3 ≤ 239 / 360 = 2/3 - 1/360,

that is, `E_2(f) ≤ (239/360) ω_3(f)` for every continuous function `f` on `[0, 1]`.
Both are proved from the definitions (`W_three_le` in `WhitneyLean/Third.lean` and
`Chord.W_three_le` in `WhitneyLean/Chord.lean`).

**The finiteness of the constants for every order (Whitney's Theorem 1) is not
proved here.**

## Definitions

| Lean | Meaning |
| --- | --- |
| `diff n h f x` | the `n`th difference `∑ (-1)^j (n choose j) f(x + jh)` |
| `modulus n f I` | `ω_n(f; I)`, the supremum over all progressions in `I` |
| `bestApprox n f I` | `E_{n-1}(f; I)`; note the shift: degree less than `n` |
| `whitneyConst n I` | the smallest constant `K` for the set `I` |
| `W n`, `WStar n`, `WLine n` | the constants of `[0, 1]`, `[0, ∞)` and the line; Whitney's `K_n`, `K_n^*`, `K_n^{**}` |

The last four take values in `[0, ∞]`, so they are defined without knowing that
they are finite.

## What is proved

* `diff_eq_fwdDiff`: comparison with the iterated forward difference of Mathlib.
* `diff_polynomial`: `n`th differences of polynomials of degree less than `n` vanish.
* `modulus_sub_polynomial`, `bestApprox_sub_polynomial`: such polynomials change neither side.
* `modulus_le_of_abs_le`: `ω_n(f) ≤ 2^n sup |f|`.
* `modulus_comp_affine`, `bestApprox_comp_affine`: affine invariance.
* `isWhitneyBound_whitneyConst`: if the smallest constant is finite, it is attained.
* `whitneyConst_Icc`, `whitneyConst_Ici`, `whitneyConst_Iic`: the constant is the same
  for all bounded intervals, and the same for all half-lines.
* `whitneyConst_one`: the first constant is `1/2` on every set with at least two
  points. In particular `W 1 = WStar 1 = WLine 1 = 1/2`.
* `WStar_le_W`, `WLine_le_WStar`: Whitney's Theorem 2, `WLine n ≤ WStar n ≤ W n` for
  every `n`. The proof is by compactness and does not use the finiteness of the constants.
* `exists_best_polynomial`: a polynomial of best approximation exists on `[0, 1]`.
* `alternation`: Chebyshev's theorem. The error of best approximation by polynomials of
  degree less than `n` on a compact set takes the values `a` and `-a` alternately at
  `n + 1` points.
* `W_three_le`: `W 3 ≤ 2/3`. Hence also `WStar_three_le`: `WStar 3 ≤ 2/3`.
* `Contacts.bound_iff`: a number bounds `W 3` if and only if it bounds the deviation of all
  normalized functions with four alternating contacts.
* `Chord.dyadic_chord`: the convexity estimate for the values at `p, 2p, 4p, …`.
* `Chord.W_three_le`: `W 3 ≤ 239/360`.

## Checking

Install [elan](https://github.com/leanprover/elan) and run

    lake exe cache get
    lake build
    lake env lean Audit.lean

The last command lists the axioms used. They are the standard ones: `propext`,
`Classical.choice` and `Quot.sound`. The versions of Lean and Mathlib are fixed
in `lean-toolchain` and `lakefile.toml` (4.37.1).

## Citation

Version 0.1.0 is archived on Zenodo: A. Solyanik, *A Lean 4 formalization of the bound
2/3 for the third Whitney constant*, 2026,
[doi:10.5281/zenodo.25697945](https://doi.org/10.5281/zenodo.25697945).

## References

* H. Whitney, *On functions with bounded nth differences*, J. Math. Pures Appl. (9) 36 (1957), 67–95.
* A. Solyanik, *On the third Whitney constant*, Zenodo (2026),
  [doi:10.5281/zenodo.25446132](https://doi.org/10.5281/zenodo.25446132).
* A. Solyanik, *An Improved Upper Bound for the Third Whitney Constant*, Zenodo (2026),
  [doi:10.5281/zenodo.25699634](https://doi.org/10.5281/zenodo.25699634). The bound `239/360`.
* A. Solyanik, *All Whitney constants W_n are bounded by W_3, and W_3 < 2/3*,
  Zenodo (2026), [doi:10.5281/zenodo.25567195](https://doi.org/10.5281/zenodo.25567195).

The Lean code was written with the help of Claude (Anthropic).
