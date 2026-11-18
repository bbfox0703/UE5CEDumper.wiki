🌐 [English](Teleport) · **繁體中文** · [日本語](Teleport-ja-JP)

# Teleport

**Teleport** 分頁是即時的「玩家工具箱」：讀取角色和攝影機目前的位置、把角色傳送到世界中的其他地方，並強制套用幾種常見的作弊（God Mode、移動速度、重力、超級跳躍、時間流速）。這些操作都透過注入的 DLL 進行：用反射找出本機的 `PlayerController → Pawn`，盡量用引擎自己的函式移動它，行不通時才改用直接寫入記憶體。

> ⚠ **僅限單人遊戲。** 在線上遊戲中傳送，角色會被拉回原位，也可能被判定為異常。
>
> ℹ **盡力而為。** Pawn 是用反射找出來的，盡量透過引擎自己的函式移動，不行時才改寫記憶體。大部分遊戲都能用，但有些遊戲用獨立的內部系統控制角色或攝影機，所以在某些遊戲上角色可能不會動，或是角色傳送了，攝影機（POV）卻沒有跟過去。

大部分功能都需要一個**存在中的 Pawn**：請先進入實際的遊戲畫面（不是選單或載入畫面），再按 **Refresh**。

---

## Block AI writes 與「Held by …」標籤

當 AI 用戶端透過 [MCP 伺服器](MCP-Server-zh-TW)（`UE5DumpUI.exe --mcp`）操作遊戲，或是 Cheat Engine 記錄、其他程式也在操作這個分頁的同一批功能時，這兩項設計才會派上用場。

**Block AI writes** 位在分頁最上方、警告文字的下面。勾選期間，每個 AI 工作階段對遊戲的所有修改都會被拒絕，而且每勾選一次，就會結束所有已經給 AI 的授權（grant）。AI 仍然可以關閉或重設它自己持有的功能。勾選期間，核取方塊下方會顯示 `AI writes are blocked: AI sessions can read and clean up, but change nothing until you untick this.`。這個開關對同一個 Windows 使用者的所有 AI 工作階段都有效，重新啟動 UI 後也會維持您上次的設定。

每張會持有（hold）功能的遊戲玩法卡片（Debug Camera、God Mode、Move Speed、Time Dilation 的兩個控制項、Gravity、Super Jump、Gravity Direction，以及實驗性的 Stealth Meter、Keep Foreground、Fly 和 See-through），有其他程式（包括 AI 工作階段）持有該功能時，**State** 標籤旁邊會出現一個琥珀色的標籤：

| 標籤 | 持有者 |
|------|--------|
| `Held by an AI session (pid N)` | 透過 MCP 伺服器操作的 AI 工作階段。 |
| `Held by Cheat Engine` | Cheat Engine 記錄。 |
| `Held by another program (pid N)` | 其他連到遊戲的程式。 |
| `Held by a program that has exited (pid N)` | 通常就是 UI 重新啟動前的這個視窗自己。 |
| `Held by a program that recorded no owner` | DLL 無法指出名稱的持有者。 |
| `Turning off: the AI session that held it has ended` | 只出現在 Debug Camera：已結束的 AI 工作階段留下的攝影機，正在等遊戲把它關閉。 |

See-through 不會指出持有者的名稱：它會顯示 `Held by another program or AI session`、`Held by Cheat Engine and another program or AI session`，或是持有者的數量。

功能由其他程式持有時，卡片會跟著對方的設定：State 標籤和讀數會顯示對方設定的值。卡片的 **OFF**（**Force OFF**、**Fly OFF**、**See-through OFF**）或 **Reset** 會接手該功能並結束它。為了避免 AI 工作階段再把它開啟，請先勾選 **Block AI writes**。

---

## 讀取目前位置

### Current Pose

顯示玩家 Pawn 目前的位置與方向。**Refresh** 讀取一次；**Auto (0.5s)**（預設關閉）每半秒重新讀取一次，攝影機 POV 也一起讀，斷線時會自動停止。

