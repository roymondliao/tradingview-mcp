---
name: tradingview-cli
description: Set up the TradingView CLI and use it for TradingView Desktop chart analysis, indicator exports, Pine Script development, multi-symbol scans, replay practice, strategy reports, and automated backtests.
---

# TradingView CLI

## Workflows

- To set up or troubleshoot the `tv` command, read [Set up the CLI](workflows/setup-cli.md).
- To create, modify, or validate a Run Config, read [Create a Run Config](workflows/create-run-config.md).

## Tool references

Read the references relevant to the task for CLI operations, parameters, data contracts, and verification details. Direct state or connection queries need only this entry point.

| User intent | Read |
| --- | --- |
| Review a chart, indicators, support/resistance, annotations, or screenshots | [Chart analysis](references/chart-analysis.md) |
| Preview or export a pane indicator’s bar values or graphics as JSON or CSV | [Indicator data export](references/indicator-data-export.md) |
| Create, modify, compile, or debug a Pine indicator or strategy | [Pine development](references/pine-development.md) |
| Screen multiple symbols or compare a Watchlist | [Multi-symbol scan](references/multi-symbol-scan.md) |
| Practice trades against historical bars in replay | [Replay practice](references/replay-practice.md) |
| Export Strategy reports/trades or analyze performance and equity | [Strategy report](references/strategy-report.md) |
| Invoke backtest run/resume/extend/update, inspect Config fields/artifacts, or import a Run | [Backtest Runs](references/backtest-runs.md) |

Analyzing existing artifacts starts with Strategy report. Set up the CLI and connect to Desktop only when the task needs those capabilities.

## Shared CLI entry point

Run from the task project's directory. If its `package.json` defines `scripts.tv`, use `npm run tv -- --version` and `npm run tv -- --help` to verify the project's entry point and use it for subsequent calls. Otherwise, verify `tv --version` and `tv --help` in the agent's shell. The help should identify the TradingView commands `state`, `study`, and `strategy`. If the entry point is missing or broken, follow [Set up the CLI](workflows/setup-cli.md).

Examples use `tv`. With a project script, run the same arguments as `npm run tv -- …`. Keep any Node runtime prefix selected during setup for subsequent commands. npm runs the script from its package directory. Use absolute file paths when a relative path could resolve differently there. Replace uppercase placeholders with task-specific values, quote paths and names containing spaces, and check unfamiliar options with command-specific `--help`.

## Connection and target context

Before Desktop-dependent work, run `tv state`. Use `tv tab list`, `tv study list`, and `tv strategy active` as needed to identify the intended tab, pane, and Strategy instance. Help and existing artifact analysis do not require a Desktop connection.

Desktop operations require a logged-in TradingView Desktop with CDP enabled. If preflight fails, inspect the structured error. A sandbox network failure alone does not prove Desktop is unavailable; use the normal approval mechanism for a permitted retry outside that restriction when needed. If the connection still fails, report the error and stop dependent operations. Use `launch` when starting Desktop is within the task.

Compatibility warnings on stderr are advisory. `compatibility status` reads the local record; `compatibility check` performs read-only verification. A successful `state` response does not establish full compatibility.

Use returned `entity_id` values and explicit `exchange:symbol` identities. For commands that accept pane selectors, pass the relevant flags on each invocation and verify the returned context. Runtime/URL Layout IDs and account Saved Layout IDs are different identifiers. Selecting a tab via a flag attaches only that CLI process to the target tab.

Commands such as `tv symbol`, `tv timeframe`, `tv indicator`, `tv draw`, `tv replay`, `tv pine set`, and `tv screenshot` use the active Desktop context. When needed, switch the visible tab with `tv tab switch TAB_INDEX` and focus the pane with `tv pane focus PANE_INDEX`. Verify the resulting context with `tv state` without selectors before acting. Recheck after a context change, an instance recreation, or a Desktop restart.

## Shared state and scope

Desktop is shared mutable state. Execute symbol, timeframe, Pine, Strategy, replay, and screenshot operations sequentially against one session.

Capture the initial chart context and track any entities created or changed. Restore temporary changes when appropriate; automated exports/Runs perform their own restoration, whose result should still be checked. Remove only temporary entities created by this task, by ID. Avoid blanket cleanup such as `draw clear`, which can delete existing user drawings.

Keep operations within the requested workflow: a scan does not imply editing a Watchlist; a report does not imply changing strategy inputs. Do not interpolate Pine source into shell commands; use `--file` or stdin redirection.

## Output and failures

When parsing JSON through a project script, use `npm --silent run tv -- state` or pass the relevant subcommand in place of `state`.

Keep stdout and stderr separate. Successful structured results use stdout; warnings, progress, and errors use stderr. Inspect error fields (`code`, `kind`, `phase`, `stage`, `retryable`) when present. Exit code `2` denotes a CDP failure; other nonzero results also need inspection. Run-specific interruption and recovery rules are in [Backtest Runs](references/backtest-runs.md).

State what was observed, exported, computed, or unavailable. Do not claim complete data from a partial response or claim a successful compile, backtest, or import without verification. Apply any Pine market settings and delivery requirements specified by the task project.
