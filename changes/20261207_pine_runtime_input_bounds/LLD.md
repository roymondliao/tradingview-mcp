# Low-level design · Pine 與 Runtime 輸入限制核對

狀態：`implemented`，對應 [Fix request](./README.md)。本文件說明 `fix/pine-runtime-input-bounds` 的核對規則、實作位置及驗收方式；本機驗證已完成，原 Run 實機驗收已依使用者指示排除，TASK-005 取消。

## 1. 設計目標

Candidate Schema 表達使用者在 Pine 宣告的內容；Runtime Catalog 表達 TradingView 實例可提供的設定。Candidate → Runtime 核對應確認使用者宣告是否被正確實現。Pine 省略的可選限制由 Runtime 決定，不要求來源中不存在的欄位與 Runtime 相等。

本次修正欄位為 `constraints.min` 與 `constraints.max`。來源有值時仍嚴格核對；來源缺值時略過該欄位的結構核對。名稱、型別、預設值與實際輸入值的驗證沿用既有契約。

## 2. 資料來源與責任

| 元件 | 資料／函式 | 責任 |
| --- | --- | --- |
| `src/core/pine-input-schema.js` | `extractCandidateInputSchema()` | 根據 compiler-confirmed Input 變數與 Pine 宣告建立 Candidate；保存解析出的限制。 |
| `src/core/studies.js` | `sanitizeStudyInputInfo()`、`buildStudyInputCatalog()` | 保存可讀取的 Runtime metadata，將其與目前輸入值組成 Catalog。 |
| `src/core/strategy-sync.js` | `compareCandidateRuntimeInputSchema()` | 依 Candidate 中已宣告的限制核對 Runtime，回傳錯誤與名稱映射。 |
| `src/core/strategy-sync.js` | `planStrategyInputMigration()` | 結構核對通過後，確認舊值是否符合新 Runtime 限制，再決定保留或採用新預設值。 |
| `src/core/strategy-parameter-sets.js` | `planParameterSets()`、`validateInputValue()` | 以 Candidate 與可用的 Runtime 分別驗證參數組的實際值。 |
| `src/core/strategy-resume.js` | `resolveResumeCandidate()`、`resumeStrategyAutomation()` | 驗證持久化來源身分，恢復未完成的初始化或繼續既有實驗。 |

Candidate 的 `constraints` 只保存現有解析器解析出的設定。對目前支援的命名限制參數，未提供時省略對應 key；有提供但無法靜態解析時，維持 `PINE_INPUT_CONSTRAINT_UNRESOLVED`，不得視為省略後放行。本次不變更解析器支援的語法或 schema 格式。

Runtime 的上下限保持原值，供實際輸入值驗證使用。不能為了讓結構核對通過而刪除 Runtime 的系統限制，也不能將它們補進 Candidate。

## 3. 原案例的資料形狀

```pine
distance = input.float(2.5, title="進場文字距離（ATR）", minval=0.0, step=0.5)
```

省略非必要欄位後，兩份輸入資料為：

```js
// Candidate：來源沒有 maxval，因此 constraints 沒有 max。
{
  name: '進場文字距離（ATR）',
  pine_input_type: 'float',
  runtime_value_type: 'float',
  default_value: 2.5,
  constraints: { min: 0, step: 0.5 }
}

// Runtime：本次問題回報的實例 metadata。
{
  id: 'in_0',
  name: '進場文字距離（ATR）',
  type: 'float',
  value: 2.5,
  default_value: 2.5,
  constraints: { min: 0, max: 1_000_000_000_000, step: 0.5 }
}
```

修正前將 Candidate 缺少的 `max` 轉成 `null`，與 Runtime 上限比較後回報不符。修正後核對型別、預設值與已宣告的 `min: 0`，略過 Candidate 未宣告的 `max`，產生有效映射。

`1_000_000_000_000` 只用於重現案例。比較器不辨識平台預設常數，也不維護不同版本的預設值清單。

## 4. 欄位核對契約

### 4.1 上下限決策

每個 `min`／`max` 獨立判斷，兩者使用相同規則。

