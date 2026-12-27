# Exponential bit growth in fractal excitations: A proof of Perković and Placke’s observation

**Authors:** Haobo Ma, Wenlin Zhang

We prove the observation of Perković and Placke (arXiv:2612.00406v1, §2.2, Remark 2.11, p. 12) by counting disjoint segments of paths of flipped bits on the infinite square lattice. At recursion level r, every finite configuration with the prescribed syndrome has at least c 2^r flips for all large r. A sharp bound accounts for each cluster of violated checks. For the explicit family we obtain the sharper order Θ(r^k λ^r), where k is a nonnegative integer and 2 ≤ λ ≤ 4.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25670268](https://doi.org/10.5281/zenodo.25670268)
- Concept DOI: [https://doi.org/10.5281/zenodo.25670267](https://doi.org/10.5281/zenodo.25670267)
- License: CC-BY-4.0
- Version: 1
- Mathesis record: [perkovic-placke-2026-remark-2-11](https://mathesis-omega-research.apps.chrono-ai.fun/papers/perkovic-placke-2026-remark-2-11?version=1)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Exponential bit growth in fractal excitations: A proof of Perković and Placke’s observation. Mathesis, version 1. https://doi.org/10.5281/zenodo.25670268

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/490229878638df6830fa07b4d9715cd88927c930/D5/S1/Dynamics/Symbolic/FractalExcitation/LogWeight.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/490229878638df6830fa07b4d9715cd88927c930/D5/S1/Dynamics/Symbolic/FractalExcitation/LogWeight.lean) | No public receipt |
| Theorem (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/490229878638df6830fa07b4d9715cd88927c930/D5/S1/Dynamics/Symbolic/FractalExcitation/LogWeight.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
