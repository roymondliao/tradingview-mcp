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

此命令僅檢查連線，未執行原 Run、變更 Pine 或套用輸入值。後續依賴相容性實驗的 CDP 唯讀驗證另記於下節，未恢復原 Run 驗收。

## Dependency security follow-up

[CI run 47745850540](https://github.com/roymondliao/tradingview-mcp/actions/runs/47745850540) 在 `npm audit --audit-level=high` 失敗，回報 4 個受影響套件（2 moderate、1 high、1 critical）。它們在原 Pine 修正提交前已存在；本次依賴更新以 `4071702` 為基準，不修改 workflow 或降低 audit 門檻。

使用者授權於 `experiment/dependency-upgrade-compat` worktree 比較版本後，將以下組合套用至 `fix/pine-runtime-input-bounds`：

| 套件 | 基準版本 | 套用版本 | 父套件 |
| --- | --- | --- | --- |
| `cross-spawn` | 7.0.6 | 7.1.2 | MCP SDK 1.32.1、ESLint 9.39.4。 |
| `ws` | 7.5.11 | 7.5.14 | chrome-remote-interface 0.33.3。 |
| `hono` | 4.13.13 | 4.13.23 | MCP SDK 1.32.1。 |
| `@hono/node-server` | 2.1.5 | 2.1.11 | MCP SDK 1.32.1。 |

僅更新 lockfile 內四個套件的 version、resolved 與 integrity。`package.json`、父套件版本及專案版本 `1.8.3` 不變，不使用跨 major overrides。

### Applied branch validation

| Command / check | Observed result |
| --- | --- |
| `npm ci --no-audit --cache /private/tmp/tradingview-dependency-npm-cache` | 正常 lifecycle scripts 設定下安裝成功；實際安裝版本與 lockfile 一致。 |
| `npm test -- --reporter spec` | 在 fix branch 重跑：916 tests passed，0 failed，0 skipped，133 suites；Node 24.22.1。 |
| `npm audit --json --cache /private/tmp/tradingview-dependency-npm-cache` | 在 fix branch 重跑：0 vulnerabilities。 |
| `npm run lint` | 0 errors，3 個既有 warnings。 |
| `npm run release:check-version` | `1.8.3` 同步。 |
| `git diff --check` | Passed。 |
| Lockfile 一致性 | 與已驗證 worktree 的推薦版本逐 byte 相同；SHA-256：`cc674a94a3e43861c7a26eb3f2b97538fe62da042967ccf188ce341c2c644571`。 |

### Worktree compatibility experiments

相同程式基準與推薦 lockfile 在 worktree 另通過：

- Node 22.23.4 與 26.12.1 各 205 項 MCP、connection、CLI 測試，0 失敗。
- `npm pack --dry-run --ignore-scripts --json`、lint 與版本同步檢查。
- 實際 TradingView 的 CDP 連線、同步／非同步 evaluate、callFunctionOn、分頁 metadata、指標輸入讀取及斷線重連。讀取 9 個 studies 的清單並檢查前 3 個的 inputs；圖表商品與週期保持不變。
- 還原推薦版本並以正常 `npm ci` 重裝後，MCP stdio smoke 與 CDP 唯讀探測再次通過。

對照組結果：

| 組合 | 結果 |
| --- | --- |
| 最低修復版：cross-spawn 7.1.1、ws 7.5.14、hono 4.13.16、@hono/node-server 2.1.6 | 同一組本機、Node 矩陣、audit 與 CDP 唯讀驗證皆通過。 |
| 最新父套件：MCP SDK 1.32.2、chrome-remote-interface 0.34.0，搭配推薦間接依賴 | 同一組驗證皆通過；本次不納入父套件升級。 |
| 強制跨 major：cross-spawn 8.0.0、ws 8.23.1 | audit 為 0，但 MCP SDK stdio client 因 default export 不存在而無法載入；Node 24 全部本機測試為 915 pass／1 fail，Node 22／26 各為 204 pass／1 fail。CDP 唯讀探測通過；不採用此組合。 |

cross-spawn 8 的介面變更見 [upstream release](https://github.com/moxystudio/node-cross-spawn/releases/tag/v8.0.0)。推薦的 7.1.2 保留目前 SDK 使用的 CommonJS／default export 與 `.sync` 介面，並修正 7.1.0 起 Windows batch 路徑的回歸，見 [7.1.2 release](https://github.com/moxystudio/node-cross-spawn/releases/tag/v7.1.2)。

實驗主機為 macOS；未實測 Windows，未執行圖表寫入、原 Run 續跑或完整回測匯出。結果證明已執行範圍的相容性，不將唯讀 CDP 驗證描述為完整 Desktop E2E。

## Lint warning cleanup

針對 [CI run 47749062636](https://github.com/roymondliao/tradingview-mcp/actions/runs/47749062636) 的三處 `no-unused-vars` annotations，將 `src/core/data.js` 的兩處 `catch (e)` 與 `src/tools/watchlist.js` 的一處 `catch (_)` 改為 `catch {}`。保留既有錯誤處理行為及 ESLint 規則。

- `npm run lint`：0 errors、0 warnings。
- `node scripts/test.js --module data --module watchlist --module mcp --reporter spec`：101 項通過，0 失敗、0 跳過。
- `git diff --check`：通過。

## Not executed

- 真實 ATR Runtime metadata 核對與原 Run 續跑；[TASK-005](./TASK-005-live-run-verification.md) 已依使用者指示取消。
- 問題中的原 Run 交易匯出與 warehouse 匯入。
- 正式發佈。原 Pine 修正已建立 [PR #18](https://github.com/roymondliao/tradingview-mcp/pull/18)；本節記錄的是後續依賴更新的本機套用與驗證。
