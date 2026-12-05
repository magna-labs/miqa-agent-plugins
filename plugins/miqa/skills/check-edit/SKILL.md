---
name: check-edit
description: Use for a small change to checks that are already open in the Miqa Output Explorer editor, or pasted into the conversation, e.g. "add a 1% buffer", "can we add some tolerance", "make this one warn", "show the difference in this check", "rename these", "remove this check". Edits those checks, runs only what changed without saving, and hands them back to apply. Not for changing a saved Test Block (use test-block-edit), for writing checks from a script or requirements (use assertion-translator), or for covering many more fields from an example (use extend-checks).
metadata:
  summary: Make a quick change to checks open in the editor.
  version: 0.1.0
---

# Edit checks in the editor

A small change should take one run, not a research pass. Nothing here saves to a Test Block.

## Steps

1. **Take the check from what is already there:** the editor's assertions in the page context, or the pasted JSON. Do
   not look up the docs or the vocabulary, or inspect outputs, unless something the change needs is not in the checks
   or below.
2. **Ask only what the request leaves open,** one short question with a suggested answer. For "add a buffer" that is
   how much, and absolute or percent. Never pick a threshold yourself.
3. **Change only what was asked.** Keep every other field as it was.
   - A field set on the check itself overrides the same field from an `_extends` definition. To change one check, set
     the field on that check. Change the shared definition only when all its checks should change, and say how many.
   - Every check must still set all the variables it uses.
4. **Run only the changed checks,** unsaved, on the page's executions, with the shared definitions they need. Use
   `run_adhoc_assertions` (some deployments prefix `api_`).
5. **Report in a few lines:** what changed, both values, the difference, and whether it now passes. Then offer the
   changed checks to apply to the editor, in the way the client does that.

## Comparing two values

`A` and `B` stand for the two expressions already in the check.

| Wanted | `stat` |
|---|---|
| exactly equal (numbers, text, booleans) | `A == B` |
| within an absolute amount, say 5 | `A.equal_within(B, 5)` |
| within a percentage of B, say 1% | `A.within_percent_of(B, 1)` |
| signed percent difference from B, to display | `A.percent_difference_from(B)` |
| absolute difference, to display | `A.abs_difference_from(B)` |

- **Tables** are different: `data_baseline.rows.compare_all_fields(data_test.rows, on=[<key>], default_threshold=0.01)`
  `.summary().is_match_within_threshold`. Here the percentage is a **fraction** (0.01 is 1%, 1 allows 100%). For an
  absolute amount add `numeric_default='absolute_diff'`. A baseline of 0 against anything else always fails a percent
  tolerance.
- `A.approx_equal(B)` allows an **absolute** 0.000001. It is not a percentage, and for values near or below that size
  it passes almost anything.
- `within_percent_of` is relative to the value in the brackets, so put the reference (usually the baseline) there. If
  that value is 0, only 0 passes.
- With a `stat` that is true or false, leave out `relationship` and `static`.

## Showing values: `detail_display_stat`

What the report shows beside the result. It never changes pass or fail. A check that only says true or false hides
its numbers, so when a comparison changes, update this with it.

- Labelled values, one expression each:
  `{"Baseline": "B", "Test": "A", "% difference": "A.percent_difference_from(B)"}`.
- A single expression also works: `"detail_display_stat": "A"`.
- Show what the `stat` compares: the percent difference for a percent tolerance, the absolute one for an absolute
  tolerance.
- Very small values normally show in scientific notation. Only where they show as `0.0`, scale them and say so in the
  label: `{"Baseline (x1e-6)": "B * 1000000"}`.
- Run the check after changing it: an expression that errors here stops the check from reporting.

## Other common edits

| Wanted | Change |
|---|---|
| warn instead of fail | `"failtype": "warn"` on the check |
| fail only on a drop beyond 1% | `"stat": "A.percent_difference_from(B) >= -1"` (turn the sign round for a rise) |
| leave out some samples | `"_skip_ds_names": ["..."]` on the check itself. Inside `_variables` it has **no effect** |
| run only for some samples | `"_run_if"`, an expression per sample; the sample is skipped when it is false |
| let a few samples fail | `"pass_aggregate_check": {"type": "count_failed", "relationship": "gt", "threshold": 5}` fails the check when more than 5 fail. Add `"aggregate_check_only": true`, or one failing sample still fails it |
| missing values | both NaN counts as equal, one NaN fails. For a null, `A.equal_within(B, 5, null_ok=True)` fails without an error; `null_as_zero=True` treats it as 0 |
| show a table | `"visualization": "table"` with `"table_config": [{"title": "...", "table_values": "<rows expression>"}]` |
| show a chart | `"visualization": "chart"` with `"chart_config": [{"title": "...", "chart_type": "scatter", "chart_values": "<expression>", "settings": {"xaxis": "...", "yaxis": "..."}}]` |

- `visualization` on its own shows nothing: it needs the matching config.
- `table_config` and `chart_config` are per sample. Across all samples use `aggregate_table_config` or
  `aggregate_chart_config`, which read from `named_aggregate_stats`.
- For what goes in `table_values` or `chart_values`, and which chart types exist, look up the docs or the vocabulary.
- **The same change on many checks:** list the checks it will touch before changing them.
- **Comparing with a different baseline** (`versions`): an on-demand run replaces it with the page's baseline, so say
  it could not be verified here.

## Saving

Applying to the editor is not saving. If the user wants the change in a Test Block, hand over to `test-block-edit`.
