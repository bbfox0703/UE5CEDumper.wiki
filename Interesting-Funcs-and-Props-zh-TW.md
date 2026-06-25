🌐 [English](Interesting-Funcs-and-Props) · **繁體中文** · [日本語](Interesting-Funcs-and-Props-ja-JP)

# 有趣的函數與屬性

相對於手動掃描數千個 UFUNCTION 和 UPROPERTY 欄位，**Interesting Funcs** 和 **Interesting Props** 分頁通過關鍵字評分與結構啟發式方法來表面高價值的項目 — 讓 Cheat Engine 表格製作者直接跳到傳送、傷害、金錢函數等候選項，或位於非常規位置的 HP、黃金、數值屬性。

## Interesting Funcs 分頁

### 概觀

**Interesting Funcs** 面板掃描所有已加載 UClass 中的 UFUNCTION，根據關鍵字匹配（例如「Teleport」、「GiveMoney」、「Kill」）、反射標記（Native、Static、Exec）和類別成員獎勵對每個函數進行評分，然後按綜合評分降序排列。高評分函數預設隱藏（在閾值 5 以下）；切換 **Show All** 來包括低分函數。

### 工作流程

1. 點擊 **Load** 掃描所有 UFUNCTION（在擁有 1M+ 物件的大型遊戲上需要 2–10 秒）。評分在用戶端計算；狀態欄顯示總函數數、掃描的類別數以及超過閾值的個數。
2. 使用以下方式過濾結果：
   - **Game Only** – 跳過 /Script/Engine 和其他引擎套件（典型遊戲結果集約減少 5 倍）。
   - **Filter** 文字框 – 對函數名稱或類別名稱進行子字符串匹配（不分大小寫；例如「Money」可找到 AddMoney 和 PlayerInventory::AddMoney）。
   - **Category** 下拉選單 – Stats / Inventory / Movement / Combat / Utility / Other（類別從每個函數的最高評分關鍵字中選取）。
   - **Show All** – 包括所有函數，即使低於閾值的（當您知道函數存在但評分沒有將其排名靠前時很有用）。
   - **Class filter** – 通過面向選擇器排除雜訊類別（UI 小工具、系統元件）。
3. 選擇一個或多個行（Ctrl/Shift+點擊）以批量生成 Cheat Table 或檢查個別函數。

### 關鍵切換與動作

| 控制 | 目的 |
|---------|---------|
| **Game Only** | 排除引擎套件（/Script/Engine、/Script/CoreUObject）。重新檢查並重新加載以應用。 |
| **Filter** | 對函數或類別名稱的子字符串匹配，不分大小寫。 |
| **Category** | Stats > Inventory > Movement > Combat > Utility（從最高評分關鍵字中選取）。 |
| **Show All** | 繞過評分閾值（5）並顯示所有函數。 |
| **Clear** | 將 Filter、Category 和 Show All 重設為預設值。 |
| **Class filter** | 右鍵打開面向選擇器；勾選以排除類別。 |

### 結果欄位

- **Score** – 用於排列的數值評分；懸停以查看分解（關鍵字命中、類別獎勵、標記獎勵）。
- **Cat** – 類別標籤 + 顏色（Stats、Inventory、Movement、Combat、Utility、Other）。
- **Class** – 擁有的 UClass 名稱。
- **Function** – UFUNCTION 名稱。
- **Flags** – 反射標記（Native、Static、Exec 等）。
- **Params** – 參數數量。
- **Uses** – 此函數讀/寫的屬性（由批量「Props」掃描填充；對原生函數或無法訪問的函數顯示「0」，或如「2 · Health, Mana, …」的預覽）。

### 逐行動作