| Candidate 欄位 | Runtime 欄位 | 該欄位的結果 |
| --- | --- | --- |
| 未提供 | 未提供 | 通過；不加入差異。 |
| 未提供 | 有值 | 通過；Runtime 設定不在來源結構核對範圍。 |
| `0` | `0` | 通過；零是明確限制。 |
| 數值 `v` | 同一數值 `v` | 通過。 |
| 數值 `v` | 不同值 | 拒絕，加入 `min` 或 `max`。 |
| 數值 `v` | 未提供／`null` | 拒絕，Runtime 無法證明符合來源限制。 |

既有內部缺值慣例允許 `undefined`／`null` 表示沒有可用限制；比較器以 `candidateBound != null` 判斷是否有值。這不是 Pine 新增的 `null` 設定語法，也不改變解析失敗的處理。

不能使用 `if (candidateBound)`，否則會漏掉 `minval=0` 或 `maxval=0`。已提供的值沿用 `valuesEqual()` 比較，不增加容差、字串轉數字或範圍包含判斷。Runtime 上限比來源更寬鬆時，仍屬明確設定不符。

### 4.2 其他欄位

| 欄位／情境 | 既有規則 |
| --- | --- |
| 名稱 | 每個 Candidate 名稱須在 Runtime 中恰好匹配一次，區分大小寫。缺少或歧義仍拒絕。 |
| 型別 | 經 `normalizedInputValueType()` 比較，保留既有 enum 相容規則。 |
| 靜態預設值 | Candidate 有 `default_value` 時，Runtime 必須提供相同預設值；不拿目前 `value` 代替預設值。 |
| 預設值運算式 | 沿用 `STRATEGY_INPUT_DEFAULT_EXPRESSION_UNVERIFIED` warning，不宣稱已完成靜態核對。 |
| `step`、`options` | 維持既有輸入值驗證用途，本次不加入結構差異欄位。 |
| group、宣告順序、Runtime ID | 不加入本次結構差異判定；映射仍以名稱建立。 |
| Runtime 額外欄位／輸入 | 不要求 Candidate 宣告所有 Runtime 設定；維持既有處理。 |

來源之間的 `compareInputSchemas()` 仍需呈現使用者新增、移除或改變限制的差異。本次只調整 Candidate → Runtime 的核對方向，不共用放寬條件至來源差異比較。

## 5. 比對器實作

公開介面維持：

```js
compareCandidateRuntimeInputSchema({ candidate_schema, runtime_catalog })
// => { valid, errors, warnings, mappings }
```

既有處理順序維持：先驗證 Candidate 與 Catalog 可用性，依名稱找出唯一 Runtime 輸入，再核對型別、預設值及上下限。只有上下限迴圈改為：

```js
for (const field of ['min', 'max']) {
  // Runtime may supply system bounds that the Pine source never declared.
  const candidateBound = candidate?.constraints?.[field];
  if (
    candidateBound != null
    && !valuesEqual(candidateBound, runtime?.constraints?.[field] ?? null)
  ) {
    changedFields.push(field);
  }
}
```

這是純比較操作，不修改輸入物件、不讀取外部狀態，也不依欄位標題建立特例。名稱索引與單次走訪不變，時間複雜度維持 `O(C + R)`，其中 `C`、`R` 分別為 Candidate 與 Runtime 輸入數。

### 錯誤與輸出

已宣告限制不符時，沿用 `STRATEGY_INPUT_SCHEMA_READBACK_MISMATCH`、`phase: strategy_runtime_schema` 與 `retryable: false`。純比較結果的 error 保留 `input_name`、`changed_fields`；同步呼叫端沿用既有 `StrategySyncError` 包裝，不新增 CLI 輸出欄位。

來源未宣告的上下限不加入 `changed_fields`，也不產生 warning。通過後，`mappings` 仍保留原 Candidate 與 Runtime 參照，包含 Runtime 補入的限制。

Candidate 不可用、Catalog 不可用、空 Catalog 與名稱歧義等既有錯誤不變。

## 6. 同步、遷移與輸入值驗證

共用比較器涵蓋下列入口，不在各呼叫端增加獨立的例外規則：

| 入口 | 核對時機 | 修正後行為 |
| --- | --- | --- |
| Pane reuse | 啟用既有實例及等待報表前。 | Runtime 系統上下限不再造成誤判。 |
| add／refresh 的遷移規劃 | 新實例建立後，`planStrategyInputMigration()` 開始時。 | 先核對來源宣告，再使用新 Runtime 驗證舊值。 |
| 新實例回讀 | 套用遷移值後，再讀取同一實例。 | 使用相同規則再次核對，接著維持值與版本回讀。 |

