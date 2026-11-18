🌐 [English](Options-and-CE-Export-Options) · **繁體中文** · [日本語](Options-and-CE-Export-Options-ja-JP)

# Options & CE Export Options

UE5CEDumper 有**兩組各自獨立的設定**，分別決定它讀取哪些資料，以及怎麼寫出 Cheat Engine 的資料。這兩組設定放在不同的選單裡，很容易搞混，所以本頁逐項說明。

| 選單 | 位置 | 控制什麼 |
|------|------|----------|
| **⚙ Options**（頂端工具列） | 視窗頂端的工具列，在 **Address:** 選擇器旁邊；每個分頁都看得到 | 全域的讀取／顯示／匯出等設定**限制**上限（陣列／預覽上限、鑽取深度、CE 字串長度、定位深度）。通常設定一次之後就不必再動。 |
| **Options**（Live Walker） | 在 **Live Walker** 分頁的工具列上，載入資料後才會出現 | 決定 **Copy CE XML** 與 **Copy CE Field** 匯出時，CE 資料欄位要長成什麼樣子（Description 格式、指標鏈收合、結構壓平、去除重複等）。這就是一般所說的 *CE Export Options*。 |

兩個選單的設定都會**在重啟後保留**（存在 `%LOCALAPPDATA%\UE5CEDumper\ui-options.json`），只有一個例外（見下文：**Guess?** 只在單一工作階段有效）。

---

## 第 1 部分：⚙ Options 彈出選單（頂端工具列）

按下頂端工具列的 **⚙ Options** 就會打開彈出選單。這些設定通常調好一次就不必再動，不會常常切換，所以收在同一個按鈕裡。每個滑桿目前的數值會顯示在名稱旁邊。

除了 Live Walker 之外，[Instances](Instances-zh-TW) 分頁的欄位顯示和它的 **Copy CE XML**，也會依照 **Array Limit**、**Preview**、**DropDown Limit**、**String Len** 和 **Collapse Pointer Nodes** 的設定。

### Address:（旁邊的選擇器，不在彈出選單裡）

**⚙ Options** 按鈕的左邊是 **Address:** 下拉式選單（有設定 AOBMaker 橋接時，兩者之間還會有 AOBMaker 的狀態顯示）。它不屬於彈出選單，但會決定所有位址的顯示與複製格式。共有三種格式：

- **Hex (no prefix)**：執行階段的原始位址，例如 `7FF71B7A1820`。
- **Hex (0x prefix)**：同一個位址，前面加上 `0x`，例如 `0x7FF71B7A1820`。
- **Module+Offset**：`"module.exe"+RVA`（相對於模組基底位址的位移，不加 `0x`）。遊戲重啟後仍然有效，因為模組基底位址會變，但位移不會。無法用模組相對位置表示的位址，會改用一般的十六進位顯示。

### Collapse Pointer Nodes

核取方塊。開啟後，**Copy CE XML** / **Copy CE Field** 匯出中的指標鏈群組節點會加上標記，讓 Cheat Engine 預設把它們的子節點收合起來，貼上後的位址樹比較整齊。它只影響匯出的 XML，**不會**改變您在 Live Walker 裡展開子節點的方式。

### Array Limit

滑桿，`2^N`（範圍 **2～16384**，預設 **128** = 2^7）。預覽 `TArray` 或其他容器時，一次**直接讀取**的元素數量上限。更大的陣列一樣會列出來，只是一次只把這麼多個元素讀進記憶體。設定在 256 以上時會出現 **⚠ High memory usage — may cause crash** 警告。只有真的需要深入查看很大的陣列時，才建議調高。CE 匯出（**Copy CE XML**、**Copy CE Field**、**Export CSX**）讀取容器元素時，也以這個數量為上限。

### DropDown Limit

滑桿，`2^N`（範圍 **64～8192**，預設 **512** = 2^9）。寫進 Cheat Engine **DropDownList**（CE 在記錄上顯示的列舉／數值選單）的項目數上限，也就是限制單一匯出記錄能帶多大的下拉式選單。

### String Len

