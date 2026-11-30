# Run Config workflow

Use this procedure to create or modify a backtest Run Config, validate an existing config, or execute a requested
backtest through the `tv` CLI. Resolve strategy and account resources from the current task; no particular strategy,
layout, Watchlist, or market is the default for this workflow.

Read [SKILL.md](../SKILL.md) for CLI invocation, connection, and shared Desktop state rules. Use the
[Backtest Runs reference](../references/backtest-runs.md) for the current config contract, operation constraints,
artifact schemas, and recovery details. Keep task decisions here and tool contracts in that reference.

## 1. Establish scope and choose the operation

Determine whether the user wants a config, read-only validation, fresh backtest data, additional experiments,
or recovery of an interrupted Run. Creating a config alone does not imply formal execution. A request to produce
backtest data authorizes the corresponding execution; do not stop after preparing the config or passing preflight.

| Requested outcome | Workflow |
| --- | --- |
| Create or modify a config/template | Gather requirements, write the JSON, and validate it; report any unavailable runtime checks. |
| Validate an existing config | Read it and run read-only preflight without changing its experiment design. |
| Produce a new backtest | Use the specified config, preflight it, then execute `strategy run`. |
| Continue an interrupted or failed Run | Inspect its artifacts and use `strategy resume` with the same Run directory. |
| Append parameter experiments to a succeeded Run | Prepare an extension config and use `strategy extend`. |
| Refresh the saved experiment collection with current data | Use `strategy update` against a succeeded Run. |