| 欄位 | 說明 |
|------|------|
| **Location (X / Y / Z)** | 世界座標（`RootComponent.RelativeLocation`）。如果 Pawn 附著在其他物體上（載具、坐騎、移動平台），DLL 會改向引擎查詢世界座標；標題旁的小標籤會顯示讀取方式（`invoke` 或 `raw`）。查詢失敗時，數值會改用相對於父物件的座標，並顯示 **⚠ parent-relative**：這些數字**不是**世界座標。工具不會把它們當成世界座標使用：**Recall** 和 **Force** 會拒絕用這種數字儲存的 marker，**Teleport forward** 不會從這種位置出發，**Fill from current pos** 和座標庫會拒絕這種數字，**Copy as BugItGo** 什麼都不複製，**Last Position** 也會保留先前的位置。 |
| **Rotation (Pitch / Yaw / Roll)** | `Controller.ControlRotation`，也就是視角和瞄準的方向。 |
| **Map** | 目前的關卡名稱。 |
| **Pawn** | 找到的 Pawn 位址（Locate 按鈕的目標物件）。 |
| **Velocity / Speed / Acceleration** | 直接從 Pawn 的 `CharacterMovement` 讀取（cm/s、cm/s²），不需要呼叫函式。Pawn 沒有 CharacterMovement 時（載具、自訂移動系統）會顯示 `—` 並附上說明。 |

**🌍 Locate** 會在 [Live Walker](Live-Walker-zh-TW) 中找到這個 Pawn 並選取它（沿著 `GWorld → … → pawn` 的路徑）。**⚙ Locate** 做同樣的事，但改從 `UGameEngine` 開始找；不過 Pawn 通常位在 GWorld *底下*，所以找 Pawn 請用 🌍（⚙ 只是為了和其他分頁一致而提供）。每個數值（位置、方向、速度、加速度、速率）都有**自己的** 🌍 Locate，會直接落在那個 `FVector` / `FRotator` 欄位上，方便建立一條直達座標的 Cheat Engine 指標鏈。（Speed 沒有自己的欄位，它的 🌍 會落在用來算出速率的 Velocity 向量上。）

### Camera POV (read-only)

這和上面 Pawn 的位置不同：**攝影機**可以和角色分開運作。**Get POV** 會在遊戲執行緒上呼叫攝影機管理器的讀取函式（請在*遊戲進行中*使用；在選單或載入畫面時遊戲執行緒是閒置的，讀不到），並顯示畫面上的 **Location / Rotation / FOV**。來源標籤會顯示 `invoke`（透過讀取函式）或 `raw`（直接讀取快取的 POV；有些遊戲的讀取函式回傳空值，例如 TQ2 / Octopath，這時會改用這種方式）。每個數值都有自己的 **🌍 Locate**（落在 `APlayerCameraManager.CameraCachePrivate.POV.*`）。數值下方的 **Δ to pawn** 顯示攝影機和 Pawn 之間的距離。

> 提示：如果傳送之後這個距離幾乎沒變，代表這個遊戲的攝影機不是跟著 Pawn 動的。

這裡沒有「設定 POV」的功能，因為視角每一格畫面都會重新計算。要移動攝影機，請用下面的 **Debug Camera**。

---

## 傳送

### Markers

三個位置欄位。**Save** 儲存目前的位置（marker 存在 DLL 裡，所以只要遊戲還在執行，重開 UI 也不會消失）。**Recall** 傳送回去（呼叫 `K2_SetActorLocation` 並設定 `bTeleport=true`，還原方向，並把速度歸零），但**換過地圖就會被拒絕**。**Force** 不管地圖直接傳送（可能落在還沒載入的區域）。**Clear** 清除這個欄位。

如果 marker 是從相對於父物件的座標儲存的（見上面的 **⚠ parent-relative**），那一列會顯示 `⚠ parent-relative (not world)`，**Recall** 和 **Force** 都會拒絕它：Force 只略過地圖檢查。請在遊戲有回應時，或離開載具、坐騎之後再存一次。

### Last Position (auto-saved)

每次傳送**之前**（Recall、Force、BugItGo、游標、TP facing、TP to coordinates、座標庫的項目），工具都會記下您原本的位置，所以傳錯地方時可以按 **Recall last** 回去。如果那個位置無法以世界座標讀取（在載具或坐騎上讀到相對於父物件的座標），這一欄會保留先前的位置。它是單向的（傳回去不會改變記下的位置，可以重複按），而且由系統管理，您無法自己存入。第一次傳送之前，這一欄會顯示 `(none yet — auto-saved just before a jump)`。

### Cursor Teleport (2.5D / 45° games)

