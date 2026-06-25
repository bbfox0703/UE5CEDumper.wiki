🌐 [English](AOBMaker-Integration) · **繁體中文** · [日本語](AOBMaker-Integration-ja-JP)


# AOBMaker 整合

[AOBMaker](https://opencheattables.com/viewtopic.php?t=1788) 是一個 **選用的** Cheat Engine DLL 外掛。當它被載入時，UE5CEDumper 可以直接驅動 Cheat Engine — 跳轉其記憶體檢視器到某個位址、新增型別化的位址列表記錄、註冊符號，以及將 Auto Assembler / 輔助指令碼注入開啟的資料表 — 而不必讓你複製貼上。

它 **純粹是一項增強功能**：UE5CEDumper 的每個核心功能都無需它而可正常運作。某些功能在 AOBMaker 不存在時會 *退回到剪貼簿*；少數功能 *專需 AOBMaker*，並在無法使用時停用自己。

> 這是一個 **獨立的** 連線，與主要遊戲連結分開。UE5CEDumper 透過 `\\.\pipe\UE5DumpBfx` 與遊戲的注入 DLL 通信，透過 `\\.\pipe\AOBMakerCEBridge` 與 AOBMaker 外掛通信。工具列中的「連線」指的是遊戲 DLL；下面的 AOBMaker 晶片是獨立的。

## 連接 AOBMaker

1. 下載 AOBMaker（需要註冊）：https://opencheattables.com/viewtopic.php?t=1788
2. （選用）將其 DLL 複製到 Cheat Engine 的 `autorun/` 資料夾並重新啟動 Cheat Engine。
3. 在 CE 外掛設定中，將 DLL 新增為 CE 外掛。
4. 執行遊戲並附加 Cheat Engine。UE5CEDumper 會自動探測橋接。

頂部工具列中的狀態晶片顯示 **AOBMaker · Connected**（外掛可達到）或 **AOBMaker · Offline**，並附帶一個 **⟳** 按鈕用於重新探測。導覽/記錄按鈕在使用時也會重新探測，所以晶片只是一個快速查看指示器 — 你不必手動刷新它。

---

## 具有退回選項的功能

無論 AOBMaker 是否已連接，這些功能都可運作。**已連接 → 直接推送到 Cheat Engine。離線 → 複製到剪貼簿** 以供貼上。所有這些都會產生 Cheat Engine **Auto Assembler (AA)** 指令碼。

| 頁面 | 功能 | 使用 AOBMaker | 不使用（退回） |
|------|---------|---------------|--------------------|
| [Live Walker](Live-Walker-zh-TW) | **Copy CE AA Script**（物件資訊標題中的 **AA** 按鈕） | 登錄目前物件位址的 AA 指令碼被注入到 CE 的資料表 | 複製到剪貼簿 |
| [Console](Console-zh-TW) | exec 命令上的 **Copy AA Script (Baked)** (**AA(B)**)，以及偵錯攝影機上的 **Copy CE Script** | 獨立的 AA 指令碼被注入到 CE | 複製到剪貼簿 |
| [Interesting Functions & Properties](Interesting-Funcs-and-Props-zh-TW) | 函式的 **Copy AA Script (Baked)** (**AA(B)**) （烘焙呼叫） | 呼叫 AA 指令碼被注入到 CE | 複製到剪貼簿 — 一個橫幅說明 *「AOBMaker 外掛未找到 — AA 指令碼匯出將退回到剪貼簿」* |

---

## 僅限 AOBMaker 的功能（無退回選項）

這些 **需要** AOBMaker — 對於「驅動 Cheat Engine 的 UI」沒有剪貼簿等同物。沒有外掛的情況下按鈕被停用（或其操作只是報告 *「AOBMaker 未連接 — 使用已載入外掛的 CE 開啟」*）。在存在非 AOBMaker 替代方案的情況下，會予以標註。

### [Live Walker](Live-Walker-zh-TW)

| 功能 | 需要 AOBMaker 來… | 不使用 |
|---------|--------------------|-----------|
| **HEX**（在欄位、指標目標、目前物件或 **Outer** 上） | 跳轉 Cheat Engine 的 **Memory Viewer** 十六進制窗格到該位址 | 按鈕無作用 / 已停用 |
| **+CE**（在欄位、多選批次或指標目標上） | 一鍵將位址新增到 CE 的 **位址列表** 作為型別化記憶體記錄 | 狀態讀取「AOBMaker 未連接」— 沒有任何內容被新增（改用 **Copy CE XML** / **Copy CE Field** 將相同資料放到剪貼簿） |

### System 標籤

**System** 標籤（全域指標）使用直接 CE 導覽公開引擎全域變數：

| 功能 | 需要 AOBMaker 來… |
|---------|--------------------|
| **HEX** （GObjects / GNames / GWorld） | 跳轉 Memory Viewer 到該全域變數的位址 |
| **ASM** （GObjects / GNames / GWorld） | 跳轉 **反組譯器** 到參考該全域變數的 AOB 掃描命中指令 |
| **SYM** （GWorld） | 產生一個 AA 指令碼，透過 AOB 掃描將 GWorld 登錄為持久的 CE 符號（在重新啟動時存留） |

### [Properties](Properties-zh-TW)

| 功能 | 需要 AOBMaker 來… | 不使用 |
|---------|--------------------|-----------|
| **Freeze** | 建置一個 AA 指令碼，鎖定其類別的 **每個即時執行個體** 中的屬性，並將其注入開啟的 CE 資料表 | 按鈕被 **停用**；其工具提示說明如何安裝外掛 |

### Tools 功能表

| 功能 | 需要 AOBMaker 來… | 不使用 |
|---------|--------------------|-----------|
| **Inject Helper into Current CE Table** | 將 `ue5_invoke_helper.lua` 嵌入目前開啟的 `.CT`，以便烘焙呼叫指令碼執行 | 使用 **Export … Helper Lua File** 將輔助程式儲存到磁碟並手動新增到 CE |
| **Inject Freeze Helper into Current CE Table** | 將 `ue5_freeze_helper.lua` 嵌入開啟的 `.CT`，以便 Freeze 記錄運作 | 使用相符的 **Export … Freeze Helper** 將其儲存並手動新增 |

### Teleport 標籤

| 功能 | 需要 AOBMaker 來… | 不使用 |
|---------|--------------------|-----------|
| **Add action records to CE** | 將所有傳送點操作指令碼（儲存/回復姿勢、BugItGo、到遊標、朝向傳送、傳送到座標、遊標 ON/OFF、清除標記…）直接推送到 CE 的位址列表 | 使用 **Save .CT** 將相同操作寫入一個 `.CT` 檔案，你在 CE 中開啟它 |

---

## 工作方式（簡述）

橋接會將換行符無關的 JSON 訊息（長度前綴）傳送到外掛：`NavigateHexView` (HEX)、`NavigateDisassembler` (ASM)、`CreateAAScript` (AA / SYM / Freeze / Teleport) 和 `CreateSymbolScript`，加上用於輔助 Lua 功能表項目的資料表檔案注入。它在每次請求時重新連接並重新檢查可用性，所以關閉或重新開啟 Cheat Engine 會被優雅地處理 — 工具列晶片在下次按下按鈕或按下 **⟳** 時只會更新。

---

## 相關

- [Live Walker](Live-Walker-zh-TW) — **AA** / **HEX** / **+CE** 按鈕
- [Properties](Properties-zh-TW) — **Freeze** 按鈕
- [Console](Console-zh-TW) — 烘焙呼叫 **AA(B)** + 偵錯攝影機
- [Interesting Functions & Properties](Interesting-Funcs-and-Props-zh-TW) — 烘焙呼叫 **AA(B)**
- [Quick Start](Quick-Start-zh-TW)
