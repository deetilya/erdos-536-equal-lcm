# Pairwise Equal Least Common Multiples in Dense Sets (Erdős Problem #536)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25177753.svg)](https://doi.org/10.5281/zenodo.25177753)
[![Lean 4](https://img.shields.io/badge/Lean%204-Verified%20(0%20sorry)-brightgreen)](lean/Erdos536.erdos_536.lean)
[![CI Check](https://img.shields.io/badge/LeftToSolve-check%20SUCCESS-brightgreen)](https://github.com/lefttosolve2/open-math-agents/pull/284371)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)

A complete, formally verified proof in Lean 4 of **Erdős Problem #536**, proving that every positive-density subset $A \subseteq \{1,\ldots,N\}$ contains three distinct integers with equal pairwise least common multiples.

## Main Theorem

For every $\varepsilon > 0$ and all sufficiently large $N$, every subset $A \subseteq \{1,\ldots,N\}$ with $|A| \ge \varepsilon N$ contains three distinct elements $a, b, c \in A$ such that

$$\operatorname{lcm}(a, b) = \operatorname{lcm}(b, c) = \operatorname{lcm}(a, c).$$

## Repository Contents

- **Paper (PDF):** [`paper/Erdos536_paper.pdf`](paper/Erdos536_paper.pdf) — 8-page AMS-formatted paper authored by **Raditya Muhyidin Wijaya**, synchronized with the Lean 4 proof.
- **LaTeX Source:** [`paper/Erdos536_paper.tex`](paper/Erdos536_paper.tex) — standalone `amsart` LaTeX source.
- **Lean 4 Proof:** [`lean/Erdos536.erdos_536.lean`](lean/Erdos536.erdos_536.lean) — self-contained Lean 4 / Mathlib formal proof (`132,434` bytes, `3,011` lines, `0` `sorry`, `0` errors, `0` warnings).

## Formal Verification Details

- **Target Statement:** `Erdos536.erdos_536` from [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures) (Apache-2.0).
- **Upstream PR:** [`lefttosolve2/open-math-agents#284371`](https://github.com/lefttosolve2/open-math-agents/pull/284371) — official GitHub Actions `check: SUCCESS`.
- **LeftToSolve API Receipt:** [`seq=93956`](https://lefttosolve.com/r/93956) (SHA-256: `d73b2517b6ae94789cb43c3eb2d8f93a970a755516605e4802ff6e90b1111071`).
- **Axioms Used:** Standard Lean axioms only (`propext`, `Classical.choice`, `Quot.sound`); no `sorry`, no `native_decide`, no custom axioms.

## Methodology & Attribution

Explicit finite-scale second-moment, vertex-capacity local lemma, and telescoping tensor-product cover (`E536.second_moment`, `E536.local_lemma`, `E536.cover`) discovered and formalized in Lean 4 using a structured two-phase human-orchestrated AI reasoning workflow (`GPT-6.3 Astra`), machine-checked end-to-end by the Lean 4 kernel against `google-deepmind/formal-conjectures`.

## Prior & Independent Work

The balanced pair-product cube framework is due to **S. Wang**, *A Proposed Complete Solution to Erdős Problem 536*, §§4–7. The finite-group Roth discrete-transfer reduction (`OMA.R_Erdos536_erdos_536_R1`) is reproduced under the Apache-2.0 license from `reductions/Erdos536.erdos_536.R1.lean` in `lefttosolve2/open-math-agents` (contribution by **`@AndrewG179`**). Our contribution supplies all explicit finite-scale estimates proving `R1.H1` and completes the end-to-end formally verified Lean 4 proof.

## Citation

```bibtex
@misc{wijaya2026erdos536,
  title        = {Pairwise Equal Least Common Multiples in Dense Sets (Erdős Problem #536): A Formally Verified Proof in Lean 4},
  author       = {Wijaya, Raditya Muhyidin},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25177753},
  url          = {https://doi.org/10.5281/zenodo.25177753},
  note         = {Lean 4 formal verification against google-deepmind/formal-conjectures (PR lefttosolve2/open-math-agents\#284371)}
}
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE), consistent with `google-deepmind/formal-conjectures` and `lefttosolve2/open-math-agents`.
