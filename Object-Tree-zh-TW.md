🌐 [English](Object-Tree) · **繁體中文** · [日本語](Object-Tree-ja-JP)

# Object Tree

**Object Tree** 面板（主視窗左側）會列出執行中遊戲裡所有的 UObject 與 package。可以用它瀏覽類別階層、依名稱搜尋，以及複製類別或物件的資訊。

## 顯示內容

Object Tree 會列出所有有名稱的 UObject，包括類別、package、函式、結構、列舉、實例，以及由藍圖產生的物件。每一列顯示：
- **Class**：UClass 名稱（藍字，左欄）
- **Name**：該物件本身的名稱（灰字，中欄）
- **Address**：物件的記憶體位址，以十六進位顯示（綠字，右欄）

上方的 **Objects:** 計數顯示已載入多少物件；如果只載入了一部分，也會顯示佔全部的比例。套用篩選時，計數會改成 **Filtered:**，顯示已載入的物件中有幾個符合條件。

點一下某一列，該物件的類別就會載入 **Class Struct** 分頁（畫面不會自動切換，要自己切到那個分頁查看）：實例會顯示它所屬的 UClass；類別、結構、列舉、函式這類的列則顯示它自己。

## 載入與重新載入物件

1. 按 **Reload**，把遊戲中所有物件讀進 UI，狀態列會顯示進度（「Loading... N / total」）。大型遊戲（40 萬個以上物件）可能要花一段時間。
2. 載入完成後，完整的物件清單會快取在記憶體中。之後的篩選都在這份快取上進行，不必再向遊戲查詢。
3. 載入或搜尋進行中，**Reload** 的位置會換成 **Cancel** 按鈕，按下可中止，已經讀進來的部分會保留。

**Reload** 和 **Search** 都會清空文字篩選，並把 **Class Type** 改回 **All**。

狀態列會顯示類似「Loaded 15,234 named objects (of 512,000 total, 3.0%)」的訊息。很多 UObject 本身沒有名稱，所以有名稱的物件只佔其中一小部分。

## 搜尋

1. 在上方的 **Search objects (space = AND)...** 欄位輸入類別或物件名稱。
2. 按 Enter，或按放大鏡按鈕（🔍）。
3. 搜尋由遊戲內的 DLL 直接掃描所有物件，結果會取代目前的清單，並自動選取第一筆。
4. 要回到完整的物件清單，請清空搜尋欄位後再按一次放大鏡（或按 **Reload**）。

搜尋不分大小寫，只要部分符合就算，例如輸入「Actor」就能找到「ActorComponent」、「BP_MyActor」等。用空格分開多個關鍵字時，每個都必須符合才會列出；每個關鍵字可以符合物件名稱，也可以符合類別名稱。搜尋也會套用下方的 **Instances only** 核取方塊。

搜尋結果最多 5,000 筆。符合的物件更多時，狀態列會顯示「Found N+ results (capped — narrow the search, or Reload + filter for all)」。這時可以多加一個關鍵字；或是按 **Reload**，改用文字篩選，它會涵蓋所有已載入的物件，沒有筆數上限。

輸入時，欄位會從一份固定的常用 UE 類別名稱清單提示（Character、PlayerController、AbilitySystemComponent、GameInstance、UserWidget 等）。

## 篩選

載入或搜尋之後，可以再用三層篩選縮小範圍：

### 類別類型篩選（下拉式選單）
- **All**：顯示所有類型的物件
- **Class**、**Package**、**Function**、**ScriptStruct**、**Enum**、**BlueprintGeneratedClass**、**WidgetBlueprint**、**UserDefinedStruct**、**Level**：只顯示該類型的物件

這裡比對的是完整的 ClassName（不分大小寫）。

### 文字篩選（右側欄位）
輸入一個或多個**以空格分隔的關鍵字**，依 Name、Class 或 Address 篩選。每個關鍵字都必須在同一列中找得到，也就是 AND（全部符合），不是 OR（任一符合）。

