🌐 **English** · [繁體中文](AOBMaker-Integration-zh-TW) · [日本語](AOBMaker-Integration-ja-JP)

# AOBMaker Integration

[AOBMaker](https://github.com/bbfox0703/AOBMaker-Release) is an **optional** Cheat Engine DLL plugin. When it's loaded, UE5CEDumper can drive Cheat Engine directly — jump its memory viewer to an address, add typed address-list records, register symbols, and inject Auto Assembler / helper scripts into the open table — instead of leaving you to copy-paste.

It is **purely an enhancement**: every core feature of UE5CEDumper works without it. Some features simply *fall back to the clipboard* when AOBMaker isn't there; a handful are *AOBMaker-only* and disable themselves.

> This is a **separate** connection from the main game link. UE5CEDumper talks to the game's injected DLL over `\\.\pipe\UE5DumpBfx`, and to the AOBMaker plugin over `\\.\pipe\AOBMakerCEBridge`. "Connect" in the toolbar refers to the game DLL; the AOBMaker chip (below) is independent.

## Connecting AOBMaker

1. Download AOBMaker: https://github.com/bbfox0703/AOBMaker-Release
2. (optional) Copy its DLL into Cheat Engine's `autorun/` folder and restart Cheat Engine.
3. In CE plugin settings, add the DLL as a CE plugin.
4. Run the game with Cheat Engine attached. UE5CEDumper auto-probes the bridge.

A status chip in the top toolbar shows **AOBMaker · Connected** (plugin reachable) or **AOBMaker · Offline**, with a **⟳** button to re-probe. The navigation/record buttons also re-probe whenever you use them, so the chip is just an at-a-glance indicator — you don't have to refresh it manually. When it is offline, the status messages (and the **System** tab) say *why*: for example *AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded*, or *AOBMaker pipe busy* when another program holds the plugin's only connection (starting another Cheat Engine will not help then; close that program and press **⟳**).

---

## Features *with* a fallback

These work whether or not AOBMaker is connected. **Connected → pushed straight into Cheat Engine. Offline → copied to the clipboard** for you to paste (as a CE memory record: address list → right-click → Paste). All of these generate Cheat Engine **Auto Assembler (AA)** scripts.

| Page | Feature | With AOBMaker | Without (fallback) |
|------|---------|---------------|--------------------|
| [Live Walker](Live-Walker) | **Copy CE AA Script** (the **AA** button in the object-info header) | The AA script that registers the current object's address is injected into CE's table | Copied to the clipboard |
| [Live Walker](Live-Walker) | **AA(Baked)** on a function | The baked invoke AA script is injected into CE | Copied to the clipboard |
| [Console](Console) | **Copy AA Script (Baked)** (**AA(B)**) on an exec command, and the Debug Camera **Copy CE Script** | The self-contained AA script is injected into CE | Copied to the clipboard |
| [Interesting Functions & Properties](Interesting-Funcs-and-Props) | **Copy AA Script (Baked)** (**AA(B)**) for a function (Baked Invoke) | The invoke AA script is injected into CE | Copied to the clipboard — a banner notes that *AA Script export will fall back to clipboard* |
| [Teleport](Teleport) | **Push to CE** on the **Coordinate Library** card | The whole library plus its filterable picker window is injected into CE as one record | Copied to the clipboard as a paste-able CE memory record |
| [Teleport](Teleport) | **Add to CE** on the **God Mode** and **Keep Foreground** cards; **Get GWorld** / **Get GameEngine** on the **Global Pointers → Cheat Engine symbols** card | The toggle / symbol record is added to CE | Copied to the clipboard as a paste-able CE memory record |
| Tools menu | **Add "Inject DLL" Record to Current CE Table** | A record that injects `UE5Dumper.dll` and starts the pipe server is added to the open table | Copied to the clipboard as CE XML to paste in |

> **Tools → Install CE autorun Helper (every table, permanent)…** needs neither AOBMaker nor the standalone `.CT`: it writes a script into Cheat Engine's `autorun\` folder so every table gets `ue5_inject()`.

---

## AOBMaker-only features (no fallback)

These **require** AOBMaker — there is no clipboard equivalent for "drive Cheat Engine's UI". Without the plugin the button is disabled (or its action just reports *"AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded"*). Where a non-AOBMaker alternative exists, it's noted.

### [Live Walker](Live-Walker)

| Feature | Needs AOBMaker to… | Without it |
|---------|--------------------|-----------|
| **HEX** (on a field, a pointer target, the current object, or the **Outer**) | Jump Cheat Engine's **Memory Viewer** hex pane to that address | Button does nothing / disabled |
| **+CE** (on a field or a pointer target) and **+CE Field (flat)** (the multi-select batch) | Add the address to CE's **address list** as a typed memory record in one click | Button is disabled (use **Copy CE XML** / **Copy CE Field** to get the same data onto the clipboard instead) |
| **INV** on a function | Push a self-contained invoke script (with a CE input form for parameters) into CE | Button is disabled — use **AA(Baked)**, which has a clipboard fallback |

### System tab

The **System** tab (global pointers) exposes the engine globals with direct CE navigation:

| Feature | Needs AOBMaker to… |
|---------|--------------------|
| **HEX** (GObjects / GNames / GWorld / FSparseDelegateStorage / &GEngine) | Jump the Memory Viewer to that global's address |
| **ASM** (GObjects / GNames / GWorld) | Jump the **disassembler** to the AOB-scan hit instruction that referenced the global |
| **SYM** (GWorld, &GEngine) | Generate an AA script that registers GWorld (`gworld_addr`) or the &GEngine slot (`gengine_addr`) as a persistent CE symbol via an AOB scan (survives restarts) |

### [Properties](Properties)

| Feature | Needs AOBMaker to… | Without it |
|---------|--------------------|-----------|
| **Freeze** | Build an AA script that locks the property across **every live instance** of its class and inject it into the open CE table | Button is **disabled**; its tooltip explains how to install the plugin |

### Tools menu

| Feature | Needs AOBMaker to… | Without it |
|---------|--------------------|-----------|
| **Inject Helper into Current CE Table** | Embed `ue5_invoke_helper.lua` into the currently open `.CT` so Baked Invoke scripts run | Use **Export CE Helper Lua File...** to save the helper to disk and add it to CE manually |
| **Inject Freeze Helper into Current CE Table** | Embed `ue5_freeze_helper.lua` into the open `.CT` so Freeze records work | Use **Export Freeze Helper Lua File...** to save it and add it manually |

### Teleport tab

| Feature | Needs AOBMaker to… | Without it |
|---------|--------------------|-----------|
| **Add action records to CE** | Push all the teleport action scripts (Save/Recall pose, BugItGo, To cursor, TP facing, TP to coords, Cursor ON/OFF, Clear markers, …) plus Move Speed / Gravity / Super Jump on/off records straight into CE's address list | Use **Save .CT…** to write the same actions to a `.CT` file you open in CE instead |
| **Add to CE** on the **See-through (occluders)** card | Push a toggle record (tick = ON, untick = OFF) that drives See-through through the DLL | The button is disabled |
| **Push to CE (no DLL)** on the **Coordinate Library** card | Push a picker that teleports by raw memory write, so the DLL need not be injected | **The button is disabled.** There is deliberately no clipboard fallback: the script calls helpers defined by the **Standalone Trainer**'s Setup record, which only an AOBMaker push can deliver — a pasted copy could never work. Use **Push to CE** (the DLL flavour) instead |
| **Export to CE (this game/version)** on the **Standalone Trainer (no DLL)** card *(experimental)* | Push the baked no-DLL trainer records (Setup + Move Speed / Gravity / Super Jump / God Mode / coordinate TP) | The button is disabled — same reason: the records are a set that must land together, with Setup auto-activated |

---

## How it works (briefly)

The bridge sends length-prefixed JSON messages to the plugin: `NavigateHexView` (HEX), `NavigateDisassembler` (ASM), `CreateAAScript` (AA / Freeze / Teleport and the other records), `CreateSymbolScript` (SYM), and `InjectTableFile` for the helper-Lua menu items. It reconnects per request and re-checks availability on use, so closing or reopening Cheat Engine is handled gracefully — the toolbar chip just updates the next time a button is pressed or you click **⟳**.

---

## Related

- [Live Walker](Live-Walker) — the **AA** / **HEX** / **+CE** / **INV** / **AA(Baked)** buttons
- [Properties](Properties) — the **Freeze** button
- [Console](Console) — Baked Invoke **AA(B)** + Debug Camera
- [Interesting Functions & Properties](Interesting-Funcs-and-Props) — Baked Invoke **AA(B)**
- [Teleport](Teleport) — **Add action records to CE**, the **Add to CE** cards, and the **Coordinate Library** pushes
- [System](System) — the **HEX / ASM / SYM** buttons
- [Quick Start](Quick-Start)
