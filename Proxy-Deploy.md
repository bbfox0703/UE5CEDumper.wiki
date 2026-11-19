🌐 **English** · [繁體中文](Proxy-Deploy-zh-TW) · [日本語](Proxy-Deploy-ja-JP)

# Proxy Deploy

The **Proxy Deploy** tab lets you find UE games installed via Steam (or anywhere on your drives), deploy a proxy DLL to each game folder, and manage proxy updates across multiple games. This is the recommended method to inject UE5CEDumper into games without using Cheat Engine — just place the proxy DLL, launch the game normally, and connect the UI.

Because a proxy loads when the game starts, it also keeps, from that moment, the memory that the hook behind **Live Funcs**, Call Trace and function calls needs; a DLL injected later may find that memory already taken.

A line of text at the top of the tab ranks the ways to get the DLL into a game, best first: ① deploy a proxy DLL (this tab), ② **Inject into running game…** (see below), ③ the Cheat Engine routes in the **Tools** menu, ④ the standalone `UE5CEDumper.CT`.

## Quick Start

See [Quick-Start](Quick-Start) for build and installation basics. This page covers deployment after you have built (or downloaded) the proxy DLLs.

## The Main Workflow

### 1. Select a Proxy Type

At the top of the Proxy Deploy tab, choose which DLL to deploy:

| Proxy Type | When to Use |
|---|---|
| **version.dll** (recommended) | **Start here first.** Almost every Windows program loads version.dll, so it works with the most games. The proxy's start-up code only launches a background thread, which starts the pipe server once Windows has released the loader lock (the lock it holds while loading DLLs); the scan waits until you click **Start Scan** in the UI. Default choice. |
| **dinput8.dll** | Fallback when **version.dll** conflicts with an installer check or anti-tamper shim. Some games check that version.dll is the "real" Windows version before allowing save loads — if deploying **version.dll** causes the game to refuse to load saves or run, try **dinput8.dll**. Few UE games import it, so it is rarely the right pick. |
| **dxgi.dll** | For D3D11/D3D12 games whose main EXE imports *neither* **version.dll** nor **dinput8.dll** (e.g., some SQUARE ENIX or Bandai Namco titles). Since every D3D11/D3D12 UE game imports **dxgi.dll**, this proxy loads reliably when the other two don't. Does not apply to Vulkan/OpenGL-only games. |
| **winmm.dll** | A spare slot for when the **dxgi.dll** or **version.dll** file name is already *taken* by something else — ReShade commonly installs itself as dxgi.dll, and some games or mod loaders ship their own version.dll. A proxy only works if its file name is free. winmm.dll is importable by the same games as dxgi.dll; it reaches no game that dxgi cannot. |

The UI shows tooltips explaining each choice; hover to read more.

