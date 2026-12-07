---
id: TASK-005
title: TradingView and Original Run Verification
status: cancelled
phase: pine-runtime-input-bounds
depends_on:
  - TASK-004
blocks: []
scope: live-runtime-and-original-run-verification
---

# TASK-005: TradingView and Original Run Verification

## Goal

原規劃以實際 TradingView metadata 與原 Run 驗證修正。使用者於 2026-12-07 明確指定「不需要，只需要 fix bug 就好」，因此取消此 Task，不列入本次 bug fix 的完成條件。

## Implementation

以下保留原規劃供日後另行安排，未執行原 Run 續跑：

- 原 Run 與持久化 Pine：取得目錄、來源路徑及執行前狀態，確認目標 Layout／Pane 可解析，CLI 使用本分支程式。
- Runtime Catalog：記錄 CLI／TradingView 版本與 ATR 欄位的實際預設值、上下限，不假設平台必定提供 `1e12`。
- `tv strategy resume --run-directory RUN`：通過來源／Candidate fingerprint 核對後，在原目錄續跑，不手動改寫 artifacts。
- Run outputs：核對實驗／商品處理數、報表、交易、reconciliation 與還原結果。
- `DELIVERY_EVIDENCE.md`、`README.md`：補入實機證據、Run 終態與實際完成範圍，更新 Task 狀態。

## Acceptance criteria

此 Task 已取消，以下原驗收條件均不列入本次交付，也不標示為已完成。

- [ ] 記錄執行時間、CLI／TradingView 版本、原 Run ID、相關雜湊及實際 metadata。
- [ ] Pine 未宣告的上下限不再觸發本案例的 schema mismatch。
- [ ] 沿用原始 Pine 與 Run 身分，不以重建新 Run 當作續跑成功。
- [ ] 記錄 Run 終態與輸出 artifacts；其他階段若失敗，區分本問題已解除與整體 Run 尚未完成。
- [ ] 成功時以狀態及 artifacts 證明匯出完成，並記錄實驗／商品處理與還原結果。
- [ ] 文件僅描述實際完成範圍；warehouse 匯入不在此 Task 範圍。

前置唯讀連線檢查已確認 CDP 可連線；未驗證原 ATR Runtime metadata、未執行原 Run 續跑或匯出。設計依據：[LLD](./LLD.md) 第 7–8 節。範圍與驗證紀錄：[delivery evidence](./DELIVERY_EVIDENCE.md)。
