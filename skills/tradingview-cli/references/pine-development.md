# Pine development

Use the shared invocation and target rules in [SKILL.md](../SKILL.md).

## Establish source and requirements

Determine script type, market, trading or indicator logic, inputs, and intended file from the request and repository context. Ask only for missing details that materially change the implementation.

For repository edits, read the specified `.pine` file first. For an editor/account script, use `pine get` or `pine get --script-id SCRIPT_ID`, then extract the returned source into the intended repository file. Do not overwrite local work with editor content without reconciling differences. Keep editing that same file throughout the workflow.

Before Pine work, explicitly read the repository's `docs/PINE_DEVELOPMENT.md`, including in sessions started at the repository root. It owns market-specific strategy settings and delivery requirements. Before writing code, consult the latest [Pine v6 reference](https://www.tradingview.com/pine-script-reference/v6/). Use `//@version=6`, the appropriate declaration, parameterized inputs, and clear comments. Store scripts under the appropriate `tradingview_script/` directory.

For strategies, follow the repository's TW/US declaration settings, and define entries, sizing, stop/profit/time exits, and risk controls appropriate to the requested design. Treat performance targets as evaluation criteria, not guaranteed results.

## Compile and iterate

1. `pine check --file PINE_FILE` performs a server-side compile check and returns the Candidate Input Schema without requiring a chart. It is not offline lint.
2. When chart application is requested, confirm the intended editor/pane, then run `pine set --file PINE_FILE` followed by `pine compile`.
3. Inspect compilation results and `pine errors` as needed. Correct the reported lines in the same repository file, then repeat the relevant check/compile after each change.
4. Re-read chart state after an instance changes; verify expected plots/signals with `screenshot --region chart`.

Do not treat a clean server-side check as proof that chart application succeeded. If Desktop or server compilation is unavailable, report the unverified step explicitly.

For Strategy evaluation, read [Backtest Runs](backtest-runs.md) for parameter experiments and [Strategy report](strategy-report.md) for canonical performance data. Compilation alone does not validate trading performance.

## Deliver

Provide the source path, logic and parameter changes, actual compilation/chart checks, and any outstanding limitations. When delivering a strategy, include the risk reminders defined in `docs/PINE_DEVELOPMENT.md`.
