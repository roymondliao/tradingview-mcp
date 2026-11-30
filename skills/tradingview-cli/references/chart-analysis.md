# Chart analysis

Use the shared invocation, connection, target, and cleanup rules in [SKILL.md](../SKILL.md).

## Inspect and prepare

1. Resolve the requested symbol, timeframe, and analytical question from the task and existing context.
2. Set `symbol SYMBOL` and `timeframe TIMEFRAME` sequentially. Verify the selected context before interpreting data.
3. Use `info`, `quote`, `ohlcv --summary`, and `values` for instrument metadata, price, recent bars, and current indicator readings. Prefer bounded data; retrieve individual bars only when the analysis requires them.

Reuse suitable existing indicators. When additions are needed, use full names, for example `indicator add "Relative Strength Index"` or `indicator add "Moving Average Exponential"`. Inspect `indicator get ENTITY_ID` before applying `indicator set ENTITY_ID --inputs JSON`; use actual input keys, not guessed labels. Record created IDs and prior settings.

`data indicator ENTITY_ID` describes the study and its inputs; `values` reads current Data Window values. For raw plot values across loaded bars or an indicator’s graphic objects at a specific bar, use [Indicator data export](indicator-data-export.md). For custom Pine drawings, inspect the relevant `data lines/labels/tables/boxes --help` and use supported study filters to limit output.

## Navigate, annotate, and capture

- `scroll DATE` navigates to a date.
- `range --from UNIX_SECONDS --to UNIX_SECONDS` selects a visible date window; `range` reads it.
- `tv draw shape --type horizontal_line --time UNIX_SECONDS --price PRICE` marks a level. Use the timestamp of a bar on the target chart.
- `tv draw shape --type trend_line --time T1 --price P1 --time2 T2 --price2 P2` marks a trend.
- `tv draw shape --type text --time UNIX_SECONDS --price PRICE --text TEXT` adds an annotation.
- `screenshot --region chart` captures the selected chart.

Annotate only where useful to the task, record returned drawing IDs, and distinguish measured levels from interpretation. Verify the screenshot shows the intended symbol, timeframe, and visible indicators.

## Deliver and restore

Report the instrument/timeframe and data timestamp or visible period, relevant price range, support/resistance, indicator evidence, and conditional scenarios with invalidation levels. Explain uncertainty when signals conflict or data is missing.

For temporary additions, use `indicator remove ENTITY_ID` and `draw remove ENTITY_ID` only on recorded task-created entities. Restore prior settings/context when appropriate; retain annotations the user requested as a deliverable.
