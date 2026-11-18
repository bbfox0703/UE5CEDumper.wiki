🌐 **English** · [繁體中文](System-zh-TW) · [日本語](System-ja-JP)

# System

The **System** tab is the dumper's status-and-diagnostics dashboard. It shows the global engine pointers it found (**GObjects / GNames / GWorld**, plus the optional **FSparseDelegateStorage** and **&GEngine**), the detected UE version, object count, and health/diagnostics (build match, AOBMaker status, a ProcessEvent self-test, the DLL's dispatch cost, a live pipe-traffic log, and log-folder maintenance). At the very bottom sits the switch for the experimental features. When no game is connected it shows **"Not connected — connect to view pointers"**.

Addresses here honor the toolbar **Address:** format selector (see [Options & CE Export Options](Options-and-CE-Export-Options)).

---

## UE Version

Shows the engine version the dumper is targeting, with a badge that tells you **how** it was determined:

| Badge | Meaning |
|-------|---------|
| **✓ Detected** | High-confidence auto-detection. |
| **🔧 User Override** | You forced the version manually (saved per-game, reapplied every launch until you choose **Auto**). |
| **⚠ Does not fit this game** (amber) | The override in force does not fit this game's own functions: their parameter count and size sit where another UE version's layout puts them. A note under the version says what that means. Choose **Auto**, or a version that fits. |
| **⚠ Low Confidence** | Found via a fragile fallback (bare pattern match or publisher bias), so this version may be wrong. If values, exports or function calls look wrong, set the correct version below. |

- **Override** — a dropdown to force a specific UE version for this game: **UE 4.11** to **UE 5.8**, or **Auto**. It is saved per game and reapplied at every launch. Use it only when the detected version is clearly wrong. Its tooltip says what it changes:
  - It is **not just a label**: it changes how the DLL reads this game. GObjects, GNames and the property offsets are measured from the game and stay as they are. What cannot be measured follows the chosen version — UE4 property fields, soft and lazy pointers, sets and maps, the CE export layout, and function parameters until a scan has measured them.
  - A wrong version misreads those, and a write or function call built on a misread can crash the game.
  - At launch, a saved override also skips the too-old check. That check and the sparse-delegate scan follow a change only at the next launch.
  - Once a scan has measured the game's functions, a version they contradict is **refused**: the top of the tab says *"UE x.y does not fit this game: … The override was not applied."* An override saved earlier, or chosen before a scan could check it, shows the amber **⚠ Does not fit this game** badge instead.
  - **Auto** returns to the detected version at once. If this session has no detection of the game on record to return to, a blue note says that Auto applies at the next launch, and the overridden version stays in force until the game restarts.
- **Publisher** — a hint line when the binary matches a known publisher (e.g. Square Enix), which can bias version detection.
- **Invoke timeout (ms)** — the UFunction-call wait time (default **5000** = 5 s; 1000–60000). Increase it if `GameThreadDispatch: invoke timeout` shows up in the logs (Blueprint widget delegates often need 10–30 s). Saved per-game; a **⏱ Custom** badge appears when it differs from the default; reset to 5000 to clear.

> ⚠ Leave the override on **Auto** unless detection is clearly wrong.

Warning boxes may appear under the version:

- **Unsupported engine** — the game is UE 4.10 or older, or Unreal Engine 3. Those engines lack the object-array layout this tool reads, so the scan is skipped on purpose. (If a UE4/UE5 game was detected as too old by mistake, set the correct version with **Override** and reconnect.)
- **⚠ Dynamic offsets were not fully measured** (amber) — some structure offsets fell back to UE-version defaults. The dumper still works, but values and exports derived from them may be wrong.

---

## Global pointers

Each pointer the dumper resolves gets its own card showing the **resolved address**, the matched **AOB pattern ID** (on its own line), and an **AOB:** line with the **scan-hit instruction** it was found from. The per-card buttons:

| Button | Action | Needs AOBMaker? |
|--------|--------|:---------------:|
| **Copy** (address row) | Copy the resolved pointer address to the clipboard. | No |
| **HEX** | Jump Cheat Engine's hex view to the pointer address. | **Yes** |
| **ASM** (**AOB:** line) | Jump Cheat Engine's disassembler to the AOB scan-hit instruction. | **Yes** |
| **Copy** (**AOB:** line) | Copy the scan-hit address to the clipboard. | No |
| **SYM** *(GObjects / GNames)* | Emit a CE AA script that registers GObjects as the `gobjects_addr` symbol, or GNames as `gnames_addr`. The AOB comes from the AOBMaker app. | **Yes, plus the AOBMaker app** |
| **SYM** *(GWorld)* | Emit a CE AA script that registers the GWorld address as the `gworld_addr` symbol. | **Yes** |
| **SYM** *(&GEngine)* | Emit a CE AA script that registers the &GEngine slot as the `gengine_addr` symbol. | **Yes** |

