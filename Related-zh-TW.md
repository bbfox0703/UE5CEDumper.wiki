🌐 [English](Related) · **繁體中文** · [日本語](Related-ja-JP)

# 相關物件

**Related 選項卡**展示通過固定正向所有權關係直接連接到種子物件的物件：其 Class、Outer、Controller↔Pawn 連結和擁有的組件 / GAS AbilitySystemComponent / AttributeSet。這是一個**輔助功能**，而不是詳盡的參考圖表——它只走過面板明確蒐集的關係，**不會**找到每個反向參考。

## 何時使用

- 您有一個 actor/物件的地址（來自 [Instances-zh-TW]、[Value-Search-zh-TW]、[Live-Walker-zh-TW] 或 CE），並想快速跳轉到相關的物件，例如其組件、GAS AttributeSet 或 Controller/Pawn 對應物。
- 您想要自動檢測當前目標的敵人或 NPC，並檢查其相關物件而無需知道其類別名稱。
- **何時不使用**：對於詳盡的「誰參考了此物件」查詢，請在 [Live-Walker-zh-TW] 中使用 **Find Refs**；對於基於值的發現，請使用 [Value-Search-zh-TW] 或 [Instances-zh-TW]；對於完整圖形遍歷，請使用 [Live-Walker-zh-TW] 手動導航。

## 工作流程

### 1. 提供種子物件

在 **Address** 欄位中輸入 UObject 地址（十六進位，例如 `0x7FF6AA000000`），或從 [Instances-zh-TW]、[Value-Search-zh-TW] 或 [Live-Walker-zh-TW] 點擊 **🔗 Related** 按鈕來自動交接地址。

**Address Hint：**「UObject / actor 地址（十六進位）——或來自其他選項卡的交接」

### 2. 載入相關物件

點擊 **Load**（或在地址欄位中按 Enter）掃描種子物件的關係。

面板顯示：
- 當前類別名稱（青綠色文字，在載入後從「Self」行取得）
- 掃描時的進度條
- 狀態文字（例如「5 related object(s)。」）

### 3. (可選) 自動檢測當前目標

點擊 **🎯 Detect target** 讓 DLL 猜測玩家當前目標的 actor。試探法：

- 跟隨玩家鏈（GWorld → LocalPlayer → PlayerController → Pawn）
- 根據正向關鍵字（「Enemy」、「Target」、「Creature」）、is-Actor/is-Pawn 結構門並使用負向關鍵字（「ViewTarget」、「Owner」、「Camera」）對候選物件評分
- 如果其評分明確領先（≥20 分超過亞軍），則傳回得分最高的候選物件，並 `resolved: true`
- 將較弱的候選物件顯示為「灰色猜測」，使用者可以在自動選擇出錯時點擊它們

候選物件出現在 Load 按鈕下方的列表框中（最佳優先）。點擊候選物件將其載入下方的網格。

**Tooltip：**「自動檢測玩家當前目標的 actor（GWorld → PlayerController → Pawn → 目標欄位），並載入其相關物件——無需類別名稱猜測」

## 相關物件網格

該表格每個相關物件顯示一行：