滑桿，`2^N`（範圍 **16～4096**，預設 **256** = 2^8）。**Copy CE XML** / **Copy CE Field** 產生的 CE **String** 欄位的顯示長度（以字元計）。設大一點沒有壞處：匯出的記錄會以 null 結尾，Cheat Engine 讀到 null 結尾字元就會停，比較短的字串會照原樣顯示。多出來的長度只是替存檔後可能變長的字串預留空間。**Export CSX** 中的字串元素，以及 **+CE** 和 **+CE Field (flat)** 加進 CE 的字串記錄，也使用同樣的長度。

### Fabricate

滑桿，`2^N`（**0 = 關閉**，其餘為 **2～4096**；預設 **4**）。設為 0 時，名稱旁邊的數值會顯示 **Off**。**只適用於 Copy CE Field。** 設定後，**選取的最上層 `TArray`** 會補足到這麼多個元素列。超出陣列目前 `Num` 的索引，以及 null 指標，會依照某個已解析元素的欄位配置「虛構」出來，讓 CE 表格先幫日後存檔或遊戲改版才會出現的項目準備好位置。注意事項：

- 只補*選取的*那個陣列，不會補它元素裡面的多層陣列。
- **只支援 `TArray`**：`TMap` / `TSet` 是稀疏結構，一律不會虛構。
- 超過目前 `Num` 的列會讀到陣列尾端之後的記憶體（沒有危害），直到遊戲把陣列加大為止。
- **超過 256 請「自行承擔風險」**（數值會變成琥珀色，並顯示像 *512 ⚠ large — CE may lag* 這樣的警告）：表格可能變得非常大，讓 Cheat Engine 貼上時變慢。

### Preview

滑桿（範圍 **0～6**，預設 **2**）。欄位表格的 **Value** 欄裡，要直接顯示結構的幾個子欄位。**0** 表示不顯示預覽。這只是為了方便查看，不會改變匯出的內容。

### Drill Depth

滑桿調節介面（範圍 **0 – 8**，預設 **0**）。**CSX export** 與 **Copy CE XML / Copy CE Field** 的指標鑽取深度：每一層中，每個物件指標欄位都會展開成自己的子樹。

- **0** = 平坦（不向子節點鑽取）。
- **1～4** = 一般。
- **5 – 6** = 深層 —— 輸出大小每一層的節點數可能**呈指數成長**（在 `UWorld` 上深度 6 可能產生數 MB 的 CE XML）。深度過高時，滑桿數值會轉為**琥珀色／紅色**以提示大小影響。

### Locate in GWorld depth

滑桿（範圍 **1～32**，預設 **7**），下方還有一個 **Deep (nested containers)** 核取方塊。這兩項控制 **Locate in GWorld** / **Locate in GameEngine** 往下搜尋的方式（見 [Live Walker](Live-Walker-zh-TW) 頁面）：

- **Depth** —— 從 GWorld 向下追蹤的指標跳躍節點數上限。設定愈大愈能找到深層的目標，但也愈慢。
- **Deep (nested containers)** —— 預設關閉。開啟時，搜尋*也會*追蹤儲存在一層 struct-array / struct-set / struct-map 元素內的物件指標（例如只從 `Inventory[3].ItemActor` 被參照的 Actor），讓原本無法抵達的物件仍能被定位。此外，如果只有一個位在多層容器深處的數值位址，也會找出擁有它的物件，而不是直接失敗。較耗資源，因為它會在巡視每個節點、讀取各個 struct-array 的元素。

沒有連線時也可以修改這兩項，所以可以在執行定位之前先調好。

### Deep container scan cap

滑桿，`2^N`（範圍 **16 – 4096**，預設 **256**）。**Instances** 分頁 **Lookup** *deep* 掃描的每容器元素探測上限值 —— 即那種找出埋在多重容器（例如 `SaveSlotList[1]…Tunes[N]`）中的深度資料。只有在快速的淺層一無所獲時才會建議設定。數值愈高、能觸及更深的容器，但也愈慢。

---

## 第 2 部分：Live Walker 的 Options / CE Export Options 選單

在 **Live Walker** 分頁中，一旦載入資料後，面板工具列就會出現一個 **Options** 下拉選單（其工具提示稱它為 *Copy CE XML / Copy CE Field options*）。這裡的每一項都會改變您匯出的欄位如何變成 **Cheat Engine 資料欄位** —— 它**不會**改變您瀏覽時所見的內容。只有 **Guess?** 例外：它還會在欄位表中加入推測出來的列。

除非另外註明，每一項都同時適用於 **Copy CE XML** 與 **Copy CE Field**。