The **HEX / ASM / SYM** buttons drive the [AOBMaker CE plugin](AOBMaker-Integration) directly and are disabled when it isn't connected (they have no clipboard fallback — use **Copy** instead). After **HEX** or **ASM**, the top of the tab says where Cheat Engine went (for example *CE disassembler: GObjects AOB scan hit @ …*), or in red why it did not.

About **SYM**:

- The **SYM** buttons of GObjects and GNames have a pink border and a small **UI** tag: they also need the AOBMaker app, run at the same elevation as UE5DumpUI. The tag is pink while the toolbar's AOBMaker **UI** dot is green, and grey while it is grey. The symbol is pushed only if it lands on the address the DLL found; otherwise the tab says *Not pushed* with the reason.
- A symbol registered from an AOB re-scans when you enable it, so it survives a game restart.
- On a game that exports its globals (*Satisfactory* and other modular builds), **SYM** for GWorld, &GEngine and GObjects registers the symbol from the game's export instead. Cheat Engine resolves it by name, so it survives restarts and patches, and GObjects' **SYM** then needs no AOBMaker app (no pink mark). This needs the DLL from the same build as the UI (see **DLL build** below).
- **SYM** then says whether Cheat Engine actually enabled the symbol, in red with Cheat Engine's reason when it did not. An AOBMaker plugin older than v20260930 cannot report this; **SYM** then asks you to check that the record is ticked. If the plugin does not answer in time, check Cheat Engine's address list before pressing **SYM** again.

Status notes you may see: **⚠ AOB failed — found via …** (a fallback path succeeded), **🔴 All AOB patterns failed**, or **GWorld not found (non-critical)** — GWorld is optional, and many features still work without it.

> For pushing GWorld / GameEngine into Cheat Engine as *usable pointer symbols* (`[UE_GWorld]+offset`), see the **Global Pointers** card on the [Teleport](Teleport) page — that resolves them live via the DLL, which is more restart-stable than a raw address.

### FSparseDelegateStorage

An **optional** pointer (UE 4.23+) that powers `MulticastSparseDelegateProperty` drill-down and sparse-delegate coverage in **Find Refs**. If the AOB isn't found, sparse-delegate drill-down is disabled (the "bound" flag still surfaces, but full bindings are unavailable). On **UE < 4.23** sparse delegates do not exist in the engine at all, so there is nothing to find — this is not a limitation of the tool.

### &GEngine (engine slot)

An **optional** pointer: the static slot that holds `UEngine*`. When found, engine lookups skip the object-pool walk, and a GameEngine-rooted CE record survives a game restart. If the AOB isn't found, engine lookups fall back to scanning GObjects (slower), and GameEngine-rooted CE exports stay address-only.

---

## Total Objects

The number of live `UObject`s the dumper sees in the GObjects array — a quick sanity check that the array was located correctly (a plausible count is tens of thousands to millions; a tiny or absurd number means the wrong array).

---

## Extra Scan & Cache

- **Extra Scan** — appears only when some pointers weren't found. It runs more aggressive scanning techniques (5–20 seconds) to recover them. (**Test Extra Scan** is a developer diagnostic that only *simulates* the scan-progress UI — it does not actually rescan.)
- **Cache Management** — the dumper caches the winning scan patterns per game so later launches resolve instantly. **Clear This Game** forces a full re-scan next time for the current game; **Reset All** wipes every game's cached patterns (the old cache file is kept as a numbered backup, `.001`–`.010`).

---

## Diagnostics

- **UI build / DLL build** — the build numbers of the UI and the injected DLL, with a verdict: **✓ matched**, or **⚠ DLL outdated — redeploy from Proxy Deploy tab (game must be closed)**. A mismatch means the injected DLL is stale — redeploy via [Proxy Deploy](Proxy-Deploy). (**⚠ DLL pre-dates build-number probe** = assume stale.)
- **AOBMaker plugin** — **● Connected**, or **○** followed by the reason it is not reachable (e.g. *AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded*, or *AOBMaker pipe busy* when another program holds its only connection). This governs whether the HEX/ASM/SYM buttons (and other AOBMaker pushes across the app) work. The AOBMaker app's status is shown only on the toolbar (its **UI** dot).
- **Run Self-Test** — auto-picks a `KismetMathLibrary` helper, invokes it via the static-native fast path, and verifies the return value. This confirms the **ProcessEvent hook** landed on the correct vtable slot (the foundation for every function invoke). A green line = pass, red = fail. A failure explains its likely cause — for example a mis-detected vtable slot (check `init-*.log` for `VALIDATION FAILED`; redeploying the DLL will not fix it), or a helper this game compiled in a way that does nothing when called through ProcessEvent.

