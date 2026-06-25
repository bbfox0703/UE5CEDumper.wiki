🌐 [English](Classes) · **繁體中文** · [日本語](Classes-ja-JP)

# Classes

使用此分頁載入並瀏覽遊戲中的所有 UClass 定義。尋找類別的實例、檢查其結構，或探索哪些 UFunctions 將其視為參數或傳回值。

此分頁與其相鄰的分頁不同：**[Object-Tree](Object-Tree-zh-TW)** 以樹狀方式瀏覽遊戲中的所有命名物件（實例、套件、類別等）；**[Class-Struct](Class-Struct-zh-TW)** 顯示一個類別的完整屬性配置和偏移量；**Classes** 是一個平坦的精選類別列表瀏覽器，提供各個類別的跳躍選項。

## 1. 載入類別

按一下頂部的 **Load** 查詢遊戲進程並填入類別列表。狀態列會顯示結果計數、掃描的總物件數，以及遊戲中的 UClasses 總數。

## 2. 篩選列表

載入後，使用以下任何篩選條件組合來精化結果：

- **Game classes only** – 核取方塊（左上角）。預設啟用。啟用時，引擎類別（來自 `/Script/Engine` 等）會被排除；關閉時可查看完整引擎 API。
- **Filter by name...** – 文字方塊（第 2 行）。針對類別名稱、父類別或完整類別路徑進行子字串比對。不區分大小寫。
- **Super:** – 自動完成（第 2 行）。按父類別的確切名稱篩選。載入後會出現建議。
- **Package:** – 自動完成（第 2 行）。按套件前綴（路徑的前 2 個片段，例如 `/Game`、`/Script/Engine`）篩選。載入後會出現建議。

按一下 **Clear** 一次重設所有篩選條件。

## 3. 瀏覽結果並執行操作

結果按 **Score** 排序（DLL 掃描中的相關性啟發式，最高優先），然後按類別名稱按字母順序排序。點擊任何欄標頭進行排序；再點擊一次反向排序。

| 欄位 | 含義 |
|--------|---------|
| **Score** | DLL 掃描中的啟發式相關性排名；值越高 = 越可能有趣。可排序。 |
| **Class** | UClass 名稱（例如 `Actor`、`BP_Enemy_C`）。 |
| **Super** | 父類別/超級類別名稱（例如 `Actor`、`Character`）。 |
| **Package** | UE 套件前綴：`/Game`、`/Script/Engine` 等。 |
| **Path** | 完整 UObject 路徑（例如 `/Script/Engine/Actor`）。 |
| **Props** | 屬性計數：類別定義的 FProperty 成員數。 |
| **Size** | 屬性區塊的十六進制大小（不是完整實例大小）。可按十六進制值排序。 |
| **Funcs** | 交叉參考摘要（如果已執行批次 Find Func）：例如 "3 · SetHealth, Jump, …"。掃描前為空。 |
| **(actions)** | 每行三個按鈕（見下文）。 |

## 4. 個別列操作

每個結果列都有三個按鈕：

| 按鈕 | 操作 | 目標 |
|--------|--------|-------------|
| **inst** | 尋找遊戲世界中此類別的所有實時實例。 | [Instances](Instances-zh-TW) 分頁，預先篩選。 |
| **Walk Class** | 打開類別的完整結構：屬性、其偏移量、類型和旗標。 | [Class-Struct](Class-Struct-zh-TW) 分頁。 |
| **Find Func** | 掃描遊戲以找出所有將此類別視為參數或傳回值的 UFunctions。使用完整的全遊戲反射（不是每個欄位的位元組碼交叉參考）。結果出現在 **Funcs** 欄中。 | 結果顯示在 **Funcs** 欄中；在類別模式下打開 PropertyXrefDialog。 |

## 5. 批次 Find Func

**⤋ Find Func** 按鈕（右上角，載入後可見）在所有篩選結果上執行 "Find Func"，或者，如果先選擇列，則只在選定的列上執行。每次掃描都是全遊戲範圍的完整反射掃描，因此可能需要時間。如果選擇超過 25 個類別，您將看到確認提示。

結果已快取：如果類別的 **Funcs** 欄已顯示結果，在批次過程中將跳過此類別。

按一下 **✕ Cancel**（批次期間出現）停止進行中的掃描。

## 6. 提示與注意事項

- **Score 反映 DLL 的啟發式，而非篩選**。如果篩選至子集然後按 Score 排序，結果會在該子集內重新排序。
- **Package 篩選使用前綴比對**。輸入 `/Game` 以比對 `/Game`、`/Game/Maps/Level1` 等；它不會比對 `/MyGame`（無前導斜線）。
- **Find Func 很慢**。單一 "Find Func" 掃描是對整個遊戲 UObject 和 UFunction 樹的反射掃描，由類別參數化。僅在縮小篩選範圍後或選擇較少列時，才使用 **⤋ Find Func**。
- **Instances 按鈕跳轉至 [Instances](Instances-zh-TW) 分頁**。它不會內嵌顯示；您需要導航至 Instances 面板查看實時物件。
- **Super 和 Package 篩選使用確切/前綴比對**（不是子字串）。相比之下，name 篩選基於三個欄位（類別、超級類別、路徑）進行子字串比對。

## 相關

- **[Object-Tree](Object-Tree-zh-TW)** — 以樹狀方式瀏覽遊戲中的所有命名物件。
- **[Instances](Instances-zh-TW)** — 尋找並列出類別的實時物件實例。
- **[Class-Struct](Class-Struct-zh-TW)** — 檢視一個類別的完整屬性配置和偏移量。
- **[Live-Walker](Live-Walker-zh-TW)** — 在給定位址檢查記憶體中的物件欄位。
- **[Interesting-Funcs-and-Props](Interesting-Funcs-and-Props-zh-TW)** — 交叉參考函式和屬性，其參考類別/欄位。
- **[Properties](Properties-zh-TW)** — 搜尋並檢查各類別中的個別屬性。
