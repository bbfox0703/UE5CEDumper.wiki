🌐 [English](Instances) · **繁體中文** · [日本語](Instances-ja-JP)

# Instances（實例查找器）

**Instances** 索引標籤讓你透過類別名稱或物件名稱搜尋活動 UE5 物件圖形、透過記憶體位址反向查找物件，以及檢查其欄位值。找到實例後，你可以瀏覽其欄位並將資料匯出到 Cheat Engine。

## 按類別或物件名稱查找實例

使用頂部的類別和物件名稱欄位來查詢活動遊戲。

1. 在第一個欄位中輸入 **class name**（例如 `PlayerController`、`Character`）。預設為子字串匹配；勾選 **Exact match** 以進行整個名稱匹配。
2. （選用）在第二個欄位中輸入 **object name**（例如 `WB_HUD_MagicStone`）。搜尋不區分大小寫，並與類別欄位結合為 AND 邏輯，兩者都必須符合結果。
3. （選用）切換 **Newest first** 以從最高的 InternalIndex 掃描（捕捉剛生成的實例，如剛出現的敵人）。關閉時保持最舊優先（類別預設值／模板／最早實例，適合尋找藍圖的預設值）。
4. 調整 **Max**（結果上限，100–50000；預設 5000）。遊戲端掃描始終是完整的；這只會限制傳回的清單。如果你在狀態中看到「⚠ capped」，請提高它。
5. 點擊 **Search** 或按 Enter。

結果會出現在下方的網格中。如果被截斷（「⚠ capped at N of max M」），請在類別篩選選擇器（⚑）中 **exclude noise classes**，這會使用隱藏這些類別的遊戲重新執行掃描；或提高 **Max**。

**提示：** **Newest first** 切換和 **Max** 上限經過調整以在實例生成後立即捕捉它們（避免提前截斷），並跳過系統垃圾（UI 小工具、音訊組件）。點擊 **Index** 欄位標題可按索引重新排序，如果你偏好其他順序。

## 暫時性用戶端篩選

搜尋欄下方是標記為 **Filter results (Name / Class / Addr)** 的關鍵字篩選框。輸入以空格分隔的搜尋詞來縮小傳回的列，*無需重新查詢遊戲*，詞條跨越物件名稱、類別名稱和位址進行 AND 運算。此篩選器僅適用於已傳回的集合；要復原隱藏在結果上限後的實例，請使用類別篩選選擇器或提高 **Max**。

## 按位址查找物件

將位址貼到頂部的 **Address** 欄位（十六進制格式，如 `0x7FF…` 或 `module.exe+offset`）。點擊 **Lookup** 或按 Enter。應用程式會對該位址的 UObject 進行反向查找並顯示：

- **Exact**：在該確切位址找到 UObject。
- **Inside**：位址在物件的欄位內（位移 +0x...）。
- **Contains**：位址在屬性內（通常超過物件自身資料）。
- **Backward**：在向後掃描期間找到（超過 UObject 的資料，可能是原始堆積／原生資料）。
- **Nearest** ⚠：位址處沒有 UObject，應用程式找到最近的。可能是原始堆積／原生配置。點擊結果列以檢查它。

狀態列也顯示 `[scanned X/Y in Zms]`，如果出現「DEADLINE HIT」，掃描在完成所有物件前逾時；重試以繼續。

### 容器匹配

如果位址落在 **TArray** 緩衝區（陣列屬性）內，在查找狀態下方會出現單獨的部分，顯示所有容器擁有者物件。每列顯示：

| Column | Meaning |
|--------|---------|
| Path | 從根到陣列元素的屬性路徑 |
| Owner Class | 持有陣列的 UObject 類別 |
| Inner | 陣列元素類型 |
| Owner Addr | 擁有物件的位址 |

每列操作（右側）：

