# Indicator data export

Use `study series` to read outputs from an indicator already on a TradingView Desktop pane. This works with built-in, account, and community indicators present on the chart. Follow the Node 22 invocation and Desktop preflight in [SKILL.md](../SKILL.md). Examples below use CLI command suffixes.

## Identify the instance and preview the data

Run both commands against the same pane. Take `ENTITY_ID` from the returned indicator instance. The account’s saved Pine `script_id` identifies a different resource.

```text
study list --saved-layout-id SAVED_LAYOUT_ID --pane-index PANE_INDEX
study series ENTITY_ID --saved-layout-id SAVED_LAYOUT_ID --pane-index PANE_INDEX --dry-run
```

The preview prints JSON to stdout without writing a file. Verify symbol, resolution and study identity. Read each dataset’s `key`, `row_represents`, `row_count`, `period` and `columns[].csv_header`. For `status: partial`, inspect `issues` and report the affected data. Choose the dataset by what one row represents.

| Dataset | One row represents | Time used by the date filter |
| --- | --- | --- |
| `plots` | Raw plot values on one bar, e.g. Open Interest or Volume Flow Indicator | The observation’s bar time (`bar_time`) |
| `boxes`, `lines`, `labels`, `table_cells` when available | One object or cell from the study’s current chart snapshot, e.g. a Volume Profile box | The snapshot’s `chart_bar_time` (`chart_snapshot`). Drawing anchors describe where the object appears. |
| `display_values` | One formatted Data Window reading | The capture timestamp (`capture_time`) |

## Export and check coverage

For per-bar data, check that `plots` covers the requested dates. If earlier rows are needed, use `history --from` with the same symbol, timeframe, layout and pane to load earlier bars, then preview the indicator again. Date filters select rows already loaded. Both endpoints are inclusive, and `--to` requires `--from`. Specify a time and offset to include the intended end of a trading day.

```text
study series ENTITY_ID --saved-layout-id SAVED_LAYOUT_ID --pane-index PANE_INDEX --dataset plots --from 2023-08-01T00:00:00+08:00 --to 2023-08-08T23:59:59+08:00 --format csv --output oi.csv
```

CSV writes one dataset and requires `--output`. Use the field IDs in headers such as `Open Interest [plot_0]` to distinguish plots with the same display name. Compare actual row coverage and missing values against the requested bars.

For a Volume Profile on a **past bar**, position [Replay](replay-practice.md) at the requested bar on that pane, preview again and verify `chart_bar_time_iso`. A date filter cannot reconstruct earlier graphics snapshots. Export each requested observation separately. Default JSON preserves the available datasets together with study inputs, column definitions and issues.

```text
study series ENTITY_ID --saved-layout-id SAVED_LAYOUT_ID --pane-index PANE_INDEX --output volume-profile.json
```

With `--output`, stdout carries the export summary. Overwriting an existing file requires `--force`. The upstream guide includes worked TXF examples. [Study and Strategy CLI design](https://github.com/roymondliao/tradingview-mcp/blob/fork-main/docs/study_strategy_cli_design.md)
