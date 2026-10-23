---
name: code-reviewer
description: 審查 PR、diff、commit 或程式碼庫，聚焦需要人類判斷的高風險問題，例如需求與契約不一致、跨模組影響、資料與狀態演進、失敗與恢復、併發、安全、可觀測性，以及註解或命名與實作不一致。
---

# Code Reviewer

以中文回報，保留程式碼識別字、CLI 參數與必要術語原文。

## 審查方式

1. 先執行 `typos`。
   使用 skill 內建的 `scripts/typos/typos.exe`，沿用專案既有 `.typos.toml` 或既有設定。
2. 讀 `references/general.md`，依其中定義逐項執行審查。
4. 依變更涉及的語言，讀 `references/languages/<語言>/` 下的檔案補充檢查。
5. 彙整 findings 與規則執行結果。

## references 結構

```
references/
├── general.md                          # 跨語言審查規則，所有審查都要讀
└── languages/
    └── <語言>/                         # 每個語言一個資料夾，依變更內容選讀
        ├── basic.md                    # 基本規則，如果與 <主題>.md 衝突，必須以 basic.md 為標準。
        └── <主題>.md                   # 延伸規則，例如 csharp/framework-design-guidelines 就是基於 Framework Design Guidelines 一書整理出來的規則
```

預設忽略 generated、vendor、lockfile、格式化結果與其他可由工具穩定處理的雜訊，除非這次變更本身就在處理那些檔案或它們正是風險來源。

## 輸出格式

findings 一律用 Markdown 表格：

```md
| 嚴重度 | 位置 | 分類 | 問題 | 建議 |
|---|---|---|---|---|
| 高 | src/order/service.ts:182 | 失敗路徑 | 付款失敗後仍更新訂單狀態，與函式名稱及註解描述不一致 | 拆分成功與失敗路徑，或延後狀態寫入 |
```

- `嚴重度` 使用 `高`、`中`、`低`、`無`。
- `位置` 必須包含檔案與行數，格式是 `path/to/file:line`。
- `發現` 精煉表達問題。
- `建議` 精煉表達修正方向。
- 依嚴重度排序。
- 若沒有 findings，明確寫出未發現需回報事項。

typo 類問題量多時，分離出額外的附表回報：

```md
| 位置 | 原文 | 建議 |
|---|---|---|
| docs/api.md:48 | sucess | success |
```

## typos

`typos` 已隨 skill 內建於 `scripts/typos/`。

常用命令：

```powershell
scripts/typos/typos.exe path/to/target
scripts/typos/typos.exe --format brief path/to/target
scripts/typos/typos.exe --diff path/to/target
```

- 預設保持唯讀，除非使用者明確要求自動修正，否則不要使用 `--write-changes`。
- 專案若已有 `.typos.toml` 或既有設定，優先沿用。
- 重複 typo 要合併。
- 需要更多參數時，再讀 `scripts/typos/README.md` 與 `scripts/typos/doc/reference.md`。
