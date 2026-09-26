🌐 [English](Interesting-Funcs-and-Props) · **繁體中文** · [日本語](Interesting-Funcs-and-Props-ja-JP)

# Interesting Funcs and Props

遊戲裡的 UFunction 和 UPROPERTY 欄位動輒好幾千個，不必一個一個看。**Interesting Funcs** 和 **Interesting Props** 兩個分頁會用關鍵字評分和結構上的經驗規則，把值得注意的挑出來。製作 Cheat Engine 表格的人可以直接從候選清單下手，例如傳送、傷害、金錢相關的函式，或藏在不尋常位置的 HP、金幣、能力值屬性。

## Interesting Funcs 分頁

### 概述

**Interesting Funcs** 面板會掃描所有已載入 UClass 的 UFunction，依下列幾點替每個函式打分數：函式名稱和類別名稱裡的關鍵字（例如「Teleport」、「GiveMoney」、「Kill」）、反射旗標（BlueprintCallable、BlueprintEvent 等），以及類別名稱的加分，再依總分由高到低排列。分數**低於**門檻 5 的函式預設會隱藏；勾選 **Show All (incl. low-score)** 就會全部顯示。

### 操作流程

1. 按 **Load** 掃描所有 UFunction（物件超過 100 萬個的大型遊戲約需 2～10 秒）。評分是在 UI 端進行的。狀態列會顯示 `N functions from M of T classes (K above threshold 5, scanned N objects)`。清單最多 100,000 個函式，達到上限時狀態列會註明。
2. 用下列方式篩選結果：
   - **Game Only**：略過 /Script/Engine 和其他引擎套件（一般遊戲的結果會少約 5 倍）。下次按 **Load** 時才生效。
   - **Filter** 欄位：比對函式名稱或類別名稱，不分大小寫（例如「Money」會同時找到 AddMoney 和 PlayerInventory::AddMoney）。用空格分開多個關鍵字時，必須全部符合（AND）。欄位會記住曾經找到結果的關鍵字。
   - **Category** 下拉式選單：All / Stats / Inventory / Movement / Combat / Utility / Gameplay / Other（分類依每個函式得分最高的那一組關鍵字決定）。
   - **Show All (incl. low-score)**：連低於門檻的函式也顯示。適合在確定某個函式存在、只是分數不高時使用。
   - **Gameplay Actions**：選用的額外關鍵字組，涵蓋角色操作、和場景互動、商店相關的動詞（Dash / Dodge / Roll / Climb / Interact / Use / Open / Buy / Sell / Shop / Vendor / Trade 等），讓 `OpenShop()`、`Dash()` 這類普通的函式也能超過門檻。它會直接對已載入的清單重新評分，不必重新載入。雜訊會比較多，這是刻意的設計。
   - **BP/Exec only**：只顯示帶有 BlueprintCallable 或 Exec 旗標的函式（遊戲操作的進入點幾乎都是這兩種之一），可以藏掉原生的 getter 和引擎內部的函式。只影響顯示。
   - **Class filter**：按下去會開啟類別選擇面板，勾選雜訊類別（UI 小工具、系統元件）就能隱藏；**Auto-detect** 會自動勾選明顯的引擎 / 系統雜訊。
3. 選取一列或多列（Ctrl / Shift+點選），可以批次產生 Cheat Table，或逐一查看個別函式。

### 主要控制項

| 控制項 | 用途 |
|---------|---------|
| **Game Only** | 排除引擎套件（/Script/Engine、/Script/CoreUObject 等）。要重新 **Load** 才會套用。 |
| **Filter** | 函式或類別名稱，不分大小寫；空格代表 AND。 |
| **Category** | All、Stats、Inventory、Movement、Combat、Utility、Gameplay、Other。 |
| **Show All (incl. low-score)** | 不管分數門檻（5），顯示所有函式。 |
| **Gameplay Actions** | 把遊戲動作的關鍵字組加入評分（直接重新評分）。 |
| **BP/Exec only** | 只顯示 BlueprintCallable 或 Exec 函式。 |
| **Clear** | 把 Filter、Category、Show All 和 BP/Exec only 恢復成預設值（Gameplay Actions 屬於評分模式，不會被重設）。 |
| **Class filter** | 開啟類別選擇面板，勾選的類別會被隱藏。 |

