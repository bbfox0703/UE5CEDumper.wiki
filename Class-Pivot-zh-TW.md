🌐 [English](Class-Pivot) · **繁體中文** · [日本語](Class-Pivot-ja-JP)

# Class Pivot

> ⚗ **實驗性分頁**（預設關閉）。使用已擷取的[快照](Snapshot-zh-TW)（或執行中的 DataTable）。要顯示這個分頁，請勾選 [System](System-zh-TW#實驗性功能) 分頁最下方那個淡色的核取方塊；它的工具提示是 **Enable advanced experimental features**。開啟過這個分頁之後，實驗性功能會一直保持開啟，直到 UI 重新啟動為止。

**Class Pivot** 分頁是遊戲資料的**樞紐分析表**，用法類似試算表。它把**某個類別的所有實例依某個鍵分組**（鍵可以是 `ItemID` 這類欄位的值，或是物件本身的身分），再**把每一組的數值欄位列出來**。這樣一眼就能看到依 `ItemID` 排列的所有道具和各自的數量，或依隊伍排列的所有敵人和各自的能力值。

同一組裡如果數值不一致，會顯示成**衝突**的形式 `⟨N: v1, v2, +M⟩`。快照只擷取數值，所以鍵都是整數或列舉型別的 ID。

---

## 不知道要分析哪個類別？先用 Discover

**🔍 Suggest targets — find what changed** 面板是自動找目標的入口：

1. 在您想找出的遊戲動作（花錢、受到傷害…）前後擷取 **2～4 份快照**，並在清單中勾選（**由舊到新 = Before … After**）。
2. 按 **🔍 Discover**，它會替有**變動**的 **（類別, 屬性）** 排名，依據是看起來多像遊戲狀態（有名稱的欄位、明確的變化、雜訊少）。
3. 選一列後按 **Use → (pivot this)**，就會載入到下方的樞紐分析（結構陣列的目標會改用 **Snapshot Array** 來源載入）。不用自己猜類別和鍵。

Discover 結果的欄位：**Class · Property · Changed · Δ · Category · Shape · Sample (oldest → newest) · Score**。一個類別可能有兩個同名的屬性（子類別可以宣告一個父類別已經用過的名稱）；Discover 會把它們分開，並和欄位清單一樣，在名稱後面標上位移（`Name@+0x…`）。

在 [Snapshot](Snapshot-zh-TW) 分頁的清單中標有 **⚠** 的快照，不會出現在這裡，也不會出現在下面的 **Pivot target** 區塊裡。

> **ⓘ How it works & limits（運作方式與限制）：**
> - 在動作前後擷取 2～4 份快照（Before … After）。
> - 用 **3～4 份**才能分辨一次性的變化和每一格畫面都在變的雜訊（旋轉、計時器、位置）；只有 2 份的話，兩者看起來都只是「有變」。
> - 只會出現有**變動**的欄位：幾次擷取之間都沒變的值不會顯示。
> - 跨越遊戲重啟時，只有以**固定身分**重新出現的物件（GameInstance / PlayerState / Pawn / 元件 / GAS）能可靠地對應起來；隨機產生的 Actor 可能對不上。
> - 掃描範圍是快照中擷取的數值欄位，以快照資料庫查詢的方式執行；擷取量大時可能要好幾秒（可以取消）。

---

## Pivot target：Source · Snapshot · Class

**⚙ Pivot target** 區塊（可以收合）用來選擇要分析的資料。先選 **Source**：

| Source | 分析什麼 | 鍵 |
|--------|----------|----|
| **Snapshot** | 快照中某個類別的所有實例。 | **鍵欄位**的值，或物件的**身分**（見 Group by）。 |
| **Snapshot Array** | 快照中的某個**結構陣列**（例如 `Cargo`，在 **Array field:** 選擇），依陣列元素內的鍵值分組。 | **Key = 元素內的鍵值**，不受順序和遊戲重啟影響。 |
| **DataTable** | 遊戲中執行中的 **DataTable**（用 **🔄 Find DataTables** 列出；需要連線到遊戲）。 | **Key = RowName**，不需要任何設定，也不用先找目標。 |

DataTable 的數值是即時讀取的，所以列舉欄位（包括 `TEnumAsByte`）會顯示列舉值的名稱。

使用 Snapshot 類的來源時，選擇 **Snapshot**，再篩選 **Class** 清單（輸入文字篩選後再選；空格代表 AND，欄位會記住曾經找到類別的關鍵字）。然後按 **Run Pivot**。想查看實際的物件時，選一組後按 **Open in Live Walker**；按 **Copy Address** 把該組的代表實例交給 Cheat Engine；按 **HEX** 在 Cheat Engine 的十六進位檢視中顯示它；或用 **🌍** / **⚙** 在 GWorld / GameEngine 中定位它。來源是 DataTable 時，這些按鈕用的位址是選取的那一列的資料。只有分析結果來自目前這次遊戲執行，這些按鈕才能用；之前執行時的位址已經失效。**HEX** 另外需要 [AOBMaker](AOBMaker-Integration-zh-TW) 的 Cheat Engine 外掛，沒有外掛時這個按鈕會停用。

### Group by（分組方式）

一般的 **Snapshot** 來源可以用 **Group by** 選擇怎麼分組（**Snapshot Array** 和 **DataTable** 沒有 Group by，分別固定依元素內的鍵值和 RowName 分組）：

- **Identity (object path)**：把名稱只差在產生編號的同類物件（`BP_Enemy_C_0` / `_1` / …）歸成一組。適合「這個類別的所有實例」。
- **Field**：依 **Key field:** 的值分組（程式會依型別、名稱和不重複值的數量自動建議最適合的鍵欄位）。物件路徑都一樣的**暫時性物件**（例如 `//Engine/Transient/Item`）要用這個方式：用 Identity 會全部併成一組，改用 `ItemID` 這類欄位當鍵，才能分開。

### 從其他分頁送過來：Pivot this property…

在 [Live Walker](Live-Walker-zh-TW)、[Properties](Properties-zh-TW) 或 [Interesting Properties](Interesting-Funcs-and-Props-zh-TW) 的欄位上按右鍵，會有 **Pivot this property…**；在 [Value Search](Value-Search-zh-TW) 則是每一列上的 **📊 Pivot** 按鈕。它會切換到這個分頁，改用 **Snapshot** 來源，在最新的快照中選好那個類別，並把欄位勾成數值欄位；接著按 **Run Pivot** 即可。如果欄位屬於某個結構陣列，會提示您改用 **Snapshot Array** 來源。

---

## 欄位選擇

勾選需要的欄位：

- **Key**：把這個欄位加進分組的**鍵**。鍵由 **Key field** 加上所有勾選的欄位組成，所以多勾一個就是**複合鍵**，例如 `(Team · Slot)` 會依兩者的組合分組（**僅限 Field 模式**）。
- **Value**：把這個欄位的值依組列出（也就是分析結果的欄位）。

清單也會顯示每個欄位的 **Type · Distinct · Instances · Key score**。**Key score** 提示哪個欄位適合當鍵（不重複值多、看起來像 ID 的欄位分數最高）。

如果一個類別有兩個同名的屬性（子類別可以宣告一個父類別已經用過的名稱），清單會分別列出每一個，並標上位移，例如 `Health@+0x2A8` 和 `Health@+0x3C0`。從其他分頁用 **Pivot this property…** 轉過來時，會勾選您選的那一個。

## 結果

每一組一列，欄位有 **Count · Key · Projected values**，另有 **filter results…** 篩選欄位（空格代表 AND，會記住關鍵字）。輸入關鍵字時，清單會保持在原本的位置：編輯後列出的列如果沒有變，清單就不會移動；選取的列也會保持選取，並留在畫面上。如果同一組的成員在某個欄位上數值不一致，會顯示成衝突的形式 `⟨N: v1, v2, +M⟩`。這本身就是線索：在組內固定、但各組之間不同的欄位，很可能就是該組的身分或能力值。

## Hidden classes（僅限 Pivot）

在類別清單上按右鍵，選 **Hide selected class from picker**，就能把類別從清單中隱藏，讓清單更精簡。被隱藏的類別會以可移除的標籤顯示在 **Hidden classes (Pivot only):** 底下，按 **Clear all** 可以全部恢復。這份排除清單只用在 Pivot 分頁；Snapshot 的 Diff 和 SPC Query 各有自己的清單。

---

## 相關頁面

- [Snapshot](Snapshot-zh-TW)：擷取 Class Pivot（和 Discover）要用的快照。
- [SPC Query](SPC-Query-zh-TW)：從*走勢鏈*的角度看同一批快照（逐欄位，跨 N 份快照）。
- [Detect Stats](Detect-Stats-zh-TW)：比較快、但比較不精確的「哪個欄位是 HP/MP/金錢」推測工具。
- [Live Walker](Live-Walker-zh-TW)：**Open in Live Walker** / **🌍** / **⚙** 跳過去的地方。