| 按鈕 | 動作 |
|--------|--------|
| **inst** | 在 Instance Finder 分頁中打開此函數的類別（預填類別名稱，執行搜尋）。 |
| **Props** | 列出此函數位元組碼讀/寫的屬性（模態對話框；原生函數顯示無內容）。 |
| **Live** | 在 Live Walker 中打開。如果不存在活躍（非 CDO）實例，回退到 Class Struct；自動展開 Functions 部分並選擇該行。 |
| **🌍** | 在 GWorld 中定位 — 查找此函數類別的活躍實例，顯示從 GWorld 到它的指標路徑（父模式）。在 GWorld 解析前禁用。 |
| **⚙** | 在 GameEngine 中定位 — 查找此函數類別的活躍實例，顯示從活躍 UGameEngine 到它的指標路徑。可達到引擎層物件，對大多數世界行為體使用 🌍。 |
| **AA(B)** | 複製 AA Script（烤製）— 打開此函數的烤製調用對話框。需要嵌入在您 CE 表格中的 ue5_invoke_helper.lua（Tools → Export CE Helper Lua File）。 |
| **Name** | 複製裸函數名稱到剪貼簿（無類別前綴，可直接貼入 CE 指令碼）。 |

### 批量動作

- **⤋ Props** – 填充選擇行（或若未選擇則所有行）的 Uses 欄，讓您無需打開逐行對話框即可看到欄位參考。快速 — 每次調用只讀取一個函數的位元組碼。顯示進度；可取消。跨過濾變更快取（重新批量只包括尚未完成的行）。
- **📦 Generate CT** – 為每個選擇行（先 Ctrl/Shift+點擊多選）生成帶有烤製調用條目的 .CT 檔案。對於有參數的函數，生成的指令碼的幫助器會將 PARAMS 緩衝區零填充；在啟動烤製 PARAMS 表格前在 Cheat Engine 中編輯。行必須有有效的類別和函數名稱。

### 狀態與指標

- **進度條** – 在 Load 期間可見；增量狀態顯示加載階段（「Loading all UFunctions (2–10s on large games)…」）。
- **狀態文字** – 顯示最終計數、掃描的類別計數、閾值合格行數和掃描物件計數。當過濾變更時重新計算。
- **Class filter 備註** – 顯示被類別排除隱藏的行數（幫助區分由過時過濾引起的空網格與真正的未命中）。
- **AOBMaker 備註** – 在 Cheat Engine AOBMaker 外掛無法訪問時顯示（「AOBMaker plugin not found — AA Script export will fall back to clipboard」）。AA(B) 仍通過剪貼簿回退工作；工作流程只是降級。

---

## Interesting Props 分頁

### 概觀

**Interesting Props** 面板使用關鍵字驅動的方法來搜尋高價值屬性 — 它針對種子關鍵字（HP、Damage、Gold、Speed 等）發出平行查詢，根據關鍵字匹配和結構啟發式方法對結果進行評分，去重複，並按評分排列顯示。一個突出特點：**Unusual Location** 標籤（⚠）突出顯示其擁有類別位於常規 Character/Pawn/PlayerState 階層外的屬性（LocalPlayer、HUD、GameViewportClient、CheatManager 等）— CE 製作者可能會遺漏但作弊通常隱藏的地方。

### 工作流程

1. 點擊 **Load** 以在種子關鍵字列表中進行扇形搜尋並對結果進行評分。狀態文字顯示原始命中計數、掃描的類別、評分階段進度和最終唯一屬性計數 + 閾值/非尋常分解。
2. 使用以下方式過濾結果：
   - **Game Only** – 跳過引擎套件（建議開啟 — 遊戲特定屬性是 cheat table 目標）。
   - **Filter** 文字框 – 對屬性名稱或類別名稱進行子字符串匹配，不分大小寫。
   - **Category** 下拉選單 – Stats / Combat / Resources / Movement / Utility / Other。
   - **⚠ Unusual Only** – 只顯示其擁有類別在 Unusual Location 列表中的屬性（LocalPlayer / GameViewportClient / HUD / CheatManager）。這是與常規 Property Search 的關鍵差異：表面隱藏的寶石。
   - **Show All** – 包括所有屬性，即使低於閾值的（閾值為 4）。
   - **Class filter** – 排除雜訊類別。