**Teleport to cursor** 把 Pawn 移到滑鼠游標指著的世界位置（使用 `K2_TeleportTo`，所以會落在物體*旁邊*，而不是卡在裡面）。

- **Z offset**：在命中點上方額外加的高度，避免角色的碰撞體出現在地面裡（預設 100）。
- **Channel**：`ETraceTypeQuery` 的位元組值（0～32；0 = Visibility）。如果游標總是點到錯誤的表面，就改這個值（遊戲可以重新對應碰撞通道）。
- **Fall back to screen center**（預設開啟）：HD-2D 風格、沒有游標的遊戲，改從螢幕中央發出射線。
- **Global cursor hotkey (keep game focused)**：綁定一個系統全域的熱鍵，讓遊戲保持在前景時也能觸發。會自動挑第一個沒被佔用的組合（依序試 Ctrl+F8 到 Ctrl+F5，再試 Alt+F8 到 Alt+F5），顯示在核取方塊旁邊。

### Teleport in Facing Direction

**Teleport forward** 讓 Pawn 沿著面對的方向前進 **Distance (uu)**（預設 100；1 uu ≈ 1 cm；負值代表後退）。**Horizontal only (keep Z)**（預設開啟）只在水平面上移動（只看 Yaw）；關閉時會照完整的視線方向移動（包含 Pitch，類似飛行或穿牆的感覺）。傳錯可以用 **Recall last** 回去。如果目前的位置是相對於父物件的讀數，這個功能會拒絕執行，因為沒有可以出發的世界座標。

### Teleport to Coordinates (force)

輸入精確的 **X / Y / Z**（也可以加上 **Pitch / Yaw / Roll**），再按 **Teleport to coordinates**。這裡不檢查地圖，可以跳到目前關卡的任何地方。**Fill from current pos** 把目前的位置填進輸入框（讀到相對於父物件的座標時會拒絕）；勾選 **Also set rotation** 會在傳送後一併套用輸入框裡的 Pitch/Yaw/Roll（不勾選時保持目前的方向）。傳錯可以用 **Recall last** 回去。

### BugItGo Interop

**Copy as BugItGo** 讀取目前的位置，把 `BugItGo X Y Z` 字串複製到剪貼簿（同時填進 Run 欄位）；**Run** 解析貼上的字串並傳送過去。這**不需要 CheatManager**（它把 X/Y/Z 交給和 marker 相同的傳送流程）。可以接受 `BugItGo X Y Z`、單純的 `X Y Z`，或 `?BugLoc=(...)?BugRot=(...)` 格式的字串。讀到相對於父物件的座標時，**Copy as BugItGo** 什麼都不複製，並清空 Run 欄位；Cheat Engine 的 BugItGo 記錄也會拒絕從這種座標儲存的 BugIt。

---

## Hotkey Settings

綁定**系統全域**熱鍵，讓遊戲在前景時也能觸發這些動作：每個 marker 的 Save / Recall、Recall last、Copy / Run BugItGo、Debug cam ON / OFF、God Mode ON / OFF、Super Jump / Move Speed / Gravity / Gravity Dir 的開關、Get POV、TP facing dir、TP to coords，以及 Cursor ON / OFF。按 **Set** 後按下想要的組合鍵（先按住 Ctrl/Alt/Shift 再按一個鍵，或只按一個鍵；按 **Cancel** 或 Esc 取消）；**Clear** 解除那一列的綁定。設定會自動儲存。目前只支援鍵盤（不支援滑鼠側鍵或搖桿）。標示 **⚠** 的組合鍵已經被其他程式佔用：請先在那個程式裡釋放它再重新連線，或改綁別的組合。如果 Windows 拒絕新的組合鍵，狀態列會說明是誰在使用它（這裡的其他熱鍵、游標傳送熱鍵，或其他程式），而那一列會保留原本的熱鍵。

---

## 攝影機與視角

### Debug Camera (free-look)

把視角切換成可以自由飛行的除錯攝影機（`UCheatManager::ToggleDebugCamera`）。**Force ON** / **Force OFF** 的結果是確定的（先讀取目前狀態，需要時才切換）；**↻** 重新讀取目前狀態。即使 Shipping 建置拿掉了關閉的程式碼，**OFF** 仍然可以關回來（DLL 會把本機玩家的 Controller 換回原本的）。需要一個存在中的 CheatManager，所以請先進入遊戲畫面；UE 5 的 Shipping 建置預設不包含 CheatManager，這時 **Force ON** 不會送出任何指令，並會說明原因。只有保留了 `ToggleDebugCamera` 的遊戲才能用。

