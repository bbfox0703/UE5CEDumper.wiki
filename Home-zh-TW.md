🌐 [English](Home) · **繁體中文** · [日本語](Home-ja-JP)

# UE5CEDumper Wiki

**UE5CEDumper** 是一款 C++ DLL + Cheat Engine Lua 橋接的 **Unreal Engine 執行階段資料傾印工具**，支援 **UE4 (4.11+)** 和 **UE5 (5.0 – 5.8)**。它可以定位全域引擎指標（GObjects / GNames / GWorld），遍歷即時 `UObject` / `UStruct` 層級結構，並透過 Avalonia GUI 串流化顯示所有內容，用於瀏覽、實例搜尋和 Cheat Engine 匯出 —— 位移是 **動態發現** 的（不使用寫死的方式），因此一般來說、新遊戲和引擎次版本通常無需任何更改就能運行。

> 📌 **本 Wiki 是針對 build 3743 撰寫的文件。** 後續版本新增或變更的功能，本文件不一定會同步更新。

---

## 📖 頁面

**開始使用**

| 頁面 | 涵蓋內容 |
|------|----------------|
| **[Quick Start: Install & Run](Quick-Start-zh-TW)** | 將 UE5CEDumper 注入 (injection) 遊戲並查看即時資料 —— 透過 **Proxy DLL**（建議使用，不需要 Cheat Engine）、**經Cheat Engine 進行 DLL 注入**，或使用 UE5DumpUI 直接注入已經在執行的遊戲（不需要 Cheat Engine，也不必重開遊戲）。 |
| **[Proxy Deploy](Proxy-Deploy-zh-TW)** | 使用 **Scan Steam**（不在 Steam 的遊戲用 **Scan Drives**）偵測遊戲，並部署四種代理 DLL 之一；更新/重新部署/移除；先嘗試 `version.dll`，若無法載入或導致遊戲崩潰，則改用其他代理、**Inject into running game…** 或 CE DLL 注入。 |

**瀏覽物件圖**

| 頁面 | 涵蓋內容 |
|------|----------------|
| **[Object Tree](Object-Tree-zh-TW)** | 左側列出所有具名 UObject 的階層；可以用一個或多個關鍵字篩選，也可以把類別名稱傳給 **Instances** 分頁處理。 |
| **[Classes](Classes-zh-TW)** | 類別清單瀏覽器：**Load** 遊戲的 UClass，依名稱、父類別、套件篩選，再從各個類別跳到 **inst** / **Walk Class** / **Find Func**。 |
| **[Class Struct](Class-Struct-zh-TW)** | 某個類別的完整靜態結構宣告：每個 UPROPERTY 的位移、型別、大小，以及繼承鏈，不需要存在中的實例。 |
| **[Instances](Instances-zh-TW)** | 依類別或物件名稱尋找，貼上位址反查是哪個物件，並用 **Locate in GWorld** 確認從目前的遊戲世界找得到它。 |
| **[Live Walker](Live-Walker-zh-TW)** | 核心瀏覽器 —— **Start from GWorld**（或 **GameEngine**），能由GWorld逐步深入到欄位/指標、改變其內容，以及其如何產生 Cheat Engine 資料（**Copy CE XML** vs **Copy CE Field**）。 |
| **[Options & CE Export Options](Options-and-CE-Export-Options-zh-TW)** | 逐項說明兩個設定選單裡每個項目的作用：工具列的 **⚙ Options** 彈出選單（陣列 / 預覽上限、深入層數、CE 字串長度、定位深度），以及 Live Walker 的 **Options** 選單（也就是 *CE Export Options*：描述格式、指標鏈收合、結構攤平、去除重複）。 |
| **[Related](Related-zh-TW)** | 一個 *輔助工具*，設計上理念是目前選定的物件、由該物件出發，顯示其直接擁有的關係（類別/外部、Controller↔Pawn、元件、GAS ASC/AttributeSet）+ 🎯 目標偵測 —— 並說明其僅限輔助性的限制。 |
| **[Dump Explorer](Dump-Explorer-zh-TW)** | 「Dump All」`.jsonl` 的**離線**瀏覽器：用一個關鍵字搜尋所有 class / property / function / struct / enum，並分成**目前遊戲中存在的**（🡒 Jump / 🔍 Instances）和不存在的；**Compare…** 會把同一款遊戲兩份 dump 之間的差異寫成 HTML 報告。沒有連線遊戲也能用。 |

**搜尋與分析**

| 頁面 | 涵蓋內容 |
|------|----------------|
| **[Value Search](Value-Search-zh-TW)** | 單值和多值（群組）掃描、設定條件、**Locate in GWorld** —— 加上說明什麼是 **Native-C** 資料、為什麼遊戲有這種資料，以及為什麼一般掃描找不到。 |
| **[Properties](Properties-zh-TW)** | 透過 **名稱** 跨所有類別搜尋 UPROPERTY 欄位（可選多層次的資料結構/深入容器內部探勘）—— 用於當你知道欄位叫「Health」但不知道哪個類別持有它時。 |
| **[Interesting Functions & Properties](Interesting-Funcs-and-Props-zh-TW)** | 利用評估分數來列出候選清單 —— 直接跳至傳送/傷害/金錢函式和 HP/金錢/屬性等數值，而不是手動掃描數千個。**Props** 對話框會列出一個函式用到的欄位；如果是原生函式，還會列出寫入每個欄位的位置。 |
| **[Console](Console-zh-TW)** | 找出並一鍵呼叫 **UFUNCTION(exec)** 指令（開發者有做好的作弊函式），並說明：為什麼大部分引擎內建的 `UCheatManager` 作弊管理員在 Shipping 建置中沒有作用（遊戲從來沒有建立為 CheatManager 這個空骨架中填入相關程式碼），而遊戲自己的指令通常仍然有效。 |
| **[Live Funcs](Live-Funcs-zh-TW)** | **依行為**找函式：錄下做某個動作（開商店、衝刺）時、遊戲實際呼叫了哪些 UFunction，並把引發這個動作的入口函式排到最上面；也可以錄一段閒置時間，標出**週期性計時器**的回呼函式。函式名稱猜不到時，它是 Interesting Functions 的互補工具。開啟實驗性功能後，同一次記錄還能保留呼叫追蹤，交給 **Call Trace** 分頁查看。 |