**Game Only** 和 **Show All** 在重新開啟程式後仍會保留。

### 結果欄位

- **Score**：排名用的分數；滑鼠移上去會顯示計算明細（關鍵字命中數、類別加分、旗標加分）。
- **Cat**：分類名稱和顏色。
- **Class**：擁有這個函式的 UClass 名稱。
- **Function**：UFunction 名稱。
- **Flags**：簡寫的反射旗標：BC（BlueprintCallable）、BE（BlueprintEvent）、BP（BlueprintPure）、Const、Exec、Native、Event、Static。
- **Params**：參數數量和總大小，例如 `2 (16B)`。
- **Uses**：這個函式讀寫哪些類別欄位（由 **⤋ Props** 批次填入，例如「2 · Health, Mana」或「0」）。`n/a` 表示這個函式無法分析；` ⚠ partial` 表示分析提早停止、結果不完整。

### 每一列的按鈕

| 按鈕 | 作用 |
|--------|--------|
| **inst** | 在 [Instances](Instances-zh-TW) 分頁開啟這個函式所屬的類別（自動填入類別名稱並執行搜尋）。 |
| **Props** | 列出這個函式讀寫的屬性（對話框）。Blueprint 函式是從位元組碼分析的；原生 C++ 函式則是從機器碼用經驗規則推測（會多出 **Conf** 欄表示可信度，這種結果請先在 CE 確認）。**Class fields only**（預設勾選）會隱藏函式自己的區域變數。 |
| **Live** | 在 Live Walker 開啟。沒有存在中（非 CDO）的實例時，改開 Class Struct；會自動展開 Functions 區塊並選取這一列。 |
| **🌍** | Locate in GWorld：找出這個函式所屬類別的一個存在中實例，顯示從 GWorld 到它的指標路徑（停在指向它的那個上層物件）。 |
| **⚙** | Locate in GameEngine：找出這個函式所屬類別的一個存在中實例，顯示從執行中的 UGameEngine 到它的指標路徑。可以找到 GWorld 找不到的引擎層物件；大部分世界中的 Actor 請用 🌍。 |
| **AA(B)** | Copy AA Script (Baked)：開啟這個函式的 Baked Invoke 對話框。產生的指令碼需要 CE 表格裡有 `ue5_invoke_helper.lua`（用 **Tools → Inject Helper into Current CE Table** 加入，或用 **Tools → Export CE Helper Lua File...** 存檔後自行加入）。 |
| **Name** | 把函式名稱（不含類別前綴）複製到剪貼簿，可以直接貼進 CE 指令碼。 |

### 批次操作

- **⤋ Props**：替選取的列（沒有選取時是目前顯示的所有列）填入 Uses 欄，不必一列一列開對話框就能看到欄位參照。速度快，每次只分析一個函式；超過 100 列時會先跳出確認。會顯示進度，可以用 **✕ Cancel** 取消。結果在切換篩選後仍然保留（再執行一次時會略過已完成的列，partial 的除外）。
- **📦 Generate CT**：替每一列選取的函式產生 baked-invoke 項目（請先用 Ctrl / Shift+點選多選），依分類整理成一個 .CT 檔並存檔。有參數的函式，輔助程式會把 PARAMS 緩衝區全部填 0；啟用前請先在 Cheat Engine 裡修改寫在指令碼中的 PARAMS 表格。每一列都必須有有效的類別和函式名稱。

### 狀態與提示

- **進度列**：Load 期間顯示；狀態列會顯示「Loading all UFunctions (this can take 2-10s on large games)...」。
- **狀態文字**：最後的數量、有貢獻的類別數 / 掃描的類別數、超過門檻的列數，以及掃描的物件數。**Gameplay Actions** 重新評分時會一起更新。
- **類別篩選提示**：`N hidden by class filter`（方便分辨表格是空的，是因為之前的篩選，還是真的沒找到）。
- **AOBMaker 提示**：Cheat Engine 的 AOBMaker 外掛連不上時出現。會先說明原因（例如「AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded」），後面接著「— AA Script export will fall back to clipboard」。AA(B) 仍然可以用，只是改成複製到剪貼簿。

