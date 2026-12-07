---
id: TASK-003
title: Strategy Sync and Runtime Value Validation Tests
status: done
phase: pine-runtime-input-bounds
depends_on:
  - TASK-002
blocks:
  - TASK-004
scope: strategy-sync-and-input-value-regression
---

# TASK-003: Strategy Sync and Runtime Value Validation Tests

## Goal

驗證核對修正涵蓋同步、遷移與回讀，同時保留 Runtime 對實際輸入值的限制。

## Implementation

- `tests/strategy/runtime/unit/sync.test.js`：原 ATR、int／float 省略限制、明確零值限制、Pane reuse／refresh、回讀與遷移回歸。
- `tests/strategy/parameters/unit/sets.test.js`：來源未提供上下限時，仍依 Runtime 限制拒絕不合法參數值。
- 兩個測試檔共新增 17 項回歸；維持既有型別、預設值、錯誤與同步保護測試。

## Acceptance criteria

- [x] 原 ATR 及 int／float 分別省略 min、max、兩者的案例通過，包含不同 Runtime 系統數值。
- [x] 明確 `min=0`／`max=0` 相同時通過，不同或缺少時保留原錯誤與差異欄位。
- [x] Pane reuse、refresh 及新實例回讀通過，保留合法舊值與 Runtime metadata。
- [x] 舊值違反 Runtime 系統限制時，使用新預設值並保留 `STRATEGY_INPUT_VALUE_DEFAULTED`。
- [x] 參數組超出 Runtime 上下限仍回報 `PARAMETER_SET_INPUT_VALUE_INVALID`；合法值通過。
- [x] 兩個測試檔共 54 項測試通過；修正前其中 10 項可重現原錯誤。

測試納入本次修正提交；使用模擬 Runtime，不代表實機驗收完成。設計依據：[LLD](./LLD.md) 第 6、8 節。驗證來源：[delivery evidence](./DELIVERY_EVIDENCE.md)。
