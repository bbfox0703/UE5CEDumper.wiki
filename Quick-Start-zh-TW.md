🌐 [English](Quick-Start) · **繁體中文** · [日本語](Quick-Start-ja-JP)

# Quick Start: Install & Run

有三種方式可以把 UE5CEDumper 載入遊戲，並把即時資料傳到 UI：

- **方法 A — Proxy DLL** *(推薦使用的方式，不需要用到 Cheat Engine)*
- **方法 B — Cheat Engine DLL 注入** *（適用於 Proxy 無法載入的遊戲）*
- **方法 C — 注入執行中的遊戲** *（不需要 Cheat Engine、不必重啟遊戲，但每次啟動都要重做）*

請只選**其中一種**，不要同時使用兩種（見〈[不要混用多種方法](#不要混用多種方法)〉）。

---

## 0. 取得檔案

**選項 1 — 下載最新版本（最簡單）：**
從 **[Releases](https://github.com/bbfox0703/UE5CEDumper/releases)** 下載最新的 `UE5CEDumper-vNNNN-win-x64.zip`，解壓縮到任何位置即可。

**選項 2 — 從原始程式碼編譯建置 (建置環境要先準備好)：**
```bat
bootstrap.cmd
build.cmd publish clean
```
`bootstrap.cmd` 會列出這台電腦已經有、還缺少哪些工具；除非您要求，它不會安裝任何東西（每一項的說明見 [docs/toolchain.md](https://github.com/bbfox0703/UE5CEDumper/blob/main/docs/toolchain.md)）。接著執行 `build.cmd publish clean` 建置發行版本的執行檔。建置結果會放在 `dist\`。*（需要 Visual Studio 2026 / MSVC 19.50，這是實際用來建置與測試的版本，更舊的版本沒有測試過；另外還需要 CMake 3.25 以上、Ninja、.NET SDK 10。）*

無論使用哪種方法，您應該會拿到這些檔案：

| 檔案 | 用於 | 用途 |
|------|:--------:|---------|
| `UE5DumpUI.exe` | 全部 | 用來連線的 GUI 程式。旁邊的輔助 `.dll` 請保留在同一個資料夾。 |
| `proxy\version.dll`、`proxy\dxgi.dll`、`proxy\winmm.dll`、`proxy\dinput8.dll` | **A** | 四種 Proxy 變體 — 您可將**其中一個**複製到遊戲資料夾、或用UI直接套用。 |
| `UE5CEDumper.CT` | **B** | Cheat Engine 的 table 檔，負責注入 DLL 並啟動具名管道（named pipe）伺服器。 |
| `UE5Dumper.dll` | **B**、**C** | 要注入到遊戲裡的 DLL。 |
| `inject-ue.ps1` | **C** | 命令列版的注入工具（可不用；UI 本身就能注入）。 |
| `ue5_dissect.lua`、其他 `.dll` | 輔助 | 執行階段/CE 輔助程式 — 將它們留在原位。 |

**需求：** Windows 10/11 x64 *（在 Linux 上使用，請見〈[在 Linux 上透過 Proton 執行](#在-linux-上透過-proton-執行)〉）* · 執行中的 **UE4 / UE5 x64** 遊戲 · **Cheat Engine 7.6 以上** *（只有方法 B 需要）*。

---

## 方法 A — Proxy DLL（推薦）

不需要用到 Cheat Engine。Windows 在遊戲啟動時會載入我們的 DLL。

1. **放置一個 Proxy DLL。** 從 `proxy\` 複製單一檔案到遊戲的**可執行檔資料夾**（跟遊戲 `.exe` 同一個資料夾、一般在 Win64 資料夾、一般來說，遊戲安裝根目錄的那個 `.exe` 並不是真正最後執行的程式）。**先從 `version.dll` 開始。**
2. **照平常方式啟動遊戲。** Proxy 會自動載入，並在背景啟動管道伺服器。
3. **讀取存檔，進到遊戲主世界。** 這樣 UE 物件才會真正載入到記憶體中。
4. **連線並掃描。** 執行 `UE5DumpUI.exe` → 按 **Connect** → 按 **Start Scan**。
5. **瀏覽與分析。** 瀏覽 `UObject` 樹狀結構、找出實例、展開容器的內容、匯出 CE 結構。

### 該用哪個 Proxy DLL？

- **`version.dll`** — 適用於大多數遊戲。先試這個。
- **`dxgi.dll`**：遊戲能啟動、UI 卻**連不上**時使用，原因是這個 EXE 根本不會匯入 `version.dll`。**所有 D3D11/D3D12 的 UE 遊戲都會匯入 `dxgi`**，所以它載入很穩定。
- **`winmm.dll`**：`dxgi.dll` 或 `version.dll` 這個檔名已經被 ReShade 或其他 mod 載入器佔用時的備用選項。
- **`dinput8.dll`**：最後才考慮；會載入它的 UE 遊戲很少。

> 💡 UI 的 **Proxy Deploy** 分頁可以掃描您的 Steam 收藏庫（或各個磁碟）、為每個遊戲建議適合的 Proxy，可以簡單的部署 DLL。詳見 [Proxy Deploy](Proxy-Deploy-zh-TW)。

### 模組化建置的遊戲（例如 Satisfactory）

有些遊戲真正的執行檔放在 `Engine\Binaries\Win64\`，而不是遊戲自己的資料夾。這時請把 Proxy **放在那個真正的 `.exe` 旁邊**（**Proxy Deploy** 分頁會自動偵測這種結構並放到正確位置）。*已在 Satisfactory v1.2.3.1 / UE 5.6 上以 `version.dll` 驗證過。*

### 更新 UE5CEDumper 之後

遊戲資料夾裡的 Proxy 會一直停在部署當時的版本。更新 UE5CEDumper 之後，請先關閉每一款會載入 Proxy 的遊戲，在 **Proxy Deploy** 分頁按 **Update All**，再重新啟動遊戲。舊版本的 Proxy 可能還在使用舊的共用具名管道，新版 UI 不會連線到這個管道（見〈[連線到遊戲](#連線到遊戲)〉）；舊 Proxy 的 DLL 也沒有新版本加入的功能。

---

## 方法 B — Cheat Engine DLL 注入

Proxy **無法**載入時使用。例如 **EA app / Epic 啟動器**的遊戲會限制 DLL 的搜尋路徑，或是防竄改機制會擋掉從遊戲資料夾載入的 DLL。只要 DLL 進到遊戲程式裡，掃描的運作方式就和方法 A 完全一樣。

1. **附加處理程序。** 開啟 **Cheat Engine 7.6 以上**，附加（attach）遊戲的處理程序，並**先讀取存檔**，讓遊戲資料載入記憶體。
2. **開啟 table。** 開啟 `UE5CEDumper.CT`。先啟用 `init <== enable after process attached`，再啟用 `Inject DLL + Start Pipe Server`。
3. **自動掃描。** DLL 會自動找出 GObjects / GNames / GWorld，並偵測 UE 版本與記憶體結構。請等幾秒鐘。
4. **連線。** 執行 `UE5DumpUI.exe` → 按 **Connect**（`.CT` 已經執行過掃描了）。
5. **瀏覽與分析。** 操作方式和方法 A 相同。

> 💡 如果您平常就在用 Cheat Engine，UI 的 **Tools** 選單有兩個捷徑，可以不必載入獨立的 `.CT`：**Install CE autorun Helper (every table, permanent)…** 會讓每個 CE table 都能使用 `ue5_inject()` 函式；**Add "Inject DLL" Record to Current CE Table** 則會在目前開啟的 table 裡加入一筆一次性的注入記錄。

---

## 方法 C — 注入執行中的遊戲

不需要 Cheat Engine、不需要 Proxy 檔案，也不必重啟遊戲；缺點是每次啟動遊戲都要重做一次。

1. **啟動遊戲**並讀取存檔。
2. **注入。** 在 `UE5DumpUI.exe` 開啟 **Proxy Deploy** 分頁 → 按 **Inject into running game…** → 選擇遊戲的處理程序。DLL 完成掃描後，UI 會自動連線。如果遊戲是以系統管理員身分執行，會跳出 UAC 視窗，讓 UI 以提高的權限注入；但 Windows 只允許同樣以系統管理員身分執行的 `UE5DumpUI.exe` 連線到這款遊戲，所以請先以系統管理員身分啟動 UI。
3. **瀏覽與分析。** 操作方式和方法 A 相同。

如果要寫成指令碼自動執行，同一個資料夾裡的 `inject-ue.ps1` 可以在命令列做到同樣的事：`.\inject-ue.ps1` 會注入目前唯一執行中的 UE 遊戲；`-List` 列出所有偵測到的 UE 遊戲；`-ProcessId <PID>` 指定要注入的處理程序。注入後，再到 UI 按 **Connect**。

只支援 x64 遊戲。和所有注入方式一樣，防毒軟體可能會發出警告，核心層級的反作弊（EAC / BattlEye）也會擋下，因此只適合單機或離線遊玩。

---

## 在 Linux 上透過 Proton 執行

UE5CEDumper 是 Windows 程式。[Gonzako](https://github.com/Gonzako) 在 [issue #522](https://github.com/bbfox0703/UE5CEDumper/issues/522) 回報：只要 UI 和遊戲在同一個 Proton prefix（存放這款遊戲 Windows 環境的資料夾）裡執行，就能搭配 Steam 透過 Proton 執行的遊戲使用。維護者沒有在 Linux 上測試過這個做法。

1. **安裝 [protontricks](https://github.com/Matoking/protontricks)。** protontricks 可以在遊戲的 Proton prefix 裡執行 Windows 程式。
2. **啟動遊戲**並讀取存檔。
3. **在遊戲的 prefix 裡啟動 UI。** 執行 `protontricks-launch --appid <AppID> /path/to/UE5DumpUI.exe`。要查遊戲的 App ID，可以用 `protontricks -l` 列出所有遊戲，或用 `protontricks -s <遊戲名稱>` 搜尋特定遊戲。
4. **注入。** 開啟 **Proxy Deploy** 分頁 → 按 **Inject into running game…** → 選擇遊戲的處理程序，做法和上面的方法 C 相同。

- 在其他 prefix 裡啟動的 UI 看不到這款遊戲，也連不上它。原因是每個 prefix 都有一組獨立的 Windows 處理程序和具名管道。
- 目前只有方法 C 被回報可以在 Linux 上使用，方法 A 和方法 B 在 Linux 上的情況還不清楚。
- Flatpak 版的 protontricks 沒有 `protontricks-launch` 指令，要先加上 [protontricks README](https://github.com/Matoking/protontricks) 裡的 shell alias。Flatpak 版預設也只能存取 Steam 安裝資料夾：請用 `flatpak override --user --filesystem=<PATH> com.github.Matoking.protontricks` 開放 protontricks 存取 `UE5DumpUI.exe` 所在的資料夾；如果遊戲的 Steam 收藏庫在其他位置，也要用同樣的方式開放。
- 記錄檔資料夾（`%LOCALAPPDATA%\UE5CEDumper\Logs`）位於遊戲 prefix 裡的 `drive_c/users/` 資料夾底下。

---

## 連線到遊戲

每一款執行 DLL 的遊戲，都會提供自己的具名管道 `\\.\pipe\UE5DumpBfx_<PID>`。工具列上的 **Connect** 會尋找這些管道：

- **只有一款遊戲**：UI 會直接連線到這款遊戲。
- **有好幾款遊戲**：會開啟 **Connect to a game** 視窗，列出每一款遊戲的 EXE 名稱和 PID，下面一行是遊戲的視窗標題。選好一款後按 **Connect**（或直接按兩下該列）。之後要換到另一款遊戲，請先按 **Disconnect**，再按 **Connect**。
- **沒有任何遊戲**：訊息開頭是「No game is running UE5Dumper」。請啟動已部署 Proxy 的遊戲，或注入執行中的遊戲。

UI 連不上時，訊息會說明原因和處理方式：

- **「PID N's pipe is up, but no connection to it came free in time.」** 這款遊戲的連線全部被佔用了，或是遊戲沒有回應（在偵錯工具裡停住，或處理程序被暫停）。DLL 同時最多服務 6 條連線：這個 UI 佔用兩條，每個 AI 用戶端的 [MCP 伺服器](MCP-Server-zh-TW) 各佔用一條。如果遊戲的記錄檔有記下來，訊息會列出當時佔用連線的程式。請關閉其中一個程式，再重新連線。舊版本的 DLL 可能最多只服務 3 條連線，在 [Proxy Deploy](Proxy-Deploy-zh-TW) 分頁按 **Update All** 就能提高這個上限。
- **「PID N runs as administrator (elevated) or under another Windows account, so Windows refused this UI its pipe.」** 請關閉 `UE5DumpUI.exe`，改以系統管理員身分啟動它，或照一般方式啟動遊戲，然後再連線一次。
- **Old UE5Dumper DLL**（訊息視窗）。有一款遊戲正在執行舊版本的 DLL，通常是留在遊戲資料夾裡的 Proxy。舊 DLL 使用的是舊的共用具名管道 `\\.\pipe\UE5DumpBfx`，這個 UI 不會連線到它。請關閉遊戲，在 [Proxy Deploy](Proxy-Deploy-zh-TW) 分頁按 **Update All**，再重新啟動遊戲。如果同時還有其他遊戲在執行，這款遊戲會在清單中顯示成一列 ⚠ 說明，無法選取。

> 💡 Claude Code、Claude Desktop 這類 AI 用戶端也能讀取遊戲。AI 用戶端和 UI 可以同時使用，各自佔用自己的連線。詳見 [MCP Server](MCP-Server-zh-TW)。

---

## 不要混用多種方法

請只選**一種**方法。不小心把 DLL 載入兩次的情況很少見：遊戲裡已經有 DLL 時，**Inject into running game…** 會標示出來（「already active; Inject will just Connect」），而且只會連線、不會再注入；Cheat Engine 的 table 也會說明 DLL 已經載入，而且正在提供服務。

如果遊戲裡真的出現第二份 DLL（例如遊戲資料夾裡的 Proxy，加上之後注入的一份），會由後載入的那一份接手。後載入的 DLL 完成自己的掃描後，會關閉先載入的那一份，改由自己服務遊戲的具名管道；已經找到先前那一份 DLL 的 Cheat Engine table 通常可以繼續使用。先前那一份 DLL 持有的功能會結束：God Mode、移動與時間的設定、force field 和 Fly 的持有、Teleport 的 marker、數值掃描。如果 UI 原本已經連線，會顯示「Disconnected」，請再按一次 **Connect**。

---

## 疑難排解

| 症狀 | 解決方式 |
|---------|-----|
| **UI 連不上（Proxy）** | Proxy 選錯了 → 改用 **`dxgi.dll`**（如果 `dxgi.dll` 這個檔名已被佔用，就用 **`winmm.dll`**）。或是 Proxy 沒有放在*真正的* exe 旁邊 → 模組化建置的遊戲請放在 `Engine\Binaries\Win64\`。[Proxy Deploy](Proxy-Deploy-zh-TW) 分頁的 **Loaded?** 欄會顯示 DLL 是否曾經載入。 |
| **UI 連不上（CE）** | 確認已附加到遊戲的處理程序，而且 `init` 和 `Inject DLL` 兩個指令碼都已啟用；等掃描完成後再按 **Connect**。 |
| **按 Connect 後跳出訊息** | 訊息會寫出原因和解決方式 → 見〈[連線到遊戲](#連線到遊戲)〉。 |
| **更新後出現「Old UE5Dumper DLL」** | 遊戲資料夾裡還留著舊版本的 Proxy → 關閉遊戲，在 [Proxy Deploy](Proxy-Deploy-zh-TW) 分頁執行 **Update All**，再重新啟動遊戲。 |
| **畫面是空的／沒有物件** | 掃描前請先**讀取存檔，進到遊戲主世界**。在標題畫面或選單時，引擎物件還沒有載入。 |
| **EA / Epic 啟動器的遊戲** | Proxy 載入不了（啟動器限制了 DLL 搜尋路徑）→ 改用**方法 C（注入）**或**方法 B（Cheat Engine）**。 |
| **找不到 GWorld** | 少數遊戲會用假的位址把 `GWorld` 藏起來。Dumper 會試著自動找回真正的位址，您也可以改從 **Object Tree** 或 **Instances** 分頁開始。 |
| **Linux：注入的處理程序清單裡沒有這款遊戲** | UI 很可能和遊戲在不同的 prefix 裡執行 → 改用 `protontricks-launch --appid <AppID> /path/to/UE5DumpUI.exe` 啟動 UI（見〈[在 Linux 上透過 Proton 執行](#在-linux-上透過-proton-執行)〉）。 |

---

## 後續步驟

- 完整功能清單、各面板說明與螢幕截圖：**[Repository README](https://github.com/bbfox0703/UE5CEDumper#readme)**。
- 更深入的指南（使用技巧、匯出格式、技術說明）：專案儲存庫的 **`docs/`** 資料夾。
- 讓 AI 用戶端（Claude Code、Claude Desktop）讀取遊戲：**[MCP Server](MCP-Server-zh-TW)**。
