🌐 [English](MCP-Server) · **繁體中文** · [日本語](MCP-Server-ja-JP)

# MCP Server（AI 用戶端）

`UE5DumpUI.exe --mcp` 會把 UI 的執行檔變成一個 [Model Context Protocol](https://modelcontextprotocol.io)（MCP）伺服器。Claude Code、Claude Desktop 這類 AI 用戶端會啟動這個伺服器，並透過 stdin / stdout 和它溝通。之後 AI 就能像您在 UI 裡那樣查看執行中的遊戲：找物件、讀取物件的欄位和類別配置、追蹤指標，以及執行數值掃描。

AI 也能修改遊戲：開關遊戲玩法功能、傳送玩家、寫入記憶體，以及呼叫遊戲函式。Claude Code 會先詢問您。其他 AI 用戶端只能讀取，除非您允許它寫入。

用 `--mcp` 啟動時，這個執行檔不會開啟任何視窗。啟動和停止它都由 AI 用戶端負責。

> ℹ **AI 能修改什麼。** 遊戲玩法開關（God Mode、移動、重力方向、時間流速、Debug Camera、滑鼠游標，以及實驗性的 Fly、Keep Foreground、See-through 和 force field）、傳送到指定座標、記憶體中的資料（絕不會是程式碼或唯讀記憶體），以及在遊戲執行緒上呼叫 UFunction（某些種類的呼叫會被拒絕）。詳見 [AI 能修改什麼](#ai-能修改什麼)。

每個發行版本的執行檔旁邊也附有 `MCP-Setup.html`，內容就是下面的設定步驟。

---

## 需要準備什麼

- **執行 UE5Dumper DLL 的遊戲**：可以從 [Proxy Deploy](Proxy-Deploy-zh-TW) 分頁部署 Proxy DLL、從 UI 注入，或透過隨附的 Cheat Engine table 注入（見 [Quick Start](Quick-Start-zh-TW)）。
- **和 DLL 同一個發行版本的 `UE5DumpUI.exe`**。舊版 DLL 收到較新的指令時，會回答「Unknown command」；`read_status` 工具也會指出兩者的建置版本不同。
- **MCP 用戶端**。下面的範例是 Claude Code 和 Claude Desktop。任何能啟動本機（stdio）伺服器的用戶端，設定方式都一樣：指令是 `UE5DumpUI.exe`，引數是 `--mcp`。

---

## 註冊伺服器

請使用 `UE5DumpUI.exe` 的完整路徑。範例使用的是 `C:\Tools\UE5CEDumper\`。

### Claude Code

套用到您所有的專案（`--scope user`），或只套用到目前的專案（`--scope local`）：

```bash
claude mcp add --scope user ue5cedumper -- "C:\Tools\UE5CEDumper\UE5DumpUI.exe" --mcp
```

要確認是否成功，請執行 `claude mcp list`：清單中應該會出現 `ue5cedumper ... ✓ Connected`。在工作階段內，`/mcp` 會顯示這個伺服器的工具。在加入伺服器之前就已經開始的工作階段看不到它，請開一個新的工作階段。要移除伺服器，請執行 `claude mcp remove ue5cedumper -s user`。

### Claude Desktop

把伺服器加到 `%APPDATA%\Claude\claude_desktop_config.json`，然後重新啟動 Claude Desktop：

```json
{
  "mcpServers": {
    "ue5cedumper": {
      "command": "C:\\Tools\\UE5CEDumper\\UE5DumpUI.exe",
      "args": ["--mcp"]
    }
  }
}
```

### 其他用戶端只能讀取，除非您另外設定

用戶端能拿到哪些工具，取決於用戶端本身：

| 用戶端 | 工具 |
|---|---|
| Claude Code 2.1.246 或更新版本 | 讀取工具、`scan_start`、寫入工具和授權（grant）。您是在 Claude Code 的確認提示中核准授權。 |
| 較舊的 Claude Code，或沒有送出伺服器能辨識的版本的 Claude Code | 讀取工具、`scan_start` 和寫入工具，但沒有授權：每一次寫入都會逐次詢問。 |
| Claude Desktop 和其他所有用戶端 | 只有讀取工具和 `scan_start`。 |

要讓其他用戶端也能寫入，請在那個用戶端自己的註冊設定裡加上 `--writes=any-host`：

```json
"args": ["--mcp", "--writes=any-host"]
```

> ⚠ **如果用戶端從不詢問，或您把它設成一律允許，AI 就等於自己授權給自己。** 授權工具和每一次寫入，都會在沒有任何確認提示的情況下執行。只有在用戶端每次呼叫工具前都會詢問時，才使用 `--writes=any-host`。以 Claude Agent SDK 建置的應用程式，可以自稱是 Claude Code，並在程式碼裡自動核准工具：請把這類應用程式當成從不詢問的用戶端。

`--writes=off` 會關閉所有寫入，Claude Code 也一樣。伺服器只接受一次 `--mcp`，以及最多一個 `--writes=` 值。任何其他的 `--writes=` 值或其他引數，都會讓伺服器立刻停止，用戶端也會回報伺服器啟動失敗。

---

## Claude Code 的權限設定（選用）

Claude Code 每次呼叫工具前都會詢問。所有只負責讀取的工具，名稱都以 `read_` 開頭，所以在 Claude Code 的 `settings.json` 加上一條允許規則（allow rule），就能讓這些工具全部不經詢問直接執行：

```json
{ "permissions": { "allow": ["mcp__ue5cedumper__read_*"] } }
```

在預設的權限模式（permission mode）下，`scan_start` 仍然會先詢問。在自動模式（auto mode）下，Claude Code 會自行判斷，可能不經詢問就執行 `scan_start`。

授權工具、`write_memory`、`write_invoke` 和 `write_force_field` 在任何權限模式下每次都會詢問。允許規則無法略過它們的確認提示。

**略過已有授權涵蓋的寫入的確認提示（僅限預設權限模式）。** 在預設模式下，即使某個寫入已經有授權涵蓋，Claude Code 還是會先詢問，因為 Claude Code 在呼叫任何沒有規則的工具之前都會詢問。下面這條規則可以省掉這次詢問：

```json
{ "permissions": { "allow": ["mcp__ue5cedumper__read_*", "mcp__ue5cedumper__write_*",
  "mcp__ue5cedumper__revoke_grants"] } }
```

伺服器仍然會拒絕所有沒有授權涵蓋的寫入，上面那些每次都詢問的工具也會繼續詢問。在自動模式下，目前請先不要加這條規則：自動模式本身會拿每一次寫入和您的要求做比對，等於多一道把關。要在所有模式下恢復每次寫入都詢問，請加上 `"ask": ["mcp__ue5cedumper__write_*"]`。

### 不讓子代理程式修改遊戲（建議）

AI 啟動的子代理程式（subagent）或工作流程代理程式（workflow agent）會呼叫同一個伺服器，也能使用您給主對話的授權。它們的授權確認提示，看起來和主對話的一模一樣。把下面這個掛鉤（hook）加到使用者層級的 `~/.claude/settings.json`，就能拒絕它們的寫入和授權，同時不影響它們的讀取。掛鉤就是這個執行檔本身（`--mcp-agent-guard`），不需要另外安裝任何東西。請改成您自己的路徑：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^mcp__ue5cedumper__(write|grant)_.*$",
        "hooks": [{ "type": "command", "command": "\"C:/Tools/UE5CEDumper/UE5DumpUI.exe\" --mcp-agent-guard" }]
      }
    ]
  }
}
```

被拒絕的呼叫會告訴子代理程式：`UE5CEDumper: a subagent or workflow agent may not change the game. Only the main conversation may, where the user approves each grant; ask it to make the change.`

Claude Code 在工作階段開始時讀取掛鉤。如果執行檔不在那個路徑，掛鉤就無法執行，呼叫會在沒有掛鉤的情況下照常進行。所以每次移動執行檔之後，請一併更新這個路徑。

---

## 使用方式

1. 啟動遊戲並載入 DLL，然後進入遊戲世界。
2. 向 AI 詢問遊戲的事。AI 會先呼叫 `read_status`。透過 Proxy DLL 載入的遊戲要先完成物件掃描，其他工具才會有回應；AI 可以用 `scan_start` 開始掃描。
3. 有好幾個遊戲在執行 DLL 時，AI 會列出這些遊戲（`read_games`），並在每次呼叫時指定遊戲的 pid。您也可以告訴 AI 要用哪一個遊戲。

### 和 UI 同時使用

伺服器和 UI 是不同的處理程序，可以同時執行。每個 AI 工作階段都會啟動自己的伺服器。

- **各自的連線。** 每個伺服器佔用一條連到遊戲的連線，UI 佔用兩條。DLL 最多同時服務 6 條連線。
- **各自的數值掃描。** 數值掃描屬於開始它的那條連線，所以 AI 的掃描不會結束或限制您的掃描，您的掃描也不會結束或限制 AI 的掃描。
- **您的掃描維持原本的速度。** AI 的大量走訪（數值掃描、Find References、搜尋）在背景執行，每一個最多只用空閒執行緒的一半。這段期間您在 UI 開始的數值掃描或快照，仍然能用另一半。這需要同一個發行版本的 DLL。
- **不改動共用的狀態。** 伺服器不提供任何會改動其他程式正在使用的狀態的指令。伺服器只會在從來沒有掃描過的遊戲上開始物件掃描。
- **您持有的功能仍然屬於您。** 您在 UI 或 Cheat Engine 記錄裡開啟的功能，AI 永遠不會取代或關閉。
- **UI 看不到 AI 的操作。** AI 讀到的內容只會出現在 AI 自己的對話裡。

### Block AI writes

要一次停止所有 AI，請勾選 [Teleport](Teleport-zh-TW) 分頁最上方的 **Block AI writes**。它的工具提示寫著：

> While ticked, every AI session using UE5DumpUI's MCP server (UE5DumpUI.exe --mcp) is refused every change to the game, and each tick ends every grant an AI was given. An AI can still turn off or reset what it holds. To take back what an AI holds, tick this first, then use the card's OFF or Reset.

中文大意：勾選期間，每個使用 UE5DumpUI 的 MCP 伺服器（UE5DumpUI.exe --mcp）的 AI 工作階段，對遊戲的所有修改都會被拒絕，而且每勾選一次，就會結束所有已經給 AI 的授權。AI 仍然可以關閉或重設它自己持有的功能。要收回 AI 持有的功能，請先勾選這個核取方塊，再使用卡片的 OFF 或 Reset。

勾選期間，核取方塊下方會出現 `AI writes are blocked: AI sessions can read and clean up, but change nothing until you untick this.` 這一行。AI 嘗試修改時，會被告知是您開啟了這個開關，而且它應該停下來告訴您。

Teleport 分頁上的每張遊戲玩法卡片，都會顯示還有誰持有（hold）該功能，例如 `Held by an AI session (pid 1234)`。卡片的 **OFF** 或 **Reset** 會接手該功能並結束它。請先勾選 **Block AI writes**，AI 才不會再把功能開啟。

這個開關以 Windows 使用者為單位（`%LOCALAPPDATA%\UE5CEDumper\ai-writes.json`）：以其他帳戶透過 SSH 啟動的伺服器看不到它。如果這個檔案無法讀取，伺服器也會拒絕所有修改。如果視窗無法儲存這個開關，狀態列會顯示 `Block AI writes could not be saved, so AI sessions do not see the change and the box shows the switch as it was. Try again.`

### 以系統管理員身分執行的遊戲

遊戲以系統管理員身分執行時，Windows 不讓沒有提高權限的程式連上遊戲的具名管道（named pipe）。請把 AI 用戶端也以系統管理員身分啟動，或照一般方式啟動遊戲。發生這種情況時，伺服器會說明原因。

---

## AI 能修改什麼

本節說明的是 Claude Code 2.1.246 或更新版本。您用 `--writes=any-host` 註冊的其他用戶端也會拿到相同的授權，但要不要詢問您，由那個用戶端自己的設定決定。

### 兩種群組授權，每次遊戲執行只需核准一次

**授權**（grant）讓 AI 不必每次詢問，就能做某一類修改。授權在一次**遊戲執行**（game run）內有效：從遊戲啟動，到遊戲結束或重新啟動為止。

| 授權工具 | 涵蓋範圍 |
|---|---|
| `grant_god_mode_camera_cursor_time_see_through_foreground` | 開啟和關閉 God Mode、Debug Camera、滑鼠游標、時間流速、See-through 和 Keep Foreground。 |
| `grant_movement_fly_teleport_may_kill_or_lose_pawn` | 修改移動（走路速度、重力、跳躍）、重力方向和 Fly，以及傳送玩家。這可能讓 Pawn 死亡或遺失。 |

Claude Code 在任何權限模式下，都會在每個授權之前詢問您，並顯示該授權固定的句子，例如：

> The user asked for this. Until this game run or this session ends, the AI may change movement, gravity direction and Fly, and teleport the player. This may kill or lose the pawn; a teleport is not undone.

AI 被要求只能在您提出這類修改之後才要求授權，並且要先在對話中說明授權涵蓋的範圍。沒有授權涵蓋的寫入會被拒絕，拒絕訊息會指出應該要求哪一個授權。

### 單一函式或單一欄位，只問一次

- **單一函式。** `grant_invoke_one_function_any_object_and_args` 以函式名稱和類別的完整路徑指定一個 UFunction，寫法和 `read_functions` 顯示的一樣（例如 `//Script/Engine/Actor` 和 `SetActorHiddenInGame`）。您核准之後，`write_invoke_granted_function` 就能在任何物件上、用任何引數呼叫這個函式，不再詢問。Blueprint 的覆寫版本，或其他類別裡同名的函式，都需要各自的授權。下列函式無法取得這種授權：AI 完全不能呼叫的函式（見下文）、引數會以名稱指向其他函式或屬性的函式（依名稱指定的計時器、delegate、latent 呼叫）、接受 FText 的函式、網路 RPC，以及 Blueprint 的事件圖表（event graph）。
- **單一欄位。** `grant_write_field_one_property_every_instance` 指定一個欄位和它所屬類別的完整路徑，寫法和 `read_class` 顯示的一樣（例如 `Health` 和 `//Script/MyGame/MyCharacter`）。您核准之後，`write_field` 就能在這個類別或子類別的任何存在中的實例上寫入這個欄位，包括其他角色和 NPC，而且可以寫入該型別允許的任何值，不再詢問。只有數字、bool 或列舉欄位可以取得這種授權；結構、字串、物件參考、容器和靜態陣列都會被拒絕。每次寫入前都會先讀取位元組並一起送出，所以如果遊戲或您在這之間改過數值，就不會被覆寫。伺服器絕不會寫入範本（類別預設物件 `Default__…`、它的子物件，或 Blueprint 元件範本），因為範本裡的內容會帶到之後產生的每一個實例。

確認提示會顯示固定的句子，以及函式或欄位和它所屬的類別。這兩種授權都持續到這次遊戲執行或 AI 工作階段結束為止。

### 每次呼叫都詢問

`write_memory`、`write_invoke` 和 `write_force_field` 不使用授權。不論您的允許規則怎麼設定，Claude Code 在任何權限模式下都會在每次呼叫前詢問。沒有授權的函式要用 `write_invoke` 呼叫；欄位授權涵蓋不到的寫入，則要用 `write_memory`。

### 授權何時結束

- 遊戲結束或重新啟動。
- AI 工作階段結束，或它的伺服器重新連線（在 Claude Code 中執行 `/mcp`）。
- 執行 `revoke_grants`：結束一種授權、一個函式或一個欄位的授權，或全部授權。
- 勾選 **Block AI writes**。

連到同一個遊戲的具名管道連線中斷時，授權仍然保留：這時 AI 持有的功能會被釋放，而 AI 可以不經詢問再次取得這些功能。`read_grants` 會列出所有授權，以及每個授權已經放行了幾次寫入。結束授權並不會釋放任何持有的功能。

### AI 的修改會留下什麼

- **AI 工作階段結束時釋放。** AI 的伺服器結束時，AI 持有的功能都會被關閉，您開啟的功能則維持原狀。如果遊戲在那個當下停住了（長時間載入、除錯工具），AI 的 Debug Camera 會在遊戲恢復執行後關閉，除非您先接手了攝影機。
- **不會復原的修改。** Fly 的速度、按鍵預設和 noclip 設定、傳送，以及 `write_invoke`、`write_invoke_granted_function`、`write_memory` 或 `write_field` 做的任何修改。
- **清理不需要授權。** 關閉或重設 AI 自己開啟的功能不需要授權，所以 AI 永遠能自己清理。關閉不是 AI 開啟的功能（遊戲本身的無敵狀態、其他程式的修改）算是一次修改，需要授權。同時會改動設定的 OFF（Fly 的速度、預設或 noclip）也需要授權。

### 每次修改都遵守的規則

- **絕不蓋過您。** 當 UI、Cheat Engine 記錄或另一個 AI 工作階段持有某個功能時，AI 的修改會被拒絕，回覆會指出持有者（holder）。這條規則只約束 AI：您隨時可以從 UI 或 Cheat Engine 記錄修改或結束 AI 持有的功能，之後這個功能就屬於您。
- **沿用 UI 自己的範圍。** 超出 UI 範圍的數值會被拒絕，不會被自動限制在範圍內：時間流速最多 3（世界）和 10（Pawn）、走路速度和重力 0.1～10 倍、跳躍高度 10%～30 倍、Fly 50～20000、See-through 1～10。
- **您的傳送 marker 仍然屬於您。** `write_teleport` 只會傳送到給定的座標。它從不讀取、儲存或清除 marker 欄位，UI 的 **Recall last** 也仍然會把您帶回您自己上一次傳送之前的位置。
- **實驗性功能跟隨 UI 的開關。** UI 的實驗性功能關閉時，Fly、Keep Foreground、See-through 和 force field 都會拒絕開啟或變更。這個開關是 [System](System-zh-TW) 分頁最下方一個顏色很淡、沒有文字標籤的核取方塊，滑鼠移過去會顯示 **Enable advanced experimental features**。關閉 AI 自己持有的功能仍然可以。
- **記憶體寫入只限資料。** DLL 對所有程式（包括 UI 的欄位編輯）都拒絕寫入程式碼、唯讀、guard 和未認可（uncommitted）的記憶體。AI 會一起送出它讀到的位元組；如果您、遊戲或其他程式在這之後改過那些位元組，就什麼都不會寫入。如果欄位正被某個持有中的功能維持著，該功能會把它寫回去。
- **呼叫不會插隊。** 當 UI、Cheat Engine 記錄或另一個 AI 工作階段的遊戲執行緒呼叫還在排隊或執行中時，AI 的呼叫會被拒絕。遊戲執行緒沒有及時執行的呼叫會留在佇列中稍後執行，除非 AI 工作階段先結束，這時呼叫會被丟棄。AI 絕不會重送這個呼叫。
- **AI 不能做的呼叫。** DLL 會拒絕這些呼叫：網路 RPC、主控台指令、結束遊戲或前往其他關卡、摧毀 Actor 或移除玩家、寫入或刪除存檔、Debug Camera 本身的切換（要透過 `write_debug_camera`）、依名稱指定的計時器和屬性設定函式、Blueprint 事件圖表的進入點、latent 呼叫、關卡串流，以及成就、排行榜和應用程式內購買的呼叫。這份清單是依名稱比對：遊戲裡用別的名稱做同樣事情的函式不會被擋下，這時確認提示就是您的把關。
- **DLL 必須夠新。** 舊版 DLL 無法避免 AI 的修改蓋過您的設定，所以寫入工具會拒絕使用舊版 DLL，並提示更新 DLL。

---

## 工具

位址以十六進位字串傳入和傳回（`"0x7FF6A1B2C3D0"`）。清單會分成小頁傳回。如果回覆對 AI 來說太長，會以完整項目為單位截斷，並附註說明省略了多少。

### 讀取工具

這裡的工具都只負責讀取，名稱都以 `read_` 開頭（`scan_start` 除外）。

| 類別 | 工具 |
|---|---|
| 開始 | `read_games`（執行 DLL 的遊戲：pid、exe、視窗標題）· `read_status`（引擎全域指標、UE 版本、物件數量、DLL 建置版本、掃描是否完成；從這裡開始）· `scan_start`（在還沒掃描過的遊戲上開始物件掃描；會先詢問） |
| 尋找物件 | `read_search_objects` · `read_find_object` · `read_find_instances` · `read_find_live_instance` · `read_object` · `read_find_by_address` · `read_list_classes` |
| 配置與數值 | `read_class` · `read_functions` · `read_instance` · `read_array` · `read_memory`（最多 4 KB）· `read_datatable_rows` · `read_list_enums` · `read_list_functions` |
| 世界與關聯 | `read_world` · `read_find_refs` · `read_path_from_root` · `read_related` · `read_current_target` |
| 交叉參照 | `read_search_properties` · `read_property_xrefs` · `read_function_props` · `read_function_code` · `read_functions_by_class` |
| Cheat Engine | `read_ce_pointer`（指向物件或欄位的「模組 + 位移」指標） |
| 數值掃描 | `read_value_scan_begin` · `read_value_scan_refine` · `read_value_scan_results` · `read_value_scan_end`（Cheat Engine 風格的 UPROPERTY 欄位掃描） |
| 遊戲玩法狀態 | `read_holds`（每個持有中的功能：是否生效、由誰持有）· `read_pose` · `read_movement` · `read_time_dilation` · `read_forced_fields` |
| 診斷 | `read_pipe_clients`（連到遊戲具名管道的程式）· `read_offsets` |
| 授權 | `read_grants` |

### 修改工具

| 工具 | 作用 |
|---|---|
| `write_god_mode` | 開啟或關閉 God Mode。 |
| `write_movement` | 把走路速度、重力倍率或跳躍維持在「原始值 × 倍率」，或重設。 |
| `write_gravity_direction` | 把重力方向維持在某個向量（UE 5.3 以上），或重設。 |
| `write_time_dilation` | 把世界或 Pawn 的時間流速維持在某個值，或重設。 |
| `write_debug_camera` | 開啟或關閉引擎的 Debug Camera（需要 CheatManager）。 |
| `write_mouse_cursor` | 顯示或隱藏遊戲的滑鼠游標一次；不會持續維持。 |
| `write_fly` | 實驗性。開啟或關閉 Fly，以及設定速度、按鍵預設和 noclip。 |
| `write_foreground_lock` | 實驗性。開啟或關閉 Keep Foreground。 |
| `write_see_through` | 實驗性。開啟或關閉 See-through。 |
| `write_force_field` | 實驗性。在某個類別的所有存在中的實例上，維持一個 bool 或數值欄位。每次呼叫都詢問。 |
| `write_force_field_reset` | 實驗性。釋放一個 AI 持有的 force field 工作。 |
| `write_teleport` | 把玩家移到指定座標，並傳回離開時的姿態。 |
| `write_memory` | 在某個位址寫入最多 4 KB 的資料，前提是那裡仍然是 AI 讀到的位元組。每次呼叫都詢問。 |
| `write_invoke` | 在遊戲執行緒上，對存在中的物件呼叫 UFunction，參數依名稱指定。每次呼叫都詢問。 |
| `write_invoke_granted_function` | 呼叫函式授權指定的那個 UFunction，不再詢問。 |
| `write_field` | 在存在中的實例上寫入欄位授權指定的那個欄位，不再詢問。 |
| `grant_…`（四個工具） | 向您要求授權；見 [AI 能修改什麼](#ai-能修改什麼)。 |
| `revoke_grants` | 結束授權。不會釋放任何持有的功能。 |

---

## 透過 SSH 從另一台電腦使用

MCP 用戶端可以透過 SSH，在遊戲所在的電腦上啟動伺服器。伺服器在那台電腦上執行，並連到本機的具名管道，所以具名管道永遠不會暴露在網路上。請把下面的指令註冊成用戶端的指令（以 Claude Code 為例）：

```bash
claude mcp add --scope user ue5cedumper -- ssh -T user@game-pc "C:\Tools\UE5CEDumper\UE5DumpUI.exe" --mcp
```

- 一定要加 `-T`（不配置終端機）：終端機會改動通訊協定的位元組。
- **請使用金鑰驗證。** stdin 用來傳送通訊協定，所以 SSH 無法詢問密碼，而且 SSH 從不接受 Windows Hello PIN。對於 Administrators 群組裡的帳戶，Windows OpenSSH 的預設設定會從 `C:\ProgramData\ssh\administrators_authorized_keys` 讀取公開金鑰，這個檔案必須只有 Administrators 和 SYSTEM 可以寫入。
- 系統管理員的 SSH 工作階段是以提高的權限執行，所以用這種方式啟動的伺服器，也能連上以系統管理員身分執行的遊戲。
- **Block AI writes** 以 Windows 使用者為單位：以其他帳戶啟動的伺服器看不到這個開關。

### 在遊戲電腦上設定 SSH 伺服器（僅供參考）

> ⚠ **僅供參考。** 下面的指令是啟用 Windows 11 內建 OpenSSH 伺服器的一種做法。這些指令不一定能在您的電腦上執行，每台電腦也都需要各自調整：不同的 Windows 版本或原則、防火牆、改用第三方 SSH 伺服器等等。設定 SSH 伺服器不在本專案的範圍內。

在以系統管理員身分執行的終端機中執行：

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```

最後一行會讓 SSH 伺服器隨 Windows 一起啟動；如果想在需要時才手動啟動，就不要執行這一行。

---

## 疑難排解

| AI 回報的訊息 | 處理方式 |
|---|---|
| "No game is running the UE5Dumper DLL" | 在已部署 Proxy 的狀態下啟動遊戲，或注入 DLL。 |
| "The game is not scanned yet" | 進入遊戲世界；之後 AI 就能呼叫 `scan_start`。 |
| "The game's object scan is still running" | 請稍候：掃描會先驗證位移，物件相關工具才會回應。 |
| "The game's scan finished without finding the object pool (GObjects)" | 在 UE5DumpUI 視窗中執行 **Extra Scan**；讓 AI 再掃描一次也找不到更多東西。 |
| "Several games run the UE5Dumper DLL: pass pid on every call" | AI 會從 `read_games` 選一個遊戲，並在每次呼叫時指定它；您也可以告訴 AI 要用哪一個。 |
| "Only an old UE5Dumper DLL's pipe (...) is up" | 關閉遊戲，在 [Proxy Deploy](Proxy-Deploy-zh-TW) 分頁執行 **Update All**，再重新啟動遊戲。 |
| "Every connection to game N's pipe is taken" | 關閉佔用連線的其中一個程式。如果 DLL 的記錄檔有記下這些程式，訊息會列出它們。 |
| "Windows refused the connection to game N: the game runs as administrator" | 把 AI 用戶端也以系統管理員身分啟動，或照一般方式啟動遊戲。系統管理員帳戶透過 SSH 啟動的伺服器，是以提高的權限執行。 |
| "Windows refused the connection to game N although this server runs elevated" | 可能有其他處理程序先建立了這個遊戲的具名管道名稱。請關閉那個處理程序，或重新啟動遊戲。 |
| "... did not answer within N s" | 遊戲可能暫停中、正在載入，或規模非常龐大；下一次呼叫會重新連線。 |
| "Not changed: no grant covers this for this game. Call grant_..." | AI 會先向您要求那個授權；Claude Code 會顯示授權涵蓋的範圍。 |
| "... the user turned on "Block AI writes" in the UE5DumpUI window ..." | 您封鎖了 AI 寫入。想讓 AI 再次修改遊戲時，請取消勾選 Teleport 分頁的 **Block AI writes**。 |
| "UE5CEDumper: a subagent or workflow agent may not change the game." | agent-guard 掛鉤拒絕了子代理程式的修改。請改由主對話來做這項修改。 |
| "Not sent: the connection now reaches another game run ..." | 遊戲在 AI 檢查和寫入之間重新啟動了。上一次遊戲執行的授權不會延續到這一次。 |
| "'...' must be from X to Y" | 數值超出 UI 對這個項目設定的範圍。 |
| AI 沒有任何 `write_*` 工具 | 如果它的註冊設定傳了 `--writes=off`，請移除。否則，它的用戶端不是 Claude Code：請在那個用戶端的註冊設定加上 `--writes=any-host`（先閱讀上面的警告）。較舊的 Claude Code 有寫入工具但沒有授權，所以每次寫入都會詢問；更新 Claude Code 就能使用授權。 |
| "Not changed: ... is held by ..." | 您（或訊息指出的程式）持有那個功能。如果想讓 AI 接手，請在當初設定的地方釋放它。 |
| "... is an experimental feature, and the UE5DumpUI window's experimental features are off" | 如果想讓 AI 使用實驗性功能，請開啟 UI 的實驗性功能（System 分頁最下方的核取方塊）。 |
| "The game's DLL is build N, older than M" | 在 Proxy Deploy 分頁執行 **Update All** 並重新啟動遊戲，或注入新的 DLL。 |
| "Not written: the memory at ... changed since it was read" | 在 AI 讀取之後，您、遊戲或其他程式改過那塊記憶體；回覆會顯示目前的內容。 |
| "Not invoked: ... has a game-thread call still queued or running" | 您或其他程式的呼叫還沒執行。等那個呼叫執行完，AI 就能再呼叫（`read_holds` 會列出還沒完成的呼叫）。 |
| "Not invoked: a game-thread call this server made is still queued or running" | 遊戲執行緒還沒執行 AI 的上一個呼叫。遊戲恢復回應時就會執行；如果 AI 工作階段先結束，則會被丟棄。 |
| 用戶端顯示伺服器啟動失敗 | 請確認 `UE5DumpUI.exe` 的路徑、防毒軟體沒有封鎖這個檔案，以及註冊設定除了 `--mcp` 和一個 `--writes=` 值之外，沒有傳其他引數。 |

伺服器的記錄檔寫在 `%LOCALAPPDATA%\UE5CEDumper\Logs\UE5DumpUI\mcp-<date>-<time>-<pid>.log`，每個伺服器一個檔案。超過 21 天的記錄檔會被刪除。

---

## 更新到新的發行版本

每個 AI 工作階段在開啟期間都會讓伺服器保持執行，而 Windows 不允許取代正在執行的執行檔。在把新的 `UE5DumpUI.exe` 複製過去取代舊檔之前，請先關閉 AI 工作階段（或 Claude Desktop）。遊戲的 DLL 也要一起更新：如果用的是 Proxy，請在 [Proxy Deploy](Proxy-Deploy-zh-TW) 分頁執行 **Update All**，再重新啟動遊戲。如果您移動了執行檔，請在用戶端的註冊設定和 agent-guard 掛鉤裡更新它的路徑。

---

## 相關頁面

- [Teleport](Teleport-zh-TW)：**Block AI writes** 開關，以及卡片上的「Held by …」標籤。
- [Quick Start](Quick-Start-zh-TW)：把 DLL 載入遊戲。
- [Proxy Deploy](Proxy-Deploy-zh-TW)：部署 Proxy DLL，以及更新後執行 **Update All**。
- [System](System-zh-TW)：AI 的實驗性工具所跟隨的實驗性功能開關。
