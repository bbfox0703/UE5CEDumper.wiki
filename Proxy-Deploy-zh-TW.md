🌐 [English](Proxy-Deploy) · **繁體中文** · [日本語](Proxy-Deploy-ja-JP)


# Proxy Deploy

**Proxy Deploy** 分頁可以找出 Steam 上安裝的 UE 遊戲、把 Proxy DLL 放進各遊戲的資料夾，並統一管理多款遊戲的 Proxy 更新。這是不透過 Cheat Engine 就能把 UE5CEDumper 載入遊戲的建議做法：放好 Proxy DLL、照平常方式啟動遊戲，再用 UI 連線即可。

## 快速開始

建置與安裝的基本步驟請見 [Quick-Start-zh-TW](Quick-Start-zh-TW)。本頁說明的是 Proxy DLL 建置完成之後的部署方式。

## 基本流程

### 1. 選擇 Proxy 類型

在 Proxy Deploy 分頁上方選擇要部署哪一個 DLL：

| Proxy 類型 | 適用情況 |
|---|---|
| **version.dll**（建議） | **請先試這個。** 幾乎每個 Windows 程式執行時都會載入它，能相容的遊戲最多。它會在比較安全的時機載入（呼叫 GetFileVersionInfo、COM 或解析 manifest 的時候），而不是在程式剛啟動、系統還持有 loader lock 的階段。這是預設選項。 |
| **dinput8.dll** | 當 **version.dll** 和安裝程式的檢查或防竄改機制衝突時，改用這個。有些遊戲會先確認 version.dll 是不是 Windows 原本的檔案，才允許讀取存檔。如果放了 **version.dll** 之後遊戲讀不到存檔或無法執行，請改用 **dinput8.dll**。 |
| **dxgi.dll** | 少數 D3D11/D3D12 遊戲的主程式（EXE）**既不**匯入 **version.dll**、**也不**匯入 **dinput8.dll**（例如部分 SQUARE ENIX 或 Bandai Namco 的遊戲），這時就用這個。所有 D3D11/D3D12 的 UE 遊戲都一定會匯入 **dxgi.dll**，所以前兩者載入不了的時候，這個通常還是可以。 |

UI 上每個選項都有說明，滑鼠移過去就會顯示。

### 2. 掃描遊戲

按下 **Scan Steam**，UI 會依序：

1. 從登錄檔或預設路徑找出 Steam 的安裝位置。
2. 讀取 `libraryfolders.vdf`，找出所有已設定的 Steam 收藏庫資料夾。
3. 逐一檢查 `SteamApps/common/`，找出 UE 遊戲的資料夾。
4. 找出各遊戲的執行檔，以及它所在的 `Binaries/Win64/` 資料夾。

掃描完成後，表格會列出所有找到的遊戲。**Status** 欄顯示目前所選 Proxy 類型在該遊戲的部署狀態：**NotDeployed**、**DeployedCurrent**、**DeployedOutdated**、**DeployedOtherType** 或 **OtherProxy**。

### 3. 勾選遊戲

預設不會勾選任何遊戲。請用按鈕或核取方塊選擇要部署的遊戲：

- **All**：全部勾選。
- **None**：全部取消。
- **Invert**：反向選取。
- 也可以直接勾選最左欄的核取方塊，一次選一款遊戲。

### 4. 部署到勾選的遊戲

勾選好之後按 **Deploy**，Proxy DLL 就會被複製到各遊戲的 `Binaries/Win64/` 資料夾。完成後 UI 會顯示結果摘要（例如「Deployed: 5 success, 0 failed」）。

部署完成後，該遊戲的 Status 欄會顯示 **DeployedCurrent** 與目前安裝的 Proxy 版本。下次啟動遊戲時，Proxy DLL 就會自動載入。

## 更新與重新部署

### 重新部署同一種 Proxy

用 `build.ps1` 重新建置 Proxy DLL 之後，可以再按一次 **Deploy**。沒勾 **Force Overwrite** 時，已經是相同版本的遊戲會自動略過；勾選後，即使版本相同也會強制覆蓋。

### 一次更新所有已部署的 Proxy

按 **Update All** 會檢查每款遊戲的 `Binaries/Win64/` 資料夾，只要裡面有我們的 Proxy DLL（version.dll、dinput8.dll、dxgi.dll），就以 UI `proxy/` 資料夾裡最新建置的版本更新。重建新版本後想一次套用到所有遊戲、不想一款一款勾選時，就用這個。

**Update All** 的運作方式：

1. 找出 UI `proxy/` 資料夾中，*每一種* Proxy 的最新版本。
2. 逐一檢查每款遊戲已經部署了哪些我們的 Proxy DLL。
3. 只更新該遊戲已部署的 Proxy（例如某款遊戲同時有 **version.dll** 和 **dinput8.dll**，兩個會分別更新）。這和上方目前選的是哪個 Proxy 類型無關。
4. 回報更新了幾款、幾款已是最新、幾款失敗。