**即時工具**

| 頁面 | 涵蓋內容 |
|------|----------------|
| **[Teleport](Teleport-zh-TW)** | 即時的玩家工具箱 —— 讀取你的 pawn／攝影機視角、到處傳送（markers、游標、座標、面對的方向，或已儲存的 **Coordinate Library**），並試著強制啟用常見的作弊功能 (如果本來遊戲中就存在時才有效)（God Mode、Move Speed、Gravity、Super Jump、Gravity Direction、Time Dilation、Debug Camera），外加 Global Pointers → CE symbols 與 CE 匯出。部分卡片（Coordinate Library、Fly、See-through 等）為實驗性功能。分頁上方的 **Block AI writes** 可以擋下所有 AI 用戶端的修改，每張卡片也會顯示還有誰持有該功能。 |

**Cheat Engine 整合**

| 頁面 | 涵蓋內容 |
|------|----------------|
| **[System](System-zh-TW)** | 狀態儀表板 —— 定位到 **GObjects / GNames / GWorld** 指標（含 HEX/ASM/SYM 推送）、UE 版本 + override、物件數量、build 相符檢查、AOBMaker 狀態、一個 ProcessEvent 自我測試、即時 pipe 流量記錄、記錄檔資料夾的維護，以及實驗性功能的開關。 |
| **[AOBMaker Integration](AOBMaker-Integration-zh-TW)** | 選擇性的 AOBMaker CE DLL 外掛 —— 某些功能可直接推送到 Cheat Engine (沒有的話就只能 **複製到剪貼簿**、使用者自行貼上)，下列這些是 **AOBMaker 專屬功能**： (**HEX**/**+CE**/ASM/SYM、**Freeze**、輔助 Lua 注入、Auto Structure Dissect、Push to CE Structure Dissect、寫入位置、Teleport→CE）。 |

**AI 用戶端**

| 頁面 | 涵蓋內容 |
|------|----------------|
| **[MCP Server (AI clients)](MCP-Server-zh-TW)** | 讓 Claude Code 等 AI 用戶端透過 `UE5DumpUI.exe --mcp` 讀取執行中的遊戲，可以和 UI 同時使用，也不會妨礙 UI；AI 要修改遊戲，必須先經過您核准。說明如何註冊、Claude Code 會在哪些修改之前詢問您，以及如何用 **Block AI writes** 擋下 AI。 |

**進階（實驗性）**

> 這些分頁為實驗性功能，預設為隱藏不啟用。要顯示這些分頁，請勾選 **System** 分頁最下方那個淡色的核取方塊（它的工具提示是 **Enable advanced experimental features**）。

| 頁面 | 涵蓋內容 |
|------|----------------|
| **[Call Trace](Call-Trace-zh-TW)** | 查看 Live Funcs 記錄時保留下來的呼叫追蹤：依序列出每一次 UFunction 呼叫，以呼叫樹呈現誰呼叫了誰、在哪個物件上呼叫，並顯示您選定函式的參數和原生呼叫堆疊。 |
| **[Detect Stats](Detect-Stats-zh-TW)** | 透過對 dump 中繼資料評分（可選由 snapshot「數值下降」訊號加強）來自動偵測玩家的 HP / MP / Gold / 屬性，然後對即時遊戲逐一確認。是一種準確度較低的候選清單。 |
| **[Snapshot](Snapshot-zh-TW)** | 把每個物件的每個數值屬性擷取到磁碟，然後 **diff** 兩個 snapshot 或 **group-match** 數個值（含時間性的 *Compare-with*，用於「HP↓、MaxHP 不變」）。容量控制（Scope / Type / 使用空間配額 / max-size / estimate / 剩餘空間檢查）讓大型遊戲維持在可控範圍；**Auto snapshot** 還可以定時自動擷取。 |
| **[SPC Query](SPC-Query-zh-TW)** | 在*多個* snapshot 上執行 Cheat Engine 的「Unknown Initial Value + Increased/Decreased」：找出其值在一連串 snapshot 中遵循的**走勢鏈**（Increased / Decreased / Unchanged / Changed）的欄位（或一組欄位），甚至在遊戲重開之後也能繼續比對。 |
| **[Class Pivot](Class-Pivot-zh-TW)** | 把一個類別的實例依 key（`ItemID`／身分／複合 `Team·Slot`）樞紐分組，並逐組投影其欄位於一張作用於已擷取 snapshot（或執行中 DataTable）的試算表。**🔍 Discover** 會把某動作前後改變的 (class, property) 排名，讓你不必猜類別。 |

> 本 Wiki 以 **Home** 作為索引。上述每個主題都是獨立頁面。

---

## 🔗 其它資訊

- **[GitHub README](https://github.com/bbfox0703/UE5CEDumper#readme)** —— 完整的功能清單、螢幕截圖，以及已測試的遊戲對照表。
- **[發行版本](https://github.com/bbfox0703/UE5CEDumper/releases)** —— 預先建置好的 Windows x64 執行檔。
- 存放庫內 **`docs/`** —— 開發藍圖、使用提示、具名管道通訊協定、匯出格式、技術筆記。
