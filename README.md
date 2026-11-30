# TradingView MCP Bridge

[![MCP Toplist](https://mcptoplist.com/badge/glama%2Ftradesdontlie%2Ftradingview-mcp.svg)](https://mcptoplist.com/server/glama%2Ftradesdontlie%2Ftradingview-mcp)

Personal AI assistant for your TradingView Desktop charts. Connects Claude Code to your locally running TradingView app via Chrome DevTools Protocol for AI-assisted chart analysis, Pine Script development, and workflow automation.

> [!WARNING]
> **This tool is not affiliated with, endorsed by, or associated with TradingView Inc.** It interacts with your locally running TradingView Desktop application via Chrome DevTools Protocol. Review the [Disclaimer](#disclaimer) before use.

> [!IMPORTANT]
> **Requires a valid TradingView subscription.** This tool does not bypass or circumvent any TradingView paywall or access control. It reads from and controls the TradingView Desktop app already running on your machine.

> [!NOTE]
> **All data processing occurs locally on your machine.** No TradingView data is transmitted, stored, or redistributed externally by this tool.

> [!CAUTION]
> This tool accesses undocumented internal TradingView APIs via the Electron debug interface. These can change or break without notice in any TradingView update. Pin your TradingView Desktop version if stability matters to you.
> The chart UI is loaded from TradingView's website, so its DOM can also change independently of the installed Desktop version. UI integrations therefore detect the currently available DOM capabilities at runtime instead of selecting behavior solely by Desktop version.

## How It Works (and why it's safe to run)

This tool does not connect to TradingView's servers, modify any TradingView files, or intercept any network traffic. It communicates exclusively with your locally running TradingView Desktop instance via Chrome DevTools Protocol (CDP) — a standard debugging interface built into all Chromium/Electron applications by Google, including VS Code, Slack, and Discord.

The debug port is disabled by default and must be explicitly enabled by you using a standard Chromium flag (`--remote-debugging-port=9222`). Nothing happens without that deliberate step.

## What This Tool Does Not Do

- Connect to TradingView's servers or APIs
- Store, transmit, or redistribute any market data
- Work without a valid TradingView subscription and installed Desktop app
- Bypass any TradingView paywall or access restriction
- Execute real trades (chart interaction only)
- Work if TradingView changes their internal Electron structure

## Research Context

This project explores an open research question: **how can LLM-based agents interact with professional trading interfaces to support human decision-making?**

Specifically it investigates:

- How structured tool APIs (MCP) can bridge LLMs and stateful desktop financial applications
- What latency, context, and reliability constraints emerge when an agent operates on live chart data
- How agents handle ambiguous financial UI state (e.g. interpreting Pine Script output, reading indicator tables)
- Whether natural language is an effective interface for chart navigation and Pine Script development
- The failure modes of LLM agents operating in real-time data environments

This is not a trading bot. It is an interface layer that makes a trading application legible to an LLM agent, allowing researchers and developers to study human-AI collaboration in financial workflows.

See [RESEARCH.md](RESEARCH.md) for open questions, findings, and related work.

## Prerequisites

- **TradingView Desktop app** (paid subscription required for real-time data)
- **Node.js 22.23.4+, 24.22.1+, or 26.12.1+** within the corresponding major version (Node.js 24 LTS recommended)
- **Claude Code** with MCP support (for MCP tools) or any terminal (for CLI)
- **macOS, Windows, or Linux**

These minimum versions include the [October 2026 Node.js security fixes](https://nodejs.org/en/blog/vulnerability/october-2026-security-releases). Keep your selected major version on its latest security release. The repository's `.nvmrc` selects Node.js 24.22.1 for development; use `fnm install && fnm use` or `nvm install && nvm use` from the repository root. `npm install` and `npm ci` enforce the supported version range through `.npmrc`, but do not upgrade Node.js. Ensure your MCP client's `node` command also resolves to a supported version, then restart the MCP server after upgrading.

## What It Does

Gives your AI assistant eyes and hands on your own chart:

- **Pine Script development** — write, inject, compile, debug, and iterate on scripts with AI assistance
- **Chart navigation** — change symbols, timeframes, zoom to dates, add/remove indicators
- **Visual analysis** — read your chart's indicator values, price levels, and annotations
- **Draw on charts** — trend lines, horizontal lines, rectangles, text annotations
- **Manage alerts** — create, list, and delete price alerts
- **Replay practice** — step through historical bars, practice entries/exits
- **Screenshots** — capture chart state for AI visual analysis
- **Multi-pane layouts** — set up 2x2, 3x1, etc. grids with different symbols per pane
- **Monitor your chart** — stream JSONL from your locally running chart for local monitoring scripts
- **CLI access** — every MCP tool is also a `tv` CLI command, pipe-friendly with JSON output
- **Launch TradingView** — auto-detect and launch with debug mode from any platform

## Install the TradingView CLI skill

The `tradingview-cli` plugin gives Codex and Claude Code the same workflows for setting up `tv`, analyzing charts, developing Pine scripts, exporting data, and running backtests.

### Codex CLI

```sh
codex plugin marketplace add roymondliao/tradingview-mcp
codex plugin add tradingview-cli@tradingview-mcp
```

Start a fresh Codex session, type `$`, and select `tradingview-cli:tradingview-cli`.

### Claude Code

```sh
claude plugin marketplace add roymondliao/tradingview-mcp
claude plugin install tradingview-cli@tradingview-mcp
```

Start a fresh Claude Code session and invoke `/tradingview-cli:tradingview-cli`.

To install from a local checkout, pass the absolute path to this repository's root in place of `roymondliao/tradingview-mcp` in the `marketplace add` command.

The plugin installs the skill. When you need the CLI, ask the agent to set up `tv` and verify the TradingView Desktop connection, or follow the [CLI setup workflow](skills/tradingview-cli/workflows/setup-cli.md).

## Install with Claude Code

Paste this into Claude Code and it will handle the rest:

> Install the TradingView MCP server. Clone https://github.com/tradesdontlie/tradingview-mcp.git, run npm install, add it to my MCP config at ~/.claude/.mcp.json, and launch TradingView with the debug port. Then verify the connection with tv_health_check.

Or follow the manual steps below.

## Quick Start

### 1. Install

```bash
git clone https://github.com/tradesdontlie/tradingview-mcp.git
cd tradingview-mcp
npm install
```

### 2. Launch TradingView with CDP

TradingView Desktop must be running with Chrome DevTools Protocol enabled on port 9222.

**Mac:**
```bash
./scripts/launch_tv_debug_mac.sh
```

**Windows:**
```bash
scripts\launch_tv_debug.bat
```

**Linux:**
```bash
./scripts/launch_tv_debug_linux.sh
```

**Or launch manually on any platform:**
```bash
/path/to/TradingView --remote-debugging-port=9222
```

**Or use the MCP tool** (auto-detects your install):
> "Use tv_launch to start TradingView in debug mode"

### 3. Add to Claude Code

Add to your Claude Code MCP config (`~/.claude/.mcp.json` or project `.mcp.json`):

```json
{
  "mcpServers": {
    "tradingview": {
      "command": "node",
      "args": ["/path/to/tradingview-mcp/src/server.js"]
    }
  }
}
```

Replace `/path/to/tradingview-mcp` with your actual path.

### 4. Verify

Ask Claude: *"Use tv_health_check to verify TradingView is connected"*

## CLI

Every MCP tool is also accessible as a `tv` CLI command. All output is JSON for piping with `jq`.

```bash
# Install globally (optional)
npm link

# Or run directly
node src/cli/index.js <command>
```

### Quick Examples

Desktop launchers record version observations in `~/.tradingview-mcp/compatibility/`.
Desktop-dependent commands read that local record and warn on stderr until compatibility is verified; they still execute normally.
Use `tv compatibility status` to read the local status and `tv compatibility check` to verify read-only Core contracts.
All applicable read-only contracts passing can update the home compatibility flag; operation E2E tests are separate. See the [compatibility runbook](changes/20260903_desktop_version_compatibility/RUNBOOK.md).
Check targets are configured in [config/compatibility/fixture.json](config/compatibility/fixture.json):

```bash
tv compatibility check --profile read-only --fixture config/compatibility/fixture.json
```

```bash
tv status                          # check connection
tv quote                           # current price
tv symbol AAPL                     # change symbol
tv ohlcv --summary                 # price summary
tv history --symbol NASDAQ:AAPL -t D  # load all available daily history metadata
tv history --symbol NASDAQ:AAPL -t D --from 2026-01-01  # start date through the latest available chart data
tv history --symbol NASDAQ:AAPL -t D --from 2026-01-01T00:00:00Z --to 2026-06-30T23:59:59Z --include-bars --output history-h1.json
tv history --symbol NASDAQ:AAPL -t D --bars-per-request 1000 --max-requests 20 --max-bars 10000 --include-bars --output history.json
tv history --symbol NASDAQ:AAPL -t D --include-bars --output history.json --force  # explicitly overwrite an existing file
tv tab list                        # resolve Tab, runtime/storage Layout IDs, and Pane IDs
tv study list --layout-id LC43xk9j --pane-index 0  # select by Runtime/URL Layout ID
tv study series <entity-id> --layout-id LC43xk9j --pane-index 0 --output study.json
tv study series <entity-id> --layout-id LC43xk9j --pane-index 0 --dataset plots --format csv --output plots.csv
tv strategy active --saved-layout-id 196567163 --pane-index 0  # select by account storage ID
tv strategy trading-report <entity-id> --symbol TWSE:2344 --layout-id LC43xk9j --pane-index 0
tv strategy trading-data <entity-id> --symbol TWSE:2344 --offset 0 --limit 500
tv strategy trading-data <entity-id> --symbol TWSE:2344 --output trades.json
tv strategy trading-data <entity-id> --symbol TWSE:2344 --format csv --output trades.csv
tv strategy trading-export <entity-id> --symbol TWSE:2344 --output ./exports --format json
tv strategy trading-export <entity-id> --watchlist active --output ./exports --format json
tv strategy trading-export <entity-id> --watchlist active --output ./exports --fail-fast
tv strategy run --config ./run.json --dry-run
tv strategy run --config ./run.json
tv strategy extend --run-directory ./output/<parent-run-id> --config ./run.json --dry-run
tv strategy extend --run-directory ./output/<parent-run-id> --config ./run.json
tv strategy update --run-directory ./output/<source-run-id> --dry-run
tv strategy update --run-directory ./output/<source-run-id>
tv strategy resume --run-directory ./output/<run-id>
tv screenshot -r chart             # capture chart
tv pine compile                    # compile Pine Script
tv pane layout 2x2                 # 4-chart grid
tv pane symbol 1 ES1!              # set pane symbol
tv stream quote | jq '.close'      # monitor price changes
```

`study series` exports the selected instance's loaded outputs. JSON includes the study inputs,
column titles, original plot IDs, drawing anchors, and any issues. For CSV, choose one dataset
and read plot headers as `title [plot ID]`, for example `EMA of VFI [plot_2]`.
Untitled candle components and color indices use their target and role. To include older bars,
first run `tv history --from <start> --layout-id <layout> --pane-index <index>` on the same chart.
Then pass `--from` and optionally `--to` to `tv study series` to filter the loaded data.
Use an explicit end-of-day timestamp with a time zone to include the entire final day.
Plots are selected by bar time. Graphics are a snapshot at `chart_bar_time`; use a chart
in Replay at the desired bar for a past snapshot. Data Window text uses capture time.

Use `tv study series <entity-id> --dry-run` to see the available datasets, what each
row represents, CSV headers, counts, time ranges and issues. The recommendation
describes the current selection. For example, a complete Volume Profile snapshot
fits JSON, while `--dataset boxes --format csv --dry-run` previews its boxes as a
single table. Dry runs print JSON to stdout and accept CSV previews without an output path.

`history --to` requires `--from` and includes bars whose timestamps satisfy `from <= time <= to`.

History waits for TradingView Desktop loading to settle before collecting each batch.
`complete: true` means the requested start was reached (`from_reached`) or Desktop explicitly
reported the available-history boundary (`no_more_data`). Temporary inability to request more
data does not establish that boundary. Account and data-source restrictions still apply.

Inspect `complete` even when `success` is true. Partial results retain their collected bars and
use `max_bars`, `max_requests`, `no_progress`, `read_failed`, `load_timeout`, `history_timeout`,
or `unsupported_end_state` as `stop_reason`. CLI partial results still exit successfully and can
be written with `--output`. The internal wait budget is 10 seconds per load and 120 seconds for
the overall operation after acquiring the chart lock, plus up to 15 seconds for cleanup/restoration.
There are no automatic retries; a timeout does not cancel Desktop's outstanding network request.

An empty confirmed range reports `HISTORY_RANGE_EMPTY` with `retryable: false`. If the requested
range has not been loaded, timeout/incomplete errors instead retain their specific code and
retryability. CLI and MCP history responses preserve these structured diagnostics. Unsupported
Desktop status APIs fail explicitly instead of reporting complete history. Event subscriptions
are cleaned up even with `--no-restore`; external chart changes cause a context conflict rather
than mixing symbols or overwriting the user's new selection.

Without `--to`, `--from` continues through the chart's latest available data; without either date,
history loads all available data within the safety limits. Dates use the existing parser: ISO dates/times
and recognized Unix seconds or milliseconds. A date-only value such as `--to 2026-06-30` means
**UTC midnight at the start of that date**, rather than the whole day. To include a full day, pass an
explicit end-of-day time and timezone, such as `--to 2026-06-30T23:59:59+08:00`. Time comparisons
use each bar's timestamp and do not split a bar spanning the boundary.

`requested_from` / `requested_to` and their ISO companions record the requested bounds; an omitted
bound is `null`. `period` and `bar_count` describe the actual returned data. On a holiday or with a
delayed feed, the last bar can precede `to`. Metadata is returned by default; `--include-bars` adds
OHLCV bars, and `--output` writes the JSON result to a file without including bars in the stdout summary.
Existing files require `--force`.

History remains limited by TradingView's available data and by `--bars-per-request` (default 1000,
max 5000), `--max-requests` (default 100, max 500) and `--max-bars` (default 50000, max 200000).
Only matching bars count toward `max_bars`; excess matches retain the latest N bars in time order.
Reaching `from` or exhausting the source can set `complete: true`; a safety limit, failed read or stalled
load sets `complete: false` when partial matching data is returned. Check `stop_reason` and `period`
to assess coverage. No matching bars produces an error. `--to` is currently a CLI/core option;
the MCP `data_get_history` schema continues to expose `from` only.

For snapshot-complete Strategy workflows, use `strategy trading-report`. The existing `strategy select`, `strategy report`, and `strategy trades` commands remain deprecated compatibility surfaces and are not used by the new export workflow.

`strategy trading-data` writes JSON by default and can infer JSON, JSONL, or CSV from a recognized output extension. File output is staged beside the destination and atomically published; an existing file requires `--force`. Its stdout remains a bounded JSON summary without the `trades` array. CSV uses stable English columns independent of the TradingView UI language and represents each paired Trade as exit/mark then entry rows.

`strategy trading-export` creates one run directory containing `manifest.json` plus each successful Symbol's `report.json`, complete `trades.json|jsonl|csv`, and `reconciliation.json`. Use exactly one of `--symbol` or `--watchlist active`. Watchlist mode captures the Active Watchlist once, processes it sequentially, continues after Symbol failures by default, and restores the original Chart once at the end; `--fail-fast` marks all remaining items skipped. Duplicate Symbols keep their first occurrence and later entries are recorded as skipped. A partial run is published with bounded failure details and exits `1` (`2` for CDP connection failures).

`strategy update --run-directory <source-run>` refreshes every experiment and frozen Symbol from a succeeded Run using TradingView's currently available backtest data. It requires no date, interval, or original Config file. When the source is an Extension, the entire experiment collection through that ancestor chain is rerun. Strategy source, effective inputs, timeframe, and the saved Watchlist remain fixed; changes to the current Watchlist are not imported.

Each Update creates a new sibling output directory and preserves previous results. Update artifacts use schema v5 with `run_kind: "update"` and source provenance; they contain the full experiment collection and can independently be resumed, updated again, or extended. Use `strategy resume --run-directory <new-update-run>` after interruption. Existing v2/v3/v4 artifacts remain readable; ordinary Run and Extension output stays v4, while Extensions descending from an Update use v5. The original Pine source file must still be available at its persisted path and match its saved hash.

An Update captures complete reports and trades, including recalculated historical results; it does not append only recent trades. Actual backtest coverage is recorded in each `report.json` at `calculation.range.backtest`. A fixed date filter or TradingView history availability can leave the end date unchanged or shift the start date. Update does not alter date inputs or promise a common market-data cutoff across sequential Symbol exports. `--dry-run` validates the same source and runtime requirements without creating output or running experiments.

Feature request、設計與驗證紀錄見 [Strategy Run Update](changes/20261016_strategy_run_update/README.md)。

### All Commands

```
tv status / launch / state / symbol / timeframe / type / info / search
tv compatibility status/check
tv quote / ohlcv / history / values
tv data lines/labels/tables/boxes/strategy/trades/equity/depth/indicator
tv pine get/set/compile/analyze/check/save/new/open/list/errors/console
tv draw shape/list/get/remove/clear
tv alert list/create/delete
tv watchlist get/add
tv indicator add/remove/toggle/set/get
tv study search/list/get/series/add/inputs/toggle/remove
tv strategy active/trading-report/trading-data/trading-export/select/report/orders/trades/equity
tv layout list/switch
tv pane list/layout/focus/symbol
tv tab list/new/close/switch
tv replay start/step/stop/status/autoplay/trade
tv stream quote/bars/values/lines/labels/tables/all
tv ui click/keyboard/hover/scroll/find/eval/type/panel/fullscreen/mouse
tv screenshot / discover / ui-state / range / scroll
```

## Streaming

The `tv stream` commands poll your locally running TradingView Desktop instance at regular intervals via Chrome DevTools Protocol on localhost.

No connection is made to TradingView's servers. All data stays on your machine.

> [!WARNING]
> Programmatic consumption of TradingView data may conflict with their Terms of Use regardless of the data source. You are solely responsible for ensuring your usage complies.

```bash
tv stream quote                          # price tick monitoring
tv stream bars                           # bar-by-bar updates
tv stream values                         # indicator value monitoring
tv stream lines --filter "NY Levels"     # price level monitoring
tv stream tables --filter Profiler       # table data monitoring
tv stream all                            # all panes at once (multi-symbol)
```

## How Claude Knows Which Tool to Use

Claude reads [`CLAUDE.md`](CLAUDE.md) automatically when working in this project. It contains a complete decision tree:

| You say... | Claude uses... |
|------------|---------------|
| "What's on my chart?" | `chart_get_state` → `data_get_study_values` → `quote_get` |
| "What levels are showing?" | `data_get_pine_lines` → `data_get_pine_labels` |
| "Read the session table" | `data_get_pine_tables` with `study_filter` |
| "Give me a full analysis" | `quote_get` → `data_get_study_values` → `data_get_pine_lines` → `data_get_pine_labels` → `data_get_pine_tables` → `data_get_ohlcv` (summary) → `capture_screenshot` |
| "Switch to AAPL daily" | `chart_set_symbol` → `chart_set_timeframe` |
| "Write a Pine Script for..." | `pine_set_source` → `pine_smart_compile` → `pine_get_errors` |
| "Start replay at March 1st" | `replay_start` → `replay_step` → `replay_trade` |
| "Set up a 4-chart grid" | `pane_set_layout` → `pane_set_symbol` for each pane |
| "Draw a level at 24500" | `draw_shape` (horizontal_line) |
| "Take a screenshot" | `capture_screenshot` |

## Tool Reference (106 MCP tools)

### Chart Reading

| Tool | When to use | Output size |
|------|------------|-------------|
| `chart_get_state` | First call — get symbol, timeframe, all indicator names + IDs | ~500B |
| `data_get_study_values` | Read current RSI, MACD, BB, EMA values from all indicators | ~500B |
| `quote_get` | Get latest price, OHLC, volume | ~200B |
| `data_get_ohlcv` | Get price bars. **Use `summary: true`** for compact stats | 500B (summary) / 8KB (100 bars) |
| `data_get_history` | Load older OHLCV batches until `from` or the available-history boundary. Metadata by default | Varies |

Unix timestamp fields are preserved for programmatic use and include UTC ISO 8601 companions, such as `time` + `time_iso` and `period.from` + `period.from_iso`. Logical indexes such as `bar_index` are not timestamps.

### Strategy Backtesting

| CLI command | MCP tool | Purpose |
|------|------|------|
| `strategy active` | `strategy_get_active` | Read the resolved Pane's active Strategy, Report state, and safe snapshot metadata |
| `strategy trading-report` | `strategy_get_trading_report` | Get a fresh canonical Report for an explicit `entity_id` and Symbol |
| `strategy trading-data` | `strategy_get_trading_data` | Get one oldest-first Offset/Limit batch, or atomically write it and return a bounded summary |
| `strategy trading-export` | `strategy_export_trading` | Export verified artifacts for one Symbol or the immutable Active Watchlist snapshot |

The new tools require explicit Strategy and Symbol identities where applicable and expose the same Tab/Layout/Pane selectors as the CLI. `strategy_select`, `strategy_get_report`, `strategy_get_trades`, `data_get_strategy_results`, and `data_get_trades` remain deprecated compatibility surfaces; their results are not snapshot-complete and are not used by the export workflow.

### Custom Indicator Data (Pine Drawings)

Read `line.new()`, `label.new()`, `table.new()`, `box.new()` output from any visible Pine indicator.

| Tool | When to use | Output size |
|------|------------|-------------|
| `data_get_pine_lines` | Read horizontal price levels (support/resistance, session levels) | ~1-3KB |
| `data_get_pine_labels` | Read text annotations + prices ("PDH 24550", "Bias Long") | ~2-5KB |
| `data_get_pine_tables` | Read data tables (session stats, analytics dashboards) | ~1-4KB |
| `data_get_pine_boxes` | Read price zones / ranges as {high, low} pairs | ~1-2KB |

**Always use `study_filter`** to target a specific indicator: `study_filter: "Profiler"`.

### Chart Control

| Tool | What it does |
|------|-------------|
| `chart_set_symbol` | Change ticker (BTCUSD, AAPL, ES1!, NYMEX:CL1!) |
| `chart_set_timeframe` | Change resolution (1, 5, 15, 60, D, W, M) |
| `chart_set_type` | Change style (Candles, HeikinAshi, Line, Area, Renko) |
| `chart_manage_indicator` | Add/remove indicators. **Use full names**: "Relative Strength Index" not "RSI" |
| `chart_scroll_to_date` | Jump to a date (ISO: "2025-01-15") |
| `chart_set_visible_range` | Zoom to exact range (unix timestamps) |
| `symbol_info` / `symbol_search` | Symbol metadata and search |
| `indicator_set_inputs` / `indicator_toggle_visibility` | Change indicator settings, show/hide |

### Multi-Pane Layouts

| Tool | What it does |
|------|-------------|
| `pane_list` | List all panes with symbols and active state |
| `pane_set_layout` | Change grid: `s`, `2h`, `2v`, `2x2`, `4`, `6`, `8` |
| `pane_focus` | Focus a specific pane by index |
| `pane_set_symbol` | Set symbol on any pane |

### Tab Management

| Tool | What it does |
|------|-------------|
| `tab_list` | List open chart tabs |
| `tab_new` / `tab_close` | Open/close tabs |
| `tab_switch` | Switch to a tab by index |

### Pine Script Development

| Tool | Step |
|------|------|
| `pine_set_source` | 1. Inject code into editor |
| `pine_smart_compile` | 2. Compile with auto-detection + error check |
| `pine_get_errors` | 3. Read compilation errors if any |
| `pine_get_console` | 4. Read log.info() output |
| `pine_save` | 5. Save to TradingView cloud |
| `pine_get_source` | Read current script (**warning: can be 200KB+ for complex scripts**) |
| `pine_new` | Create blank indicator/strategy/library |
| `pine_open` / `pine_list_scripts` | Open or list saved scripts |
| `pine_analyze` | Offline static analysis (no chart needed) |
| `pine_check` | Server-side compile check (no chart needed) |

### Replay Mode

| Tool | Step |
|------|------|
| `replay_start` | Enter replay at a date |
| `replay_step` | Advance one bar |
| `replay_autoplay` | Auto-advance (set speed in ms) |
| `replay_trade` | Buy/sell/close positions |
| `replay_status` | Check position, P&L, date |
| `replay_stop` | Return to realtime |

### Drawing, Alerts, UI Automation

| Tool | What it does |
|------|-------------|
| `draw_shape` | Draw horizontal_line, trend_line, rectangle, text |
| `draw_list` / `draw_remove_one` / `draw_clear` | Manage drawings |
| `alert_create` / `alert_list` / `alert_delete` | Manage price alerts |
| `capture_screenshot` | Screenshot (regions: full, chart, strategy_tester) |
| `batch_run` | Run action across multiple symbols/timeframes |
| `watchlist_get` / `watchlist_add` | Read/modify watchlist |
| `layout_list` / `layout_switch` | Manage saved layouts |
| `ui_open_panel` / `ui_click` / `ui_evaluate` | UI automation |
| `tv_launch` / `tv_health_check` / `tv_discover` | Connection management |

## Context Management

Tools return compact output by default to minimize context usage. For a typical "analyze my chart" workflow, total context is ~5-10KB instead of ~80KB.

| Feature | How it saves context |
|---------|---------------------|
| Pine lines | Returns deduplicated price levels only, not every line object |
| Pine labels | Capped at 50 per study, text+price only |
| Pine tables | Pre-formatted row strings, no cell metadata |
| Pine boxes | Deduplicated {high, low} zones only |
| OHLCV summary mode | Stats + last 5 bars instead of all bars |
| Indicator inputs | Encrypted/encoded blobs auto-filtered |
| `verbose: true` | Pass on any pine tool to get raw data with IDs/colors when needed |
| `study_filter` | Target one indicator instead of scanning all |

## Finding TradingView on Your System

Launch scripts and `tv_launch` auto-detect TradingView. If auto-detection fails:

| Platform | Common Locations |
|----------|-----------------|
| **Mac** | `/Applications/TradingView.app/Contents/MacOS/TradingView` |
| **Windows** | `%LOCALAPPDATA%\TradingView\TradingView.exe`, `%PROGRAMFILES%\WindowsApps\TradingView*\TradingView.exe` |
| **Linux** | `/opt/TradingView/tradingview`, `~/.local/share/TradingView/TradingView`, `/snap/tradingview/current/tradingview` |

The key flag: `--remote-debugging-port=9222`

## Testing

```bash
# Local unit + integration; no live Desktop required
npm test
npm run test:module -- compatibility
npm run test:module -- strategy/run
npm run test:unit -- --module chart
```

Tests are grouped by module, then by `unit`, `integration`, or `e2e`. New test files are discovered automatically. Live Desktop E2E uses `npm run test:e2e`. See the [testing guide](tests/README.md) for module selectors, fixtures and network/Replay opt-ins.

## Architecture

```
Claude Code  ←→  MCP Server (stdio)  ←→  CDP (port 9222)  ←→  TradingView Desktop (Electron)
```

- **Transport**: MCP over stdio (106 tools) + CLI (`tv` command)
- **Connection**: Chrome DevTools Protocol on localhost:9222
- **Streaming**: Poll-and-diff loop with deduplication, JSONL output to stdout
- **No dependencies** beyond `@modelcontextprotocol/sdk` and `chrome-remote-interface`

## Attributions

This project is not affiliated with, endorsed by, or associated with:
- **TradingView Inc.** — TradingView is a trademark of TradingView Inc.
- **Anthropic** — Claude and Claude Code are trademarks of Anthropic, PBC.

This tool is an independent MCP server that connects to Claude Code via the standard MCP protocol. It does not contain or modify any Anthropic software.

## Disclaimer

This project is provided **for personal, educational, and research purposes only**.

**How this tool works:** This tool uses Chrome DevTools Protocol (CDP), the standard debugging interface built into Chromium-based applications. It does not reverse engineer any proprietary TradingView protocol, connect to TradingView's servers, or bypass any access controls. The debug port must be explicitly enabled by the user via a standard Chromium command-line flag (`--remote-debugging-port=9222`).

By using this software, you acknowledge and agree that:

1. **You are solely responsible** for ensuring your use of this tool complies with [TradingView's Terms of Use](https://www.tradingview.com/policies/) and all applicable laws.
2. TradingView's Terms of Use **restrict automated data collection, scraping, and non-display usage** of their platform and data. This tool uses Chrome DevTools Protocol to programmatically interact with the TradingView Desktop app, which may conflict with those terms.
3. **You assume all risk** associated with using this tool. The authors are not responsible for any account bans, suspensions, legal actions, or other consequences resulting from its use.
4. This tool **must not be used** for, including but not limited to:
   - Redistributing, reselling, or commercially exploiting TradingView's market data
   - Circumventing TradingView's access controls or subscription restrictions
   - Performing automated trading or algorithmic decision-making using extracted data
   - Violating the intellectual property rights of Pine Script indicator authors
   - Connecting to TradingView's servers or infrastructure (all access is via the locally running Desktop app)
5. The streaming functionality monitors your locally running TradingView Desktop instance only. It does not connect to TradingView's servers or extract data from TradingView's infrastructure.
6. Market data accessed through this tool remains subject to exchange and data provider licensing terms. **Do not redistribute, store, or commercially exploit any data obtained through this tool.**
7. This tool accesses internal, undocumented TradingView application interfaces that may change or break at any time without notice.

**Use at your own risk.** If you are unsure whether your intended use complies with TradingView's terms, do not use this tool.

## License

MIT — see [LICENSE](LICENSE) for details.

The MIT license applies to the source code of this project only. It does not grant any rights to TradingView's software, data, trademarks, or intellectual property.
