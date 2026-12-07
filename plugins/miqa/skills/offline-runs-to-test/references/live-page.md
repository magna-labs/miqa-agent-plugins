# Live progress page

A private page that fills in while quick mode works, so the user can watch and open objects as they appear. When the
run ends it is the run report: no separate report page is published. Only when the user chose it in the confirmation. If
publishing it or writing its data fails, say so in one line and carry on: the
page never stops or delays the test.

## Start it

Before the first write:

1. Publish `live-template.html` from this skill's folder, unchanged, as a new private artifact (icon `activity`). The
   publish tool may refuse files inside the plugin folder ("only files this session is allowed to read"). If so, copy the
   template to the scratchpad as `index.html` with `cp` and publish that copy.
2. Declare its capabilities as `{"db": {"rules": [{"path": "", "read": "view", "write": "admin"}]}}`.
3. Write the first state to the document `run/state`.
4. Give the user the link on its own line, and copy it to the clipboard where available.

Tool names for publishing, declaring and writing differ between Claude clients; use the ones offered.

## Wait for the user

Only when the user chose *Yes, and wait for me to open it before you start*. Write the first state with `status`
"running", every step "waiting", the plan in `input`, `now` set to "Plan ready. Waiting for your go.", and leave
`started_at` out so no timer runs. Give the link, then say in one line "The page is ready and nothing has been created
yet. Say go when you want me to start.", and stop. Do not use the prompt tool for this: a plain message keeps the
screen free to show the page. Any reply that says to start (go, start, yes, ok) begins the writes: set `started_at`
from the clock in the first merge and clear `now`. A request to change something goes back to the plan, and the page's
`input` is rewritten before waiting again. The page's "updated Ns ago, still working" line keeps counting while it
waits; that is expected.

## The state

One document. Create it with a set, then merge changes into it, passing the version returned by the last write.

```
{"title": "<test name>", "breadcrumb": "<pipeline name> / New test",
 "started_at": "<ISO 8601 UTC, read from the clock>", "finished_at": "<same, at the end>",
 "status": "running|passed|warning|failed|stopped", "summary": "",
 "now": "only before the run starts, such as waiting for the go",
 "columns": ["<baseline version>", "<test version>", "Check"], "samples": ["<sample>"],
 "locations": {"<sample>": {"0": "s3://bucket/folder", "1": "s3://bucket/folder"}},
 "steps": {"0": {"name": "Create versions", "state": "waiting|running|done|failed", "detail": "",
                 "group": "<heading this step sits under>", "started_at": "<ISO UTC>", "finished_at": "<ISO UTC>",
                 "progress": {"done": 4, "total": 8},
                 "links": [{"label": "", "href": "https://..."}]}},
 "cells": {"<sample>": {"0": {"state": "done", "text": "Done", "link": {"label": "", "href": "https://..."}}}},
 "input": {"summary": "", "creates": "", "assumptions": {"0": ""},
           "columns": [{"name": "", "role": "", "path": true}],
           "rows": {"0": {"cells": [""], "status": "Used|Skipped", "tone": "warning", "note": ""}},
           "pairs": {"baseline": {"title": "Baseline parent folder", "path": "bucket/prefix/v1"},
                     "test": {"title": "Test parent folder", "path": "bucket/prefix/v2"},
                     "rows": {"0": {"sample": "S01", "match": "exact|ignoring case|containment",
                                    "baseline": {"name": "S01", "files": 6, "tone": "warning"},
                                    "test": {"name": "S01", "files": 6, "tone": "warning"},
                                    "status": "Used|Skipped", "tone": "warning", "note": ""}}}},
 "checks": {"0": {"name": "", "description": "", "state": "waiting|running|done|warning|failed", "text": "", "note": ""}},
 "next": {"0": ""}, "unverified": {"0": ""},
 "log": {"1": "Created version ..."}}
```

