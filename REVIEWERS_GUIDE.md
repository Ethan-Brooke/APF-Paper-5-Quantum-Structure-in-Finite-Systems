# For reviewers: Paper 5

This page states what *Quantum Structure in Finite Systems* assumes, where the argument can be attacked, what could be tested, and how the formal statements differ from the text. The numbers refer to the [paper](paper/Paper_5_Quantum_Structure_in_Finite_Systems_v3.0.pdf), version 3.0. In the [Technical Supplement](paper/Paper_5_Quantum_Structure_in_Finite_Systems_Supplement_v8.6.pdf) the theorems have the same numbers with the prefix S.

## What rests on what

| Result | Conditions and assumptions |
|---|---|
| The quarter turn preserves the comparison, Theorem 1 | Conditions 1–4 |
| Complex matrices, Theorem 2, and the converse, Theorem 3 | Conditions 1–4, equivalent |
| Every effect is an available answer, Theorem 4 | Condition 5, for a system that satisfies Conditions 1–4 |
| Chances from one density matrix, Theorem 5 | Conditions 1–5 and Assumption 1 (additive chances) |
| Chances as squares, Theorem 6 | Assumptions 2–4 (a rule for chances, names, division), with at least three answers |
| The tensor product and local tomography, Theorem 7(a), (b) | Condition 6, with one of the two systems full. For (b) also Assumption 1 |
| Nothing that is done to one system changes the chances at the other if no result is read, Theorem 7(c) | Condition 6, with one of the two systems full |
| Completely positive maps, Theorem 8 (Choi, Kraus) | Condition 7, for a full system |
| A finite model, Theorem 9 | none. The model is constructed in [Paper 50](https://github.com/Ethan-Brooke/A-Finite-Foundation-For-Quantum-Mechanics) |

For each condition the paper names a system that violates it:

| Condition | A system that violates it |
|---|---|
| 1 Comparison | a cost that adds fourth powers |
| 2 Finiteness | infinitely many places |
| 3 Adjoint | a turn that stretches one direction and shrinks another |
| 4 Quarter turn | all real matrices |
| 5 Answers | a detector of limited contrast |
| 6 Pairs | real matrices, combined by the real tensor product |
| 7 Copies | transposition |

## Where the argument can be attacked

1. **The complex numbers are put in.** Condition 4 postulates an operator with the square −1 that commutes with all others. What the theorems add is that nothing else has to be assumed of it. Experiments that speak against quantum theory with real numbers do not establish this condition (Section 6.3).
2. **Positivity for formal sums.** Condition 1 requires that the comparison of a formal sum with itself is not negative, and not only that of a single preparation. This is a restriction (Section 2.1).
3. **The adjoint belongs to the algebra.** It is not required that it can be carried out. Without this condition Theorem 1 is false (Figure 2).
4. **Answers.** Whether every effect can be realized in a laboratory is a separate question. Condition 5 answers it by assumption (Section 4).
5. **Division.** Assumption 4 contains a comparison between different questions: the chance of an answer is the same whatever the other answers are. This is also the main premise of the theorems of Gleason and Busch, and the second approach is not free of it (Section 5.2).
6. **Pairs.** Condition 6 speaks of two parts of a whole. It is not shown that all systems in nature are parts of one system in this way. If neither part is a full system, the condition does not determine the pair (Section 6.1).
7. **Finite dimension.** Nothing is claimed for position, momentum or fields.
8. **Novelty.** That finite-dimensional quantum theory follows from a few principles is known from several sets of axioms, among them those of Hardy, of Chiribella, D'Ariano and Perinotti, and of Masanes and Müller. Closest in its conclusion is the work of Barnum and Wilce. The paper does not claim that its conditions are weaker (Section 1).

## What could be tested

Assumptions 2–4 exclude chances that depend on the amplitudes in any other way than by their squares. A question with three answers that is asked at once has the same frequencies as one that is asked in two steps and leaves the same amplitudes. A test would compare the two arrangements and count all trials, including those in which an answer is lost. The paper does not claim that an experiment of this kind has been done. Tests of interference with three paths bear on it (Section 9).

## The formal proofs

The [guide to the Lean files](Lean/README.md) lists the formal counterpart of every result. Appendix B of the supplement prints definitions and statements for comparison with the text. The formal statements differ from it in some details.

- In Theorem 5 the system is given as an algebra of complex matrices.
- In Theorem 7 and Proposition D the common quarter turn is expressed by the requirement that the algebras of the parts and of the pair are algebras over the same complex numbers. The identification of *m* × *m* matrices that have *n* × *n* matrices as entries with *mn* × *mn* matrices is not part of the formal statement.
- The formal statement of Theorem 7(b) has products of self-adjoint operators in place of products of effects, and real-linear functions in place of chances. The two steps between them are in the text.
- In Theorem 8 exactly *nm* matrices are used, some of which may be zero.

**Not formalized.** The examples for which the guide names no counterpart, the remarks between the numbered results, the counts of processes and copies in Section S8 of the supplement, and what is quoted there from Paper 50. The counts 72 and 128 of Example 3 have been obtained by a program.

## Contact

No outside expert has reviewed the work yet. Corrections and questions are welcome at brooke.ethan@gmail.com or as an [issue](https://github.com/Ethan-Brooke/APF-Paper-5-Quantum-Structure-in-Finite-Systems/issues) in this repository.