| Column | Description |
|--------|---|
| **Relation** | 關係類型：`Self`、`Class`、`Outer`、`Controller`、`Pawn`、`AbilitySystem (ASC)`、`AttributeSet`、`Owned Component`、`Owned Object` |
| **Object** | 顯示標籤（Name : ClassName，或任何非空的內容） |
| **Field** | 父物件上指向此處的欄位/路徑（Self/Class/Outer 為空；已知時顯示偏移提示，例如 `AbilitySystem @ 0x2A8`） |
| **Address** | 此物件的十六進位地址 |
| **Action buttons** (最右邊) | 每行五個快速存取按鈕（參見下面的 [Row Actions](#row-actions)） |

### 關係類型

- **Self** —— 種子物件本身（起點）
- **Class** —— 物件的 UClass 定義
- **Outer** —— 物件的 Outer（UE 階層中的容器/擁有者）
- **Controller** —— 對於 Pawns：控制中的 PlayerController / AIController
- **Pawn** —— 對於 Controllers：被控制的 Pawn
- **AbilitySystem (ASC)** —— 擁有的 AbilitySystemComponent（僅限 GAS 遊戲）；在深度 1 處到達
- **AttributeSet** —— 附加到 ASC 的屬性；在深度 2–3 處到達（如果 ASC 嵌套在統計元件後面）
- **Owned Component** —— 種子直接擁有的任何 UActorComponent（深度 1）
- **Owned Object** —— 由有界漫遊發現的其他擁有的子物件（深度 1–3）

該面板使用 **Outer-chain ownership test** 走到深度 3 —— 只有 Outer 鏈追溯回種子的子物件才會被包括。

## 列動作

每行有五個按鈕（從左到右）：

| Button | Tooltip / Action |
|--------|---|
| **🌍** (Locate in GWorld) | 尋找從 GWorld 向下到此物件的最短指針路徑並在 [Live-Walker-zh-TW] 中顯示。適用於世界 actors（pawns、敵人、物品）。 |
| **⚙** (Locate in GameEngine) | 尋找從即時 UGameEngine 向下到此物件的最短指針路徑。接觸引擎層物件（GameInstance、LocalPlayer、引擎子系統），GWorld 圖表無法接觸。對於非世界物件，使用此選項而不是 Locate in GWorld。 |
| **Live** (Open in Live Walker) | 直接跳轉到 [Live-Walker-zh-TW] 選項卡中的此物件進行欄位對欄位檢查和向下鑽取。 |
| **finder** (Find Instances) | 開啟 [Instances-zh-TW] 選項卡並搜尋此物件類別的所有即時實例。 |
| **Addr** (Copy Address) | 複製此物件的地址到剪貼簿並顯示狀態訊息。 |

## 列與排序

點擊任何列標題（**Relation**、**Object**、**Address**）按該列排序；再按一次以反轉順序。**Field** 列無法排序（它是可變長度的中繼資料）。

## 交接與工作流程整合

### 從其他選項卡 → Related

- **[Instances-zh-TW]：**選擇一行，點擊 🔗 **Related** 按鈕 → 物件的地址交接到 Related 選項卡，自動載入。
- **[Value-Search-zh-TW]：**在命中行上，點擊 🔗 **Related** 按鈕 → 擁有物件（不是值的欄位）被載入。
- **[Live-Walker-zh-TW]：**選擇指針或物件行，點擊 🔗 **Related** 按鈕 → 目標物件被載入。

### Related → 其他選項卡（通過列按鈕）

- **Locate in GWorld / GameEngine：**結果作為階層路徑出現在 [Live-Walker-zh-TW] 中（點擊時最近）。
- **Open in Live Walker：**切換到 [Live-Walker-zh-TW] 選項卡並顯示物件。
- **Find Instances：**切換到 [Instances-zh-TW] 選項卡，預填類別名稱並執行搜尋。
- **Copy Address：**地址複製到剪貼簿；狀態文字確認操作。

## 它不尋找什麼

此面板**特意限制**於正向所有權關係：

- **無反向參考：**它**不會**找到指向種子的所有物件。使用 [Live-Walker-zh-TW] 中的 **Find Refs** 進行此操作。
- **無弱/軟指針：**弱指針、軟物件指針和延遲指針不被遍歷（僅限強擁有連結）。
- **無任意圖表遍歷：**它**不會**走入未擁有的欄位（例如 pawn 的 Target 欄位指向另一個 actor）。請改用 [Live-Walker-zh-TW] 手動鑽取。
- **取決於種子：**面板需要物件地址來啟動；它無法列舉遊戲中的所有物件。使用 [Instances-zh-TW] 或 [Value-Search-zh-TW] 先發現種子。
- **試探性目標檢測：**🎯 **Detect target** 功能使用關鍵字評分和結構試探法。它可能選擇錯誤的 actor（例如與真正目標共享關鍵字的 NPC）——如果失敗，請回退到 [Instances-zh-TW]（搜尋類別名稱）或 [Live-Walker-zh-TW] 手動導航。

## 範例：具有 AttributeSets 的 GAS actor

給定敵人 actor `BP_Enemy_C_0` 位於地址 `0x7FF6AA000000`：

1. 輸入地址並點擊 **Load**
2. 您會看到列：
   - **Self：**`BP_Enemy_C_0` @ `0x7FF6AA000000`
   - **Class：**`BP_Enemy_C` @ `0x7FF6BB000000`
   - **Outer：**`PersistentLevel`（或關卡）
   - **Owned Component：**Health 組件 @ `0x7FF6CC000000`
   - **AbilitySystem (ASC)：**`AbilitySystem` @ `0x7FF6DD000000`（欄位 @ 偏移 0x2A8）
   - **AttributeSet：**`HealthAttributeSet` @ `0x7FF6EE000000`（由 ASC 擁有）

3. 在 AttributeSet 行上點擊 **Live** 按鈕 → [Live-Walker-zh-TW] 打開，顯示其欄位（MaxHealth、CurrentHealth 等）
4. 在 AbilitySystem 行上點擊 **⚙** 按鈕 → [Live-Walker-zh-TW] 找到從 GameEngine 到 ASC 的路徑

## 限制與邊界情況

- **離線 / 非即時物件：**如果地址不是即時（已分配）UObject，狀態顯示「No related objects found (is the address a live UObject?)。」
- **損毀的 Outer 鏈：**如果物件的 Outer 指針無效或指向已釋放的記憶體，漫遊可能提前停止。
- **未使用 GAS：**在非 GAS 遊戲上，AbilitySystem / AttributeSet 列不出現（漫遊跳過它們）。
- **深度嵌套（深度 3 上限）：**如果遊戲嵌套組件超過 3 級，則無法到達這些。

## 另請參閱

- [Live-Walker](Live-Walker-zh-TW) —— 欄位對欄位檢查、指針鑽取、路徑搜尋和 **Find Refs**
- [Instances](Instances-zh-TW) —— 基於類別的物件發現具有篩選和查詢
- [Value-Search](Value-Search-zh-TW) —— 基於值的搜尋具有群組模式和深容器掃描
- [Object-Tree](Object-Tree-zh-TW) —— 完整類別/物件階層瀏覽