遊戲執行緒忙碌時（停住或遊戲不在前景），**Force ON** 會排入佇列，等遊戲執行緒有空時執行，請不要再按一次。**Force OFF** 則會回報沒有完成：請等遊戲恢復回應後再按一次。

---

## 作弊與調整

### God Mode

把玩家 Pawn 的 `AActor.bCanBeDamaged` 強制設為 **false**，讓透過引擎標準流程（`ApplyDamage`）造成的傷害無效。DLL 每 300 ms 左右寫回一次，所以角色重生後依然有效。有 **Force ON / OFF / ↻**，以及 **Add to CE**（一筆獨立的 AA 記錄；有連上 AOBMaker 時直接送進 CE，否則複製成可以貼上的 CE XML，見 [AOBMaker Integration](AOBMaker-Integration-zh-TW)）。**State** 標籤的意思：**ON** 表示工具正在維持無敵；**ON (pending)** 表示已經開啟，但目前沒有 Pawn 可以寫入（角色出現後就會套用）；**ON (contested)** 表示遊戲剛把旗標改回去，工具會再寫回來；**ON (not held)** 表示 Pawn 本來就是無敵狀態，不是這個工具造成的。遊戲如果有自己的血量系統，可能會繞過這個設定；這時請在 [Value Search](Value-Search-zh-TW) 鎖定血量，或在 [Properties](Properties-zh-TW) 找遊戲自己的無敵旗標。

### Move Speed

滑桿範圍 **10 %～1000 %**（對數刻度，100 % = 原始值），用來調整 `UCharacterMovementComponent.MaxWalkSpeed`。**Apply** 把速度設成「原始值 × 倍率」，並每 250 ms 左右寫回一次（衝刺或技能系統改不回去）；**Reset** 還原成記下的原始值，並把滑桿拉回 100 %；**↻** 重新讀取目前的值；**🌍 Locate** 在 Live Walker 中找到 `MaxWalkSpeed` 這個浮點數。只有一般走路速度是引擎標準的屬性，衝刺、閃避都是各遊戲自己做的。

### Gravity

滑桿範圍 **10 %～1000 %**，調整 `GravityScale`（低於 100 % 會變輕飄飄、像在月球上跳；高於 100 % 會變重）。只影響這個 Pawn，**不會**改變其他 Actor 的世界重力。數值太極端可能會穿過地板，或讓掉落傷害失常。控制按鈕同樣是 **Apply / Reset / ↻ / 🌍 Locate**。

### Super Jump

持續生效的高跳開關，調整的是 `JumpZVelocity`。滑桿代表跳躍**高度**（**10 %～3000 %**，100 % = 原始值）；因為最高點的高度和起跳速度的平方成正比，實際套用的速度倍率是 **√(高度倍率)**，例如 400 % 高度 = 2 倍速度。**Force ON** 持續維持，**Force OFF** 還原原始值，**Reset** 另外會把滑桿拉回 100 %；**↻** 和 **🌍 Locate** 的用法和其他卡片相同。在 Hotkey Settings 綁定「Super Jump toggle」熱鍵，就能在遊戲中直接切換。

### Gravity Direction (UE5.3+)

分別設定 X / Y / Z 三個分量（每個 **−100 %～+100 %**）來改變重力方向。這裡**只改方向**：DLL 會把它正規化成單位向量，所以只設一個軸的話，結果就是那個軸的方向；它**不會**改變重力大小（大小請用 Gravity 卡片）。要讓重力傾斜，必須混合多個軸：例如 `X=+100 %, Z=−100 %` 是斜向；`X=+100 %, Z=0` 讓重力往 +X 方向拉（可以在牆上走）。預設 `(0, 0, −100 %)` 就是正下方。按鈕有 **Apply / Reset / ↻ / 🌍 Locate**；**Reset** 會還原遊戲原本的方向，並把滑桿拉回正下方。在 Hotkey Settings 綁定「Gravity Dir toggle」就能在遊戲中切換。需要 UE5.3 以上，且 `GravityDirection` 有反射資訊（比較舊的遊戲會顯示 *Unavailable*）。

### Time Dilation

