---
name: tradingview-cli
description: Use TradingView Desktop for chart analysis, indicator data exports, Pine Script development, multi-symbol screening, replay practice, strategy reports, exports, Run Config creation, and backtest run/resume/extend/update through this project's Node 22 tv CLI.
---

# TradingView CLI

## Task SOPs

`workflows/` contains task procedures: what information to gather, the order of work, decision points, and delivery criteria. When creating or modifying a Run Config or its template, first read [Create Run Config SOP](workflows/create-run-config.md), then consult the tool reference it links as needed.

## Tool references

`references/` documents CLI operations, parameters, data contracts, and verification details. Read only the relevant documents; do not load every document by default. Direct state or connection queries need only this entry point.

| User intent | Read |
| --- | --- |
| Review a chart, indicators, support/resistance, annotations, or screenshots | [Chart analysis](references/chart-analysis.md) |
| Preview or export a pane indicator’s bar values or graphics as JSON or CSV | [Indicator data export](references/indicator-data-export.md) |
| Create, modify, compile, or debug a Pine indicator or strategy | [Pine development](references/pine-development.md) |
| Screen multiple symbols or compare a Watchlist | [Multi-symbol scan](references/multi-symbol-scan.md) |
| Practice trades against historical bars in replay | [Replay practice](references/replay-practice.md) |
| Export Strategy reports/trades or analyze performance and equity | [Strategy report](references/strategy-report.md) |
| Invoke backtest run/resume/extend/update, inspect Config fields/artifacts, or import a Run | [Backtest Runs](references/backtest-runs.md) |

For example, developing and evaluating a strategy uses Pine development → Create Run Config SOP → Backtest Runs → Strategy report. Analyzing existing artifacts starts with Strategy report and need not connect to Desktop unless fresh data is requested.

## Shared CLI entry point

Run from the trading repository root. Activate its virtual environment in each shell invocation and pin Node.js 22 for npm as well as the CLI:

```bash
source .venv/bin/activate
fnm exec --using=22 npm run tv -- --version
fnm exec --using=22 npm run tv -- --help
```

References use command suffixes such as `symbol TWSE:2330`. Prefix each with `fnm exec --using=22 npm run tv --`. Uppercase placeholders represent task-specific paths or discovered IDs; replace them before execution and quote paths/names containing spaces.

Use this package.json entry point even when it points to a local checkout. Inspect `package.json` to locate the configured CLI's documentation; verify unfamiliar options with command-specific `--help`. Do not call the checkout's Node files directly, assume a published release, update the CLI merely to operate it, or use the retired `trading-cli tradingview` group.

## Connection and target context

Before Desktop-dependent work, run `state`. Use `tab list`, `study list`, and `strategy active` as needed to identify the intended tab, pane, and Strategy instance. Help and existing artifact analysis do not require a Desktop connection.

Desktop operations require a logged-in TradingView Desktop with CDP enabled. If preflight fails, inspect the structured error. A sandbox network failure alone does not prove Desktop is unavailable; use the normal approval mechanism for a permitted retry outside that restriction when needed. If the connection still fails, report the error and stop dependent operations. Use `launch` when starting Desktop is within the task.

Compatibility warnings on stderr are advisory. `compatibility status` reads the local record; `compatibility check` performs read-only verification. A successful `state` response does not establish full compatibility.

Use returned `entity_id` values and explicit `exchange:symbol` identities. Select context with supported flags such as `--layout-id`, `--saved-layout-id`, and `--pane-index`; runtime/URL Layout IDs and account Saved Layout IDs are different identifiers. Re-read state after recreating an instance or restarting Desktop.

## Shared state and scope

Desktop is shared mutable state. Execute symbol, timeframe, Pine, Strategy, replay, and screenshot operations sequentially against one session.

Capture the initial chart context and track any entities created or changed. Restore temporary changes when appropriate; automated exports/Runs perform their own restoration, whose result should still be checked. Remove only temporary entities created by this task, by ID. Avoid blanket cleanup such as `draw clear`, which can delete existing user drawings.

Keep operations within the requested workflow: a scan does not imply editing a Watchlist; a report does not imply changing strategy inputs. Do not interpolate Pine source into shell commands; use `--file` or stdin redirection.

## Output and failures

Suppress the npm banner when parsing JSON:

```bash
npm_config_loglevel=silent fnm exec --using=22 npm run tv -- state
```

Keep stdout and stderr separate. Successful structured results use stdout; warnings, progress, and errors use stderr. Inspect error fields (`code`, `kind`, `phase`, `stage`, `retryable`) when present. Exit code `2` denotes a CDP failure; other nonzero results also need inspection. Run-specific interruption and recovery rules are in [Backtest Runs](references/backtest-runs.md).

State what was observed, exported, computed, or unavailable. Do not claim complete data from a partial response or claim a successful compile, backtest, or import without verification. Follow the repository's Pine market settings and risk-reminder requirements when delivering strategies.
