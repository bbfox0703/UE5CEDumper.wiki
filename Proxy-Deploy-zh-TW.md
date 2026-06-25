🌐 [English](Proxy-Deploy) · **繁體中文** · [日本語](Proxy-Deploy-ja-JP)


# 代理部署

**Proxy Deploy** 標籤頁讓您掃描透過 Steam 安裝的 UE 遊戲，為每個遊戲資料夾部署代理 DLL，並跨多個遊戲管理代理更新。這是無須使用 Cheat Engine 將 UE5CEDumper 注入遊戲的建議方法——只需放置代理 DLL、正常啟動遊戲，然後連接 UI。

## 快速開始

參見 [快速開始-zh-TW](Quick-Start-zh-TW) 以了解建置和安裝基礎知識。本頁面涵蓋在您已建置代理 DLL 之後的部署。

## 主要工作流程

### 1. 選擇代理類型

在 Proxy Deploy 標籤頁的頂部，選擇要部署的 DLL：

| 代理類型 | 何時使用 |
|---|---|
| **version.dll**（建議） | **請從此處開始。** 在正常作業期間由幾乎每個 Windows 進程載入，遊戲相容性最廣。代理在安全時間載入（在 GetFileVersionInfo / COM / 資訊清單解析下），而非在早期加載程式鎖定期間。預設選擇。 |
| **dinput8.dll** | 當 **version.dll** 與安裝程式檢查或防篡改保護程式衝突時的備選方案。某些遊戲在允許保存載入前檢查 version.dll 是否為「真實」Windows 版本——如果部署 **version.dll** 導致遊戲拒絕載入存檔或執行，請嘗試 **dinput8.dll**。 |
| **dxgi.dll** | 對於罕見不在主 EXE 中匯入 **version.dll** 和 **dinput8.dll** 的 D3D11/D3D12 遊戲的備選方案（例如某些 SQUARE ENIX 或萬代南夢宮標題）。由於每個 D3D11/D3D12 UE 遊戲都匯入 **dxgi.dll**，當其他兩個不起作用時，此代理可靠地載入。 |

UI 會顯示解釋各選項的工具提示；懸停以閱讀更多資訊。

### 2. 掃描遊戲

點擊 **Scan Steam** 按鈕。UI 將：

1. 透過登錄檔或預設路徑定位您的 Steam 安裝。
2. 解析 `libraryfolders.vdf` 以找到所有已配置的 Steam 資料庫資料夾。
3. 走查 `SteamApps/common/` 以找到 UE 遊戲資料夾。
4. 識別遊戲執行檔及其 `Binaries/Win64/` 目錄。

掃描完成後，掃描結果在表格中顯示所有偵測到的遊戲。**Status** 欄位顯示所選代理類型是否為 **NotDeployed**、**DeployedCurrent**、**DeployedOutdated**、**DeployedOtherType** 或 **OtherProxy**。

### 3. 選擇遊戲

預設情況下，沒有遊戲被選中。使用按鈕或核取方塊選擇要部署到的遊戲：

- **All** —— 選擇清單中的每個遊戲。
- **None** —— 清除所有選擇。
- **Invert** —— 切換每個遊戲的選擇狀態。
- 點擊最左欄的個別核取方塊一次選擇一個遊戲。

### 4. 部署到選定的遊戲

選擇遊戲後，點擊 **Deploy** 將代理 DLL 複製到每個遊戲的 `Binaries/Win64/` 資料夾。完成後 UI 將顯示摘要（例如，「Deployed: 5 success, 0 failed」）。

部署後，遊戲的 Status 欄位顯示 **DeployedCurrent** 及已安裝的代理版本。下次執行遊戲時，代理 DLL 將自動載入。

## 更新與重新部署

### 重新部署單一代理類型

如果您重新建置代理 DLL（透過 `build.ps1`），在未勾選 **Force Overwrite** 的情況下再次使用 **Deploy**，以跳過已有相同版本的遊戲。勾選 **Force Overwrite** 以無論版本是否相符都取代它們。

### 一次更新所有已部署的代理

點擊 **Update All** 掃描每個遊戲的 `Binaries/Win64/` 資料夾，並將 UI 的 `proxy/` 目錄中已建置的任何代理 DLL（version.dll、dinput8.dll、dxgi.dll）更新到最新版本。當您已重新建置新版本且想要一次性部署到所有遊戲而無須逐個挑選時，這很有用。

**Update All** 工作流程：

1. 在 UI 的 `proxy/` 資料夾中找到您擁有的*每個*代理類型的最新版本。
2. 對每個遊戲，檢查您的哪些代理 DLL 已經部署。
3. 僅更新已部署到各遊戲的代理（例如，如果遊戲有 **version.dll** 和 **dinput8.dll**，則獨立更新兩者）。更新與目前選定的代理類型單選按鈕無關。
4. 報告已更新的數量、已是最新版本的數量和失敗的數量。