---

## Maintenance

- **Open Log Folder** — opens the application log folder (`%LOCALAPPDATA%\UE5CEDumper\Logs`) in your file browser. First stop when reporting a problem. Logs older than 21 days are deleted automatically.
- **Compress Logs** — compresses archived log files in place with NTFS compression. The files keep their names and still open in any text editor; nothing needs to be unpacked. Recent and in-use logs are skipped, and it is safe to run while a game is playing. Only shown on an NTFS volume.
- **Compress logs older than 7 days at startup** — off by default. When on, every launch runs the same compression in the background over logs untouched for 7+ days. It does not change the 21-day cleanup.
- **Remove All Snapshot Data** *(experimental — shown only when [experimental features](#experimental-features) are enabled)* — permanently deletes the snapshot database **files** for every game (in `%LOCALAPPDATA%\UE5CEDumper\Snapshots`) from disk (not a row purge); files in use by an active capture are skipped, and bookmarks are not touched. **Irreversible.**

---

## Diagnostics — DLL dispatch cost

Shows how much work the pipe commands cause inside the game. The counts cover every program connected to this game's DLL (an AI client's MCP server, for example), not only this UI. Needs a live DLL connection.

- **Refresh** — reads a fresh snapshot; read-only and safe to click repeatedly.
- **Reset counters** — clears the counters and restarts the clock, so the next measurement covers one deliberate action. The counters also reset when the last program disconnects from the DLL.
- **Auto (5s)** — re-reads every 5 seconds; pauses while you are on another tab.

The summary lines show the number of dispatches and how busy the DLL's dispatcher was, the game process's memory / CPU / thread / handle counts, and game-thread health (whether the ProcessEvent hook is firing: **responsive** or **STALLED**). The memory, CPU, thread and handle figures are for the **whole game process** — the DLL runs inside it and cannot be measured separately; only the per-command table is purely the dumper's cost. The table lists each pipe command with **Count**, **Total ms**, **Avg ms**, **Max ms** and **% busy**.

---

## Pipe Activity

A live tail of this UI's own pipe traffic with the game's DLL (newest first) — a convenience mirror of the pipe log file. Other programs connected to the same game are not shown. Columns: **time · lane** (I = interactive, B = bulk) **· direction** (→ sent, ← reply with round-trip ms, ⚡ event) **· command · id**. Watch interactive commands stay responsive while a heavy scan streams on the bulk lane. **Pause** freezes the tail; **Clear** empties it.

---

## Experimental features

The last line of the tab holds a faint check box with no label, left of the AOBMaker link. Its tooltip reads **Enable advanced experimental features**. The choice is remembered across restarts.

- **Ticked**: the experimental tabs appear — [Call Trace](Call-Trace), [Detect Stats](Detect-Stats), [Snapshot](Snapshot), [SPC Query](SPC-Query) and [Class Pivot](Class-Pivot) — together with the experimental parts of other tabs, for example the Fly, See-through, Stealth, Keep Foreground, Coordinate Library and Standalone Trainer cards on [Teleport](Teleport), **Force field (hold across instances)** on [Properties](Properties), and **Remove All Snapshot Data** above.
- **Unticked**: those parts hide, and what they were running in the game is turned off — Fly, See-through, a Stealth hold and Keep Foreground. A trace that Live Funcs kept for Call Trace is discarded. If the UI is not connected when you untick, this happens at the next connect.
- **Locked for the session**: once Snapshot, SPC Query, Class Pivot or Call Trace has been opened, the box stays ticked until the UI restarts. It is greyed out, and its tooltip reads *"Advanced experimental features stay on until the UI restarts, because Snapshot, SPC Query, Class Pivot or Call Trace was opened this session."*

---

## Related Pages

- [Options & CE Export Options](Options-and-CE-Export-Options) — the **Address:** format selector that controls how these addresses display.
- [Teleport](Teleport) — the **Global Pointers** card that turns GWorld / GameEngine into usable CE symbols.
- [AOBMaker Integration](AOBMaker-Integration) — what the **HEX / ASM / SYM** buttons push into Cheat Engine.
- [Proxy Deploy](Proxy-Deploy) — redeploy the DLL when the build numbers don't match.