### Append +Offset

在每個節點的 CE **Description** 後面加上它的欄位位移（十六進位），例如 `AbilitySystemComponent (7E0)`，方便您在 CE 的位址樹裡辨認位置。關閉時只顯示名稱。

### Append +Type

將每個節點的類別／結構／元素類型附加到其 CE **Description** —— 例如 `AbilitySystemComponent (LSAbilitySystemComponent)` 或 `[0] (ShieldAttributeSet)`。被折疊（**Collapse chain**）的主幹永遠不會加上類型。關閉 = 不顯示。

*（上面兩個 Description 選項和下面調整結構的選項之間，有一條分隔線。）*

### AOB

使用 **AOB** 掃描得到的 GWorld 符號來定錨匯出的根位址，而非寫死成一個絕對值，使匯出的資料能**在遊戲重啟後正常顯示**。僅當由 GWorld 開始、**且**有可用的 AOB 符號時才可選取 —— 否則此項會被禁用，並取消勾選。您的選擇會在重啟後保留，只要此項恢復可以選取，就會自動套用回來。

遊戲有匯出 GWorld 時（例如 *Satisfactory* 這類模組化建置），這一項同樣可以選，匯出會改用 GWorld 匯出的名稱：Cheat Engine 會依名稱自行解析，所以遊戲重啟或改版後仍可正常使用。Live Walker 物件資訊標頭上的 **AA** 指令碼，也依照這個選項。

### Collapse chain

將多層的 `GWorld → … → target` 指標跳躍折疊成**單一 CE 多層指標項目**（基底位址 + 一個合併的主幹節點 + 目標欄位及其子節點展開）。產生更平坦、更易讀的 CE 結構。僅限 Copy CE XML / Copy CE Field。

### Flatten GAS attributes

針對 GAS (`GameplayAttributeData`) 結構（HealthPoint、Mana、…），它通常匯出成一個帶有 `BaseValue` / `CurrentValue` 子項的父節點：將這些子項壓平、減少一層節點、例如將名為 `HealthPoint ▸ BaseValue` 的**同層數值節點**壓平，不用再點擊一層展開樹狀資料，在 CE 中更易閱讀。僅限 `GameplayAttributeData` 結構；其他結構保留其多層次節點狀態。`▸` 段落會遵循 **Append +Offset**；結構類型（**Append +Type**）只在最後顯示一次。

### Flatten primitive-leaf structs

**Flatten GAS attributes 的超集合。** 攤平**任何**其全部內容皆為基本數值（int / float / bool / enum）的末端節點 —— 例如 `Vector`（X/Y/Z）、`Rotator`，或單純的 `{Min, Max}` 組合 —— 壓平為和上一層同一個深度位置、例如變成 `Struct ▸ Field` 同層節點。如果結構裡有指標／物件、字串（`FString` / `FName` / `FText`）或容器，就保留原本的多層節點（透過指標取得的數值一律不會壓平）。

### Flatten leaf records (names/strings)

**Flatten primitive-leaf structs 的超集合。** 除了基本數值之外，`FName` 和 `FString`（`FString` / `FUtf8String` / `FAnsiString`）欄位也會被當成數值節點處理。因此像 `{Score, Time, Rank, MsID (FName), PilotName (FString)}` 這種存檔資料記錄，**每一個**欄位都會壓平成 `Struct ▸ Field` 同層節點；放在 `TMap` / `TArray` 裡的記錄也一樣（每個元素原本的群組會變成平鋪的列）。`FName` 顯示為它 4 位元組的索引值；`FString` 顯示為 CE String（經過一次 Data 指標解參照）。如果結構裡還有指標／物件、`FText`、容器，或是無法解析的多層結構，就保留原本的多層節點。

### Record Colors…

開啟 **Record Colors** 不同顏色顯示。當一個記錄的 `TMap` / `TArray` 被攤平（由上述選項）時，每個元素的列會依**索引值的奇數、偶數**而上不同顏色，讓原本同節點的資料，在壓平後，仍能在 CE 中視覺上區分。例如原本有16個陣列結構、每個結構有三筆資料、在一般設計上是分開成16個節點，但是壓平後變成48筆資料在同一層樹狀結構上，使用顏色區分，可以較容易判別資料是原本的哪一組群組。偶數索引（`struct[0]`、`[2]`、…）與奇數索引（`struct[1]`、`[3]`、…）的列會得到不同的文字顏色 —— 可以從預設調色盤或十六進位值自行挑選顏色，或按 **Reset** 使用 CE 的預設顏色。預設：偶數 = 天藍色（azure），奇數 = 未設定。設定會保留下來。

