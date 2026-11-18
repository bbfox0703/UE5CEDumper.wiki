🌐 [English](Classes) · **繁體中文** · [日本語](Classes-ja-JP)

# Classes

這個分頁會載入遊戲中所有的 UClass 定義，讓您逐一瀏覽。可以從這裡找出某個類別的實例、查看它的結構，或找出哪些 UFunction 以它作為參數或回傳值。

它和旁邊幾個分頁的用途不同：**[Object-Tree](Object-Tree-zh-TW)** 以樹狀方式瀏覽所有有名稱的物件（實例、package、類別等）；**[Class-Struct](Class-Struct-zh-TW)** 顯示單一類別完整的屬性配置與位移；**Classes** 則是一份平面的類別清單，每個類別都有可以直接跳到其他分頁的按鈕。

## 1. 載入類別

按上方的 **Load**，向遊戲查詢並填入類別清單。狀態列會顯示類似「4,210 classes shown of 4,210 total (scanned 512,000 objects)」的訊息。

清單只列出類別物件，包括原生類別和由藍圖產生的類別。類別型別本身的預設物件（`Default__Class`、`Default__BlueprintGeneratedClass` 等）不是類別，不會列出，所以數量就是真正的類別數。

- **Game classes only**：**Load** 旁邊的核取方塊，預設勾選。勾選時會排除引擎的類別（`/Script/Engine`、`/Script/CoreUObject`、`/Script/UMG`、`/Script/GameplayAbilities` 這類 package）；取消勾選就能看到引擎完整的 API。這個條件是遊戲端建立清單時套用的，所以改完要再按一次 **Load**。
- **Max**：最多傳回幾列類別（100～50,000，預設 5,000）。遊戲仍會把所有類別數完，所以「of N total」一定是真正的總數。清單如果因為上限而中斷，狀態列結尾會出現「⚠ STOPPED at the 5,000-row cap — filter to narrow, or raise Max above 5,000」。這時請調高 **Max**，再按一次 **Load**，就能看到其餘的類別。

## 2. 篩選清單

載入後，可以任意組合下列條件來縮小結果（都不分大小寫）：

- **Super:**：有自動完成的欄位。依父類別名稱篩選，必須完全相同。載入後會出現建議清單。
- **Package:**：有自動完成的欄位。依 package 開頭篩選（路徑的前兩段，例如 `/Game`、`/Script/Engine`）。載入後會出現建議清單。
- **Filter by name...**：文字方塊。比對類別名稱、父類別或完整的類別路徑。用空格分開多個關鍵字時，必須全部符合。方塊會記住曾經找到結果的關鍵字，下次輸入時提示。

**Super:** 和 **Package:** 的建議清單，是從已載入的列整理出來的。如果這次載入因為 **Max** 上限而中斷，篩選列下方會出現一行橘黃色的說明：只出現在上限之後的值不會列入建議，但仍然可以自己輸入。

按 **Clear** 可以一次清除所有篩選條件。

篩選時，表格會保持目前的位置：您選取的列會維持選取，並留在畫面上；清除名稱篩選時，會把選取的第一列移到最上面。

## 3. 瀏覽結果並操作

結果依 **Score**（DLL 掃描時算出的相關性分數，由高到低）排序，同分再依類別名稱的字母順序排列。按欄位標題可以排序，再按一次會反向排列（**Funcs** 欄和按鈕欄除外）。

| 欄位 | 意義 |
|--------|---------|
| **Score** | DLL 掃描時依經驗規則算出的相關性分數，越高越可能是值得看的類別。計算方式是把類別裡各欄位的型別分數加總；父類別是遊戲玩法相關的類別（例如 Character、Pawn、Controller、GameState）或屬性區塊較大時會加分；完全沒有屬性的類別會扣分。 |
| **Class** | UClass 名稱（例如 `Actor`、`BP_Enemy_C`）。 |
| **Super** | 父類別名稱（例如 `Actor`、`Character`）。 |
| **Package** | UE 的 package 開頭：`/Game`、`/Script/Engine` 等。 |
| **Path** | 完整的 UObject 路徑（例如 `/Script/Engine/Actor`）。 |
| **Props** | 屬性數量：這個類別定義了幾個 FProperty 成員。 |
| **Size** | 屬性區塊的大小，以十六進位顯示（不是整個實例的大小）。排序時依數值大小。 |
| **Funcs** | 由批次的 **⤋ Find Func** 按鈕填入，例如「3 · SetHealth, Jump, …」。還沒掃描時是空白。 |
| **（按鈕）** | 每一列有三個按鈕（見下方）。 |

