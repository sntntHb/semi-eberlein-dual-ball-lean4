# Semi-Eberlein Inheritance for Dual Unit Balls of $C(K)$ Spaces and $C(K_\rho)$ (`arXiv:2402.18442v3`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4719](https://img.shields.io/badge/unsolved--science-PR%20%234719-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4719)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990824.svg)](https://doi.org/10.5281/zenodo.24990824)
[![Verify Lean 4](https://github.com/sntntHb/semi-eberlein-dual-ball-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/semi-eberlein-dual-ball-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization resolving the **$C(K_\rho)$ question of Problem 7.4(3)** from P. Hájek and T. Russo, *Norming Markushevich bases: recent results and open problems* (`arXiv:2402.18442v3`, 2024–2025; *Pure and Applied Functional Analysis*, Vol. 10, No. 4, pp. 825–857, 2025).

> **Problem 7.4(3).** Are the dual balls of $C([0,\omega_1])$ or $C(K_\rho)$ semi-Eberlein?

**Answer for $C(K_\rho)$ — Yes.** We establish two general inheritance theorems for dual unit balls of $C(K)$ spaces and deduce the $C(K_\rho)$ case as a direct corollary:

1. **Theorem 1 (`dual_ball_semi_eberlein`):** For every semi-Eberlein compactum $K$, the weak-star dual unit ball $(B_{C(K)^{\ast}}, w^{\ast})$, as well as $(P(K), w^{\ast})$, is semi-Eberlein. Scaling $e : K \hookrightarrow [-1, 1]^\Gamma$ to $\tilde{e} = \frac{1}{2} e : K \hookrightarrow [-\frac{1}{2}, \frac{1}{2}]^\Gamma$ ensures that scaled monomials $f_m(x) = \prod_{\gamma} \tilde{e}(x)(\gamma)^{m(\gamma)}$ map $K \cap c_0(\Gamma)$ into $c_0(\mathbb{N}^{(\Gamma)})$ (`monomial_eval_inC0`), while Stone–Weierstrass, Banach–Alaoglu, and Hahn–Banach separation on $M_0 = \text{conv}\{\pm \delta_x : x \in D\}$ (`M0_is_1_norming`) yield the semi-Eberlein embedding.
2. **Theorem 2 (`dual_ball_c00_semi_eberlein`):** For every compact $K \subseteq \{0, 1\}^\Gamma$ with $K \cap c_{00}(\Gamma)$ dense in $K$, $(B_{C(K)^{\ast}}, w^{\ast})$ embeds homeomorphically into $[-1, 1]^{[\Gamma]^{<\omega}}$ with a dense set of finitely supported ($c_{00}$) vectors via square-free monomials (`squarefree_eval_inC00`).
3. **Corollary 3 (`FSet_isFinite`, `dual_ball_K_rho_c00_semi_eberlein`, `dual_ball_K_rho_semi_eberlein`):** From the ordinal metric axioms $\rho 3$ and $\rho 4$ of Proposition 4.7, every generator $F_n(\alpha)$ of $K_\rho$ satisfies $|F_n(\alpha)| \le n + 1$, hence $(B_{C(K_\rho)^{\ast}}, w^{\ast})$ is semi-Eberlein and embeds into $[-1, 1]^{[\omega_1]^{<\omega}}$ with a dense $c_{00}$ subset.

*Scope note:* The companion question in Problem 7.4(3) for $C([0,\omega_1])$ remains open, and Problem 5.10 (open PR `#2990`) is not touched.

## Repository Contents

- [`SemiEberleinDualBall.lean`](SemiEberleinDualBall.lean) — Standalone pure Lean `4.36.0` formalization (2,569 lines, 8 exported theorems, standard axioms `[propext, Classical.choice, Quot.sound]`).
- [`REPORT.md`](REPORT.md) — Full mathematical proof, prior-art audit, and axiom table.
- [`verify_all.py`](verify_all.py) — Portable stdlib-only verification script (hygiene check, Lean 4 compilation and `#print axioms` audit, and independent computational checks).

## Quick Verification

```bash
python verify_all.py
```

Expected result: exit code `0`, zero warnings, all 8 exported theorems verified with standard axioms only.
