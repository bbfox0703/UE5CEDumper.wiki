🌐 [English](Console) · **繁體中文** · [日本語](Console-ja-JP)


# 主控台

探索並一鍵叫用 UFUNCTION(exec) 主控台命令──包括遊戲專屬的作弊指令，如飛行、無敵及幽靈模式。

## 此分頁的功能

主控台分頁掃描 UFUNCTION(exec) 主控台命令，並透過 ProcessEvent 叫用它們。許多遊戲附帶以 `exec` 指定符標記的精選偵錯進入點；這些在已製作的 Shipping 組建中被保留（通常在 UCheatManager 子類內部），使其成為現成的作弊表面。

## 工作流程

1. **Load**：點擊 **Load** 掃描所有 UFunction，並浮現那些具有 FUNC_Exec 旗標 (0x200) 的命令。掃描預設包括引擎端的 UCheatManager 命令（取消核取 **Game Only** 以隱藏它們）。
2. **Filter**：使用文字方塊按名稱或類別搜尋命令（不區分大小寫，子字串比對）。
3. **Inspect**：網格顯示 **Class** | **Command** | **Flags** | **Params** 欄。點擊一列以選擇它，或懸停以查看詳細資訊。
4. **透過網格叫用**：在一列上點擊 **Run** 以叫用。帶有參數的命令開啟對話方塊；無參數命令直接執行。
5. **透過命令列叫用**：在輸入框中輸入命令名稱（或 `/cmd` 風格），然後點擊 **Run**。如果多個類別共享一個名稱，則首個完全相符的勝出。
6. **Monitor**：最近的叫用出現在 **Recent invocations** 面板（底部）。時間戳記、狀態 (OK/Err) 及 **↻** 按鈕以重播。

## 偵錯攝影機輔助工具

當在已載入的清單中找到 ToggleDebugCamera 時，會出現 **Debug Camera** 控制列，顯示從 CheatManager 的 DebugCameraControllerRef 讀取的即時狀態（ON/OFF）。使用：
- **Refresh (↻)**：從記憶體重新讀取目前狀態
- **Force On**：確保偵錯攝影機為 ON（冪等──如果已經為 ON 則無作用）
- **Force Off**：確保偵錯攝影機為 OFF（冪等──如果已經為 OFF 則無作用）
- **Copy CE Script**：產生有狀態的 CE Auto Assembler 核取方塊（勾選 = ON，取消勾選 = OFF）──與 Force On/Off 相同的健全 DLL 路徑、獨立封閉式、如果已連接則可傳送至 AOBMaker

偵錯攝影機狀態追蹤是必要的，因為 ToggleDebugCamera 是有狀態的（翻轉其自身的 DebugCameraControllerRef：null → 啟用、已設定 → 禁用）；純粹 Run 只會切換其所處的任何狀態，所以「關閉它」不可靠而無法首先讀取狀態。

## 為何某些 Exec 命令在 Shipping 中無作用

許多 UCheatManager 命令（Fly、Ghost、God、Walk、Slomo 等）看起來成功叫用但在 Shipping 組建中無作用。這是因為其函式**本體**被編譯掉了（UE 源程式碼中的 `#if !UE_BUILD_SHIPPING`）──Epic 附帶 `UE_BUILD_SHIPPING=1`，所以本體編譯時消失。UFUNCTION(exec) 中繼資料在 Cooker 中倖存，並存在於反射中，所以命令可被找到並透過 ProcessEvent 叫用；它只是執行空的原生 thunk 並傳回 0，沒有遊戲內效果。

**解決方法**：檢查選定的 exec 類別名稱是否包含 "CheatManager"──會出現提示，警告引擎端的作弊指令通常被刪除。遊戲專屬的 exec 命令（例如在 `BP_GameMode_C` 或自訂子系統中宣告的開發作弊指令）通常**有**本體並可正常工作。主控台面板的 **Game Only** 篩選隱藏刪除的引擎命令，以便您可集中於遊戲專屬的命令。

## 相關

- [Interesting-Funcs-and-Props-zh-TW](Interesting-Funcs-and-Props-zh-TW) 用於更廣泛的函式探索
- [Live-Walker-zh-TW](Live-Walker-zh-TW) 檢查實例
- [Class-Struct-zh-TW](Class-Struct-zh-TW) 檢視類別定義
- **Teleport** 分頁──游標/標記型移動（包括當 CheatManager 傳送無法使用時的 BugItGo 互操作性）