**範例：**
- `BP_`：顯示名稱或類別含有「BP_」的物件
- `BP_ char`：只顯示同時含有「BP_」和「char」的物件（例如「BP_Character_Guard」）
- `0x7ff`：顯示位址含有「0x7ff」的物件

篩選不分大小寫，停止輸入後不久，就會在已載入的快取上執行。欄位會記住這次執行期間曾經找到結果的關鍵字，下次輸入時提示。輸入時，清單會保持目前的位置：您選取的列會維持選取，並留在畫面上；清除關鍵字時，會把這一列移到最上面。清單最多顯示 5,000 列；符合的物件更多時，計數會顯示「Filtered: X matches (showing 5,000)」。

### Instances only（核取方塊）
勾選 **Instances only (hide reflection metadata)** 會隱藏型別定義這一層，也就是 UClass、UFunction、UScriptStruct、UEnum、UPackage 以及 UE4 的屬性描述物件，只留下遊戲中實際存在的實例。它作用在所有已載入的物件上，不只是畫面上看得到的那幾列，上方的 **Search** 也會套用。

## 右鍵選單

在選取的列上按右鍵，可以使用：
- **Copy Type**：把物件的類別名稱複製到剪貼簿
- **Copy Name**：把物件名稱複製到剪貼簿
- **Copy Address**：把位址複製到剪貼簿，格式依工具列 **Address:** 的設定（十六進位、加上 0x 的十六進位，或 Module+Offset）
- **Show in CE hex view (AOBMaker)**：在 Cheat Engine 的十六進位檢視中顯示這個物件。需要 Cheat Engine 載入 AOBMaker 外掛程式，沒有外掛程式時這個項目會禁用；詳見 [AOBMaker Integration](AOBMaker-Integration-zh-TW)
- **Find Instances (Type)**：切到 **Instances** 分頁，搜尋這個物件所屬類別的所有實例
- **Find Instances (Type + Name)**：同上，但再加上這個物件的名稱作為條件
- **Open in Live Walker**：在 **Live Walker** 分頁開啟這個物件本身，查看它目前的欄位值
- **Show Related Objects**：在 **Related** 分頁開啟這個物件（它的類別、outer、元件、ASC / AttributeSet 等）
- **Locate in GWorld** / **Locate in GameEngine**：切到 **Live Walker**，找出從 GWorld（或 GameEngine）到這個物件最短的指標鏈。適合用在實例上；類別的列通常找不到路徑。

## 收合面板

按 Object Tree 標題列右上角的收合按鈕（◀），可以隱藏左側面板，讓右側的分頁（Class Struct、Live Walker、Instances 等）使用整個視窗寬度。收合後最左邊會留下一條窄邊（▶），按下即可展開還原。Object Tree 會記住收合的狀態：下次啟動 UE5DumpUI 時，它仍然是收合的，直到您按 ▶ 為止。

## 使用技巧

- **找出某個類別的所有實例**：載入或搜尋後，在該列按右鍵 → **Find Instances (Type)**。UI 會開啟 **Instances** 分頁並自動搜尋。
- **查看物件的結構**：在清單中點一下物件，再切到 **Class Struct** 分頁，就能看到它所屬類別的所有屬性和位移。
- **依位址找物件**：在文字篩選輸入部分的十六進位位址（例如 `0x7ff`），就能在清單中找到它；也可以在 **Live Walker** 分頁的位址欄直接跳過去。
- **在大量物件中快速縮小範圍**：在文字篩選輸入以空格分隔的關鍵字（例如 `BP_`、`Enemy`、`Pawn`），不必重新掃描遊戲就能找到目標。勾選 **Instances only**，還能排除名稱相近的類別與函式定義。

---

想依類別搜尋、找出遊戲世界中實際存在的物件，請見 [Instances](Instances-zh-TW) 分頁。
