🌐 [English](System) · **繁體中文** · [日本語](System-ja-JP)

# System

**System** 分頁是 Dumper 的狀態與診斷總覽。它會顯示找到的引擎全域指標（**GObjects / GNames / GWorld**，以及非必要的 **FSparseDelegateStorage** 和 **&GEngine**）、偵測到的 UE 版本、物件數量，還有各種健康檢查與診斷資訊：版本是否相符、AOBMaker 狀態、ProcessEvent 自我測試、DLL 處理指令的負擔、即時的管道通訊記錄，以及記錄檔資料夾的維護功能。分頁最底部是實驗性功能的開關。沒有連線到遊戲時，會顯示「**Not connected — connect to view pointers**」。

這裡的位址會依照工具列上 **Address:** 選的格式顯示（見 [Options & CE Export Options](Options-and-CE-Export-Options-zh-TW)）。

---

## UE Version

顯示 Dumper 目前採用的引擎版本，旁邊的標記說明這個版本是**怎麼**判斷出來的：

| 標記 | 意義 |
|-------|---------|
| **✓ Detected** | 自動偵測，可信度高。 |
| **🔧 User Override** | 您手動指定的版本（依遊戲分別儲存，每次啟動都會套用，直到您選回 **Auto**）。 |
| **⚠ Does not fit this game**（琥珀色） | 目前生效的指定版本和這款遊戲自己的函式不符：函式的參數數量和大小，放在另一個 UE 版本的結構才會用的位置。版本下方會有一段說明，解釋這代表什麼。請選 **Auto**，或改選相符的版本。 |
| **⚠ Low Confidence** | 是用比較不可靠的備用方法判斷的（單純比對特徵碼，或依發行商推測），所以這個版本可能不對。如果數值、匯出結果或函式呼叫看起來不對，請在下方指定正確的版本。 |

- **Override**：下拉式選單，可以強制這款遊戲使用特定的 UE 版本：**UE 4.11** 到 **UE 5.8**，或是 **Auto**。依遊戲分別儲存，每次啟動都會套用。只有在偵測到的版本明顯錯誤時才使用。它的工具提示說明了指定版本會改變什麼：
  - 它**不只是一個標籤**，而是會改變 DLL 讀取這款遊戲的方式。GObjects、GNames 和屬性位移是從遊戲實際量出來的，不會因此改變；量不到的部分則會依照指定的版本，包括 UE4 的屬性欄位、soft 與 lazy 指標、set 和 map、CE 匯出的結構，以及掃描量到之前的函式參數。
  - 版本指定錯誤時，這些部分會讀錯；根據讀錯的資料所做的寫入或函式呼叫，可能會讓遊戲當掉。
  - 啟動時，儲存的指定版本也會略過「版本太舊」的檢查。這項檢查和 sparse delegate 的掃描，要到下次啟動才會反映變更。
  - 掃描量過遊戲的函式之後，和這些函式不符的版本會**被拒絕**：分頁頂端會顯示「*UE x.y does not fit this game: … The override was not applied.*」。如果指定版本是更早之前儲存的，或是在掃描能檢查之前就選好的，則會改為顯示琥珀色的 **⚠ Does not fit this game** 標記。
  - 選 **Auto** 會立刻回到偵測到的版本。如果這次執行期間沒有這款遊戲的偵測結果可以回復，會出現一段藍色說明，表示 Auto 要到下次啟動才會生效；在遊戲重新啟動之前，目前指定的版本仍然有效。
- **Publisher**：當執行檔符合已知發行商（例如 Square Enix）時會顯示這一行提示，因為發行商可能會影響版本判斷。
- **Invoke timeout (ms)**：呼叫 UFunction 時的等待時間（預設 **5000**，也就是 5 秒；範圍 1000～60000）。如果記錄檔出現 `GameThreadDispatch: invoke timeout`，請把它調高（Blueprint widget 的 delegate 常常需要 10～30 秒）。依遊戲分別儲存；和預設值不同時會出現 **⏱ Custom** 標記；改回 5000 即可清除。

> ⚠ 除非偵測結果明顯錯誤，否則請讓 Override 維持在 **Auto**。

版本下方可能會出現警告框：

