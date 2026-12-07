# Pine Runtime Input Bounds — Delivery Evidence

Recorded: 2026-12-07（Asia/Taipei）。
Status: implementation and local validation complete; original Run verification excluded at the user's request.

## Branch and scope

- Fix branch：`fix/pine-runtime-input-bounds`，基準分支為 `fork-main`。
- 程式修改限於 `src/core/strategy-sync.js`；回歸測試位於 `tests/strategy/runtime/unit/sync.test.js` 與 `tests/strategy/parameters/unit/sets.test.js`。
- 實作與本機驗證已完成，LLD 與 Tasks 在實作後補登，與修正一併提交。
- 依 Tasks 重新核對實作後，於 2026-12-07 重跑 Strategy、Pine 單元測試與 lint；結果與下表相同。
- 使用者明確指定「不需要，只需要 fix bug 就好」；TASK-005 已取消，不需提供原 Run 目錄，也不列入本次交付條件。
- 本次環境：Node `v24.22.1`；測試時 CLI 為 `1.8.2`，提交前依使用者指示更新為 `1.8.3`，同步 package 與 lockfile。

## Automated validation

| Command | Observed result |
| --- | --- |
| `node --test --test-reporter=spec tests/strategy/runtime/unit/sync.test.js tests/strategy/parameters/unit/sets.test.js` | 修正後 54 tests passed，0 failed；新增共 17 項回歸，修正前其中 10 項失敗。 |
| `node scripts/test.js --module strategy --reporter spec` | 332 tests passed，0 failed，0 skipped，58 suites。 |
| `node scripts/test.js --module pine --suite unit --reporter spec` | 41 tests passed，0 failed，0 skipped，7 suites。 |
| `npm run lint` | 0 errors；3 個既有 warnings，位於 `src/core/data.js` 與 `src/tools/watchlist.js`。 |
| `git diff --check` | Passed。 |
| `npm run release:check-version` | `1.8.3` 在 package 與 lockfile 同步。 |
| `npm run --silent release:print-tag` / `node src/cli/index.js --version` | `v1.8.3` / `1.8.3`。 |

## Fix-specific evidence

- 使用原 ATR 輸入解析 Candidate，確認只宣告 `min: 0`、`step: 0.5`；搭配 Runtime 補入 `max: 1e12`，修正前重現原錯誤，修正後核對通過。
- int／float 分別省略 min、max、兩者時通過；另使用其他 Runtime 數值，確認沒有平台常數特例。
- 明確宣告的 `min=0`／`max=0` 相同時通過；Runtime 不同或缺值時仍拒絕。
- Pane reuse、refresh 與新實例回讀可接受 Runtime 提供的系統限制，保留合法遷移值與 metadata。
- 舊值超出新 Runtime 範圍時，維持採用新預設值與原 warning；參數組超出 Runtime 上下限仍拒絕。
- Strategy 回歸包含既有初始化失敗續跑、Extension 與 Update；來源 schema、fingerprint 及 artifact 契約未修改。

以上使用本機測試與模擬 Runtime，不代表已驗證實際 TradingView 或問題中的原 Run。

## Runtime prerequisite observation

`node src/cli/index.js status` 在一般沙箱內回報 `CDP_DISCOVERY_FAILED`；允許讀取本機 CDP 後重試成功，`cdp_connected: true`、`api_available: true`。CLI 的本機相容性紀錄顯示 observed TradingView version 為 `3.5.1`，同時提示 implementation changed，未宣稱相容性檢查已通過。

此命令僅檢查連線，未執行原 Run、變更 Pine 或套用輸入值。使用者排除實機驗收後，未再執行相關工作。

## Not executed

- 真實 ATR Runtime metadata 核對與原 Run 續跑；[TASK-005](./TASK-005-live-run-verification.md) 已依使用者指示取消。
- 問題中的原 Run 交易匯出與 warehouse 匯入。
- Push 與正式發佈。
