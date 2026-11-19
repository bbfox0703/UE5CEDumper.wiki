🌐 [English](Proxy-Deploy) · **繁體中文** · [日本語](Proxy-Deploy-ja-JP)


# Proxy Deploy

**Proxy Deploy** 分頁可以找出 Steam 上安裝的 UE 遊戲（或裝在任何磁碟上的 UE 遊戲）、把 Proxy DLL 放進各遊戲的資料夾，並統一管理多款遊戲的 Proxy 更新。這是不透過 Cheat Engine 就能把 UE5CEDumper 載入遊戲的建議做法：放置 Proxy DLL 到正確資料夾位置、照平常方式啟動遊戲，再用 UI 連線即可。

由於 Proxy 在遊戲啟動時就會載入，它也會從那一刻起，先保留掛鉤需要的記憶體（**Live Funcs**、Call Trace 和函式呼叫都要靠這個掛鉤）；之後才注入的 DLL，可能會發現這塊記憶體已經被佔用。

分頁上方有一段說明，依優劣列出把 DLL 載入遊戲的幾種方式：① 部署 Proxy DLL（就是這個分頁）；② **Inject into running game…**（見下文）；③ **Tools** 選單裡的 Cheat Engine 做法；④ 獨立的 `UE5CEDumper.CT`。

## 快速開始

建置與安裝的基本步驟請見 [Quick-Start-zh-TW](Quick-Start-zh-TW)。本頁說明的是 Proxy DLL 建置（或下載）好之後的部署方式。

## 基本流程

### 1. 選擇 Proxy 類型

在 Proxy Deploy 分頁上方選擇要部署哪一個 DLL：

| Proxy 類型 | 適用情況 |
|---|---|
| **version.dll**（建議） | **請先試這個方法**：幾乎每個 Windows 程式都會載入 version.dll，所以能相容的遊戲最多。Proxy 啟動時只會開一條背景執行緒，等 Windows 釋放 loader lock（載入 DLL 期間持有的鎖）之後，這條執行緒才會啟動具名管道伺服器；掃描則要等您在 UI 按 **Start Scan** 才會開始。這是預設選項。 |
| **dinput8.dll** | 當 **version.dll** 和安裝程式的檢查或防竄改機制衝突時，改用這個。有些遊戲會先確認 version.dll 是不是 Windows 原本的檔案，才允許讀取存檔。如果放了 **version.dll** 之後遊戲讀不到存檔或無法執行，請改用 **dinput8.dll**。不過會匯入它的 UE 遊戲很少，所以通常不是正確的選擇。 |
| **dxgi.dll** | 適用於主程式（EXE）**既不**匯入 **version.dll**、**也不**匯入 **dinput8.dll** 的 D3D11/D3D12 遊戲（例如部分 SQUARE ENIX 或 Bandai Namco 的遊戲）。所有 D3D11/D3D12 的 UE 遊戲都一定會匯入 **dxgi.dll**，所以前兩者載入不了的時候，這個通常還是可以。只用 Vulkan 或 OpenGL 的遊戲不適用。 |
| **winmm.dll** | 備用選項。當 **dxgi.dll** 或 **version.dll** 這個檔名已經被別的東西*佔用*時使用：ReShade 常常把自己偽裝成 dxgi.dll，有些遊戲或 mod 載入器也會自帶 version.dll。Proxy 必須使用沒人佔用的檔名、且原來就會進行載入的DLL才能運作。能匯入 winmm.dll 的遊戲和 dxgi.dll 相同，所以 dxgi 載入不了的遊戲，換成它也一樣不行。 |

UI 上每個選項都有說明，滑鼠游標移到該項目上面就會顯示。

