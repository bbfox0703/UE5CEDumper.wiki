🌐 [English](Dump-Explorer) · **繁體中文** · [日本語](Dump-Explorer-ja-JP)

# Dump Explorer

**Dump Explorer** 分頁是「Dump All」匯出檔的**離線瀏覽器**。載入 `.jsonl` 檔後，只要一個關鍵字欄位，就能搜尋檔案裡所有的**類別**、**屬性**和**函式**，不需要連上遊戲。如果*有*連上遊戲，它還會標出哪些定義**存在於目前的遊戲中**，並讓您直接跳過去。

載入和搜尋都只在 UI 裡進行，完全不經過 DLL 或具名管道（named pipe），所以就算這台電腦沒有執行遊戲，也能瀏覽 dump 檔。只有下面說明的即時比對會和連線中的遊戲溝通。

## dump 檔裡有什麼（這些列代表什麼）

「Dump All」匯出的是遊戲的**類別描述資料**（metadata），也就是每個 `UClass` 的靜態結構、它的屬性（含位移與型別）以及函式。所以這裡的每一列都是**類別定義，不是遊戲中實際存在的實例**：

> ⓘ Rows are class definitions (metadata), not live instances — a class isn't part of the GWorld/GameEngine object graph, so there's no *Locate* here. **🡒 Jump** opens the class; **🔍 Instances** finds a live instance you can then *Locate* via [Related](Related-zh-TW).
>
> （這些列是類別定義，不是實例。類別不在 GWorld / GameEngine 的物件關係裡，所以這裡沒有 *Locate*。**🡒 Jump** 會開啟類別；**🔍 Instances** 可以找到一個實例，再到 [Related](Related-zh-TW) 用 *Locate* 定位。）

dump 檔只包含匯出當下已載入的類別。藍圖型別要等它的資源載入後才會存在，所以在標題畫面匯出的 dump 會缺少大部分藍圖類別。請先進入關卡再匯出。

## 載入 dump 檔

| 按鈕 | 作用 |
|--------|--------|
| **📂 Load .jsonl** | 開啟「Dump All」的 `.jsonl` 檔（由 **Export ▸ Dump All Metadata (.jsonl)** 產生），把所有類別、屬性和函式放進同一份可搜尋的清單，不需要連上遊戲。 |
| **⤓ Last export** | 直接載入這次執行期間最近一次 **Export ▸ Dump All Metadata (.jsonl)** 的結果，不會跳出選檔視窗。還沒匯出過時無法使用。 |
| **🔄 Re-check live** | 掃描連線中遊戲目前存在的類別，重新把結果分成「在目前遊戲中」和「不在」兩組。需要已連線、而且已完成掃描的遊戲。 |
| **Cancel** | 停止正在進行的載入或重新比對。 |

載入後，按鈕旁邊會顯示這個 dump 的 UE 版本、遊戲模組、數量（「N classes · N props · N funcs」）以及匯出時間。如果已經連上遊戲，載入完成後會自動進行即時比對。

## 搜尋

- **關鍵字欄位**：一次搜尋**類別、屬性、函式的名稱**。多個關鍵字之間是 **AND**（空格 = AND）：輸入 `player health`，只會留下同時符合這兩個字的列。欄位會記住曾經找到結果的關鍵字，下次輸入時提示。
- **類別選單**：只顯示某一種（**Classes** / **Properties** / **Functions**），或選 **All** 全部顯示。

每一組最多列出 2,000 列；符合的更多時，標題會顯示「showing 2,000 of N」，請再加一個關鍵字縮小範圍。

## 結果：在遊戲中 / 不在遊戲中

結果分成兩組，方便看出哪些東西現在真的找得到：

### ✅ In current game（在目前遊戲中）

擁有這個項目的類別，在連線中的遊戲裡對應到一個**實際存在的物件**。比對用的是類別的**短名稱**（即時物件清單提供的 FName，不是原始位址），所以**遊戲重啟後仍然有效**：重啟後重新連線，同樣的列還是會歸在「在遊戲中」。因為只比對短名稱，不同 package 裡同名的類別可能會撞在一起，這時以最後掃描到的為準。每一列可以操作：

| 欄位 | |
|--------|--|
| **Kind** | class / property / function |
| **Name** | 項目名稱 |
| **Owner class** | 宣告它的類別 |
| **Type / signature** | 屬性的型別，或函式的簽章 |
| **Offset** | 屬性的位移 |
| **Class path** | 所屬類別的完整物件路徑 |

每一列的按鈕：
- **🡒 Jump**：在 [Live Walker](Live-Walker-zh-TW) 開啟所屬類別在遊戲中的物件。
- **🔍 Instances**：在 [Instances](Instances-zh-TW) 分頁找出所屬類別的實例。要用 **Related ▸ Locate in GWorld / GameEngine** 就得先經過這一步，因為它們只能用在*實例*上，不能用在類別定義上。
- **copy path**：把類別的物件路徑複製到剪貼簿。

### ⚠ Not in current game（不在目前遊戲中）

這個類別目前不存在於遊戲中：可能是別次執行時匯出的 dump，或是這個類別還沒被載入。這些列只能當作**唯讀的參考資料**（欄位相同），而且只有 **copy path** 可以用（沒有實際的物件可以跳過去）。

還沒做過即時比對之前，兩組的標題會是 **「✅ In current game — (run Re-check live)」** 和 **「⚠ Not checked yet」**：沒有比對過，所有列都會先放在第二組，直到您對連線中的遊戲重新比對。

### 即時比對會拒絕不同的遊戲

比對是依類別名稱，而每個 UE 遊戲都有 `Actor`、`Pawn`、`PlayerController` 這些類別，所以即時比對會先確認 dump 和連線中的遊戲是不是同一款。如果是不同的遊戲，就直接拒絕：「Live match refused: this dump is from X, but the connected game is Y.」。如果是同一款遊戲但版本不同（或無法確認版本），仍會進行比對，但狀態列開頭會先出現警告，例如「Different build of the same game — offsets may have moved.」（同一款遊戲的不同版本，位移可能已經變了）。比對完成後，狀態列會顯示「Live match: N class(es) in the current game (M of T rows matched).」。

## 常見用法

1. 在遊戲進入關卡後執行一次 **Export ▸ Dump All Metadata (.jsonl)**（或直接開別人提供的 dump 檔）。
2. 之後隨時在這裡開啟它（離線也可以），用關鍵字搜尋您想找的欄位或函式（例如 `MaxHP`）。
3. 重新連上遊戲後按 **🔄 Re-check live**；找到在遊戲中的項目後，按 **🔍 Instances** → 選一個實例 → 用 **Related ▸ Locate**，就能在遊戲世界中找到它。

## 相關頁面

- [Live Walker](Live-Walker-zh-TW)：**🡒 Jump** 會跳到這裡（遊戲中的類別物件）。
- [Instances](Instances-zh-TW)：**🔍 Instances** 會跳到這裡，是通往 Locate 的橋梁。
- [Related](Related-zh-TW)：**Locate in GWorld / GameEngine** 用在您找到的實例上，而不是這些類別定義上。
- [Classes](Classes-zh-TW)：連線中遊戲的類別清單（本分頁則是讀取 dump 檔的*離線*版本）。