```mermaid
flowchart TD
    A[Candidate 與 Runtime 結構核對] --> B{來源明確宣告符合？}
    B -- 否 --> E[沿用 schema mismatch 與清理流程]
    B -- 是 --> C[以 Runtime 限制驗證實際輸入值]
    C --> D[值套用、回讀與報表就緒檢查]
```

結構核對與值驗證處理不同問題。即使來源未設定 `maxval`，Runtime 仍可能無法接受超過系統上限的值，因此保留：

1. 參數組先以 Candidate 驗證，再於 Runtime Catalog 完整時以 Runtime 驗證；超出範圍仍回報 `PARAMETER_SET_INPUT_VALUE_INVALID`。
2. 舊值遷移使用 `validateInputValue(nextRuntime, old.value)`。若舊值超出 Runtime 限制，採用新預設值並保留 `STRATEGY_INPUT_VALUE_DEFAULTED` warning。
3. `setStudyInputs()` 的 Runtime 輸入驗證與套用後回讀不變。

既有實例清理、舊實例保護、版本／來源身分檢查、報表穩定性與 lease 行為均沿用原流程。真正的來源宣告不符仍會中止同步。

## 7. 原 Run 與 Resume 相容性

本次不改變 Pine 原文、來源雜湊、`PINE_INPUT_SCHEMA_VERSION`、Candidate Schema fingerprint、Run artifact 版本或有效輸入值 fingerprint。也不將 Runtime 的系統限制寫回 Candidate，避免同一份來源因平台 metadata 不同而產生不同的 Candidate 身分。

原 Run 若在同步階段失敗、尚未建立實驗計畫，既有 Resume 會判定 `setup_required`，重新完成策略同步與參數組準備。此時使用修正後的共用比較器，即可跨過本案例的誤判點。

續跑仍須通過原有的來源路徑／內容、Candidate fingerprint、Layout／Pane、Watchlist 與 artifacts 驗證。修正不代表任意失敗 Run 都保證可以續跑，也不允許藉由手動修改持久化資料繞過身分檢查。

```sh
tv strategy resume --run-directory RUN
```

本次交付為程式修正與本機驗證；使用者已明確指定不需原 Run 續跑，因此續跑、匯出及 warehouse 匯入不列入本次範圍。

## 8. 測試設計與驗收

| 測試檔 | 必驗行為 |
| --- | --- |
| `tests/strategy/runtime/unit/sync.test.js` | 以原 ATR Pine 解析 Candidate，接受 Runtime 補入 `1e12` 上限；int／float 分別省略 min、max、兩者時皆通過，並使用其他 Runtime 數值確認沒有常數特例。 |
| 同上 | `min=0`／`max=0` 明確設定相同時通過，Runtime 不同或缺少時拒絕；既有型別、預設值、空 Catalog 及名稱相關回歸持續通過。 |
| 同上 | Pane reuse、refresh、遷移與新實例回讀可接受來源未宣告的上限，同時保留遷移值與 Runtime metadata。 |
| 同上 | 舊值違反僅由 Runtime 提供的限制時，仍使用新預設值並產生既有 warning。 |
| `tests/strategy/parameters/unit/sets.test.js` | Candidate 沒有上下限，Runtime 有限制時，拒絕超出上下界的值，接受合法值。 |
| Pine、Strategy Run／Resume 既有測試 | 解析、fingerprint、初始化失敗續跑、Extension 與 Update 行為維持相容。 |

本次已新增 17 項回歸；修正前其中 10 項重現原錯誤，修正後全部通過。驗證命令與已記錄結果：

```sh
node scripts/test.js --module strategy --reporter spec
node scripts/test.js --module pine --suite unit --reporter spec
npm run lint
git diff --check
```

Strategy 332 項與 Pine 單元測試 41 項通過；lint 為 0 errors、3 個既有 warnings。以上是本機與模擬 Runtime 的證據，尚未包含實際 TradingView 或問題中的原 Run 驗收。

若日後另行執行實機驗收，應確認原 Pine 與 Run 身分未變、原錯誤不再出現，以及 Run 狀態與輸出清單符合執行結果。此部分目前不列入交付；schema 核對成功本身不代表交易匯出或入庫已完成。