- With one version, `columns` is that version and `Check`, and cell keys are `0` and `1`.
- **Plan tab.** Write `input` before the first write, so the page shows what the run was given and what it will do. A
  "Plan" tab appears next to "Run" only when `input` is there. Copy it from the plan printed for the confirmation:
  - `summary`: the source and what was read, such as "wide-samples.csv · wide layout, one row per sample · 5 rows".
  - `creates`: the counts, as one phrase ("2 versions, 8 executions, 1 dataset group, ..."), shown after "This run will
    create".
  - `assumptions`: the plan's assumptions, one short sentence each.
  - `columns` and `rows`: the raw input, as it was given, unedited. Each column has a `name`, a `role` (for example
    "sample name", "baseline location", or "ignored") and `path: true` for locations. Each row has its `cells` and a
    `status` of `Used` or `Skipped`; a skipped row has `tone: "warning"` and a `note` saying why. The "In this run"
    column is that status; do not put colour or marks in the cells.
  - **For a file,** one row per row of the file. Show the first 50 rows and say "and N more" in `summary`.
  - **For parent folders,** write `pairs` instead of `columns` and `rows`; the page then draws a schematic: the two
    parent folders on top, and one row per sample joining its folder in each version.
    - `baseline` and `test` each have a `title` and the parent folder's `path`.
    - One row per **sample**, not per folder. `baseline` and `test` hold the folder `name` and its `files` count. Set
      `tone: "warning"` on a folder whose count differs from its partner, and on the row, with `note: "file count
      differs"`. The page leaves a folder's name out when it equals the sample name.
    - `match` is how the folder was matched to the sample: `exact`, `ignoring case`, or `containment`. Anything but
      `exact` is shown beside the row's status, so the odd matches stand out. Do not put it in the folder names.
    - A folder with no partner, or one of several candidates for the same sample, has no pair: give it its own row,
      `Skipped`, with the reason in `note`, and leave the missing side's `name` empty.
    - With more than 12 samples the page draws a table instead (Sample, the two folders, Files), from the same data.
  - Send locations and names only, as for the rest of the page.
- **Checks card.** Once the checks are decided (the basic check, suggested ones or the user's requirements), list them in
  `checks`, in the order they were drafted: each check's `name` and its one-sentence `description`, written for the
  person watching. Leave `checks` out for the basic check alone, or when none were drafted. The card sits under Samples.
  - **State follows the proving stages, not each check.** All the checks are sent together in one call per stage, so they
    all show the same state while a stage runs (`running`, with `text` such as "Passed on S01 · trying S04, S03") and all
    get their results at once when it returns. Do not show one check running while the others wait.
  - **After a stage,** put each check's own outcome in `text` for the samples tried so far, such as "Passed on S01 ·
    flagged on S03", with `state` `warning` or `failed` if it flagged any and `done` if not.
  - **These are not the saved run's results.** They cover only the samples tried while proving. When the saved run's
    results are read, replace `text` with the run's own totals, such as "Flagged on 3 of 4".
  - **Keep `text` short.** It is a badge beside the check's name, so a long one squeezes the name into a narrow column
    and runs off the card. Use a count ("Flagged on 2 of 5", "Passed on 5 of 5") and put which samples and what differed
    in `log` lines instead, and at the end in `note`.
- **Files column.** When the folder listing gave file counts, add a `Files` column before `Check` and fill it before any
  execution is created, e.g. `6 → 5` (baseline → test) or just `6` with one version. Give a cell whose counts differ
  `tone: "warning"`. Counts only; do not add sizes or names. Cell keys follow the column order, so `Check` moves to the
  next index. The report page, when one is published, carries the same column. With two versions and a Files column the
  columns are baseline,
  test, Files, Check, so one sample's cells are:
  `"S03": {"0": {"state": "done", "text": "Created"}, "1": {"state": "done", "text": "Created"},
  "2": {"state": "done", "text": "6 → 5", "tone": "warning"}, "3": {"state": "warning", "text": "2 flagged"}}`.
- `steps`, `log`, `next`, `unverified` and each sample's cells are maps keyed by number as text, so a merge touches only
  what changed.
- Cell keys are column indexes. `tone` (`warning`, `failed`) on a cell overrides its colour.
- `steps` leave out anything the plan does not do. Usual names: `Create datasets`, `Create versions`,
  `Create executions`, `Create dataset group`, `Create test block and chain`, `Run checks`.
- Put every `locations` entry in the first state, so folders can be checked before executions are created. Use the
  scheme of the bucket's provider (`s3://` or `gs://`).
- Links must be full `https` URLs the server returned, or built from its web origin. Offline versions are at
  `/workflow_version/<id>`.

## Keep it up to date

Update when a step starts and ends, and every few executions, one write at a time.

**Write the page right after every write to Miqa, before the next call.** This includes the handoff into another
skill: finish the page update for the step that just ended, and mark the next step running, before invoking
`assertion-translator` or any other sub-skill. The page only shows what was written to it, so a gap in updates
leaves it stuck on the last step ("Creating the dataset group" long after the group exists). While proving checks,
update the "Prove the checks" sub-steps after each ad hoc run, not once at the end.

Every cell starts as "Queued", so each one has to be written: after a version's executions are created, set that
version's cell for every sample to `done` with the text "Created" (no execution id in the chip: ids are bulky and
mean nothing to the reader; add a `link` only if the server returned a full URL); when the results are read, set each sample's `Check`
cell. A cell nobody writes stays "Queued" for the whole run.

