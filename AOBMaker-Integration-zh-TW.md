🌐 [English](AOBMaker-Integration) · **繁體中文** · [日本語](AOBMaker-Integration-ja-JP)

# AOBMaker Integration

[AOBMaker](https://github.com/bbfox0703/AOBMaker-Release) 是一個**非必要**的 Cheat Engine DLL 外掛程式。載入它之後，UE5CEDumper 就能直接操作 Cheat Engine：讓記憶體檢視器跳到指定位址、在位址清單加入已設定好型別的記錄、註冊符號，以及把 Auto Assembler 指令碼或輔助指令碼加進目前開啟的 table，不必您自己複製貼上。

它**純粹是加分功能**：沒有它，UE5CEDumper 的核心功能也都能正常使用。有些功能在沒有 AOBMaker 時會*改用剪貼簿*；少數幾個是*只有 AOBMaker 才能做*的功能，這時會自動禁用。

> 這條連線和遊戲本身的連線是**分開的**。UE5CEDumper 透過 `\\.\pipe\UE5DumpBfx` 和注入遊戲的 DLL 通訊，透過 `\\.\pipe\AOBMakerCEBridge` 和 AOBMaker 外掛程式通訊。工具列上的「Connect」指的是連到遊戲 DLL；下方介紹的 AOBMaker 狀態標籤則是另外獨立的。

## 連接 AOBMaker

1. 下載 AOBMaker：https://github.com/bbfox0703/AOBMaker-Release
2. （可略過）把它的 DLL 複製到 Cheat Engine 的 `autorun/` 資料夾，然後重新啟動 Cheat Engine。
3. 在 CE 的外掛程式設定中，把這個 DLL 加入為 CE 外掛程式。
4. 啟動遊戲並用 Cheat Engine 附加上去。UE5CEDumper 會自動偵測這條連線。

頂端工具列有一個狀態標籤，會顯示 **AOBMaker · Connected**（外掛程式連得上）或 **AOBMaker · Offline**，旁邊的 **⟳** 按鈕可以重新偵測。各個跳轉與新增記錄的按鈕在按下時也會重新偵測，所以這個標籤只是讓您一眼看出狀態，不需要手動更新。離線時，狀態訊息（以及 **System** 分頁）會說明*原因*，例如 *AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded*；或是 *AOBMaker pipe busy*，表示另一個程式佔用了外掛程式唯一的連線。這種情況下再開一個 Cheat Engine 也沒有用，請關掉那個程式，再按 **⟳**。

---

## 有替代做法的功能

不論有沒有連上 AOBMaker，這些功能都能用。**有連上 → 直接送進 Cheat Engine；沒連上 → 複製到剪貼簿**，讓您自己貼上（貼成 CE 記錄：在位址清單按右鍵 → Paste）。這些功能產生的都是 Cheat Engine 的 **Auto Assembler（AA）** 指令碼。

| 頁面 | 功能 | 有 AOBMaker | 沒有 AOBMaker（替代做法） |
|------|---------|---------------|--------------------|
| [Live Walker](Live-Walker-zh-TW) | **Copy CE AA Script**（物件資訊標題列上的 **AA** 按鈕） | 把註冊目前物件位址的 AA 指令碼加進 CE 的 table | 複製到剪貼簿 |
| [Live Walker](Live-Walker-zh-TW) | 函式上的 **AA(Baked)** | 把 baked 呼叫用的 AA 指令碼加進 CE | 複製到剪貼簿 |
| [Console](Console-zh-TW) | exec 指令的 **Copy AA Script (Baked)**（**AA(B)**），以及 Debug Camera 的 **Copy CE Script** | 把獨立可用的 AA 指令碼加進 CE | 複製到剪貼簿 |
| [Interesting Functions & Properties](Interesting-Funcs-and-Props-zh-TW) | 函式的 **Copy AA Script (Baked)**（**AA(B)**，Baked Invoke） | 把呼叫用的 AA 指令碼加進 CE | 複製到剪貼簿，並顯示一條提示，說明 *AA Script export will fall back to clipboard* |
| [Teleport](Teleport-zh-TW) | **Coordinate Library** 卡片上的 **Push to CE** | 把整個座標庫連同可篩選的挑選視窗，以一筆記錄加進 CE | 以可直接貼上的 CE 記錄格式複製到剪貼簿 |
| [Teleport](Teleport-zh-TW) | **God Mode** 與 **Keep Foreground** 卡片上的 **Add to CE**；**Global Pointers → Cheat Engine symbols** 卡片上的 **Get GWorld** / **Get GameEngine** | 把開關記錄或符號記錄加進 CE | 以可直接貼上的 CE 記錄格式複製到剪貼簿 |
| Tools 選單 | **Add "Inject DLL" Record to Current CE Table** | 在目前開啟的 table 加入一筆記錄，負責注入 `UE5Dumper.dll` 並啟動管道伺服器 | 以 CE XML 格式複製到剪貼簿，再自行貼上 |

> **Tools → Install CE autorun Helper (every table, permanent)…** 不需要 AOBMaker，也不需要獨立的 `.CT`：它會在 Cheat Engine 的 `autorun\` 資料夾寫入一個指令碼，讓每個 table 都能使用 `ue5_inject()`。

---

## 只有 AOBMaker 才能做的功能（沒有替代做法）

這些功能**一定要**有 AOBMaker。「操作 Cheat Engine 的介面」這件事，沒辦法用剪貼簿代替。沒有外掛程式時，按鈕會禁用（或按下後只會顯示 *"AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded"*）。如果有不需要 AOBMaker 的替代方式，會在表中註明。

### [Live Walker](Live-Walker-zh-TW)

| 功能 | 需要 AOBMaker 來… | 沒有 AOBMaker 時 |
|---------|--------------------|-----------|
| **HEX**（在欄位、指標目標、目前物件或 **Outer** 上） | 讓 Cheat Engine **Memory Viewer** 的十六進位窗格跳到該位址 | 按鈕沒反應或禁用 |
| **+CE**（在欄位或指標目標上），以及 **+CE Field (flat)**（多選後一次加入） | 一鍵把位址以已設定型別的記錄，加進 CE 的**位址清單** | 按鈕禁用（請改用 **Copy CE XML** / **Copy CE Field**，把同樣的資料複製到剪貼簿） |
| 函式上的 **INV** | 把獨立可用的呼叫指令碼加進 CE（有參數時，CE 會跳出輸入表單） | 按鈕禁用。請改用 **AA(Baked)**，它有剪貼簿的替代做法 |

### System 分頁

**System** 分頁（全域指標）提供直接跳到 CE 的按鈕：

| 功能 | 需要 AOBMaker 來… |
|---------|--------------------|
| **HEX**（GObjects / GNames / GWorld / FSparseDelegateStorage / &GEngine） | 讓 Memory Viewer 跳到該全域指標的位址 |
| **ASM**（GObjects / GNames / GWorld） | 讓**反組譯器**跳到參照這個全域指標、被 AOB 掃描命中的那一行指令 |
| **SYM**（GWorld、&GEngine） | 產生 AA 指令碼，透過 AOB 掃描把 GWorld（`gworld_addr`）或 &GEngine 欄位（`gengine_addr`）註冊成固定的 CE 符號（遊戲重啟後仍可正常使用） |

### [Properties](Properties-zh-TW)

| 功能 | 需要 AOBMaker 來… | 沒有 AOBMaker 時 |
|---------|--------------------|-----------|
| **Freeze** | 產生 AA 指令碼，把這個屬性在該類別**所有執行中的實例**上鎖定，並加進目前開啟的 CE table | 按鈕**禁用**；滑鼠移過去會說明如何安裝外掛程式 |

### Tools 選單

| 功能 | 需要 AOBMaker 來… | 沒有 AOBMaker 時 |
|---------|--------------------|-----------|
| **Inject Helper into Current CE Table** | 把 `ue5_invoke_helper.lua` 嵌入目前開啟的 `.CT`，讓 Baked Invoke 指令碼可以執行 | 改用 **Export CE Helper Lua File...** 把輔助檔存到磁碟，再手動加進 CE |
| **Inject Freeze Helper into Current CE Table** | 把 `ue5_freeze_helper.lua` 嵌入目前開啟的 `.CT`，讓 Freeze 記錄可以運作 | 改用 **Export Freeze Helper Lua File...** 存檔後手動加入 |

### Teleport 分頁

| 功能 | 需要 AOBMaker 來… | 沒有 AOBMaker 時 |
|---------|--------------------|-----------|
| **Add action records to CE** | 把所有傳送動作的指令碼（Save/Recall 姿勢、BugItGo、傳送到游標、朝面向傳送、傳送到座標、Cursor ON/OFF、清除標記等），以及 Move Speed / Gravity / Super Jump 的開關記錄，直接加進 CE 的位址清單 | 改用 **Save .CT…**，把同樣的動作存成 `.CT` 檔，再用 CE 開啟 |
| **See-through (occluders)** 卡片上的 **Add to CE** | 加入一筆開關記錄（勾選 = ON，取消 = OFF），透過 DLL 控制 See-through | 按鈕禁用 |
| **Coordinate Library** 卡片上的 **Push to CE (no DLL)** | 加入一個以直接寫入記憶體方式傳送的座標挑選工具，不需要注入 DLL | **按鈕禁用。** 這裡刻意不提供剪貼簿的替代做法：這個指令碼會呼叫 **Standalone Trainer** 的 Setup 記錄所定義的輔助函式，而這些只能透過 AOBMaker 送進去；貼上的複本絕對無法運作。請改用 **Push to CE**（需要 DLL 的版本） |
| **Standalone Trainer (no DLL)** 卡片上的 **Export to CE (this game/version)** *（實驗性功能）* | 加入已經把數值寫死、不需要 DLL 的 trainer 記錄（Setup + Move Speed / Gravity / Super Jump / God Mode / 座標傳送） | 按鈕禁用，理由同上：這些記錄必須整組一起加入，而且 Setup 要自動啟用 |

---

## 運作方式（簡介）

這條連線會以「長度前綴 + JSON」的格式送訊息給外掛程式：`NavigateHexView`（HEX）、`NavigateDisassembler`（ASM）、`CreateAAScript`（AA / Freeze / Teleport 以及其他記錄）、`CreateSymbolScript`（SYM），以及 Tools 選單的輔助 Lua 項目使用的 `InjectTableFile`。每次請求都會重新連線，使用時也會重新確認能不能連上，所以關閉或重新開啟 Cheat Engine 都不會有問題；工具列的狀態標籤會在下次按按鈕或按 **⟳** 時更新。

---

## 相關頁面

- [Live Walker](Live-Walker-zh-TW)：**AA** / **HEX** / **+CE** / **INV** / **AA(Baked)** 按鈕
- [Properties](Properties-zh-TW)：**Freeze** 按鈕
- [Console](Console-zh-TW)：Baked Invoke 的 **AA(B)** 與 Debug Camera
- [Interesting Functions & Properties](Interesting-Funcs-and-Props-zh-TW)：Baked Invoke 的 **AA(B)**
- [Teleport](Teleport-zh-TW)：**Add action records to CE**、各卡片的 **Add to CE**，以及 **Coordinate Library** 的推送功能
- [System](System-zh-TW)：**HEX / ASM / SYM** 按鈕
- [Quick Start](Quick-Start-zh-TW)
