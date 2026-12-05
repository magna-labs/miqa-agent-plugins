---
name: tabular-deep-dive
description: Use when the user wants to design tests for one tabular output file (CSV, TSV, VCF, a table) from a Miqa execution, e.g. "deep dive this file", "what should we test in this VCF", "help me write checks for this table". Profiles the real values with unsaved ad hoc checks, asks a few leading questions (compare or standalone, row key, expected ranges), then drafts and proves checks. Saves nothing without a yes.
metadata:
  summary: Work out what to test in one table file, from its real values.
  version: 0.2.0
---

# Tabular deep dive

One file at a time. Look at the values, ask what the values cannot tell, then draft checks. Nothing is saved until the
user says so.

## 1. Pick the file

Need an execution id (and a baseline execution id of the same dataset if there is one) and the file. Use
`inspect_execution_outputs` for headers and types. It does not list a VCF as tabular: set `"filetype": "vcf"` on checks
for one.

## 2. Profile with unsaved ad hoc checks

Tell the user first that sample rows and summaries of this file will be read into the conversation, and skip columns
they name as sensitive. Use `run_adhoc_assertions`, passing the same execution as baseline and test. Profiling checks
are `tabular_mdo_eval` with `"failtype": "warn"`, `"stat": "data.rows.count >= 0"` and the value in
`detail_display_stat`; read it from `diff_details`. Keep one run to a handful of checks, the response repeats them all.

| Want | `detail_display_stat` | Result when tried |
|---|---|---|
| sample rows | `data.rows.head(5)` | works |
| column names | `data.rows.columns` | works |
| row count | `data.rows.count` | works |
| numeric count, min, max, mean, median | `data.rows.describe_numeric()` | works |
| distinct values of a text column | `data.rows.map('CHROM').unique` | works |
| number of distinct values | `data.rows.map('POS').unique.count`, `len(... .unique)` | **no result** (incomplete) |

Standalone rules about values work as a count of violations bound in `_precompute`, with `stat` `BAD == 0` and detail
`BAD`: `data.rows.filter_expr("DP < 10").count`, `data.rows.filter_expr("CHROM not in ['chr1','chr2']").count`
(tried and working). Use `filter_expr` strings, not lambdas.

`helper_info.tabular_helpers` in the response also lists empty, numeric and string columns.

`head(5)` is the first rows, not a random sample: say so, and never conclude anything from it alone.

### Cap the first look at 1,000 rows

Add to every profiling check: `"read_configuration": {"max_lines": 1000, "always_write_prefixes": ["#"]}`. Miqa stops
reading the file there (tried on a VCF: with `max_lines` 20 a 40-row file gave 20 rows). `#`
lines, the VCF header included, are kept and not counted; in a CSV or TSV the header line counts, so use 1001.

- These are the **first** lines, not a random sample. A sorted VCF may show one chromosome. Say how many rows were
  read, and call everything from it a guess.
- After the user answers, confirm on the **whole file** (no `read_configuration`) only what their answers depend on:
  the row key, min and max, allowed values. Proving the drafts does this.
- If the row count equals the cap, the file is probably longer; never report it as the row count.
- **Never put the cap in a check you hand over or save:** it would silently test only the first rows.

### Prove the row key (tried on a small file only)

- One column: `stat` `data.rows.frequency('POS').is_unique`. On a column with repeats (`CHROM`) it failed, and
  `data.rows.frequency('CHROM')` as the detail shows the counts.
- Several columns: `_precompute` `{"G": "data.rows.group_by(['CHROM','POS','REF','ALT'])"}`, `stat`
  `len(G.keys()) == data.rows.count`, detail `len(G.keys())`. Grouping by `CHROM` alone failed, as it should.
- `G.keys().count` gives no result; use `len(...)`.

Group keys are the values joined with `__`, so say so if values could contain that. Always include one column set that
must not be unique, and prove the key on every sample you check. Once proven, offer it as a check: a duplicate row is
worth catching.

## 3. Compare with the baseline, if there is one

Group `paired_tabular_mdo_eval`, `"versions": [-1]`:
`_precompute`: `{"C": "data_baseline.rows.compare_all_fields(data_test.rows, on=[<key>], default_threshold=0)"}`,
`stat` `C.summary().is_match_within_threshold`, detail `C.summary().summary_message`. If the two files are identical,
say the comparison has not been shown to catch anything.

## 3b. Compare the file lists, always

A table check never notices a missing file. With a baseline, run group `paired_file_collection`, `"versions": [-1]`:
`stat` `data_baseline.files.map('basename').sorted_alphabetically() == data_test.files.map('basename').sorted_alphabetically()`,
detail `data_test.files.map('basename').sorted_alphabetically()`. It passed on a matching sample and failed
on one missing a `.bam.bai`. If names carry run ids or dates, say so and compare a normalised name
instead. Without a baseline, compare the test samples' file lists with each other and report differences.

## 4. Report the profile, then ask

Profile **at least two samples, three when there are three,** before suggesting any number or fixed set, and show what
each showed. A suggested threshold comes from all of them, and is still only a suggestion.

A short table: column, type, what was seen per sample, what it might mean. Then at most four questions, with a question tool where the
client has one, each with a suggested answer, only where the profile leaves something open:

1. Compare with a previous run, check the file on its own, or both?
2. Which columns identify a row? (suggest a key you have already proven unique)
3. Which columns have a range or a fixed set of values that must hold? (suggest from what was seen)
4. How much may numeric values change, and which columns may change freely?

**An observation is not a requirement.** Never turn "always X in this file" into a check without a yes, and never
invent a threshold: without one the check only reports.

## 5. Draft and prove

Follow `miqa:assertion-translator` for the check shapes. Favour `paired_tabular_mdo_eval` over `tabular_mdo_compare`
for comparisons. Group names equal the check type. Run every draft unsaved on the same sample, on at least one other
sample, and with one always-false check per check type, which must fail. Ranges seen on one sample are too tight until
other samples agree: in the first trial a minimum depth taken from one sample failed on the next one. Report that as
a question (data problem, or threshold too tight?); never loosen a requirement to make it pass.

Compare file counts too (`execution_stats.file_count` in the response): a missing file is worth reporting even when
every table check passes.

## 6. Hand over

Show the checks and what each run showed, with the file list result. Offer an Output Explorer link. Saving to a test
block needs a separate yes.

## 7. Summary page (offer it, don't just publish)

Ask once whether to make a summary page, saying it is stored on claude.ai. On a yes, fill `summary-template.html` from
this folder and publish it as a private artifact (icon `report`). Put summaries only; include sample rows only if the
user asks for them, and never values from columns they marked sensitive. Do not restyle the template. Where artifacts
cannot be published (such as web chat), use that client's report button or give the tables in the reply.
