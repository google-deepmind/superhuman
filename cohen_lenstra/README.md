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
custom axioms beyond Lean 4's standard axioms) were obtained entirely by the
Cogentic harness. The Lean 4 code will be added here shortly.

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
