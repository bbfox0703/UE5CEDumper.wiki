🌐 [English](Class-Struct) · **繁體中文** · [日本語](Class-Struct-ja-JP)

# Class Struct

選定一個 **UClass**，就能看到它完整的靜態結構：每個 **UPROPERTY** 的位移、型別和大小，不需要遊戲中有這個類別的實例。可以把它當成類別定義的屬性表，就像 SDK 裡的結構宣告。

## 什麼時候用

以下情況適合開啟 **Class Struct** 分頁：
- 在 Cheat Engine 裡設定數值之前，**先了解類別的記憶體配置**。
- 拿 SDK dump 或標頭檔裡的類別定義，**對照欄位位移**。
- **確認這個類別繼承自哪個父類別**：標頭區會列出它的直接父類別。
- **從其他分頁跳過來**：在 [Object-Tree](Object-Tree-zh-TW) 點選物件、在 [Classes](Classes-zh-TW) 按 **Walk Class**；或是從 [Interesting Funcs / Props](Interesting-Funcs-and-Props-zh-TW)、[Live Funcs](Live-Funcs-zh-TW)、[Console](Console-zh-TW) 跳轉時，如果該類別沒有可以查看的實例，也會改開這裡。

## 基本流程

### 1. 選取物件，查看它的類別
在 [Object-Tree](Object-Tree-zh-TW) 面板點選任一物件，Class Struct 面板就會自動載入它的類別，不需要輸入類別名稱。（如果點的是類別這一類的物件本身，也就是 **UClass**、**UScriptStruct**、**UEnum** 或 **UFunction**，Class Struct 會直接顯示那個物件的結構。）

### 2. 查看類別標頭
上方會顯示：
- **類別名稱**（大字，藍綠色）
- **完整路徑**（灰色小字，例如 `/Script/Engine/Class`）
- **Super Class**：直接父類別
- **Properties Size**：所有實例欄位加起來的位元組大小
- **🔎 Find Class Funcs** 按鈕（選用）：找出以整個類別作為參數或回傳值的 UFunction。這是用反射資訊做的掃描，原生函式也包含在內；和下方表格裡針對單一欄位的 **Find Funcs** 不同。只有真正的參數才算數：藍圖函式如果只是在區域變數裡放著這個類別（例如轉型的結果），不會列出來。

如果類別載入失敗，面板上方會以紅字顯示原因，下面不會顯示任何類別。

### 3. 篩選欄位（選用）
在 **Filter:** 欄位輸入文字，就能依欄位名稱或型別搜尋（在 UI 端篩選，不必向 DLL 查詢）。不分大小寫；用空格分開多個關鍵字時，必須全部符合。欄位會記住曾經找到結果的關鍵字，下次輸入時提示。

輸入關鍵字時，表格會保持在原本的位置。編輯後如果列出的列沒有變，表格就不會移動；範圍縮小時，選取的列會保持選取，其中第一列也會留在畫面上。清除關鍵字時，表格會把選取的第一列移到最上面；沒有選取任何列時，原本在最上面的那一列會留在最上面。選取的列如果因為打錯字而被藏起來，改正關鍵字後就會回來。

### 4. 瀏覽屬性表
表格會列出每個實例欄位，有下列幾欄（按欄位標題可以排序）：

| 欄位 | 意義 |
|--------|---------|
| **Offset** | 欄位在實例中的位移，以十六進位顯示（例如 `0x100`） |
| **Name** | 屬性名稱（例如 `CharacterName`、`Health`） |
| **Type** | 完整的型別字串（例如 `FString`、`int32`、`TArray<FVector>`、`AActor*`） |
| **Size** | 欄位的位元組大小（例如 `float` 是 `4`） |
| **Address** | FProperty* 描述資料的記憶體位址（除錯時參考用） |
| （按鈕） | **Find Funcs** 按鈕：找出用到這個欄位的 UFunction（會開啟對話框） |

### 5. 查看欄位的交叉參照（選用）
在欄位的列上按右鍵 → **Find functions using this field**，或按該列的 **Find Funcs** 按鈕，就會開啟 **Functions using field** 對話框。它透過 Kismet bytecode 交叉參照，列出 **bytecode 裡用到這個欄位的所有 UFUNCTION**。只有藍圖（Blueprint）和指令碼函式才有 bytecode，原生（C++）函式在這裡找不到，所以引擎欄位查不到結果是正常的。想追查遊戲在哪裡讀寫某個欄位時很好用。

對話框裡的 **Game only**（預設勾選）會把掃描範圍限制在遊戲自己的類別，**Refresh** 則重新掃描一次。選取一列後，可以：按 **Copy function path** 複製函式的完整路徑；按 **🌍 Locate class** 找出該函式所屬類別的一個實例，並在 [Live-Walker](Live-Walker-zh-TW) 顯示從 GWorld 到它的路徑；或按 **⚙ Disassemble in CE**，在 CE 的反組譯視窗打開它（只適用於原生函式，而且需要 [AOBMaker](AOBMaker-Integration-zh-TW) 外掛）。

