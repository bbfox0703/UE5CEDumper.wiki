🌐 [English](Snapshot) · **繁體中文** · [日本語](Snapshot-ja-JP)

# Snapshot

> ⚗ **實驗性分頁**（預設關閉）。要顯示這個分頁，請勾選 [System](System-zh-TW#實驗性功能) 分頁最下方那個淡色的核取方塊；它的工具提示是 **Enable advanced experimental features**。開啟過這個分頁之後，實驗性功能會一直保持開啟，直到 UI 重新啟動為止。

**Snapshot** 分頁會把**每一個（在範圍內的）物件的每一個數值型 `UPROPERTY`** 擷取下來，存成硬碟上的快照。之後可以**比對**兩份快照，看哪些值變了；也可以在一份快照中**群組比對**多個數值，也就是常見的「哪個物件*同時*含有這幾個數字？」，只是搜尋對象換成已擷取的資料，而不是即時的記憶體。快照也是 [SPC Query](SPC-Query-zh-TW) 和 [Class Pivot](Class-Pivot-zh-TW) 分頁的資料來源。

快照是所有數值的完整傾印，大型遊戲的快照可能**很大**；下面的擷取設定就是用來控制大小的。

---

## 擷取快照

**Capture snapshot** 面板（可以收合）有一列設定：

| 控制項 | 作用 |
|--------|------|
| **Scope** | 要包含哪些**寬度**的數值欄位：`NumericNoByte`（預設，略過 1 位元組的欄位）或 `NumericAll`（包含 Int8/UInt8，小數值會多到淹沒結果）。 |
| **Type** | 在 Scope *之上*再依型別家族縮小範圍：**All numeric**（預設）、**Integers only**（Int8/16/32/64 與無號版本，去掉浮點數），或 **Floats only**（Float/Double，去掉整數）。這是刻意捨棄資料的設計，要找回另一類，請重新擷取。浮點數大多是 HP/MP/座標；整數大多是數量、旗標、ID。 |
| **Game objects only** | *預設開啟。* 略過不屬於遊戲的物件（引擎或暫時性物件）。 |
| **Auto detect Engine/System noise** | *預設開啟。* 在**擷取當下**就略過純引擎 / 系統類別（UI 小工具、材質貼圖、音效、粒子 / Niagara、動畫實例、`/Script` 引擎套件），擷取更快，資料庫也更小。另有保護規則：Actor / Pawn / Character / ActorComponent / Controller / PlayerState 的類別一律保留，所以玩家 Pawn 的 X/Y/Z 和 HP/MP（放在元件或 GAS AttributeSet 裡）不會被丟掉。在擷取當下略過的類別**無法復原**（要找回某個類別，請關掉這個選項重新擷取）。它和擷取後才使用的 **Noise picker** 不同。 |
| **Native-C (raw)** | *選用，預設關閉。* 另外擷取每個物件的**非受控空隙**（不屬於 `UPROPERTY` 的原始位元組），存成 `<raw@0xNN>` 這種合成欄位；位元組內容用 Guess-What 推測法解讀，並轉成數值型別。這樣 SPC Query / Class Pivot 就能追蹤反射看不到的**原生**數值（HP/MP）。擷取比較慢，檔案也比較大；不同快照之間的原始欄位依位移對應。 |
| **Per-game quota** | `512 MB` / `1 GB`（預設）/ `2 GB` / `5 GB` / `Unlimited`。擷取後超過配額時，會自動刪除這個遊戲**最舊**的快照（在擷取完成之後）。 |
| **Max size** | *選用的單次擷取上限*（預設 `Off`，可選 `512 MB` / `1 GB` / `2 GB` / `4 GB`）。資料庫大小在擷取中超過這個值時，擷取會**提前停止，並保留已擷取的部分**（先掃到的前 N 個物件）。配額只會在擷取*之後*刪除整份*較舊*的快照，這個上限則是限制*單一次*過大的擷取。大型遊戲請搭配 **Estimate size** 使用。 |
| **Label** | 名稱，可以不填（預設用時間戳記）。 |

最後用兩個按鈕執行：

- **Estimate size**：擷取前的預估。依目前的設定走訪一小部分**樣本**物件，估算寫入硬碟的成本，再推算到全部物件，**不會寫入資料庫**。擷取可能好幾 GB 之前，先看一下 `~X GB` 再決定要不要做。
- **Capture Snapshot**：開始擷取。擷取（或預估）進行中會出現 **Cancel**。

### Auto snapshot

擷取設定下方的 **Auto snapshot** 可以依計時器自動擷取快照，不用有人在旁邊操作。它是手動的 **On / Off** 開關：連線時不會自己啟動，下次開啟程式也不會自動繼續，只會記住設定。要停止執行中的自動快照，請按 **Cancel**。自動快照開啟期間，手動的 **Estimate size** 和 **Capture Snapshot** 按鈕會停用，關閉自動快照後才會恢復。

- **Interval (sec):**：從一次快照開始到下一次開始的目標間隔（60～86400，預設 900 秒 = 15 分鐘）。如果擷取時間比間隔還長，間隔會自動拉長：兩次快照之間一定至少空出 60 秒，也讓遊戲有時間喘口氣。
- **Retention:**：`KeepRecent` 會一直擷取下去，只保留最新的 **Count (N):** 份；`FixedCount` 在這次工作階段剛好擷取 N 次後停止（N 份全部保留，但仍受配額限制）。N 的範圍是 1～10000，預設 10。
- **Auto-adjust quota**：*預設關閉*，總用量受每個遊戲的配額限制；如果配額只放得下一份快照、而您想保留更多份，自動快照會停止。*開啟時*，配額放不下想要的份數，就會調高到下一個放得下的預設值（最高到 Unlimited）。

不論怎麼設定，真正的上限永遠是下面的剩餘空間檢查。

---

## 管理已儲存的快照

**Saved snapshots** 清單列出這個遊戲的所有快照，欄位有 **Label · Captured (UTC) · Objects · Fields · Est. Size · Scope · UE**。**Used:** 長條顯示已用掉多少配額，旁邊還會顯示所有遊戲的快照合計佔用的空間。可以執行的動作：

- **Refresh**：重新載入清單。
- **Delete Selected** / **Delete All**：刪除快照（Delete All 會清空資料庫並執行 VACUUM 釋放硬碟空間；**無法復原**）。
- **Open DB folder**：在檔案總管中顯示這個遊戲的 `snapshots.<pe_hash>.db`（位於 `%LOCALAPPDATA%\UE5CEDumper\Snapshots`）。超過 21 天沒有連線的遊戲，程式啟動時會刪除它的資料庫，釋放硬碟空間。

沒有完成的擷取不會保留。按 **Cancel** 或連線中斷時，已寫入的資料會被刪除，狀態列最後會顯示 `incomplete data removed`。如果 UE5DumpUI 在擷取途中當掉，寫到一半的快照不會出現在清單中，下一次擷取時會把它刪除。

快照名稱上可能出現兩種標記：

- 名稱最後的 `(partial: stopped at the size cap)` 或 `(partial: stopped on low disk)`：擷取因為達到 **Max size** 或磁碟空間不足而提前停止，並保留了已掃描的物件。這種快照仍然可以和其他快照一樣使用。
- 名稱開頭的 **⚠**：這份快照不可靠。可能是擷取期間物件清單變動很大（例如切換關卡），或是 DLL 有一部分物件清單沒有讀到；擷取時的狀態列會說明是哪一種。SPC Query、Class Pivot 和 Detect Stats 都不會使用這種快照，下一次擷取時也會把它刪除。

**Min free disk:** 是所有擷取（手動或自動）的安全檢查：存放快照資料庫的磁碟，剩餘空間至少要有這麼多，否則會拒絕擷取。它同時設定一個磁碟容量的百分比**和**一個 GB 下限（預設 10 % / 50 GB），實際採用**比較小**的那個。例如 1 TB 的磁碟需要 50 GB 剩餘空間，200 GB 的磁碟則需要 20 GB。設成 0 代表不採用那一項，所以百分比設成 0，就只看 GB 下限。

---

## 分析：Diff 與 Group

**Mode** 切換下半部要用 **Diff** 還是 **Group (Multiple Values)**。

### Diff 模式：兩份快照之間哪些值變了

選好 **Old** 和 **New** 兩份快照，按 **Run Diff**，就會列出所有值有變動的欄位。這兩個選單一開始會選好最新的兩份沒有 **⚠** 標記的快照。Diff **一律包含深層資料**：多層陣列和結構陣列中元素的變動也會列出（例如 `SupportActionGauge[3]`，顯示為 `Array[N]`），這裡不需要 Deep 選項。

> Diff 是依**同一次遊戲執行中的物件身分**來對應欄位的，所以 **Old 和 New 應該來自同一次遊玩**。

一個類別可能有兩個同名的屬性（子類別可以宣告一個父類別已經用過的名稱）。Diff 會讓這兩個屬性各自和自己比對，所以結果中可能出現兩列 **Field** 名稱相同的資料。

結果可以用 **Class / Field / Object** 欄位、**Change** 篩選（**Any / Increased / Decreased**）、**Filter all** 欄位（比對任何一欄），以及 **Old / New** 的數值範圍（**Apply range** / **Reset**）縮小範圍。所有文字欄位都是*空格代表 AND*，**Filter all** 會記住曾經找到結果的關鍵字。編輯這些欄位時，結果清單會保持在原本的位置：編輯後列出的列如果沒有變，清單就不會移動；選取的列也會保持選取，並留在畫面上。結果欄位：**Δ · Class · Object · Field · Old · New**。每一列都有 **Live**（在 [Live Walker](Live-Walker-zh-TW) 開啟）、**Addr**（複製欄位的位址）、**HEX**、**+CE**、**🌍**（Locate in GWorld）和 **⚙**（Locate in GameEngine）。*只有 New 快照是在目前這次遊戲執行中擷取的，這些按鈕才能用*：之前執行時的位址已經失效。

**HEX** 會在 Cheat Engine 的十六進位檢視中顯示這個欄位；**+CE** 會把它以已設定型別的記錄加進 Cheat Engine 的位址清單。這兩個按鈕都需要 [AOBMaker](AOBMaker-Integration-zh-TW) 的 Cheat Engine 外掛，沒有外掛時會禁用。陣列元素的那一列（**Field** 裡有 `[N]`）會被拒絕，因為快照只記下了它所屬物件的位址，狀態列會說明這一點。也因為這樣，在這種列上按 **Addr**，複製的是所屬物件的位址，不是元素的位址。

### Group 模式：同時含有多個數值的物件

在一份快照中，找出**在不同位移上同時含有 2～4 個數值**的物件，相當於 [Value Search](Value-Search-zh-TW) 的 Group Scan 的快照版。

- 選擇要搜尋的 **Snapshot**，再按 **Find**（**Clear** 重設）。
- **+ value / − value**：新增或移除數值列（2～4 列）。每一列有寬度範圍（`NumericNoByte` / `NumericAll`）、**比較條件**（**Exact / Bigger / Smaller / Between**，以及下面的相對條件）和**數值**（*Between* 還有上限 **to**）。
- **Compare with**（*Mode B*）：選一份**較舊**的快照來比較。這樣就能使用**相對**條件 **Changed / Unchanged / Increased / Decreased**，例如找出**目前 HP 減少、但最大 HP 沒變**的物件。不選的話，就是在單一快照中比對絕對數值。（**✕** 清除選擇。）
- **Deep (nested containers)**：也比對多層容器和結構陣列元素裡的數值（例如 `SaveSlotList[1]…Tunes[2]`），並歸到它所屬的物件底下。關閉時只比對物件自己的欄位（比較快，雜訊也比較少）。
- **Rounding:**：目標值有小數、而欄位是**整數**時的處理方式：**Round**（預設，四捨五入）、**Trunc**（捨去）或 **Ceil**（進位）；例如 10.9 分別變成 11 / 10 / 11。浮點數欄位直接使用原值。

結果是主從式的：每個符合的物件一列（**Class · Object · Matched values**），展開後可以看到每個數值的詳細資料。**Matched values** 每個數值只顯示一個符合的欄位當作例子，不是全部：數值後面的 `(+35)` 表示這個物件上還有 35 個欄位也符合（Value Search 的即時 Group Scan 可以依名稱全部列出）。物件那一列有 **Live**（在 [Live Walker](Live-Walker-zh-TW) 開啟）；**Addr · HEX · +CE · 🌍 · ⚙** 在展開後每個數值的明細列上。和 Diff 模式一樣，只有選定的快照中較新的那一份來自目前這次遊戲執行，這些按鈕才能用；符合的是陣列元素時，處理方式也和 Diff 模式相同：**HEX** / **+CE** 會拒絕，**Addr** 複製的是所屬物件的位址。

> **群組比對常常需要 *Unchanged*。** 經典的「目前 HP 減少、最大 HP 不變」，必須一個數值設成 *Decreased*、**另一個**設成 *Unchanged*，才能準確找到對的物件。所以請選一份 **Compare with** 快照，並使用相對條件。

### Noise picker（擷取後使用，僅限 Diff 模式）

Diff 結果下方有一個 **Noise picker**（和 [SPC Query](SPC-Query-zh-TW) 分頁的一樣），**只在 Diff 模式顯示**（切到 Group 模式時會隱藏）。它列出目前結果中出現最多次的類別，在擷取*之後*過濾**已完成**的快照（**Auto detect Engine/System noise** 則是在擷取當下就略過）。在 **Hide** 欄勾選您認為是雜訊的類別，按 **Apply & re-run**，就會把它們加進這個遊戲的排除清單，並重新執行 Diff；**Reset ticks** 清除勾選。**Active denylist for this game** 列出目前被隱藏的類別，可以用各自的按鈕逐一移除，或按 **Clear all** 全部清除。這份排除清單只用在 Snapshot 的 Diff；SPC Query 和 Class Pivot 各有自己的清單。

---

## 相關頁面

- [SPC Query](SPC-Query-zh-TW)：在 *N* 份快照之間查詢數值（Diff 的多快照進階版）。
- [Class Pivot](Class-Pivot-zh-TW)：在多份快照之間，依類別樞紐整理欄位，找出能力值的配置。
- [Value Search](Value-Search-zh-TW)：Group 模式在即時記憶體上的對應功能。
- [Detect Stats](Detect-Stats-zh-TW)：用快照的「數值減少」訊號替能力值候選評分。
- [Live Walker](Live-Walker-zh-TW)：**Live** / **🌍** / **⚙** 跳過去的地方。