- **Unsupported engine**：遊戲是 UE 4.10 以前的版本，或是 Unreal Engine 3。這些引擎沒有本工具讀取的物件陣列結構，所以會刻意略過掃描。（如果其實是 UE4/UE5 的遊戲、只是版本被誤判得太舊，請用 **Override** 指定正確版本，再重新連線。）
- **⚠ Dynamic offsets were not fully measured**（琥珀色）：部分結構位移沒有實際量到，改用了該 UE 版本的預設值。Dumper 仍然可以使用，但以這些位移算出的數值與匯出結果可能不正確。

---

## 全域指標

每個找到的指標都有一張卡片，顯示**解析出的位址**、比對成功的 **AOB 特徵碼 ID**（獨立一行），以及 **AOB:** 這一行，列出找到它的那個**掃描命中指令**的位址。卡片上的按鈕：

| 按鈕 | 功能 | 需要 AOBMaker？ |
|--------|--------|:---------------:|
| **Copy**（位址那一列） | 把解析出的指標位址複製到剪貼簿。 | 否 |
| **HEX** | 讓 Cheat Engine 的十六進位檢視跳到這個指標位址。 | **是** |
| **ASM**（**AOB:** 那一列） | 讓 Cheat Engine 的反組譯器跳到 AOB 掃描命中的指令。 | **是** |
| **Copy**（**AOB:** 那一列） | 把掃描命中的位址複製到剪貼簿。 | 否 |
| **SYM**（*GObjects / GNames*） | 產生 CE AA 指令碼，把 GObjects 註冊成 `gobjects_addr` 符號，或把 GNames 註冊成 `gnames_addr`。AOB 由 AOBMaker 應用程式產生。 | **是，還需要 AOBMaker 應用程式** |
| **SYM**（*GWorld*） | 產生 CE AA 指令碼，把 GWorld 位址註冊成 `gworld_addr` 符號。 | **是** |
| **SYM**（*&GEngine*） | 產生 CE AA 指令碼，把 &GEngine 的指標欄位註冊成 `gengine_addr` 符號。 | **是** |

**HEX / ASM / SYM** 按鈕會直接操作 [AOBMaker CE 外掛程式](AOBMaker-Integration-zh-TW)，沒有連線時按鈕會禁用（它們沒有改用剪貼簿的替代做法，請改按 **Copy**）。按下 **HEX** 或 **ASM** 之後，分頁頂端會說明 Cheat Engine 跳到哪裡（例如 *CE disassembler: GObjects AOB scan hit @ …*），或以紅字說明為什麼沒有跳過去。

關於 **SYM**：

- GObjects 和 GNames 的 **SYM** 按鈕有粉紅色外框和一個小小的 **UI** 標記：它們還需要 AOBMaker 應用程式，而且要和 UE5DumpUI 用相同的權限等級執行。工具列上 AOBMaker 的 **UI** 圓點是綠色時，這個標記是粉紅色；圓點是灰色時，標記也是灰色。只有在符號會落在 DLL 找到的位址上時，才會送出；否則分頁會顯示 *Not pushed* 和原因。
- 用 AOB 註冊的符號在啟用時會重新掃描，所以遊戲重啟後仍可正常使用。
- 在會匯出全域變數的遊戲（*Satisfactory* 和其他模組化建置的遊戲）上，GWorld、&GEngine 和 GObjects 的 **SYM** 會改用遊戲匯出的符號來註冊。Cheat Engine 會依名稱解析它，所以遊戲重啟或更新後仍可正常使用；這時 GObjects 的 **SYM** 也不需要 AOBMaker 應用程式（沒有粉紅色標記）。這項功能需要和 UI 相同建置的 DLL（見下方的 **DLL build**）。
- 接著，**SYM** 會說明 Cheat Engine 有沒有真的啟用這個符號；沒有啟用時，會以紅字顯示 Cheat Engine 給的原因。比 v20260930 舊的 AOBMaker 外掛程式無法回報這件事，這時 **SYM** 會請您確認記錄有沒有勾選。如果外掛程式沒有及時回應，請先看看 Cheat Engine 的位址清單，再決定要不要重按 **SYM**。

可能看到的狀態訊息有：**⚠ AOB failed — found via …**（AOB 失敗，但備用方法成功找到）、**🔴 All AOB patterns failed**（所有 AOB 特徵碼都失敗），或 **GWorld not found (non-critical)**。GWorld 不是必要的，找不到時很多功能照樣能用。

> 如果要把 GWorld / GameEngine 以*可以直接使用的指標符號*（`[UE_GWorld]+offset`）加進 Cheat Engine，請用 [Teleport](Teleport-zh-TW) 頁面上的 **Global Pointers** 卡片。它透過 DLL 即時解析，比直接用位址更不怕遊戲重啟。