強制寫入有反射資訊的時間倍率浮點數，讓**遊戲時間**變慢、停止或加快。DLL 每 250 ms 左右寫回一次，所以慢動作技能或過場動畫的時間軌改不回去。這張卡片有**兩個獨立的控制項**，各自有 State 標籤、滑桿、預設值按鈕、**Apply** 和 **Reset**，兩個可以同時生效：

- **Whole world (AWorldSettings.TimeDilation)**：**所有東西**都會變慢（敵人、投射物、物理）。滑桿 **0～3×**。
- **Player pawn (AActor.CustomTimeDilation)**：只影響玩家的 Pawn。滑桿 **0～10×**。

拖動滑桿，或按預設值按鈕（**Freeze / ¼× / ½× / 1× / 2×**），再按那一個控制項的 **Apply**。**Reset** 還原那個控制項的原始值，並把它的滑桿拉回 1×（另一個控制項不受影響）；**↻ Refresh both** 重新讀取兩個控制項的狀態。`1×` = 正常，`0.5×` = 半速，`0` = 完全停止。某些遊戲設成 `0` 會讓物理不穩定，想要接近停止的效果，請用 `0.05×` 這類小數值。

玩家實際的速度是**世界倍率 × Pawn 倍率**：引擎會把世界的倍率乘進 Pawn 的倍率，所以調整整個世界時，玩家也會跟著變慢。**Combined player speed** 這一行會顯示相乘的結果。想要「子彈時間」（世界變慢、玩家正常），就把 Player 設成 1 ÷ World，例如 World 0.5× 加上 Player 2×。

維持中的數值存在 DLL 裡，所以 UI 重新連線後依然有效（重新連線時會顯示目前生效的設定），上次的滑桿位置在重開 UI 後也會保留。**Add action records to CE / Save .CT** 會為每個控制項各輸出一筆開關記錄。

> 遊戲自己的選單暫停世界時，這個功能無法讓時間前進；過場動畫的時間軌正在播放時，畫面會因為兩邊互相覆寫而短暫閃動。僅限單人遊戲。

想找出時間倍率會影響的*冷卻或倒數*，或是驅動它的計時器回呼函式，請見 [Live Funcs](Live-Funcs-zh-TW)。

### Force Mouse Cursor

**Force ON / OFF / ↻** 寫入本機 PlayerController 的 `bShowMouseCursor`。遊戲隱藏了游標、但您想用 Cursor Teleport 時很方便。這是一次性的寫入：如果遊戲每一格畫面都重設這個旗標，就會被改回去；輸入模式被遊戲鎖住時，游標也可能仍然看不到。

---

## Global Pointers → Cheat Engine symbols

**Get GWorld** / **Get GameEngine** 會加入一筆 Cheat Engine 記錄：向注入的 DLL 查詢目前的全域指標，並註冊成 CE 的**符號**，之後可以直接引用（`[UE_GWorld]+offset`、`[UE_GameEngine]+offset`）、鎖定數值，或在任何記錄中讀取。

- **UE_GWorld** 綁定在固定不變的 `&GWorld` 位置，所以**切換關卡時會自動跟著更新**（不是一次性的快照）。
- **UE_GameEngine** 是 `UEngine*` 的快照（重新勾選一次就會更新）。

勾選 = 註冊符號；取消勾選 = 取消註冊（並釋放用到的緩衝區）。有連上 AOBMaker 外掛時直接送進 Cheat Engine，否則複製成可以貼上的 CE 記錄 XML。需要已注入 DLL，而且遊戲正在執行。（[System](System-zh-TW) 分頁也有這些指標，並提供 HEX/ASM/SYM 按鈕。）

---

## 匯出到 Cheat Engine

### CE Export

**Add action records to CE** 會透過 AOBMaker，把下列記錄送進 Cheat Engine 目前開啟的表格：

- **17 筆一次性的傳送記錄**：Save 1-3、Recall 1-3、Recall last、BugIt、BugItGo、Cursor、Get POV、Get current coords、TP facing direction、TP to coordinates、Cursor ON、Cursor OFF、Clear all。
- **4 筆移動開關**：Move Speed、Gravity、Super Jump（固定為目前的滑桿 %），以及 Gravity Direction（固定為目前的滑桿設定）。
- **2 筆時間倍率開關**：World 和 Player，各自固定為那個控制項目前的滑桿值。
- **4 筆 Fly 開關**：每種鍵盤配置（WASD / Numpad / Arrows）各一筆，加上 Noclip。只有開啟 **Experimental features** 時才會匯出（Fly 卡片屬於實驗性功能）；關閉時只匯出 17 + 4 + 2 筆。

