🌐 [English](Live-Walker) · **繁體中文** · [日本語](Live-Walker-ja-JP)

# Live Walker

**Live Walker** 分頁是 UE5CEDumper 最核心的物件瀏覽器。可以從執行中的遊戲世界（GWorld 或 GameEngine）一路點進個別的 UObject，查看它的欄位、即時修改數值，並把指標鏈匯出到 Cheat Engine 做進一步分析。

## 開始瀏覽

**Live Walker** 分頁一開始是空的。請依下列步驟開始：

1. 在已經 `Connected` 的情況下，按 **Start from GWorld**，列出遊戲世界中最上層的物件；或按 **Start from GameEngine**，從引擎物件（UEngine）開始，再往下查看 GameInstance、GameViewport、World。（從 GameEngine 開始時無法使用 AOB 匯出，匯出的是直接位址。）
2. 載入後，上方的**路徑列**（breadcrumb）會顯示目前的位置。按路徑上任何一段，就能跳回那一層。
3. 下方的**欄位表**會列出目前物件的每個屬性：位移、名稱、型別、目前的值、十六進位值、位址；指標欄位還會顯示它指向的位址（**[Ptr]** 欄）。按欄位標題可以排序。

很多分頁也會把物件送到這裡開啟，例如 [Object-Tree](Object-Tree-zh-TW) 右鍵選單的 **Open in Live Walker**，或 [Instances](Instances-zh-TW)、[Value-Search](Value-Search-zh-TW) 的搜尋結果。

### 位址欄

要直接跳到某個位址的物件，請在 **Address (hex or module.exe+offset)** 欄位輸入或貼上位址，再按 **Go**（或 Enter）。可接受的格式：
- 十六進位，加不加 `0x` 都可以（例如 `0x7FFF1234` 或 `7FFF1234`）
- 模組相對位址（例如 `game.exe+1A2B3C`）。Cheat Engine 複製出來、帶引號的格式（例如 `"Game.exe"+1A2B`）也可以，模組名稱有空格也沒問題。

### 上一步 / 下一步

**Back** 回到上一個物件，**Forward** 則回到剛才用 Back 離開的物件，用法就像瀏覽器。兩者都會還原當時選取的列和捲動位置。快速鍵：Alt+← / Alt+→、滑鼠第 4 / 第 5 鍵，或鍵盤上的瀏覽器上一頁 / 下一頁鍵（只在這個分頁顯示時有效）。一旦跳到新的地方，下一步的記錄就會清掉。

### Outer（上層物件）

目前的物件如果有 **Outer**（UE 中表示「外層容器」的概念），物件資訊標頭下方會多出一列 **Outer:**。按 Outer 連結或 **Parent ↑** 按鈕就能跳過去。

執行中才產生的物件，Outer 常常只是 /Engine/Transient，看不出真正屬於誰。這時請按 **Find Refs**：它會掃描所有 UObject，找出指向目前物件的物件（包括物件指標欄位和陣列元素，結構裡的也算），列在 **References to …** 面板中，有 **Reference Path**、**Owner Class**、**Field Type**、**Owner Addr** 四欄。按某一列的 **Open** 可以跳到那個擁有者；按 **✕** 可以關閉面板。

**🔗 Related** 會在 [Related](Related-zh-TW) 分頁開啟目前的物件，列出它的元件、GAS 的 AbilitySystemComponent → AttributeSet，以及 Controller 與 Pawn 的對應關係。

### 物件資訊標頭