- **Live** (⚡)：跳到 [Live-Walker-zh-TW] 中的擁有者。
- **Addr** (⚡)：複製擁有者的位址。
- **🌍** / **⚙**：從 GWorld 或 UGameEngine 路徑搜尋到擁有者，自動鑽入符合的容器元素。

## 檢查欄位

點擊結果網格中的實例以在下方窗格中載入並顯示其欄位。網格顯示：

| Column | Meaning |
|--------|---------|
| Offset | 物件內的十六進制位移 |
| Name | 欄位名稱 |
| Type | 欄位類型 |
| Value | 已解釋的值（標量、字串、指標等） |
| Hex | 原始十六進制位元組 |
| Address | 欄位的絕對記憶體位址 |

點擊任何欄位上的 **Addr** 以複製其絕對位址到剪貼簿。

### 欄位網格上方的操作按鈕

（僅在選取實例時可見。）

- **Copy CE XML**：將實例匯出為 CE XML 指標鏈（複製到剪貼簿）。
- **Open in Live Walker**：在 [Live-Walker-zh-TW] 索引標籤中開啟選取的實例，進行詳細檢查和指標追蹤。
- **🌍 Locate in GWorld**：尋找從 GWorld 下至此實例的最短指標路徑。僅限可到達的物件。在 Live Walker 中顯示路徑。
- **⚙ Locate in GameEngine**：同上但從活動 UGameEngine，到達 GWorld 不暴露的引擎層物件。如果引擎未初始化，則不可用。
- **🔗 Related**：在 [Related-zh-TW] 索引標籤中顯示相關物件（組件、GAS ASC、控制器↔角色連結）。

## 尋找接收類別參數的函式

在網格中選取一或多個實例，並點擊 **⤋ Find Func**（右上方）以查看哪些 UFunction 接收選取實例的類別作為參數或傳回值。這是一個包括原生函式的反射掃描。

- 點擊 **⤋ Find Func** 以掃描所有可見實例。如果選取超過 25 個不同的類別，你將被要求確認（每個類別觸發全遊戲掃描；共享類別的列會重用一個）。
- 點擊 **✕ Cancel** 以提前停止掃描。
- 每個實例 **Find Func** 按鈕（每列右側，紫色文字）：僅掃描該實例的類別。

結果出現在每列的 **Funcs** 欄中，在執行中按類別去重。

## 每個實例的內嵌操作（每列右側）

- **Addr**：複製實例的位址。
- **AA**：產生 CE Auto Assembler 暫存符號指令碼（複製到剪貼簿）。
- **Name**：複製物件名稱。
- **Class**：複製類別名稱。
- **Find Func**：僅針對此實例的類別尋找 UFunction。

## 在活動物件圖形中定位實例

一旦找到實例，使用 **🌍 Locate in GWorld** 或 **⚙ Locate in GameEngine** 驗證它在活動物件圖形中是否可到達：

- **GWorld**：世界的角色及其組件。如果實例不在 GWorld 階層中，會無聲地失敗。
- **GameEngine**：活動 UGameEngine 及其下的一切，引擎子系統、控制台、視埠等。到達 GWorld 不暴露的物件。

兩個按鈕都從其根進行路徑搜尋到實例，並在 [Live-Walker-zh-TW] 中開啟路徑，停在指向它的父級，以便你可以逐步進入目標。

## 相關頁面

- [Quick-Start-zh-TW](Quick-Start-zh-TW) — 基本逐步說明
- [Live-Walker-zh-TW](Live-Walker-zh-TW) — 詳細物件檢查和指標追蹤
- [Object-Tree-zh-TW](Object-Tree-zh-TW) — 按階層瀏覽所有物件
- [Value-Search-zh-TW](Value-Search-zh-TW) — 按欄位值查找物件
- [Interesting-Funcs-and-Props-zh-TW](Interesting-Funcs-and-Props-zh-TW) — 函式和屬性的精選分析
- [Home-zh-TW](Home-zh-TW) — 文件索引
