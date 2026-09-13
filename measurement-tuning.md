# Prompt update — measurement fine-tuning for the optimization loop

Paste this into a running optimization-loop agent (or append it to the task
file) when verdicts start to wobble: gains that vanish on re-measure,
regressions in code the change never touches, accepted experiments that
contradict each other. It refines HOW deltas are measured and judged. It
does not change the goal, the workload, the gate, or any frozen item — on
any conflict with those, the task file wins and the conflict is a question.
Record the adoption of this update in {space}/notes/DECISIONS.md as a
`user directive` entry.

## The rules

1. **Same-session paired control.** An experiment's delta is its
   measurement minus a control run of the unmodified code, taken in the
   same session, back to back, under the same protocol. Never compute a
   delta against rows recorded in an earlier session or hours earlier —
   machine-state drift produces board-wide phantom shifts that read as
   results.
2. **Noise bands before verdicts.** At the next opportunity — and again
   after any large accepted gain — run an unchanged-binary repeat series
   per cell class (hot/cold cache, quick/full workload, single/multi
   thread, as applicable) and record each class's relative spread as its
   noise band in the ledger. A delta inside its band is not a result: not
   an accepted gain, not a regression. A cell whose wall time is too small
   to measure reliably (under ~20 ms, or under ~20x timer resolution) is
   excluded from verdicts entirely.
3. **Contamination check.** Before recording any verdict, inspect the
   measured cells the change cannot execute. If any of them moved beyond
   its band, the session is contaminated (cache history, background load,
   thermal state): discard the pair and re-run it. Never explain an
   untouched-cell shift away as part of the result.
4. **Pooled verdicts.** The verdict uses the pooled median of ALL recorded
   rows carrying the experiment's label. Re-measuring is allowed with a
   ledger note stating why; picking the favorable repeat is not a result.
5. **Startup stays visible.** Measure empty-input startup once, report it
   separately, and never subtract it silently — and never attribute it to
   a component. A prior loop misread 0.65 s of process startup as file-I/O
   cost and rejected its best change on that false premise.
6. **Denominators are contemporaneous.** A "fraction of ceiling" claim
   uses a ceiling re-measured near in time to the claim — disk and cache
   ceilings drift within a day (a measured case: −29% in one afternoon).
   Record the drift whenever you re-measure.
7. **Iteration budget.** One experiment iteration — the quick measurement
   pair plus the quick gate — must fit in 10 minutes. The full workload,
   the full gate and confirmation runs happen only at accept time. If the
   target effect is visible only in a slow cell (cold cache, huge file),
   measure that ONE cell during iteration and say so in the ledger —
   never the whole matrix.
8. **Premise-rejected patches are kept.** When an experiment is rejected
   because its premise failed (a profile misread, an environment
   assumption) rather than because the change itself is wrong, save the
   diff under {space}/notes/patches/<experiment-name>.patch and note in
   the ledger what observation would revive it. A rejected change can be
   right later; the premise, not the code, is what failed.

## What to do right now

1. Append the DECISIONS.md entry adopting these rules.
2. Measure the noise bands (rule 2) if none are recorded yet.
3. Re-examine the verdicts of experiments judged without a same-session
   control or against a band that did not exist: list in the ledger which
   verdicts still stand and which need one re-measured pair. Do not revert
   anything on suspicion alone — re-measure first.
