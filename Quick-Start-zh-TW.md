🌐 [English](Quick-Start) · **繁體中文** · [日本語](Quick-Start-ja-JP)

# 快速開始：安裝並執行

有兩種方式可以將 UE5CEDumper 注入遊戲中並將即時資料串流至 UI：

- **方法 A — Proxy DLL** *（推薦，無需 Cheat Engine）*
- **方法 B — Cheat Engine DLL 注入** *（在 proxy 無法載入的遊戲中使用）*

選擇**其中一種** — 永遠不要同時執行兩種方法（參考 [不要混合方法](#不要混合方法)）。

---

## 0. 取得檔案

**選項 1 — 下載發行版本（最簡單）：**
從 **[Releases](https://github.com/bbfox0703/UE5CEDumper/releases)** 取得最新的 `UE5CEDumper-vNNNN-win-x64.zip`，並將其解壓至任何位置。

**選項 2 — 從原始碼建置：**
```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File build.ps1 -Mode Publish -Clean
```
輸出位於 `dist\`。*（需要 Visual Studio 2022 / MSVC v143、CMake 3.25+、Ninja、.NET SDK 10。）*

無論哪種方式，你都會取得：

| 檔案 | 使用於 | 用途 |
|------|:--------:|---------|
| `UE5DumpUI.exe` | both | 你連接的 GUI。保持支援 `.dll` 檔案在其旁邊。 |
| `proxy\version.dll`, `proxy\dxgi.dll`, `proxy\dinput8.dll` | **A** | 三種 proxy 變體 — 你複製**其中一種**到遊戲資料夾。 |
| `UE5CEDumper.CT` | **B** | Cheat Engine 表格，用於注入 DLL 並啟動 pipe 伺服器。 |
| `UE5Dumper.dll` | **B** | `.CT` 注入到遊戲的 DLL。 |
| `ue5_dissect.lua`, 其他 `.dll` 檔案 | support | 執行時期/CE 輔助工具 — 保持它們原位。 |

**需求：** Windows 10/11 x64 · 執行中的 **UE4 / UE5 x64** 遊戲 · **Cheat Engine 7.6+** *（僅用於方法 B）*。

---

## 方法 A — Proxy DLL（推薦）

無需 Cheat Engine。Windows 在遊戲啟動時邊載我們的 DLL。

1. **放置一個 proxy DLL。** 從 `proxy\` 複製單一檔案到遊戲的**可執行檔資料夾**（在遊戲的 `.exe` 旁邊）。**從 `version.dll` 開始。**
2. **正常啟動遊戲。** Proxy 會自動載入並在背景啟動 pipe 伺服器。
3. **載入存檔 / 到達主遊戲世界**，使記憶體中的 UE 物件被填充。
4. **連接 + 掃描。** 執行 `UE5DumpUI.exe` → **Connect** → **Start Scan**。
5. **瀏覽 & 分析。** 瀏覽 `UObject` 樹，尋找實例，深入容器，匯出 CE 結構。

### 哪個 proxy DLL？

- **`version.dll`** — 適用於大多數遊戲。首先嘗試這個。
- **`dxgi.dll`** — 如果遊戲啟動但 UI **無法連接**時使用：EXE 根本不匯入 `version.dll`。**每個 D3D11/D3D12 UE 遊戲都匯入 `dxgi`**，所以它能可靠地載入。
- **`dinput8.dll`** — 某些遊戲手把/DirectInput 標題的替代方案。

> 💡 UI 的 **Proxy Deploy** 頁籤可以掃描你的 Steam 庫，為每個遊戲挑選正確的 proxy，並為你部署。

### 模組化建置（例如 Satisfactory）

某些遊戲將真正的可執行檔放在 `Engine\Binaries\Win64\` 而不是遊戲自己的資料夾。將 proxy **放在該實際 `.exe` 旁邊**（**Proxy Deploy** 頁籤會偵測此版面配置並自動放置）。*在 Satisfactory v1.2.3.1 / UE 5.6 上使用 `version.dll` 驗證。*

---

## 方法 B — Cheat Engine DLL 注入

在 proxy **無法**載入時使用 — 例如限制 DLL 搜尋路徑的 **EA app / Epic launcher** 標題，或阻止邊載 DLL 的防篡改。一旦 DLL 在程序內，掃描本身的工作方式完全相同。

1. **附加。** 開啟 **Cheat Engine 7.6+**，附加遊戲程序，並**先載入存檔**使遊戲資料在記憶體中。
2. **開啟表格。** 開啟 `UE5CEDumper.CT`。啟用 `init <== enable after process attached`，然後啟用 `Inject DLL + Start Pipe Server`。
3. **自動掃描。** DLL 定位 GObjects / GNames / GWorld 並自動偵測 UE 版本 & 記憶體版面配置。給它幾秒鐘。
4. **連接。** 執行 `UE5DumpUI.exe` → **Connect**（`.CT` 中的掃描已經執行）。
5. **瀏覽 & 分析。** 與方法 A 相同的工作流程。

---

## 不要混合方法

如果遊戲資料夾中有 proxy DLL，**不要**同時 CE 注入 `UE5Dumper.dll`。DLL 會偵測到重複實例並跳過自動啟動以防止衝突。選擇 Proxy **或** Cheat Engine，不要同時使用。

---

## 疑難排除

| 症狀 | 修復 |
|---------|-----|
| **UI 無法連接（proxy）** | 錯誤的 proxy 變體 → 嘗試 **`dxgi.dll`**。或 proxy 不在*實際* exe 旁邊 → 對於模組化建置，將其放在 `Engine\Binaries\Win64\`。 |
| **UI 無法連接（CE）** | 確認遊戲已附加且 `init` 和 `Inject DLL` 腳本都已啟用；點擊 **Connect** 之前等待掃描完成。 |
| **空的 / 沒有物件** | **在掃描前載入存檔並到達主遊戲世界** — 引擎物件在標題/選單畫面不被填充。 |
| **EA / Epic launcher 標題** | Proxies 無法載入（啟動器限制 DLL 搜尋路徑）→ 使用**方法 B（Cheat Engine）**。 |
| **GWorld 未找到** | 少數遊戲將 `GWorld` 隱藏在假貨後面；dumper 會自動恢復它，但你也可以從 **Object Tree** 或 **Instance Finder** 開始。 |

---

## 後續步驟

- 完整功能列表、面板和截圖：**[Repository README](https://github.com/bbfox0703/UE5CEDumper#readme)**。
- 更深入的指南（提示、匯出格式、技術說明）：repo 的 **`docs/`** 資料夾。
