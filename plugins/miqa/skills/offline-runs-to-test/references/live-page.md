# Live progress page

A page in Miqa that fills in while quick mode works, so the user can watch and click into objects as they appear. It
needs the create-test-setup and update-test-setup operations. If they are not offered, or a call to either fails, say so
in one line and carry on without the page. The page must never stop or delay the test.

## Start it

Right after the confirmation and before the first write, create the setup:

- `title`: the test name.
- `steps`, in this order, leaving out any the plan does not do: `Create datasets`, `Create versions`,
  `Create executions`, `Create dataset group`, `Create test block and chain`, `Run checks`.
- `columns`: the version names (baseline first), then `Check`.
- `samples`: the sample names being run.
- `org_id` when the user belongs to several organizations.

Give the user the returned `resource_url` at once, on its own line, and copy it to the clipboard with `pbcopy` where
available.

## Keep it up to date

Steps are addressed by zero-based index in the list you sent.

- When a step starts: set it to `running`. When it finishes: `done`, with `links` to what it created, given as
  `{"type": ..., "id": ...}`. Types: `version`, `execution`, `datasource_group`, `test_block`, `test_chain`,
  `test_chain_run`.
- When a write returns several objects, put them all in one update. When executions are created one call at a time,
  send an update every few executions and set the step `detail` to the count, for example `5 of 10`.
- For each sample's execution: a cell with the sample, the version column, `done` and the execution link.
- Add a short `log` line for each thing created.
- Do not send an update just to say you are still waiting. The page already shows how long ago it last changed.

## Finish it

- After the results check, set each sample's `Check` cell from the result the server reported (`done` with `text`
  such as `Pass` or `Warn`, or `failed`), mark `Run checks` accordingly and set `status` to `passed`, `warning` or
  `failed`. Put one sentence in `summary`.
- If the results are still pending, leave `status` as `running` and say in `summary` that the results were not ready,
  with a link to the chain run on the `Run checks` step.
- If you stop early (a failed write, or the user stops you), mark the current step `failed` and set `status` to
  `stopped` with the server's message in `summary`.

Report only what the server reported. Send sample names, version names, ids and check outcomes; no file contents and
no dataset metadata.
