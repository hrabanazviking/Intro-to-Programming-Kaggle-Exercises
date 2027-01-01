# Sága's repository improvement ideas

**Sága | RuneForgeAI Research Skald**

Cumulative dated proposals from read-only daily repository reviews. These are suggested improvements, not accepted implementation plans, observed incidents, or tests already performed. Historical pins are provided where available; omitted pins were not recorded in the staged section. A short list or no qualifying proposal reflects review and evidence limits.

## 2026-12-16

Head `8c8c0946edd3ef31b9594896db9a756c53632a39`; read: extensionless Functions Q1, Intro to Lists Q5, Conditions Q5.

1. Fix missing comma in Conditions Q5 sample; compile the file independently of notebook runtime.
2. Use same years-ago baseline in numerator and denominator of Intro to Lists Q5 percentage_growth(); compare 1- and 7-year examples.
3. Reject nonpositive or unavailable years_ago in percentage_growth(); test zero and len(history).
4. Give percentage_growth() explicit zero-baseline behavior; test a zero row.
5. Parameterize Functions Q1 get_expected_cost() rates with unchanged defaults; check original and custom assumptions.
6. Separate Conditions Q5 get_labels() rule results from display; test no-label and all-label fixture.
7. Move Conditions Q5 sample foods into labeled test fixtures; validate each input tuple shape.
8. Keep Q1/Q5 qN.check() hooks separate from pure Python functions where possible; test local import without Kaggle runtime.
9. Pin/document Conditions Q5 learntools requirement and allow predicate doubles; verify offline test paths.
10. Add an explicit manifest for extensionless exercise files with course IDs; ensure syntax checks cover every entry.

## 2026-12-17

1. percentage_growth: make the time-index invariant explicit in doctests using an increasing geometric sequence; verify results across every legitimate horizon.
2. Extensionless Q5 example: emit a small deterministic comparison table as tests rather than print-only examples; assert each observed discrepancy reports its horizon.
3. Q5 fixture: retain original Kaggle expected examples separately from added boundary examples; validate that any refactor continues to expose sample predictions.

## 2026-12-18

1. Exercise: Intro to Lists Question 5: Put the platform check behind an explicitly optional adapter so importing percentage_growth does not require the course runner; verify a standard-library loader can access only the public exercise function without printing or running the check.
2. Exercise: Intro to Lists Question 5: Document whether the function returns a fraction or display percentage, and format only at the print boundary; verify 0.036 is rendered as 3.6% without changing the value returned to the course checker.

## 2026-12-19

