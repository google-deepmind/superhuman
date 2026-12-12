# Cohen–Lenstra Heuristics

This directory contains results in arithmetic statistics obtained by Google
DeepMind's Superhuman Reasoning team in collaboration with the Cogentic team.

*   A [proof](average_5_torsion.pdf) that the average size of the 5-torsion
    subgroup in class groups of imaginary quadratic fields equals 2, as
    predicted by the Cohen–Lenstra heuristics.
*   A [proof](second_moment_3_torsion.pdf) that the second moment of the
    3-torsion in class groups of quadratic fields is bounded, showing in
    particular that 3 divides the class number of a positive proportion of
    both real and imaginary quadratic fields.

## Human–AI Collaboration

These papers were obtained by the Cogentic harness
([arXiv:2609.40324](https://arxiv.org/abs/2609.40324)) in collaboration with
Carlo Pagano (Google DeepMind and Concordia University). Both the initial
breakthrough and the subsequent advances were achieved by Cogentic, steered by
Pagano, who (also with the help of Aletheia 2, a sequel to
[arXiv:2602.10177](https://arxiv.org/abs/2602.10177)) found a flexible
generalization of Cogentic's concepts to guide it to these results. All work
used an internal version of Gemini 4 and was carried out as part of the
Discovery Strike effort, led by Thang Luong.

The Cogentic harness was built by Yang Cai, Vineet Gupta, Yanchen Jiang,
Christopher Liaw, Aranyak Mehta, Grigoris Velegkas, and Di Wang (Google Research
and Google DeepMind; Yang Cai is also affiliated with Yale University).

## Lean 4 Formalization

The Lean 4 formalizations of the main theorems of both papers (verified with no
custom axioms beyond Lean 4's standard kernel axioms `propext`,
`Classical.choice`, and `Quot.sound`) were obtained entirely by the Cogentic
harness. To keep the repository lightweight, both standalone Mathlib-only Lake
packages are distributed as release tarballs under the
[`cohen-lenstra-lean-v1`](https://github.com/google-deepmind/superhuman/releases/tag/cohen-lenstra-lean-v1)
GitHub Release:

*   **Average 5-torsion** (Lean `v4.33.1`, Mathlib commit
    `0df444a360eaa60ab8c11dca51a86af692955474`, 4,534 `.lean` files,
    ~3.87M LoC):
    [`cohen_lenstra_5_torsion.tar.gz`](https://github.com/google-deepmind/superhuman/releases/download/cohen-lenstra-lean-v1/cohen_lenstra_5_torsion.tar.gz)
    (SHA-256:
    `196f7f85a9b1f14df5cba214877a454edf187d3d9100b1d0b3f3517f47ecc99f`). Proves
    Theorem 1.1 and eq. (1.1) unconditionally
    (`Cl5ExactAsymptotic.thm_main_asymptotic`; note that
    `Cl5ExactAsymptotic.cor_d5_quintic_asymptotic` proves the rescaled limit
    rather than the classical global class field theory `D_5`-quintic
    bijection).
*   **Second moment of 3-torsion** (Lean `v4.33.0`, Mathlib commit
    `0df444a360eaa60ab8c11dca51a86af692955474`, 279 `.lean` files,
    ~151k LoC):
    [`cohen_lenstra_3_torsion_second_moment.tar.gz`](https://github.com/google-deepmind/superhuman/releases/download/cohen-lenstra-lean-v1/cohen_lenstra_3_torsion_second_moment.tar.gz)
    (SHA-256:
    `84e672e2158123f4f4e2695c616b0620e03ce07b8e44a54619a42357a5aaf315`). Proves
    the unconditional linear upper bound on the second moment of 3-torsion in
    imaginary quadratic class groups
    (`Cl3SecondMoment.cl3_second_moment_upper`, verified with
    `lake comparator`; covers imaginary quadratic fields only — the real
    quadratic case from the companion PDF is outside the Lean scope).
*   **Checksums:**
    [`SHA256SUMS`](https://github.com/google-deepmind/superhuman/releases/download/cohen-lenstra-lean-v1/SHA256SUMS).

### Verification

After unpacking an archive, verify it against upstream Mathlib:

```bash
# 5-torsion formalization
tar -xzf cohen_lenstra_5_torsion.tar.gz
cd cohen_lenstra_5_torsion
lake exe cache get
lake build
lake env lean check_axioms.lean

# 3-torsion second moment formalization
tar -xzf cohen_lenstra_3_torsion_second_moment.tar.gz
cd cohen_lenstra_3_torsion_second_moment
lake exe cache get
lake build Formal.Cl3SecondMoment.Challenge Formal.Cl3SecondMoment.Solution
lake env lean --stdin <<< $'import Formal.Cl3SecondMoment.Solution\n#print axioms Cl3SecondMoment.cl3_second_moment_upper'
# Optional: requires installing the separate `comparator` tool
lake comparator --config comparator.json
```

## License and disclaimer

Copyright 2026 Google LLC

All software is licensed under the Apache License, Version 2.0 (Apache 2.0); you
may not use this file except in compliance with the Apache 2.0 license. You may
obtain a copy of the Apache 2.0 license at:
https://www.apache.org/licenses/LICENSE-2.0

All other materials are licensed under the Creative Commons Attribution 4.0
International License (CC-BY). You may obtain a copy of the CC-BY license at:
https://creativecommons.org/licenses/by/4.0/legalcode

Unless required by applicable law or agreed to in writing, all software and
materials distributed here under the Apache 2.0 or CC-BY licenses are
distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND,
either express or implied. See the licenses for the specific language governing
permissions and limitations under those licenses.

This is not an official Google product.
