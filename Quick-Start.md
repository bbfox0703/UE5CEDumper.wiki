🌐 **English** · [繁體中文](Quick-Start-zh-TW) · [日本語](Quick-Start-ja-JP)

# Quick Start: Install & Run

There are three ways to get UE5CEDumper into a game and stream live data to the UI:

- **Method A — Proxy DLL** *(recommended, no Cheat Engine needed)*
- **Method B — Cheat Engine DLL injection** *(for games where a proxy can't load)*
- **Method C — Inject into a running game** *(no Cheat Engine, no restart, repeat every launch)*

Pick **one** — never run two at the same time (see [Don't mix methods](#dont-mix-methods)).

---

## 0. Get the files

**Option 1 — Download a release (easiest):**
Grab the latest `UE5CEDumper-vNNNN-win-x64.zip` from **[Releases](https://github.com/bbfox0703/UE5CEDumper/releases)** and extract it anywhere.

**Option 2 — Build from source:**
```bat
bootstrap.cmd
build.cmd publish clean
```
`bootstrap.cmd` lists what the machine has and what it is missing; it installs nothing unless you ask it to ([docs/toolchain.md](https://github.com/bbfox0703/UE5CEDumper/blob/main/docs/toolchain.md) explains each item). `build.cmd publish clean` then builds the release binaries. Output lands in `dist\`. *(Needs Visual Studio 2026 / MSVC 19.50 — the version it is built and tested with; older versions are not tested — plus CMake 3.25+, Ninja, .NET SDK 10.)*

Either way you get:

| File | Used for | Purpose |
|------|:--------:|---------|
| `UE5DumpUI.exe` | all | The GUI you connect with. Keep the support `.dll`s next to it. |
| `proxy\version.dll`, `proxy\dxgi.dll`, `proxy\winmm.dll`, `proxy\dinput8.dll` | **A** | The four proxy variants — you copy **one** into the game folder. |
| `UE5CEDumper.CT` | **B** | Cheat Engine table that injects the DLL and starts the pipe server. |
| `UE5Dumper.dll` | **B**, **C** | The DLL that gets injected into the game. |
| `inject-ue.ps1` | **C** | Command-line injector (optional; the UI can inject by itself). |
| `ue5_dissect.lua`, other `.dll`s | support | Runtime/CE helpers — leave them where they are. |

**Requirements:** Windows 10/11 x64 *(on Linux, see [Running on Linux with Proton](#running-on-linux-with-proton))* · a running **UE4 / UE5 x64** game · **Cheat Engine 7.6+** *(only for Method B)*.

---

## Method A — Proxy DLL (recommended)

No Cheat Engine required. Windows side-loads our DLL when the game starts.

1. **Place one proxy DLL.** Copy a single file from `proxy\` into the game's **executable folder** (next to the game's `.exe`). **Start with `version.dll`.**
2. **Launch the game normally.** The proxy loads automatically and starts the pipe server in the background.
3. **Load a save / reach the main game world** so UE objects are populated in memory.
4. **Connect + scan.** Run `UE5DumpUI.exe` → **Connect** → **Start Scan**.
5. **Navigate & analyze.** Browse the `UObject` tree, find instances, drill into containers, export CE structures.

### Which proxy DLL?

- **`version.dll`** — works for most games. Try this first.
- **`dxgi.dll`** — use if the game launches but the UI **can't connect**: the EXE simply doesn't import `version.dll`. **Every D3D11/D3D12 UE game imports `dxgi`**, so it loads reliably.
- **`winmm.dll`** — a spare for when the `dxgi.dll` or `version.dll` file name is already taken by ReShade or another mod loader.
- **`dinput8.dll`** — last resort; few UE games load it.

> 💡 The UI's **Proxy Deploy** tab can scan your Steam library (or your drives), suggest the right proxy per game, and deploy it for you. See [Proxy Deploy](Proxy-Deploy).

### Modular builds (e.g. Satisfactory)

Some games ship the real executable under `Engine\Binaries\Win64\` instead of the game's own folder. Put the proxy **next to that actual `.exe`** (the **Proxy Deploy** tab detects this layout and places it automatically). *Verified on Satisfactory v1.2.3.1 / UE 5.6 with `version.dll`.*

### After updating UE5CEDumper

A proxy in a game folder stays at the release it was deployed from. After you update UE5CEDumper, close each game that loads a proxy, click **Update All** on the **Proxy Deploy** tab, and start the game again. A proxy from an older release may serve the old shared pipe, which the new UI does not connect to (see [Connecting to a game](#connecting-to-a-game)), and it lacks what the new release added to the DLL.

---

## Method B — Cheat Engine DLL injection

Use this when a proxy **can't** load — e.g. **EA app / Epic launcher** titles that restrict the DLL search path, or anti-tamper that blocks side-loaded DLLs. The scan itself works exactly the same once the DLL is inside the process.

1. **Attach.** Open **Cheat Engine 7.6+**, attach the game process, and **load a save first** so game data is in memory.
2. **Open the table.** Open `UE5CEDumper.CT`. Enable `init <== enable after process attached`, then enable `Inject DLL + Start Pipe Server`.
3. **Auto-scan.** The DLL locates GObjects / GNames / GWorld and detects the UE version & memory layout automatically. Give it a few seconds.
4. **Connect.** Run `UE5DumpUI.exe` → **Connect** (the scan from the `.CT` has already run).
5. **Navigate & analyze.** Same workflow as Method A.

> 💡 If you already work in Cheat Engine, the UI's **Tools** menu has two shortcuts that avoid loading the standalone `.CT`: **Install CE autorun Helper (every table, permanent)…** gives every CE table a `ue5_inject()` function, and **Add "Inject DLL" Record to Current CE Table** pushes a one-off inject record into the table you have open.

---

## Method C — Inject into a running game

No Cheat Engine, no proxy file, no game restart — but you repeat it every time you launch the game.

1. **Start the game** and load a save.
2. **Inject.** In `UE5DumpUI.exe`, open the **Proxy Deploy** tab → **Inject into running game…** → pick the game's process. The UI connects automatically once the DLL has finished its scan. If the game runs as Administrator, a UAC prompt lets the UI inject elevated, but Windows lets only a `UE5DumpUI.exe` that also runs as administrator connect to that game: start the UI as administrator first.
3. **Navigate & analyze.** Same workflow as Method A.

For scripting, `inject-ue.ps1` in the same folder does the same thing from the command line (`.\inject-ue.ps1` injects the single running UE game; `-List` lists them; `-ProcessId <PID>` picks one). Then click **Connect** in the UI.

x64 games only. Like any injection, it may be flagged by anti-virus, and kernel anti-cheat (EAC / BattlEye) blocks it — single-player / offline use only.

---

## Running on Linux with Proton

UE5CEDumper is a Windows program. [Gonzako](https://github.com/Gonzako) reported in [issue #522](https://github.com/bbfox0703/UE5CEDumper/issues/522) that it works with a game that Steam runs through Proton when the UI runs in the same Proton prefix as the game (the folder that holds that game's Windows environment). The maintainer has not tested it on Linux.

1. **Install [protontricks](https://github.com/Matoking/protontricks).** It runs a Windows program inside a game's Proton prefix.
2. **Start the game** and load a save.
3. **Start the UI in the game's prefix.** Run `protontricks-launch --appid <AppID> /path/to/UE5DumpUI.exe`. To find the game's App ID, `protontricks -l` lists your games and `protontricks -s <name>` searches for one.
4. **Inject.** Open the **Proxy Deploy** tab → **Inject into running game…** → pick the game's process, as in Method C above.

- A UI started in any other prefix does not see the game and cannot connect to it: each prefix has its own Windows processes and named pipes.
- Only Method C has been reported to work on Linux. Nothing is known yet about Methods A and B there.
- The Flatpak build of protontricks has no `protontricks-launch` command until you add the shell alias from the [protontricks README](https://github.com/Matoking/protontricks). It can also reach only the Steam installation folder by default: give it access to the folder that holds `UE5DumpUI.exe` with `flatpak override --user --filesystem=<PATH> com.github.Matoking.protontricks`, and do the same for the game's Steam library if that library is somewhere else.
- The logs (`%LOCALAPPDATA%\UE5CEDumper\Logs`) are inside the game's prefix, under its `drive_c/users/` folder.

---

## Connecting to a game

Each game that runs the DLL serves its own named pipe, `\\.\pipe\UE5DumpBfx_<PID>`. The toolbar's **Connect** looks for these pipes:

- **One game** — the UI connects to it at once.
- **Several games** — a **Connect to a game** window lists them, each by EXE name and PID, with its window title below. Pick one and click **Connect** (or double-click it). To switch games later, click **Disconnect**, then **Connect**.
- **No game** — the message starts "No game is running UE5Dumper". Start a game with a proxy deployed, or inject into a running one.

When the UI cannot connect, the message says why and what to do:

- **"PID N's pipe is up, but no connection to it came free in time."** Every connection to that game is taken, or the game is not responding (paused in a debugger, or suspended). The DLL serves six connections at once; this UI uses two, and each AI client's [MCP server](MCP-Server) one. When the game's log recorded them, the message names the programs that held the connections. Close one of them and connect again. A DLL from an older release may serve only three: **Update All** on the [Proxy Deploy](Proxy-Deploy) tab raises the limit.
- **"PID N runs as administrator (elevated) or under another Windows account, so Windows refused this UI its pipe."** Close `UE5DumpUI.exe` and start it as administrator, or start the game normally, then connect again.
- **Old UE5Dumper DLL** (a message box). A game runs the DLL of an older release, usually a proxy left in its folder. It serves the old shared pipe, `\\.\pipe\UE5DumpBfx`, which this UI does not connect to. Close the game, click **Update All** on the [Proxy Deploy](Proxy-Deploy) tab, and start the game again. When other games are running, such a game is a ⚠ line in the list that cannot be picked.

> 💡 An AI client such as Claude Code or Claude Desktop can read the game too, beside the UI and on its own connection: see [MCP Server](MCP-Server).

---

## Don't mix methods

Choose **one** method. Loading the DLL twice by accident is rare: **Inject into running game…** marks a game that already has the DLL ("already active; Inject will just Connect") and only connects to it, and the Cheat Engine table says the DLL is already loaded and serving.

If a second copy does get into a game — a proxy from the game folder and a copy injected later — the later copy takes over. Once its own scan is done, it shuts the earlier copy down and serves the game's pipe, and a Cheat Engine table that found the earlier copy usually keeps working. What the earlier copy held ends: god mode, movement and time changes, force-field and Fly holds, Teleport markers, value scans. If the UI was connected, it shows "Disconnected": click **Connect** again.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| **UI won't connect (proxy)** | Wrong proxy variant → try **`dxgi.dll`** (or **`winmm.dll`** if the `dxgi.dll` name is taken). Or the proxy isn't next to the *actual* exe → for modular builds place it in `Engine\Binaries\Win64\`. The **Loaded?** column in [Proxy Deploy](Proxy-Deploy) shows whether the DLL ever loaded. |
| **UI won't connect (CE)** | Confirm the game is attached and both the `init` and `Inject DLL` scripts are enabled; wait for the scan to finish before clicking **Connect**. |
| **Connect shows a message** | The message names the cause and the fix → see [Connecting to a game](#connecting-to-a-game). |
| **"Old UE5Dumper DLL" after updating** | A proxy from an older release is still in the game folder → close the game, run **Update All** on [Proxy Deploy](Proxy-Deploy), and start the game again. |
| **Empty / no objects** | **Load a save and reach the main game world** before scanning — engine objects aren't populated at the title/menu screen. |
| **EA / Epic launcher title** | Proxies don't load (launcher restricts the DLL search path) → use **Method C (inject)** or **Method B (Cheat Engine)**. |
| **GWorld not found** | A few games hide `GWorld` behind a decoy; the dumper tries to recover it automatically, but you can also start from **Object Tree** or the **Instances** tab. |
| **Linux: the game is missing from the Inject into running game… list** | The UI most likely runs in a different prefix from the game → start it with `protontricks-launch --appid <AppID> /path/to/UE5DumpUI.exe` (see [Running on Linux with Proton](#running-on-linux-with-proton)). |

---

## Next steps

- Full feature list, panels, and screenshots: **[Repository README](https://github.com/bbfox0703/UE5CEDumper#readme)**.
- Deeper guides (tips, export formats, technical notes): the repo's **`docs/`** folder.
- Let an AI client (Claude Code, Claude Desktop) read the game: **[MCP Server](MCP-Server)**.
