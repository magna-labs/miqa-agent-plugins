---
name: test-chain-explainer
description: Use when the user asks what a Miqa test chain or a test chain run tests for, e.g. "what does this run test for", "what does this chain check", "summarize the tests in this chain", "what is this run actually testing", from a chain run page, a chain page, a run id or a chain name (via a connected Miqa MCP server). Reads the current assertions of every test block in the chain and summarizes them together in plain English, without reading any results. For one test block's checks in depth use assertion-explainer; for what passed or failed use version-rollup or the run's own results.
metadata:
  summary: Explain what a test chain run tests for, from its test blocks' current checks.
  version: 0.2.0
---

# Test Chain Explainer

A test chain run is made of test blocks, and each block holds the checks. This skill answers "what does this run test
for?" by reading those checks and summarizing them across the whole chain. It never reads results: do not call the
results, report, summary or metrics tools. The answer is the same whether the run passed or failed, because it describes
the tests, not the outcome.

It calls `get_test_chain_run_environment` (always with `light` set to true), `api_get_test_block_version`,
`find_test_chain_runs_by_chain_name` and `get_output_explorer_vocabulary` on whichever Miqa MCP server is connected
(some deployments prefix the tool names with `api_`). It only reads.

## Procedure

1. **Find the run.** The ways in:
   - **A chain run id or link** (the chain run page passes its own id): use it.
   - **A chain name or the chain page:** call `find_test_chain_runs_by_chain_name` and take the newest run of the
     chain you were given. Several chains can share a name; if the results span more than one `testchain_id`, show the
     ids and names and ask which, as `test-block-history` does. A chain with no runs has no block list to read: say so
     and stop. Say which run you took the blocks from.
   - **Bare numbers:** a Test Chain Run id and an Execution id can overlap numerically, so ask which it is before
     resolving.

2. **List the blocks, in one call.** Call `get_test_chain_run_environment` for the run with `light` set to **true**. Always
   set it: without it the call loads every block run in full, stored results included, which is slow and can take
   minutes on a chain with large results, and it adds nothing this skill uses. Each entry in `test_blocks` has the
   block's `testblock_id` and `testblock_name`, the `testblock_version_id` the run used and that version's full
   `assertions`, the block's `current_testblock_version_id`, and `run_used_current_version`.

3. **Use the current version, with no lookup per block.** Compare each block's two version fields from step 2; do not
   call a version-history tool for each block.
   - `run_used_current_version` is true: use the `assertions` already in the entry. No further call.
   - It is false: the block was edited after the run. Fetch the current version once with
     `api_get_test_block_version(current_testblock_version_id)` and describe that one. Say once, in that block's
     heading, that the run used an older version, for example "run used version 1245; current is 1262". The run's
     results may reflect the older checks, and the reader should know the description is of the current ones.

4. **Read the checks the way `assertion-explainer` does.** Follow its steps 2 to 4 for every block, once for the whole
   chain: call `get_output_explorer_vocabulary()` once and keep it; resolve `_extends`, `_variables` and `_precompute`
   before explaining; and for each check say what data it reads, what it compares with, the computation in resolved
   field names, and the pass condition. Never explain a check type or operator from memory. If the vocabulary and the
   docs tools do not cover one, say it is unconfirmed.
   Also carry each check's `failtype`: whether it fails the run or only warns.

5. **Write the summary.** Keep it short enough to read in a minute.
   - **First, one paragraph for the whole run:** what it tests for, in the reader's terms, for example "output files are
     complete and non-empty, the metrics table is well formed, and the files and columns match the previous version".
     Infer this from what the checks read, not from the block names alone.
   - **Then one entry per block:** its name and version, and one line per check saying what it looks at, what it
     compares with, and whether it fails or only warns. When many checks share a template, explain the template once
     and list what varies as a compact table.
   - **Group and merge:** if several blocks check the same kind of thing, say so once instead of repeating it.
   - **Say nothing about results,** about whether the run passed, or about what the chain does not test.
   - End with anomalies worth a reader's attention (a duplicate check, a fixed baseline file, a block that has no checks)
     as a short "Notes" list, if there are any.

6. **Point forward.** For one block's checks in more depth, hand off to `assertion-explainer`. For how a block changed
   over time, hand off to `test-block-history`. For what passed or failed, say that this skill does not read results and
   point to the run's own results.

## Notes

- Read-only. This skill never creates or edits a test block, version, chain or run.
- It uses no results data, so it is fast: one light environment call, one version fetch only for a block edited since the
  run, and one vocabulary call.
- Name the run and chain you used, and each block's version, so the reader knows what was described.
