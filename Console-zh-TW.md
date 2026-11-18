🌐 [English](Console) · **繁體中文** · [日本語](Console-ja-JP)

# Console

在 Shipping 版本的遊戲中找出 UFUNCTION(exec) 主控台指令，並一鍵執行。包括遊戲開發者自己留下的指令，以及 fly、god、ghost 這類引擎內建的作弊指令（後者在 Shipping 版本中常常沒有作用，原因見下文）。

## 這個分頁的用途

Console 分頁會掃描 UFUNCTION(exec) 主控台指令，並透過 ProcessEvent 呼叫它們。很多遊戲會保留開發者整理好、標上 `exec` 修飾詞的除錯入口。這些指令在打包（cook）後的 Shipping 版本中依然存在（通常在 UCheatManager 的子類別裡），等於是現成可用的作弊功能。

## 操作流程

1. **Load**：按 **Load** 掃描所有 UFunction，找出帶有 FUNC_Exec 旗標（0x200）的函式。**Game Only** 預設關閉，所以引擎內建的 UCheatManager 指令也會列出；勾選 **Game Only** 就只顯示遊戲自己的指令。**Game Only** 的設定在重新開啟程式後仍會保留。如果掃描在函式數量上限停下，狀態列會註明。
2. **篩選**：在文字方塊輸入關鍵字，依指令名稱或類別名稱搜尋（不分大小寫）。用空格分開多個關鍵字時，必須全部符合才會列出。方塊會記住曾經找到結果的關鍵字，並在輸入時提示。修改關鍵字時，清單會保留您原本的位置：已選取的列會維持選取，並留在畫面上。按 **Clear** 可清除篩選條件。
3. **查看**：表格有 **Class** | **Command** | **Flags** | **Params** 四欄。點一下某一列即可選取，滑鼠移過去會顯示詳細資訊。
4. **從表格執行**：按某一列的 **Run**，就會執行那一列的指令，並選取那一列。**Run Selected** 會執行目前選取的列。有參數的指令會開啟參數對話框；對話框會在指令所屬類別或其子類別的一個存在中物件上執行指令，每次按 **FIRE** 都會重新找一次物件（沒有存在中的物件時，改用類別預設物件）。沒有參數的指令會直接執行。每一列還有：
   - **Live**：試著在 [Live Walker](Live-Walker-zh-TW) 開啟實作這個指令的類別或其子類別的一個存在中物件。如果目前還沒有存在中的物件（UCheatManager 的子類別常常要等 PlayerController 產生後才會有），就改在 [Class Struct](Class-Struct-zh-TW) 開啟。如果開啟的是子類別的物件，這個指令是繼承來的，不會出現在 Live Walker 的清單裡，狀態列會說明這一點。
   - **AA(B)**：開啟 **Copy AA Script (Baked)** 對話框，把這次呼叫寫成 Cheat Engine 的 Auto Assembler 指令碼，方便放進 CE 表格（.CT）分享（見 [AOBMaker Integration](AOBMaker-Integration-zh-TW)）。對話框只會詢問指令的引數；Blueprint 函式的區域變數不會列為輸入項目。
5. **從命令列執行**：在輸入框輸入指令名稱（例如 `fly`；開頭的 `/` 會被忽略，所以輸入 `/fly` 也可以），再按 **Run**。名稱必須完全相同（不分大小寫）；如果有好幾個類別都有同名指令，會執行第一個符合的。名稱後面輸入的引數不會被讀取：有參數的指令會開啟參數對話框。
6. **查看記錄**：最近執行過的 20 個指令會列在下方的 **Recent invocations** 面板，每一筆包含 **OK** / **Err** 標記、時間、`Class::Command`、執行結果，以及可以重新執行的 **↻** 按鈕。滑鼠移到某一筆上，會顯示完整的日期和結果。重新執行時，已載入的指令清單必須還在。

### 一次只執行一個指令

Console 一次只會送出一個指令。指令還在等待結果時，指令輸入框旁的 **Run** 和 **Run Selected** 會禁用。這時按某一列自己的 **Run**、按 **↻** 重新執行，或按 Debug Camera 的 **Force On** / **Force Off**，都不會送出任何東西，並顯示 `⏳ … was not sent — a Console command is still running. Wait for its result first.`。某一列的 **Run** 被拒絕時，選取會留在仍在執行的那一列。Debug Camera 的 Force 正在執行時，也會用同樣的方式拒絕執行指令。

遊戲執行緒忙碌時（停住或遊戲不在前景），指令可能還沒執行，等待就先結束了。這時指令會留在佇列中，等遊戲執行緒有空時執行；結果的結尾會是 `— still queued: it will run when the game thread is free (not re-sent)`，Console 不會再送一次。

### 執行時使用哪個物件

沒有參數的指令，會送到這個指令所屬類別或其子類別的一個存在中物件；沒有存在中的物件時，改用類別預設物件。狀態列會說明用了哪個物件（`✓ <command>: <result> (instance 0x…) on <object> (<class>)`）。如果非 static 的指令只能在類別預設物件上執行，或唯一存在中的物件屬於 Debug Camera，狀態列會顯示警告。

