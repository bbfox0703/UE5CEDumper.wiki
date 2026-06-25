🌐 [English](Value-Search) · **繁體中文** · [日本語](Value-Search-ja-JP)

# 數值搜尋

數值搜尋標籤掃描所有 UObject 實例中的反射（UPROPERTY）欄位，尋找符合謂詞的數值——本質上是 Cheat Engine 的**查找首次掃描** 適配到 UE 的物件圖。使用它來確定遊戲數值的儲存位置，然後使用 [Live-Walker-zh-TW](Live-Walker-zh-TW) 檢查該欄位所屬的物件並提取指標鏈。

## 單一數值掃描

預設模式：在所有物件中尋找一個數值的所有實例。

### 基本工作流程

1. 從 **Type** 下拉菜單中**選擇資料類型**：`Int32`、`Float`、`FString`、`FVector` 等。如果不確定，請從 **NumericNoByte** 開始（它在一次掃描中掃描 word/dword/qword/float/double；排除 1 位元組欄位，因此小值不會充斥結果）。
2. 從 **Scan** 中**選擇謂詞**：
   - **Exact** — 數值等於你的輸入（例如 HP = 100）。
   - **Bigger** / **Smaller** — 數值比較（例如 level > 50）。
   - **Between** — 範圍（例如 mana 25..75）— 輸入兩個邊界後顯示即時預覽。
   - **Contains** / **StartsWith** / **EndsWith** — 字串的子字串匹配。
3. **輸入數值**（例如 `100`、`"PlayerName"`、`1.5,2.5,3.5` 代表 FVector）。
4. 按下 **First Scan**。DLL 遍歷所有 GObject 實例及其 TArray 元素，對照謂詞測試反射的數值 UPROPERTY 欄位，並返回符合項。
5. 使用 **Next Scan** 進行精化：更改謂詞或數值（例如 HP 變為 95），按下 **Next Scan**。DLL 重新讀取現有候選項，只保留仍然符合的項。
6. 在精化時使用 **Changed** / **Unchanged** / **Increased** / **Decreased** 與*前一次*掃描進行比較（無需明確數值——數值框隱藏）。

### 每次掃描條件

