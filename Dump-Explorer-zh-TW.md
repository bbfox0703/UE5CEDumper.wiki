🌐 [English](Dump-Explorer) · **繁體中文** · [日本語](Dump-Explorer-ja-JP)

# Dump Explorer

**Dump Explorer** 分頁是「Dump All」匯出檔的**離線瀏覽器**。載入 `.jsonl` 檔後，只要一個關鍵字欄位，就能搜尋檔案裡所有的**類別**、**結構**、**列舉**、**屬性**、**函式**和**列舉成員**，不需要連上遊戲。如果*有*連上遊戲，它還會標出哪些型別**存在於目前的遊戲中**，並讓您直接跳過去。**Compare…** 則可以把同一款遊戲的兩份 dump 檔，比對成一份 HTML 報告，列出兩者之間有哪些變更。

載入、搜尋和比對 dump 檔都只在 UI 裡進行，完全不經過 DLL 或具名管道（named pipe），所以就算這台電腦沒有執行遊戲，也能瀏覽 dump 檔。只有下面說明的即時比對會和連線中的遊戲溝通。

## 產生 dump 檔

**Export ▸ Dump All Metadata (.jsonl)**（工具列上的 **Export** 選單，連上遊戲時才會出現）會把遊戲的型別描述資料寫成一個 JSON Lines 檔：

- 目前已載入的每個類別，以及它的屬性和函式（每個函式都附上參數和傳回值）。
- 每個結構，以及它的屬性。
- 每個列舉，以及它的列舉值。

匯出期間，狀態列會顯示進度，大約每秒更新兩次。匯出完成後，狀態列會寫出檔名，以及寫入的類別、結構和列舉數量；這時本分頁的 **⤓ Last export** 就能直接載入這個檔案。

同一個選單裡的 **Dump All also writes the object index** 是一個可勾選的項目（設定會保留到下次開啟程式）。勾選後，Dump All 會在 dump 檔旁邊再寫一個檔案 `<name>.objects.jsonl`，列出每個已載入的物件（package、型別和實例），以及它的 GObjects 索引、位址、類別、outer 和路徑。這些位址只在這一次遊戲執行期間有效。寫入之前，Dump All 會先顯示估計的物件數量、檔案大小和所需時間，並詢問要選 **Write both** 還是 **Class dump only**。Dump Explorer 瀏覽的是類別 dump 檔，不是物件索引檔。

## dump 檔裡有什麼（這些列代表什麼）

「Dump All」匯出的是遊戲的**型別描述資料**（metadata），也就是每個類別（`UClass`）、結構和列舉的靜態定義：屬性（含位移與型別）、函式和它的參數、列舉值。所以這裡的每一列都是**型別定義，不是遊戲中實際存在的實例**：

> ⓘ Rows are type definitions (classes, structs, enums: metadata), not live instances — a type isn't part of the GWorld/GameEngine object graph, so there's no Locate here. 🡒 Jump opens the owning class, struct or enum; 🔍 Instances (classes only) finds a live instance you can then Locate via [Related](Related-zh-TW).
>
> （這些列是型別定義，也就是類別、結構和列舉的描述資料，不是實例。型別不在 GWorld / GameEngine 的物件關係裡，所以這裡沒有 Locate。**🡒 Jump** 會開啟所屬的類別、結構或列舉；**🔍 Instances**（只適用於類別）可以找到一個實例，再到 [Related](Related-zh-TW) 用 Locate 定位。）

dump 檔只包含匯出當下已載入的型別。藍圖型別要等它的資源載入後才會存在，所以在標題畫面匯出的 dump 會缺少大部分藍圖型別。請先進入關卡再匯出。

## 載入 dump 檔

