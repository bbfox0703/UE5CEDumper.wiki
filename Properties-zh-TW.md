🌐 [English](Properties) · **繁體中文** · [日本語](Properties-ja-JP)

# Properties (屬性搜尋)

## 概述

**Properties** 分頁可跨所有已載入的 UClasses 按名稱搜尋特定的 UPROPERTY 欄位。當你知道某個屬性叫做「Health」、「Gold」或「Ammo」之類的名稱，但不知道哪個類別擁有它時，就可使用此功能。不同於 [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props-zh-TW) 分頁（進行評分/排名），這是一個字面子字串搜尋，可選擇進行類型篩選。

## 基本工作流程

1. 在 **Property name** 輸入欄位中輸入屬性名稱（例如「Health」、「Mana」、「Gold」）。子字串配對不分大小寫。

2. *（可選）* 在 **Type filter** 欄位中進行類型篩選。開始輸入屬性類型關鍵字（例如 opt → OptionalProperty、weak → WeakObjectProperty、del → DelegateProperty）。以逗號分隔多個類型以實現邏輯 OR。自動完成會建議所有 FProperty 類型。

3. *（可選）* 切換 **Game classes only** 以排除引擎類別（/Script/Engine/*），保留結果只顯示遊戲特定的類別。預設為開啟。

4. *（可選）* 切換 **Deep (structs/containers)** 以遍歷巢狀結構成員和結構類型容器（TArray<FStruct>、TSet<FStruct>、TMap<K,FStruct>）。預設為關閉（更快速）。啟用時，埋藏在例如 SaveSlotList[].MsTuneData.GP 的欄位將可透過其葉名稱找到。

5. 按一下 **Search**（或在任一輸入欄位中按 Enter）以對 DLL 執行查詢。狀態訊息會顯示結果計數和掃描指標。

6. 瀏覽網格下方的結果。按一下欄標題以排序。

## 用戶端側結果篩選

搜尋列下方有一個 **Filter results** 欄位，可用來改進已取得的結果，*無須* DLL 往返。這相當快速 — 適合透過類別名稱、屬性名稱、類型或甚至預覽值來縮小大型結果集。跨 Class / Property / Type / Super / Preview 欄位進行不分大小寫的子字串比對。

## 結果網格欄位

| 欄位 | 備註 |
|--------|-------|
| **Class** | 聲明或繼承此屬性的類別。 |
| **Scope** | 繼承徽章。如果此屬性唯一於該類別，則為空白；如果子類別共享，則為「+1 inheritor」/ 「+N inheritors」。暫停以查看詳細資訊（定義類別路徑、是否為引擎或遊戲特定）。 |
| **Super** | 父類別（直接超類別）。 |
| **Property** | 欄位名稱。針對深層（巢狀）比對，這是一個以點分隔的路徑（例如 `SaveSlotList[].MsTuneData.GP`），在工具提示中說明 — 不存在單一類別絕對偏移量，因此這些列隱藏「複製偏移量」/ 「凍結」。 |
| **Type** | FProperty 類型。針對容器/結構體，顯示為 `ArrayProperty [ObjectProperty]` 或 `StructProperty (FVector)`。 |
| **Offset** | 十六進位偏移量（可排序）。巢狀路徑隱藏。 |
| **Size** | 屬性的位元組大小。 |
| **Preview** | 來自類別預設物件 (CDO) 的即時值樣本。 |
| **Funcs** | 批次「Find Funcs」結果：緊湊的 `N · func1, func2` 摘要，顯示參考此屬性的 UFunctions。空白，直到透過 **Batch Funcs** 按鈕或每列內嵌 **Find Funcs** 進行填入。 |
| **Actions** | 每列內嵌按鈕（見下文）。 |

## 每列動作

每個結果列都有一個按鈕列（右側）：

- **Find Funcs**：Xref 查詢 — 開啟一個對話，列出每個讀取或寫入此欄位的 UFunction。使用靜態 Kismet 位元組碼分析。速度較慢（每個屬性進行完整遊戲範圍掃描）；下方的批次按鈕對於多列更有效率。

- **finder**（Find Instances）：切換至 [Instances](Instances-zh-TW) 分頁，並預先填入類別名稱，以便立即列出該類別的所有即時物件。省省手動複製類別名稱。

- **Copy Offset** *（不顯示用於巢狀比對）*：將屬性偏移量以十六進位格式複製到剪貼簿（例如 `0x123`）。

- **Freeze** *（不顯示用於巢狀比對，如果 AOBMaker CE 外掛無法使用則停用）*：產生一個 CE Auto Assembler 指令碼，將此屬性鎖定為擁有類別**每個即時實例**的常數值（透過 5 秒重新掃描計時器自動處理生成/銷毀）。僅支援數值基元和 bool。需要 **AOBMaker CE plugin** — 如果無法使用，工具提示會引導你安裝它（將 DLL 複製到 Cheat Engine 的 `autorun/` 資料夾）。指令碼會注入到開啟的 CE 表格中；無需進一步設定。

## 內容功能表（右鍵按一下）

- **Find functions using this field**：與內嵌「Find Funcs」按鈕相同。

## 批次尋找函式（選擇性搜尋後）

若要一次填入多列的 **Funcs** 欄，無須逐列按一下：

1. 選擇性地選取特定列（Ctrl+Click / Shift+Click）。如果未選取任何項目，則掃描所有列。

2. 按一下 **Batch Funcs** 按鈕。

3. 如果列計數超過 25，確認對話會警告每列會觸發完整遊戲範圍位元組碼掃描（各幾百毫秒），因此總時間可能相當可觀。提示：先選取較少的列以加快速度。

4. 掃描會執行，顯示進度指標（**Find Funcs: N/Total scanned...**）。隨時可透過 **Cancel Batch** 按鈕（執行時可見）取消。

5. 每列的 **Funcs** 儲存格會填入緊湊摘要。快取結果在篩選變更時保留，因此重新篩選不會重新掃描。

## 選項持久性

搜尋偏好設定會保存到 `%LOCALAPPDATA%\UE5CEDumper\ui-options.json`：

- **GameClassesOnly**：**Game classes only** 的切換狀態。
- **DeepSearch**：**Deep (structs/containers)** 的切換狀態。

這些會在應用程式重新啟動時保留，但實際的搜尋文字、篩選文字和結果不會（僅限工作階段）。

## 重複排除

結果會透過（定義類別、屬性名稱、偏移量）進行重複排除。在 `AActor` 上聲明並由數千個子類別繼承的欄位會發出一列，以 `AActor`（定義類別）為關鍵字，而不是數千個重複項。**Scope** 徽章提示有多少子類別共享此欄位。

## 深層搜尋說明

啟用 **Deep (structs/containers)** 時，搜尋也會遍歷：

- 巢狀結構成員（例如 `FCharacterStats` 結構欄位內的 `HP`）。
- 結構類型容器元素（例如 `TArray<FCharacterStats>` 中的個別項目）。
- 結構類型對應值（例如 `TMap<FName, FWeaponStats>` 的值側）。

比對結果在 **Property** 欄中顯示以點分隔的路徑（例如 `WeaponList[].Stats.Damage`）。這些列缺少單一類別絕對偏移量，因此：
- 複製偏移量和凍結按鈕為隱藏（無直接位址）。
- 使用 **finder** 來尋找擁有類別的實例，然後透過 [Live-Walker](Live-Walker-zh-TW) 或 [Value-Search](Value-Search-zh-TW) 向下鑽取以達到巢狀值。

深層搜尋比快速淺層搜尋要慢，因此預設為關閉。

## 移交至其他分頁

- **finder button** → [Instances](Instances-zh-TW) 分頁（預先填入類別名稱）。
- **Find Funcs** → PropertyXrefDialog（模式；留在此分頁）。
- **Batch Funcs** → 更新內嵌 **Funcs** 欄。

## 與有趣函式和屬性的差異

| 層面 | Properties | [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props-zh-TW) |
|--------|-----------|-----------|
| **搜尋方法** | 按名稱的字面子字串（和選擇性類型） | 評分引擎：按啟發式方法排名（類別類型、欄位旗標、名稱模式） |
| **使用案例** | 「我知道屬性名稱；它在哪裡？」 | 「向我顯示最可能的玩家統計資料、庫存、移動欄位」 |
| **結果篩選** | 僅限用戶端側子字串 | 評分驅動類別（統計資料、庫存、移動、戰鬥、工具） |
| **速度** | 快速（直接名稱比對） | 較慢（對所有類別中的所有欄位進行評分） |

---

## 相關頁面

- [Home](Home-zh-TW) — 概述和開始。
- [Instances](Instances-zh-TW) — 尋找並列出特定類別的即時物件。
- [Live-Walker](Live-Walker-zh-TW) — 即時檢查記憶體和瀏覽物件佈局。
- [Value-Search](Value-Search-zh-TW) — 按內容尋找值（數值、字串、向量掃描）。
- [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props-zh-TW) — 對可能的作弊相關函式和屬性進行評分探索。
- [Class-Struct](Class-Struct-zh-TW) — 瀏覽具有完整欄位佈局的類別定義。
- [Object-Tree](Object-Tree-zh-TW) — 瀏覽 UObject 階層。

另見 [Quick-Start](Quick-Start-zh-TW) 瞭解首次工作流程、[Proxy-Deploy](Proxy-Deploy-zh-TW) 瞭解 DLL 注入設定，以及 [main README](https://github.com/bbfox0703/UE5CEDumper#readme)。