| 控制項 | 行為 |
|---|---|
| **Game classes only** | 預設開啟。跳過引擎套件（/Script/Engine、/Script/CoreUObject 等）；遊戲類別 + Actor/Pawn/Component 衍生類別始終保留。掃描速度更快，結果更清晰。 |
| **Parallel scan** | 預設開啟。首次掃描使用工作執行緒（速度快）。關閉 = 單執行緒，對防篡改更隱祕。下一次掃描已是單執行緒。 |
| **Batch read** | 預設開啟。在一個批次讀取中讀取每個物件的固定欄位（較少系統呼叫，更好的快取）。關閉 = 每個欄位一次讀取（精確位元組邊界）。僅限首次掃描。 |
| **Deep (nested containers)** | 預設關閉。也掃描深層嵌套容器內部（例如 `SaveSlot[1].ItemList[3].Mods[N].Value`）。較重負荷，但尋找淺掃描遺漏的陣列/結構內部的值。 |
| **Native-C (raw)** | 預設關閉。選擇加入。請參見下面的 [Native-C 欄位](#native-c-fields-finding-non-uproperty-values)。 |
| **Newest first** | 預設關閉。從高索引到低索引遍歷物件（最近分配的優先），以便截斷時保留新實例而非舊範本。啟用 Native-C 時自動啟用。何時取消勾選：如果數值位於遊戲開始時生成的主角色上（低索引）。 |
| **Skip Engine/System noise** | 預設關閉。預先篩選：在掃描時跳過純引擎/系統類別（UI 小部件、紋理、聲音、Niagara、動畫實例）——永不進入結果。不同於下面的類別選擇器（在之後篩選）。遊戲護欄保留 Actor/Pawn/Component/PlayerState/GameInstance 衍生類別。在首次掃描時鎖定。 |
| **Max** | 預設 50k。當命中計數達到此值時停止；如果結果被截斷，請提高此值。 |
| **Timeout** | 預設 25s。掃描的截止時間；對於超時的 400K+ 物件遊戲，請提高此值。下一次掃描（精化）速度快——兩種模式都使用此值。 |

### 四捨五入模式（用於數值掃描）

**Round**（預設）、**Trunc**、**Ceil** — 小數浮點/雙精度數*目標*如何被縮減為遊戲*顯示*的整數後進行比較：
- **Round**：10.9 → 11；Between 10.9–11.1 → 11–11。
- **Trunc**：10.9 → 10；Between 10.9–11.1 → 10–11。
- **Ceil**：10.1 → 11；Between 10.1–11.1 → 11–12。

整數欄位和浮點/雙精度欄位值不受影響；只有輸入的小數*目標*被強制轉換。（取代了舊的 ± 容差區間。）

### 結果網格

欄位：Class.Field | Type | Origin（Reflected vs Native-C）| Value | Offset | Address | Instance（物件名稱）。

**每行的動作按鈕：**
- **Live** — 跳轉到 Live-Walker，專注於該欄位在實例中的偏移。
- **inst** — 開啟實例查找器，預先填充該欄位的所屬類別。
- **Addr** — 複製欄位的絕對記憶體位址。
- **🔗** — 在相關標籤中顯示此實例的相關物件（元件、GAS AttributeSets 等）。
- **🌍** — 在 GWorld 中定位：從全域 `GWorld` 向下找到到此實例的最短指標路徑，在 Live-Walker 中開啟。
- **⚙** — 在 GameEngine 中定位：與 GWorld 相同，但根在 UGameEngine（到達 GWorld 無法達到的引擎擁有物件）。

**篩選和排序**（底部列，伺服器端對完整結果集）：
- 關鍵字篩選（任何欄位，不分大小寫）。
- 排序選擇器：掃描順序、數值、類別、欄位、類型、偏移、位址、實例；降序切換。
- 頁面載入：初始顯示前 1,000 列；**Load More** 取得下一頁。

---

## 多值/群組掃描

在**2–4 個數值同時存在於不同偏移**的物件中尋找它們——遠比個別單一數值掃描更有選擇性。範例：透過同時匹配 Str=24、Def=18、Dex=15、Int=20 來定位統計物件。

### 基本工作流程

1. 在頂部切換 **Single value** ↔ **Multiple values (group)**。
2. **輸入 2–4 個數值** — 每列一個。每列有：
   - **資料類型**（預設 NumericNoByte）。
   - **掃描類型**（Exact / Bigger / Smaller / Between / Changed / Unchanged / Increased / Decreased — 與單一數值相同）。
   - **數值**框；對於前一數值類型隱藏。
   - **..to** 框（僅用於 Between）。
   - 即時 **Between** 範圍預覽。
3. 按下 **Group First Scan** 尋找一次匹配所有數值的物件。
4. 按下 **Group Next Scan** 進行精化——例如輸入新數值或切換到 Unchanged 以進一步縮小範圍。

### 群組特定選項

| 控制項 | 行為 |
|---|---|
| **Deep (nested containers)** | 預設關閉。每個數值 TArray / 結構陣列元素成為自己的匹配區塊；尋找深層嵌套容器內部的群組。 |
| **Cross-object (owned components)** | 預設關閉。將每個角色擁有的子物件（元件、GAS AttributeSets）折疊到角色的匹配區塊中，以便找到分佈在 {角色、其元件、屬性集} 中的群組。 |
| **Native-C (raw)** | 預設關閉。包含每個物件區塊中的非管理孔洞。 |
| **Newest first** | 預設關閉。從最新優先遍歷（與 Native-C 自動啟用）。如果目標是早期生成的低索引物件，則取消勾選。 |
| **Skip Engine/System noise** | 預設關閉。與單一數值相同的預先篩選。 |
| **Rounding mode** | 與單一數值共享；適用於所有槽位。 |
| **Timeout** | 與單一數值共享。 |

### 群組結果（主要-細節）

頂部網格：列 = 符合的物件。欄位：Class | Instance | Matched values（摘要）。

**選擇一列**以展開並在下方查看**細節面板**：
- **鎖定偏移表**（當所有槽位都已收斂到單個偏移時）— 例如「🔒 Class — Str@0x20, Def@0x24, Dex@0x28, Int@0x2C」。
- 每個槽位符合的欄位項：鎖定狀態 | Class.Field 路徑 | 數值 | 按鈕（**Live** / **Addr** / **🌍** / **⚙**）。

所有移交（**Live**、**Locate**、**Copy**）重用單一數值事件；跨物件槽位開啟擁有的子物件（元件/AttributeSet）。

**篩選和排序**（伺服器端）：關鍵字篩選（類別/實例/欄位/數值），按掃描順序 / 類別 / 實例 / 第一個數值 / 第一個偏移排序。

---

## Native-C 欄位 — 尋找非 UPROPERTY 數值

預設情況下，數值搜尋**只看到 UPROPERTY 反射欄位**。許多遊戲將遊戲數值（HP、MP、耐力、統計）儲存為普通 C++ 成員**不帶** `UPROPERTY()` 巨集 — 這些對反射是隱形的。

### 為什麼 Native-C 掃描很重要

- **問題：**反射欄位遍歷器只讀取屬性元資料；非管理位元組被跳過。Cheat Engine 的原始掃描可以找到它們；數值搜尋不能。
- **解決方案：**啟用 **Native-C (raw)** 以同時掃描**非管理孔洞** — 每個物件內的位元組範圍（從 UObject 標頭之後到類別的 `PropertiesSize`），沒有 UPROPERTY 覆蓋。掃描器使用「猜測」啟發式將原始位元組解釋為 Int32/Float/等。

### 其運作方式

1. 開啟 **Native-C (raw)**（單一或群組模式）。
2. 選擇你的**資料類型**（僅限數值：Int32、Float 等 — 沒有字串、向量或布林值）。
3. **首次掃描故意嘈雜** — 孔洞偏移處的任何匹配 4 位元組都是命中。**透過以下方式縮小範圍：**
   - **Game classes only** 切換（跳過引擎雜訊）。
   - **類別選擇器**在結果下方（排除明顯的非目標）。
   - 或簡單地切換到 **Newest first** 以保留新實例（自動啟用）。
4. **下一次掃描以收斂：**更改數值或使用 **Changed** / **Unchanged** / **Increased** / **Decreased** 重新讀取並修剪雜訊的首次結果。

### 你會看到什麼

符合的列顯示 **Origin** 欄位：
- **Reflected** — 一般 UPROPERTY 欄位。
- **Native-C (Int32)** — 解釋為 Int32 的原始孔洞；「?」後綴（Int32?）表示信心不確定。

### Deep + Native-C

當**同時啟用 Deep 和 Native-C** 時，原始掃描額外到達*結構陣列元素內部* — 例如 TArray 內沒有 UPROPERTY 成員的 USTRUCT 內的值。更重且更嘈雜；與特有數值 + 下一次掃描精化配對。

---

## 在 GWorld / GameEngine 中定位

成功掃描後，按下結果列上的 **🌍 Locate in GWorld**，尋找從全域 `GWorld` 向下到該實例的最短指標路徑，並在 Live-Walker 中顯示該鏈。

**🌍 GWorld** — 到達世界根源角色（Pawns、NPCs、物品、可破壞物體等）。  
**⚙ GameEngine** — 改為到達引擎擁有物件（UI、GameInstance、LocalPlayer、引擎系統）。當實例不在世界圖中時使用。

如果實例自掃描以來已移動或被釋放，路徑搜尋會報告「no path」或「invalid」。

---

## 提示和陷阱

- **容器（TArray、TSet、TMap）** — 每個元素都被掃描並顯示為 `FieldName[index]`。超過 10,000,000 個元素的陣列被跳過作為損壞防護。
- **實例選擇** — 掃描後，按 **Load More** 取得其他頁面（伺服器端分頁）。篩選/排序在 DLL 中的完整會話上執行；網格始終顯示當前視窗。
- **會話生命週期** — 會話持續到你按下 **New Scan** 或切換標籤為止。**下一次掃描** 重新讀取當前候選集；**新掃描** 丟棄它並重新設定以進行新查詢。
- **Value2 (Between)** — 當掃描類型為 **Between** 時，上界是必需的；即時預覽在選擇的四捨五入模式下顯示強制轉換的整數 + 字面浮點範圍。
- **大小寫敏感性** — 僅影響字串類型（FString、FName、FText）；預設不分大小寫（Cheat Engine 風格）。
- **字串向量** — 輸入 FVector 為 `X,Y,Z`（例如 `10.5,20.3,30.1`）。
- **小數值 + NumericAll** — 使用 NumericAll（包含 1 位元組欄位）搜尋 0、1 或 255 將符合所有物件上的大量欄位；使用 NumericNoByte 或更大/更獨特的數值以避免充斥。
- **Native-C 首次掃描截斷** — 在大型遊戲上，雜訊原始掃描可能在掃描所有物件前達到結果上限。**Newest first** 確保倖存者是最近分配的（新鮮的遊戲實例），而非古老的 CDOs。**Game classes only** 預先篩選雜訊。使用 **下一次掃描** 在縮小後收斂。

---

## 相互參考

- [Instances-zh-TW](Instances-zh-TW) — 按名稱/屬性模式尋找特定類別的實例。
- [Live-Walker-zh-TW](Live-Walker-zh-TW) — 檢查 UObject 並遍歷其指標鏈；匯出 Cheat Engine 指令碼。
- [Home-zh-TW](Home-zh-TW) — 概覽和功能索引。

請參見儲存庫 [README](https://github.com/bbfox0703/UE5CEDumper#readme) 以獲取編譯和使用說明。
