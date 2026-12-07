---
id: TASK-001
title: Input Bounds Reproduction and Contract
status: done
phase: pine-runtime-input-bounds
depends_on: []
blocks:
  - TASK-002
scope: candidate-runtime-validation-contract
---

# TASK-001: Input Bounds Reproduction and Contract

## Goal

重現 Pine 未宣告上下限卻因 Runtime 系統設定而核對失敗的問題，確認來源宣告與平台設定的驗證邊界。

## Implementation

- `src/core/pine-input-schema.js`：確認原 ATR 輸入解析為 `min: 0`、`step: 0.5`，未提供 `max`；維持既有解析契約。
- `src/core/strategy-sync.js`：追查缺值轉成 `null` 後與 Runtime 嚴格比較的原始行為。
- `tests/strategy/runtime/unit/sync.test.js`：以問題回報的 metadata 重現原 ATR、省略上下限與同步情境。
- `README.md`、`LLD.md`：記錄資料形狀、上下限決策表、核對範圍及 Resume 相容性。

## Acceptance criteria

- [x] 原 ATR 案例重現 `STRATEGY_INPUT_SCHEMA_READBACK_MISMATCH` 與 `changed_fields: ['max']`。
- [x] 確認省略下限或兩側限制也存在相同誤判。
- [x] 契約明確區分來源有值與未提供；`0` 是明確設定，解析失敗不得當作省略。
- [x] `1e12` 標示為問題回報的數值，未作為平台通用常數。

本 Task 以本機重現與契約確認完成；原 Run 實機驗收已依使用者指示排除。設計依據：[LLD](./LLD.md) 第 1–4 節。驗證來源：[delivery evidence](./DELIVERY_EVIDENCE.md)。