## 4. 每一列的按鈕

每一列結果都有三個按鈕：

| 按鈕 | 作用 | 結果出現在 |
|--------|--------|-------------|
| **inst** | 搜尋這個類別的物件。Instances 分頁是把類別名稱當成文字比對，所以除非在那裡勾選 **Exact match**，名稱中含有這個類別名稱的其他類別也會列出。結果會刻意包含這個類別的範本：它的預設物件（`Default__…`）以及這個物件的子物件。 | [Instances](Instances-zh-TW) 分頁，並自動執行搜尋。 |
| **Walk Class** | 開啟這個類別的完整結構：它的屬性，以及每個屬性的位移、型別和大小。這裡顯示的是類別本身，不是它的某個物件。 | [Class-Struct](Class-Struct-zh-TW) 分頁。 |
| **Find Func** | 掃描整個遊戲，找出所有以這個類別作為參數或回傳值的 UFunction。它用的是整個遊戲的反射資訊，所以原生（C++）函式也找得到；逐一欄位的 bytecode 交叉參照則找不到原生函式。只會比對函式真正的參數和回傳值；藍圖函式的區域變數不算在內。 | 開啟 **Functions taking class: …** 對話框，列出找到的函式。（這個按鈕不會填入 **Funcs** 欄；批次按鈕才會。） |

## 5. 批次 Find Func

篩選列最後面的 **⤋ Find Func** 按鈕，會對所有篩選後的結果執行「Find Func」；如果先選取了幾列，就只處理選取的列（用 Ctrl 或 Shift 點選可以選多列）。每次掃描都要把整個遊戲的反射資訊掃過一遍，所以可能要花一段時間。要掃描的類別超過 25 個時，會先跳出確認對話框。進度和最後的統計（「Find Func done: N/M taken by a function」）會顯示在狀態列。

結果會被快取：某個類別的 **Funcs** 欄已經有結果時，批次執行會略過它。有兩種標記要特別注意：
- 數字後面有 **⚠ partial**：這個類別的掃描時間用完了，所以那裡的 `0` 代表「還沒找到」，不是「沒有」。重新執行批次時，這些列會再掃一次。
- **N+**：這個類別的結果達到上限，只收集了前 N 個函式，實際上可能更多。

批次執行時會出現 **✕ Cancel** 按鈕，按下可以停止正在進行的掃描。

## 6. 小技巧與注意事項

- **Score 是 DLL 的經驗規則分數，和篩選無關**。先篩選出一部分再依 Score 排序，只會在這部分結果中重新排序。
- **Package 篩選比對的是開頭**。輸入 `/Game` 可以符合 `/Game`、`/Game/Maps/Level1` 等，但不會符合 `/MyGame`（開頭不是 `/Game`）。
- **Find Func 很慢**。每次「Find Func」都要依指定的類別，把整個遊戲的 UObject 和 UFunction 掃過一遍。請先縮小篩選範圍或少選幾列，再用 **⤋ Find Func**。
- **inst 按鈕會跳到 [Instances](Instances-zh-TW) 分頁**。結果不會直接顯示在這裡，要到 Instances 分頁查看這些物件。那裡也會列出範本；其他分頁中用來開啟某個類別的物件的按鈕，則會挑選存在中的物件（見 [Instances](Instances-zh-TW)）。
- **Super 和 Package 篩選分別是完全相同與開頭相同**，不是部分符合。名稱篩選則是在三個欄位（類別、父類別、路徑）中做部分符合。
- **達到上限的清單只是一部分樣本**。**Max** 用完時，列出的是遊戲依序走訪到的前幾個類別，不是分數最高的幾個。在斷定某個類別不存在之前，請先調高 **Max**。

## 相關頁面

- **[Object-Tree](Object-Tree-zh-TW)**：以樹狀方式瀏覽遊戲中所有有名稱的物件。
- **[Instances](Instances-zh-TW)**：找出並列出某個類別實際存在的實例。
- **[Class-Struct](Class-Struct-zh-TW)**：查看單一類別完整的屬性配置與位移。
- **[Live-Walker](Live-Walker-zh-TW)**：查看某個位址上物件在記憶體中的欄位。
- **[Interesting-Funcs-and-Props](Interesting-Funcs-and-Props-zh-TW)**：交叉參照會用到某些類別或欄位的函式與屬性。
- **[Properties](Properties-zh-TW)**：跨類別搜尋並查看個別屬性。
