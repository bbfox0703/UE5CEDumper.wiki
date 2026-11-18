🌐 **English** · [繁體中文](AOBMaker-Integration-zh-TW) · [日本語](AOBMaker-Integration-ja-JP)

# AOBMaker Integration

[AOBMaker](https://github.com/bbfox0703/AOBMaker-Release) is an **optional** Cheat Engine DLL plugin, with a companion app. When the plugin is loaded, UE5CEDumper can drive Cheat Engine directly — jump its memory viewer or disassembler to an address, add typed address-list records, register symbols, build structures in Structure Dissect, and inject Auto Assembler / helper scripts into the open table — instead of leaving you to copy-paste.

It is **purely an enhancement**: every core feature of UE5CEDumper works without it. Some features simply *fall back to the clipboard* when AOBMaker isn't there; the others are *AOBMaker-only* and disable themselves.

> This is a **separate** connection from the main game link. UE5CEDumper talks to the game's injected DLL over `\\.\pipe\UE5DumpBfx_<PID>` (one pipe per game), to the AOBMaker plugin over `\\.\pipe\AOBMakerCEBridge`, and to the AOBMaker app over `\\.\pipe\AOBMaker`. "Connect" in the toolbar refers to the game DLL; the AOBMaker status (below) is independent.

## Connecting AOBMaker

1. Download AOBMaker: https://github.com/bbfox0703/AOBMaker-Release
2. (optional) Copy its DLL into Cheat Engine's `autorun/` folder and restart Cheat Engine.
3. In CE plugin settings, add the DLL as a CE plugin.
4. Run the game with Cheat Engine attached. UE5CEDumper auto-probes the bridge.
5. Only for **SYM** on GObjects / GNames: also start the AOBMaker app, at the same elevation as UE5DumpUI. An AOBMaker app running as administrator refuses a UE5DumpUI that is not.

Bit-field records from **+CE** and the result of **SYM** (whether Cheat Engine enabled the symbol) need AOBMaker v20260930 or later. With an older plugin, a bit-field bool arrives as its whole byte and SYM says it cannot tell; the status line says why.

### Status on the toolbar

The top toolbar shows **AOBMaker** followed by two dots and a **⟳** button:

| Part | What it shows |
|------|---------------|
| **DLL** ● | The AOBMaker plugin inside Cheat Engine. Green: connected, so HEX, ASM, +CE and SYM push into Cheat Engine. Grey: not reachable; hover the dot for why. |
| **UI** ● (pink label) | The AOBMaker app. Green: running. Grey: not running. Only **SYM** on GObjects / GNames needs it. This dot re-checks itself every 3 seconds without connecting to the app. |
| **⟳** | Re-checks both dots now. |

The navigation/record buttons also re-probe the plugin whenever you use them, so you don't have to refresh manually. When it is offline, the status messages (and the **System** tab) say *why*: for example *AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded*, or *AOBMaker pipe busy* when another program holds the plugin's only connection (starting another Cheat Engine will not help then; close that program and press **⟳**).

An amber **⚠ CE is not on this game** appears after the toolbar's AOBMaker status when Cheat Engine has another process open, or none; its tooltip names both processes. Records pushed then point into the wrong process. It is checked when you connect, when you press **⟳**, when the plugin comes back, and when Cheat Engine refuses a **+CE** record. After you open the right game in Cheat Engine, press **⟳** to clear it.

### What each feature needs

| Needs | Features |
|-------|----------|
| Nothing (falls back to the clipboard) | The features in [Features with a fallback](#features-with-a-fallback) |
| The AOBMaker **Cheat Engine plugin** | Every other AOBMaker feature: **HEX**, **ASM**, **+CE**, **INV**, **Freeze**, **SYM** on GWorld / &GEngine, **⚙ Write site in CE**, **Push to CE Structure Dissect**, the Tools menu items and the Teleport pushes below |
| The plugin **and the AOBMaker app** | **SYM** on GObjects and GNames (except GObjects on a game that exports it) |

Buttons that need the AOBMaker app look different: a pink border and a small **UI** tag. The tag is pink while the toolbar's **UI** dot is green, and grey while it is grey. Every other AOBMaker button needs only the plugin.

---

## Features with a fallback

These work whether or not AOBMaker is connected. **Connected → pushed straight into Cheat Engine. Offline → copied to the clipboard** for you to paste (as a CE memory record: address list → right-click → Paste). All of these generate Cheat Engine **Auto Assembler (AA)** scripts.

| Page | Feature | With AOBMaker | Without (fallback) |
|------|---------|---------------|--------------------|
| [Live Walker](Live-Walker) | **Copy CE AA Script** (the **AA** button in the object-info header) | The AA script that registers the current object's address is injected into CE's table | Copied to the clipboard |
| [Live Walker](Live-Walker) | **AA(Baked)** on a function | The baked invoke AA script is injected into CE | Copied to the clipboard |
| [Instances](Instances) | **AA** (the **Copy CE AA Script** column) | The AA script that registers the instance as a symbol lands in CE's address list, unticked: tick it to register the symbol | Copied to the clipboard. If Cheat Engine does not take the script, it is copied too, and the status line says which happened |
| [Console](Console) | **Copy AA Script (Baked)** (**AA(B)**) on an exec command, and the Debug Camera **Copy CE Script** | The self-contained AA script is injected into CE | Copied to the clipboard |
| [Interesting Functions & Properties](Interesting-Funcs-and-Props) | **Copy AA Script (Baked)** (**AA(B)**) for a function (Baked Invoke) | The invoke AA script is injected into CE | Copied to the clipboard — a banner notes that *AA Script export will fall back to clipboard* |
| [Teleport](Teleport) | **Push to CE** on the **Coordinate Library** card | The whole library plus its filterable picker window is injected into CE as one record | Copied to the clipboard as a paste-able CE memory record |
| [Teleport](Teleport) | **Add to CE** on the **God Mode** and **Keep Foreground** cards; **Get GWorld** / **Get GameEngine** on the **Global Pointers → Cheat Engine symbols** card | The toggle / symbol record is added to CE | Copied to the clipboard as a paste-able CE memory record |
| Tools menu | **Add "Inject DLL" Record to Current CE Table** | A record that injects `UE5Dumper.dll` and starts the pipe server is added to the open table | Copied to the clipboard as CE XML to paste in |

> **Tools → Install CE autorun Helper (every table, permanent)…** needs neither AOBMaker nor the standalone `.CT`: it writes a script into Cheat Engine's `autorun\` folder so every table gets `ue5_inject()`.

> The **Coordinate Library**, **Keep Foreground**, **See-through (occluders)** and **Standalone Trainer (no DLL)** cards on the Teleport tab appear only while experimental features are on (see [System](System)).

---

## AOBMaker-only features (no fallback)

These **require** AOBMaker — there is no clipboard equivalent for "drive Cheat Engine's UI". Without the plugin the button is disabled (or its action just reports *"AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded"*). Where a non-AOBMaker alternative exists, it's noted.

### Result rows: Value Search, Instances, Snapshot, SPC Query

| Feature | Needs AOBMaker to… | Without it |
|---------|--------------------|-----------|
| **HEX** on a row | Show the row's address in Cheat Engine's hex view | Button is disabled — use the row's copy button instead |
| **+CE** on a row | Add the address to CE's **address list** as a typed memory record, then use CE's "Find out what accesses this address" | Button is disabled |

- [Value Search](Value-Search): on the result rows, and on each value's row in a group scan's detail. A group row with no address of its own shows neither button.
- [Instances](Instances): **HEX** on each instance row and each container-match row (the owner of a container the looked-up address falls in); **HEX** and **+CE** on the field rows.
- [Snapshot](Snapshot) and [SPC Query](SPC-Query): like their copy buttons, only for data captured during the current game run. A Snapshot row for an array element is refused, because the snapshot kept only its owner's address.

**+CE** (here and in Live Walker) adds a bit-field bool as a Binary record at its own bit, and a string as a String record that follows the string's pointer and uses **String Len:** from **⚙ Options**. Enums and FNames are added as numbers.

### HEX elsewhere: Object Tree, Class Pivot, Related

| Feature | Needs AOBMaker to… |
|---------|--------------------|
| **Show in CE hex view (AOBMaker)** ([Object Tree](Object-Tree), right-click) | Show the object in Cheat Engine's hex view |
| **HEX** ([Class Pivot](Class-Pivot), [Related](Related)) | Show the row's object in Cheat Engine's hex view |

### Functions: ASM and write sites

| Feature | Needs AOBMaker to… | Without it |
|---------|--------------------|-----------|
| **ASM** on a function ([Live Walker](Live-Walker)'s Functions list, [Interesting Funcs](Interesting-Funcs-and-Props), [Live Funcs](Live-Funcs)); **⚙ Disassemble in CE** in the **Props** dialog and in the dialogs that list the functions using a field or class (for example **Find Func**) | Open the function's native code in CE's disassembler, and add it to the table as a record named `<function> (code)` that you can right-click. If the function has no native code address, the status line says so | Button is disabled |
| **ASM** on a frame in [Call Trace](Call-Trace)'s **Call stack** tab | Open CE's disassembler at that return address, while the game the trace was read from is still connected | Button is disabled — **Copy** puts the address on the clipboard |
| **⚙ Write site in CE** in the **Props** dialog | Open the selected field's first write site (the instruction in a native function that writes the field) in CE's disassembler — where an AOB or a code injection starts | Button is disabled — **Copy write sites** copies the addresses, one per line, without AOBMaker |

The **Props** dialog (on the [Interesting Funcs](Interesting-Funcs-and-Props) tab) lists, for a native function, the instructions that write each field in its **Write sites** column: the first one and how many more. The cell's tooltip lists them all and says which write *through this object*; one marked *through another pointer* is not proven to write this object's field.

### [Live Walker](Live-Walker)

| Feature | Needs AOBMaker to… | Without it |
|---------|--------------------|-----------|
| **HEX** (on a field, a pointer target, the current object, or the **Outer**) | Jump Cheat Engine's **Memory Viewer** hex pane to that address; the status line says where Cheat Engine went, or why it did not | Button is disabled |
| **+CE** (on a field or a pointer target) and **+CE Field (flat)** (the multi-select batch) | Add the address to CE's **address list** as a typed memory record in one click | Button is disabled (use **Copy CE XML** / **Copy CE Field** to get the same data onto the clipboard instead) |
| **INV** on a function | Push a self-contained invoke script (with a CE input form for parameters) into CE | Button is disabled — use **AA(Baked)**, which has a clipboard fallback |
| **Export CSX → Push to CE Structure Dissect** | Build the current object's structure, with its nested structures, bit fields and strings, straight in Cheat Engine's Structure Dissect. It adds a record **UE5CEDumper: Structure `<name>`** under **UE5CEDumper (DLL)**; tick it to rebuild the structure. Pushing the same structure again replaces it. On Cheat Engine older than 7.7 a bit-field bool shows as its byte | Menu item is disabled — save a `.CSX` file with **CSX — CE 7.7+ (Binary bitfields)** or **CSX — Pre-CE 7.7 (Byte)** and import it in CE |

### System tab

The **System** tab (global pointers) exposes the engine globals with direct CE navigation. After **HEX** or **ASM**, the top of the tab says where Cheat Engine's view went, or why it did not.

| Feature | Needs AOBMaker to… |
|---------|--------------------|
| **HEX** (GObjects / GNames / GWorld / FSparseDelegateStorage / &GEngine) | Jump the Memory Viewer to that global's address |
| **ASM** (on the **AOB:** line of each of the five) | Jump the **disassembler** to the AOB-scan hit instruction that referenced the global |
| **SYM** (GWorld, &GEngine) | Generate an AA script that registers GWorld (`gworld_addr`) or the &GEngine slot (`gengine_addr`) as a CE symbol via an AOB scan, which runs again whenever the record is enabled (so it survives restarts) |
| **SYM** (GObjects, GNames) — **needs the AOBMaker app too** | Register GObjects (`gobjects_addr`) or GNames (`gnames_addr`) the same way, with an AOB the AOBMaker app makes. The symbol is pushed only if it lands on the address the DLL found; otherwise the tab says *Not pushed* with the reason |

**SYM** then says whether Cheat Engine actually enabled the symbol, in red with Cheat Engine's reason when it did not. If the plugin does not answer in time, the script may still have been added: check Cheat Engine's address list before pressing **SYM** again.

**Games that export their globals** (*Satisfactory* and other modular builds) have no AOB to scan for. There, **SYM** for GWorld, &GEngine and GObjects registers the symbol from the game's export instead. Cheat Engine resolves it by name when the record is enabled, so it survives restarts and patches, and GObjects' **SYM** then needs no AOBMaker app (its button shows no pink mark). This needs the DLL from the same build as the UI: if the System tab shows **⚠ DLL outdated — redeploy from Proxy Deploy tab (game must be closed)**, redeploy first.

### [Properties](Properties)

| Feature | Needs AOBMaker to… | Without it |
|---------|--------------------|-----------|
| **Freeze** | Build an AA script that locks the property across **every live instance** of its class and inject it into the open CE table | Button is **disabled**; its tooltip explains how to install the plugin |

**Freeze** follows the toolbar status: it turns on as soon as **⟳** or any panel finds the plugin.

### Tools menu

| Feature | Needs AOBMaker to… | Without it |
|---------|--------------------|-----------|
| **Inject Helper into Current CE Table** | Embed `ue5_invoke_helper.lua` into the currently open `.CT` so Baked Invoke scripts run | Use **Export CE Helper Lua File...** to save the helper to disk and add it to CE manually |
| **Inject Freeze Helper into Current CE Table** | Embed `ue5_freeze_helper.lua` into the open `.CT` so Freeze records work | Use **Export Freeze Helper Lua File...** to save it and add it manually |
| **Add Auto Structure Dissect to Current CE Table** | Embed `ue5_dissect.lua` into the open `.CT` and add an unticked record **UE5CEDumper: Auto Structure Dissect (UObjects)**. While it is ticked, Cheat Engine's Structure Dissect fills itself in from UE reflection for any UObject address. Needs `UE5Dumper.dll` in the game | Load `ue5_dissect.lua` (shipped next to `UE5CEDumper.CT`) into CE yourself and call its `enableAutoCallback()` |

> ⚠ **Cheat Engine 7.7** has its own Unreal Engine dissector. While Auto Structure Dissect is ticked, Cheat Engine's *Unreal Engine → Use when dissecting structures* is switched off, and it is put back when you untick ours. Do not tick it again in between: with both on, the result is not defined. Cheat Engine 7.6 and older has no such menu and is not affected.

If Cheat Engine unticks the record (for example when you let it disable its entries as the game restarts) or you delete it, Auto Structure Dissect turns off and Cheat Engine's own dissector comes back. Once the game is running with the DLL again, tick the record again.

### Teleport tab

| Feature | Needs AOBMaker to… | Without it |
|---------|--------------------|-----------|
| **Add action records to CE** | Push 17 teleport records (Save 1-3, Recall 1-3, Recall last, BugIt, BugItGo, Cursor, Get POV, Get current coords, TP facing direction, TP to coordinates, Cursor ON, Cursor OFF, Clear all), 4 movement toggles (Move Speed, Gravity, Super Jump, Gravity Direction), 2 time toggles (World, Player) and, while experimental features are on, 4 Fly toggles straight into CE's address list | Use **Save .CT…** to write the same records to a `.CT` file you open in CE instead |
| **Add to CE** on the **See-through (occluders)** card | Push a toggle record (tick = ON, untick = OFF) that drives See-through through the DLL | The button is disabled |
| **Push to CE (no DLL)** on the **Coordinate Library** card | Push a picker that teleports by raw memory write, so the DLL need not be injected | **The button is disabled.** There is deliberately no clipboard fallback: the script calls helpers defined by the **Standalone Trainer**'s Setup record, which only an AOBMaker push can deliver — a pasted copy could never work. Use **Push to CE** (the DLL flavour) instead |
| **Export to CE (this game/version)** on the **Standalone Trainer (no DLL)** card *(experimental)* | Push the baked no-DLL trainer records (Setup + Move Speed / Gravity / Super Jump / God Mode / coordinate TP). Every record arrives unticked: tick **UE5 Trainer: Setup (tick this first)** first, then the features you want | The button is disabled — same reason: the records are a set that must land together |

---

## After updating UE5CEDumper

Records and scripts already in a Cheat Engine table keep the script they were made with: updating UE5CEDumper does not change them. To get the new version into a table you already use:

1. **Auto Structure Dissect**: untick and delete the old **UE5CEDumper: Auto Structure Dissect (UObjects)** record, run **Tools → Add Auto Structure Dissect to Current CE Table** again, and tick the new record.
2. **Invoke helper**: run **Tools → Inject Helper into Current CE Table** again; it replaces the copy in the table.
3. **Toggle and action records** (Debug Camera, Fly, God Mode, Keep Foreground, See-through, movement, time, the trainer's coordinate TP): delete the old ones and push or copy them again.

If you use a proxy DLL, also redeploy it from the [Proxy Deploy](Proxy-Deploy) tab so the DLL in the game matches the UI.

---

## How it works (briefly)

The bridge sends length-prefixed JSON messages to the plugin: `NavigateHexView` (HEX), `NavigateDisassembler` (ASM), `CreateMemoryRecord` and `CreateRecordTree` (+CE and the ASM record), `CreateAAScript` (AA / Freeze / Teleport / Structure Dissect and the other records), `CreateSymbolScript` (SYM), `InjectTableFile` for the Tools menu's Lua files, and `GetAttachedProcess` for the "CE is not on this game" check. **SYM** on GObjects / GNames also asks the AOBMaker app for an AOB (`GenerateAob`). The bridge reconnects per request and re-checks availability on use, so closing or reopening Cheat Engine is handled gracefully — the toolbar dots just update the next time a button is pressed or you click **⟳**.

---

## Related

- [Live Walker](Live-Walker) — the **AA** / **HEX** / **+CE** / **INV** / **ASM** / **AA(Baked)** buttons and **Push to CE Structure Dissect**
- [Value Search](Value-Search), [Instances](Instances), [Snapshot](Snapshot), [SPC Query](SPC-Query) — **HEX** / **+CE** on result rows
- [Properties](Properties) — the **Freeze** button
- [Console](Console) — Baked Invoke **AA(B)** + Debug Camera
- [Interesting Functions & Properties](Interesting-Funcs-and-Props) — Baked Invoke **AA(B)**, **ASM**, and the **Props** dialog's write sites
- [Live Funcs](Live-Funcs) and [Call Trace](Call-Trace) — **ASM** on functions and stack frames
- [Teleport](Teleport) — **Add action records to CE**, the **Add to CE** cards, and the **Coordinate Library** pushes
- [System](System) — the **HEX / ASM / SYM** buttons
- [Quick Start](Quick-Start)