這個編輯視窗的標題是 **Flatten Record Colors**。視窗中有一個 **Enable alternating row colors for flattened records** 核取方塊（預設開啟），偶數和奇數各有一個 **Custom…** 按鈕可以自由挑選顏色，下方還有預覽。按 **OK** 套用顏色；按 **Cancel** 則維持原本的設定。

### Collapse single-leaf pointers

展開子節點時，如果某個指標指向的物件只有**一個**可監看的數值，就把這個指標收合一層。也就是說，當 Object/Weak 等指標指向的物件只有一個欄位，而且是純量、`FName` 或 `FString` 時，會在指標的位移處輸出一筆帶有解參照鏈的 `Pointer ▸ Field` 記錄，而不是一個裡面只有一個子節點的資料夾（常見的「指向字串的指標」情況）。如果指向的物件有兩個以上的欄位，就保留群組，因為物件本身值得保留成一個獨立的節點。

### Dedup shared objects

**預設開啟。** 每個展開的物件只展開一次：同一個物件從好幾個欄位（或經由反向參照）連到時，**第一次**會完整展開，之後只顯示成平坦的 `(shared)` 指標。這樣可以避免展開到連結很多的物件（例如 World）時，匯出結果大到爆量、甚至記憶體不足。關閉時每個參照都會完整展開，在 **Drill Depth** 設得很高時，結果可能非常龐大。

### Skip system components

**預設開啟。** 在往下**展開**指標或結構的子節點時，略過類別屬於系統／引擎資源（Widget、SoundBase、Texture、Material、ParticleSystem、Niagara、AnimInstance）的欄位，讓 CE 匯出集中在遊戲玩法相關的資料。您**自己選取的**欄位一律保留，只會過濾展開後得到的子節點。遊戲玩法類別（Actor / Pawn / Character / 元件 / Controller / PlayerState / GameInstance）一律不會略過，容器（array/map/set）的元素也不會過濾。有欄位被略過時，會顯示「*N system fields hidden*」提示。

### Guess?

用**猜測**資料類型（pointer、float、int 等）填補已知 `UPROPERTY` 欄位之間的記憶體空隙 —— 對於揭露沒有反射中繼資料的原生（非反射）C++ 成員很有用，但雜訊較多。推測出來的列在欄位表中會以暗色顯示，而且不能修改。預設關閉；物件有記憶體配置、卻沒有任何反射欄位時，會自動勾選。*（單一工作階段有效 —— 不會在重啟後保留。）*

---

## 每個設定會影響哪些匯出？

| 設定 | Copy CE XML | Copy CE Field | CSX export | CE AA script |
|------|:-----------:|:-------------:|:----------:|:------------:|
| Collapse Pointer Nodes | ✅ | ✅ | — | — |
| Array Limit | ✅ | ✅ | ✅ | — |
| Preview（只影響顯示） | — | — | — | — |
| DropDown Limit | ✅ | ✅ | — | — |
| String Len | ✅ | ✅ | ✅ | — |
| Fabricate | — | ✅ | — | — |
| Drill Depth | ✅ | ✅ | ✅ | — |
| Append +Offset / +Type | ✅ | ✅ | — | — |
| Collapse chain | ✅ | ✅ | — | — |
| Flatten GAS / primitive-leaf / leaf records | ✅ | ✅ | — | — |
| Collapse single-leaf pointers | ✅ | ✅ | — | — |
| Dedup shared objects | ✅ | ✅ | — | — |
| Skip system components | ✅ | ✅ | — | — |
| AOB | ✅ | ✅ | — | 定錨根位址 |

## 相關頁面

- [Live Walker](Live-Walker-zh-TW)：**Copy CE XML** / **Copy CE Field** 與 CE Export Options 所在的分頁。
- [Instances](Instances-zh-TW)：受 **Deep container scan cap** 控制的 **Lookup** 深層掃描。
- [Value Search](Value-Search-zh-TW)：它的 **Deep** 選項，就相當於 **Locate in GWorld → Deep**。
