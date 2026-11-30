# Multi-symbol scan

Use the shared invocation, state, and target rules in [SKILL.md](../SKILL.md). Process symbols sequentially.

## Freeze scope and choose the workflow

Establish the symbol universe, timeframe, scan criteria, and comparison metrics before scanning. Use the user's list or discover Watchlists with `watchlist list`, then capture the intended list with `watchlist snapshot --name "EXACT NAME"`. Verify completeness and retain ordered symbol identities.

`watchlist get` returns an incomplete virtualized DOM view; do not use it as a complete universe.

Choose the workflow that fits:

- For indicator readings or visual patterns, follow the per-symbol process below.
- For a complete export of the current Strategy across the Active Watchlist, use [Strategy report](strategy-report.md) → `strategy trading-export ENTITY_ID --watchlist active --output OUTPUT_DIRECTORY`.
- For named Watchlists, parameter sets, durable progress, or resumable experiments, use [Backtest Runs](backtest-runs.md). Avoid building an ad hoc loop that duplicates the Run engine.

## Per-symbol analysis

Prepare required indicators once where possible, reusing existing instances and recording temporary additions. For each frozen symbol:

1. Set `symbol SYMBOL` and `timeframe TIMEFRAME`; verify the selected chart is ready.
2. Use `ohlcv --summary` for price bars and `values` for current indicator readings. For criteria that require historical plot values, follow [Indicator data export](indicator-data-export.md) and check coverage for each symbol.
3. Record symbol, observation time, actual data coverage, metrics, signal evidence, and success/failure.
4. Capture `screenshot --region chart` when visual confirmation matters.

Do not silently drop failures or treat missing values as zero. Keep comparable timeframe, input settings, and metric definitions. Sequential observations may have different market-data cutoffs.

## Compare and deliver

Provide a comparison table ranked by the agreed criterion, with successful/requested counts and excluded or failed symbols. Separate indicator-based setups from backtested results. Explain meaningful divergences and show a small number of useful chart examples.

Restore temporary chart changes according to the shared rules. Modify Watchlist membership only when requested.
