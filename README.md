# Continuous Independence, Covering, Chromatic Bounds, Planar Colourability, and Treewidth on Metric Graphs $\Gamma(G)$ (`ARXC-30147`, §§3.1–3.4)

[![Verify Lean 4 Proof and Python Suite](https://github.com/sntntHb/arxc-30147-continuous-chromatic-bounds-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/arxc-30147-continuous-chromatic-bounds-lean4/actions/workflows/verify.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24730091.svg)](https://doi.org/10.5281/zenodo.24730091)

**Author:** `sntntHb <sntntHb@users.noreply.github.com>`  
**Target Problem:** `ARXC-30147` — A. Grigoriev and K. Faulkner, *"Combinatorial properties of continuous graphs: A survey of challenges, solutions and open problems"* (`arXiv:2501.14554v2`), **Sections 3.1.3, 3.2.1, 3.2.4, 3.3.2, 3.3.3, and 3.4**.  
**Zenodo Concept DOI (all versions):** [`10.5281/zenodo.24730091`](https://doi.org/10.5281/zenodo.24730091)  
**Zenodo Version DOI (`v2.0.0`, latest):** [`10.5281/zenodo.24741659`](https://doi.org/10.5281/zenodo.24741659) ([record](https://zenodo.org/records/24741659))  
**Zenodo Version DOI (`v1.0.0`):** [`10.5281/zenodo.24730092`](https://doi.org/10.5281/zenodo.24730092) ([record](https://zenodo.org/records/24730092))

## Resolved Results & Scope (37 Kernel-Checked Lean 4.36.0 Theorems)

1. **§3.1.3 Continuous Independence Number $\alpha_r(\Gamma(G))$ (5 theorems):** $\alpha_r \le n$ for $r > \frac{1}{2}$; explicit $\frac{1}{3}$-approximation equivalence with discrete $\alpha(G)$ for $r \in (\frac{1}{2}, 1]$ (`alpha_r_third_approx_half_to_one`); exact incidence-clique ($r \in (1, \frac{5}{4}]$) and pendant-gadget reductions for $r > \frac{5}{4}$ (`pendant_alpha_r_exact`, `subdiv_pendant_alpha_r_exact`).
2. **§3.2.1 Continuous Gallai Bounds & Exact Small-$r$ Values (9 theorems):** $\alpha_r + \beta_r \le 2n$ for $r > \frac{1}{2}$ with equality on $\overline{K}_n$; interval sum inequalities; exact $r = \frac{1}{2k}$ bounds for $\beta_r$ and $\alpha_r$, culminating in `small_r_complete_exact` on $K_n$ ($n \ge 3, k \ge 1$).
3. **§3.2.4 Continuous Covering Number $\beta_r(\Gamma(G))$ Factor-2 Equivalence (4 theorems):** Exact $r$-covering reduction from dominating sets via $k$-pendant gadgets (`pendant_beta_int_exact`, `beta_r_domset_half_to_two`, `beta_r_domset_ge_two`), yielding deterministic factor-2 equivalence `beta_r_domset_factor2` for all $r > \frac{1}{2}$ (complementing APX-hardness / $\ln n$-hardness from Dominating Set).
4. **§3.3.2 Planar $(\frac{1}{2}, 3)$-Colourability & Sharp Triangulation Lower Bound (5 theorems):** General sufficient criterion `(A1)–(A3)` (`criterion_A1_A3_implies_half_three`), constructive $(\frac{1}{2}, 3)$-colourings for all planar $3$-trees / Apollonian networks (`planar3tree_half_three`), the paper's $K_4^+$ gadget (`paper_K4_plus_half_three`, $n=8$), and the icosahedron (`icosahedron_half_three`, $n=12$), plus the sharp Euler bipartite triangulation lower bound showing every planar triangulation on $n \ge 5$ vertices requires $\chi_{1/2}(\Gamma(G)) \ge 3$ (`planar_triangulation_needs_three`; $K_4$ is $(\frac{1}{2}, 2)$-colourable, so $n = 5$ is sharp).
5. **§3.3.3 Continuous Chromatic Bounds, Tightness & Inapproximability (13 original theorems preserved intact):** Midpoint & Forest Structure Lemma, $c = 1$ characterization ($\Delta(G) \le 1$), $c = 2$ Quadrant Bijection ($\chi \le 4$), universal factor-3 equivalence $\frac{1}{3}(\chi(G)+1) \le \chi_{1/2}(\Gamma(G)) \le \chi(G)$ ($n^{1-\varepsilon}$ NP-hardness via Zuckerman 2007), $K_{m,\dots,m}$ exact tightness family, Turán–forest edge bound, exception-free Continuous Brooks Theorem ($\chi_{1/2}(\Gamma(G)) \le \Delta(G)$ and $K_{2r}$ exact value $r$), and arboricity/degeneracy upper bounds.
6. **§3.4 Continuous $r$-Brambles & Treewidth (1 theorem):** For every finite simple graph $G$ with at least one edge and every rational $r > 0$, `continuous_bramble_unbounded_of_edge` proves existence of an arbitrary-order $m$ $r$-bramble on $\Gamma(G)$ hit by no discrete set of $< m$ points, separating continuous bramble order from finite discrete treewidth.

**Explicit Scope Exclusion:** Two sub-problems in `arXiv:2501.14554v2` are explicitly **not** claimed resolved in full generality:
- $\alpha_r(\Gamma(G))$ complexity/approximability in the intermediate open band $r \in (1, \frac{5}{4}]$ (for general graphs);
- Arbitrary $4$-chromatic planar triangulations outside conditions `(A1)–(A3)` and planar $3$-trees.

## Files

- [`ContinuousChromaticBounds.lean`](ContinuousChromaticBounds.lean): Zero-import Lean 4.36.0 formalization of all 37 theorems (`{propext, Classical.choice, Quot.sound}` only, independently checked by `leanchecker`).
- [`verify_continuous_chromatic.py`](verify_continuous_chromatic.py): Pure Python stdlib (`fractions.Fraction`) 9-suite exact geodesic and continuous-interval verification suite.
- [`PROOF.md`](PROOF.md): Complete human-readable proof writeup covering §§3.1–3.4 and explicit scope.
- [`paper/continuous_chromatic_bounds.tex`](paper/continuous_chromatic_bounds.tex): Complete LaTeX manuscript.

## Quick Verification

```bash
lean --version            # Lean (version 4.36.0)
lean ContinuousChromaticBounds.lean
python3 verify_continuous_chromatic.py
```

## License

MIT License — see [`LICENSE`](LICENSE).
