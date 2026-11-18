🌐 [English](Related) · **繁體中文** · [日本語](Related-ja-JP)

# Related

**Related 分頁**會列出和某個起點物件直接相關的物件，範圍限定在幾種固定的「由它往外指」的關係（從起點物件指出去的連結，不含指向它的連結）：它的 Class、Outer、Controller 與 Pawn 的對應，以及屬於它的元件、GAS 的 AbilitySystemComponent 和 AttributeSet。這是一個**輔助功能**，不是完整的參照關係圖：它只走訪這個面板明確收集的那幾種關係，**不會**找出所有反向參照。

## 什麼時候用

- 您已經有某個 Actor 或物件的位址（來自 [Instances](Instances-zh-TW)、[Value-Search](Value-Search-zh-TW)、[Live-Walker](Live-Walker-zh-TW)、[Object-Tree](Object-Tree-zh-TW) 或 CE），想快速跳到它的元件、GAS 的 AttributeSet，或對應的 Controller / Pawn。
- 想自動找出目前鎖定的敵人或 NPC，並查看它的相關物件，但不知道它的類別名稱。
- **不適合的情況**：要完整查出「誰參照了這個物件」，請用 [Live-Walker](Live-Walker-zh-TW) 的 **Find Refs**；要依數值找物件，請用 [Value-Search](Value-Search-zh-TW) 或 [Instances](Instances-zh-TW)；要完整走訪物件關係，請在 [Live-Walker](Live-Walker-zh-TW) 手動瀏覽。

## 操作流程

### 1. 指定起點物件

