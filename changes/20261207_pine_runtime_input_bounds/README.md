---
id: FIX-20261207-PINE-RUNTIME-INPUT-BOUNDS
title: Pine 未宣告限制與 TradingView Runtime 預設值的核對邊界
status: implemented
created: 2026-12-07
---

# Fix request · Pine 與 Runtime 輸入限制核對

分支：`fix/pine-runtime-input-bounds`，基準分支：`fork-main`。

實作規則、元件介面、Resume 相容性與測試設計見 [Low-level design](./LLD.md)。

## Tasks and references

| Task | Status | Depends on |
| --- | --- | --- |
| [TASK-001: Reproduction and contract](./TASK-001-reproduction-contract.md) | `done` | 無 |
| [TASK-002: Bounds comparison](./TASK-002-schema-comparison.md) | `done` | TASK-001 |
| [TASK-003: Sync and Runtime value tests](./TASK-003-sync-and-runtime-validation.md) | `done` | TASK-002 |
| [TASK-004: Local regression and compatibility](./TASK-004-regression-and-compatibility.md) | `done` | TASK-002、TASK-003 |
| [TASK-005: TradingView and original Run verification](./TASK-005-live-run-verification.md) | `cancelled` | TASK-004 |

TASK-001～004 已完成，程式、測試與文件納入本次修正提交，版本更新為 `1.8.3`。使用者於 2026-12-07 指定只需修正 bug，不需原 Run 續跑；TASK-005 已取消，不列入本次完成條件。

- [LLD](./LLD.md)
- [Delivery evidence](./DELIVERY_EVIDENCE.md)

Task metadata、章節及驗收勾選格式以 `changes/20261016_strategy_run_update` 為準。

## 問題

Pine 的部分輸入設定可以省略；TradingView Runtime 仍可能補入系統設定。Candidate Schema 表達使用者在 Pine 宣告的內容，Runtime Catalog 則包含平台實際提供的設定，兩者不是必須逐欄相等的結構。

例如已通過編譯的輸入：

```pine
input.float(2.5, title="進場文字距離（ATR）", minval=0.0, step=0.5)
```

來源未指定 `maxval`，Candidate 的 `constraints` 因此沒有 `max`；回報案例中的 Runtime 卻提供 `max: 1000000000000`。修正前的 `compareCandidateRuntimeInputSchema()` 將缺值轉成 `null` 後嚴格比較，回傳：

```text
STRATEGY_INPUT_SCHEMA_READBACK_MISMATCH
Runtime Input 進場文字距離（ATR） differs from Candidate fields: max.
```

這會在策略同步階段阻止後續實驗及交易匯出；省略 `minval` 也存在同類問題。上述數值來自問題回報，本次不將它視為所有 TradingView 版本共用的預設常數。

## 修正原則與範圍

- 核對的是 Runtime 是否符合使用者在 Pine 明確宣告的設定。
- Pine 未宣告的 `min`／`max` 不屬於 Candidate → Runtime 結構核對範圍，允許 Runtime 自行提供，不依賴特定預設數值。
- Pine 明確宣告的上下限仍須相等；Runtime 缺少或回傳不同限制都應拒絕。`0` 是有效設定，不能以 truthiness 判斷是否宣告。
- 名稱、型別與可靜態解析的預設值維持既有核對規則；`step`、`options` 維持既有用途，不在本次擴充結構核對欄位。
- 實際輸入值的合法性仍須遵守 Runtime 提供的限制，包括參數組套用與舊值遷移。
- 修正集中於共用的 `compareCandidateRuntimeInputSchema()`，涵蓋 Pane reuse、refresh、遷移與回讀路徑；來源之間的 schema 差異比較維持原規則。

## 原 Run 相容性

不修改原 Pine、Candidate Schema 格式、schema fingerprint 計算方式或 Run artifacts。既有 Resume 支援初始化未完成的 Run；修正後可使用：

```sh
tv strategy resume --run-directory RUN
```

仍需保留原 Pine 路徑與內容，通過既有來源雜湊、Candidate fingerprint、Layout／Pane 及 artifacts 核對。此修正不包含實際續跑、交易匯出或 warehouse 匯入。

## 驗收

1. 使用原 ATR 範例，從 Pine 解析 Candidate，搭配 Runtime 補入的上限，核對成功。
2. 分別省略上限、下限或兩者，Runtime 可提供系統限制；不同數值與 int／float 均適用。
3. 明確宣告的上下限相符時通過；不同或缺少時仍回報原錯誤，包含零值邊界。
4. Pane reuse、refresh 與後續回讀可接受 Runtime 補入的限制。
5. Runtime 限制仍會阻止不合法參數組，舊輸入值超出新 Runtime 範圍時使用新預設值。
6. Pine 解析、策略同步、參數組及 Run／Resume 相關回歸通過，lint 通過。

## 驗證紀錄

- 先新增回歸測試，在修正前確認 10 項案例因原核對規則失敗，其中包含原 ATR 錯誤訊息、int／float 省略限制、遷移、Pane reuse 及 refresh。
- 實作僅調整 `src/core/strategy-sync.js`：Candidate 的上下限有值時才與 Runtime 比較；未宣告者跳過結構核對，包含零值的明確限制仍維持嚴格核對。
- 新增共 17 項回歸測試，涵蓋本文件的省略／明確設定上下限、零值、原 ATR 案例、Pane 同步及 Runtime 值驗證。
- `node scripts/test.js --module strategy --reporter spec`：332 項通過、0 失敗、0 跳過，包含 Run／Resume、Extension 與 Update 回歸。
- `node scripts/test.js --module pine --suite unit --reporter spec`：41 項通過、0 失敗、0 跳過。
- `npm run lint`：0 errors；3 個既有 `no-unused-vars` warnings，位於未修改的 `src/core/data.js` 與 `src/tools/watchlist.js`。
- `git diff --check`：通過。
- 依 Tasks 核對實作後，已於 2026-12-07 重跑 Strategy 332 項、Pine 41 項與 lint，結果相同。
- 驗證使用本機測試與模擬 Runtime；唯讀 CDP 健康檢查成功，但未進行實際 ATR metadata 或原 Run 驗收，該 Task 已依使用者指示取消。

## CI dependency audit 修正

[PR #18 的 CI](https://github.com/roymondliao/tradingview-mcp/actions/runs/47745850540) 在 `npm audit --audit-level=high` 因既有間接依賴漏洞失敗。完成獨立 worktree 相容性實驗後，將已驗證的維護版套用至本分支的 `package-lock.json`：

| 套件 | 原版本 | 採用版本 |
| --- | --- | --- |
| `cross-spawn` | 7.0.6 | 7.1.2 |
| `ws` | 7.5.11 | 7.5.14 |
| `hono` | 4.13.13 | 4.13.23 |
| `@hono/node-server` | 2.1.5 | 2.1.11 |

四個版本都符合既有父套件範圍；不新增 overrides，不改變 MCP SDK、CDP 父套件、Pine 程式、CLI 介面或專案版本 `1.8.3`。套用後重新安裝與執行本機測試，916 項通過，audit 為 0；Node 22／26 與實際 CDP 唯讀驗證的實驗結果見 [delivery evidence](./DELIVERY_EVIDENCE.md#dependency-security-follow-up)。
