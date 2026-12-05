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

- `A.approx_equal(B)` allows an **absolute** 0.000001. It is not a percentage, and for values near or below that size
  it passes almost anything.
- `within_percent_of` is relative to the value in the brackets, so put the reference (usually the baseline) there. If
  that value is 0, only 0 passes.
- With a `stat` that is true or false, leave out `relationship` and `static`.
- Show the values with `detail_display_stat`, for example
  `{"Baseline": "B", "Test": "A", "% difference": "A.percent_difference_from(B)"}`.

## Saving

Applying to the editor is not saving. If the user wants the change in a Test Block, hand over to `test-block-edit`.
