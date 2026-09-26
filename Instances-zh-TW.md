🌐 [English](Instances) · **繁體中文** · [日本語](Instances-ja-JP)

# Instances（Instance Finder）

**Instances** 分頁可以依類別名稱或物件名稱，在執行中遊戲的物件中搜尋；也可以從記憶體位址反查它屬於哪個物件，並查看物件的欄位值。找到實例後，可以瀏覽它的欄位，並把資料匯出到 Cheat Engine。

有些分頁會直接幫您填好條件並執行搜尋：[Object-Tree](Object-Tree-zh-TW) 右鍵選單的 **Find Instances (Type)**、[Classes](Classes-zh-TW) 的 **inst**，以及 [Live-Walker](Live-Walker-zh-TW) 指標欄位上的 **inst**。

## 依類別或物件名稱找實例

用上方的類別名稱與物件名稱欄位查詢遊戲，兩者至少要填一個。

1. 在第一個欄位輸入**類別名稱**（例如 `PlayerController`、`Character`）。預設是部分符合；勾選 **Exact match** 則必須完全相同（只對類別欄位有效）。
2. （選用）在第二個欄位輸入**物件名稱**（例如 `WB_HUD_MagicStone`）。不分大小寫，和類別欄位是 AND 關係，兩者都要符合才會列出。類別欄位留空的話，就只依物件名稱搜尋。
3. （選用）勾選 **Newest first**，會從 InternalIndex 最大的一端開始掃描，較容易抓到剛產生的實例（例如剛出現的敵人）。不勾選時從最舊的開始（類別預設物件、範本、最早產生的實例），適合用來找藍圖的預設值。
4. 調整 **Max**（結果上限，100～50000，預設 5000）。遊戲端一定會掃描全部物件，這個值只限制傳回的筆數。狀態列出現「⚠ capped」時請調高。
5. 按 **Search** 或 Enter。

結果會顯示在下方的表格中，狀態列會顯示類似「Found 42 instances (scanned 512,000, non-null …, named … (…%))」的訊息。如果清單被截斷（「⚠ capped at N of max M; exclude noise classes, or raise Max above M, or narrow」），可以用 **Class filter** 按鈕**排除雜訊類別**（遊戲端會排除這些類別後重新掃描），或調高 **Max**。

**小技巧：** 勾選 **Newest first** 可以避免剛產生的實例被上限截掉。不想讓系統雜項（UI 元件、音效元件）塞滿清單，請用 **Class filter**。想換個順序的話，按 **Index** 欄標題就能依索引重新排序。

## Class filter（類別篩選）

**Class filter** 按鈕（在 **Search** 旁邊）會把傳回的結果依類別分組。勾選某個類別就會隱藏它的列；按鈕上會顯示隱藏了幾個類別，狀態列旁也會出現「N hidden by filter」。類別的數量是依整次掃描統計的，所以即使某個類別的實例全都在上限之後，它仍會出現在清單中。**Auto-detect** 會預先勾選確定是引擎或系統雜訊的類別（UI 元件、音效、貼圖、材質、粒子、動畫實例、引擎 package），絕不會勾到遊戲玩法相關的類別；**Clear (show all)** 則全部還原。每次變更都會在遊戲端排除勾選的類別、重新執行同一個搜尋，所以原本被上限擋掉的列可能會重新出現。

## 暫時性的 UI 端篩選

搜尋列下方有一個關鍵字篩選欄位，標示為 **Filter results (Name / Class / Addr)**。輸入以空格分隔的關鍵字，就能縮小已傳回的結果，*不必再向遊戲查詢*。所有關鍵字都必須在物件名稱、類別名稱或位址中找得到（AND）。欄位會記住曾經找到結果的關鍵字，下次輸入時提示。這個篩選只作用在已傳回的結果上；要找回被上限擋掉的實例，請用 **Class filter** 或調高 **Max**。

## 依位址找物件

在 **Address (hex or module.exe+offset)** 欄位貼上位址（例如 `0x7FF…` 這樣的十六進位，或 `module.exe+offset`），再按 **Lookup** 或 Enter。UI 會反查這個位址所在的 UObject，按鈕旁的狀態會顯示：

- **Exact UObject match**：這個位址剛好就是一個 UObject。
- **Inside *名稱* (offset +0x…)**：位址落在該物件的欄位範圍內。
- **Past *名稱* (offset +0x…) — backward scan**：位址在物件本身的資料之後，但遊戲端確認它是真正的子物件，所以仍會載入它的欄位。
- **⚠ Not inside any UObject … Nearest is *名稱***：沒有任何 UObject 包含這個位址，很可能是堆積上的原始資料或原生配置的記憶體。會列出最近的物件，但不會自動開啟；要查看的話請點選結果那一列。

不是有效十六進位的位址會被拒絕，顯示「Invalid address — expected hex (e.g. 0x7FF... or module.exe+RVA)」。

狀態列還會顯示 `[scanned X/Y in Zms]`。出現「DEADLINE HIT」表示掃描在檢查完所有物件前就逾時了，再試一次會接著掃。快速查詢找不到時，還會進行一次**深層**查詢，往多層容器裡找（例如 `SaveSlotList[1]…Tunes[N]`）。深層查詢在每個容器中最多只檢查 **Deep container scan cap** 個元素（在上方工具列的 **⚙ Options** 設定，見 [Options & CE Export Options](Options-and-CE-Export-Options-zh-TW)），所以深層查詢找不到，不代表這個位址一定不在任何容器裡；狀態列也會這樣提醒。