3. 選擇行（Ctrl/Shift+點擊）以批量查找參考它們的函數或生成基於凍結的 Cheat Table。

### 關鍵切換與動作

| 控制 | 目的 |
|---------|---------|
| **Game Only** | 排除引擎套件。建議開啟。重新檢查並重新加載以應用。 |
| **Filter** | 對屬性或類別名稱的子字符串匹配，不分大小寫。 |
| **Category** | Stats、Combat、Resources、Movement、Utility、Other。 |
| **⚠ Unusual Only** | 僅顯示位於非尋常位置的屬性（LocalPlayer、HUD、GameViewportClient、CheatManager）。 |
| **Show All** | 繞過評分閾值（4）並顯示所有屬性。 |
| **Clear** | 將 Filter、Category、Unusual Only 和 Show All 重設為預設值。 |
| **Class filter** | 右鍵打開面向選擇器；勾選以排除類別。 |

### 結果欄位

- **Score** – 用於排列的數值評分；懸停以查看分解。
- **Cat** – 類別標籤 + 顏色。
- **⚠ Location** – 當屬性位於 Unusual Location（LocalPlayer、HUD、GameViewportClient、CheatManager）時標籤。可排序。懸停以查看評分詳細資訊。
- **Class** – 擁有或定義 UClass 名稱。
- **Property** – UPROPERTY 名稱。
- **Type** – UE 類型（BoolProperty、IntProperty、FloatProperty 等）。
- **Offset** – 類別實例中的十六進制偏移。
- **Funcs** – 參考此屬性的函數（由批量「Find Funcs」掃描填充；顯示如「2 · AddHealth, TakeDamage, …」的計數）。

### 逐行動作

| 按鈕 | 動作 |
|--------|--------|
| **inst** | 在 Instance Finder 分頁中打開此屬性的類別（預填類別名稱，執行搜尋）。 |
| **Find Funcs** | 列出讀/寫此屬性的 UFUNCTION（靜態位元組碼交叉參考掃描）。打開模態對話框。時間密集（每行整個遊戲範圍位元組碼掃描）；批量「⤋ Funcs」更快。 |
| **Live** | 在 Live Walker 中打開此屬性的類別（活躍實例查詢），或若無活躍實例則回退到 Class Struct。 |
| **Name** | 複製裸屬性名稱到剪貼簿。 |
| **🌍** | 在 GWorld 中定位 — 查找此屬性類別的活躍實例，顯示從 GWorld 到它的指標路徑（父模式）。在 GWorld 解析前禁用。 |
| **⚙** | 在 GameEngine 中定位 — 查找此屬性類別的活躍實例，顯示從活躍 UGameEngine 到它的指標路徑。可達到引擎層物件；對大多數世界行為體使用 🌍。 |

### 內容選單（在網格上右鍵）

- **Find functions using this field** – 與逐行「Find Funcs」按鈕相同。

### 批量動作

- **⤋ Funcs** – 查找參考選擇行（或若未選擇則所有行）的函數。每次調用執行整個遊戲範圍位元組碼掃描（每個數百毫秒），因此對 25+ 行會出現警告。內聯填充 Funcs 欄；可取消。跨過濾變更快取。
- **📦 Generate CT** – 為每個選擇行（先 Ctrl/Shift+點擊多選）生成帶有凍結條目的 .CT 檔案。僅包括支持凍結的類型（數值、布爾、列舉、類字符串）；struct / array / non-scalar 行被跳過並在狀態欄備註。每個條目使用 ue5_freeze_helper.lua — 通過 Tools → Inject Freeze Helper 在 Cheat Engine 中將其嵌入結果 CT，或在啟用前打開並編輯 CFG.value。

### 狀態與指標

