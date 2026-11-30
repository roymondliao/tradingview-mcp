# Replay practice

Use the shared invocation and state rules in [SKILL.md](../SKILL.md).

## Start or resume practice

Confirm the symbol, timeframe, starting date, and whether the user wants to choose trades interactively or has supplied execution rules. Capture the initial chart and `replay status`; do not reset an existing replay session without considering the user's intent.

For a new session, set `symbol SYMBOL`, `timeframe TIMEFRAME`, then `replay start --date YYYY-MM-DD`. Verify replay has started and inspect `current_date`/`current_date_iso`.

Use indicators, `ohlcv --summary`, and `screenshot --region chart` to discuss only information available at the replay point. Avoid using later bars or full-history backtest results to justify historical decisions.

## Advance and trade

- `replay step` advances one bar. To advance several bars, repeat sequentially and stop when the exercise requires a decision.
- `replay autoplay --speed MILLISECONDS` toggles autoplay; check `replay status` before toggling so an intended pause does not start playback.
- `replay trade buy`, `replay trade sell`, and `replay trade close` execute replay actions.

Execute trades from the user's choices or previously agreed rules. Verify replay mode before each trade and inspect the result plus `replay status`, including `position` and `realized_pnl`.

Record each decision's replay date, action, rationale, and observed result. Replay status alone does not provide a complete trade ledger or win rate.

## Review and finish

Capture final status and any useful screenshot before `replay stop`, which returns to realtime. For an ongoing interactive exercise, preserve the session until the user finishes or requests a stop.

Report observed realized P&L, any remaining position, and lessons supported by the recorded decisions. Report trade counts/win rate only when the session ledger supports them; identify unavailable information. Restore chart context when appropriate.