在存在中的物件上執行過一次之後，Console 會繼續對這個類別使用同一個物件（也就是「釘選」（pin）這個物件），所以像 ToggleDebugCamera 這種會切換狀態的指令，可以把自己開啟的東西再關掉；這時狀態列會顯示 `(pinned 0x…)`。在釘選的物件上執行之前，DLL 會先確認這個位址上仍然是同一個類別的物件。如果物件已經不在了（被釋放，或切換了關卡），Console 會重新找一次物件，並顯示 `(re-resolved 0x…)`。按 **Load** 會清除所有釘選。

## Debug Camera 輔助功能

載入的清單中有 ToggleDebugCamera 時，會出現一列 **Debug Camera** 控制項，顯示從 CheatManager 的 DebugCameraControllerRef 讀到的即時狀態（**ON** / **OFF** / **Unknown**；切換動作在等待遊戲執行緒時顯示 **Queued**）。第一次讀取之前，狀態會顯示 **Unknown**。可用的按鈕：
- **↻**：從記憶體重新讀取目前狀態。
- **Force On**：確保除錯攝影機是開啟的。已經開啟時不會做任何事，重複按也沒關係。需要一個存在中的 CheatManager：如果沒有（UE 5 的 Shipping 建置預設不包含 CheatManager），就不會送出任何指令，狀態列會說明原因。
- **Force Off**：確保除錯攝影機是關閉的。已經關閉時不會做任何事，重複按也沒關係。
- **Copy CE Script**：產生一個有狀態的 CE Auto Assembler 核取方塊（勾選 = 開啟，取消勾選 = 關閉）。它和 Force On/Off 走同樣可靠的 DLL 路徑，而且可以獨立運作（只要注入 `UE5Dumper.dll`，不需要輔助 Lua 檔）。有連上 AOBMaker 時會直接送進 CE，否則複製到剪貼簿。

之所以要追蹤 Debug Camera 的狀態，是因為 ToggleDebugCamera 本身會記住狀態：它會切換自己的 DebugCameraControllerRef（null 時開啟，有值時關閉）。直接按 Run 只會把目前的狀態反過來，所以不先讀取狀態的話，沒辦法確定「關掉」這個動作一定有效。

遊戲執行緒忙碌時（停住或遊戲不在前景），**Force On** 會排入佇列，等遊戲執行緒有空時執行，請不要再按一次。**Force Off** 則會回報沒有完成：請等遊戲恢復回應後再按一次。[Teleport](Teleport-zh-TW) 分頁的 Debug Camera 卡片也有同樣的 Force ON / Force OFF。

## 為什麼有些 exec 指令在 Shipping 版本沒有作用

很多 UCheatManager 指令（Fly、Ghost、God、Walk、Slomo 等）看起來執行成功（Result=0），在 Shipping 版本中卻沒有任何效果。問題不在函式本身，函式主體其實都還在，缺的是 **CheatManager 物件**。引擎只有在遊戲模式允許作弊時（例如單機遊戲）才會建立 CheatManager，而很多已發行的遊戲根本不會建立。UFUNCTION(exec) 的中繼資料仍保留在反射資訊中，所以指令找得到、也呼叫得了，但呼叫會落在該類別的預設物件（CDO）上。CDO 沒有對應的玩家或 Pawn 可以操作，函式就直接結束，什麼也沒做。

**因應方式**：選取的 exec 指令所屬類別的名稱（或它父類別的名稱）包含「CheatManager」時，會出現一條警告：

> ⚠ On a Shipping build there is usually no live CheatManager, only its default object, so the engine's cheat commands report success (Result=0) but have no effect in game. Exec commands the game defines itself usually still work — use one of those to check that invoking works.

這條警告無法分辨建置類型，所以在 Development 建置中也會出現；在那裡通常有 CheatManager，這些指令也能正常運作。執行之後，如果指令是在類別預設物件上執行的，狀態列也會顯示警告。要確認呼叫流程本身沒問題，建議先試一個遊戲自己定義的 exec 指令（例如宣告在 `BP_GameMode_C` 或自訂 subsystem 裡的開發用作弊指令）。勾選 **Game Only** 可以隱藏引擎內建的指令。如果要的是無敵，**Teleport** 分頁的 God Mode 卡片做的事和 `UCheatManager::God` 一樣（把 Pawn 的 `bCanBeDamaged` 關掉），而且不需要 CheatManager。

## 相關頁面

- [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props-zh-TW)：更廣泛地尋找函式
- [Live-Walker](Live-Walker-zh-TW)：查看實例
- [Class-Struct](Class-Struct-zh-TW)：查看類別定義
- **[Teleport](Teleport-zh-TW)** 分頁：以游標或標記移動角色（CheatManager 的傳送功能無法使用時，也能搭配 BugItGo 使用）