---

## Interesting Props 分頁

### 概述

**Interesting Props** 面板以關鍵字為主來找值得注意的屬性：它會用一份種子關鍵字清單（HP、Damage、Gold、Speed 等）做一次批次搜尋，再依關鍵字命中和結構上的經驗規則打分數、去除重複，依分數排列。最有特色的是 **⚠ Unusual** 標記：擁有這個屬性的類別如果不在一般的 Character / Pawn / PlayerState 體系裡，而是在 LocalPlayer、HUD、GameViewportClient、CheatManager，就會被標出來。這些地方製作 CE 表格的人容易漏看，卻常常藏著修改目標。

### 操作流程

1. 按 **Load**，執行種子關鍵字搜尋並評分。狀態文字會依序顯示搜尋階段、評分階段（「Scoring + dedup (N raw hits across M classes)...」），最後顯示例如「523 unique properties (threshold 4+: 108, ⚠ unusual: 12)」。每個關鍵字最多傳回 200 列；有關鍵字達到上限時，狀態列會列出是哪些。
2. 用下列方式篩選結果：
   - **Game Only**：略過引擎套件（建議開啟，遊戲自己的屬性才是修改目標）。下次按 **Load** 時才生效。
   - **Filter** 欄位：比對屬性名稱或類別名稱，不分大小寫；空格代表 AND；會記住曾經找到結果的關鍵字。
   - **Category** 下拉式選單：All / Stats / Combat / Resources / Movement / Utility / Timing / Other。
   - **⚠ Unusual Only**：只顯示所屬類別在「不尋常位置」清單中的屬性（LocalPlayer / GameViewportClient / HUD / CheatManager）。這是它和一般 Property Search 最大的不同：能挖出藏起來的好東西。
   - **Show All (incl. low-score)**：連低於門檻的屬性也顯示（門檻是 4）。
   - **Class filter**：隱藏雜訊類別。
3. 選取多列（Ctrl / Shift+點選），可以批次找出參照它們的函式，或產生以凍結數值為主的 Cheat Table。

### 主要控制項

| 控制項 | 用途 |
|---------|---------|
| **Game Only** | 排除引擎套件。建議開啟。要重新 **Load** 才會套用。 |
| **Filter** | 屬性或類別名稱，不分大小寫；空格代表 AND。 |
| **Category** | All、Stats、Combat、Resources、Movement、Utility、Timing、Other。 |
| **⚠ Unusual Only** | *只*顯示位在不尋常位置的屬性（LocalPlayer、HUD、GameViewportClient、CheatManager）。 |
| **Show All (incl. low-score)** | 不管分數門檻（4），顯示所有屬性。 |
| **Clear** | 把 Filter、Category、Unusual Only 和 Show All 恢復成預設值。 |
| **Class filter** | 開啟類別選擇面板，勾選的類別會被隱藏。 |

**Game Only**、**⚠ Unusual Only** 和 **Show All** 在重新開啟程式後仍會保留。

### 結果欄位

- **Score**：排名用的分數；滑鼠移上去會顯示計算明細。
- **Cat**：分類名稱和顏色。
- **⚠ Location**：屬性位在不尋常位置時顯示 **⚠ Unusual**。可排序；滑鼠移上去會顯示分數明細。
- **Class**：擁有這個屬性的類別名稱。
- **Property**：UPROPERTY 名稱。
- **Type**：UE 型別（BoolProperty、IntProperty、`StructProperty (GameplayAttributeData)` 等）。
- **Offset**：在類別實例中的十六進位位移。
- **Funcs**：參照這個屬性的函式（由 **⤋ Funcs** 批次填入，例如「2 · AddHealth, TakeDamage」；`N+` 表示碰到上限，` ⚠ partial` 表示時間用完）。

### 每一列的按鈕