**注意**：一款遊戲只部署一個 Proxy（不論哪一種）是正常情況，*不會*出現警告。如果不小心在同一款遊戲放了兩個以上（例如 **version.dll** 和 **dinput8.dll** 都有），Status 欄會顯示警告：執行時只會有一個 Proxy 生效，所以這多半是誤操作。請用 **Undeploy** 移除不需要的那一個。

### 移除 Proxy

勾選遊戲後按 **Undeploy**，就會把 Proxy DLL 從這些遊戲的資料夾刪除。UI 只會刪除它能認出是自己的 DLL（依 PE 標頭中的 ProductName 判斷）；如果那是其他程式放的 Proxy DLL，Undeploy 不會動它。

## Proxy 沒有載入，或導致遊戲當掉時

部署 Proxy 之後 UI 還是連不上遊戲（或遊戲一啟動就當掉），請依序排查：

1. **查看記錄檔**：到遊戲資料夾找診斷用的記錄輸出。Proxy 會寫入記錄，但記錄檔的實際位置與格式依建置設定而定。

2. **換一種 Proxy**：
   - **version.dll** 連不上或當掉 → 改用 **dinput8.dll**。
   - **dinput8.dll** 連不上或當掉 → 改用 **dxgi.dll**。
   - **dxgi.dll** 連不上或當掉 → 改用下一個可用的 Proxy。

   每種 Proxy 在 Windows 載入流程中被載入的時間點不同，這個不行，換一個可能就可以。在分頁中選另一個選項按鈕、勾選同樣的遊戲、再按 **Deploy** 就能重新部署（如果舊的 Proxy 還在，記得勾選 **Force Overwrite**）。

3. **所有 Proxy 都不行時**（EA 啟動器、Epic Games 啟動器，或防竄改保護很嚴格的遊戲）：
   - 遊戲的啟動器或反作弊機制可能會完全擋掉 Proxy DLL。
   - 這時請改用 **Cheat Engine 注入 DLL**：等遊戲執行後，用 Cheat Engine 載入並注入 `UE5CEDumper.dll`。DLL 一樣會自動判斷 UE 版本，UI 也一樣透過具名管道（named pipe）連線。
   - CE 注入的操作步驟請見 [Quick-Start-zh-TW](Quick-Start-zh-TW)（選項 A）。

## Proxy 檔案的位置

UI 資料夾底下的 `proxy/` 子資料夾放著建置好的 Proxy DLL：

- `proxy/version.dll`：選擇此類型時部署。
- `proxy/dinput8.dll`：選擇此類型時部署。
- `proxy/dxgi.dll`：選擇此類型時部署。

按下 **Deploy** 時，Proxy 會被複製到目標遊戲的 `Binaries/Win64/` 資料夾（實際路徑顯示在 **Binaries Path** 欄）。模組化建置的遊戲也會自動處理好放置位置，不需要自己去找資料夾。

如果遊戲是模組化建置的 UE（例如 Satisfactory，引擎被拆成 `CoreUObject-Win64-Shipping.dll` 等獨立 DLL），Proxy 一樣放在遊戲主要的 `Binaries/Win64/` 資料夾，並從那裡載入其他相依的 DLL。

## 疑難排解

| 問題 | 解決方式 |
|---|---|
| 掃描後找不到任何遊戲 | 沒有安裝 Steam，或 Steam 收藏庫中沒有 UE 遊戲。請確認 Steam 正在執行，並檢查 `SteamApps/common/` 裡至少有一個 UE 遊戲的資料夾。 |
| 出現「Source DLL not found」錯誤 | Proxy DLL 還沒建置。請執行 `build.ps1 -Target ProxyDLL`（或用 `-Target All` 全部建置）產生 DLL。 |
| 部署時出現「File locked」 | 遊戲還在執行，或有檔案正被開啟。請關閉遊戲，以及任何正在使用該資料夾的編輯器後再試一次。 |
| 部署後 UI 連不上遊戲 | 請見上方〈Proxy 沒有載入，或導致遊戲當掉時〉，試著換一種 Proxy 重新部署。 |
| Status 欄警告有多個 Proxy DLL | 同一款遊戲被放了兩個以上的 Proxy（例如 **version.dll** *和* **dinput8.dll**）。請按 **Undeploy** 移除不需要的，再只部署想用的那一個。 |
| 部署 Proxy 後遊戲當掉 | 這種 Proxy 可能和遊戲的載入機制衝突。請換一種 Proxy 重新部署（勾選 **Force Overwrite**）。 |

## 相關頁面

- [Quick-Start-zh-TW](Quick-Start-zh-TW)：建置 Proxy DLL 並設定 UI。
- [Home-zh-TW](Home-zh-TW)：總覽與功能導覽。
- [Live-Walker-zh-TW](Live-Walker-zh-TW)：即時瀏覽執行中遊戲的物件。
- [Object-Tree-zh-TW](Object-Tree-zh-TW)：瀏覽遊戲的類別階層。
- [Instances-zh-TW](Instances-zh-TW)：找出某個類別的所有實例。
