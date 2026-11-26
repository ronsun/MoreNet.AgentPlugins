# C# / .NET 檢查點
## C# 語言特性

### 數字
1. 數字類 Primitive Types 在運算時應考慮溢位風險。

### 字串
1. 當字串串接（`str1 + str2 + str.....`）可能影響效能時，應使用 `StringBuilder` 或是 `Span<T>`、`Memory<T>` 家族的物件。

