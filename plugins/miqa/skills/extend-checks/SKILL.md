---
name: extend-checks
description: Use when the user has one or a few Miqa checks and wants the same comparison for everything else like them, especially where a baseline and a test output name the same quantity differently, e.g. "do this for the rest of these metrics", "pattern this out", "match up the fields in these two outputs and test them", "do the same for the other sample types". Reads real values from both sides, matches by name and value with stated evidence, asks about the doubtful ones, writes the checks from the example's shared definitions, runs them unsaved and reports coverage. Saves nothing without a yes.
metadata:
  summary: Turn one or two example checks into checks for everything else like them.
  version: 0.1.1
---

# Extend checks

From a few example checks to all their siblings. The hard part is the pairing, not the JSON.

Write checks by following `miqa:assertion-translator` (vocabulary, docs, validation). This skill adds how to find and
prove the pairs.

## Stay live

Before each read or run, say in one short line what you are about to do and with what: which objects or fields you are
reading, or how many checks you are running and on which samples. After it returns, one line on what it showed. Do not
recap earlier lines.

## 1. Learn the pattern from the examples

Need the example checks (pasted, from the editor or from a test block) and one baseline and one test execution.

Note, per example: which side reads which source, the comparison, tolerance, fail type, shared definitions
(`_variables`, `_extends`) and the naming style. Note what varies between examples (sample type, file, metric, for instance): those
are the dimensions to cover. Tool names differ between deployments (some carry an `api_` prefix).

Say the pattern back in two or three lines before going on.

## 2. Read real values from both sides

Never pair names you have not seen. Use `inspect_execution_outputs` for what exists, then an unsaved ad hoc check to
read values: `"stat": "True"` with each object of interest in `detail_display_stat`, for example
`baseline_execution_stats.<name>` and `test_execution_stats.<name>.<key>`.

If a read fails or the reply is malformed, read narrower objects, or field by field. A NaN or infinite value can break
the whole reply on some deployments: leave that field out of the next read and mention it. Until a read succeeds, any
pairing is a guess and must be called one. Do not offer checks built on guesses.

## 3. Pair by name and value

List every candidate field on the side being covered. For each, give the proposed partner, both values and the
evidence:

| Evidence | Verdict |
|---|---|
| Names and values agree | propose |
| Values agree to many digits, names differ | propose, say it rests on the values |
| Names agree, values far apart (orders of magnitude) | ask; probably a different quantity |
| Names suggest one partner, values another (swapped min and max, say) | ask; say both readings |
| Several candidates carry the same value (flags all `true`, counts all 0) | ask, or settle on a second sample |
| No partner found | list it |

Close values are not equal values: give the percent difference.

## 4. Confirm on a second sample

One pair of executions can agree by coincidence, and flags and zeros agree often. Read the doubtful pairs, and a few of
the confident ones, on a second sample (never two different samples against each other; use its own baseline and
test). If no second sample is available, say the pairing rests on one sample.

## 5. Ask, briefly

At most three questions at a time, each with a suggested answer. Do not decide which side is wrong when a pairing looks
reversed or a value differs: that belongs to someone who knows the pipeline.

## 6. Pick the comparison to fit the numbers

- Text and booleans: `==`.
- `.approx_equal(other)` uses an **absolute** tolerance of 0.000001. For values near or below that it passes almost
  anything: do not use it there. `.within_percent_of(other, percent)` is relative to `other`; if `other` is 0, only 0
  passes. `.equal_within(other, tolerance)` takes an absolute tolerance.
- Never invent a tolerance silently. Suggest one, say what it would pass and fail on the values seen, and ask.
- Keep the fail type of the examples.

## 7. Write the checks

- Reuse the example's shared definitions. If two definitions differ only in a variable name, offer to merge them.
- Every check sets **all** the variables it needs. Never rely on a variable another check set.
- Copy the examples' naming style, with variables in names where they do.
- Group names equal the check type.
- Add to the existing checks; do not rewrite the examples.

## 8. Check coverage

Cross every dimension from step 1 (each sample type by each metric, say) and show the grid: checked, no partner, or left
out and why. A gap in one row that the others fill is almost always a miss: fix it before reporting.

## 9. Run unsaved and report

Run all the checks, then on the second sample. Report: how many passed, failed and could not run; for each failure both
values and the percent difference; unfilled `{{...}}` in any name or expression counts as broken. Do not loosen a check
to make it pass.

## 10. Save only on request

Show the checks. Where the client can apply checks to the editor, hand them over that way; otherwise offer an Output
Explorer link. Saving to a test block, and whether to a new one, needs a separate yes.
