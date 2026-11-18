🌐 [English](Properties) · **繁體中文** · [日本語](Properties-ja-JP)

# Properties（Property Search）

## 概述

**Properties** 分頁可以依名稱，在所有已載入的 UClass 中搜尋特定的 UPROPERTY 欄位。如果您知道某個屬性大概叫「Health」、「Gold」或「Ammo」，卻不知道它在哪個類別裡，就可以用這個分頁。[Interesting-Funcs-and-Props](Interesting-Funcs-and-Props-zh-TW) 那兩個分頁會替結果打分數排名；這裡則不打分數，只依名稱做部分符合的比對，也可以再加上型別篩選。

## 基本操作

1. 在 **Property name** 欄位**輸入屬性名稱**（例如「Health」、「Mana」、「Gold」）。比對方式是部分符合，不分大小寫。

2. （選用）在 **Type filter** 欄位**限定型別**。輸入型別名稱的開頭幾個字就會縮小清單，例如 opt → OptionalProperty、weak → WeakObjectProperty、del → DelegateProperty。要同時接受多種型別，請用逗號分開（任一種符合即可）。下拉式選單提供的是一份固定的常用 FProperty 型別清單，其中也包括 UE 5.5 新增的窄字元字串型別（`Utf8StrProperty`、`AnsiStrProperty`），以及 UE 4.11～4.17 的軟指標型別（`AssetObjectProperty`、`AssetClassProperty`）。只填型別、不填名稱也可以搜尋，但兩者至少要填一個。

3. （選用）勾選 **Game classes only**，排除引擎類別（`/Script/Engine`、`/Script/CoreUObject`、`/Script/UMG`、`/Script/GameplayAbilities` 等內建引擎模組），只留下遊戲自己的類別。預設開啟。

4. （選用）勾選 **Deep (structs/containers)**，連結構裡的成員，以及元素是結構的容器（`TArray<FStruct>`、`TSet<FStruct>`、`TMap<K,FStruct>`）也一起搜尋。預設關閉，速度比較快。開啟後，像 `SaveSlotList[].MsTuneData.GP` 這種藏在深處的欄位，也能用最後那一段名稱找到。

5. （選用）設定 **Max**，也就是最多傳回幾列（100～50000，預設 200）。所有類別仍然會全部檢查，這個值只限制清單長度。像「Health」這種常見的名稱，很容易就超過 200 列。

6. 按 **Search**（或在任一個輸入欄位按 Enter），由 DLL 執行搜尋。狀態列會顯示 `Found N properties in N classes (scanned N objects)`。如果清單達到上限，後面會加上 **⚠ STOPPED at the N-row cap — more matches exist**，並建議縮小範圍（名稱打長一點、加上 Type filter；**Game classes only** 沒有勾選時，也會建議勾選它）或調高 **Max**（只在 **Max** 還低於 50000 時建議）。狀態列在搜尋列下方獨佔一列，太長時會自動換行，所以很長的訊息（例如達到上限的數量、待命中但還沒固定到任何實例的 Force）也會完整顯示。

7. 在下方表格瀏覽結果。按欄位標題可以排序。

## 篩選目前的結果（不重新搜尋）

搜尋列下方有一個 **Filter results:** 欄位，可以在已經取得的結果中再篩選，不必再向 DLL 查詢一次。速度很快，適合用類別名稱、屬性名稱、型別，甚至預覽值，把一大串結果縮小。比對不分大小寫，範圍是 Class / Property / Type / Super / Preview 這幾欄。用空格分開多個關鍵字時，必須**全部**符合（AND），但每個關鍵字可以符合不同的欄。這個欄位會記住曾經找到結果的關鍵字，之後當作建議選項。修改關鍵字時，清單會保留您原本的位置：已選取的列會維持選取，並留在畫面上；清除關鍵字時，選取的列會移到最上方。

如果清單已經達到上限，這裡只能篩選已傳回的那些列。要斷定某個欄位不存在之前，請先調高 **Max** 再搜尋一次。

## 類別篩選（Class filter）

結果篩選欄旁邊的 **Class filter** 按鈕，會開啟一個選擇面板，列出目前結果中的每個類別和符合的數量。勾選某個類別，就會隱藏它的列（例如 UI 小工具、音效、系統元件）。**Auto-detect** 會自動勾選明顯屬於引擎或系統雜訊的類別；**Clear (show all)** 則全部恢復顯示。隱藏只影響顯示，不會改動資料。按鈕上會顯示勾選了幾個類別，搜尋列上也會出現像 `12 hidden by class filter` 的提示，避免把「被篩掉」誤當成「找不到」。如果結果清單有達到上限，選擇面板會提醒這些數量只是下限。

