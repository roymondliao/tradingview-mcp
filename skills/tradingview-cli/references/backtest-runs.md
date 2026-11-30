# Automated backtest Runs

Use the shared invocation, connection, and target rules in [SKILL.md](../SKILL.md). In the CLI checkout identified by package.json, consult `changes/20260915_strategy_automation_run/run-config.example.json` and `docs/strategy_automation_run_manual_test.md` for the current Config contract. Its README documents update/export behavior.

This reference describes the tool contract. For the task procedure, template selection, and authoring checks, read [Create Run Config SOP](../workflows/create-run-config.md).

## Select the operation

Prefix these suffixes with `fnm exec --using=22 npm run tv -- strategy`:

| Command | Purpose |
| --- | --- |
| `run --config CONFIG` | Execute parameter sets across the named Watchlist in a new Run directory. |
| `resume --run-directory RUN` | Continue interrupted/failed work in the same directory, preserving successful Symbols. |
| `extend --run-directory RUN --config CONFIG` | Append experiments to a succeeded Run in a new sibling child directory. |
| `update --run-directory RUN` | Refresh all saved experiments and frozen Symbols from a succeeded Run in a new independent sibling directory. |

`run`, `extend`, and `update` accept `--dry-run`; `resume` does not.

## Config and preflight

Before a new or changed Run, use `--dry-run` to resolve resources and validate inputs. It needs the runtime connection but does not create output or mutate Pine, inputs, or chart symbols. Formal execution repeats preflight. Dry-run structural validation is not proof that every Watchlist Symbol resolves; formal execution validates the frozen Symbols before Strategy synchronization.

| Field | Contract |
| --- | --- |
| `schema_version` | Config version `1`, distinct from artifact v4/v5. |
| `run.description` | Optional experiment description. |
| `run.run_id` | Optional unique ID; generated when omitted. Existing output cannot be overwritten with `run --force` (unsupported). |
| `strategy.file` | Pine source path, resolved relative to the Config file. |
| `strategy.saved_name` | Exact account Saved Strategy name, distinct from filename and Pine display title. |
| `target.layout.name` | Exact layout name. |
| `target.pane_index` | Non-negative, zero-based pane index. |
| `target.watchlist.name` | Exact, case-sensitive account Watchlist name. |
| `backtest.timeframe` | Chart resolution, such as `1D`; date filters belong to Strategy inputs. |
| `experiments.parameter_sets` | Nonempty array of unique `name` and `inputs` pairs. Candidate Input Schema resolves input keys; `{}` applies no overrides to base inputs. |
| `output.directory` | Output parent path, resolved relative to the Config file. |
| `output.format` | `json`, `jsonl`, or `csv`. |

Parameter-set names and explicit Run IDs allow 1–100 ASCII letters, digits, hyphens, or underscores. Unknown Config fields are rejected. Relative paths are not resolved against the shell working directory.

Example suffixes using the prefix above: `run --config CONFIG --dry-run` for read-only preflight; `run --config CONFIG` for formal execution. Formal execution may create/update a private Saved Strategy and refresh the Pane instance; it does not publish the script. Each parameter set runs across the frozen Watchlist.

## Extend and update

Extension Configs preserve the complete existing parameter-set prefix and append new entries. Preserve required strategy, target, timeframe, and output invariants; validate with `extend --dry-run`. The child directory contains only new experiments and records its lineage. Do not report those new experiments alone as the complete inherited collection.

Update uses persisted source, effective inputs, timeframe, and frozen Watchlist. The original Config is unnecessary; the Pine file must remain at its saved path with the same hash. Update accepts no refresh interval/date and does not import current Watchlist changes.

Updating an Extension includes the ancestor experiment collection through that node. It preserves old artifacts and captures full recalculated reports/trades in a new directory, rather than appending recent trades. Actual coverage is `report.json` → `calculation.range.backtest`; it need not end today or share a common data cutoff across sequential symbols.

## Artifacts and recovery

New ordinary Runs/Extensions currently emit artifact v4; Updates and their Extensions emit v5. Older durable v2/v3/v4 artifacts remain readable by the CLI. Verify the configured version when these contracts change.

```text
RUN/
├── run.json
├── watchlist.json
└── experiments/NAME/
    ├── experiment.json
    ├── manifest.json
    └── symbols/SYMBOL/
        ├── report.json
        ├── trades.json | trades.jsonl | trades.csv
        └── reconciliation.json
```

Check Run/experiment status, successful/requested counts, failures, per-Symbol reconciliation, and restoration before calling a Run complete. Read [Strategy report](strategy-report.md) for analysis.

Run exit codes: `0` success; `1` validation/partial/general failure; `2` CDP failure; `130` graceful SIGINT; `143` graceful SIGTERM. A nonzero result can leave usable durable partial artifacts.

When interrupting, send one signal and allow finalization. Resume the same Run directory; after an interrupted Update, resume its new directory rather than the source. Do not manually rewrite artifacts or relabel schema versions to recover work.

## Platform import boundary

`trading-cli warehouse import backtest RUN_DIRECTORY` separately imports supported terminal artifacts through ETL into the standby warehouse and switches the active warehouse. Run it when ingestion is in scope; native `tv` operations do not depend on Python backtest handlers.

Check producer/consumer compatibility before importing. At this revision, `web_app/etl/sources/backtest_runs/tradingview/parsing.py` accepts artifact v2/v3 and v4 standalone Runs with terminal `succeeded`/`failed` status. Artifact v4 extension lineage, v5 updates/extensions, and legacy export v1 remain unsupported by that parser. Report the mismatch; do not change version labels or claim successful import. Recheck the parser as platform support evolves.

Analysis/data management use the platform API; the old Python backtest/analysis/market CLI groups and workflow adapters have been removed.
