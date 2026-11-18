🌐 [English](SPC-Query) · **繁體中文** · [日本語](SPC-Query-ja-JP)

# SPC Query

> ⚗ **實驗性分頁**（預設關閉）。需要先擷取[快照](Snapshot-zh-TW)。要顯示這個分頁，請勾選 [System](System-zh-TW#實驗性功能) 分頁最下方那個淡色的核取方塊；它的工具提示是 **Enable advanced experimental features**。開啟過這個分頁之後，實驗性功能會一直保持開啟，直到 UI 重新啟動為止。

**SPC Query** 分頁用來找出數值在**一連串快照中依照特定走勢鏈變化**的欄位（Single 模式）或物件（Group 模式），**不需要知道型別，也不需要知道數值**。選兩份以上的快照，設定每一份和前一份相比應該怎麼變（**Increased / Decreased / Unchanged / Changed**），然後執行。

> 這就是 Cheat Engine 的 **「Unknown Initial Value」加上 Increased/Decreased** 掃描，只是擴展成可以跨越**已儲存的快照和遊戲重啟**。[Snapshot](Snapshot-zh-TW) 的 Diff 只比較兩份快照；SPC 則在 *N* 份快照之間串起比較條件，而且 **Join** 模式可以跨不同次的遊玩追蹤同一個欄位。

**Mode:** 切換鈕（**Single field / Group (Multiple Values)**）用來切換模式（和 Snapshot 的 Diff/Group、Value Search 的 Single/Group 切換方式一樣）。

---

## Single 模式：單一欄位的數值變化

找出數值變化符合您設定的走勢鏈的所有欄位。

### 查詢設定

- **Join**：不同快照之間如何對應同一個欄位：
  - **Strict**：類別、正規化後的路徑和位移都相同（誤判最少）。
  - **Loose**：類別、Outer 鏈和名稱相同（可以跨不同次的遊玩，找回部分動態產生的物件）。因為它只看名稱，所以分不出同一個類別裡兩個同名的屬性（子類別可以宣告一個父類別已經用過的名稱）；**Strict** 和 **In-session** 分得出來。
  - **In-session**：只限同一次遊戲執行（完全精確）。

  在您自己選擇之前，Join 會依勾選的快照自動決定：全部來自同一次遊戲執行時用 **In-session**，否則用 **Strict**。
- **Class / Field**：在查詢執行前先縮小候選範圍。
- **Rounding**：數值篩選的邊界有小數、而欄位是**整數**時的處理方式：**Round**（預設）、**Trunc** 或 **Ceil**。浮點數欄位直接使用原值。

### 快照序列

勾選要納入的快照。在 [Snapshot](Snapshot-zh-TW) 分頁的清單中標有 **⚠** 的快照，不會出現在這裡。**勾選的快照中最舊的那一份是基準**（它的比較條件會被忽略）；之後每一份快照的條件，都是和**前一份勾選的快照**比較。欄位有 **Use · Label · Captured (UTC) · Session · Compare**（比較條件：**Any / Unchanged / Changed / Increased / Decreased**）**· Value filter · Matches**。除了走勢之外，每一列還可以加上選用的絕對**數值篩選**（**Exact**、**Between**、**≥** 或 **≤**，搭配 `lo` / `hi` 邊界）；**Matches** 欄會預覽這個篩選實際換算成的整數 / 浮點數範圍（例如 `→ int 12~13 · float 11.5~13.2`）。

設定好後按 **Run SPC**（**Refresh** 重新載入快照清單）。只勾選兩份快照時會出現警告：單一走勢符合的範圍很廣，常常會碰到結果上限（50,000 列），加入第三份快照才能有效縮小範圍。

> 找到的結果上的各個按鈕，用的都是**勾選的快照中最新那一份**的即時位址，也就是現在的位址：**Addr** 會複製位址給 Cheat Engine，方便直接鎖定數值；**Live** 則在 Live Walker 開啟它；**HEX** / **+CE** 會把它送到 Cheat Engine。只有最新那一份快照是在目前這次遊戲執行中擷取的，這些按鈕才能用；之前執行時的位址已經失效。

### 結果

可以用 **Class / Field / Object / Filter all** 篩選（空格代表 AND；**Filter all** 會記住曾經找到結果的關鍵字），也可以用 **First / Last** 數值範圍篩選（**Apply range** / **Reset**）。編輯這些欄位時，結果清單會保持在原本的位置：編輯後列出的列如果沒有變，清單就不會移動；選取的列也會保持選取，並留在畫面上。欄位有 **Class · Object · Field · Type · Value sequence**。每一列都有 **Live**（在 [Live Walker](Live-Walker-zh-TW) 開啟）、**Addr**（複製欄位的位址）、**HEX**、**+CE**、**🌍**（Locate in GWorld）和 **⚙**（Locate in GameEngine）。

**HEX** 會在 Cheat Engine 的十六進位檢視中顯示這個欄位；**+CE** 會把它以已設定型別的記錄加進 Cheat Engine 的位址清單。這兩個按鈕都需要 [AOBMaker](AOBMaker-Integration-zh-TW) 的 Cheat Engine 外掛，沒有外掛時會禁用。陣列元素的那一列（**Field** 裡有 `[N]`）會被拒絕，因為快照只記下了它所屬物件的位址，狀態列會說明這一點。也因為這樣，在這種列上按 **Addr**，複製的是所屬物件的位址，不是元素的位址。

### Noise picker

結果下方可以展開的 **Noise picker — top classes in this result**，列出在結果中佔最多列的類別（**Hide · Class · Hits · Sample fields**）。勾選雜訊類別後按 **Apply & re-run**，就會把它們加進這個遊戲的排除清單，並重新執行查詢；**Reset ticks** 清除勾選。**Active denylist for this game** 以按鈕顯示被隱藏的類別，按一下就會移除，也可以按 **Clear all** 全部清除。這份排除清單只用在 SPC Query；[Snapshot](Snapshot-zh-TW) 的 Diff 和 [Class Pivot](Class-Pivot-zh-TW) 各有自己的清單。

---

## Group 模式：含有多組數值變化的物件

找出**在不同位移上同時含有 2～4 個欄位，而且*每個*欄位都依照各自的走勢鏈變化**的物件。例如在 `[滿血, 受傷, 回復]` 三份快照中：**目前 HP** 是 `· → ↓ → ↑`，而**最大 HP** 是 `· → = → =`。

- **Join**、**Class / Field**、**Rounding** 和 **Refresh** 的用法和 Single 模式相同。
- **Values (width scope per value):**：**+ value / − value** 新增或移除數值（2～4 個）；每個數值有自己的寬度範圍（`NumericNoByte` / `NumericAll`）。
- **Editing:**：選擇下方的快照表格目前在編輯**哪一個數值的走勢鏈**。選好數值後，在每一列快照上設定它的 **Compare** 和 **Value filter**；每個數值都重複一次。
- 和 Single 模式一樣勾選快照，至少要兩份。
- 按 **Find group** 執行（**Clear** 重設）；結果是**所有**數值的走勢鏈**同時成立**的物件。

結果是主從式的：每個符合的物件一列（**Class · Object · Matched values**），展開後可以看到每個數值符合的欄位、它的 **Pattern**（走勢鏈）、位移、型別和數值。**Matched values** 每個數值只顯示一個符合的欄位當作例子；`(+N)` 表示這個物件上還有 N 個欄位也符合。物件那一列有 **Live**，展開後的明細列有 **Addr · HEX · +CE · 🌍 · ⚙**。和 Single 模式一樣，勾選的快照中最新那一份必須來自目前這次遊戲執行；符合的是陣列元素時，處理方式也和 Single 模式相同：**HEX** / **+CE** 會拒絕，**Addr** 複製的是所屬物件的位址。

---

## SPC 與 Snapshot Diff / Group 的比較

| | [Snapshot](Snapshot-zh-TW) Diff / Group | SPC Query |
|--|--|--|
| **比較幾份快照** | 剛好 2 份（Diff），或 1～2 份（Group Mode B） | **N** 份（整串勾選的快照） |
| **檢查什麼** | 數值的確切變化 / 絕對數值 | 每個欄位的**走勢鏈**（Increased/Decreased/Unchanged/Changed） |
| **跨不同次遊玩** | 只限同一次執行 | **Join** = Strict / Loose / In-session（可以跨越重啟） |
| **最適合** | 「這兩份之間什麼變了？」 | 「整段遊玩中，哪個欄位先減少再增加？」 |

## 相關頁面

- [Snapshot](Snapshot-zh-TW)：擷取 SPC 要查詢的快照；它的 Diff 就是只有兩份快照的情況。
- [Class Pivot](Class-Pivot-zh-TW)：在多份快照之間依類別樞紐整理欄位，看出能力值的配置。
- [Value Search](Value-Search-zh-TW)：在即時記憶體上做「Unknown Initial Value」的對應功能（不需要快照）。
- [Live Walker](Live-Walker-zh-TW)：**Live** / **🌍** / **⚙** 跳過去的地方（使用最新快照的即時位址）。
