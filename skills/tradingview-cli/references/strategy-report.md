# Strategy reports and exports

Use the shared invocation and context rules in [SKILL.md](../SKILL.md). Start from existing artifacts when supplied; connect to Desktop only when fresh results or screenshots are needed.

## Gather canonical data

For live data, resolve the intended Strategy instance with `state`, `study list`, or `strategy active`. Use its returned entity ID and the same explicit symbol and timeframe for comparable reports, trade batches, and exports.

```text
tv strategy trading-report ENTITY_ID --symbol TWSE:2330 --timeframe 1D
tv strategy trading-data ENTITY_ID --symbol TWSE:2330 --timeframe 1D --offset 0 --limit 500
tv strategy trading-export ENTITY_ID --symbol TWSE:2330 --timeframe 1D --output ./exports --format json
```

Apply supported pane-context flags when needed. `trading-report` is the canonical fresh report. Deprecated `strategy select/report/trades` and legacy `data strategy/trades` are not the complete export workflow.

`trading-data` retrieves one oldest-first batch (default limit 500, maximum 5000). Later offsets require the previous `--snapshot-id`; keep the same snapshot identity and verify completion. `--output FILE` writes that batch, not automatically all trades. Prefer `trading-export` for a verified full export.

`trading-export` accepts exactly one of `--symbol SYMBOL` or `--watchlist active`. Active Watchlist mode freezes the list and processes it sequentially; failures do not stop the remaining symbols unless `--fail-fast` is set. It restores the original chart at the end. Inspect its manifest, failures, and restoration result.

The export's artifact v1 directory contains `manifest.json` and per-Symbol `report.json`, complete `trades.json|jsonl|csv`, and `reconciliation.json`. For durable parameter experiments and resumable runs, use [Backtest Runs](backtest-runs.md).

For a requested equity curve, verify the target pane's current symbol and timeframe and run `tv strategy equity ENTITY_ID` with the same pane selectors. This command reads the pane's current calculation. If TradingView does not expose the curve, report it as unavailable.

## Verify comparability and completeness

For exports or Run artifacts, record strategy/source version, effective inputs, symbol, timeframe, currency, actual backtest period, and costs where available. Check manifest/status, complete trade coverage, and reconciliation before drawing full-period conclusions.

Do not calculate overall win rate, largest winner/loser, streaks, or time in market from a truncated sample. Treat open trades separately. Canonical CSV can have two leg rows per paired trade; do not count CSV rows as trades.

Use provider-reported metrics when available; label separately computed metrics with their assumptions. Missing metrics are unavailable, not zero. A cumulative closed-trade P&L curve is not a mark-to-market equity curve; do not claim intratrade drawdown or Sharpe from it without adequate data.

## Analyze and present

Report relevant available metrics: net profit/return, trades, win rate, profit factor, drawdown, average trade, and Sharpe. Explain the period, coverage, and any reconciliation failures alongside the results.

With complete trade data, examine winners/losers, long/short differences, streaks, holding periods, and concentration by symbol or time. Assess consistency across periods and parameter sets rather than only headline return. Use `screenshot --region chart` or `screenshot --region strategy_tester` when visual evidence helps.

Present a concise overview, metric table, evidence-backed strengths/weaknesses, and testable next experiments. Avoid automatic recommendations from arbitrary thresholds, such as changing entries solely because win rate is below 50%. State uncertainty and distinguish observed performance from proposed improvements.

When delivering a strategy or trading recommendation, include any risk reminders specified by the task project. Describe historical results as observations limited to the tested conditions.