For `resume`, `extend`, or `update`, inspect the existing Run and follow the operation-specific rules in the
[reference](../references/backtest-runs.md#extend-and-update). Do not create a replacement baseline config or start
a new ordinary Run when the requested operation depends on existing artifacts.

## 2. Resolve experiment requirements

Read any user-specified config and Pine source first. Resolve the following from explicit instructions, the selected
config, repository context, and account discovery as needed:

- Pine source file and exact account Saved Strategy name; these may differ from the filename and Pine display title.
- Exact layout name, zero-based pane index, and exact Watchlist name.
- Chart timeframe, intended date filters, and strategy inputs or comparison parameters.
- Output directory and format, experiment purpose, and any existing Run directory involved.

Preserve the supplied experiment unless the user requests a change. Existing configs can provide structural examples,
but their strategy names, account targets, inputs, and paths are task-specific values. Never adopt them as defaults
for another experiment. Check that the description agrees with the effective fields; flag a mismatch without silently
changing the target to match prose.

Ask only when missing or conflicting information materially changes the experiment and cannot be resolved from available
context. Record any assumptions. Date filters belong to strategy inputs when supported; `backtest.timeframe` controls
the chart resolution, not the date range.

## 3. Create or modify the JSON only when needed

For a new config, use the repository's [shared template](../../../../tradingview_run/run-config.template.json) if applicable.
Copy it to the intended config location and replace all `REPLACE_WITH_...` placeholders. The template supplies structure;
its pane index, timeframe, format, and baseline set still need to match the task. Never execute an unresolved template.
For an existing config, edit only the requested fields. When changing the template itself, retain generic placeholders
for task-specific resources.

Populate fields according to the [Config field contract](../references/backtest-runs.md#config-and-preflight).
Use supported fields only; JSON does not allow comments. Keep descriptions consistent with the configured experiment.
An explicit Run ID must be unique; leaving it out lets the CLI generate one.

Resolve `strategy.file` and `output.directory` relative to the JSON file's directory, not the shell working directory.
Recalculate them whenever a config is copied or moved. Verify that the source resolves to the intended existing file
and the output resolves to the intended destination. The local convention is configs under `tradingview_run/run_config/`
and artifacts under the ignored `tradingview_run/output/`; preserve an explicitly chosen destination.

For parameter experiments:

1. If comparisons are unspecified, use one `baseline` set with `"inputs": {}`. This applies no overrides to the CLI's
   resolved base inputs; it does not guarantee Pine source defaults. Inspect and record the effective inputs, or specify
   explicit overrides when fixed parameters are required.
2. Verify overrides against the target strategy's Candidate Input Schema, available from dry-run or `pine check --file`.
   Check input names/IDs, types, and constraints. Never copy another strategy's inputs without verification.
3. Each set applies to the same base inputs; overrides do not accumulate across sets. Use unique names that satisfy
   the reference's naming rules.
4. Each set runs across the entire frozen Watchlist. Establish the parameter-set count × Symbol count before execution
   and communicate the scope, especially for a large batch. This is not an additional approval step for an already
   requested backtest.

## 4. Validate locally, then resolve Desktop resources

First check JSON syntax, required fields, unresolved placeholders, source/output paths, parameter-set names, and any
explicit Run ID collision. Static checks do not establish account resource availability or runtime input validity.

For Desktop-dependent validation, run from the repository root using the shared entry point:

```bash
source .venv/bin/activate
fnm exec --using=22 npm run tv -- state
fnm exec --using=22 npm run tv -- strategy run --config CONFIG_PATH --dry-run
```

`CONFIG_PATH` and `RUN_DIRECTORY` in commands are placeholders for actual paths; quote paths containing spaces.
Inspect `package.json` to locate the configured CLI checkout and consult command-specific `--help` for unfamiliar options.
Use account discovery such as `tab list` when needed to resolve the requested context. The currently active tab is not
necessarily the config's target layout. Follow the shared connection/retry rules if Desktop access fails.

Inspect the dry-run result rather than only its exit code:

- `success`, `valid`, `errors`, and each `blocked` entry.
- Resolved layout, pane, exact Saved Strategy, and Watchlist; snapshot completeness and Symbol count.
- Strategy synchronization plan: account create/update/reuse and pane add/refresh/reuse.
- Candidate input validation, runtime validation, and the effective input fingerprint when available.
- Resolved source and output paths, parameter-set count, and planned workload.

Runtime parameter validation can remain pending until formal synchronization creates or refreshes the target strategy.
When candidate validation passes and this is the only pending item, explain it and proceed if formal backtesting was
requested; do not treat all `blocked` entries as harmless. Resolve actual validation errors before execution. Dry-run
does not validate every Watchlist Symbol; formal execution performs that check before strategy synchronization.

If a required connection or validation remains unavailable, report completed static checks and the exact unverified or
failed step. Do not claim preflight passed or substitute a different layout, Watchlist, or strategy to make it pass.

## 5. Execute the requested operation and monitor it

For a new backtest, execute the same validated config:

```bash
source .venv/bin/activate
fnm exec --using=22 npm run tv -- strategy run --config CONFIG_PATH
```

Formal execution repeats preflight, freezes and validates the Watchlist, synchronizes the private Saved Strategy and
pane instance, applies parameter sets, and writes durable artifacts. It may create or update a private script; it does
not publish it. Keep Desktop mutations sequential and avoid interacting with the target pane while the batch runs.

For other operations, use these suffixes with the same `fnm exec --using=22 npm run tv --` prefix:

| Operation | Command suffix |
| --- | --- |
| Continue the same Run | `strategy resume --run-directory RUN_DIRECTORY` |
| Validate appended experiments | `strategy extend --run-directory RUN_DIRECTORY --config CONFIG_PATH --dry-run` |
| Execute appended experiments | `strategy extend --run-directory RUN_DIRECTORY --config CONFIG_PATH` |
| Validate a refresh | `strategy update --run-directory RUN_DIRECTORY --dry-run` |
| Execute a refresh | `strategy update --run-directory RUN_DIRECTORY` |

Extension configs preserve the complete existing parameter-set prefix and append new entries. Update uses persisted
source, effective inputs, and frozen Symbols rather than a replacement config or the current Watchlist. Verify the
operation's invariants in the reference before proceeding.

Track the actual Run directory returned or created by the CLI; a dry-run's generated ID is not the formal Run ID.
Monitor process output and durable Run/manifest summaries, and report meaningful progress. Keep stdout separate from
stderr when parsing JSON. On nonzero exit, inspect structured errors and partial artifacts before deciding recovery.

If interrupted, allow graceful finalization and resume the same Run directory, including the new directory created by
an interrupted update. Do not overwrite artifacts, alter schema labels, or rerun the entire batch merely to bypass an
error. Follow the [recovery rules](../references/backtest-runs.md#artifacts-and-recovery).

## 6. Verify results and deliver evidence

Before calling a backtest complete, verify:

- Run and experiment terminal statuses, successful/requested counts, and all failures or skipped Symbols.
- Every successful Symbol has its report, complete trade export, and successful reconciliation.
- Persisted strategy/source identity, effective inputs, timeframe, and frozen Watchlist match the intended experiment.
- Actual coverage from each `report.json` under `calculation.range`; a configured end date is not proof of data availability.
- Strategy inputs are restored to the captured base values and the expected pane strategy remains, using read-only
  inspection when necessary. Chart Symbol and timeframe may remain at the last work item under the Run contract.

Do not count CSV leg rows as separate trades. For performance analysis, follow the
[Strategy report reference](../references/strategy-report.md). A partial Run can contain usable data but must be
reported as partial; distinguish it from a complete experiment collection, including inherited experiments for extensions.

For config-only work, deliver the config link, experiment design, assumptions, output destination, and validation results,
including pending synchronization or unavailable checks. For executed backtests, also provide the actual Run link,
status, counts, coverage, and verification outcome. Treat platform ingestion as a separate requested step and check
producer/consumer artifact compatibility before attempting it.
