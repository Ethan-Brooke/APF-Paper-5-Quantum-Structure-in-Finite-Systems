# Paper 5: the formal proofs

This folder contains formal proofs of the numbered results of *Quantum Structure in Finite Systems* and its Technical Supplement in the proof assistant Lean 4.

The `.lean` files are those of the archive `Paper_5_Lean_files_v8.3.zip`, which is published with the supplement ([doi:10.5281/zenodo.19908706](https://doi.org/10.5281/zenodo.19908706)), without change.

## The results and their formal counterparts

The numbers are those of the [Technical Supplement](../paper/Paper_5_Quantum_Structure_in_Finite_Systems_Supplement_v8.6.pdf), version 8.6. In the paper the theorems have the same numbers without the prefix S. The names are informal, and every statement has a short explanation beside it.

| Result | What it states | Formal counterpart |
|---|---|---|
| **Theorem S1** | An operator of the algebra that commutes with all others and has the square −1 preserves the comparison | [`QuarterTurn`](AQuarterTurnIsEnough.lean#L20), [`keeps_the_score`](AQuarterTurnIsEnough.lean#L34) |
| **Theorem S2** | A finite system with a quarter turn is a system of complex matrices. The quarter turn is *i*, and the adjoint is the conjugate transpose | [`the_complex_pairing`](AQuarterTurnIsEnough.lean#L66), [`complex_matrices`](AQuarterTurnIsEnough.lean#L186) |
| **Theorem S3** | Every algebra of complex matrices that contains *i* and with each matrix its conjugate transpose is such a system | [`and_back`](TheStripsAreAnExample.lean#L47) |
| **Theorem S4** | Under Condition 5 the available answers are all effects of the algebra | [`Available`](AnswersAtFullStrength.lean#L21), [`at_full_strength`](AnswersAtFullStrength.lean#L62) |
| **Theorem S5** | Additive chances are given by exactly one density matrix | [`Answer`](TheTraceRule.lean#L21), [`Chances`](TheTraceRule.lean#L24), [`linear_rule`](TheTraceRule.lean#L206), [`positive_by_squares`](TheTraceRule.lean#L244), [`trace_rule`](TheTraceRule.lean#L297) |
| **Theorem S6** | If names have no influence and the division of an answer changes no other chance, chances are the squares of the amplitudes. Three answers are sufficient | [`ChanceRule`](EqualPieces.lean#L18)<br>[`Names`](ThreeAnswersAreEnough.lean#L18), [`DivisionUpTo`](ThreeAnswersAreEnough.lean#L21), [`its_own_size`](ThreeAnswersAreEnough.lean#L30), [`sizes_add`](ThreeAnswersAreEnough.lean#L64), [`three_answers_are_enough`](ThreeAnswersAreEnough.lean#L78), [`the_squares_do_it`](ThreeAnswersAreEnough.lean#L138), [`equal_pieces_come_out`](ThreeAnswersAreEnough.lean#L133) |
| **Theorem S7** | If one of two systems is full, the pair is the tensor product, joint chances determine all chances, and what is done to one system is not noticed at the other | [`a_pair`](ThePair.lean#L104), [`not_noticed`](ThePair.lean#L130)<br>[`questions_settle`](QuestionsOnTheParts.lean#L29) |
| **Theorem S8** | A map that stays positive beside an untouched copy has the form of Kraus, and conversely | [`with_a_copy`](ACopyBesideIt.lean#L32), [`keeps_the_whole`](ACopyBesideIt.lean#L97)<br>[`no_more_than_the_whole`](QuestionsOnTheParts.lean#L76) |
| **Theorem S9** | The strip model of Paper 50 satisfies Conditions 1 to 4, and its operators are all complex matrices | [`the_strips`](TheStripsAreAnExample.lean#L60) |
| **Proposition A** | Formal sums that no comparison distinguishes can be counted as one | [`nothing_with_itself`](WhatNoComparisonShows.lean#L18), [`nothing_goes_to_nothing`](WhatNoComparisonShows.lean#L30) |
| **Proposition B** | If the answer in the direction *v* is sure, the chance of *E* is (*v*, *Ev*) | [`a_sure_answer`](ASureAnswer.lean#L32) |
| **Proposition C** | Every list of pieces with the required sum of squares can be obtained with an auxiliary system | [`any_division`](QuestionsOnTheParts.lean#L109) |
| **Proposition D** | If neither system is full: the pair is the tensor product exactly when every sector of one occurs with every sector of the other | [`a_pair_with_sectors`](TwoSystemsWithSectors.lean#L155), [`every_sector_with_every_sector`](TwoSystemsWithSectors.lean#L193), [`no_pair_is_missing`](TwoSystemsWithSectors.lean#L219) |
| **Proposition E** | Every direction is approximated by a question with finitely many processes | [`a_direction_in_whole_numbers`](ADirectionInWholeNumbers.lean#L47) |
| **Proposition F** | The square of the Bell expression is 4 less the product of the two commutators | [`four_less_the_commutators`](ThePair.lean#L138) |
| **Example S5** | An answer whose negation is not available | [`and_yet_one_is_missing`](StayAndSwap.lean#L53) |
| **Example S6** | A detector for which the sum of two answers is not available | [`limited_contrast`](AnswersAtFullStrength.lean#L106) |
| **Example S7** | Equal chances for all answers violate the assumption on division | [`headcount_is_not_divided`](WhyNotReal.lean#L40) |
| **Example S8** | Two coins that cannot both show tails | [`three_of_four`](TwoSystemsWithSectors.lean#L226) |
| **Example S9** | Two states of a pair of real systems that no pair of questions on the parts distinguishes | [`hidden_from_the_parts`](WhyNotReal.lean#L20) |
| **Example S10** | Transposition keeps positive matrices positive and fails beside a copy | [`the_copy_is_needed`](ACopyBesideIt.lean#L112) |

## The files

The supplement refers to a file by its letter. The first sixteen files of the list below contain 99 theorems. They are numbered 1 to 9 in the comments, for S1 to S9 in the text.

| File | Letter | Contents |
|---|:---:|---|
| [`WhatNoComparisonShows`](WhatNoComparisonShows.lean) | N | Proposition A |
| [`AQuarterTurnIsEnough`](AQuarterTurnIsEnough.lean) | Q | Theorems S1 and S2 |
| [`TheTraceRule`](TheTraceRule.lean) | T | Theorem S5 |
| [`TheStripsAreAnExample`](TheStripsAreAnExample.lean) | M | Theorems S3 and S9 |
| [`WithItsNo`](WithItsNo.lean) | A | Theorem S4 up to a factor, without Condition 5(iii) |
| [`AnswersAtFullStrength`](AnswersAtFullStrength.lean) | F | Theorem S4, Example S6 |
| [`ASureAnswer`](ASureAnswer.lean) | S | Proposition B |
| [`EqualPieces`](EqualPieces.lean) | E | The definition of a rule for chances, and another proof of Theorem S6 that assumes equal chances for equal sizes |
| [`ThreeAnswersAreEnough`](ThreeAnswersAreEnough.lean) | D | Theorem S6 |
| [`ThePair`](ThePair.lean) | P | Theorem S7(a) and (c), Proposition F |
| [`TwoSystemsWithSectors`](TwoSystemsWithSectors.lean) | Z | Proposition D, Example S8 |
| [`QuestionsOnTheParts`](QuestionsOnTheParts.lean) | L | Theorem S7(b), the last part of Theorem S8, Proposition C |
| [`ACopyBesideIt`](ACopyBesideIt.lean) | C | Theorem S8, Example S10 |
| [`ADirectionInWholeNumbers`](ADirectionInWholeNumbers.lean) | G | Proposition E |
| [`StayAndSwap`](StayAndSwap.lean) | X | Example S5 |
| [`WhyNotReal`](WhyNotReal.lean) | R | Examples S7 and S9 |
| [`SimpleDirect`](SimpleDirect.lean), [`MinimalPage`](MinimalPage.lean), [`MinimalAgain`](MinimalAgain.lean), [`MinimalStages`](MinimalStages.lean) |  | The definition of the strip model and what Theorem S9 uses of it, copied without change from the published files of Paper 50 ([doi:10.5281/zenodo.25728918](https://doi.org/10.5281/zenodo.25728918)) |
| [`Checked`](Checked.lean) |  | Prints the axioms used by the 37 results named in the supplement |

## Building

Install Lean as described at [lean-lang.org/install](https://lean-lang.org/install/), open a terminal in the main folder of this repository, and run

```
lake exe cache get
lake build
```

The versions of Lean (4.33.1) and of the library Mathlib are fixed in `lean-toolchain` and `lake-manifest.json`. `Checked` lists the axioms behind 37 results. Only `propext`, `Classical.choice` and `Quot.sound` occur, which are standard in Lean. Warnings about unused names come from `MinimalPage` and `MinimalStages` and have no effect.

## What a formal proof shows

It shows that a conclusion follows from the definitions in the files. Whether the definitions express what is meant physically has to be judged by reading them. Appendix B of the supplement prints definitions and statements for comparison, and Appendix A lists what has not been formalized.

## Author and license

The conceptual framework, the questions and the interpretations are due to Ethan S. Brooke. The Lean code was written by the language models Claude (Anthropic) and Codex (OpenAI) under his direction. The files are under the [Apache License 2.0](../LICENSE).