### 容器中的符合項目

如果位址落在某個 **TArray** 的緩衝區（陣列屬性）裡，查詢狀態下方會出現 **Container matches** 區塊，列出所有擁有這個陣列的物件。每一列顯示：

| 欄位 | 意義 |
|--------|---------|
| Path | 從起點到陣列元素的屬性路徑 |
| Owner Class | 擁有這個陣列的 UObject 類別 |
| Inner | 陣列元素的型別 |
| Owner Addr | 擁有者物件的位址 |

每一列右側的按鈕：

- **Live**：在 [Live-Walker](Live-Walker-zh-TW) 開啟擁有者，狀態列會告訴您要往哪個欄位點進去。
- **Addr**：複製擁有者的位址。
- **🌍** / **⚙**：從 GWorld 或 UGameEngine 找出到擁有者的路徑，並自動點進符合的容器元素。

## 查看欄位

在結果表格點選一個實例，下方窗格就會載入並顯示它的欄位。表格有下列幾欄（按標題可以排序）：

| 欄位 | 意義 |
|--------|---------|
| Offset | 在物件中的位移（十六進位） |
| Name | 欄位名稱 |
| Type | 欄位型別 |
| Value | 解讀後的值（純量、字串、指標等） |
| Hex | 原始的十六進位位元組 |
| Address | 欄位的絕對記憶體位址 |

按任一欄位的 **Addr**，就能把它的絕對位址複製到剪貼簿。

### 欄位表上方的按鈕

（只有選取了實例時才會出現。）

- **Copy CE XML**：把這個實例匯出成 CE XML 指標鏈（複製到剪貼簿）。
- **Open in Live Walker**：在 [Live-Walker](Live-Walker-zh-TW) 分頁開啟選取的實例，做更詳細的查看與指標追蹤。
- **🌍 Locate**：找出從 GWorld 到這個實例最短的指標路徑。只適用於找得到路徑的物件，結果顯示在 Live Walker。
- **⚙**：Locate in GameEngine，作用同上，但改從執行中的 UGameEngine 開始找，可以找到 GWorld 找不到的引擎層物件。引擎還沒初始化時無法使用。
- **🔗 Related**：在 [Related](Related-zh-TW) 分頁顯示相關物件（元件、GAS 的 ASC、Controller 與 Pawn 的連結）。

## 找出以某個類別為參數的函式

在表格中選取一個或多個實例（按住 Ctrl 或 Shift 點選），再按搜尋列上的 **⤋ Find Func**，就能看到哪些 UFunction 以這些實例的類別作為參數或回傳值。這是用反射資訊做的掃描，原生函式也包含在內。

- 沒有選取任何列時，**⤋ Find Func** 會掃描所有目前顯示的實例。要掃描的不同類別超過 25 個時，會先跳出確認（每個類別都要掃描整個遊戲一次；同類別的列會共用同一次結果）。
- 按 **✕ Cancel** 可以提早停止。
- 已經有結果的列會略過；標示 **⚠ partial**（掃描時間用完）的列會重新掃描。

結果會顯示在每一列的 **Funcs** 欄，例如「3 · SetHealth, Jump, …」（**N+** 表示實際數量可能比收集到的更多）。

## 每一列的按鈕（右側）

除了 **Address**、**Name**、**Type**（類別）和 **Index** 欄之外，每一列還有：

- **Addr**：複製實例的位址。
- **AA**：以實例目前的位址產生 CE Auto Assembler 的 registersymbol 指令碼，符號以類別命名（複製到剪貼簿）。
- **Name**：複製物件名稱。
- **Class**：複製類別名稱。
- **Find Func**：只針對這個實例的類別開啟 **Functions taking class** 對話框（不會填入 **Funcs** 欄）。

## 在物件關係中定位實例

找到實例後，可以用 **🌍 Locate** 或 **⚙**（Locate in GameEngine）確認它在執行中的物件關係裡找得到：

- **GWorld**：遊戲世界中的 Actor 和它們的元件。大部分世界中的 Actor 都用這個。
- **GameEngine**：執行中的 UGameEngine 以及它底下的一切，包括引擎子系統、主控台、Viewport 等，可以找到 GWorld 找不到的物件。

兩個按鈕都會從各自的起點找到這個實例的路徑，並在 [Live-Walker](Live-Walker-zh-TW) 開啟。畫面會停在指向它的上一層物件，方便您自己點進目標。找不到路徑時，Live Walker 會顯示提示框說明原因。搜尋的層數由上方工具列 **⚙ Options** 裡的 **Locate in GWorld depth** 決定。

## 相關頁面

- [Quick-Start](Quick-Start-zh-TW)：基本操作說明
- [Live-Walker](Live-Walker-zh-TW)：詳細查看物件與追蹤指標
- [Object-Tree](Object-Tree-zh-TW)：以階層方式瀏覽所有物件
- [Classes](Classes-zh-TW)：瀏覽所有類別，按 **inst** 跳到這裡
- [Value-Search](Value-Search-zh-TW)：依欄位值找物件
- [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props-zh-TW)：整理過的函式與屬性分析
- [Home](Home-zh-TW)：文件索引
