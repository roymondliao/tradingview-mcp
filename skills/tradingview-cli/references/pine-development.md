# Pine development

Use the shared invocation and target rules in [SKILL.md](../SKILL.md).

## Establish source and requirements

Determine script type, market, trading or indicator logic, inputs, and intended file from the request and repository context. Ask only for missing details that materially change the implementation.

For repository edits, read the specified `.pine` file first. For an editor/account script, use `pine get` or `pine get --script-id SCRIPT_ID`, then extract the returned source into the intended repository file. Do not overwrite local work with editor content without reconciling differences. Keep editing that same file throughout the workflow.

If the task project has Pine instructions such as `docs/PINE_DEVELOPMENT.md`, use its market settings, file conventions, and delivery requirements. Save scripts at the requested path or follow the task project's existing structure. For new scripts, use `//@version=6` and consult the [Pine v6 reference](https://www.tradingview.com/pine-script-reference/v6/) for the appropriate declaration and inputs. Respect the existing Pine version when editing a script unless the task calls for a migration.

For strategies, apply the requested market settings and define entries, sizing, exits, and risk controls appropriate to the design. Treat performance targets as criteria to evaluate.

## Compile and iterate

1. `pine check --file PINE_FILE` performs a server-side compile check and returns the Candidate Input Schema without requiring a chart. It is not offline lint.
2. When chart application is requested, verify that the intended tab and pane are active before running `tv pine set --file PINE_FILE` followed by `tv pine compile`.
3. Inspect compilation results and `pine errors` as needed. Correct the reported lines in the same repository file, then repeat the relevant check/compile after each change.
4. Re-read chart state after an instance changes; verify expected plots/signals with `screenshot --region chart`.

Do not treat a clean server-side check as proof that chart application succeeded. If Desktop or server compilation is unavailable, report the unverified step explicitly.

For Strategy evaluation, read [Backtest Runs](backtest-runs.md) for parameter experiments and [Strategy report](strategy-report.md) for canonical performance data. Compilation alone does not validate trading performance.

## Deliver

Provide the source path, logic and parameter changes, actual compilation/chart checks, and any outstanding limitations. Include risk reminders specified by the task project when delivering a strategy.