### FSparseDelegateStorage

**非必要**的指標（UE 4.23 以上）。有了它，才能展開 `MulticastSparseDelegateProperty` 的內容，**Find Refs** 也才能涵蓋 sparse delegate。如果找不到它的 AOB，就無法展開 sparse delegate（仍然看得到「有沒有綁定」，但看不到完整的綁定內容）。**UE 4.23 以前**的引擎根本沒有 sparse delegate，所以沒有東西可找；這不是本工具的限制。

### &GEngine（engine slot）

**非必要**的指標：存放 `UEngine*` 的靜態欄位。找到它之後，查詢引擎物件時就不必走訪整個物件池，以 GameEngine 為起點的 CE 記錄在遊戲重啟後也仍可正常使用。如果找不到它的 AOB，查詢引擎物件時會改為掃描 GObjects（比較慢），以 GameEngine 為起點的 CE 匯出也只能用固定位址。

---

## Total Objects

Dumper 在 GObjects 陣列中看到的 `UObject` 數量。可以快速確認陣列有沒有找對：合理的數量大約是數萬到數百萬；太少或誇張到不合理，就代表找錯陣列了。

---

## Extra Scan 與快取

- **Extra Scan**：只有在某些指標沒找到時才會出現。它會用更積極的掃描方式（約 5～20 秒）把指標找回來。（**Test Extra Scan** 是開發用的診斷功能，只會*模擬*掃描進度的畫面，不會真的重新掃描。）
- **快取管理**：Dumper 會依遊戲記住成功的掃描特徵碼，下次啟動時就能立刻解析。**Clear This Game** 會清掉目前這款遊戲的快取，下次重新完整掃描；**Reset All** 會清掉所有遊戲的快取（舊的快取檔會另存成編號備份 `.001`～`.010`）。

---

## Diagnostics

- **UI build / DLL build**：UI 與已注入 DLL 的建置編號，以及比對結果：**✓ matched**（相符），或 **⚠ DLL outdated — redeploy from Proxy Deploy tab (game must be closed)**。不相符代表注入的 DLL 是舊版，請到 [Proxy Deploy](Proxy-Deploy-zh-TW) 重新部署。（顯示 **⚠ DLL pre-dates build-number probe** 時，請當作是舊版。）
- **AOBMaker plugin**：顯示 **● Connected**，或是 **○** 加上連不上的原因（例如 *AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded*；或是 *AOBMaker pipe busy*，表示另一個程式佔用了它唯一的連線）。HEX/ASM/SYM 按鈕（以及整個程式中其他推送到 AOBMaker 的功能）能不能用，就看這裡。AOBMaker 應用程式的狀態只會顯示在工具列上（它的 **UI** 圓點）。
- **Run Self-Test**：自動挑一個 `KismetMathLibrary` 的輔助函式，以 static-native 的快速路徑呼叫，並檢查回傳值。這可以確認 **ProcessEvent hook** 裝在正確的 vtable 位置上，而所有函式呼叫都建立在這個 hook 之上。綠色訊息表示通過，紅色表示失敗。失敗時會說明可能的原因，例如 vtable 位置判斷錯誤（請在 `init-*.log` 中找 `VALIDATION FAILED`；重新部署 DLL 也無法解決），或是這款遊戲編譯該輔助函式的方式，讓它透過 ProcessEvent 呼叫時不會有任何作用。

---

## Maintenance

