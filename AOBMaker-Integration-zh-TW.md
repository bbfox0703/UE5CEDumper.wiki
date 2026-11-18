🌐 [English](AOBMaker-Integration) · **繁體中文** · [日本語](AOBMaker-Integration-ja-JP)

# AOBMaker Integration

[AOBMaker](https://github.com/bbfox0703/AOBMaker-Release) 是一個**非必要**的 Cheat Engine DLL 外掛程式，另外還有一個搭配使用的 AOBMaker 應用程式。載入外掛程式之後，UE5CEDumper 就能直接操作 Cheat Engine：讓記憶體檢視器或反組譯器跳到指定位址、在位址清單加入已設定好型別的記錄、註冊符號、在 Structure Dissect 建立結構，以及把 Auto Assembler 指令碼或輔助指令碼加進目前開啟的 table，不必您自己複製貼上。

它**純粹是加分功能**：沒有它，UE5CEDumper 的核心功能也都能正常使用。有些功能在沒有 AOBMaker 時會*改用剪貼簿*；其餘的是*只有 AOBMaker 才能做*的功能，這時會自動禁用。

> 這些連線和遊戲本身的連線是**分開的**。UE5CEDumper 透過 `\\.\pipe\UE5DumpBfx_<PID>`（每個遊戲各有一條）和注入遊戲的 DLL 通訊，透過 `\\.\pipe\AOBMakerCEBridge` 和 AOBMaker 外掛程式通訊，透過 `\\.\pipe\AOBMaker` 和 AOBMaker 應用程式通訊。工具列上的「Connect」指的是連到遊戲 DLL；下方介紹的 AOBMaker 狀態則是另外獨立的。

## 連接 AOBMaker

1. 下載 AOBMaker：https://github.com/bbfox0703/AOBMaker-Release
2. （可略過）把它的 DLL 複製到 Cheat Engine 的 `autorun/` 資料夾，然後重新啟動 Cheat Engine。
3. 在 CE 的外掛程式設定中，把這個 DLL 加入為 CE 外掛程式。
4. 啟動遊戲並用 Cheat Engine 附加上去。UE5CEDumper 會自動偵測這條連線。
5. 只有 GObjects / GNames 的 **SYM** 需要這一步：另外啟動 AOBMaker 應用程式，而且要和 UE5DumpUI 用相同的權限等級執行。以系統管理員身分執行的 AOBMaker 應用程式，會拒絕不是以系統管理員身分執行的 UE5DumpUI。

**+CE** 產生的位元欄位記錄，以及 **SYM** 的結果（Cheat Engine 有沒有真的啟用這個符號），需要 AOBMaker v20260930 或更新的版本。外掛程式比較舊時，位元欄位的 bool 會以整個位元組加入，SYM 也會說它無法判斷；兩種情況下，狀態列都會說明原因。

### 工具列上的狀態

頂端工具列會顯示 **AOBMaker**，後面接著兩個圓點和一個 **⟳** 按鈕：

| 部分 | 顯示的內容 |
|------|---------------|
| **DLL** ● | Cheat Engine 裡的 AOBMaker 外掛程式。綠色：已連上，HEX、ASM、+CE 和 SYM 會直接送進 Cheat Engine。灰色：連不上；把滑鼠游標移到圓點上，會顯示原因。 |
| **UI** ● （粉紅色標籤） | AOBMaker 應用程式。綠色：正在執行。灰色：沒有執行。只有 GObjects / GNames 的 **SYM** 需要它。這個圓點每 3 秒會自己重新檢查一次，檢查時不會連到應用程式。 |
| **⟳** | 立刻重新檢查兩個圓點。 |

各個跳轉與新增記錄的按鈕在按下時也會重新偵測外掛程式，所以不需要手動更新。離線時，狀態訊息（以及 **System** 分頁）會說明*原因*，例如 *AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded*；或是 *AOBMaker pipe busy*，表示另一個程式佔用了外掛程式唯一的連線。這種情況下再開一個 Cheat Engine 也沒有用，請關掉那個程式，再按 **⟳**。

如果 Cheat Engine 開著的是別的處理程序，或是什麼都沒開，工具列的 AOBMaker 狀態後面會出現琥珀色的 **⚠ CE is not on this game**；它的工具提示會列出兩邊的處理程序。這時送出去的記錄，會指向錯誤的處理程序。UE5CEDumper 會在連上遊戲時、按 **⟳** 時、外掛程式重新連上時，以及 Cheat Engine 拒絕 **+CE** 記錄時檢查這件事。在 Cheat Engine 開好正確的遊戲之後，請按 **⟳** 清除這個警告。

### 各功能需要什麼

| 需要 | 功能 |
|------|------|
| 都不需要（改用剪貼簿） | [有替代做法的功能](#有替代做法的功能)中列出的功能 |
| AOBMaker 的 **Cheat Engine 外掛程式** | 其他所有 AOBMaker 功能：**HEX**、**ASM**、**+CE**、**INV**、**Freeze**、GWorld / &GEngine 的 **SYM**、**⚙ Write site in CE**、**Push to CE Structure Dissect**，以及下方的 Tools 選單項目和 Teleport 的推送功能 |
| 外掛程式**和 AOBMaker 應用程式** | GObjects 和 GNames 的 **SYM**（遊戲有匯出 GObjects 時，GObjects 除外） |

需要 AOBMaker 應用程式的按鈕，外觀和其他按鈕不同：有粉紅色的外框，還有一個小小的 **UI** 標記。工具列的 **UI** 圓點是綠色時，這個標記是粉紅色；圓點是灰色時，標記也會變成灰色。其他的 AOBMaker 按鈕都只需要外掛程式。

---

## 有替代做法的功能

不論有沒有連上 AOBMaker，這些功能都能用。**有連上 → 直接送進 Cheat Engine；沒連上 → 複製到剪貼簿**，讓您自己貼上（貼成 CE 記錄：在位址清單按右鍵 → Paste）。這些功能產生的都是 Cheat Engine 的 **Auto Assembler（AA）** 指令碼。

| 頁面 | 功能 | 有 AOBMaker | 沒有 AOBMaker（替代做法） |
|------|---------|---------------|--------------------|
| [Live Walker](Live-Walker-zh-TW) | **Copy CE AA Script**（物件資訊標題列上的 **AA** 按鈕） | 把註冊目前物件位址的 AA 指令碼加進 CE 的 table | 複製到剪貼簿 |
| [Live Walker](Live-Walker-zh-TW) | 函式上的 **AA(Baked)** | 把 baked 呼叫用的 AA 指令碼加進 CE | 複製到剪貼簿 |
| [Instances](Instances-zh-TW) | **AA**（**Copy CE AA Script** 欄） | 把「將這個實例註冊成符號」的 AA 指令碼加進 CE 的位址清單，加入時是未勾選的；勾選它就會註冊符號 | 複製到剪貼簿。Cheat Engine 不接受這個指令碼時，也會改成複製到剪貼簿，狀態列會說明是哪一種情況 |
| [Console](Console-zh-TW) | exec 指令的 **Copy AA Script (Baked)**（**AA(B)**），以及 Debug Camera 的 **Copy CE Script** | 把獨立可用的 AA 指令碼加進 CE | 複製到剪貼簿 |
| [Interesting Functions & Properties](Interesting-Funcs-and-Props-zh-TW) | 函式的 **Copy AA Script (Baked)**（**AA(B)**，Baked Invoke） | 把呼叫用的 AA 指令碼加進 CE | 複製到剪貼簿，並顯示一條提示，說明 *AA Script export will fall back to clipboard* |
| [Teleport](Teleport-zh-TW) | **Coordinate Library** 卡片上的 **Push to CE** | 把整個座標庫連同可篩選的挑選視窗，以一筆記錄加進 CE | 以可直接貼上的 CE 記錄格式複製到剪貼簿 |
| [Teleport](Teleport-zh-TW) | **God Mode** 與 **Keep Foreground** 卡片上的 **Add to CE**；**Global Pointers → Cheat Engine symbols** 卡片上的 **Get GWorld** / **Get GameEngine** | 把開關記錄或符號記錄加進 CE | 以可直接貼上的 CE 記錄格式複製到剪貼簿 |
| Tools 選單 | **Add "Inject DLL" Record to Current CE Table** | 在目前開啟的 table 加入一筆記錄，負責注入 `UE5Dumper.dll` 並啟動管道伺服器 | 以 CE XML 格式複製到剪貼簿，再自行貼上 |

> **Tools → Install CE autorun Helper (every table, permanent)…** 不需要 AOBMaker，也不需要獨立的 `.CT`：它會在 Cheat Engine 的 `autorun\` 資料夾寫入一個指令碼，讓每個 table 都能使用 `ue5_inject()`。

> Teleport 分頁上的 **Coordinate Library**、**Keep Foreground**、**See-through (occluders)** 和 **Standalone Trainer (no DLL)** 卡片，只有在實驗性功能開啟時才會出現（見 [System](System-zh-TW)）。

---

## 只有 AOBMaker 才能做的功能（沒有替代做法）

這些功能**一定要**有 AOBMaker。「操作 Cheat Engine 的介面」這件事，沒辦法用剪貼簿代替。沒有外掛程式時，按鈕會禁用（或按下後只會顯示 *"AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded"*）。如果有不需要 AOBMaker 的替代方式，會在表中註明。

### 結果的各列：Value Search、Instances、Snapshot、SPC Query

| 功能 | 需要 AOBMaker 來… | 沒有 AOBMaker 時 |
|---------|--------------------|-----------|
| 每一列的 **HEX** | 在 Cheat Engine 的十六進位檢視中顯示這一列的位址 | 按鈕禁用。請改用這一列的複製按鈕 |
| 每一列的 **+CE** | 把這個位址以已設定型別的記錄加進 CE 的**位址清單**，之後就能用 CE 的「Find out what accesses this address」 | 按鈕禁用 |

- [Value Search](Value-Search-zh-TW)：結果的每一列，以及群組搜尋明細中每個數值的那一列。沒有自己位址的群組列，兩個按鈕都不會出現。
- [Instances](Instances-zh-TW)：每個實例列和每個容器符合列（查詢的位址落在某個容器裡時，那個容器所屬的物件）都有 **HEX**；欄位列有 **HEX** 和 **+CE**。
- [Snapshot](Snapshot-zh-TW) 與 [SPC Query](SPC-Query-zh-TW)：和它們的複製按鈕一樣，只能用在這次遊戲執行期間擷取的資料。Snapshot 中陣列元素的那一列會被拒絕，因為快照只記下了它所屬物件的位址。

**+CE**（這裡和 Live Walker 都一樣）會把位元欄位的 bool 加成一筆 Binary 記錄，指向它自己的那個位元；字串則會加成一筆 String 記錄，這筆記錄會沿著字串的指標讀取，長度用 **⚙ Options** 裡的 **String Len:**。列舉和 FName 則以數值加入。

### 其他地方的 HEX：Object Tree、Class Pivot、Related

| 功能 | 需要 AOBMaker 來… |
|---------|--------------------|
| **Show in CE hex view (AOBMaker)**（[Object Tree](Object-Tree-zh-TW) 的右鍵選單） | 在 Cheat Engine 的十六進位檢視中顯示這個物件 |
| **HEX**（[Class Pivot](Class-Pivot-zh-TW)、[Related](Related-zh-TW)） | 在 Cheat Engine 的十六進位檢視中顯示這一列的物件 |

### 函式：ASM 與寫入位置

| 功能 | 需要 AOBMaker 來… | 沒有 AOBMaker 時 |
|---------|--------------------|-----------|
| 函式上的 **ASM**（[Live Walker](Live-Walker-zh-TW) 的 Functions 清單、[Interesting Funcs](Interesting-Funcs-and-Props-zh-TW)、[Live Funcs](Live-Funcs-zh-TW)）；**Props** 對話方塊，以及列出「哪些函式用到某個欄位或類別」的對話方塊（例如 **Find Func**）裡的 **⚙ Disassemble in CE** | 在 CE 的反組譯器開啟這個函式的原生程式碼，並把它以名為 `<function> (code)` 的記錄加進 table，讓您可以在記錄上按右鍵操作。函式沒有原生程式碼位址時，狀態列會說明 | 按鈕禁用 |
| [Call Trace](Call-Trace-zh-TW) 的 **Call stack** 分頁中，堆疊框架上的 **ASM** | 在 CE 的反組譯器開啟這個傳回位址。只能在讀取這份追蹤資料的那個遊戲仍然連線時使用 | 按鈕禁用。**Copy** 可以把位址複製到剪貼簿 |
| **Props** 對話方塊的 **⚙ Write site in CE** | 在 CE 的反組譯器開啟選取欄位的第一個寫入位置，也就是原生函式中寫入這個欄位的那一行指令。AOB 或程式碼注入就是從這裡開始 | 按鈕禁用。**Copy write sites** 不需要 AOBMaker，可以把這些位址一行一個複製下來 |

[Interesting Funcs](Interesting-Funcs-and-Props-zh-TW) 分頁的 **Props** 對話方塊，會在 **Write sites** 欄列出原生函式中寫入每個欄位的指令：第一個位址，以及另外還有幾個。這一格的工具提示會列出全部的位址，並標出哪些是*透過這個物件本身*寫入；標成*透過另一個指標*寫入的位置，並不保證寫的是這個物件的欄位。

### [Live Walker](Live-Walker-zh-TW)

| 功能 | 需要 AOBMaker 來… | 沒有 AOBMaker 時 |
|---------|--------------------|-----------|
| **HEX**（在欄位、指標目標、目前物件或 **Outer** 上） | 讓 Cheat Engine **Memory Viewer** 的十六進位窗格跳到該位址；狀態列會說明 Cheat Engine 跳到哪裡，或是為什麼沒有跳過去 | 按鈕禁用 |
| **+CE**（在欄位或指標目標上），以及 **+CE Field (flat)**（多選後一次加入） | 一鍵把位址以已設定型別的記錄，加進 CE 的**位址清單** | 按鈕禁用（請改用 **Copy CE XML** / **Copy CE Field**，把同樣的資料複製到剪貼簿） |
| 函式上的 **INV** | 把獨立可用的呼叫指令碼加進 CE（有參數時，CE 會跳出輸入表單） | 按鈕禁用。請改用 **AA(Baked)**，它有剪貼簿的替代做法 |
| **Export CSX → Push to CE Structure Dissect** | 把目前物件的結構，連同多層的子結構、位元欄位和字串，直接建立在 Cheat Engine 的 Structure Dissect 裡。它會在 **UE5CEDumper (DLL)** 底下加入一筆 **UE5CEDumper: Structure `<name>`** 記錄；勾選這筆記錄，就會重新建立結構。同一個結構再推送一次，會取代原本的結構。比 7.7 舊的 Cheat Engine，位元欄位的 bool 會顯示成整個位元組 | 選單項目禁用。請用 **CSX — CE 7.7+ (Binary bitfields)** 或 **CSX — Pre-CE 7.7 (Byte)** 存成 `.CSX` 檔，再匯入 CE |

### System 分頁

**System** 分頁（全域指標）提供直接跳到 CE 的按鈕。按下 **HEX** 或 **ASM** 之後，分頁頂端會說明 Cheat Engine 的檢視跳到哪裡，或是為什麼沒有跳過去。

| 功能 | 需要 AOBMaker 來… |
|---------|--------------------|
| **HEX**（GObjects / GNames / GWorld / FSparseDelegateStorage / &GEngine） | 讓 Memory Viewer 跳到該全域指標的位址 |
| **ASM**（上述五個指標各自的 **AOB:** 那一行） | 讓**反組譯器**跳到參照這個全域指標、被 AOB 掃描命中的那一行指令 |
| **SYM**（GWorld、&GEngine） | 產生 AA 指令碼，透過 AOB 掃描把 GWorld（`gworld_addr`）或 &GEngine 欄位（`gengine_addr`）註冊成 CE 符號。每次啟用這筆記錄都會重新掃描，所以遊戲重啟後仍可正常使用 |
| **SYM**（GObjects、GNames；**還需要 AOBMaker 應用程式**） | 用同樣的方式註冊 GObjects（`gobjects_addr`）或 GNames（`gnames_addr`），AOB 由 AOBMaker 應用程式產生。只有在符號會落在 DLL 找到的位址上時，才會送出；否則分頁會顯示 *Not pushed* 和原因 |

接著，**SYM** 會說明 Cheat Engine 有沒有真的啟用這個符號；沒有啟用時，會以紅字顯示 Cheat Engine 給的原因。如果外掛程式沒有及時回應，指令碼可能還是已經加進去了：請先看看 Cheat Engine 的位址清單，再決定要不要重按 **SYM**。

**會匯出全域變數的遊戲**（*Satisfactory* 和其他模組化建置的遊戲）沒有可以掃描的 AOB。在這類遊戲上，GWorld、&GEngine 和 GObjects 的 **SYM** 會改用遊戲匯出的符號來註冊。Cheat Engine 在啟用記錄時會依名稱解析這個匯出符號，所以遊戲重啟或更新後仍可正常使用；這時 GObjects 的 **SYM** 也不需要 AOBMaker 應用程式（按鈕上不會有粉紅色標記）。這項功能需要和 UI 相同建置的 DLL：如果 System 分頁顯示 **⚠ DLL outdated — redeploy from Proxy Deploy tab (game must be closed)**，請先重新部署。

### [Properties](Properties-zh-TW)

| 功能 | 需要 AOBMaker 來… | 沒有 AOBMaker 時 |
|---------|--------------------|-----------|
| **Freeze** | 產生 AA 指令碼，把這個屬性在該類別**所有執行中的實例**上鎖定，並加進目前開啟的 CE table | 按鈕**禁用**；滑鼠移過去會說明如何安裝外掛程式 |

**Freeze** 會跟著工具列的狀態：只要 **⟳** 或任何一個面板找到外掛程式，它就會變成可以按。

### Tools 選單

| 功能 | 需要 AOBMaker 來… | 沒有 AOBMaker 時 |
|---------|--------------------|-----------|
| **Inject Helper into Current CE Table** | 把 `ue5_invoke_helper.lua` 嵌入目前開啟的 `.CT`，讓 Baked Invoke 指令碼可以執行 | 改用 **Export CE Helper Lua File...** 把輔助檔存到磁碟，再手動加進 CE |
| **Inject Freeze Helper into Current CE Table** | 把 `ue5_freeze_helper.lua` 嵌入目前開啟的 `.CT`，讓 Freeze 記錄可以運作 | 改用 **Export Freeze Helper Lua File...** 存檔後手動加入 |
| **Add Auto Structure Dissect to Current CE Table** | 把 `ue5_dissect.lua` 嵌入目前開啟的 `.CT`，並加入一筆未勾選的記錄 **UE5CEDumper: Auto Structure Dissect (UObjects)**。這筆記錄勾選時，Cheat Engine 的 Structure Dissect 會依 UE 的反射資訊，自動為任何 UObject 位址填好結構。遊戲裡必須有 `UE5Dumper.dll` | 自行把 `ue5_dissect.lua`（和 `UE5CEDumper.CT` 放在一起提供）載入 CE，再呼叫它的 `enableAutoCallback()` |

> ⚠ **Cheat Engine 7.7** 有自己的 Unreal Engine 結構解析功能。Auto Structure Dissect 勾選期間，Cheat Engine 的 *Unreal Engine → Use when dissecting structures* 會被關掉；取消勾選我們的記錄後，會再恢復原狀。在這段期間請不要再把它勾回來：兩者同時開啟時，結果無法預期。Cheat Engine 7.6 或更舊的版本沒有這個選單，不受影響。

如果 Cheat Engine 替您取消勾選這筆記錄（例如遊戲重啟時，您讓 Cheat Engine 停用它的項目），或是您刪除了這筆記錄，Auto Structure Dissect 就會關閉，Cheat Engine 自己的結構解析功能也會恢復。等遊戲再次載入 DLL 執行時，請再勾選一次這筆記錄。

### Teleport 分頁

| 功能 | 需要 AOBMaker 來… | 沒有 AOBMaker 時 |
|---------|--------------------|-----------|
| **Add action records to CE** | 把 17 筆傳送記錄（Save 1-3、Recall 1-3、Recall last、BugIt、BugItGo、Cursor、Get POV、Get current coords、TP facing direction、TP to coordinates、Cursor ON、Cursor OFF、Clear all）、4 個移動相關的開關（Move Speed、Gravity、Super Jump、Gravity Direction）、2 個時間開關（World、Player），以及實驗性功能開啟時的 4 個 Fly 開關，直接加進 CE 的位址清單 | 改用 **Save .CT…**，把同樣的記錄存成 `.CT` 檔，再用 CE 開啟 |
| **See-through (occluders)** 卡片上的 **Add to CE** | 加入一筆開關記錄（勾選 = ON，取消 = OFF），透過 DLL 控制 See-through | 按鈕禁用 |
| **Coordinate Library** 卡片上的 **Push to CE (no DLL)** | 加入一個以直接寫入記憶體方式傳送的座標挑選工具，不需要注入 DLL | **按鈕禁用。** 這裡刻意不提供剪貼簿的替代做法：這個指令碼會呼叫 **Standalone Trainer** 的 Setup 記錄所定義的輔助函式，而這些只能透過 AOBMaker 送進去；貼上的複本絕對無法運作。請改用 **Push to CE**（需要 DLL 的版本） |
| **Standalone Trainer (no DLL)** 卡片上的 **Export to CE (this game/version)** *（實驗性功能）* | 加入已經把數值寫死、不需要 DLL 的 trainer 記錄（Setup + Move Speed / Gravity / Super Jump / God Mode / 座標傳送）。所有記錄加入時都是未勾選的：請先勾選 **UE5 Trainer: Setup (tick this first)**，再勾選想用的功能 | 按鈕禁用，理由同上：這些記錄必須整組一起加入 |

---

## 更新 UE5CEDumper 之後

已經在 Cheat Engine table 裡的記錄和指令碼，會保留建立當時的指令碼內容；更新 UE5CEDumper 不會改動它們。要讓您正在使用的 table 換成新版本，請這樣做：

1. **Auto Structure Dissect**：取消勾選並刪除舊的 **UE5CEDumper: Auto Structure Dissect (UObjects)** 記錄，再執行一次 **Tools → Add Auto Structure Dissect to Current CE Table**，然後勾選新的記錄。
2. **呼叫用的輔助程式**：再執行一次 **Tools → Inject Helper into Current CE Table**，它會取代 table 裡原本的那一份。
3. **開關記錄與動作記錄**（Debug Camera、Fly、God Mode、Keep Foreground、See-through、移動、時間，以及 trainer 的座標傳送）：刪除舊的記錄，再重新推送或複製一次。

如果您使用 Proxy DLL，也請在 [Proxy Deploy](Proxy-Deploy-zh-TW) 分頁重新部署，讓遊戲裡的 DLL 和 UI 版本一致。

---

## 運作方式（簡介）

這條連線會以「長度前綴 + JSON」的格式送訊息給外掛程式：`NavigateHexView`（HEX）、`NavigateDisassembler`（ASM）、`CreateMemoryRecord` 與 `CreateRecordTree`（+CE，以及 ASM 加入的記錄）、`CreateAAScript`（AA / Freeze / Teleport / Structure Dissect 以及其他記錄）、`CreateSymbolScript`（SYM）、Tools 選單的 Lua 檔案使用的 `InjectTableFile`，以及檢查「CE is not on this game」用的 `GetAttachedProcess`。GObjects / GNames 的 **SYM** 還會向 AOBMaker 應用程式要一段 AOB（`GenerateAob`）。每次請求都會重新連線，使用時也會重新確認能不能連上，所以關閉或重新開啟 Cheat Engine 都不會有問題；工具列的圓點會在下次按按鈕或按 **⟳** 時更新。

---

## 相關頁面

- [Live Walker](Live-Walker-zh-TW)：**AA** / **HEX** / **+CE** / **INV** / **ASM** / **AA(Baked)** 按鈕，以及 **Push to CE Structure Dissect**
- [Value Search](Value-Search-zh-TW)、[Instances](Instances-zh-TW)、[Snapshot](Snapshot-zh-TW)、[SPC Query](SPC-Query-zh-TW)：結果列上的 **HEX** / **+CE**
- [Properties](Properties-zh-TW)：**Freeze** 按鈕
- [Console](Console-zh-TW)：Baked Invoke 的 **AA(B)** 與 Debug Camera
- [Interesting Functions & Properties](Interesting-Funcs-and-Props-zh-TW)：Baked Invoke 的 **AA(B)**、**ASM**，以及 **Props** 對話方塊的寫入位置
- [Live Funcs](Live-Funcs-zh-TW) 與 [Call Trace](Call-Trace-zh-TW)：函式與堆疊框架上的 **ASM**
- [Teleport](Teleport-zh-TW)：**Add action records to CE**、各卡片的 **Add to CE**，以及 **Coordinate Library** 的推送功能
- [System](System-zh-TW)：**HEX / ASM / SYM** 按鈕
- [Quick Start](Quick-Start-zh-TW)