選項按鈕旁邊的 **Suggest proxy** 核取方塊勾選後，遊戲清單會多出一個 **Suggested proxy** 欄（見下方〈[遊戲清單](#遊戲清單)〉）。有操作正在執行時，這些選項按鈕會暫時無法切換。

### 2. 掃描遊戲

先在 **Source:** 選擇來源：

- **Steam**：按下 **Scan Steam**，UI 會依序：
  1. 從登錄檔或預設路徑找出 Steam 的安裝位置。
  2. 讀取 `libraryfolders.vdf`，找出所有已設定的 Steam 收藏庫資料夾。
  3. 逐一檢查 `SteamApps/common/`，找出 UE 遊戲的資料夾。
  4. 找出各遊戲的執行檔，以及它所在的 `Binaries/Win64/` 資料夾。
- **Scan Drives**：用來找不是裝在 Steam 的遊戲（Epic、GOG、手動安裝等）。勾選要搜尋的磁碟，再按 **Scan Drives**。**Refresh Drives** 會重新讀取磁碟清單；**Cancel** 會停止掃描。Steam 收藏庫與系統資料夾會自動略過。

掃描完成後，表格會列出所有找到的遊戲。**Status** 欄顯示*目前所選* Proxy 類型在該遊戲的狀態：

| Status | 意義 |
|---|---|
| **NotDeployed** | 資料夾裡沒有我們的任何 Proxy。 |
| **DeployedCurrent** | 已有我們的 Proxy，版本和來源 DLL 相同。 |
| **DeployedOutdated** | 已有我們的 Proxy，但版本不同（較舊）。 |
| **DeployedOtherType** | 目前所選的類型不在，但已經部署了我們的另一種 Proxy（**Details** 欄會寫出是哪一種，例如「Deployed as dxgi.dll」）。 |
| **OtherProxy** | 有同名的 DLL，但屬於其他程式。UI 不會動它。 |
| **Unreadable** | 有 Proxy 檔名的檔案讀不到（沒有權限，或正被其他程式開啟），因此無法判斷是誰的。UI 不會寫入也不會刪除它。 |
| **ErrorLocked** / **ErrorOther** | 上一次檔案操作失敗：多半是遊戲還在執行，或發生了預期外的錯誤（詳見 **Details** 欄）。 |

**Refresh** 會重新檢查清單中遊戲的部署狀態。**Cancel operation** 會停止分頁中正在執行的長時間操作（掃描、部署、更新等）。已經開始處理的那一項會做完，結果訊息會如實回報實際完成了哪些。

### 3. 勾選遊戲

預設不會勾選任何遊戲。請用按鈕或核取方塊選擇要部署的遊戲：

- **All**：全部勾選。
- **None**：全部取消。
- **Invert**：反向選取。
- 也可以直接勾選最左欄的核取方塊，一次選一款遊戲。

### 4. 部署到勾選的遊戲

勾選好之後按 **Deploy**，Proxy DLL 就會被複製一份到各遊戲的 `Binaries/Win64/` 資料夾。完成後 UI 會顯示結果摘要（例如「Deployed: 5 success, 0 failed」）。

部署完成後，該遊戲的 Status 欄會顯示 **DeployedCurrent**，**Version** 欄則顯示目前安裝的 Proxy 版本。下次啟動遊戲時，Proxy DLL 就會自動載入。

如果某款遊戲已經有我們的*另一種* Proxy，這款遊戲會被**略過**（原因寫在 **Details** 欄），即使勾選 **Force Overwrite** 也一樣。同一個資料夾放兩個我們的 Proxy 不會有任何幫助。要換類型，請先 **Undeploy**。

**Deploy** 旁邊還有兩個核取方塊，會改變實際寫入的內容。這兩個選項每次啟動程式都會重設為關閉：

- **Use confirmed-working proxy**：勾選的遊戲如果*完全沒有*我們的 Proxy（例如重新安裝過），就改部署記錄中確認可用的類型，而不是上方選的類型。沒有記錄的遊戲仍部署所選的類型。
- **Replace other tools' DLLs**：允許覆蓋*不是*我們的 DLL（ReShade、Special K、ASI 載入器、遊戲自帶的 wrapper 等）。**這個動作無法復原**：不會留備份，被覆蓋的檔案就沒了。

## 遊戲清單

除了 **Game**、**Binaries Path**、**Status**、**Version**、**Details** 之外，清單還有兩欄可以幫忙判斷 Proxy 是否真的有作用：

- **Loaded?**：UE5CEDumper 是否*確實*在該遊戲中載入過。判斷方式是檢查 `%LOCALAPPDATA%\UE5CEDumper\Logs\` 底下有沒有這款遊戲自己的記錄檔資料夾。如果顯示 **DeployedCurrent**，這欄卻是「not observed」，代表檔案放好了、但 Proxy 從來沒有執行過，請換一種 Proxy 或改用注入。開頭出現「shared · 」表示清單中另一款遊戲也寫入同一個記錄檔資料夾（執行檔名稱相同），所以顯示的載入紀錄可能是那款遊戲的；「stale · 」表示那裡最新的記錄檔已經超過記錄檔的保留期限，所以那是很久以前的載入。
- **Suggested proxy**（勾選 **Suggest proxy** 時才會出現）：建議部署的 Proxy，優先順序依序是：這個執行檔確認可用的類型（「confirmed working」）、您上次為這款遊戲選的類型（「last used」）、如果只用注入方式載入過就顯示「injection」，都沒有時就是預設的 **version.dll**，並附上這個 EXE 還能載入的其他 Proxy 當作替代選項。開頭出現「shared · 」表示清單中另一款遊戲的執行檔名稱相同，所以不會採用這個執行檔的「confirmed working」或「injection」記錄。這一欄本身不會更改您選的類型。

## 更新與重新部署

### 更新 UE5CEDumper 之後

已部署的 Proxy 會一直停在部署當時的版本。更新 UE5CEDumper 之後：

1. 關閉每一款會載入我們 Proxy 的遊戲。執行中的遊戲會鎖住它的 Proxy 檔案，更新會失敗並顯示「File locked (game running?)」。
2. 先列出遊戲（**Scan Steam** 或 **Scan Drives**），再按 **Update All**（見下文）。
3. 重新啟動遊戲。

在這之前，每款遊戲執行的仍是舊版本的 DLL。舊版本的 Proxy 可能還在使用舊的共用具名管道，新版 UI 不會連線到這個管道：這時按 **Connect** 會出現「Old UE5Dumper DLL」。舊 Proxy 的 DLL 也沒有新版本加入的功能。

### 重新部署同一種 Proxy

用 `build.ps1` 重新建置 Proxy DLL 之後，可以再按一次 **Deploy**。沒勾 **Force Overwrite** 時，已經是相同版本的遊戲會自動略過；勾選後，即使版本相同也會強制覆蓋。**Force Overwrite** 的設定會保留到下次開啟程式。

### 一次更新所有已部署的 Proxy

按 **Update All** 會檢查清單中每款遊戲的 `Binaries/Win64/` 資料夾，只要裡面有我們的 Proxy DLL（version.dll、dinput8.dll、dxgi.dll、winmm.dll），就以 UI `proxy/` 資料夾裡最新建置的版本更新。重建新版本後想一次套用到所有遊戲、不想一款一款勾選時，就用這個。

**Update All** 的運作方式：

1. 找出 UI `proxy/` 資料夾中，*每一種* Proxy 的最新版本。
2. 逐一檢查每款遊戲已經部署了哪些我們的 Proxy DLL。
3. 只更新該遊戲已部署的 Proxy（例如某款遊戲同時有 **version.dll** 和 **dinput8.dll**，兩個會分別更新）。這和上方目前選的是哪個 Proxy 類型無關。它不會加裝原本沒有的類型，也不會覆蓋其他程式的 DLL。
4. 已經是這個版本的 Proxy 會略過，除非勾選了 **Force Overwrite**。
5. 回報更新了幾個、幾個已是最新、幾個失敗（「Updated: N, up-to-date: N, failed: N」）。

**Update All** 只處理清單中的遊戲，所以請先掃描。手動部署過 Proxy 的遊戲，要等掃描把它列出來之後才會更新。

**注意**：一款遊戲只部署一個 Proxy（不論哪一種）是正常情況，*不會*出現警告。如果不小心在同一款遊戲放了兩個以上（例如 **version.dll** 和 **dinput8.dll** 都有），**Details** 欄會顯示警告：執行時只會有一個 Proxy 生效，所以這多半是誤操作。請用 **Undeploy** 全部移除，再只部署想用的那一個。

### 移除 Proxy

勾選遊戲後按 **Undeploy**，就會把我們的 Proxy DLL 從這些遊戲的資料夾刪除。它會移除*所有*類型（version / dinput8 / dxgi / winmm），不只是上方選的那一種。UI 只會刪除它能認出是自己的 DLL（依 DLL 版本資訊中的 ProductName 判斷）；屬於其他程式的 DLL（mod 載入器、其他工具）一律不動，只會在結果中回報。

### 殘留的 Proxy DLL

透過 Steam 解除安裝遊戲時，如果資料夾裡還有我們的 Proxy DLL，這個資料夾就會留下來，因為 Steam 不會刪除不是它裝的檔案。**Leftover proxy DLLs** 區塊就是用來找這些殘留：

- **Find leftovers**：在 Steam 收藏庫中找出只剩我們 Proxy DLL 的資料夾，另外也會檢查我們的記錄檔中曾經部署過 Proxy 的位置。它只回報，不會刪除任何東西。
- **Report…**：產生一份試跑（dry run）用的文字檔，列出哪些會被移除、哪些會保留，並自動開啟。
- **Delete checked (N)**：先跳出確認視窗列出完整路徑，確認後把勾選的 DLL 移到**資源回收筒**，再刪除因此變成空的資料夾。每一列預設都不勾選，也沒有「全選」，請逐一自行勾選。
- **Open folder**：開啟這筆殘留 DLL 所在的資料夾。

## 注入執行中的遊戲（不用 Proxy）

**Inject into running game…** 會把 `UE5Dumper.dll` 載入*已經在執行*的 UE 遊戲。不需要安裝任何檔案、不需要 Cheat Engine、也不必重啟遊戲，但每次啟動遊戲都要重做一次。選好遊戲的處理程序後，等 DLL 完成掃描、開啟具名管道，UI 就會自動連線；等待期間，結果訊息會顯示經過的秒數（最多 45 秒）。如果遊戲是以系統管理員身分執行，會跳出 UAC 視窗，讓 UI 以提高的權限注入；但之後 Windows 只允許以系統管理員身分啟動的 UE5DumpUI 連線到這款遊戲，結果訊息也會說明這一點。只支援 x64 遊戲，並且只適合單機或離線遊玩（反作弊機制可能會擋下）。所有 Proxy 都載入不了時，請試這個方法。

已經載入 DLL 的遊戲（透過 Proxy、先前的注入或 Cheat Engine 的 table 載入），在處理程序清單中會有標示（「already active; Inject will just Connect」），UI 會直接連線，不會再注入一次。

在 Linux 上，UI 必須在遊戲的 Proton prefix 裡執行，而且目前只有注入這個方法被回報可以使用。做法見 Quick Start 的〈[在 Linux 上透過 Proton 執行](Quick-Start-zh-TW#在-linux-上透過-proton-執行)〉。

### Proxy 加上之後的注入

如果遊戲裡還是出現了兩份 DLL（遊戲資料夾裡的 Proxy，加上之後注入的一份，例如用 `inject-ue.ps1` 注入），會由後載入的那一份接手。後載入的 DLL 完成自己的掃描後，會關閉 Proxy 那一份，改由自己服務遊戲的具名管道；已經找到先前那一份 DLL 的 Cheat Engine table 通常可以繼續使用。先前那一份 DLL 持有的功能會結束（God Mode、移動與時間的設定、force field 和 Fly 的持有、Teleport 的 marker、數值掃描）。已連線的 UI 會顯示「Disconnected」，請再按一次 **Connect**。如果 Proxy 是舊版本，用 **Update All**（或 **Undeploy**）處理會比較乾淨。

## Proxy 沒有載入，或導致遊戲當掉時

部署 Proxy 之後 UI 還是連不上遊戲（或遊戲一啟動就當掉），請依序排查：

1. **查看 Loaded? 欄與記錄檔**：DLL 會把記錄檔寫到 `%LOCALAPPDATA%\UE5CEDumper\Logs\<遊戲處理程序名稱>\`。如果這款遊戲一直沒有出現這個資料夾，代表 Proxy 從來沒有載入。

2. **換一種 Proxy**：
   - **version.dll** 連不上或當掉 → 改用 **dxgi.dll**。
   - **dxgi.dll** 這個檔名已經被 ReShade 或其他工具佔用 → 改用 **winmm.dll**。
   - **dinput8.dll** 只對少數會載入它的遊戲有用。
   - **Suggested proxy** 欄會列出這個 EXE 能載入哪些 Proxy。

   每種 Proxy 在 Windows 載入流程中被載入的時間點不同，這個 Proxy DLL 不行，換一個可能就可以成功。換類型的方法：勾選遊戲、按 **Undeploy**，再選另一個選項按鈕，然後按 **Deploy**。

3. **所有 Proxy 都不行時**（EA 啟動器、Epic Games 啟動器，或防竄改保護很嚴格的遊戲）：
   - 遊戲的啟動器或反作弊機制可能會完全擋掉 Proxy DLL。
   - 這時請改用 **Inject into running game…**（見上文），或是 **Cheat Engine 注入 DLL**：等遊戲執行後，用 Cheat Engine 載入並注入 `UE5Dumper.dll`。DLL 一樣會自動判斷 UE 版本，UI 也一樣透過具名管道（named pipe）連線。
   - CE 注入的操作步驟請見 [Quick-Start-zh-TW](Quick-Start-zh-TW)（方法 B）。

## Proxy 檔案的位置

UI 資料夾底下的 `proxy/` 子資料夾放著建置好的 Proxy DLL：

- `proxy/version.dll`：UI 選擇 version.dll 類型時部署。
- `proxy/dinput8.dll`：UI 選擇 dinput8.dll 類型時部署。
- `proxy/dxgi.dll`：UI 選擇 dxgi.dll 類型時部署。
- `proxy/winmm.dll`：UI 選擇 winmm.dll 類型時部署。

右下角的 **Source DLL:** 會顯示目前所選類型的來源 DLL 版本。

按下 **Deploy** 時，Proxy 會被複製到目標遊戲的 `Binaries/Win64/` 資料夾（實際路徑顯示在 **Binaries Path** 欄）。模組化建置的遊戲，UI 也會自動處理好放置位置，不需要自己去找資料夾。

如果遊戲是模組化建置的 UE（例如 Satisfactory，引擎被拆成 `…-CoreUObject-Win64-Shipping.dll` 等獨立模組），真正的執行檔會放在 `Engine\Binaries\Win64\`，而不是遊戲自己的資料夾。掃描會找到這個執行檔，Proxy 也會放在它旁邊。

## 疑難排解

| 問題 | 解決方式 |
|---|---|
| 掃描後找不到任何遊戲 | 沒有安裝 Steam，或 Steam 收藏庫中沒有 UE 遊戲。請確認 Steam 正在執行，並檢查 `SteamApps/common/` 裡至少有一個 UE 遊戲的資料夾。不是裝在 Steam 的遊戲，請改用 **Scan Drives**。 |
| 出現「Source DLL not found」錯誤 | `UE5DumpUI.exe` 旁邊的 `proxy\` 資料夾裡缺少這個 Proxy DLL。請使用發行版的 zip 檔，或執行 `build.ps1 -Target DLL`（建置 DLL 與全部四種 Proxy）。`-Target ProxyDLL` / `ProxyDinput8` / `ProxyDxgi` / `ProxyWinmm` 則只建置其中一種。 |
| 部署時出現「File locked (game running?)」 | 遊戲還在執行，或有檔案正被開啟。請關閉遊戲，以及任何正在使用該資料夾的編輯器後再試一次。 |
| 部署後 UI 連不上遊戲 | 請見上方〈Proxy 沒有載入，或導致遊戲當掉時〉。先看 **Loaded?** 欄，再試著換一種 Proxy。 |
| 按 **Connect** 出現「Old UE5Dumper DLL」 | 遊戲執行的是舊版本的 Proxy。請關閉遊戲，按 **Update All**，再重新啟動遊戲（見上方〈更新 UE5CEDumper 之後〉）。 |
| Details 欄警告有多個 Proxy DLL | 同一款遊戲被放了兩個以上的 Proxy（例如 **version.dll** *和* **dinput8.dll**）。請按 **Undeploy** 全部移除，再只部署想用的那一個。 |
| 遊戲顯示 **OtherProxy** | 有其他程式的 DLL 用了這個檔名。請改選檔名沒被佔用的 Proxy 類型（例如 **winmm.dll**）；如果真的要覆蓋，再勾選 **Replace other tools' DLLs**（無法復原）。 |
| 部署 Proxy 後遊戲當掉 | 這種 Proxy 可能和遊戲的載入機制衝突。請先 **Undeploy**，換一種 Proxy 類型後再部署。 |

## 相關頁面

- [Quick-Start-zh-TW](Quick-Start-zh-TW)：建置 Proxy DLL 並設定 UI。
- [Home-zh-TW](Home-zh-TW)：總覽與功能導覽。
- [Live-Walker-zh-TW](Live-Walker-zh-TW)：即時瀏覽執行中遊戲的物件。
- [Object-Tree-zh-TW](Object-Tree-zh-TW)：瀏覽遊戲的類別階層。
- [Instances-zh-TW](Instances-zh-TW)：找出某個類別的所有實例。
