🌐 **English** · [繁體中文](Console-zh-TW) · [日本語](Console-ja-JP)

# Console

Discover and one-click invoke UFUNCTION(exec) console commands in Shipping builds — both the game's own developer commands and the engine's cheats such as fly, god and ghost (which often do nothing in Shipping; see below).

## What This Tab Does

The Console tab scans for UFUNCTION(exec) console commands and invokes them via ProcessEvent. Many games ship with curated debug entry points marked with the `exec` specifier; these are preserved in cooked Shipping builds (often inside UCheatManager subclasses), making them a ready-made cheat surface.

## Workflow

1. **Load**: Click **Load** to scan every UFunction and surface those with the FUNC_Exec flag (0x200). **Game Only** is off by default, so engine-side UCheatManager commands are included; tick **Game Only** to see only game-specific commands. **Game Only** is remembered between sessions. If the scan stopped at its function cap, the status line says so.
2. **Filter**: Use the text box to search commands by name or class (case-insensitive). Separate several keywords with spaces to require all of them. The box remembers keywords that found something and offers them as suggestions. Editing the keyword keeps your place: the row you selected stays selected and on screen. **Clear** empties the filter.
3. **Inspect**: The grid displays **Class** | **Command** | **Flags** | **Params** columns. Click a row to select it or hover for details.
4. **Invoke via grid**: Click **Run** on a row to run that row's command; the row becomes the selected one. **Run Selected** runs the selected row. Commands with parameters open the parameter dialog, which runs the command on a live object of the class or a subclass, looked up again at each **FIRE** (on the class default object when none is live); no-arg commands run directly. Each row also has:
   - **Live** — try to open a live object of the implementing class or a subclass in [Live Walker](Live-Walker). If none is live yet (common for UCheatManager subclasses until a PlayerController spawns), it opens in [Class Struct](Class-Struct) instead. On a subclass's object the command is inherited, so it is not in Live Walker's list, and the status line says so.
   - **AA(B)** — open the **Copy AA Script (Baked)** dialog, to bake the call into a Cheat Engine Auto Assembler script you can share in a table (see [AOBMaker Integration](AOBMaker-Integration)). It asks only for the command's arguments; a Blueprint function's local variables are not offered.
5. **Invoke via command line**: Type a command name in the input box (e.g. `fly`; a leading `/` is ignored, so `/fly` works too) and click **Run**. The name must match exactly (case-insensitive); if multiple classes share a name, the first match wins. Arguments typed after the name are not read: a command with parameters opens the parameter dialog.
6. **Monitor**: The 20 most recent invocations appear in the **Recent invocations** panel (bottom), each with an **OK** / **Err** badge, a time, the `Class::Command`, the result, and a **↻** button to replay it. Hover an entry for the full date and result. Replay needs the loaded list to still be there.

### One Command at a Time

The Console sends one command at a time. While a run is waiting for its result, the **Run** button beside the command box and **Run Selected** are disabled. A row's own **Run**, a **↻** replay, or a Debug Camera **Force On** / **Force Off** sends nothing and says `⏳ … was not sent — a Console command is still running. Wait for its result first.` A refused row **Run** leaves the selection on the row that is still running. A Debug Camera Force in flight refuses a run the same way.

If the game thread is busy (stalled, or the game is unfocused), a run can stop waiting before the command has run. The command then stays queued and runs when the game thread is free; its result ends with `— still queued: it will run when the game thread is free (not re-sent)`, and the Console does not send it again.

### Which Object a Run Uses

A no-arg run goes to a live object of the command's class or a subclass, or to the class default object when none is live. The status line names the object it used (`✓ <command>: <result> (instance 0x…) on <object> (<class>)`). It warns when a command that is not static had to run on the class default object, and when the only live object belongs to the Debug Camera.

After a run on a live object, the Console keeps using that object for the class (it "pins" it), so a stateful toggle such as ToggleDebugCamera turns off what it turned on; the status line then shows `(pinned 0x…)`. Before a pinned run the DLL checks that the address still holds an object of the same class. If the object is gone (freed, a level change), the Console looks the object up again once and shows `(re-resolved 0x…)`. **Load** clears the pins.

## Debug Camera Helper

When ToggleDebugCamera is found in the loaded list, a **Debug Camera** control row appears showing live state (**ON** / **OFF** / **Unknown**, or **Queued** while a toggle waits for the game thread) read from the CheatManager's DebugCameraControllerRef. The state shows **Unknown** until it is first read. Use:
- **↻**: Re-read the current state from memory
- **Force On**: Ensure debug camera is ON (idempotent — does nothing if already ON). It needs a live CheatManager: with none (UE 5 leaves it out of Shipping builds by default) nothing is sent, and the status line says so.
- **Force Off**: Ensure debug camera is OFF (idempotent — does nothing if already OFF)
- **Copy CE Script**: Generate a stateful CE Auto Assembler checkbox (tick = ON, untick = OFF) — same robust DLL path as Force On/Off, self-contained (it only needs `UE5Dumper.dll` injected, no helper Lua file), ships to AOBMaker if connected, else to the clipboard

The Debug Camera state tracking is necessary because ToggleDebugCamera is stateful (flips its own DebugCameraControllerRef: null → Enable, set → Disable); plain Run just toggles whatever state it's in, so "turn it off" is unreliable without reading the state first.

When the game thread is busy (stalled, or the game is unfocused), **Force On** is queued and runs when the game thread is free — don't press it again. **Force Off** instead reports that it did not complete: press it again once the game responds. The [Teleport](Teleport) tab's Debug Camera card has the same Force ON / Force OFF.

## Why Some Exec Commands Do Nothing in Shipping

Many UCheatManager commands (Fly, Ghost, God, Walk, Slomo, etc.) appear to invoke successfully (Result=0) but have no effect in a Shipping build. The command bodies are still there — what is missing is the **CheatManager object itself**. The engine only creates a live CheatManager when the game mode allows cheats (for example in a standalone game), and many shipped games never do. The UFUNCTION(exec) metadata is still in reflection, so the command can be found and invoked, but the call lands on the class's default object (CDO), which has no player or pawn to act on, so it returns without doing anything.

**What to do**: When you select an exec whose class name (or its parent class's name) contains "CheatManager", a warning bar shows:

> ⚠ On a Shipping build there is usually no live CheatManager, only its default object, so the engine's cheat commands report success (Result=0) but have no effect in game. Exec commands the game defines itself usually still work — use one of those to check that invoking works.

The bar cannot tell the build type, so it also shows on a Development build, where a CheatManager usually exists and these commands work. After a run, the status line also warns when the command ran on the class default object. To confirm that invoking works at all, try one of the game's own exec commands first (e.g. dev cheats declared in `BP_GameMode_C` or a custom subsystem). Tick **Game Only** to hide the engine commands. For god mode specifically, the **Teleport** tab's God Mode card does what `UCheatManager::God` does (it clears the pawn's `bCanBeDamaged`) without needing a CheatManager.

## Related

- [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props) for broader function discovery
- [Live-Walker](Live-Walker) to inspect instances
- [Class-Struct](Class-Struct) to view class definitions
- The **[Teleport](Teleport)** tab — cursor / marker-based movement (includes BugItGo interop when CheatManager teleport isn't available)