傳送記錄執行一次後會自動取消勾選；開關類記錄在勾選期間持續生效（數值由 DLL 維持）。方向、座標、移動和時間的記錄，會把目前欄位裡的值直接寫進指令碼。需要 AOBMaker 外掛已連線。

**Save .CT…** 是 AOBMaker 沒有連線時的備案：把同樣的記錄寫成 Cheat Engine 的 `.CT` 檔，再從 CE 的 **File → Open** 開啟。

---

## 實驗性功能

> **這些卡片是實驗性功能，預設隱藏。** 這裡的說明僅供參考；行為可能會改變，有些功能需要 AOBMaker 外掛。

開啟實驗性功能後，這些卡片才會出現。這個開關是 [System](System-zh-TW) 分頁最下方一個顏色很淡、沒有文字標籤的核取方塊，滑鼠移過去會顯示 **Enable advanced experimental features**。取消勾選時，不論是否已經連線，這些卡片正在執行的功能都會關閉：Fly、See-through、Stealth 的固定，以及 Keep Foreground；如果是在沒有連線時取消勾選，會在下次連線時關閉。

### Coordinate Library *（實驗性）*

沒有數量上限的座標清單，可以加上名稱和群組，**依遊戲分開儲存**。它和上面的 3 個 **Markers** 是分開的：marker 存在 DLL 裡、搭配熱鍵使用；這裡則是您自己整理的清單，遊戲更新後也會保留。卡片預設是收合的，按標題就會展開（標題會顯示項目數量，篩選時會顯示成 `Coordinate Library (12 of 340)` 這樣）。清單的欄位有 **Label**、**Group**、**Map**、**X / Y / Z**、**Yaw** 和 **Dist**（和您目前位置的距離；其他地圖的項目，以及您目前的位置是相對於父物件的讀數時，這欄會顯示 `—`）。

**建立清單。** **＋ Save current pos** 讀取目前的位置並加入清單，名稱預設為目前的地圖名稱；**＋ From fields** 把 **Teleport to Coordinates (force)** 輸入框裡的值加進來。**Duplicate** 和 **Delete** 作用在選取的那一列。**Clear all** 會先詢問，確認後刪除這個遊戲的所有項目，並寫出一個 `.preclear.bak` 備份檔，需要時可以手動還原。選取一列後可以修改 **Label:** 和 **Group:**，再按 **Apply**；修改的名稱或群組不能包含雙引號（`"`）。**Update coords from current** 用您目前的位置覆寫選取那一列的座標（以及地圖），名稱和群組不變。讀到相對於父物件的座標時，**＋ Save current pos** 和 **Update coords from current** 會拒絕執行，因為這些數字不是世界座標。

**尋找項目。** **Filter:** 欄位會比對名稱、群組和地圖，*空格代表 AND*：`chest map01` 會找出兩個關鍵字都有的列。**Group:** 只顯示某一個群組；**Current map only**（預設開啟）會隱藏在其他地圖儲存的項目。

**傳送過去。** 選取一列後按 **Teleport**。如果是在*其他地圖*儲存的座標，會被拒絕並顯示訊息：這個工具只能在**遊戲目前已經開啟的關卡內**移動您，沒辦法載入另一張地圖。**Force teleport** 會略過這項檢查（只有在地圖名稱改了、但關卡其實相同時才有用）；**→ Fields** 則不傳送，而是把那一列的座標填進上面的輸入框。

**Z tolerance:** 欄位**只在抵達時**替 Z 多加一點高度（uu），儲存的項目仍保留原本記下的 Z。剛好落在記錄位置的地板上時，有可能直接穿過去，留幾個單位的空間就能避免。`0` = 關閉。這個值也會寫進 Cheat Engine 的選擇視窗，但不會包含在 CSV 裡。

