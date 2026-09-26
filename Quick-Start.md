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
```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File build.ps1 -Mode Publish -Clean
```
Output lands in `dist\`. *(Needs Visual Studio 2026 / MSVC 19.50 — the version it is built and tested with; older versions are not tested — plus CMake 3.25+, Ninja, .NET SDK 10.)*

Either way you get:

| File | Used for | Purpose |
|------|:--------:|---------|
| `UE5DumpUI.exe` | all | The GUI you connect with. Keep the support `.dll`s next to it. |
| `proxy\version.dll`, `proxy\dxgi.dll`, `proxy\winmm.dll`, `proxy\dinput8.dll` | **A** | The four proxy variants — you copy **one** into the game folder. |
| `UE5CEDumper.CT` | **B** | Cheat Engine table that injects the DLL and starts the pipe server. |
| `UE5Dumper.dll` | **B**, **C** | The DLL that gets injected into the game. |
| `inject-ue.ps1` | **C** | Command-line injector (optional; the UI can inject by itself). |
| `ue5_dissect.lua`, other `.dll`s | support | Runtime/CE helpers — leave them where they are. |

**Requirements:** Windows 10/11 x64 · a running **UE4 / UE5 x64** game · **Cheat Engine 7.6+** *(only for Method B)*.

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
2. **Inject.** In `UE5DumpUI.exe`, open the **Proxy Deploy** tab → **Inject into running game…** → pick the game's process. The UI connects automatically. If the game runs as Administrator, you get a UAC prompt to inject elevated.
3. **Navigate & analyze.** Same workflow as Method A.

For scripting, `inject-ue.ps1` in the same folder does the same thing from the command line (`.\inject-ue.ps1` injects the single running UE game; `-List` lists them; `-ProcessId <PID>` picks one).

x64 games only. Like any injection, it may be flagged by anti-virus, and kernel anti-cheat (EAC / BattlEye) blocks it — single-player / offline use only.

---

## Don't mix methods

If a proxy DLL is in the game folder, **do not** also inject `UE5Dumper.dll` (with CE or with Method C). The DLL detects a duplicate instance and skips auto-start to prevent conflicts. Choose **one** method.

---

## Troubleshooting

| Symptom | Fix |
|---------|-----|
| **UI won't connect (proxy)** | Wrong proxy variant → try **`dxgi.dll`** (or **`winmm.dll`** if the `dxgi.dll` name is taken). Or the proxy isn't next to the *actual* exe → for modular builds place it in `Engine\Binaries\Win64\`. The **Loaded?** column in [Proxy Deploy](Proxy-Deploy) shows whether the DLL ever loaded. |
| **UI won't connect (CE)** | Confirm the game is attached and both the `init` and `Inject DLL` scripts are enabled; wait for the scan to finish before clicking **Connect**. |
| **Empty / no objects** | **Load a save and reach the main game world** before scanning — engine objects aren't populated at the title/menu screen. |
| **EA / Epic launcher title** | Proxies don't load (launcher restricts the DLL search path) → use **Method C (inject)** or **Method B (Cheat Engine)**. |
| **GWorld not found** | A few games hide `GWorld` behind a decoy; the dumper recovers it automatically, but you can also start from **Object Tree** or the **Instances** tab. |

---

## Next steps

- Full feature list, panels, and screenshots: **[Repository README](https://github.com/bbfox0703/UE5CEDumper#readme)**.
- Deeper guides (tips, export formats, technical notes): the repo's **`docs/`** folder.
