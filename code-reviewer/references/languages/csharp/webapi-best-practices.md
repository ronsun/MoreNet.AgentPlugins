# WebAPI 設計的最佳實踐

## Swagger
必須使用 Swagger 工具（Swashbuckle）來自動從程式碼產生 swagger 頁面。

### Swagger 設計細項
1. 路徑應該設定為 `/swagger`，例如： `http://localhost:8080/swagger`。
2. 應該有機制避免 swagger 頁面曝光到 prodcution 環境，除非該服務在內網。

---

## ORM
如果有使用 ORM 時應注意事項。

### ORM 設計細項
1. 禁止啟用（必須關閉）會引發 N+1 Problem 的 Lazy Loading 功能。
2. 不管是搭配 LINQ 或是使用 Raw SQL 取資料，都應考慮在笛卡爾乘積（笛卡爾爆炸）下，效能是否遠差於拆成多個查詢。
    + 產生笛卡爾乘積時，效能不一定很差，例如：`1 * 2 * 1 * 2` 四層只有四筆資料，但 `10 * 10 * 10 * 10` 卻輸出一萬筆資料。
    + 承上，應綜合考量實際資料可能的最差結果。AI 審查時，若資訊不足以判定，則只提示需注意而不是判定為缺陷。

---

## Middleware / ActionFilter
Middleware 和 ActionFilter 的使用。

### 例外處理
1. 非預期例外處理與攔截，應優先使用 Middleware 做全域型處理。
2. 禁止在整個專案中使用重複的 `try-catch` 只為了攔截非預期例外。
3. 禁止在專案中看似用 `try` 區塊攔截特定例外，但在 `catch` 區塊中只做通用型處理，這本質上屬於全域型例外處理的範圍。

### 選擇使用 Middleware 或是 ActionFilter
1. Middleware 和 ActionFilter 觸發時機處於不同階段，應優先使用 Middleware 以達到更廣泛的涵蓋。除非非用 ActionFilter 不可，例如：依賴 Model Binding 後的物件，而 Model Binding 在 Middleware 後才會執行。


---

## Logging
寫 Log 與相關工具的注意事項。

### NLog
若使用 NLog 做為 Logging 工具時：
1. 檔案壓縮時會鎖 Log 檔案，並因此造成整個 WebAPI 服務等待。若檔案過大耗時過長加上流量不低時，可能造成回應超時。因此應注意檔案切分與壓縮方式是否有效預防上述問題。
2. 若無法預防，應避免使用 NLog 內建的檔案壓縮機制。


---