| 按鈕 | 作用 |
|--------|--------|
| **📂 Load .jsonl** | 開啟「Dump All」的 `.jsonl` 檔（由 **Export ▸ Dump All Metadata (.jsonl)** 產生），把所有類別、結構、列舉、屬性和函式放進同一份可搜尋的清單，不需要連上遊戲。 |
| **⤓ Last export** | 直接載入這次執行期間最近一次 **Export ▸ Dump All Metadata (.jsonl)** 的結果，不會跳出選檔視窗。還沒匯出過時無法使用。 |
| **🔄 Re-check live** | 掃描連線中遊戲目前存在的類別、結構和列舉，重新把結果分成「在目前遊戲中」和「不在」兩組。需要已連線、而且已完成掃描的遊戲。 |
| **Compare…** | 把載入的 dump 檔和同一款遊戲的另一份 Dump All 檔比對，並寫出 HTML 報告（見〈[比對兩份 dump 檔](#比對兩份-dump-檔)〉）。載入 dump 檔之後才能使用。 |
| **Cancel** | 停止正在進行的載入、重新比對或 dump 檔比對。 |

載入後，按鈕旁邊會顯示這個 dump 的 UE 版本、遊戲模組、數量（「N classes · N structs · N enums · N props · N funcs」；檔案裡有結構和列舉時才會列出這兩項）以及匯出時間。如果匯出時沒能完整讀取列舉，數量後面會加上一段 ⚠ 說明。如果已經連上遊戲，載入完成後會自動執行即時比對。

如果在這裡開啟的是物件索引檔（`….objects.jsonl`），清單不會出現任何列，狀態列會寫出應該改開旁邊的哪一個類別 dump 檔。

## 搜尋

- **關鍵字欄位**：一次搜尋**類別、結構、列舉、屬性、函式、參數的名稱**。多個關鍵字之間是 **AND**（空格 = AND）：輸入 `player health`，只會留下同時符合這兩個字的列。欄位會記住曾經找到結果的關鍵字，下次輸入時提示。修改關鍵字時，清單會保持原本的位置：選取的列如果仍然符合，就會維持選取，並留在畫面上。
- **分類選單**：只顯示某一種（**Classes** / **Properties** / **Functions** / **Structs** / **Enums** / **Enumerators**），或選 **All** 全部顯示。

每一組最多列出 2,000 列；符合的更多時，標題會顯示「showing 2,000 of N」，請再加一個關鍵字縮小範圍。

## 結果：在遊戲中 / 不在遊戲中

結果分成兩組，方便看出哪些東西現在真的找得到：

### ✅ In current game（在目前遊戲中）

這個項目所屬的型別（類別、結構或列舉），在連線中的遊戲裡對應到一個**實際存在的物件**。比對用的是型別的種類和**短名稱**（即時物件清單提供的 FName，不是原始位址），所以**遊戲重啟後仍然有效**：重啟後重新連線，同樣的列還是會歸在「在遊戲中」。因為只比對短名稱，不同 package 裡同名、同種類的型別可能會撞在一起，這時以最後掃描到的為準。

| 欄位 | |
|--------|--|
| **Kind** | Class / Prop / Func / Struct / Enum / Enumerator |
| **Name** | 項目名稱 |
| **Owner** | 宣告它的類別、結構或列舉（型別本身那一列是空的） |
| **Type / signature** | 屬性的型別；函式的傳回型別和引數（`out` 表示輸出參數）；類別或結構的父型別（`: Parent`）；列舉的成員數量；列舉成員的值 |
| **Offset** | 屬性的位移 |
| **Path** | 所屬型別的完整物件路徑 |

每一列的按鈕：
- **🡒 Jump**：在 [Live Walker](Live-Walker-zh-TW) 開啟所屬類別、結構或列舉在遊戲中的物件。
- **🔍 Instances**：只適用於類別。在 [Instances](Instances-zh-TW) 分頁找出所屬類別的實例。要用 **Related ▸ Locate in GWorld / GameEngine** 就得先經過這一步，因為它們只能用在*實例*上，不能用在型別定義上。在結構或列舉的列上按這個按鈕，會顯示「🔍 Instances is for classes: a struct or an enum has no instances of its own.」。
- **copy path**：把所屬型別的物件路徑複製到剪貼簿。

### ⚠ Not in current game（不在目前遊戲中）

這個型別目前不存在於遊戲中：可能是別次執行時匯出的 dump，或是這個型別還沒被載入。這些列只能當作**唯讀的參考資料**（欄位相同），而且只有 **copy path** 可以用（沒有實際的物件可以跳過去）。

還沒做過即時比對之前，兩組的標題會是 **「✅ In current game — (run Re-check live)」** 和 **「⚠ Not checked yet」**：沒有比對過，所有列都會先放在第二組，直到您對連線中的遊戲重新比對。

### 即時比對會拒絕不同的遊戲

比對是依名稱，而每個 UE 遊戲都有 `Actor`、`Pawn`、`PlayerController` 這些類別，所以即時比對會先確認 dump 和連線中的遊戲是不是同一款。如果是不同的遊戲，就直接拒絕：「Live match refused: this dump is from X, but the connected game is Y.」。如果是同一款遊戲但版本不同（或無法確認版本），仍會照常比對，但狀態列開頭會先出現警告，例如「Different build of the same game — offsets may have moved.」（同一款遊戲的不同版本，位移可能已經變了）。比對完成後，狀態列會顯示「Live match: N class(es) in the current game (M of T rows matched).」。

## 比對兩份 dump 檔

**Compare…** 會把載入的 dump 檔和同一款遊戲的另一份 Dump All 檔比對，並寫出一份 **HTML 報告**，列出有哪些變更：新增或移除的類別、結構和列舉，位置移動或型別改變的欄位，函式簽章，以及列舉值。每一項變更都列在所屬型別底下。比對不需要連上遊戲。

1. 載入兩份 dump 檔中的其中一份。
2. 按 **Compare…**，選擇另一份 `.jsonl`。
3. 選擇報告的儲存位置。建議的檔名是 `<較舊的 dump> to <較新的 dump>.html`。

不論載入的是哪一份，匯出時間較早的那一份都會當作舊版本；如果兩份的匯出時間相同或沒有記錄，載入的那一份就當作新版本。報告寫好後，會用 Windows 開啟 `.html` 檔的預設程式（通常是瀏覽器）開啟；狀態列會寫出報告的檔名，以及有變更的類別、結構和列舉數量（如果其中一份檔案沒有某一種型別，那一種會顯示「not compared」）。

**Compare…** 旁邊的箭頭裡有兩個選項，兩個設定都會保留到下次開啟程式：

- **Include engine types**：連引擎本身的模組（`/Script/Engine`、`/Script/CoreUObject` 等）也一起比對。不勾選時，只比對遊戲自己的型別，也就是遊戲的藍圖和 C++ 模組。引擎的型別在遊戲更新之間很少改變，一起列出只會把真正的變更淹沒。
- **Breaking changes only**：只列出會讓原本能用的 cheat table 失效的變更：位置移動或型別改變的欄位、改變的函式簽章、改變的列舉值，以及大小改變的結構。新增和移除的項目不會列出。

如果兩份 dump 來自不同的遊戲，報告還是會寫出來，但報告裡會註明這一點，狀態列也會警告報告的內容大多沒有意義。報告也會列出哪些部分無法比對，以及原因（匯出時沒有寫入結構或列舉的 dump、中途被截斷的檔案、無法解析的行）。如果選的是物件索引檔，或不是 Dump All 匯出的檔案，比對會被拒絕，並顯示說明問題的訊息。

## 常見用法

1. 在遊戲進入關卡後執行一次 **Export ▸ Dump All Metadata (.jsonl)**（或直接開別人提供的 dump 檔）。
2. 之後隨時在這裡開啟它（離線也可以），用關鍵字搜尋您想找的欄位或函式（例如 `MaxHP`）。
3. 重新連上遊戲後按 **🔄 Re-check live**；找到在遊戲中的項目後，按 **🔍 Instances** → 選一個實例 → 用 **Related ▸ Locate**，就能在遊戲世界中找到它。
4. 遊戲更新後，再匯出一份新的 dump，用 **Compare…** 和舊的那份比對，就能看出哪些欄位的位置變了。

## 相關頁面

- [Live Walker](Live-Walker-zh-TW)：**🡒 Jump** 會跳到這裡（遊戲中的型別物件）。
- [Instances](Instances-zh-TW)：**🔍 Instances** 會跳到這裡，是通往 Locate 的橋梁。
- [Related](Related-zh-TW)：**Locate in GWorld / GameEngine** 用在您找到的實例上，而不是這些型別定義上。
- [Classes](Classes-zh-TW)：連線中遊戲的類別清單（本分頁則是讀取 dump 檔的*離線*版本）。
