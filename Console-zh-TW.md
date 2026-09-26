🌐 [English](Console) · **繁體中文** · [日本語](Console-ja-JP)

# Console

在 Shipping 版本的遊戲中找出 UFUNCTION(exec) 主控台指令，並一鍵執行。包括遊戲開發者自己留下的指令，以及 fly、god、ghost 這類引擎內建的作弊指令（後者在 Shipping 版本中常常沒有作用，原因見下文）。

## 這個分頁的用途

Console 分頁會掃描 UFUNCTION(exec) 主控台指令，並透過 ProcessEvent 呼叫它們。很多遊戲會保留開發者整理好、標上 `exec` 修飾詞的除錯入口。這些指令在打包（cook）後的 Shipping 版本中依然存在（通常在 UCheatManager 的子類別裡），等於是現成可用的作弊功能。

## 操作流程

1. **Load**：按 **Load** 掃描所有 UFunction，找出帶有 FUNC_Exec 旗標（0x200）的函式。**Game Only** 預設關閉，所以引擎內建的 UCheatManager 指令也會列出；勾選 **Game Only** 就只顯示遊戲自己的指令。
2. **篩選**：在文字方塊輸入關鍵字，依指令名稱或類別名稱搜尋（不分大小寫）。用空格分開多個關鍵字時，必須全部符合才會列出。方塊會記住曾經找到結果的關鍵字，並在輸入時提示。按 **Clear** 可清除篩選條件。
3. **查看**：表格有 **Class** | **Command** | **Flags** | **Params** 四欄。點一下某一列即可選取，滑鼠移過去會顯示詳細資訊。
4. **從表格執行**：按該列的 **Run**（或選取後按 **Run Selected**）即可執行。有參數的指令會開啟對話框讓您輸入；沒有參數的指令會直接執行。每一列還有：
   - **Live**：在 [Live Walker](Live-Walker-zh-TW) 開啟實作這個指令的類別。如果這個類別還沒有執行中的實例（UCheatManager 的子類別常常要等 PlayerController 產生後才會有），就改在 [Class Struct](Class-Struct-zh-TW) 開啟。
   - **AA(B)**：開啟 **Copy AA Script (Baked)** 對話框，把這次呼叫寫成 Cheat Engine 的 Auto Assembler 指令碼，方便放進 CE 表格（.CT）分享（見 [AOBMaker Integration](AOBMaker-Integration-zh-TW)）。
5. **從命令列執行**：在輸入框輸入指令名稱（例如 `fly`；開頭的 `/` 會被忽略，所以輸入 `/fly` 也可以），再按 **Run**。名稱必須完全相同（不分大小寫）；如果有好幾個類別都有同名指令，會執行第一個符合的。
6. **查看記錄**：最近執行過的指令會列在下方的 **Recent invocations** 面板，每一筆包含時間、`Class::Command`、**OK** / **Err** 標記、執行結果，以及可以重新執行的 **↻** 按鈕。重新執行時，已載入的指令清單必須還在。

## Debug Camera 輔助功能

載入的清單中有 ToggleDebugCamera 時，會出現一列 **Debug Camera** 控制項，顯示從 CheatManager 的 DebugCameraControllerRef 讀到的即時狀態（**ON** / **OFF** / **Unknown**）。可用的按鈕：
- **Refresh (↻)**：從記憶體重新讀取目前狀態。
- **Force On**：確保除錯攝影機是開啟的。已經開啟時不會做任何事，重複按也沒關係。
- **Force Off**：確保除錯攝影機是關閉的。已經關閉時不會做任何事，重複按也沒關係。
- **Copy CE Script**：產生一個有狀態的 CE Auto Assembler 核取方塊（勾選 = 開啟，取消勾選 = 關閉）。它和 Force On/Off 走同樣可靠的 DLL 路徑，而且可以獨立運作（只要注入 `UE5Dumper.dll`，不需要輔助 Lua 檔）。有連上 AOBMaker 時會直接送進 CE，否則複製到剪貼簿。

之所以要追蹤 Debug Camera 的狀態，是因為 ToggleDebugCamera 本身會記住狀態：它會切換自己的 DebugCameraControllerRef（null 時開啟，有值時關閉）。直接按 Run 只會把目前的狀態反過來，所以不先讀取狀態的話，沒辦法確定「關掉」這個動作一定有效。

## 為什麼有些 exec 指令在 Shipping 版本沒有作用

很多 UCheatManager 指令（Fly、Ghost、God、Walk、Slomo 等）看起來執行成功（Result=0），在 Shipping 版本中卻沒有任何效果。問題不在函式本身，函式主體其實都還在，缺的是 **CheatManager 物件**。引擎只有在遊戲模式允許作弊時（例如單機遊戲）才會建立 CheatManager，而很多已發行的遊戲根本不會建立。UFUNCTION(exec) 的中繼資料仍保留在反射資訊中，所以指令找得到、也呼叫得了，但呼叫會落在該類別的預設物件（CDO）上。CDO 沒有對應的玩家或 Pawn 可以操作，函式就直接結束，什麼也沒做。

**因應方式**：選取的 exec 指令所屬類別（或它的父類別）名稱包含「CheatManager」時，下方會出現一條警告說明這個情況。遊戲自己定義的 exec 指令（例如宣告在 `BP_GameMode_C` 或自訂 subsystem 裡的開發用作弊指令）通常可以正常使用，建議先試一個，確認呼叫流程本身沒問題。勾選 **Game Only** 可以隱藏引擎內建的指令。如果要的是無敵，**Teleport** 分頁的 God Mode 卡片做的事和 `UCheatManager::God` 一樣（把 Pawn 的 `bCanBeDamaged` 關掉），而且不需要 CheatManager。

## 相關頁面

- [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props-zh-TW)：更廣泛地尋找函式
- [Live-Walker](Live-Walker-zh-TW)：查看實例
- [Class-Struct](Class-Struct-zh-TW)：查看類別定義
- **[Teleport](Teleport-zh-TW)** 分頁：以游標或標記移動角色（CheatManager 的傳送功能無法使用時，也能搭配 BugItGo 使用）