在位址欄輸入 UObject 位址（十六進位，例如 `0x7FF6AA000000`），或從其他分頁把位址送過來（見〈[從其他分頁送到 Related](#從其他分頁送到-related)〉），Related 分頁就會自動開啟並載入。

**位址欄提示文字：**「UObject / actor address (hex) — or hand off from another tab」

### 2. 載入相關物件

按 **Load**（或在位址欄按 Enter），掃描起點物件的相關物件。

面板會顯示：
- 目前的類別名稱（藍綠色文字，載入後取自「Self」那一列）
- 掃描時的進度列
- 狀態文字（例如「5 related object(s).」）

如果走訪不得不提早停止，狀態列會說明原因，例如「⚠ Not the whole graph: it ran out of its 8 s time budget, so owned objects past that point were not examined.」（8 秒的時間用完了，之後的子物件沒有檢查到）。其他可能的原因包括：清單達到 128 列的上限、屬於起點物件的子物件達到 128 個、遇到非常大的容器（已追蹤 20 萬個指標），或是被取消。

### 3.（選用）自動偵測目前的目標

按 **🎯 Detect target**，讓 DLL 推測玩家目前鎖定的是哪個 Actor。判斷方式如下：

- 沿著玩家的鏈結往下找（GWorld → PlayerController → Pawn）
- 檢查 PlayerController、Pawn 以及它們的元件裡的物件指標（玩家自己的 Controller 和 Pawn 不算）；指向的東西如果不是 Actor，會被大幅扣分
- 依**指向它的欄位名稱**替每個候選對象打分數：加分的關鍵字例如「Target」、「Focus」、「LockOn」、「Enemy」、「Hostile」、「CurrentTarget」；扣分的例如「ViewTarget」、「Owner」、「Camera」、「Controller」。另外依結構判斷是不是 Pawn / Actor 來加分
- 只有第一名明顯勝出（比第二名高 20 分以上，或只有一個候選）時，才會自動選它並載入到表格
- 否則只列出幾個最可能的猜測（「No clear current target (multiple / weak candidates). Showing best guesses — click one to inspect; verify before trusting.」），不會自動載入

候選對象（最多 8 個）會列在狀態列下方，標題是 **Target candidates (best first — click one to inspect):**，每一個都附上分數。點選其中一個，就會載入到下方的表格。偵測失敗時，狀態列也會說明卡在哪一步（沒有 World、沒有 PlayerController、沒有 Pawn，或找不到像是目標的參照）。

**工具提示：**「Auto-detect the actor the player is currently targeting (GWorld → PlayerController → Pawn → target field) and load its related objects — no class-name guessing」

## 相關物件表格

表格中每一列是一個相關物件：

| 欄位 | 說明 |
|--------|---|
| **Relation** | 關係類型：`Self`、`Class`、`Outer`、`Controller`、`Pawn`、`AbilitySystem (ASC)`、`AttributeSet`、`Owned Component`、`Owned Object` |
| **Object** | 顯示名稱（「Name : ClassName」，只有其中一個時就顯示那一個） |
| **Field** | 上層物件中指向它的欄位或路徑（Self / Class / Outer 為空白；知道位移時會一併顯示，例如 `AbilitySystem @ 0x2A8`；容器元素則顯示索引，例如 `SpawnedAttributes[0]`） |
| **Address** | 這個物件的十六進位位址 |
| **按鈕**（最右側） | 每一列有六個快速操作按鈕（見下方〈[每一列的按鈕](#每一列的按鈕)〉） |

### 關係類型

- **Self**：起點物件本身
- **Class**：物件的 UClass 定義
- **Outer**：物件的 Outer（在 UE 階層中的外層容器或所屬的物件）
- **Controller**：起點是 Pawn 時，控制它的 PlayerController / AIController（讀取反射資訊中的 `Controller` 欄位）
- **Pawn**：起點是 Controller 時，它控制的 Pawn（`AcknowledgedPawn` 欄位，沒有的話用 `Pawn`）
- **AbilitySystem (ASC)**：屬於它的 AbilitySystemComponent（只有使用 GAS 的遊戲才有）
- **AttributeSet**：掛在 ASC 上的屬性集，在第 2～3 層找到（有些遊戲的 ASC 藏在一個屬性元件後面）
- **Owned Component**：類別名稱含有「Component」的子物件
- **Owned Object**：其他屬於它的子物件

屬於它的子物件是用一個有上限的走訪找出來的，最多往下 3 層。它會跟著物件指標走，包括直接的欄位，以及物件陣列、集合、映射；只保留通過 **Outer 鏈歸屬檢查**的子物件，也就是 Outer 一路往上追得回起點物件的那些。上面的分類名稱是依類別名稱判斷的，但走訪本身只看結構。

## 每一列的按鈕

每一列有六個按鈕（由左到右）：

| 按鈕 | 工具提示 / 作用 |
|--------|---|
| **🌍**（Locate in GWorld） | 找出從 GWorld 到這個物件最短的指標路徑，並在 [Live-Walker](Live-Walker-zh-TW) 顯示。適合世界中的 Actor（Pawn、敵人、道具）。 |
| **⚙**（Locate in GameEngine） | 找出從執行中的 UGameEngine 到這個物件最短的指標路徑。可以找到 GWorld 找不到的引擎層物件（GameInstance、LocalPlayer、引擎子系統），但大部分世界中的 Actor 找不到。不在遊戲世界裡的物件，請改用這個。 |
| **Live**（Open in Live Walker） | 直接在 [Live-Walker](Live-Walker-zh-TW) 分頁開啟這個物件，逐一查看欄位並往下展開。 |
| **finder**（Find Instances） | 開啟 [Instances](Instances-zh-TW) 分頁，搜尋這個物件所屬類別的所有實例。 |
| **Addr**（Copy Address） | 把這個物件的位址複製到剪貼簿，並顯示狀態訊息。 |
| **HEX** | 在 Cheat Engine 的十六進位檢視中顯示這個物件；狀態列會說明 Cheat Engine 跳到了哪裡，或為什麼沒有跳過去。需要 [AOBMaker](AOBMaker-Integration-zh-TW) 的 Cheat Engine 外掛；沒有外掛時，這個按鈕會禁用。 |

## 欄位與排序

按欄位標題（**Relation**、**Object**、**Address**）可以依該欄排序，再按一次會反向排列。**Field** 欄不能排序（內容長短不一，只是參考資訊）。

## 與其他分頁的串接

### 從其他分頁送到 Related

- **[Instances](Instances-zh-TW)**：選取一列，再按欄位表上方的 **🔗 Related** 按鈕，物件位址就會送到 Related 分頁並自動載入。
- **[Value-Search](Value-Search-zh-TW)**：在搜尋結果的列上按 **🔗** 按鈕，載入的是這個值所屬的物件（不是那個欄位本身）。
- **[Live-Walker](Live-Walker-zh-TW)**：按工具列上的 **🔗 Related**，會載入目前顯示的物件。
- **[Object-Tree](Object-Tree-zh-TW)**：在某一列按右鍵 → **Show Related Objects**。

### 從 Related 到其他分頁（透過每一列的按鈕）

- **Locate in GWorld / GameEngine**：結果會以路徑列（breadcrumb）的形式出現在 [Live-Walker](Live-Walker-zh-TW)（以最後一次點選的為準）。
- **Open in Live Walker**：切換到 [Live-Walker](Live-Walker-zh-TW) 分頁並顯示這個物件。
- **Find Instances**：切換到 [Instances](Instances-zh-TW) 分頁，自動填入類別名稱並執行搜尋。
- **Copy Address**：把位址複製到剪貼簿，狀態文字會確認已複製。
- **HEX**：Cheat Engine 的十六進位檢視會移到這個物件（請參閱 [AOBMaker Integration](AOBMaker-Integration-zh-TW)）。

## 找不到的東西

這個面板**刻意只處理**由起點物件往外指的關係：

- **沒有反向參照**：它**不會**找出所有指向起點物件的物件。要查這個，請用 [Live-Walker](Live-Walker-zh-TW) 的 **Find Refs**。
- **不屬於它的一律不算**：Weak / Soft / Lazy 指標只有在指向已載入的物件時才會跟著走，而且和其他指標一樣，必須通過歸屬檢查。
- **不會任意走訪**：它**不會**走進不屬於起點物件的欄位（例如 Pawn 的 Target 欄位指向另一個 Actor）。這種情況請在 [Live-Walker](Live-Walker-zh-TW) 手動往下點。
- **需要起點**：這個面板必須有一個物件位址才能開始，沒辦法列出遊戲中的所有物件。請先用 [Instances](Instances-zh-TW) 或 [Value-Search](Value-Search-zh-TW) 找到起點。
- **目標偵測是推測**：🎯 **Detect target** 是依欄位名稱的關鍵字和結構規則打分數，可能選錯 Actor（例如某個 NPC 和真正的目標有相同的關鍵字）。偵測失敗時，請改用 [Instances](Instances-zh-TW)（搜尋類別名稱）或在 [Live-Walker](Live-Walker-zh-TW) 手動瀏覽。

## 範例：有 AttributeSet 的 GAS Actor

假設有一個敵人 Actor `BP_Enemy_C_0`，位址是 `0x7FF6AA000000`：

1. 輸入位址並按 **Load**
2. 會看到這些列：
   - **Self:** `BP_Enemy_C_0` @ `0x7FF6AA000000`
   - **Class:** `BP_Enemy_C` @ `0x7FF6BB000000`
   - **Outer:** `PersistentLevel`（或所在的關卡）
   - **Owned Component:** 生命值元件 @ `0x7FF6CC000000`
   - **AbilitySystem (ASC):** `AbilitySystem` @ `0x7FF6DD000000`（欄位位移 0x2A8）
   - **AttributeSet:** `HealthAttributeSet` @ `0x7FF6EE000000`（屬於 ASC）

3. 按 AttributeSet 那一列的 **Live** 按鈕 → [Live-Walker](Live-Walker-zh-TW) 會開啟並顯示它的欄位（MaxHealth、CurrentHealth 等）
4. 按 AbilitySystem 那一列的 **⚙** 按鈕 → [Live-Walker](Live-Walker-zh-TW) 會找出從 GameEngine 到這個 ASC 的路徑

## 限制與特殊情況

- **不是存在中的物件**：位址如果不是一個存在中（已配置）的 UObject，狀態列會顯示「No related objects found (is the address a live UObject?).」。
- **Outer 鏈損壞**：某個物件的 Outer 指標無效或指向已釋放的記憶體時，走訪可能會提早停止。
- **沒有使用 GAS**：不使用 GAS 的遊戲不會出現 AbilitySystem / AttributeSet 列（走訪時會略過）。
- **層數太深（最多 3 層）**：遊戲把元件放在超過 3 層深的地方時，就找不到。
- **走訪上限**：最多 128 列、128 個屬於起點物件的子物件、8 秒的時間，以及追蹤 20 萬個指標；碰到任何一個上限，狀態列都會說明。

## 另請參閱

- [Live-Walker](Live-Walker-zh-TW)：逐一查看欄位、往下追蹤指標、找路徑，以及 **Find Refs**
- [Instances](Instances-zh-TW)：依類別找物件，並提供篩選與位址反查
- [Value-Search](Value-Search-zh-TW)：依數值搜尋，支援群組模式與容器深層掃描
- [Object-Tree](Object-Tree-zh-TW)：瀏覽完整的類別與物件階層
