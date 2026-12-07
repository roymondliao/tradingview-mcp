---
id: TASK-004
title: Local Regression and Run Compatibility
status: done
phase: pine-runtime-input-bounds
depends_on:
  - TASK-002
  - TASK-003
blocks:
  - TASK-005
scope: local-validation-and-documentation
---

# TASK-004: Local Regression and Run Compatibility

## Goal

確認策略與 Pine 回歸、原 Run 相容性及文件完整性，記錄本機驗證與實機驗收的界線。

## Implementation

- `tests/strategy/`：執行同步、參數組、Run／Resume、Extension 與 Update 回歸。
- `tests/pine/`：執行 Pine 單元測試，確認 Candidate 解析與既有錯誤行為。
- `src/core/strategy-sync.js`：檢視變更範圍，確認未改動來源雜湊、schema、Run artifact 版本或 fingerprint 計算。
- `changes/20261207_pine_runtime_input_bounds/`：補齊 fix request、LLD、Tasks 與 delivery evidence。
- `package-lock.json`：CI audit 後續修正，採用獨立 worktree 已驗證的四個間接依賴維護版，保留既有父套件與介面。

## Acceptance criteria

- [x] Strategy 模組 332 項與 Pine 單元測試 41 項通過，0 失敗、0 跳過。
- [x] 既有初始化失敗 Resume、Extension 與 Update 回歸持續通過。
- [x] 原 Pine、Candidate schema／fingerprint、Run artifacts 及有效輸入值 fingerprint 契約不變。
- [x] lint 無 errors；3 個既有 warnings 已記錄，diff whitespace 檢查通過。
- [x] 文件記錄來源路徑、雜湊與 runtime 身分核對前提，以及實機驗收尚未執行的限制。
- [x] CI audit 後續修正套用至 fix branch；正常 `npm ci` 後 916 項本機測試通過，`npm audit` 為 0，版本仍為 `1.8.3`。

2026-12-07 依 Tasks 核對既有實作後，已重新執行上述 Strategy、Pine 與 lint 驗證，結果相同。本 Task 範圍為本機驗證與文件；使用者已排除原 Run 續跑，TASK-005 取消。設計依據：[LLD](./LLD.md) 第 7–8 節。詳細結果：[delivery evidence](./DELIVERY_EVIDENCE.md)。