標頭顯示目前物件的類別、名稱和位址，後面接著幾個小按鈕：**HEX**（透過 AOBMaker 在 CE 的十六進位檢視中開啟這個位址）、**Addr**（複製 CE 格式的位址）、**Name**、**Class**（複製物件名稱／類別名稱），以及 **AA**（見下方〈[AA 指令碼](#aa-指令碼auto-assembler)〉）。**Outer:** 那一列也有同樣的 **HEX**、**Addr**、**Name**、**Class** 按鈕，作用對象是 Outer 物件。

## 進入欄位

每個欄位可以：
- **跟著指標走**：按 **→** 按鈕，跟隨 ObjectProperty（指標）查看它指向的物件。
- **展開結構**：按 **{}** 按鈕，查看 StructProperty 裡的子欄位。
- **列出容器內容**：按 **[]** 按鈕，查看 TArray、TMap 或 TSet 的所有元素。

每進入一層，路徑列就會多一段，方便返回。

## 修改數值

數值欄位（各種位元長度的 int、float、double）、**bool** 和**列舉**欄位，可以在 **Value** 欄上按兩下直接修改；bool 欄位會出現 true / false 的下拉式選單。按 Enter 寫入遊戲，按 Esc 取消。編輯期間自動重新整理會暫停；輸入到一半按 **Refresh**，會先把輸入的值寫入再重新讀取。修改 bool 之後，UI 會再讀一次：如果遊戲馬上又把它改回去，狀態列會警告這個欄位「may be recomputing this field」（遊戲可能一直在重新計算它）。指標、結構、字串、容器和推測出來的列都不能修改。

## 搜尋欄位

**Search fields...** 欄位會在表格中標示符合的欄位。比對的範圍包括欄位名稱、型別、目前的值和指向的類別（不分大小寫）；用空格分開多個關鍵字時，必須全部符合。**▲** / **▼** 按鈕可以在符合的欄位之間跳動（到底會繞回開頭），旁邊會顯示符合的數量。這個欄位會記住這次執行期間最多 8 個曾經找到結果的關鍵字。切換到別的物件（進入下一層、Back、Parent）時會清空，但切換分頁或重新整理時會保留。

## 欄位的快捷按鈕

每一列都有一些快捷按鈕，分成三欄：

| 欄 | 按鈕 | 作用 |
|--------|--------|--------|
| **Addr** | **Addr** | 把欄位的記憶體位址複製到剪貼簿 |
| | **HEX** | 在 CE 的十六進位檢視中跳到這個位址（透過 AOBMaker 外掛） |
| | **+CE** | 把欄位加進 CE 的位址清單，成為有型別、以欄位名稱命名的記錄（透過 AOBMaker），之後就能用 CE 的「Find out what accesses this address」 |
| **Name** | **Name** | 把欄位名稱複製到剪貼簿 |
| | **inst** | 在 [Instances](Instances-zh-TW) 分頁列出指標所指物件類別的所有實例（會自動搜尋；只有物件指標欄位才有） |
| **Ptr** | **Ptr** | 複製指標指向的位址（只有指標欄位才有） |
| | **HEX** | 在 CE 的十六進位檢視中開啟指標指向的位址（透過 AOBMaker） |
| | **+CE** | 把指標指向的位址加進 CE 的位址清單，成為 8 位元組的十六進位記錄（透過 AOBMaker） |

AOBMaker 外掛沒有連線時，**HEX** 和 **+CE** 按鈕無法使用。

開啟實驗性的 **Class Pivot** 分頁後，在欄位上按右鍵還會多一個 **Pivot this property…**（見 [Class-Pivot](Class-Pivot-zh-TW)）。

## 自動重新整理

開啟 **Auto** 後，會依設定的間隔定期從遊戲記憶體重新讀取目前物件的欄位（預設 10 秒，可設 6～60 秒）。旁邊會倒數下次重新整理的時間。如果第一次重新整理花的時間比間隔還長，最小間隔會自動調高。適合在遊玩時觀察數值變化。**Refresh** 則是只重新讀取一次。

## 書籤

可以把目前的位置存到 **8 個編號欄位**之一，之後隨時跳回來。按 **★** 進入儲存模式，再按一個欄位（1～8），就會記下目前的物件、選取的列和捲動位置（再按一次 **★** 可以取消）。書籤**依遊戲分開保存**，下次連線到同一款遊戲時會自動載入。如果書籤記住的列已經不存在（例如遊戲更新之後），載入時會改選其中第一個還存在的列；都不存在的話，就停在最上面。要清除單一書籤，請在該欄位按右鍵 → **Clear this bookmark**；按 **✕** 則會清除這款遊戲的所有書籤。

## 匯出到 Cheat Engine

Live Walker 可以用幾種格式把欄位路徑匯出到 Cheat Engine。**Copy CE XML**、**Copy CE Field** 或 **Export CSX** 還在整理物件關係時，會出現 **Cancel** 按鈕；取消的話，剪貼簿和檔案都不會被改動。

### Copy CE XML

按 **Copy CE XML**，會把從起點（GWorld 或 GameEngine）到目前物件所有欄位的整條指標鏈，以階層式的 Cheat Engine XML 複製到剪貼簿。貼到 CE 後，位址清單會出現對應的多層項目，方便依瀏覽路徑整理並觀察多層結構。在 CE 的位址清單上按右鍵 → **Paste**（或 Ctrl+V）即可貼上。

### Copy CE Field

選取一個或多個欄位（按住 Ctrl 或 Shift 點選可以多選）後，**Copy CE Field**（選了多個時會顯示 **Copy CE Fields (N)**）只匯出這些欄位，並自動跟著指標往下展開。單一欄位的匯出內容包括：
- 從起點到這個欄位的完整指標鏈位址記錄
- 欄位本身，作為最末端的項目
- 如果欄位是指向物件的指標或內嵌結構，再往下展開最多 **Drill Depth** 層子欄位

它比 **Copy CE XML** 更精準：只拿到某個值相關的結構，而不是整個物件。多個欄位一起匯出時，每個欄位會各自成為同一層的一個項目，適合一次匯出一組相關欄位。

### +CE Field (flat)

選取欄位後，**+CE Field (flat)** 會把它們直接送進 CE 的位址清單，成為有型別的記錄（透過 AOBMaker），等於是逐列 **+CE** 按鈕的多選版本。它是平面的（每個欄位一筆記錄）；需要指標鏈結構時請用 **Copy CE Field**。AOBMaker 沒有連線時無法使用。

### Export CSX 與 Export .h

**Export CSX** 會儲存 CE Structure Dissect 用的 `.csx` 檔。從下拉式選單選格式：**CSX — Pre-CE 7.7 (Byte)** 把位元欄位的 bool 匯出成一整個位元組；**CSX — CE 7.7+ (Binary bitfields)** 則匯出成真正的位元開關。**Export .h** 會把目前的類別存成 C++ SDK 標頭檔。

### AA 指令碼（Auto Assembler）

按物件資訊標頭上的 **AA**，會產生一段 Cheat Engine AA（Auto Assembler）指令碼，把目前的物件註冊成 CE 的符號。有連上 AOBMaker CE 外掛時，指令碼會直接放進 CE 的位址清單；沒有的話就複製到剪貼簿。如果路徑是從 GWorld 開始，指令碼在啟用時會依 GWorld → … → 這個物件的路徑重新找一次，所以遊戲重啟後仍可正常使用（開啟 **AOB** 選項時會用 AOB 定錨）。從其他起點開始的話，用的是固定的絕對位址，遊戲重啟後就會失效。

**Functions** 表格中函式的相關功能，請見〈[函式表格](#函式表格可收合)〉。

## Options：控制匯出方式

> 📖 **完整說明：**這個選單*以及*工具列 **⚙ Options** 裡的每一個項目，都在 **[Options & CE Export Options](Options-and-CE-Export-Options-zh-TW)** 頁面逐項說明。

匯出選項在 Live Walker 工具列的 **Options** 下拉式選單中。它們影響的是 **Copy CE XML** 和 **Copy CE Field** 的輸出，不影響瀏覽時看到的內容：

| 選項 | 對 CE XML / CE Field 匯出的影響 |
|--------|-------|
| **Append +Offset** | 在每個項目的說明（Description）後面加上欄位位移（十六進位），例如「AbilitySystemComponent (7E0)」，方便在 CE 的位址樹中找到方向。關閉時只顯示名稱。 |
| **Append +Type** | 在每個項目的說明後面加上類別、結構或元素的型別，例如「AbilitySystemComponent (LSAbilitySystemComponent)」或「[0] (ShieldAttributeSet)」，一眼就知道每個項目是哪種結構或物件。 |
| **AOB** | 用 AOB（Array of Bytes，特徵碼掃描）找到的符號當作匯出的起點，而不是寫死的十六進位位址。只有起點是 GWorld（不是 GameEngine）而且有 AOB 符號時才能選。只要特徵碼還對得上，匯出結果在遊戲重啟後仍可正常使用。 |
| **Collapse chain** | 把 GWorld→…→目標這段多層指標路徑，合併成一個 CE 多層指標項目（基底 + 位移清單）。目標欄位和它往下展開的部分不變，只有中間那段路徑被合併。CE 裡的結構會比較平、比較好讀。 |
| **Flatten GAS attributes** | 特別處理 GameplayAttributeData 結構：把它的 BaseValue 和 CurrentValue 子項目提升成同一層的項目（例如「HealthPoint ▸ BaseValue」），不再放在結構底下。大量使用 GAS 的遊戲可以少掉很多層。 |
| **Flatten primitive-leaf structs** | 對任何只包含單純數值（int、float、bool、列舉）的結構做同樣的攤平，例如 Vector 或 Rotator。 |
| **Flatten leaf records (names/strings)** | 同上，而且 FName 和 FString 欄位也當作單純數值處理，例如存檔資料的記錄，連放在 TMap / TArray 裡的記錄也適用。 |
| **Record Colors…** | 設定攤平後的記錄在 CE 中用來區分偶數／奇數元素的文字顏色。 |
| **Collapse single-leaf pointers** | 指標指向的物件如果只有一個可觀察的值，就直接變成一筆「Pointer ▸ Field」記錄，而不是只裝了一個子項目的資料夾。 |
| **Dedup shared objects** | 預設開啟。被多個欄位指向的共用物件（或反向參照）只完整展開一次，之後再出現時標示為「(shared)」。深入像 World 這種關係很密集的物件時，可以避免輸出量爆增。關閉時每個參照都完整展開（Drill Depth 高時可能非常大）。 |
| **Skip system components** | 預設開啟。往下展開時，排除系統或引擎資源類的欄位（Widget、Sound、Texture、Material、Particle、Niagara、AnimInstance），但您自己選取的最上層欄位一定會保留。匯出結果會更精簡，集中在遊戲資料上。 |
| **Guess?** | 在已知的 UPROPERTY 欄位之間的空隙，依經驗規則推測可能存在的原生（沒有反射資訊的）C++ 成員。推測出來的列會以暗色顯示，而且不能修改。適合找出沒有註冊的欄位，但雜訊可能不少。預設關閉；物件有記憶體配置卻沒有任何反射欄位時，會自動開啟。 |

## 主要選項：瀏覽行為

主工具列還有幾個會影響 Live Walker 讀取與顯示資料的選項，在上方工具列的 **⚙ Options** 按鈕中：

| 選項 | 作用 |
|--------|--------|
| **Array Limit** | 預覽 TArray 時最多讀取幾個元素（2^N，範圍 2～16384，預設 2^7 = 128）。更大的陣列仍會列出，但不會全部讀進記憶體。陣列很大時可以調高，但要注意記憶體用量（設到 256 以上會出現警告）。 |
| **Preview** | 在 **Value** 欄中直接顯示結構的前幾個子欄位（0～6，預設 2；0 = 關閉）。 |
| **Collapse Pointer Nodes** | 開啟時，CE XML 匯出中的指標、陣列、容器資料夾會設定「Hide children」，讓 CE 預設收合它們。不影響在 Live Walker 裡的瀏覽。 |
| **Drill Depth** | CSX 匯出和 Copy CE XML / Field 往下跟隨指標的最大層數（0～8，預設 0 = 不展開；1～4 一般；5～6 很深，輸出量會以指數成長）。每多一層，每個 ObjectProperty 都會再展開自己的欄位樹，所以匯出量會成倍增加。數值較高時會變成橘黃色或紅色，提醒輸出量很大。 |
| **Locate in GWorld depth** | 廣度優先搜尋的層數上限（1～32，預設 7 層）。越大越能找到深層的目標，但速度較慢。下方的 **Deep (nested containers)** 核取方塊還會跟著結構陣列、集合、映射元素裡的物件指標往下找。 |

## Locate in GWorld / GameEngine（由上往下找路徑）

在 [Value-Search](Value-Search-zh-TW)、[Instances](Instances-zh-TW)、[Object-Tree](Object-Tree-zh-TW)（右鍵選單）等地方找到物件後，如果想知道它在遊戲階層中的位置，可以用那些分頁的 **Locate** 指令，找出從 GWorld（或 GameEngine）到它最短的指標路徑。結果會在 Live Walker 中開啟：

- **Locate in GWorld**：從 GWorld 開始做廣度優先搜尋，層數上限可以調整（預設 7 層）。大部分的世界 Actor、元件，以及它們擁有的子物件都找得到。會依 **Locate in GWorld depth** 的設定（如果深層的物件找不到，請在主工具列的 **⚙ Options** 裡調高，或勾選 **Deep (nested containers)**）。
- **Locate in GameEngine**：改從執行中的 UGameEngine 單例開始找。可以找到引擎單例、GameInstance、LocalPlayer 和引擎子系統這些 GWorld 找不到的物件。適合用在引擎層的物件，或 GWorld 找不到時的備案。

找不到路徑時，欄位表的位置會出現一個橘黃色的提示框，說明原因（無法到達、搜尋逾時或發生錯誤），不會看起來像是分頁還沒載入東西。

## 函式表格（可收合）

欄位表下方的 **Functions** 區塊，會列出目前物件所屬類別的所有 UFunction（方法）。展開後可以看到每個函式的 **Name**、**Return**（回傳型別）、**Params**（參數數量與位元組大小）和 **Address**。

每一列函式有三個按鈕：
- **INV**：產生一段獨立的 CE AA（Auto Assembler）Lua 指令碼，透過 DLL（ProcessEvent）呼叫這個函式，並送進 CE，不需要輔助檔案。有輸入參數的函式，執行時會在 CE 跳出表單讓您輸入。需要 AOBMaker 外掛（沒有連線時無法使用，請改用 **AA(Baked)**）。
- **PIPE**：直接在 UI 裡呼叫這個函式，透過 UI 與 DLL 之間的管道執行，不經過 CE。會開啟對話框，讓您填參數、執行，並看到**解碼後的回傳值**，適合用來測試呼叫。
- **AA(Baked)**：複製一段 AA 指令碼，您輸入的參數值會直接寫進指令碼裡。在 CE 啟用這筆記錄時，就會用這些固定的值呼叫一次，不會再跳出表單，而且檔案小、方便分享。它需要把 `ue5_invoke_helper.lua` 加進您的 .CT（**Table → Add File...**；檔案可以從 **Tools → Export CE Helper Lua File...** 取得）。

INV 和 AA(Baked) 的指令碼預設不會顯示回傳值；要看的話，請在 CE 的 Lua 主控台設定 `UE5_DEBUG=1`（AA(Baked) 的對話框另外還有 **Verify return value** 選項）。

表格可以用 **Filter by name...** 欄位篩選（依函式名稱部分符合，不分大小寫；按 **Clear** 清除）。旁邊會顯示目前列出的函式數量；AOBMaker 沒有連線時，那裡也會出現提示（AA 指令碼匯出會改成複製到剪貼簿）。

## Copy CE XML 與 Copy CE Field 的差別

| 比較項目 | Copy CE XML | Copy CE Field |
|--------|-----------|----------------|
| **範圍** | 從起點到整個物件 | 只有選取的欄位 |
| **往下展開** | 所有子項目（依 Drill Depth） | 只在子欄位中展開最多 Drill Depth 層 |
| **CE 中的結構** | 階層樹（起點 → 路徑 → 欄位） | 平面，或集中在選取欄位的路徑上 |
| **適合用途** | 在 CE 中探索、瀏覽 | 只匯出想監看的特定數值 |

## 相關頁面

- [Options & CE Export Options](Options-and-CE-Export-Options-zh-TW)：⚙ Options 和 CE Export Options 選單的逐項說明
- [Instances](Instances-zh-TW)：找出某個類別的所有物件
- [Value-Search](Value-Search-zh-TW)：在記憶體中搜尋數值
- [Related](Related-zh-TW)：物件的元件、ASC / AttributeSet，以及 Controller 與 Pawn 的關係
- [AOBMaker Integration](AOBMaker-Integration-zh-TW)：HEX、+CE、INV 等按鈕需要什麼，以及改用剪貼簿的方式
- [Export-Formats（技術文件）](https://github.com/bbfox0703/UE5CEDumper#readme)：CE XML 的完整規格與格式細節
