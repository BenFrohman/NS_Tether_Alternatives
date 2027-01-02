# NS_Tether_Alternatives

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24810457.svg)](https://doi.org/10.5281/zenodo.24810457)

[![Kernel certificate](https://github.com/BenFrohman/./actions/workflows/kernel-certificate.yml/badge.svg?branch=main)](https://github.com/BenFrohman/./actions/workflows/kernel-certificate.yml) [![Layout and headers](https://github.com/BenFrohman/./actions/workflows/layout.yml/badge.svg?branch=main)](https://github.com/BenFrohman/./actions/workflows/layout.yml) [![Lean header](https://github.com/BenFrohman/./actions/workflows/lean-header.yml/badge.svg?branch=main)](https://github.com/BenFrohman/./actions/workflows/lean-header.yml) [![Lean CI](https://github.com/BenFrohman/./actions/workflows/lean.yml/badge.svg?branch=main)](https://github.com/BenFrohman/./actions/workflows/lean.yml) [![Paper](https://github.com/BenFrohman/./actions/workflows/paper.yml/badge.svg?branch=main)](https://github.com/BenFrohman/./actions/workflows/paper.yml) [![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE) [![ORCID](https://img.shields.io/badge/ORCID-0009--0006--7068--3718-brightgreen.svg)](https://orcid.org/0009-0006-7068-3718)

Author: [Benjamin Stanley Frohman](https://orcid.org/0009-0006-7068-3718) (ORCID 0009-0006-7068-3718). Licensed under [Apache-2.0](LICENSE); see [NOTICE](NOTICE) and [CITATION.cff](CITATION.cff).


Exploratory Lean formalizations and papers for alternative tether designs.

**Author:** Benjamin Stanley Frohman  
Exploratory Lean 4 formalizations and notes for alternative tether designs.

## Tracks

1. **A-posteriori route**  
   Estimates moved outside the bracket and applied to solutions of the unmodified classical 3D incompressible Navier–Stokes equations. Geometric layer (symmetric TetherKernel, C2, route-2 canonicity) remains as motivation. Analytic bounds stay named open assumptions until discharged from upstream classical results.

2. **+κ (anti-damping) option**  
   Sign of the correction flipped to +κ. The quadratic form becomes positive-semidefinite. Under the same C2 + symmetry the contribution to ˙M remains identically zero. If the obstruction were removed the term would accelerate growth. Included for completeness of the algebraic picture.

## Clay / blow-up criteria

Any future result that produces a Beale–Kato–Majda-type criterion or a global bound is conditional on the remaining analytic hypotheses. No unconditional regularity theorem is asserted here.

## Authorship

All original mathematics by Benjamin Stanley Frohman. Lean encoding assistance disclosed only in commit messages or PR bodies when used; never as Co-authored-by.

## Workflow and audit discipline

Every change to `main` follows the same checks:

1. **Green build.** `lake build` finishes with no errors.
2. **Standard axioms only.** `#print axioms` on each certificate lists only `propext`, `Classical.choice` and `Quot.sound`. Any `sorryAx` or user `axiom` fails the audit and must be listed by name and location.
3. **Open assumptions are visible.** Each analytic input that is not yet proved appears as an explicit hypothesis in a theorem statement, never as a hidden `axiom` or a `sorry`.
4. **No `sorry` on the geometric layer.** The bracket, kernel and Gâteaux files build with zero `sorry` warnings.
5. **Paper matches the code.** After each green push, a Zenodo paper is published that lists exactly the machine-checked certificates and the open assumptions of that commit, and nothing more.

Licensing: code is Apache-2.0 (`LICENSE`); papers and notes are CC-BY-4.0 (`LICENSE-CC-BY-4.0`).
Copyright (c) 2026 Benjamin Stanley Frohman.

### Current audit (2026-11-04)

- `NonSymmetric/NonSymmetricTether.lean` compiles against Mathlib (checked with `lake env lean` from a Mathlib project). `nonSymmetricTetherKernel_diag` uses standard axioms only. There is no `sorry` and no `axiom`.
- This repo has no lakefile yet. `TrajectoryDistinction.lean` imports `NS_Millennium_Proof` and only builds inside that project.
- Open item inherited from NS_Millennium_Proof: δH = ψ, not u, in the vorticity pairing (see `paper/NS_Tether_Alternatives.pdf`).

## Status of the Lean files (2026-11-16)

The repository has a `lakefile.lean`, `lean-toolchain` and `lake-manifest.json`, pinned to Lean `v4.30.0-rc1` and Mathlib `v4.30.0-rc1` (the same pin as BenFrohman/ns-tether-conditional-regularity-lean). CI (`.github/workflows/lean.yml`) runs `lake build`, a no-sorry/axiom token scan and a `#print axioms` audit on every push and pull request.

- `NonSymmetric/NonSymmetricTether.lean` is built. It defines an experimental non-symmetric kernel and proves one theorem, `nonSymmetricTetherKernel_diag` (the diagonal `B(F,F)` vanishes), using only `propext`, `Classical.choice` and `Quot.sound`.
- `TrajectoryDistinction.lean` is built. It imports `NS_Millennium_Proof.Modules.ArnoldGeometric`, pinned by `lakefile.lean` to NS_Millennium_Proof commit `aa04c4feec0813c16778a016dc793dc9c542e6bd`. It contains two type definitions and no theorems.
- `non_symmetric/NonSymmetricTether.lean` is built (Lake target `NonSymmetricC2`, revised 2026-11-23). It defines the projection `Π_u v = v - (⟨v,u⟩/⟨u,u⟩) u` and proves `Pi_u_self` (`Π_u u = 0`) and `T_on_H` (the kernel vanishes when its first slot is `Π_u δH` with `δH = u`). `T_on_H` was previously an `axiom` in a file that did not elaborate; it is now a theorem. It follows from `Π_u u = 0` alone, so it holds for any kernel whose first slot is pre-projected by `Π_u` and gives no damping or regularity bound.

Across all tracked Lean files there are 0 `sorry`s, 0 `axiom`s and 3 theorems. A kernel check says only that Lean accepts these definitions and proofs; it does not say they match the intended mathematics.

## Citation

Cite this work with [`CITATION.cff`](CITATION.cff) (GitHub's "Cite this repository" button). There is no Zenodo record for this repository.

## License and copyright

Code is licensed under the Apache License, Version 2.0 (see [`LICENSE`](LICENSE) and [`NOTICE`](NOTICE)). Papers and notes are licensed under CC-BY-4.0 (see [`LICENSE-CC-BY-4.0`](LICENSE-CC-BY-4.0)).

© 2026 Benjamin Stanley Frohman.
