🌐 **English** · [繁體中文](Console-zh-TW) · [日本語](Console-ja-JP)

# Console

Discover and one-click invoke UFUNCTION(exec) console commands in Shipping builds — both the game's own developer commands and the engine's cheats such as fly, god and ghost (which often do nothing in Shipping; see below).

## What This Tab Does

The Console tab scans for UFUNCTION(exec) console commands and invokes them via ProcessEvent. Many games ship with curated debug entry points marked with the `exec` specifier; these are preserved in cooked Shipping builds (often inside UCheatManager subclasses), making them a ready-made cheat surface.

## Workflow

1. **Load**: Click **Load** to scan every UFunction and surface those with the FUNC_Exec flag (0x200). **Game Only** is off by default, so engine-side UCheatManager commands are included; tick **Game Only** to see only game-specific commands.
2. **Filter**: Use the text box to search commands by name or class (case-insensitive). Separate several keywords with spaces to require all of them. The box remembers keywords that found something and offers them as suggestions. **Clear** empties the filter.
3. **Inspect**: The grid displays **Class** | **Command** | **Flags** | **Params** columns. Click a row to select it or hover for details.
4. **Invoke via grid**: Click **Run** on a row (or select it and click **Run Selected**) to invoke. Commands with parameters open a dialog; no-arg commands run directly. Each row also has:
   - **Live** — open the implementing class in [Live Walker](Live-Walker). If the class has no live instance yet (common for UCheatManager subclasses until a PlayerController spawns), it opens in [Class Struct](Class-Struct) instead.
   - **AA(B)** — open the **Copy AA Script (Baked)** dialog, to bake the call into a Cheat Engine Auto Assembler script you can share in a table (see [AOBMaker Integration](AOBMaker-Integration)).
5. **Invoke via command line**: Type a command name in the input box (e.g. `fly`; a leading `/` is ignored, so `/fly` works too) and click **Run**. The name must match exactly (case-insensitive); if multiple classes share a name, the first match wins.
6. **Monitor**: Recent invocations appear in the **Recent invocations** panel (bottom), each with a time, the `Class::Command`, an **OK** / **Err** badge, the result, and a **↻** button to replay it. Replay needs the loaded list to still be there.

## Debug Camera Helper

When ToggleDebugCamera is found in the loaded list, a **Debug Camera** control row appears showing live state (**ON** / **OFF** / **Unknown**) read from the CheatManager's DebugCameraControllerRef. Use:
- **Refresh (↻)**: Re-read the current state from memory
- **Force On**: Ensure debug camera is ON (idempotent — does nothing if already ON)
- **Force Off**: Ensure debug camera is OFF (idempotent — does nothing if already OFF)
- **Copy CE Script**: Generate a stateful CE Auto Assembler checkbox (tick = ON, untick = OFF) — same robust DLL path as Force On/Off, self-contained (it only needs `UE5Dumper.dll` injected, no helper Lua file), ships to AOBMaker if connected, else to the clipboard

The Debug Camera state tracking is necessary because ToggleDebugCamera is stateful (flips its own DebugCameraControllerRef: null → Enable, set → Disable); plain Run just toggles whatever state it's in, so "turn it off" is unreliable without reading the state first.

## Why Some Exec Commands Do Nothing in Shipping

Many UCheatManager commands (Fly, Ghost, God, Walk, Slomo, etc.) appear to invoke successfully (Result=0) but have no effect in a Shipping build. The command bodies are still there — what is missing is the **CheatManager object itself**. The engine only creates a live CheatManager when the game mode allows cheats (for example in a standalone game), and many shipped games never do. The UFUNCTION(exec) metadata is still in reflection, so the command can be found and invoked, but the call lands on the class's default object (CDO), which has no player or pawn to act on, so it returns without doing anything.

**What to do**: When you select an exec whose class (or a parent class) name contains "CheatManager", a warning bar explains this. Exec commands the game defines itself (e.g. dev cheats declared in `BP_GameMode_C` or a custom subsystem) usually still work — try one of those first to confirm that invoking works at all. Tick **Game Only** to hide the engine commands. For god mode specifically, the **Teleport** tab's God Mode card does what `UCheatManager::God` does (it clears the pawn's `bCanBeDamaged`) without needing a CheatManager.

## Related

- [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props) for broader function discovery
- [Live-Walker](Live-Walker) to inspect instances
- [Class-Struct](Class-Struct) to view class definitions
- The **[Teleport](Teleport)** tab — cursor / marker-based movement (includes BugItGo interop when CheatManager teleport isn't available)