**CSV 匯出與匯入。** **Export CSV** 把整個座標庫（不只是篩選後的列）寫成 UTF-8 CSV，Excel 可以正確開啟；**Sample CSV** 寫出一個小範本，方便手動填寫。**Import CSV…** 刻意分成**兩個步驟**：先顯示*將會*變動的內容（新增、修改、刪除，細到每一格），按下 **Apply import** 之前不會寫入任何東西（**Cancel import** 則放棄）。欄位是依標題名稱對應的，多出來或順序不同的欄位都沒關係。如果檔案裡有落單的引號，或某一列的欄數和標題列不同，匯入會停止，訊息會指出是哪一行，而且什麼都不會匯入：請修正檔案後再匯入一次。寫入前會先備份原本的座標庫。勾選 **Replace (not merge)** 時，檔案內容會變成整個座標庫；不勾選時只會新增列，並更新對應到的列。在存檔對話方塊中（**Export CSV**、**Sample CSV**、**Save .lua**），輸入的檔名沒有副檔名時，會自動加上副檔名。

**Cheat Engine 選擇視窗。** **Push to CE** 把座標庫輸出成一段 Cheat Engine 指令碼，附帶自己的選擇視窗：可以篩選、選取並傳送，全部在 CE 裡完成。有連上 AOBMaker 時直接送進 CE，否則複製成可以貼上的 CE XML；這段指令碼透過 DLL 傳送，所以必須注入 DLL。**Save .lua** 把同一段指令碼存成檔案。**Push to CE (no DLL)** 產生的選擇視窗改用直接寫入記憶體的方式傳送，所以不需要注入 DLL；但它需要 **Standalone Trainer** 的 Setup 記錄，因此只有連上 AOBMaker 外掛時才能用（見 [AOBMaker Integration](AOBMaker-Integration-zh-TW)）。不用 DLL 的版本沒有地圖檢查，也比較不可靠：遊戲更新後位移就會失效，而且在某些遊戲上座標改了，角色卻沒有實際移動。

**在工具外編輯。** 產生的指令碼會把座標放在一個以 `@UE5CD:COORDS` 標記的區塊裡，可以手動修改。把整段指令碼貼回輸入框，按 **Parse pasted script**（或用 **Import .lua…** 讀取檔案）即可載入。只會讀取那個區塊（其他部分不會被執行），而且和 CSV 一樣會先預覽，按 **Apply import** 才寫入。欄位順序不影響，不認得的鍵會被略過。如果有 Cheat Engine 會拒絕的落單引號、大括號或跳脫字元，匯入會停止，並指出是哪一行。

### Keep Foreground *（實驗性）*

讓遊戲一直以為自己在前景，視窗失去焦點時也不會讓遊戲執行緒閒置或暫停（`t.IdleWhenNotForeground`）。有些遊戲切到背景就會停住（例如 Persona 3 Reload），開啟這個功能後，POV 讀取和 UFunction 呼叫才能繼續運作。預設關閉。有 **Force ON / OFF / ↻**，以及 **Add to CE**。

### Fly (no-gravity 3D flight) *（實驗性）*

把 Pawn 的 CharacterMovement 強制切換成 `MOVE_Flying`，並用鍵盤操控（按鍵是在*遊戲內*讀取的，所以遊戲視窗要保持在前景）。操控方向以視角為準：往攝影機看的方向飛，上升 / 下降鍵則是垂直移動。選擇 **Keys:** 的按鍵配置（WASD / 數字鍵盤 / 方向鍵）和速度（**50～20000 uu/s**，預設 1200），再按 **Fly ON / OFF**。勾選 **Noclip (fly through walls)** 會關閉角色的碰撞，可以穿過物體飛行（預設保留碰撞）；關掉 Noclip 或 Fly 時會恢復碰撞。少數遊戲的移動系統會強制覆寫速度（例如 FF7 Rebirth），在這些遊戲上角色不會動。

### See-through (occluders) *（實驗性）*

每次更新時，從攝影機沿著視線方向發出一條射線；如果擋在最前面的是場景物體（牆壁、柱子），就把它隱藏起來。敵人、NPC 和您自己的角色永遠不會被隱藏。**Pierce depth:**（1～10，預設 1）設定要隱藏最前面的幾個物體（1 = 最前面的一個，2 = 再加上它後面的牆，依此類推）；開啟中修改會立即生效。有 **See-through ON / OFF / ↻**，以及 **Add to CE**（只能透過 AOBMaker）。只要開啟 See-through 的程式（這個視窗、Cheat Engine 記錄、AI 工作階段）還有任何一個保持連線，See-through 就會維持開啟，最後一個離開時才會關閉；所以關閉 UI 時，Cheat Engine 記錄開啟的 See-through 仍會保持開啟。卡片的 **See-through OFF** 會替所有人關閉它。關閉時遊戲必須正在執行：失去焦點就會暫停的遊戲，會在您點回遊戲視窗的那一刻把物體恢復顯示（Keep Foreground 卡片可以避免暫停）。有些遊戲把碰撞和看得到的模型拆成不同的 Actor（例如 FF7 Rebirth 的 `CollisionAssetActor`），射線打到的是看不見的碰撞體，所以沒有可見的效果。