| 按鈕 | 作用 |
|--------|--------|
| **inst** | 在 [Instances](Instances-zh-TW) 分頁開啟這個屬性所屬的類別（自動填入類別名稱並執行搜尋）。 |
| **Find Funcs** | 列出讀寫這個屬性的 Blueprint / 指令碼 UFunction（靜態分析位元組碼做交叉參照，原生 C++ 程式碼不在範圍內）。開啟的對話框和 [Properties](Properties-zh-TW) 分頁相同。很花時間（每一列都要把整個遊戲的位元組碼掃過一遍）。 |
| **Live** | 在 Live Walker 開啟這個屬性所屬的類別（會找存在中的實例）；沒有存在中的實例時，改開 Class Struct。 |
| **Name** | 把屬性名稱複製到剪貼簿。 |
| **🌍** | Locate in GWorld：找出這個屬性所屬類別的一個存在中實例，顯示從 GWorld 到它的指標路徑（停在指向它的那個上層物件）。 |
| **⚙** | Locate in GameEngine：找出這個屬性所屬類別的一個存在中實例，顯示從執行中的 UGameEngine 到它的指標路徑。可以找到引擎層的物件；大部分世界中的 Actor 請用 🌍。 |

### 右鍵選單

- **Find functions using this field**：和每一列的 **Find Funcs** 按鈕相同。
- **Pivot this property…**（實驗性）：把這個欄位送到 [Class Pivot](Class-Pivot-zh-TW) 分頁，當作**投影值**，在擁有它的類別的所有實例之間比較（Class Pivot 是依物件本身或另外選的鍵欄位分組，不是依這個欄位）。只有實驗性的 Class Pivot 分頁可以使用時才會出現。

### 批次操作

- **⤋ Funcs**：找出參照選取列（沒有選取時是目前顯示的所有列）的函式。每一列都要把整個遊戲的位元組碼掃過一遍（每列幾百毫秒），所以超過 25 列時會先跳出確認。結果直接填進 Funcs 欄，可以用 **✕ Cancel** 取消；切換篩選後仍然保留。
- **📦 Generate CT**：替每一列選取的屬性產生凍結數值的項目（請先用 Ctrl / Shift+點選多選），依分類整理成一個 .CT 檔並存檔。只包含可以凍結的型別（數值、列舉、bool）；結構、陣列、字串和其他非單純數值的列會被略過，和其他 bool 擠在同一個位元組、又無法確定位元的 bool 也會略過，狀態列會說明略過了幾列。每個項目都使用 `ue5_freeze_helper.lua`：請用 **Tools → Inject Freeze Helper into Current CE Table** 把它加進表格，並在啟用前於 CE 修改 `CFG.value`。

### 狀態與提示

- **進度列**：Load 期間顯示。
- **狀態文字**：去除重複後的屬性數量、超過門檻的數量，以及位在不尋常位置的數量（例如「523 unique properties (threshold 4+: 108, ⚠ unusual: 12)」）；有關鍵字達到上限時也會附上說明。
- **類別篩選提示**：`N hidden by class filter`。

---

## 分數與評分方式

兩個面板都是在 UI 端、依內建的固定表格評分。關鍵字是以名稱中的完整單字比對的（例如 `MaxHP` 會拆成 `Max` 和 `HP`），所以像「HP」這種短關鍵字，不會因為剛好出現在別的單字裡就被算進去。評分項目：

- **關鍵字命中**：和每個分類的精選關鍵字清單比對（例如「Teleport」、「Health」、「Gold」）。命中越多，分數越高。Funcs 會同時比對函式名稱*和*類別名稱；Props 比對屬性名稱。
- **類別加分**：擁有者的類別名稱也會計分（例如 Character、PlayerController、PlayerState、GameMode 會加分；動畫、音效、粒子類別會扣分）。每個函式或屬性只加一次，不會依關鍵字重複計算。
- **旗標加分**（只有 Funcs）：BlueprintCallable +2、BlueprintEvent +1、參數最多一個的 pure / const getter +1、參數區塊超過 64 位元組 −1。
- **結構加分**（只有 Props）：GAS 的 `GameplayAttributeData` 欄位會大幅加分（光靠這一項就能超過門檻）；時間相關的結構會歸到 Timing；SaveGame / BlueprintVisible 欄位小幅加分；只在編輯器使用的欄位扣分；數值類關鍵字如果出現在容器或指標型別上，會稍微扣分。
- **成對數值加分**（只有 Props）：同一個類別裡構成「目前值 / 最大值」一組的欄位（Health + MaxHealth），每個各加 2 分。
- **不尋常位置加分**（只有 Props）：位在 LocalPlayer / HUD / GameViewportClient / CheatManager 的屬性會加分，並標上 ⚠ 標記。