**注意**：單一已部署的任何類型的代理是正常的，*不會*發出警告。如果您不慎部署多個代理（例如，**version.dll** 和 **dinput8.dll**）到同一遊戲，Status 欄位將顯示警告——執行時只有一個代理啟動，因此這可能是錯誤。使用 **Undeploy** 移除不想要的代理。

### 移除代理

選擇遊戲並點擊 **Undeploy** 刪除所選遊戲資料夾中的代理 DLL。UI 只會刪除它認可為自己的 DLL（透過 PE 標頭中的 ProductName）；如果存在另一個程式的代理 DLL，Undeploy 拒絕接觸。

## 當代理未載入或遊戲崩潰時

如果部署代理後 UI 無法連接遊戲（或遊戲在啟動時崩潰）：

1. **檢查遊戲日誌**：查看遊戲資料夾中的診斷日誌輸出。代理透過日誌呼叫寫入，但確切的日誌檔案位置和格式取決於您的建置配置。

2. **切換代理類型**：
   - 如果 **version.dll** 未連接或崩潰 → 嘗試 **dinput8.dll**。
   - 如果 **dinput8.dll** 未連接或崩潰 → 嘗試 **dxgi.dll**。
   - 如果 **dxgi.dll** 未連接或崩潰 → 嘗試下一個可用代理。

   每個代理在 Windows 加載程式序列中的不同位置載入，因此失敗的代理可能會成功。該標籤頁讓您透過簡單地選擇不同的單選按鈕、再次選擇相同遊戲並點擊 **Deploy** 來重新部署（如果舊代理仍在，勾選 **Force Overwrite**）。

3. **如果沒有代理起作用**（EA launcher、Epic Games Launcher、具有積極防篡改的遊戲）：
   - 遊戲的啟動器或防作弊可能完全阻止代理 DLL。
   - 回退到 **Cheat Engine DLL injection**：使用 Cheat Engine 在遊戲執行後載入並注入 `UE5CEDumper.dll`。DLL 仍會偵測 UE 版本並公開相同的基於管道的 UI 連接。
   - 參見 [快速開始-zh-TW](Quick-Start-zh-TW) 以了解 CE 注入工作流程（選項 A）。

## 代理放置

UI 的 `proxy/` 子資料夾包含已建置的代理 DLL：

- `proxy/version.dll` —— 如果選擇則部署。
- `proxy/dinput8.dll` —— 如果選擇則部署。
- `proxy/dxgi.dll` —— 如果選擇則部署。

點擊 **Deploy** 時，代理會複製到目標遊戲的 `Binaries/Win64/` 目錄（**Binaries Path** 欄位顯示確切位置）。服務處理模組化建置放置；您無需手動瀏覽到該處。

如果您使用模組化 UE 建置（例如 Satisfactory 具有獨立的 `CoreUObject-Win64-Shipping.dll`），代理仍會放置在遊戲的主 `Binaries/Win64/` 資料夾中，並從該處載入依賴項。

## 疑難排解

| 問題 | 解決方案 |
|---|---|
| 掃描後找不到遊戲 | Steam 未安裝，或您的 Steam 資料庫中沒有 UE 遊戲。驗證 Steam 正在執行，並檢查 `SteamApps/common/` 是否至少包含一個 UE 遊戲資料夾。 |
| 「Source DLL not found」錯誤 | 代理 DLL 未建置。執行 `build.ps1 -Target ProxyDLL`（或 `-Target All` 以建置所有內容）以建立 DLL。 |
| 部署時「File locked」 | 遊戲仍在執行或檔案已開啟。關閉遊戲和任何使用該資料夾的編輯器，然後重試。 |
| 部署後 UI 無法連接 | 參見上面的「當代理未載入或遊戲崩潰時」。嘗試切換代理類型並重新部署。 |
| Status 中多個代理 DLL 警告 | 您不慎部署了兩個或更多代理（例如，**version.dll** *和* **dinput8.dll**）到同一遊戲。點擊 **Undeploy** 移除不想要的代理，然後僅重新部署您想要的代理。 |
| 使用已部署代理時遊戲崩潰 | 代理類型可能與遊戲的加載程式衝突。切換到不同的代理類型並重新部署（勾選 **Force Overwrite**）。 |

## 相關頁面

- [快速開始-zh-TW](Quick-Start-zh-TW) —— 建置代理 DLL 並設定 UI。
- [首頁-zh-TW](Home-zh-TW) —— 概述和功能指南。
- [即時查看器-zh-TW](Live-Walker-zh-TW) —— 即時瀏覽執行中的遊戲物件。
- [物件樹-zh-TW](Object-Tree-zh-TW) —— 瀏覽遊戲的類別階層。
- [實例-zh-TW](Instances-zh-TW) —— 尋找特定類別的所有實例。