### Stealth Meter *（實驗性）*

在玩家 Pawn（和屬於它的元件）上自動找出一個代表「被看見程度 / 噪音 / 偵測 / 警覺」的數值，並固定在 **0**，讓依賴這個數值的偵測永遠不會累積。Unreal **沒有通用的偵測旗標**，只有遊戲本身公開了這類有反射資訊的欄位時才有用。先按 **Detect meter**（只讀取，會顯示它鎖定的欄位，例如 `BP_Player_C::Visibility`，方便您確認），再按 **Hold @0**；**Reset** 解除固定，由其他程式固定同一個數值時也一樣。如果這個數值所屬的類別目前還沒有存在中的實例，標籤會顯示 `Armed @0`，等實例出現後就會套用。固定生效期間再按 **Detect meter**，原本的固定會繼續維持；要改固定別的數值，請先按 Reset。搜尋範圍是 Pawn 和屬於它的物件，也就是 [Related](Related-zh-TW) 分頁列出的那些；如果搜尋在查完這些物件之前就停止，狀態列最後會顯示 `⚠ Not every object the player owns was searched, so a meter may have been missed: …`，後面接著停止的原因，和 Related 分頁的寫法相同。如果找不到，請在 [Properties](Properties-zh-TW) 分頁搜尋（例如 `visib`、`detect`、`noise`、`aware`），在那裡把某個數值欄位 Force 成 0。固定會套用到這個欄位所屬類別的每一個存在中實例（標籤會顯示數量）。僅限單人遊戲。

### Experimental Hotkeys *（實驗性）*

實驗性開關的全域熱鍵（Keep Foreground ON / OFF、Fly toggle、See-through toggle）。綁定方式和 **Hotkey Settings** 相同（按 **Set** 再按組合鍵）。只有啟用實驗性功能時才有作用，關閉後這些熱鍵會解除綁定。滑鼠被鎖在遊戲視窗裡出不來時，Keep Foreground OFF 也可以當作緊急關閉鍵。

### Standalone Trainer (no DLL) *（實驗性）*

**Export to CE (this game/version)** 把這個遊戲的 GWorld 指標鏈和位移寫進一個獨立的 Cheat Engine Lua 修改器（Move Speed / Gravity / Super Jump / God Mode / 座標傳送），並透過 AOBMaker 送進 Cheat Engine。所有項目送進去時都是未勾選的狀態：請先勾選 **Setup**，再勾選想用的功能。之後**不需要 DLL** 就能執行。只對這個遊戲的這個版本有效，遊戲更新後請重新產生。需要 AOBMaker 外掛。

### Quick-jump navigation *（實驗性）*

在 Teleport 分頁的任何地方按右鍵，會跳出這個分頁所有卡片的選單；點一個就會直接捲動到那張卡片。選單只列出目前看得到的卡片，隱藏的卡片不會出現（例如沒有開啟實驗性功能時的實驗性卡片）。

---

## 相關頁面

- [Live Walker](Live-Walker-zh-TW)：**🌍 Locate** 按鈕跳過去的地方；可以在那裡鎖定或檢查找到的欄位。
- [Value Search](Value-Search-zh-TW)：God Mode 被遊戲自己的血量系統繞過時，用來找 HP 或能力值。
- [System](System-zh-TW)：GWorld / GameEngine / GNames 指標，附 HEX/ASM/SYM 匯出。
- [AOBMaker Integration](AOBMaker-Integration-zh-TW)：「Add to CE」哪些會直接送進 CE、哪些改成複製到剪貼簿。
- [MCP Server](MCP-Server-zh-TW)：AI 用戶端可以透過 MCP 伺服器修改什麼，以及如何用 **Block AI writes** 擋下它。