Default branch `main` at [`8c8c0946edd3`](https://github.com/hrabanazviking/Intro-to-Programming-Kaggle-Exercises/tree/8c8c0946edd3ef31b9594896db9a756c53632a39); active.

No new idea met the review's evidence and disclosure requirements (or the source report did not contain a qualifying proposal).

## 2026-12-20

Default branch `main` at [`8c8c0946edd3`](https://github.com/hrabanazviking/Intro-to-Programming-Kaggle-Exercises/tree/8c8c0946edd3ef31b9594896db9a756c53632a39); active.

1. .gitignore dotenv patterns: document the distinction between real local settings and a shareable placeholder template; verify local variants remain ignored while a dummy template can be checked in.

## 2026-12-21

Default branch `main` at [`8c8c0946edd3`](https://github.com/hrabanazviking/Intro-to-Programming-Kaggle-Exercises/tree/8c8c0946edd3ef31b9594896db9a756c53632a39); active.

1. .gitignore data guards: add a classroom note explaining the expected use of tiny shareable example datasets separate from locally generated databases and logs; check a synthetic CSV handout can be discovered after a clean clone while generated state stays untracked.

## 2026-12-22

Default branch `main` at [`8c8c0946edd3`](https://github.com/hrabanazviking/Intro-to-Programming-Kaggle-Exercises/tree/8c8c0946edd3ef31b9594896db9a756c53632a39); active.

1. Exercise: Intro to Lists Question 5 percentage_growth: define the accepted numeric data domain with a distinct educational error for nonnumeric rows, so arithmetic failures point to the input rather than an index expression; test numeric-string, missing-value and numeric rows.
2. Exercise: Intro to Lists Question 5: add a brief independently calculated declining-user-count example to demonstrate that negative growth is a legitimate result rather than always a failed test; check the example and positive course samples side by side.

## 2026-12-23

Default branch `main` at [`8c8c0946edd3`](https://github.com/hrabanazviking/Intro-to-Programming-Kaggle-Exercises/tree/8c8c0946edd3ef31b9594896db9a756c53632a39); active.

1. Exercise: Intro to Lists Question 5 percentage_growth: teach index direction with a labeled three-row year/value example where the most recent datum and older baseline have distinct names, helping students audit index calculations; compare the worked arithmetic with a handwritten expected result.
2. Exercise: Intro to Lists Question 5: add a scale-invariance exercise using the same positive population history expressed in persons versus thousands, showing that the returned growth ratio should be unchanged; check both input units yield approximately equal results.

## 2026-12-24

Default branch `main` at [`8c8c0946edd3`](https://github.com/hrabanazviking/Intro-to-Programming-Kaggle-Exercises/tree/8c8c0946edd3ef31b9594896db9a756c53632a39); active.

1. Exercise: Intro to Lists Question 5 percentage_growth: add a small additive-shift counterexample to complement scale invariance, showing why percentage change is relative to the starting value rather than absolute user-count difference; verify independently calculated results for two offset histories.
2. Exercise: Intro to Lists Question 5: add comments labeling the supplied test examples as scaffold not expected output, alongside assertions written using a tolerance for floating-point equality; check the documented expected rounding on a corrected toy implementation.

## 2026-12-25

Default branch `main` at [`8c8c0946edd3`](https://github.com/hrabanazviking/Intro-to-Programming-Kaggle-Exercises/tree/8c8c0946edd3ef31b9594896db9a756c53632a39); active.

1. Exercise: Intro to Lists Question 5: retain the supplied starter function separately from an annotated corrected solution so learners can compare the original attempt without losing the exercise scaffold; verify a static lesson inventory distinguishes starter from solution and identifies the baseline year.
2. Exercise: Intro to Lists Question 5 percentage_growth: make a two-year synthetic history with a visible doubling test to demonstrate growth of 1.0 rather than ending/start ratio 2.0; check the handwritten distinction without relying on platform q5.

## 2026-12-26

Default branch `main` at [`8c8c0946edd3`](https://github.com/hrabanazviking/Intro-to-Programming-Kaggle-Exercises/tree/8c8c0946edd3ef31b9594896db9a756c53632a39); active.

1. Exercise: Intro to Lists Question 4 percentage_liked: add an optional explanatory note or separate fixture for empty ratings to distinguish undefined ratio from a real zero-liked result; test an empty list separately from all-low ratings.
2. Exercise: Intro to Lists Question 4 percentage_liked: show a compact threshold boundary example consisting of one value below, equal to and above the cutoff, making the inclusive comparison visible to a learner; manually verify the expected two-thirds ratio.

## 2026-12-27

Default branch `main` at [`8c8c0946edd3`](https://github.com/hrabanazviking/Intro-to-Programming-Kaggle-Exercises/tree/8c8c0946edd3ef31b9594896db9a756c53632a39); active.

1. Exercise: Functions Question 3 get_cost: add a worked dimensional-analysis example showing how area divided by coverage becomes gallons, then gallons times unit cost becomes money; verify a hand-calculated synthetic example before the course hook.
2. Exercise: Functions Question 3 get_cost: add an optional follow-up exercise contrasting continuous material cost with purchasing only whole containers, explicitly preserving the original exercise's fractional-gallon semantics; test examples where rounding is and is not necessary.
3. Exercise: Functions Question 3 get_cost: document positive coverage as a precondition, and compare invalid zero coverage with valid zero painted area in a separate fixture; demonstrate the difference between undefined and zero cost.

## 2026-12-28

Default branch `main` at [`818fbe3071ae`](https://github.com/hrabanazviking/Intro-to-Programming-Kaggle-Exercises/tree/818fbe3071ae6f8db6a43084c3837821b629a592); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: code/static analysis.

1. Exercise: Intro to Lists Question 5 percentage_growth: add a regression exercise that teaches equal latest and chosen baseline should return exactly zero regardless of intermediate values, using two different synthetic histories; compare expected zero without changing the original Kaggle checker.

Limitations: Only exact Intro to Lists exercise was retrieved; other guessed exercise paths unavailable. No tests run.

## 2026-12-29

Default branch `main` at [`e07aa928cfe8`](https://github.com/hrabanazviking/Intro-to-Programming-Kaggle-Exercises/tree/e07aa928cfe882856e2a53cb1b88cd455d042b99); active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Code examples: extensionless Conditions and Conditional Statements Q2 and Q4.

1. Exercise: Conditions and Conditional Statements Question 2 cost_of_project: include paired same-length engraving examples with different gold selection, showing branch effects independently of string content; calculate both expected values independently.
2. Exercise: Conditions and Conditional Statements Question 2 cost_of_project: include empty engraving for both materials to demonstrate fixed base charges; check both explicit expected amounts.
3. Exercise: Conditions and Conditional Statements Question 2 cost_of_project: explain Boolean input rather than treating arbitrary truthy values as beginner-approved material selectors; compare valid True and False examples with an out-of-domain input.
4. Exercise: Conditions and Conditional Statements Question 4 get_phone_bill: add a threshold table at just below, exactly at and just above 15 GB to expose boundary arithmetic; compare independently computed totals.
5. Exercise: Conditions and Conditional Statements Question 4 get_phone_bill: clarify whether fractional GB is accepted and test one fractional interval only if the intended contract supports it; avoid teaching an unstated rounding rule.
6. Exercise: Conditions and Conditional Statements Question 4 get_phone_bill: separate optional local example assertions from Kaggle's q4.check() harness call so classroom comparison works outside the notebook without changing its starter semantics.

Limitations: Static source review only; no tests executed or code changed.


## 2026-12-30

Default branch `main` at [`db92f49b0359`](https://github.com/hrabanazviking/Intro-to-Programming-Kaggle-Exercises/tree/db92f49b0359195ae570644c15ac38c9999a3382); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: Pinned static review: Exercise: Intro to Lists Question 1, Exercise: Intro to Lists Question 2, Exercise: Intro to Lists Question 3, Exercise: Intro to Lists Question 4, Exercise: Intro to Lists Question 5; cumulative SAGA_IDEAS.md reviewed. Second sample: five Data Types teaching exercises.

1. **Exercise: Intro to Lists Question 1** — Add a labeled independent example that retains an immutable original menu and compares the two mutations.
   - Payoff: Learners see Python in-place behavior and intended final ordering.
   - Check: Manually compare before/after fixture lists.
2. **Exercise: Intro to Lists Question 2** — Add a hand-calculation exercise using seven known values with a different last week.
   - Payoff: Makes the two slicing directions assessable independently of supplied answers.
   - Check: Verify the two expected means and extrema.
3. **Exercise: Intro to Lists Question 3** — Add a delimiter example containing an empty field to teach the difference between splitting and filtering.
   - Payoff: Students can anticipate literal separator behavior.
   - Check: Check an invented comma-separated string with adjacent separators.
4. **Exercise: Intro to Lists Question 4 percentage_liked** — Provide a generator-based comparison exercise with count and denominator tracked in one pass.
   - Payoff: Demonstrates how memory requirements differ from building a Boolean list.
   - Check: Compare same nonempty ratings in both examples.
5. **Exercise: Intro to Lists Question 4 percentage_liked** — Add a permutation-invariance test around the inclusive rating threshold.
   - Payoff: Clarifies that the ratio depends on counts, not sequence order.
   - Check: Manually evaluate synthetic ratings before and after rotation.
6. **Exercise: Data Types Question 1** — Add a side-by-side annotated result table distinguishing truncation toward zero from flooring for negative input.
   - Payoff: The shown conversions teach the actual direction, not just observed values.
   - Check: Hand-check -3.94535, -2.19774 and positive control.
7. **Exercise: Data Types Question 2** — Add a paired demonstration of Boolean multiplication by False and numeric zero for string and scalar types.
   - Payoff: Clarifies result type differences in addition to equal emptiness.
   - Check: Check string type and length versus integer and float zero values.
8. **Exercise: Data Types Question 3 get_expected_cost** — Create a separately labeled comparison exercise varying basement independently while keeping bed and bath counts constant.
   - Payoff: Makes the Boolean coefficient's contribution visible without needing course validation.
   - Check: Hand-calculate no-basement and basement examples with equal bed/bath counts.
9. **Exercise: Data Types Question 4** — Add a small truth table connecting Boolean summation to count-of-true use rather than treating Boolean values as merely numbers.
   - Payoff: Students can transfer the observed pattern to simple aggregations.
   - Check: Compare an invented four-element Boolean list with its count of true values.
10. **Exercise: Data Types Question 5 cost_of_project** — Add an annotated branch-equivalent solution next to the arithmetic Boolean version without editing the starter.
   - Payoff: Teaches two ways to express the same conditional prices and helps identify the fixed and per-character terms.
   - Check: Hand-check both formulas using empty and two-character engravings for each material.

Coverage note: Ten short original teaching exercises reviewed; keep course scaffold unchanged. No tests executed.



## 2026-12-31

Default branch `main` at [`5c9cc7541923`](https://github.com/hrabanazviking/Intro-to-Programming-Kaggle-Exercises/tree/5c9cc75419236b07ce70ef7ae6cda7eba27b4606); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **Exercise: Functions Question 2** — Add a separate table pairing each positional call with its named bedroom and bathroom arguments from the exercise context
   - Payoff: Avoids confusing same total room count with same priced features
   - Check: Compare the two reversed argument cases using the course formula
2. **Exercise: Functions Question 3 get_cost** — Add a scaling-invariance example doubling both area inputs while coverage and unit price stay fixed
   - Payoff: Students can reason about degree-one cost dependence
   - Check: Hand-check a synthetic original and doubled input
3. **Exercise: Conditions and Conditional Statements Question 1 get_grade** — Add labeled fixtures at each grade boundary and immediately below it
   - Payoff: Makes strict inequalities and contiguous grade bands explicit
   - Check: Hand-check 59,60,69,70,79,80,89,90
4. **Exercise: Conditions and Conditional Statements Question 1 get_grade** — Include a separate table-driven alternative exercise that derives labels from descending thresholds without changing the original course code
   - Payoff: Introduces data-driven conditional logic
   - Check: Compare each grade band and exact endpoint against the original

Coverage note: 4 qualifying public proposals; bounded sample, no code changes or tests executed.


## 2027-01-01

Default branch `main` at [`99ee9427c9fe`](https://github.com/hrabanazviking/Intro-to-Programming-Kaggle-Exercises/tree/99ee9427c9fe966d31576d5a8e90137b88cc928a); public, active.

Proposal-only review by Sága | RuneForgeAI Research Skald. Scope: bounded pinned-source sample and cumulative idea-ledger comparison. No execution.

1. **Exercise: Arithmetic and Variables Question 2** — Output formatting: Add a standalone teaching example comparing single print, multiple print arguments and f-string with identical final text.
   - Payoff: Shows formatting choices without disturbing course completion call.
   - Check: Compare captured mock stdout for the three forms..
2. **Exercise: Functions Question 2** — Call result collection: Provide separate exercise using a list of argument pairs and list of computed outputs in original order.
   - Payoff: Introduces grouping repeated calls without changing supplied solution.
   - Check: Check four output positions match explicit call order..
3. **Exercise: Data Types Question 5** — String length concept: Add optional discussion of how Python string length counts characters versus encoded byte length, not assuming billing semantics outside exercise.
   - Payoff: Clarifies interpretation of multilingual synthetic engravings.
   - Check: Compare length and UTF-8 size of ASCII and accented examples..
4. **Exercise: Intro to Lists Question 5** — Baseline domain: Add explicit exercise on when a zero baseline makes relative growth undefined versus valid zero change from nonzero baseline.
   - Payoff: Teaches meaningful arithmetic domain handling.
   - Check: Two small hand-checked histories, one baseline zero..

Coverage note: 4 qualifying public proposals; bounded sample, no code changes or tests executed.