- **進度條** – 在 Load 期間可見。
- **狀態文字** – 顯示最終唯一屬性計數、閾值合格計數和非尋常位置計數（例如，「523 unique properties (threshold 4+: 108, ⚠ unusual: 12)」）。
- **Class filter 備註** – 顯示被類別排除隱藏的行數。

---

## 評分與評分

兩個面板都使用用戶端評分表來排列結果。評分元件包括：

- **關鍵字命中** – 針對精選種子關鍵字列表的匹配（例如「Teleport」、「Health」、「Gold」）。匹配的關鍵字越多 = 評分越高。
- **類別獎勵** – 擁有類別名稱也被評分（例如 PlayerCharacter、GameMode）。獎勵每個函數/屬性應用一次，不是每個關鍵字。
- **標記獎勵**（僅 Funcs）– Native、Static、Exec 等反射標記添加點。
- **非尋常位置獎勵**（僅 Props）– LocalPlayer / HUD / GameViewportClient / CheatManager / UCheatManager 中的屬性獲得提升和 ⚠ 標籤。

閾值：Funcs 預設為 5，Props 預設為 4。通過 **Show All** 切換進行調整。

---

## 移交和交叉分頁導航

| 動作 | 目標 | 預填 |
|--------|-------------|-----------|
| **inst** 按鈕 | Instance Finder 分頁 | 類別名稱；執行搜尋 |
| **Live** 按鈕 | Live Walker 或 Class Struct | 類別實例或元資料；展開 Functions/Properties 部分 |
| **🌍** 按鈕 | Live Walker | 從 GWorld 到活躍實例的指標路徑（父模式） |
| **⚙** 按鈕 | Live Walker | 從 GameEngine 到活躍實例的指標路徑 |
| **Props**（Funcs）/ **Find Funcs**（Props） | 模態對話框 | 位元組碼交叉參考結果（無分頁變更） |
| **📦 Generate CT** | 保存對話框 | 生成的 .CT 檔案（烤製調用或凍結格式） |

---

## 提示與陷阱

- **關鍵字未命中**：種子關鍵字列表是有限的（HP、Damage、Gold、Speed 等）。不在該列表中的屬性或函數即使與遊戲相關也不會有高評分。解決方法：使用 Filter 框進行手動搜尋，或檢查 **Show All** 以查看所有內容。
- **原生函數顯示無 Props**：原生（非藍圖）UFUNCTION 沒有位元組碼，因此 Props 模態和 Uses 欄顯示無內容。只有藍圖函數是可交叉參考的。
- **非尋常位置過濾很強大**：追蹤作弊時，切換 **⚠ Unusual Only** 以突出顯示開發人員塞入 LocalPlayer、GameViewportClient 或 HUD 的屬性 — 原始類別層次結構搜尋會遺漏的地方。
- **批量「Find Funcs」很慢**：每個屬性觸發整個遊戲範圍位元組碼掃描（約數百毫秒）。預先選擇 5–10 個高置信度行，或若花費時間過長則取消。
- **凍結指令碼生成跳過複雜類型**：Struct、array 和其他 non-scalar 屬性從 Cheat Table 批量中被靜默刪除。使用 Property Search 分頁或 Class Struct 進行深層手動檢查。

---

## 相關頁面

- [Live-Walker](Live-Walker-zh-TW) — 在 GWorld 圖中行走和檢查活躍物件；用於鑽入此處發現的函數/屬性目標。
- [Value-Search](Value-Search-zh-TW) — 原始記憶體值掃描器；通過查找您知道但其屬性名稱未知的值來補充 Interesting Props。
- [Instances](Instances-zh-TW) — 實例查找器；由逐行 **inst** 移交使用以預填類別名稱並搜尋活躍物件。
- [Quick-Start](Quick-Start-zh-TW) — 整體工作流程指南。
- [UE5CEDumper README](https://github.com/bbfox0703/UE5CEDumper#readme) — 專案概觀和功能摘要。