- **Open Log Folder**：用檔案總管開啟程式的記錄檔資料夾（`%LOCALAPPDATA%\UE5CEDumper\Logs`）。回報問題時請先從這裡著手。超過 21 天的記錄檔會自動刪除。
- **Compress Logs**：用 NTFS 壓縮功能，直接壓縮已封存的記錄檔。檔名不變，任何文字編輯器都能直接開啟，不需要解壓縮。最近的記錄檔和正在使用中的記錄檔會略過，遊戲執行中也可以放心使用。只有在 NTFS 磁碟上才會顯示。
- **Compress logs older than 7 days at startup**：預設關閉。開啟後，每次啟動程式都會在背景壓縮 7 天以上沒有變動的記錄檔。它不會影響 21 天的自動清除。
- **Remove All Snapshot Data** *（實驗性功能，只有在開啟[實驗性功能](#實驗性功能)時才會顯示）*：從磁碟上永久刪除所有遊戲的 snapshot 資料庫**檔案**（位於 `%LOCALAPPDATA%\UE5CEDumper\Snapshots`），不是只刪除資料列。正在擷取中、使用中的檔案會略過，書籤也不會受影響。**無法復原。**

---

## Diagnostics — DLL dispatch cost

顯示管道指令在遊戲裡造成多少負擔。這些計數涵蓋所有連到這款遊戲 DLL 的程式（例如 AI 用戶端的 MCP 伺服器），不只是這個 UI。需要和 DLL 保持連線。

- **Refresh**：讀取一次最新資料。只會讀取，可以放心重複按。
- **Reset counters**：清除計數並重新計時，讓下一次量測只涵蓋您特地做的那一個動作。最後一個程式和 DLL 中斷連線時，計數也會自動清除。
- **Auto (5s)**：每 5 秒自動重新讀取；切到其他分頁時會暫停。

摘要會顯示處理了幾次指令、DLL 的指令處理器有多忙、遊戲程式的記憶體 / CPU / 執行緒 / 控制代碼數量，以及遊戲執行緒的健康狀況（ProcessEvent hook 是否持續觸發：**responsive** 或 **STALLED**）。記憶體、CPU、執行緒和控制代碼的數字是**整個遊戲程式**的數值：DLL 是在遊戲裡執行的，無法單獨量測；只有逐指令的表格才純粹是 Dumper 本身的負擔。表格會列出每種管道指令的 **Count**、**Total ms**、**Avg ms**、**Max ms** 和 **% busy**。

---

## Pipe Activity

即時顯示這個 UI 自己和遊戲 DLL 之間的管道通訊（最新的在最上面），內容和管道記錄檔相同，方便直接查看。連到同一款遊戲的其他程式，它們的通訊不會顯示在這裡。各欄依序是：**時間 · 通道**（I = interactive 互動通道，B = bulk 大量資料通道）**· 方向**（→ 送出，← 回應並附上來回毫秒數，⚡ 事件）**· 指令 · id**。可以用來確認大量掃描在 bulk 通道傳輸時，互動指令仍然能即時回應。**Pause** 會暫停更新；**Clear** 會清空清單。

---

## 實驗性功能

分頁的最後一行、AOBMaker 連結的左邊，有一個顏色很淡、沒有文字標籤的核取方塊。它的工具提示是 **Enable advanced experimental features**。程式會記住這個選擇，重新啟動後也一樣。

- **勾選時**：會出現實驗性的分頁，包括 [Call Trace](Call-Trace-zh-TW)、[Detect Stats](Detect-Stats-zh-TW)、[Snapshot](Snapshot-zh-TW)、[SPC Query](SPC-Query-zh-TW) 和 [Class Pivot](Class-Pivot-zh-TW)；其他分頁裡的實驗性部分也會出現，例如 [Teleport](Teleport-zh-TW) 的 Fly、See-through、Stealth、Keep Foreground、Coordinate Library 和 Standalone Trainer 卡片，[Properties](Properties-zh-TW) 的 **Force field (hold across instances)**，以及上方的 **Remove All Snapshot Data**。
- **取消勾選時**：這些部分會隱藏起來，它們在遊戲裡正在執行的東西也會關閉，包括 Fly、See-through、Stealth 的固定和 Keep Foreground。Live Funcs 為 Call Trace 保留的追蹤資料會被捨棄。如果取消勾選時 UI 沒有連線，會在下次連線時關閉。
- **在這次執行期間鎖定**：只要開過 Snapshot、SPC Query、Class Pivot 或 Call Trace 分頁，這個核取方塊就會一直維持勾選，直到 UI 重新啟動。這時核取方塊會變成無法選取，工具提示會顯示「*Advanced experimental features stay on until the UI restarts, because Snapshot, SPC Query, Class Pivot or Call Trace was opened this session.*」。

---

## 相關頁面

- [Options & CE Export Options](Options-and-CE-Export-Options-zh-TW)：控制這些位址顯示方式的 **Address:** 格式選擇。
- [Teleport](Teleport-zh-TW)：把 GWorld / GameEngine 變成可以直接使用的 CE 符號的 **Global Pointers** 卡片。
- [AOBMaker Integration](AOBMaker-Integration-zh-TW)：**HEX / ASM / SYM** 按鈕會推送哪些東西到 Cheat Engine。
- [Proxy Deploy](Proxy-Deploy-zh-TW)：建置編號不相符時，重新部署 DLL。
