# Quantum Structure in Finite Systems

**Paper 5 of the [Admissibility Physics Framework](https://admissibilityphysics.com)**, by Ethan S. Brooke

[Paper, version 3.0 (PDF)](paper/Paper_5_Quantum_Structure_in_Finite_Systems_v3.0.pdf) · [Technical Supplement, version 8.6 (PDF)](paper/Paper_5_Quantum_Structure_in_Finite_Systems_Supplement_v8.6.pdf) · [Proofs in Lean 4](Lean/README.md) · [For reviewers](REVIEWERS_GUIDE.md)

[![Check the proofs](https://github.com/Ethan-Brooke/APF-Paper-5-Quantum-Structure-in-Finite-Systems/actions/workflows/build.yml/badge.svg)](https://github.com/Ethan-Brooke/APF-Paper-5-Quantum-Structure-in-Finite-Systems/actions/workflows/build.yml)

Quantum mechanics describes a system by complex vectors, operators and traces. These postulates agree with experiment to a great accuracy, and they are remote from what is done in a laboratory. There a system is prepared, something is done to it, a question is put to it, and results are compared. The paper states conditions on such comparisons, operations and answers that are sufficient for the formalism of quantum mechanics, for systems with finitely many levels, and determines which part of it each condition supplies.

## The conditions and what they give

| | Condition | What it supplies |
|---|---|---|
| 1 | **Comparison.** How alike two preparations are is a real number, symmetric, positive and linear in formal sums | an inner product |
| 2 | **Finiteness.** Finitely many preparations determine all others | finite dimension |
| 3 | **Adjoint.** Every operation has an adjoint with respect to the comparison | the conjugate transpose |
| 4 | **Quarter turn.** One operator commutes with all others and has the square −1 | the complex numbers |
| 5 | **Answers.** With every answer its negation is available, two answers whose sum does not exceed the sure answer can be answers to one question, and there are enough answers | every effect as an available answer |
| 6 | **Pairs.** The operations of two systems commute, share the quarter turn, and generate those of the pair | the tensor product, if one of the two is a full matrix system |
| 7 | **Copies.** An operation gives no negative chance if an untouched copy stands beside the system | the completely positive maps, for a full matrix system |

Conditions 1 to 4 characterize the algebras of complex matrices that contain *i* and with each matrix its conjugate transpose. The converse is proved as well: every such algebra satisfies them. Finite classical systems are among them. What distinguishes a quantum system is that some of its operations do not commute, and this has to be found by experiment.

![Operators of a full, a mixed and a classical system](figures/sectors.png)

*The operators of three systems with six rows. The entries outside the gray blocks are zero. Conditions 1 to 4 admit all three, from the full quantum system to the classical one.*

## Chances

How often an answer occurs is not determined by these conditions. The paper gives two sets of assumptions for it.

- **Additive chances.** If the chances of the answers add, they are given by exactly one density matrix.
- **Division of answers.** Let the chances depend on the amplitudes alone, let the names of the answers have no influence, and let a further question about one answer leave the chances of all others as they were. Then the chances are in proportion to the squared magnitudes of the amplitudes, which is Born's rule. Three answers are sufficient for the proof. Neither a continuous rule nor equal chances for equal amplitudes are assumed. That equal amplitudes have equal chances is a consequence.

![An answer of amplitude 2 is divided into four pieces of amplitude 1](figures/equal_pieces.png)

*Two answers with the amplitudes 2 and 1. The first can be divided into four pieces, each of which leaves as much as the second. All five occur equally often, and the first answer occurs in four of five cases.*

## What is not shown

- The conditions are not derived, and neither are the assumptions on chances. Born's rule follows here from assumptions that are put in.
- It is not known why there should be a quarter turn that is common to all systems.
- Position, momentum and fields are not covered, since they require infinite dimension.
- Nothing is said about which answer occurs in a single trial.

## What is in this repository

| | |
|---|---|
| [`paper/`](paper) | The paper and its Technical Supplement, with the LaTeX source |
| [`Lean/`](Lean) | The formal proofs. The [guide](Lean/README.md) lists every numbered result with its formal counterpart |
| [`REVIEWERS_GUIDE.md`](REVIEWERS_GUIDE.md) | The conditions with a system that violates each, where the argument can be attacked, what could be tested, and what has not been formalized |

All numbered theorems of the paper have been verified in Lean.

## Checking the proofs

Install Lean as described at [lean-lang.org/install](https://lean-lang.org/install/), download this repository, open a terminal in its folder, and run

```
lake exe cache get
lake build
```

The first command fetches Mathlib, the library on which the proofs rest. The second checks every proof, which takes about a minute on a machine with Mathlib in place. At the end the axioms behind the 37 results named in the supplement are listed. Only the three that are standard in Lean should occur: `propext`, `Classical.choice` and `Quot.sound`. The same check runs on GitHub whenever a file changes.

A proof in Lean shows that a conclusion follows from the stated definitions. Whether the definitions describe the world has to be judged by reading them.

## The foundations of the series

| Paper | Title | Subject |
|---|---|---|
| [1](https://github.com/Ethan-Brooke/APF-Paper-1-The-Enforceability-of-Distinction) | [The Enforceability of Distinction](https://github.com/Ethan-Brooke/APF-Paper-1-The-Enforceability-of-Distinction) | What it takes to hold a record, and what cannot be undone |
| **5** | **Quantum Structure in Finite Systems** | Which conditions lead to the formalism of quantum mechanics |
| [13](https://github.com/Ethan-Brooke/APF-Paper-13-The-Minimal-Admissibility-Core) | [The Minimal Admissibility Core](https://github.com/Ethan-Brooke/APF-Paper-13-The-Minimal-Admissibility-Core) | The assumptions of Papers 1 and 5 in one list, which is consistent and of which none can be omitted |
| [50](https://github.com/Ethan-Brooke/A-Finite-Foundation-For-Quantum-Mechanics) | [A Finite Foundation for Quantum Mechanics from Bits and Records](https://github.com/Ethan-Brooke/A-Finite-Foundation-For-Quantum-Mechanics) | One finite model, constructed from pairs of bits and records |

Paper 5 can be read without the others. It states general conditions, and Paper 50 constructs one system that satisfies the first four of them exactly. An illustrated introduction to the series is at [admissibilityphysics.com](https://admissibilityphysics.com), and all papers are listed in its [Reading Room](https://admissibilityphysics.com/reading-room.html).

## Citation

> E. S. Brooke, *Quantum Structure in Finite Systems*, APF Paper 5, version 3.0, 2026. [doi:10.5281/zenodo.18439433](https://doi.org/10.5281/zenodo.18439433)
>
> E. S. Brooke, *Quantum Structure in Finite Systems. Technical Supplement*, version 8.6, 2026. [doi:10.5281/zenodo.19908706](https://doi.org/10.5281/zenodo.19908706)

These DOIs lead to the newest version. Each version also has a DOI of its own, which is given on its page. Earlier versions had the title *Quantum Structure from Finite Enforceability*.

## Authorship and licenses

The ideas, the questions and the interpretations are Ethan S. Brooke's. The Lean files, the proofs and the greater part of the text were produced by the language models Claude (Anthropic) and Codex (OpenAI) under his direction.

No outside expert has reviewed the work yet. Corrections and questions are welcome at brooke.ethan@gmail.com.

The paper and its supplement are © 2026 Ethan S. Brooke, under the Creative Commons Attribution 4.0 license ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). The Lean files are under the [Apache License 2.0](LICENSE).

Earlier editions of the paper, and the code that belonged to them, are superseded. They are kept in the branch [`earlier-editions`](https://github.com/Ethan-Brooke/APF-Paper-5-Quantum-Structure-in-Finite-Systems/tree/earlier-editions).
