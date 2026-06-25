🌐 [English](Class-Struct) · **繁體中文** · [日本語](Class-Struct-ja-JP)

# 類別結構

給定一個 **UClass** 名稱，檢視其完整的靜態結構——每個 **UPROPERTY** 的位移、型別、大小以及繼承鏈——無需要一個活躍的執行實例。這是類別定義的屬性網格檢視，採用 SDK 風格。

## 何時使用

開啟 **Class Struct** 頁籤，當你想要：
- **瞭解類別配置**在 Cheat Engine 中繫結值之前。
- **交叉參考欄位位移**到 SDK 傾印或標頭檔中的類別定義。
- **探索繼承鏈**以查看哪個超類別定義了你要的屬性。
- **從 Object Tree 或 Interesting Funcs 到達**當這些頁籤交接類別名稱時。

## 主要工作流程

### 1. 選擇物件檢視其類別

在 [Object-Tree-zh-TW](Object-Tree-zh-TW) 頁籤中按一下任何物件。Class Struct 面板會自動載入其類別——不需要輸入類別名稱。（或者，如果你在 Object Tree 中按一下 **UClass** 物件本身，Class Struct 將直接走過該類別。）

### 2. 閱讀類別標頭

在頂部，你會看到：
- **Class name**（大型、青色）
- **Full path**（灰色、較小——例如 `/Script/Engine/Class`）
- **Super Class**：直接的父類別
- **Properties Size**：所有執行實例欄位的總位元組大小
- **🔎 Find Class Funcs** 按鈕（選擇性）：尋找以此整個類別作為參數或回傳值的 UFunctions——一個跨所有原生函式的反射掃描，不同於網格下方的每個欄位 **Find Funcs**

### 3. 篩選欄位（選擇性）

使用 **Filter:** 文字方塊（用戶端，無 DLL 往返）對欄位名稱或型別進行子字串搜尋。符合項目不區分大小寫。

### 4. 瀏覽屬性網格

DataGrid 顯示每個執行實例欄位，具有以下欄位：

| Column | Meaning |
|--------|---------|
| **Offset** | 執行實例內的十六進制位元組位移（例如 `0x100`） |
| **Name** | 屬性名稱（例如 `CharacterName`、`Health`） |
| **Type** | 完整型別字串（例如 `FString`、`int32`、`TArray<FVector>`、`AActor*`） |
| **Size** | 欄位的位元組大小（例如 `16` 表示 FVector） |
| **Address** | FProperty* 中繼資料的記憶體位址（用於除錯參考） |
| Find Funcs | **Find Funcs** 按鈕：按一下以掃描參考此欄位的 UFunctions（開啟對話） |

### 5. 檢查欄位的交叉參考（選擇性）

在欄位列上按滑鼠右鍵或按一下其 **Find Funcs** 按鈕以開啟 **Property Xref** 對話。這會列出每個**使用此欄位的 UFUNCTION**，由 Kismet 位元組碼交叉參考提供動力，所以你會看到所有呼叫者。適用於追蹤遊戲的欄位讀寫邏輯。

## 空類別提示

如果一個類別有**零個執行實例欄位**，會出現一個深灰色的橫幅，橙色文字：
> This class has no instance fields  
> Likely a BlueprintFunctionLibrary or utility class — its content is static methods, not data. Use the Interesting Funcs tab to invoke its functions; LiveWalker has nothing to walk because there is no instance.

這對 **BlueprintFunctionLibrary** 的子類別是正常的（例如 `GameplayLib`）。使用 [Interesting Funcs-zh-TW](Interesting-Funcs-and-Props-zh-TW) 或 [Interesting Props-zh-TW](Interesting-Funcs-and-Props-zh-TW) 頁籤來調用其函式；在 [Live-Walker-zh-TW](Live-Walker-zh-TW) 中沒有執行實例要走過。

## 載入狀態

- **Loading…**（青色）— DLL 正在檢索類別中繼資料。
- **Select an object to view its class structure**（灰色）— 尚未載入類別。

## 靜態 vs. 活躍

| Aspect | Class Struct | Live-Walker | Instances |
|--------|---------|---------|---------|
| **What you see** | 類別*定義*（範本、靜態位移/型別） | 活躍執行實例（此時刻的真實欄位值） | 一個類別的所有活躍物件 |
| **Instance needed?** | 否——所有中繼資料來自反射 | 是——即時讀取記憶體 | 是——列舉已產生的物件 |
| **Answers** | "這個類別*是*什麼？" | "這個類別此時刻*包含*什麼？" | "存在多少個執行實例？" |

## 匯出與交接

從 Class Struct 屬性網格，**Find Funcs** 工作流程開啟交叉參考對話。這裡沒有直接的複製到 CE 按鈕。典型的匯出路徑是：
1. 在 [Live-Walker-zh-TW](Live-Walker-zh-TW) 中開啟欄位或物件（按一下 [Value-Search-zh-TW](Value-Search-zh-TW) 或 [Instances-zh-TW](Instances-zh-TW) 中的符合項目，或貼上位址）。
2. 從 Live Walker 的匯出功能表複製 **CE XML** / **CE Field** / **CSX** / **SDK Header** / **CE AA Script**。

要匯出類別的*定義*（不是活躍執行實例），使用 [Instances-zh-TW](Instances-zh-TW) 頁籤 → 找到一個 → 在 Live Walker 中開啟 → 匯出。或使用 [Related-zh-TW](Related-zh-TW) 頁籤來定位一個執行實例。

## 相關頁籤

- [Object-Tree-zh-TW](Object-Tree-zh-TW) — 瀏覽完整物件階層；按一下任何物件以在此處載入其類別
- [Live-Walker-zh-TW](Live-Walker-zh-TW) — 即時檢查活躍執行實例的欄位值
- [Instances-zh-TW](Instances-zh-TW) — 尋找一個類別的所有已產生物件
- [Properties-zh-TW](Properties-zh-TW) — 跨所有類別搜尋屬性名稱
- [Interesting Funcs-zh-TW](Interesting-Funcs-and-Props-zh-TW) — 透過評分啟發式探索作弊相關的函式
- [Interesting Props-zh-TW](Interesting-Funcs-and-Props-zh-TW) — 透過評分啟發式探索作弊相關的屬性
- [Value-Search-zh-TW](Value-Search-zh-TW) — 按值尋找物件（例如 Health = 100）

---

**See also:** [Quick-Start-zh-TW](Quick-Start-zh-TW) · [Home-zh-TW](Home-zh-TW) · [Proxy-Deploy-zh-TW](Proxy-Deploy-zh-TW) · [Related-zh-TW](Related-zh-TW)