門檻：Funcs 是 5，Props 是 4。要看全部，請勾選 **Show All**。

---

## 與其他分頁的串接

| 操作 | 前往 | 自動帶入 |
|--------|-------------|-----------|
| **inst** 按鈕 | [Instances](Instances-zh-TW) 分頁 | 類別名稱，並執行搜尋 |
| **Live** 按鈕 | Live Walker 或 Class Struct | 類別的實例或定義；Funcs 會展開 Functions 區塊並選取該列 |
| **🌍** 按鈕 | Live Walker | 從 GWorld 到某個存在中實例的指標路徑（停在上層物件） |
| **⚙** 按鈕 | Live Walker | 從 GameEngine 到某個存在中實例的指標路徑 |
| **Props**（Funcs）/ **Find Funcs**（Props） | 對話框 | 欄位交叉參照的結果（不會切換分頁） |
| **📦 Generate CT** | 存檔對話框 | 產生的 .CT 檔（baked-invoke 或凍結格式） |
| **Pivot this property…**（Props，右鍵選單，實驗性） | [Class Pivot](Class-Pivot-zh-TW) 分頁 | 這個欄位，在它所屬類別的所有實例之間當作投影值比較（只有 Class Pivot 可以使用時才會出現） |

---

## 使用技巧與注意事項

- **關鍵字沒涵蓋到**：關鍵字清單是有限的（HP、Damage、Gold、Speed 等）。不在清單裡的屬性或函式，就算和遊戲很有關係，分數也不會高。解決方法：用 Filter 欄位、勾選 **Show All**、動作類的動詞可以開啟 **Gameplay Actions**，或到 [Properties](Properties-zh-TW) 分頁直接用名稱搜尋。
- **原生函式的 Props 分析**：Blueprint 函式是從位元組碼精確分析的；原生（C++）函式只能從機器碼用經驗規則推測，有些完全無法分析（顯示 `n/a`）。反方向的 **Find Funcs**（Props 分頁）則只找得到 Blueprint / 指令碼的呼叫端。
- **不尋常位置的篩選很好用**：追查修改目標時，勾選 **⚠ Unusual Only**，把開發者放在 LocalPlayer、GameViewportClient 或 HUD 裡的屬性挑出來。這些地方光看類別階層很容易漏掉。
- **批次 ⤋ Funcs 很慢**：每個屬性都要把整個遊戲的位元組碼掃過一遍（約幾百毫秒）。請先挑 5～10 列比較有把握的，花太久的話可以取消。
- **產生凍結指令碼時會略過複雜型別**：結構、陣列、字串和其他非單純數值的屬性不會放進 Cheat Table（狀態列會顯示略過幾列）。需要深入手動檢查時，請用 [Properties](Properties-zh-TW) 分頁或 Class Struct。

---

## 相關頁面

- [Live-Funcs](Live-Funcs-zh-TW)：**依行為**找函式的對應工具。實際做一次那個動作，看哪些函式被觸發，不必猜函式名稱。
- [Properties](Properties-zh-TW)：依名稱搜尋屬性，並提供 Freeze 和 Force field。
- [Live-Walker](Live-Walker-zh-TW)：在 GWorld 的物件結構中瀏覽和查看存在中的物件；用來深入這裡找到的函式或屬性。
- [Value-Search](Value-Search-zh-TW)：掃描反射屬性的數值（另可選用 Native-C 模式直接讀取原始位元組）。知道數值、不知道屬性名稱時，可以和 Interesting Props 互補。
- [Instances](Instances-zh-TW)：實例搜尋；每一列的 **inst** 按鈕會用它來填入類別名稱並搜尋存在中的物件。
- [Quick-Start](Quick-Start-zh-TW)：整體操作流程。
- [UE5CEDumper README](https://github.com/bbfox0703/UE5CEDumper#readme)：專案總覽與功能摘要。
