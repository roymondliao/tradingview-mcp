---
id: TASK-002
title: Candidate Runtime Bounds Comparison
status: done
phase: pine-runtime-input-bounds
depends_on:
  - TASK-001
blocks:
  - TASK-003
  - TASK-004
scope: strategy-runtime-schema-comparison
---

# TASK-002: Candidate Runtime Bounds Comparison

## Goal

讓 Runtime 結構核對只驗證 Pine 明確設定的上下限，允許平台提供來源未宣告的系統限制。

## Implementation

- `src/core/strategy-sync.js`：調整 `compareCandidateRuntimeInputSchema()` 的 `min`／`max` 迴圈。
- 使用 `candidateBound != null` 判斷來源是否有值，包含 `0`；有值時沿用 `valuesEqual()` 嚴格比較 Runtime 同欄位。
- 來源未提供時略過該欄位，不修改 Candidate 或 Runtime，也不新增 warning。
- Pane reuse、refresh、遷移與回讀持續使用同一個比較器，不增加呼叫端特例。

## Acceptance criteria

- [x] 來源未設定的上下限不再因 Runtime 補入值而產生 mismatch。
- [x] 來源明確設定時，相同值通過；Runtime 不同或缺值仍拒絕，包含零值邊界。
- [x] 名稱、型別、預設值、錯誤代碼、映射與回傳結構保持原契約。
- [x] 不依賴欄位標題或特定系統數值，不改變 Pine parser、來源 schema 差異比較或 fingerprint 計算。

實作納入本次修正提交。設計依據：[LLD](./LLD.md) 第 4–5 節。驗證來源：[delivery evidence](./DELIVERY_EVIDENCE.md)。