Group related steps. Consecutive steps with the same `group` show under one heading that carries the group's overall
state and "n of m done", with the steps indented below it. Use it for the checks: group `Prove the checks` holds
`Draft the checks`, `Check the draft is well formed`, `Run on one sample against itself` and `Run on the chosen sample pairs`,
and each one is marked done as it finishes, so the slowest stage shows movement instead of one spinner. Steps with no
`group` stay at the top level.

**Put every progress line on the page.** Add each line you tell the user while working (see "Stay live" in `SKILL.md`) to
`log`, in the same words, and what was found too ("S03 v2 has no BAM index"). While the run is going, the page also
shows the newest `log` entry in the blue line at the top, so write an entry when it happens, not in a batch afterwards.
Send it in the same write as the step or cell change where there is one.

Write for the person watching, not for the agent. A step `detail`, a `log` entry and the `summary` say what
happened or what is being waited on, in plain words ("All 4 checks ran on all 4 samples"). Leave out tool names, how many
times something was read or retried, and timings of individual calls. Say "deliberate always-failing checks" rather than
"sentinels".

Make slow steps feel alive:
- Set `started_at` on the state and on each step when it starts, and `finished_at` when it ends, both read from the
  clock. The page shows a running clock per step and the total.
- Put `progress` on any step that has a count (executions created, checks proven) and update it every few items. The
  bar moves inside the step.
- Keep each `log` entry short enough to read as the blue line ("Waiting for the comparison run to evaluate 4 checks").
- A running cell shows a spinner. The page says "still working" itself when nothing has changed for 20 seconds, so do
  not repeat a line just to say you are still waiting.

## What was found

Once the executions are created, read the outputs of one execution per version (`inspect_execution_outputs`) and add
one `log` line saying what was found: the file types, the table columns, and any difference between the versions. The
folder listing gives only counts, so this cannot go in the plan.

## Finish it

Set each sample's `Check` cell from what the server reported, then `status`, `summary` and `finished_at`. If the server
reports a result only for the run as a whole, say that in `summary`. If results are still pending, leave `status` as
`running` and say so in `summary`. If you stop early, mark the current step `failed` and set `status` to `stopped` with
the server's message.

The finished page is the report, so also write:
- each check's `note`: what was found, naming the samples and values ("S03: no .bam.bai");
- `unverified`: what the run did not check, and that nothing existing was changed;
- `next`: the follow-ups offered at the end (see Q6 in `SKILL.md`), one sentence each;
- a link to the results among the last step's `links`.

The assumptions are already on the Plan tab. If these writes fail, publish the report page instead (Q5 in `SKILL.md`).

Report only what the server reported. Never put file contents or dataset metadata on the page.
