🌐 [English](Value-Search) · **繁體中文** · [日本語](Value-Search-ja-JP)

# Value Search

**Value Search** 分頁會在所有 UObject 實例的反射（UPROPERTY）欄位中，找出符合條件的數值。可以把它想成 Cheat Engine 的 **First Scan** / **Next Scan**，只是改成沿著 UE 的物件結構來找。先用它找出某個遊戲數值存放在哪裡，再到 [Live-Walker](Live-Walker-zh-TW) 查看這個欄位所屬的物件，並取出指標鏈。

分頁最上方有一條提示，提醒您預設找不到原生 C++ 欄位（沒有 UPROPERTY 的成員），詳見〈[Native-C 欄位：找出非 UPROPERTY 的數值](#native-c-欄位找出非-uproperty-的數值)〉。

## 單一數值搜尋

這是預設模式：在所有物件中找出某一個數值出現的所有位置。

### 基本操作

1. 從 **Type:** 下拉式選單**選擇資料型別**：`NumericNoByte`、`NumericAll`、各種寬度的有號 / 無號整數、`Float`、`Double`、`Bool`、`FString`、`FName`、`FText`、`FVector`、`FRotator`。不確定時，請從 **NumericNoByte** 開始：它會一次掃描所有 2、4、8 位元組的整數和 float / double 欄位，並依每個欄位本身的寬度比較；1 位元組和 bool 欄位不包含在內，避免小數值造成大量結果。**NumericAll** 則連 1 位元組的欄位也一起掃，選取時會出現結果可能很多的警告。**FString** 也會找到 UE 5.5 或更新的版本中的窄字串欄位，也就是 `FUtf8String` 和 `FAnsiString`。
2. 從 **Scan:** **選擇比較方式**，清單只會列出適用於目前型別的項目：
   - **Exact**：等於輸入的值（例如 HP = 100）。
   - **Bigger** / **Smaller**：大於 / 小於（例如等級 > 50）。
   - **Between**：介於某個範圍（例如魔力 25..75）。兩個邊界都填好後，會即時預覽實際會比對的範圍。
   - **Contains** / **StartsWith** / **EndsWith**：字串的部分符合。
3. **輸入數值**（例如 `100`、`PlayerName`，FVector 則輸入 `1.5,2.5,3.5`）。數值型別的目標值必須是有限數。`inf`、`NaN`，或大到超出 double 範圍的數，都會在掃描前被拒絕，並顯示像 `⚠ "inf" is not a finite number: a scan target must be one.` 這樣的訊息。
4. 按 **First Scan**。DLL 會走訪所有 GObject 實例及它們的容器元素（TArray / TSet / TMap），把所選型別的反射 UPROPERTY 欄位拿來比對，並傳回符合的結果。掃描期間會出現 **Cancel** 按鈕。
5. 用 **Next Scan** 縮小範圍：改變比較方式或數值（例如 HP 變成 95），再按 **Next Scan**。DLL 會重新讀取目前的候選項目，只留下仍然符合的。
6. 縮小範圍時，也可以選 **Changed** / **Unchanged** / **Increased** / **Decreased**，和*上一次*掃描的結果比較（不必輸入數值，數值欄位會隱藏）。這幾種只能用在 Next Scan；字串型別只有 Changed / Unchanged。

### 每次掃描的條件

| 控制項 | 作用 |
|---|---|
| **Game classes only** | 預設開啟。略過引擎本身套件裡的類別（/Script/Engine、/Script/CoreUObject、/Script/UMG 等）。掃描更快、結果更乾淨；但如果數值存在引擎類別上（例如引擎內建的移動元件），也會一起被略過。 |
| **Parallel scan** | 預設開啟。First Scan 使用多個工作執行緒（速度快）。關閉時改成單一執行緒，可以避免某些防竄改 / 反作弊機制偵測到大量同時進行的記憶體讀取。Next Scan 本來就是單一執行緒。 |
| **Batch read** | 預設開啟。每個物件的固定寬度欄位一次讀完（讀取次數少、快取效果好）；不划算時，DLL 會自動改成逐欄讀取。關閉時一律逐欄讀取（只讀每個欄位需要的位元組）。只影響 First Scan。 |
| **Deep (nested containers)** | 預設關閉。連多層容器裡面也一起掃描，包括結構陣列、值是結構的映射、多層的 TArray / TSet（例如 `SaveSlot[1].ItemList[3].Mods[N].Value`）。負擔比較重，但能找到一般掃描找不到、藏在陣列或結構深處的數值。 |
| **Native-C (raw)** | 預設關閉，需要時再開啟。見下方〈[Native-C 欄位](#native-c-欄位找出非-uproperty-的數值)〉。 |
| **Newest first** | 預設關閉。從索引最大的物件往回走（最近配置的先掃），所以結果被截斷時，留下的是新產生的實例，而不是舊的範本物件。開啟 Native-C 時會自動勾選，關閉 Native-C 時自動取消。**什麼時候要取消勾選**：數值在遊戲一開始就產生的主角身上時（索引很小）。 |
| **Skip Engine/System noise** | 預設關閉。掃描時先過濾掉純引擎 / 系統類別（UI 小工具、材質貼圖、音效、Niagara、動畫實例、引擎套件），這些物件根本不會進入結果。它和 **Class filter**（掃描後才隱藏類別）不同。另有保護規則：Actor / Pawn / Character / ActorComponent / Controller / PlayerState / GameInstance 的衍生類別一律保留。在 First Scan 時就固定下來，要改的話請改完再重新掃描。 |
| **Max:** | 預設 50,000（100～1,000,000）。符合的數量達到這個值就停止，所有物件和陣列元素合併計算。結果被截斷時請調高。 |
| **Timeout:** | 預設 25 秒（滑桿，10～90 秒）。First Scan（單一或群組）的時間上限。物件數超過 40 萬、常常逾時的大型遊戲可以調高。Next Scan 只重新讀取現有的候選項目，速度很快。 |

如果 First Scan 因為時間到或達到 **Max** 而停止，狀態列會顯示 `⚠ truncated (…s deadline / result cap)`，之後每次縮小範圍時也會提醒這批結果並不完整。

First Scan 會和同一款遊戲裡同時在執行的其他大量工作共用 CPU，例如快照擷取，或 AI 用戶端透過 [MCP 伺服器](MCP-Server-zh-TW) 執行的掃描。這類工作執行期間，First Scan 可能會花比較久的時間。

這些選項（以及型別、比較方式、捨入方式和 **Case sensitive**）在重新開啟程式後仍會保留。

### 捨入方式（數值掃描）

**Rounding:** 有 **Round**（預設）、**Trunc**、**Ceil** 三種，決定帶小數的 float / double *目標值*在比較前，要怎麼換算成遊戲*畫面上顯示*的整數：
- **Round**（四捨五入）：10.9 → 11；Between 10.9～11.1 → 11～11。
- **Trunc**（無條件捨去）：10.9 → 10；Between 10.9～11.1 → 10～11。
- **Ceil**（無條件進位）：10.1 → 11；Between 10.1～11.1 → 11～12。

Float / Double 欄位的值會直接拿來比較，不做換算；只有帶小數的目標值或邊界要和整數欄位比較時，捨入方式才有影響。輸入列下方會有一行提示說明目前的方式。

### 結果表格

欄位：**Class.Field** | **Type** | **Origin**（Reflected 或 Native-C）| **Value** | **Offset** | **Address** | **Instance**（物件名稱）。按欄位標題會對全部結果排序（**Origin** 除外）。

**每一列的按鈕：**
- **Live**：跳到 Live-Walker，並定位到這個實例中的這個欄位。
- **inst**：開啟 [Instances](Instances-zh-TW) 分頁，自動填入這個欄位所屬物件的類別並執行搜尋。
- **Addr**：複製欄位的絕對記憶體位址。
- **HEX**：在 Cheat Engine 的十六進位檢視中顯示這個欄位的位址。
- **+CE**：把這個欄位依它的型別加成一筆記錄，放進 Cheat Engine 的位址清單，之後就能用 CE 的「Find out what accesses this address」。
- **🔗**：在 [Related](Related-zh-TW) 分頁顯示這個實例的相關物件（元件、GAS 的 AttributeSet、Controller 與 Pawn 的對應）。
- **📊 Pivot**（實驗性）：把這個欄位送到 [Class Pivot](Class-Pivot-zh-TW) 分頁，當作**投影值**，在同一類別的所有實例之間比較（Class Pivot 是依物件本身或另外選的鍵欄位分組，不是依這個欄位）。只有實驗性的 Class Pivot 分頁可以使用時才會出現。
- **🌍**：Locate in GWorld，找出從 GWorld 到這個實例最短的指標路徑，並在 Live-Walker 開啟。
- **⚙**：Locate in GameEngine，和 GWorld 一樣，但從 UGameEngine 開始找（可以找到 GWorld 找不到的引擎層物件）。

**HEX** 和 **+CE** 需要 Cheat Engine 載入 AOBMaker 外掛程式，沒有外掛程式時按鈕會禁用；詳見 [AOBMaker Integration](AOBMaker-Integration-zh-TW)。

**篩選與排序**（表格上方那一列，由遊戲內的 DLL 對全部結果執行）：
- **Filter:**：一段不分大小寫的文字，只要任何一欄（類別、欄位、型別、數值、Origin、位移、位址、實例）含有它就算符合。這裡整段文字當作一個詞，空格不會拆成多個關鍵字。欄位會記住曾經找到結果的關鍵字，之後當作建議選項。輸入時，表格會保持目前的位置：您選取的列會維持選取，並留在畫面上；清除關鍵字時，會把選取的第一列移到最上面。
- **Sort:** 選單：Scan order、Value、Class、Field、Type、Offset、Address、Instance；**Desc** 切換遞減排序。
- **Class filter**：勾選類別就能隱藏它的列（選擇面板會顯示每個類別的符合數量；**Auto-detect** 會自動勾選明顯的引擎 / 系統雜訊）。
- 分頁載入：表格一開始只顯示前 1,000 列；表格下方會顯示已載入多少，按 **Load More** 載入下一批。

---

## 多數值 / 群組搜尋

找出**同時在不同位移上持有 2～4 個數值**的物件，比一個一個搜尋精準得多。例如要找角色能力值的物件，就同時比對 Str=24、Def=18、Dex=15、Int=20。數值的順序沒有關係。

### 基本操作

1. 把最上方的切換開關從 **Single value** 切到 **Multiple values (group)**。
2. **輸入 2～4 個數值**，每列一個；用 **+ value** / **− value** 增減列數。每一列有：
   - **資料型別**：`NumericNoByte`（預設）或 `NumericAll`。
   - **比較方式**（Exact / Bigger / Smaller / Between；Next Scan 另外可以用 Changed / Unchanged / Increased / Decreased）。
   - **數值**欄位；選「和上次比較」的方式時會隱藏。
   - **to** 欄位（只有 Between 才有），並即時預覽範圍。
3. 按 **Group First Scan**，找出同時符合所有數值的物件。
4. 按 **Group Next Scan** 縮小範圍，例如輸入新的數值，或改成 Unchanged 進一步篩選。**New Group Scan** 則結束這次的搜尋。

### 群組模式專用的選項

| 控制項 | 作用 |
|---|---|
| **Deep (nested containers)** | 預設關閉。每個數值 TArray / 結構陣列的元素各自當成一個比對單位，也就是在*同一個*陣列元素裡找齊這組數值。在元素裡找到的欄位，名稱只會帶一次那個元素的索引，例如 `Items[3].Count`；**Filter:** 欄位比對的也是畫面上顯示的這個名稱。 |
| **Cross-object (owned components)** | 預設關閉。把屬於每個 Actor 的子物件（元件、GAS 的 AttributeSet）併入這個 Actor 的比對範圍，所以數值分散在「Actor、它的元件、AttributeSet」的情況也找得到（例如 Health 在 Pawn 上、Gold 在 InventoryComponent 上）。這時欄位名稱會顯示路徑（例如 `HealthComp.CurrentHealth`）。 |
| **Native-C (raw)** | 預設關閉。把每個物件裡沒有反射資訊的空隙也納入比對（只限物件本體，每個物件最多 64 個原始數值）。數值越特別，效果越好。 |
| **Newest first** | 預設關閉。從最新的物件開始走訪（開啟 Native-C 時自動勾選）。目標是遊戲早期就產生、索引很小的物件時，請取消勾選。 |
| **Skip Engine/System noise** | 預設關閉。和單一數值模式相同的預先過濾。 |
| **Rounding:** | 和單一數值模式共用，套用到所有列。 |
| **Timeout:** | 和單一數值模式共用。 |
| **Leaves/slot:** | 8～4096，預設 256。每個物件上，每個數值最多*保留*幾個符合的欄位。之後的 Changed / Decreased / Unchanged 掃描只會重新讀取保留下來的欄位，而且欄位是從父類別開始收集的，所以設太小時，物件自己的欄位可能被繼承來的欄位擠掉。只有物件的數值欄位特別多時才需要調高。 |

群組模式沒有自己的 **Game classes only** 和 **Max:**：群組搜尋使用的是單一數值模式中設定的值。要查看或修改它們，請把切換開關切回 **Single value**。

### 群組結果（主表與明細）

上方的表格每一列是一個符合的物件，欄位有 **Class** | **Instance** | **Matched values**，另外還有 **inst** 按鈕（在 [Instances](Instances-zh-TW) 開啟這個類別）。**Matched values** 只會替每個數值列出*一個*範例欄位和它目前的值。一個物件通常有好幾種符合的組合；後面如果出現像 `(+35)` 的標示，表示這個物件還有另外 35 個欄位也符合那個數值。

**選取一列**，下方就會展開**明細**：
- **位移已鎖定的摘要**（每個數值都收斂到單一位移時），例如「🔒 Class — Str@0x20, Def@0x24, Dex@0x28, Int@0x2C」。
- 每個數值一行：已鎖定時顯示 🔒（否則顯示 `×N`，代表有 N 個符合的欄位）｜欄位和數值｜按鈕：**All fields**（只有符合的欄位不只一個時才會出現，依名稱列出所有符合的欄位，每一個都有 **Live** / **Addr** / **HEX** / **+CE** / **📊 Pivot** / **🌍**；再按一次收合）、**Live**、**Addr**、**HEX**、**+CE**、**📊 Pivot**（實驗性，只有 [Class Pivot](Class-Pivot-zh-TW) 可以使用時才會出現）、**🌍**、**⚙**。**HEX** 和 **+CE** 的作用和單一數值模式的列相同；沒有自己位址的數值列，兩個按鈕都不會出現。

這些按鈕（**Live**、**Locate**、**Addr**）的作用和單一數值模式相同；Cross-object 找到的數值，會開啟實際持有它的子物件（元件或 AttributeSet）。

**篩選與排序**（由 DLL 執行）：**Filter:** 會比對類別、實例、欄位和數值，而且這裡**空格代表 AND**：每個關鍵字都必須在這個物件上找到符合的東西，但可以是不同的欄位。輸入兩個欄位名稱（例如 `tickcount frozenint`），也是要求某一列顯示這個特定組合的方法。欄位會記住曾經找到結果的關鍵字。排序可以選 Scan order / Class / Instance / First value / First offset，並有 **Desc**。**Class filter** 和 **Load More** 分頁的用法和單一數值模式相同。

---

## Native-C 欄位：找出非 UPROPERTY 的數值

預設情況下，Value Search **只看得到有 UPROPERTY 反射資訊的欄位**。很多遊戲把 HP、MP、耐力、能力值等數值存成一般的 C++ 成員，**沒有**加上 `UPROPERTY()` 巨集，反射機制看不到它們。

### 為什麼需要 Native-C 掃描

- **問題**：依反射資訊走訪欄位時，只會讀取屬性描述到的部分，其他位元組都會略過。Cheat Engine 的原始記憶體掃描找得到這些值，Value Search 原本找不到。
- **解法**：開啟 **Native-C (raw)**，連**沒有反射資訊的空隙**也一起掃描，也就是每個物件中（從 UObject 標頭之後到類別大小為止）沒有任何 UPROPERTY 涵蓋的位元組範圍。掃描器用「Guess What」經驗規則，依您選的寬度解讀這些原始位元組。

### 使用方式

1. 開啟 **Native-C (raw)**（單一或群組模式都可以）。上方的提示會改成提醒第一次掃描的雜訊會很多。
2. 選擇**資料型別**（只限數值：Int32、Float 等，不支援字串、向量或 bool）。
3. **First Scan 的雜訊本來就很多**：空隙中任何剛好符合的位元組都算。**請用以下方式縮小範圍：**
   - **Game classes only**（略過引擎的雜訊）。
   - 篩選列上的 **Class filter**（隱藏明顯不是目標的類別）。
   - **Newest first**，保留較新的實例（會自動開啟）。
4. **用 Next Scan 收斂**：改變數值，或用 **Changed** / **Unchanged** / **Increased** / **Decreased** 重新讀取，淘汰第一次掃描的雜訊。

### 結果的樣子

符合的列會在 **Origin** 欄顯示：
- **Reflected**：一般的 UPROPERTY 欄位。
- **Native-C (Int32)**：以 Int32（掃描時符合的寬度）解讀的原始空隙。原始空隙沒有欄位名稱，所以 **Class.Field** 會改成顯示它的位移，格式是 `<raw@0x…>`。

### Deep 搭配 Native-C

**Deep 和 Native-C 同時開啟**時，原始掃描還會進入*結構陣列的元素裡面*，例如某個 TArray 的元素是完全沒有 UPROPERTY 成員的 USTRUCT，裡面的數值也找得到。負擔更重、雜訊更多，請搭配比較特別的數值，再用 Next Scan 縮小範圍。

---

## Locate in GWorld / GameEngine

掃描完成後，在結果列上按 **🌍**（Locate in GWorld），就會找出從全域的 `GWorld` 到那個實例最短的指標路徑，並跳到 Live-Walker 顯示這條鏈。

**🌍 GWorld**：找得到以遊戲世界為根的 Actor（Pawn、NPC、道具、可破壞物件等）。
**⚙ GameEngine**：改找引擎持有的物件（GameInstance、LocalPlayer、引擎子系統）。實例不在遊戲世界的物件結構裡時使用；大部分世界中的 Actor 請用 🌍。

找不到路徑時（例如掃描之後那個實例已經被釋放，或它比搜尋層數還深），Live Walker 會顯示提示框說明原因。

---

## 使用技巧與注意事項

- **容器（TArray、TSet、TMap）**：每個元素都會掃描，結果顯示成 `FieldName[index]`。元素超過 10,000,000 個的陣列會被略過，以防資料損壞。
- **分頁載入**：掃描後按 **Load More** 載入更多結果。篩選和排序是由 DLL 對整個搜尋結果執行，表格只顯示目前已載入的部分。
- **搜尋的保存期間**：搜尋結果會一直保留，直到您按 **New Scan**、重新執行 **First Scan**，或 UI 和遊戲斷線為止；切換分頁不會清掉。**Next Scan** 會重新讀取目前的候選項目；**New Scan** 則會捨棄它們，重新開始。搜尋（單一或群組）屬於開始它的那個程式：連到同一款遊戲的其他程式，例如透過 [MCP 伺服器](MCP-Server-zh-TW) 連線的 AI 用戶端，會執行自己的掃描，無法結束您的搜尋，也無法替您的搜尋縮小範圍。
- **Value2（Between）**：比較方式是 **Between** 時，上限一定要填。即時預覽會依目前的捨入方式，顯示換算後的整數範圍和原本的小數範圍。
- **Case sensitive**：只在字串型別（FString、FName、FText）時出現；預設不分大小寫（和 Cheat Engine 相同）。
- **向量**：FVector / FRotator 請輸入 `X,Y,Z`（例如 `10.5,20.3,30.1`）。
- **小數值搭配 NumericAll**：用 NumericAll（包含 1 位元組欄位）搜尋 0、1 或 255，會在所有物件中符合非常多欄位。請改用 NumericNoByte，或選一個比較大、比較特別的值。
- **Native-C 的第一次掃描常被截斷**：在大型遊戲中，雜訊很多的原始掃描可能還沒掃完所有物件就達到結果上限。**Newest first** 能確保留下來的是最近配置的物件（最新的遊戲實例），而不是很早以前的 CDO。**Game classes only** 可以先過濾掉雜訊。縮小範圍後再用 **Next Scan** 收斂。

---

## 相關頁面

- [Instances](Instances-zh-TW)：依類別名稱或物件名稱找出某個類別的實例。
- [Live-Walker](Live-Walker-zh-TW)：查看 UObject、追蹤指標鏈，並匯出 Cheat Engine 指令碼。
- [Related](Related-zh-TW)：物件的元件、AttributeSet，以及 Controller 與 Pawn 的關係。
- [AOBMaker Integration](AOBMaker-Integration-zh-TW)：**HEX** 和 **+CE** 需要什麼，以及它們會把什麼送到 Cheat Engine。
- [Home](Home-zh-TW)：總覽與功能索引。

建置與使用說明請見專案的 [README](https://github.com/bbfox0703/UE5CEDumper#readme)。