The **Suggest proxy** checkbox next to the radio buttons adds a **Suggested proxy** column to the game list (see [The game list](#the-game-list) below). The radio buttons are locked while an operation is running.

### 2. Scan for Games

Pick a **Source:** first:

- **Steam** — click the **Scan Steam** button. The UI will:
  1. Locate your Steam installation (via the registry or default path).
  2. Parse `libraryfolders.vdf` to find all configured Steam library folders.
  3. Walk `SteamApps/common/` to find UE game folders.
  4. Identify game executables and their `Binaries/Win64/` directories.
- **Scan Drives** — for games installed outside Steam (Epic, GOG, manual installs, etc.). Tick the drives to search, then click **Scan Drives**. **Refresh Drives** re-reads the drive list; **Cancel** stops the scan. Steam libraries and system folders are skipped.

When complete, the scan displays all detected games in the table. The **Status** column shows the state of the *selected* proxy type in that game:

| Status | Meaning |
|---|---|
| **NotDeployed** | None of our proxies is in the folder. |
| **DeployedCurrent** | Our proxy is there, same version as the source DLL. |
| **DeployedOutdated** | Our proxy is there, but a different (older) version. |
| **DeployedOtherType** | The selected type is absent, but another of our proxy types is deployed (the **Details** column says which, e.g. "Deployed as dxgi.dll"). |
| **OtherProxy** | A DLL with that name exists but belongs to another program. It is left alone. |
| **Unreadable** | A proxy-named file cannot be read (access denied, or held open), so whose it is cannot be told. It is never written or deleted. |
| **ErrorLocked** / **ErrorOther** | The last file operation failed — the game is probably running, or an unexpected error occurred (see **Details**). |

**Refresh** re-checks the deploy status of the games already listed. **Cancel operation** stops whatever long operation is running in the tab (scan, deploy, update, …); work already in flight finishes, and the result line reports what actually happened.

### 3. Select Games

By default, no games are selected. Use the buttons or checkboxes to choose which games to deploy to:

- **All** — select every game in the list.
- **None** — clear all selections.
- **Invert** — toggle the selection state of every game.
- Click individual checkboxes in the leftmost column to select one game at a time.

### 4. Deploy to Selected Games

With games selected, click **Deploy** to copy the proxy DLL to each game's `Binaries/Win64/` folder. The UI will show a summary when finished (e.g., "Deployed: 5 success, 0 failed").

Once deployed, the game's Status column shows **DeployedCurrent**, and the **Version** column shows the installed proxy version. The proxy DLL will load automatically the next time you run the game.

A game that already has a *different* proxy of ours is **skipped** (see **Details**), even with **Force Overwrite** ticked — two of our proxies in one folder never helps. To switch types, **Undeploy** first.

Two more checkboxes next to **Deploy** change what gets written. Both reset to off every time the app starts:

- **Use confirmed-working proxy** — for a ticked game that has *none* of our proxies (after a reinstall, say), deploy the type recorded as confirmed working for it instead of the selected one. Games without a record get the selected type.
- **Replace other tools' DLLs** — allow replacing a DLL that is *not* ours (ReShade, Special K, ASI loaders, a wrapper the game shipped). **Irreversible** — there is no backup, and the replaced file is gone.

## The game list

Besides **Game**, **Binaries Path**, **Status**, **Version** and **Details**, the list has two columns that help you judge whether a proxy really works:

- **Loaded?** — whether UE5Dumper was actually *seen* to load in that game: it checks for the game's own log folder under `%LOCALAPPDATA%\UE5CEDumper\Logs\`. **DeployedCurrent** together with "not observed" means the file is in place but the proxy never ran — try another proxy type or injection. A leading "shared · " means another listed game writes to the same log folder (same exe name), so the load shown may be that game's; "stale · " means the newest log there is older than the log retention window, so the load is an old one.
- **Suggested proxy** (when **Suggest proxy** is ticked) — the proxy to deploy, in this order: one confirmed working for this exe ("confirmed working"), your last pick for this game ("last used"), "injection" if you only ever injected into it, else the **version.dll** default with the other proxies the EXE can load listed as alternatives. A leading "shared · " means another listed game has the same exe name, so the exe's confirmed-working or injection record is not used. The column never changes your selection by itself.

## Update & Redeploy

### After updating UE5CEDumper

A deployed proxy stays at the release it was deployed from. After you update UE5CEDumper:

1. Close every game that loads one of our proxies. A running game holds its proxy file, and the update fails with "File locked (game running?)".
2. List the games (**Scan Steam** or **Scan Drives**) and click **Update All** (see below).
3. Start the games again.

Until then, each game keeps running the DLL of the older release. A proxy from an older release may serve the old shared pipe, which the new UI does not connect to: **Connect** then says "Old UE5Dumper DLL". It also lacks what the new release added to the DLL.

### Redeploying a Single Proxy Type

If you rebuild the proxy DLLs (via `build.ps1`), use **Deploy** again with **Force Overwrite** unchecked to skip games that already have the same version. Check **Force Overwrite** to replace them anyway, even if the version matches. **Force Overwrite** is remembered between sessions.

### Updating All Deployed Proxies at Once

Click **Update All** to scan every listed game's `Binaries/Win64/` folder and update any of your proxy DLLs (version.dll, dinput8.dll, dxgi.dll, winmm.dll) that are already deployed to the latest version built in the UI's `proxy/` directory. This is useful when you've rebuilt a new version and want to roll it out to all games at once without picking them individually.

The **Update All** workflow:

1. Finds the latest version of *every* proxy type you have in the UI's `proxy/` folder.
2. For each game, checks which of your proxy DLLs are already deployed.
3. Updates only the deployed proxies for each game (e.g., if a game has **version.dll** and **dinput8.dll**, it updates both independently). The update is independent of which proxy type radio button is currently selected. It never adds a type that is not deployed, and never replaces another program's DLL.
4. Skips proxies already at this version unless **Force Overwrite** is ticked.
5. Reports the number updated, already up-to-date, and failed ("Updated: N, up-to-date: N, failed: N").

**Update All** works on the games in the list, so scan first. A game you deployed to by hand is updated only once a scan lists it.

**Note**: A single deployed proxy of any type is normal and does *not* warn. If you accidentally deploy multiple proxies (e.g., both **version.dll** and **dinput8.dll**) to the same game, the **Details** column shows a warning — only one proxy activates at runtime, so this is likely a mistake. Use **Undeploy** to remove them, then deploy only the one you want.

### Removing a Proxy

Select games and click **Undeploy** to delete our proxy DLLs from the selected games' folders — *every* type (version / dinput8 / dxgi / winmm), not just the one selected above. The UI only deletes DLLs it recognizes as its own (by the ProductName in the DLL's version information); a DLL belonging to another program (a mod loader, another tool) is always left alone and reported instead.

### Leftover Proxy DLLs

Uninstalling a game through Steam leaves its folder behind when our proxy DLL is still in it, because Steam does not delete a file it does not own. The **Leftover proxy DLLs** box finds these:

- **Find leftovers** — scans your Steam libraries for folders that hold only our proxy DLL, plus any place our own logs show a proxy was deployed to. It only reports; it never deletes.
- **Report…** — writes a dry-run text file listing exactly what would be removed and what would be left alone, then opens it.
- **Delete checked (N)** — after a confirmation that lists the exact paths, moves the checked DLLs to the **Recycle Bin**, then removes the folders they leave empty. Rows start unchecked, and there is no select-all: tick each one yourself.
- **Open folder** — opens that leftover's folder.

## Inject into a Running Game (no proxy)

**Inject into running game…** loads `UE5Dumper.dll` into a UE game that is *already running* — nothing to install, no Cheat Engine, no restart, but you repeat it every launch. Pick the process, and the UI connects automatically once the DLL has finished its scan and opened its pipe; the result line counts the seconds while it waits (up to 45). If the game runs as Administrator, a UAC prompt lets the UI inject elevated, but Windows then lets only a UE5DumpUI started as administrator connect to the game, and the result line says so. x64 games only; single-player / offline use only (anti-cheat may block it). This is the route to try when no proxy loads.

A game that already has the DLL (a proxy, an earlier injection or the Cheat Engine table) is marked in the process list ("already active; Inject will just Connect"), and the UI connects to it instead of injecting again.

On Linux, the UI has to run in the game's Proton prefix, and only Inject has been reported to work there: see [Running on Linux with Proton](Quick-Start#running-on-linux-with-proton) in Quick Start.

### A proxy and a later injection

If a game still ends up with two copies of the DLL — a proxy from its folder and a copy injected later (with `inject-ue.ps1`, say) — the later copy takes over. Once its own scan is done, it shuts the proxy's copy down and serves the game's pipe, and a Cheat Engine table that found the earlier copy usually keeps working. What the earlier copy held ends (god mode, movement and time changes, force-field and Fly holds, Teleport markers, value scans), and a connected UI shows "Disconnected": click **Connect** again. When the proxy is out of date, **Update All** (or **Undeploy**) is the cleaner fix.

## When the Proxy Doesn't Load or Crashes the Game

If the UI can't connect to a game after deploying a proxy (or if the game crashes on startup):

1. **Check the Loaded? column and the logs**: the DLL writes its logs to `%LOCALAPPDATA%\UE5CEDumper\Logs\<game process>\`. If no folder appears for the game, the proxy never loaded.

2. **Switch proxy types**:
   - If **version.dll** doesn't connect or crashes → try **dxgi.dll**.
   - If the **dxgi.dll** name is already used by ReShade or another tool → try **winmm.dll**.
   - **dinput8.dll** only helps for the few games that load it.
   - The **Suggested proxy** column lists which proxies the EXE can load.

   Each proxy loads at a different point in the Windows loader sequence, so one that fails may succeed. To switch: select the games, click **Undeploy**, select a different radio button, and click **Deploy**.

3. **If no proxy works** (EA launcher, Epic Games Launcher, games with aggressive anti-tamper):
   - The game's launcher or anti-cheat may block proxy DLLs entirely.
   - Use **Inject into running game…** (above), or **Cheat Engine DLL injection**: use Cheat Engine to load and inject `UE5Dumper.dll` after the game is running. The DLL still detects the UE version and exposes the same pipe-based UI connection.
   - See [Quick-Start](Quick-Start) for the CE injection workflow (Method B).

## The Proxy Placement

The UI's `proxy/` subfolder contains the built proxy DLLs:

- `proxy/version.dll` — Deploy if chosen.
- `proxy/dinput8.dll` — Deploy if chosen.
- `proxy/dxgi.dll` — Deploy if chosen.
- `proxy/winmm.dll` — Deploy if chosen.

The **Source DLL:** label in the bottom-right corner shows the version of the selected type's source DLL.

When you click **Deploy**, the proxy is copied to the target game's `Binaries/Win64/` directory (the **Binaries Path** column shows the exact location). The UI handles the modular-build placement; you don't need to manually navigate there.

If the game is a modular UE build (e.g., Satisfactory, with separate `…-CoreUObject-Win64-Shipping.dll` modules), the real executable lives in `Engine\Binaries\Win64\` instead of the game's own folder. The scan finds that executable, and the proxy is placed next to it.

## Troubleshooting

| Issue | Solution |
|---|---|
| No games found after scan | Steam is not installed, or no UE games are in your Steam library. Verify Steam is running and check `SteamApps/common/` contains at least one UE game folder. For games outside Steam, use **Scan Drives**. |
| "Source DLL not found" error | The proxy DLL is missing from the `proxy\` folder next to `UE5DumpUI.exe`. Use a release zip, or run `build.ps1 -Target DLL` (builds the DLL and all four proxies). `-Target ProxyDLL` / `ProxyDinput8` / `ProxyDxgi` / `ProxyWinmm` build just one. |
| "File locked (game running?)" when deploying | The game is still running or a file is open. Close the game and any editor using that folder, then try again. |
| UI cannot connect after deploy | See "When the Proxy Doesn't Load or Crashes the Game" above. Check **Loaded?**, then try switching proxy types. |
| **Connect** says "Old UE5Dumper DLL" | The game runs a proxy from an older release. Close the game, click **Update All**, and start it again (see "After updating UE5CEDumper" above). |
| Multiple proxy DLLs warning in Details | You accidentally deployed two or more proxies (e.g., **version.dll** *and* **dinput8.dll**) to the same game. Click **Undeploy** to remove them, then redeploy only the one you want. |
| Game shows **OtherProxy** | Another program's DLL uses that name. Pick a proxy type whose name is free (e.g. **winmm.dll**), or tick **Replace other tools' DLLs** if you really want to overwrite it (irreversible). |
| Game crashes with deployed proxy | The proxy type may conflict with the game's loader. **Undeploy**, switch to a different proxy type, and deploy again. |

## Related Pages

- [Quick-Start](Quick-Start) — Build the proxy DLLs and set up the UI.
- [Home](Home) — Overview and feature guide.
- [Live-Walker](Live-Walker) — Browse running game objects in real-time.
- [Object-Tree](Object-Tree) — Navigate the game's class hierarchy.
- [Instances](Instances) — Find all instances of a specific class.

---