**🔎 Find Class Funcs** 開啟的是同一個對話框，只是換成類別模式（**Functions taking class**）。

## 沒有欄位的類別

類別如果**沒有任何實例欄位**，會出現一個深灰底、橘色字的提示框：
> This class has no instance fields  
> Likely a BlueprintFunctionLibrary or utility class — its content is static methods, not data. Use the Interesting Funcs tab to invoke its functions; LiveWalker has nothing to walk because there is no instance.

**BlueprintFunctionLibrary** 的子類別（例如 `GameplayLib`）本來就是這樣：裡面只有靜態函式，沒有資料。要呼叫它的函式，請用 [Interesting Funcs](Interesting-Funcs-and-Props-zh-TW) 分頁；這種類別沒有實例，[Live-Walker](Live-Walker-zh-TW) 也就沒有東西可看。

## 載入狀態

- **Loading...**（藍綠色）：DLL 正在讀取類別資料。
- **Select an object to view its class structure**（灰色）：還沒有載入任何類別。

## 切換關卡之後

切換關卡時，有些只有舊關卡用到的類別（例如它的關卡藍圖）可能會被釋放；但在 [Object-Tree](Object-Tree-zh-TW) 按下 **Reload** 之前，那裡可能還會列出這些類別。選取這樣的類別時，Class Struct 不會顯示類別，而是顯示錯誤：

`DLL error: Not a live class at 0x… -- freed (a level travel?) or never a UObject`

如果那個位址之後被別種物件佔用，錯誤訊息會改成 `DLL error: Not a class or struct at 0x… -- it holds …`。如果同一個位址載入了另一個類別，Class Struct 會重新讀取那個類別，不會顯示已釋放類別的欄位。新關卡載入的類別通常位在新的位址；請在 Object Tree 按 **Reload**，把它列出來。要重試失敗的那一列，請先選取別的列，再重新選取那一列。

## 靜態定義與即時資料

| 比較項目 | Class Struct | Live-Walker | Instances |
|--------|---------|---------|---------|
| **看到的內容** | 類別的*定義*（記憶體配置，固定的位移與型別） | 單一實例（當下實際的欄位值） | 某個類別所有存在的物件 |
| **需要實例嗎？** | 不需要，資料全部來自反射資訊 | 需要，即時讀取記憶體 | 需要，列出已經產生的物件 |
| **回答的問題** | 「這個類別長什麼樣子？」 | 「這個物件現在裝了什麼？」 | 「目前有幾個實例？」 |

## 匯出與轉到其他分頁

在 Class Struct 的屬性表中，**Find Funcs** 會開啟交叉參照對話框。這裡沒有直接匯出到 CE 的按鈕。一般的匯出方式是：
1. 在 [Live-Walker](Live-Walker-zh-TW) 開啟一個物件（在 [Value-Search](Value-Search-zh-TW) 或 [Instances](Instances-zh-TW) 點選搜尋結果，或直接貼上位址）。
2. 使用 Live Walker 的 **Copy CE XML**、**Copy CE Field**、**Export CSX**、**Export .h** 按鈕，或物件名稱旁邊的 **AA** 按鈕。

要透過實際的物件匯出某個類別，可以到 [Instances](Instances-zh-TW) 分頁找一個實例 → 在 Live Walker 開啟 → 匯出。也可以用 [Related](Related-zh-TW) 分頁找出實例。

## 相關分頁

- [Object-Tree](Object-Tree-zh-TW)：瀏覽完整的物件階層；點選任一物件，就會在這裡載入它的類別
- [Classes](Classes-zh-TW)：瀏覽所有類別；按 **Walk Class** 會在這裡開啟
- [Live-Walker](Live-Walker-zh-TW)：即時查看實例的欄位值
- [Instances](Instances-zh-TW)：找出某個類別所有已產生的物件
- [Properties](Properties-zh-TW)：在所有類別中搜尋屬性名稱
- [Interesting Funcs](Interesting-Funcs-and-Props-zh-TW)：依評分規則找出和作弊相關的函式
- [Interesting Props](Interesting-Funcs-and-Props-zh-TW)：依評分規則找出和作弊相關的屬性
- [Value-Search](Value-Search-zh-TW)：依數值找物件（例如 Health = 100）

---

**另請參閱：** [Quick-Start](Quick-Start-zh-TW) · [Home](Home-zh-TW) · [Proxy-Deploy](Proxy-Deploy-zh-TW) · [Related](Related-zh-TW)
