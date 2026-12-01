# Continuous Chromatic Bounds on Metric Graphs $\Gamma(G)$ (`ARXC-30147`, Section 3.3)

[![Verify Lean 4 Proof and Python Suite](https://github.com/sntntHb/arxc-30147-continuous-chromatic-bounds-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/arxc-30147-continuous-chromatic-bounds-lean4/actions/workflows/verify.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24730091.svg)](https://doi.org/10.5281/zenodo.24730091)

**Author:** `sntntHb <sntntHb@users.noreply.github.com>`  
**Target Problem:** `ARXC-30147` — A. Grigoriev and K. Faulkner, *"Combinatorial properties of continuous graphs: A survey of challenges, solutions and open problems"* (`arXiv:2501.14554v2`), **Section 3.3 ("Approximability and bounds", lines 214–216)**.  
**Zenodo Concept DOI (all versions):** [`10.5281/zenodo.24730091`](https://doi.org/10.5281/zenodo.24730091)  
**Zenodo Version DOI (`v1.0.0`):** [`10.5281/zenodo.24730092`](https://doi.org/10.5281/zenodo.24730092) ([record](https://zenodo.org/records/24730092))

## Resolved Results & Scope

1. **Lemma 1 (Midpoint and Forest Structure Theorem):** Every valid $(\frac{1}{2}, c)$-colouring partitions vertices and edges into $c$ independent vertex-ball sets $V_i$ and $c$ $1$-degenerate edge-ball forests $E_i$ disjoint from $V_i$.
2. **Theorem 1A ($c = 1$ Characterization):** $\chi_{1/2}(\Gamma(G)) \le 1 \iff \Delta(G) \le 1$.
3. **Theorem 1B ($c = 2$ Quadrant Bijection):** $\chi_{1/2}(\Gamma(G)) \le 2 \implies \chi(G) \le 4$; consequently $\chi(G) > 4 \implies \chi_{1/2}(\Gamma(G)) \ge 3$ (e.g. $K_5$).
4. **Theorems 1C & 1D (Universal Bounds):** $\frac{1}{3}(\chi(G) + 1) \le \chi_{1/2}(\Gamma(G)) \le \chi(G)$ for all $c \ge 1$.
5. **Theorem 1E (Exact Tightness Family):** $\chi_{1/2}(\Gamma(K_{m,\dots,m})) = k = \chi(K_{m,\dots,m})$ for all $k \ge 2$ and $m \ge \max(2, k - 1)$.
6. **Theorem 2 (Inapproximability Resolution):** By the deterministic factor-3 equivalence and Zuckerman (2007, Theorem 1.2), approximating $\chi_{1/2}(\Gamma(G))$ within $n^{1 - \varepsilon}$ is NP-hard for every $\varepsilon > 0$.
7. **Theorem 3A (Turán–Forest Edge Bound):** $2cm \le (c - 1)n^2 + 2c^2(n - 1)$.
8. **Theorem 3B (Exception-Free Continuous Brooks Theorem):** $\chi_{1/2}(\Gamma(G)) \le \Delta(G)$ for all $\Delta(G) \ge 2$ (odd cycles $C_{2k+1}$ take $2$ colours; $K_{\Delta+1}$ takes at most $\Delta$ colours, and $K_{2r}$ takes $r = \lceil n/2 \rceil$).
9. **Theorem 3C (Arboricity & Degeneracy Upper Bounds):** $\chi_{1/2}(\Gamma(G)) \le \min(2\Upsilon(G), d(G) + 1)$.

**Explicit Scope Exclusion:** This repository covers Section 3.3 chromatic bounds and inapproximability results only. It does **not** claim resolution of the planar $(\frac{1}{2}, 3)$-colourability upper bound conjecture (§3.3.2) or continuous treewidth (§3.4).

## Files

- [`ContinuousChromaticBounds.lean`](ContinuousChromaticBounds.lean): Zero-import Lean 4.36.0 formalization of all theorems (`{propext, Classical.choice, Quot.sound}` only).
- [`verify_continuous_chromatic.py`](verify_continuous_chromatic.py): Pure Python stdlib (`fractions.Fraction`) exact geodesic and continuous-interval verification suite.
- [`PROOF.md`](PROOF.md): Complete human-readable proof writeup.
- [`paper/continuous_chromatic_bounds.tex`](paper/continuous_chromatic_bounds.tex): LaTeX manuscript.

## Quick Verification

```bash
lean --version            # Lean (version 4.36.0)
lean ContinuousChromaticBounds.lean
python3 verify_continuous_chromatic.py
```

## License

MIT License — see [`LICENSE`](LICENSE).