## 結果表格的欄

| 欄 | 說明 |
|--------|-------|
| **Class** | 宣告這個屬性的類別（見〈[去除重複](#去除重複)〉）。 |
| **Scope** | 繼承標記。只有這個類別有這個欄位時是空白；子類別也繼承時，顯示「+1 inheritor」或「+N inheritors」。滑鼠移上去會顯示詳細資訊（定義它的類別路徑，以及它屬於引擎還是遊戲）。 |
| **Super** | 父類別（直接的上一層類別）。 |
| **Property** | 欄位名稱。深層搜尋找到的結果會顯示成以點分隔的路徑（例如 `SaveSlotList[].MsTuneData.GP`），工具提示會說明這是什麼。這種列沒有單一的「類別內位移」，所以不會顯示 Copy Offset 和 Freeze。 |
| **Type** | FProperty 型別。容器和結構會顯示成 `ArrayProperty [ObjectProperty]` 或 `StructProperty (FVector)` 的形式。 |
| **Offset** | 十六進位的位移（可排序）。 |
| **Size** | 屬性的位元組大小。 |
| **Preview** | 從這個類別的**存在中實例**讀到的目前數值。如果只有子類別有存在中的實例，數值後面會標示 `(subclass instance)`；如果完全沒有，就改讀這個類別自己的類別預設物件（CDO，Class Default Object），並標示 `(CDO default)`。其他範本（類別預設物件的子物件、Blueprint 元件範本）不會被當成存在中的數值讀取。深層搜尋找到的列沒有預覽。 |
| **Funcs** | 批次「Find Funcs」的結果，以 `N · func1, func2, …` 的精簡形式列出參照這個屬性的 UFunction。要按 **⤋ Funcs** 才會填入，之前是空白。`N+` 表示掃描碰到結果數量上限；` ⚠ partial` 表示時間用完、結果不完整（再跑一次批次會重試這些列）。 |
| （按鈕） | 每一列的快捷按鈕（見下方）。 |

## 每一列的按鈕

每一列的右側有一排按鈕：

- **Find Funcs**：交叉參照查詢。會開啟一個對話框，列出讀寫這個欄位的 UFunction，有 **Kind**、**Refs**、**Access**、**Owner Class**、**Event**、**Function** 幾欄。它是靜態分析 Kismet 位元組碼（Blueprint 編譯後的指令），所以**只找得到 Blueprint / 指令碼函式**。原生 C++ 函式沒有位元組碼，查引擎欄位時結果是空的屬於正常現象。對話框有自己的 **Game only** 核取方塊和 **Refresh**，另外還有 **⚙ Disassemble in CE**、**🌍 Locate class**（在 Live Walker 顯示該函式所屬類別的一個存在中實例）和 **Copy function path**。速度慢（每個屬性都要把整個遊戲掃過一遍）；要查很多列時，下面的批次按鈕比較方便。

- **finder**（Find Instances）：切換到 [Instances](Instances-zh-TW) 分頁，自動填入類別名稱並執行搜尋，馬上列出這個類別所有存在中的物件。

- **Copy Offset**（深層搜尋的列不會顯示）：把屬性的位移以十六進位格式（例如 `0x123`）複製到剪貼簿。

- **Freeze**（深層搜尋的列不會顯示；AOBMaker CE 外掛無法使用時會禁用）：先詢問要鎖定的值，再把一段 CE Auto Assembler 指令碼加進 CE 目前開啟的表格。這段指令碼會把這個類別**以及所有子類別**的**每一個存在中實例**上的這個屬性鎖在該值（每秒寫入 20 次，每 5 秒重新列出一次實例，所以新產生或消失的物件都會跟上）。加進去的記錄預設不勾選，請在 CE 勾選後才開始作用。它只會鎖定存在中的物件，絕不會寫入類別預設物件、它的子物件或 Blueprint 元件範本，因為之後產生的每一個實例都會複製範本裡的值。需要 **AOBMaker CE 外掛**（按鈕禁用時，工具提示會說明怎麼安裝），而且表格裡必須有 `ue5_freeze_helper.lua`：每個表格只要用 **Tools → Inject Freeze Helper into Current CE Table** 加入一次。
  - **型別**：支援數值型別、列舉和 bool。其他型別會被拒絕，狀態列顯示 `Freeze v1 does not support <type> (numeric + bool only)`。和其他 bool 擠在同一個位元組的 bool，只會寫入它自己的位元；其他 bool（包括 Blueprint 的 bool）則會寫入整個位元組。如果是擠在同一個位元組、又無法確定是哪一個位元的 bool，會直接拒絕（`Not frozen: … its byte may hold up to 8 packed bools, and freezing it whole would stamp its neighbours.`），避免覆寫到旁邊的值。
  - **何時可以按**：這個按鈕會跟著程式目前得知的外掛狀態改變，所以只要發現外掛已經連上，按鈕就會立刻可以使用。發現的時機包括按下工具列的 **⟳**、重新按 **Search**，或其他分頁做的檢查。按下 Freeze 時，會先再檢查一次外掛，才開啟輸入數值的對話框。
  - **結果**：成功時狀態列顯示 `Freeze script created in CE: …`。如果 Cheat Engine 沒有回應，狀態列會警告這段指令碼可能已經加進去了；再送一次之前，請先檢查 CE 的位址清單。外掛拒絕時會顯示外掛提供的原因；外掛連不上時也會說明原因。

## 右鍵選單

- **Find functions using this field**：和每一列的 Find Funcs 按鈕相同。
- **Pivot this property…**（實驗性）：把這個欄位送到 [Class Pivot](Class-Pivot-zh-TW) 分頁，當作**投影值**，在擁有它的類別的所有實例之間比較（Class Pivot 是依物件本身或另外選的鍵欄位分組，不是依這個欄位）。只有實驗性的 Class Pivot 分頁可以使用時才會出現。
- **Force field (hold across instances)**（實驗性）：把這個欄位在這一列的類別及所有子類別的**每一個存在中實例**上固定在某個值，由 DLL 持續寫回，遊戲改不回去。Force 絕不會寫入範本（類別預設物件或它的子物件），因為之後產生的每一個實例都會複製範本。請先用滑鼠左鍵點選那一列；子選單只會出現適合該欄位型別的項目：
  - **Force ON / Force OFF**：`BoolProperty`（例如 `bIsInvisible`）。和其他 bool 擠在同一個位元組的 bool，只會設定它自己的位元；Blueprint 的 bool 獨佔整個位元組，會寫入 1 / 0。
  - **Force → null**：`ObjectProperty` 或 `WeakObjectProperty`（例如敵人的 `TargetActor`）。執行前會跳出確認，提醒如果遊戲之後使用這個指標，可能會當掉；而且解除之後，原本的指標不會恢復。
  - **Force value…**：float、double、int、int64、int8 或 byte 欄位，固定在您輸入的值。如果輸入的不是有限的數字，或是固定時無法精確表示的 64 位元整數，會被拒絕。

  狀態列會顯示 `✓ Holding Class::Field = value on N instance(s)`。如果目前還沒有任何實例，這個固定會先**待命**，等實例一出現就自動套用；如果這個類別目前只有範本，訊息會說明這一點，因為之後不一定會有實例產生。分頁底部的 **Forced fields:** 區塊會列出目前生效的項目，格式是 `Class::Field (N held)`，每一項都有 **✕** 可以解除，另外還有 **Clear all**。解除數值型的固定時，會把數值還原成開始固定時記下的值。出現 **⚠ capped** 表示實例數量達到 DLL 的上限，N 只是下限，有些實例沒有被固定。這些固定是由 DLL 保存的：UI 斷線或重新開啟後仍然有效（重新連線時，底部區塊會重新讀取），遊戲結束時才會消失。它和 **Freeze** 不同：Freeze 是透過 AOBMaker 放進 Cheat Engine 的指令碼；這裡則是 DLL 直接在遊戲裡固定數值，不需要 CE 外掛。只有開啟實驗性功能時，才會出現這個子選單。這個開關是 **System** 分頁最下方一個顏色很淡的核取方塊，滑鼠移過去會顯示 **Enable advanced experimental features**。關閉實驗性功能會隱藏子選單，但不會解除任何固定：**Forced fields:** 區塊仍然會留著，也還是可以用 **✕** 和 **Clear all** 解除。

## 批次 Find Funcs（搜尋完成後選用）

不想一列一列按，也可以一次替多列填入 **Funcs** 欄：

1. 可以先選取特定的列（Ctrl+點選 / Shift+點選）。沒有選取的話，會掃描目前顯示的所有列。

2. 按 **⤋ Funcs**。

3. 超過 25 列時會跳出確認對話框，提醒每一列都要把整個遊戲的位元組碼掃過一遍（每列幾百毫秒），總共可能要花不少時間。建議先少選幾列，會快很多。

4. 狀態列會顯示進度（**Find Funcs: N/Total scanned (M referenced)…**）。執行期間會出現 **✕ Cancel** 按鈕，隨時可以取消。

5. 每一列的 **Funcs** 欄會填入精簡的摘要。結果在切換篩選後仍然保留，所以再執行一次時會略過已經完成的列（標示為 partial 的列除外）。大部分的列會顯示 0，表示這個欄位只被原生程式碼存取，或根本沒有被用到。

## 設定的保存

搜尋設定會存在 `%LOCALAPPDATA%\UE5CEDumper\ui-options.json`：

- **Game classes only**
- **Deep (structs/containers)**
- **Max**

這些設定在重新開啟程式後仍會保留；搜尋文字、篩選文字和搜尋結果則不會（只在這次執行期間有效）。

## 去除重複

結果會依（定義它的類別、屬性名稱、位移）去除重複。在 `AActor` 宣告、被好幾千個子類別繼承的欄位，只會出現一列，歸在 `AActor`（定義它的類別）底下，不會重複列出好幾千次。**Scope** 標記則會提示有多少子類別共用這個欄位。Freeze 和 Force 作用的對象是定義它的類別及所有子類別，所以即使是繼承來的列，也一樣作用得到您關心的那個物件。

## 深層搜尋說明

開啟 **Deep (structs/containers)** 時，搜尋還會往下檢查：

- 結構裡的成員（例如 `FCharacterStats` 結構欄位裡的 `HP`）。
- 元素是結構的容器（例如 `TArray<FCharacterStats>` 裡的每個項目）。
- 值是結構的映射（例如 `TMap<FName, FWeaponStats>` 的值那一側）。

找到的結果會在 **Property** 欄顯示成以點分隔的路徑（例如 `WeaponList[].Stats.Damage`）。這種列沒有單一的「類別內位移」，所以：
- 不會顯示 Copy Offset 和 Freeze 按鈕（沒有可以直接使用的位址），Force 子選單也不適用。
- 請先用 **finder** 找出擁有它的類別的實例，再透過 [Live-Walker](Live-Walker-zh-TW) 或 [Value-Search](Value-Search-zh-TW) 一層層找到那個數值。**Find Funcs** 仍然可以用。

深層搜尋比一般搜尋慢，所以預設關閉。

## 與其他分頁的串接

- **finder** 按鈕 → [Instances](Instances-zh-TW) 分頁（自動填入類別名稱並執行搜尋）。
- **Find Funcs** → 「Functions using field」對話框（不會切換分頁）；對話框裡的 **🌍 Locate class** 會開啟 [Live-Walker](Live-Walker-zh-TW)。
- **⤋ Funcs** → 更新表格中的 **Funcs** 欄。
- **Pivot this property…**（右鍵選單）→ [Class Pivot](Class-Pivot-zh-TW) 分頁（實驗性，只有 Class Pivot 可以使用時才會出現）。

## 和 Interesting Funcs / Props 的差別

| 比較項目 | Properties | [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props-zh-TW) |
|--------|-----------|-----------|
| **搜尋方式** | 依名稱（和選用的型別）做部分符合比對 | 評分機制：依關鍵字、所在類別、旗標等經驗規則排名 |
| **適合情境** | 「我知道屬性名稱，它在哪裡？」 | 「列出最可能是玩家數值、物品欄、移動相關的欄位」 |
| **結果篩選** | 在本機用關鍵字和類別篩選 | 依分類（Stats、Combat、Resources、Movement 等）篩選，另外也有關鍵字和類別篩選 |
| **速度** | 快（只查一個名稱） | 較慢（要查很多個關鍵字，再逐一評分） |

---

## 相關頁面

- [Home](Home-zh-TW)：總覽與入門。
- [Instances](Instances-zh-TW)：找出並列出某個類別的所有存在中物件。
- [Live-Walker](Live-Walker-zh-TW)：即時查看記憶體，瀏覽物件結構。
- [Value-Search](Value-Search-zh-TW)：依內容搜尋數值（數字、字串、向量）。
- [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props-zh-TW)：以評分方式找出可能適合做修改的函式和屬性。
- [Class-Struct](Class-Struct-zh-TW)：瀏覽類別定義與完整的欄位配置。
- [Object-Tree](Object-Tree-zh-TW)：瀏覽 UObject 階層。

第一次使用請參考 [Quick-Start](Quick-Start-zh-TW)；DLL 注入的設定請見 [Proxy-Deploy](Proxy-Deploy-zh-TW)；另請參閱[主要 README](https://github.com/bbfox0703/UE5CEDumper#readme)。
