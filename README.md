# Undecidability of Cyclic Purity and RD-Purity (`FORM-20821`, Problem 11.12, Lean 4)

[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542622.svg)](https://doi.org/10.5281/zenodo.25542622)
[![Dependencies](https://img.shields.io/badge/Dependencies-Init--only-brightgreen.svg)](DecidingPurityUndecidable.lean)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Unsolved Science PR #4996](https://img.shields.io/badge/Unsolved%20Science-PR%20%234996-purple.svg)](https://github.com/Okidoki9903/unsolved-science/pull/4996)

Machine-checked standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) negative resolution of **Problem 11.12 (Deciding Purity Algorithmically)** from:

> R. J. Pandey and A. K. Pandey, *Purity in Module Theory and Its Relatives: A Survey of Foundations, Recent Advances and Open Problems*, *Scholars Journal of Physics, Mathematics and Statistics* 13(10) (2026), 331–349, DOI `10.36347/sjpms.2026.v13i10.002` (catalog ID `FORM-20821`).

## Problem Statement (Problem 11.12)

> Let $R$ be a polynomial ring over a computable field, $M$ a finitely generated $R$-module and $N \le M$ a finitely generated submodule. Is there an algorithm that decides whether $N$ is cyclically pure, or RD-pure, in $M$?

**Verdict:** **No** — for both cyclic purity and RD-purity, already over the two-variable polynomial ring $`R = K_H[x, y]`$.

## Main Results

We construct an explicit computable characteristic-$0$ field $`K_H = \mathbb{Q}(\{\sqrt{p_e} : e \in H\})`$ (where $H \subseteq \mathbb{N}$ is the diagonal halting set for Kleene partial recursive functions and $`p_0 < p_1 < \dots`$ are the rational primes) and a uniform family of finitely generated $`K_H[x, y]`$-modules $`M_n`$ (of $`K_H`$-dimension $7$) with cyclic submodules $`N_n \le M_n`$ (of $`K_H`$-dimension $3$) such that for every $n \in \mathbb{N}$:

$$
N_n \text{ is cyclically pure in } M_n \iff N_n \text{ is RD-pure in } M_n \iff p_n \notin (K_H)^2 \iff n \notin H.
$$

Consequently:

1. No Kleene partial recursive algorithm decides whether a finitely generated submodule $N \le M$ of a finitely generated $`K_H[x, y]`$-module $M$ is **cyclically pure** in $M$ (`no_algorithm_deciding_cyclic_purity`).
2. No Kleene partial recursive algorithm decides whether a finitely generated submodule $N \le M$ of a finitely generated $`K_H[x, y]`$-module $M$ is **RD-pure** in $M$ (`no_algorithm_deciding_rd_purity`).

## Repository Contents

- [`DecidingPurityUndecidable.lean`](DecidingPurityUndecidable.lean): Standalone pure Lean 4 (`v4.36.0`, `Init`-only, 3,784 lines, zero external imports, zero custom axioms) formalizing all algebraic structures, the bivariate polynomial ring $K[x, y]$, the 7-dimensional module $`M_a`$ and cyclic submodule $`N_a`$, the exact cyclic-purity/RD-purity equivalence, the rational field $\mathbb{Q}$, primality and Euclid's lemma, the computable square-root tower field $`K_H`$ with Kummer independence, Kleene partial recursive functions with halting undecidability, and the two main undecidability theorems.
- [`lean-toolchain`](lean-toolchain): `leanprover/lean4:v4.36.0`.
- [`verify_all.py`](verify_all.py): Portable Python 3 stdlib-only verification script running live Lean 4 compilation, `#print axioms` auditing, independent algebraic/tower/computability tests, and static hygiene checks.
- [`REPORT.md`](REPORT.md): Full technical report with novelty audit, mathematical proof, and axiom audit table.
- [`LICENSE`](LICENSE): MIT License.

## Verification

```bash
lean DecidingPurityUndecidable.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542622](https://doi.org/10.5281/zenodo.25542622)
- **Concept DOI (all versions):** [10.5281/zenodo.25542621](https://doi.org/10.5281/zenodo.25542621)
- **Zenodo Record:** https://zenodo.org/record/25542622
