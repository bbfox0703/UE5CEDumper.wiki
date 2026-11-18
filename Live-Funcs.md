🌐 **English** · [繁體中文](Live-Funcs-zh-TW) · [日本語](Live-Funcs-ja-JP)

# Live Funcs

Live ProcessEvent call profiler — perform an in-game action and see exactly which UFunctions fired, ranked so the causal entry point rises to the top.

## What This Tab Does

This is **behaviour-based** UFunction discovery. It hooks `UObject::ProcessEvent` and counts every UFunction the game dispatches during a **● Start** / **■ Stop** recording window. Where the Interesting Funcs tab scores functions by their *name*, this tab scores them by their *behaviour*: instead of guessing which function opens a shop, you actually open the shop, and the tab shows which UFunctions really fired. It finds game-specific functions whose names are unguessable, and ranks them so the function that *caused* the action floats to the top.

Starting a recording forces the game-thread ProcessEvent hook to install, so no prior invoke is needed — just open the tab and press **● Start**. Without a baseline, results are ranked by call count (highest first).

## Workflow

1. **Set Baseline**: press **● Start**, stand idle a few seconds, press **■ Stop**, then click **⚑ Set Baseline**. This captures an idle reference frame (the per-frame Tick/animation noise) and turns on **Diff vs baseline** mode. A line under the buttons then shows how many functions the baseline holds; it shows only while there is a baseline or **Diff vs baseline** is on. Pressing **⚑ Set Baseline** again replaces the baseline, and the Δ and NEW marks follow the new one. **Clear baseline** (shown while **Diff vs baseline** is on) drops it and returns to plain call-count ranking.
2. **Record the action**: press **● Start**, ALT-TAB to the game, perform exactly **ONE** action (open a shop, dash, attack), ALT-TAB back, press **■ Stop**.
3. **Read the diff**: rows that fired only during the action are tagged **NEW** (green) in the **Δ vs base** column, and rank first (then the biggest increases). **New/changed only** is on by default in diff mode, so everything that also fired at the same rate at baseline — the per-frame Tick noise — is hidden; untick it to see the full diff.
4. **Hide UI widgets**: opening a menu or shop *creates* its widget, so all of that widget's own methods fire at once and flood the list (tagged **UI** in the **Kind** column). Turn on **Hide UI widgets** to drop them — what remains is the persistent *opener* (living on a PlayerController, a UI-manager subsystem, or an interaction component).
5. **Hide events/delegates**: `On*` / callback functions (tagged **Event** or **Deleg** in the **Type** column) are reactions the engine fires *at* the game, not functions you call to *make* the action happen. Turn on **Hide events/delegates** to leave the imperative functions.
6. **Earliest first**: an action's entry point fires *before* the reactions it triggers, so turn on **Earliest first** (sort by the **Order** column, ascending) to float the true opener to the top. This is the causal, name-independent signal.
7. **Act**: click **Live** on a row to open that function in [Live-Walker](Live-Walker) on a live object of its class or a subclass (it falls back to Class Struct if none is live), where you can invoke it. If the object is of a subclass that inherits the function, Live Walker does not list it there, and its status line says so. **Name** copies the function name.

**The Fetch limit cuts the rarest functions first.** Only the top **Fetch limit** functions by call count are fetched (see Capture settings below). If more were recorded, the status line says `(showing top N of M by count)`, and adds `; a higher Fetch limit shows more` when raising the limit would bring rows back; in diff mode, the status line shows a `⚠ Capped fetch` warning instead, which also says what brings the cut rows back. Because the cut keeps the *highest* counts, a rare function can fall below it — and if the baseline itself was cut, the baseline line warns **⚠ PARTIAL baseline**: a row may then show as NEW just because it ranked below the cut while idle. Before trusting the top rows, raise the **Fetch limit** and record the baseline again; a shorter recording window also leaves fewer functions to compete for the rows. The filter only narrows the rows already fetched and cannot bring back ones below the cut.

## Finding periodic timer callbacks (idle window)

The workflow above finds the function behind a **one-off** action. The **inverse** finds a function that fires on a **repeating timer** — the callback driving a cooldown, a respawn, a damage-over-time tick, or a periodic AI decision.

1. Get into the state you want to inspect (e.g. stand in a damage-over-time area, or somewhere a value regenerates on a timer).
2. Press **● Start** and stand **idle for ~15–20 seconds** — long enough for the slowest timer of interest to fire at least 4 times.
3. Press **■ Stop**, then turn on **Periodic only**.

What remains are functions firing at a **regular cadence** outside the per-frame Tick band — tagged **Timer** in the **Kind** column, with the measured interval in the **Period** column. The tab measures each function's inter-arrival regularity: it needs at least 4 fires, a steady interval, and a period between about 40 ms and 30 s, so per-frame Tick (and irregular, input-driven functions) are filtered out.

**Limit:** only **UFUNCTION-bound** timers are visible (a Blueprint *Set Timer by Event / Function Name*, or a dynamic-delegate timer). A native C++ `SetTimer(this, &UClass::Method)` calls its callback directly and **bypasses ProcessEvent**, so it never appears here — the same fundamental limit as the rest of this tab.

## Capture settings

The settings above the baseline row decide what the next recording fetches and records. The **▾ Capture settings** button folds them away; folded, it reads **▸ Capture settings**, and the line beside it sums the settings up, for example `Fetch limit 512, min calls 1 · per-frame hidden`. A warning from a folded line still shows on that summary, shortly and in orange. The fold and the settings below are remembered across restarts.

The settings are disabled while a recording runs: a recording keeps the values it started with.

- **Fetch limit** (64 to 32768, default 512; the slider doubles at each step): how many functions **■ Stop** and **Refresh** fetch, highest call counts first. The lowest counts are cut first, and the function you are looking for often has a low count, so raise the limit when the status line says rows were cut. To see more after **■ Stop**, raise it and press **Refresh**.
- **Min calls** (1 to 32, default 1, which hides nothing): hides functions called fewer times than this. The value is read when you press **● Start**, so moving the slider later does not change the table on screen. It only hides rows: **⚑ Set Baseline** still uses every fetched row.
- **Hide per-frame** (off by default): the DLL leaves out the functions that fire every frame through the recording (Tick and the like: a gap of 40 ms or less, kept up for at least half the time the game was recorded). It does this before the Fetch limit, so the limit's rows go to the rarer functions instead of being cut. The status line says how many were left out. Your action's short bursts stay, even repeated; an action you hold for most of the recording counts as per-frame. Record the baseline with the same setting: a function left out of the baseline is not shown as NEW, and the status line warns when the two were recorded differently.

With the experimental features on, the section also holds the call-trace rows described next.

## Call trace, parameters and stacks (experimental)

With the experimental features on (the faint check box at the bottom of the **System** tab; its tooltip reads **Enable advanced experimental features**), the same **● Start** / **■ Stop** can also record a **call trace**: every call in order, with what called it, read afterwards in the [Call Trace](Call-Trace) tab. The capture settings then add:

- a trace row: the **Trace** check box, the trace **Buffer** (32 to 512 MB) with an estimate of how long it lasts, **Leave out per-frame**, the number of ticked functions, **Clear ticks**, and a line saying how much memory a buffer that fills costs;
- a row labelled **Parameters:** — how many functions are chosen for parameters, **Choose shown rows**, how many are chosen for a stack, the **Stack budget:** (**Standard** / **Low**, shown once a stack is chosen), **Clear**, and the snapshot **Buffer** (8 to 128 MB);
- estimate lines under it, and a one-line warning while native stacks are chosen (**Details** shows the whole text).

The table gains three check-box columns: **Trace**, **Params?** and **Stack?** (see the column table below). **Clear T/P/S**, on the capture settings' header line, unticks all three columns at once. **Clear ticks** and the **Parameters:** row's **Clear** each empty only their own row's choices. None of them can change while a recording runs.

After a **■ Stop** that kept a trace, the status line says how many records it kept, and **Open in Call Trace** appears on the header line. How to record a trace, what each setting trades, and how to read the result: [Call-Trace](Call-Trace).

> ⚠ Native stacks are read on the game's own thread and add to its frame time. Save first and choose few functions: an unforeseen case could stall or crash the game.

## Reading the results / Columns

| Column | Meaning |
|---|---|
| **Trace** | *(experimental)* Tick to trace only this function's calls and what they call. A tick follows the function by name, so it holds after the game unloads and reloads it. |
| **Params?** | *(experimental, needs **Trace** on in the capture settings)* Copy this function's parameters on each traced call, shown in Call Trace's **Parameters** and **Bytes** tabs. A row the DLL read as having no parameters has no box. |
| **Stack?** | *(experimental, needs **Trace** on in the capture settings)* Take this function's native call stack on each traced call, shown in Call Trace's **Call stack** tab. Choosing a function that fired every frame asks first, once per connection. |
| **Order** | Call-stream position of the function's *first* fire. Lower = earlier = more likely the entry point. |
| **Calls** | How many times the function fired during the window. |
| **Δ vs base** | **NEW** if it never fired at baseline, **+N** if it fired more than baseline, **-N** if less. Blank when unchanged, and outside diff mode. |
| **Kind** | **Timer** marks a periodic timer-cadence callback; **UI** marks a transient widget method. |
| **Type** | **Deleg** / **Event** / **Call** (BlueprintCallable) / **native** — derived from FunctionFlags. |
| **Class** | The class that owns the function. |
| **Function** | The UFunction name, with a mark beside it where one applies: **(unloaded)** — the game unloaded the function after it fired, and the name is the one it had at its first call; **(per frame)** — it fired every frame through the recording; **(address reused)** — another function used this address during the recording, so the count is both functions'. |
| **Params** | Parameter count and total size, e.g. `2 (16B)`; blank when there are none. |
| **Period** | The measured average firing interval (e.g. `325 ms`, `1 s`); blank when it fired only once. |

The three experimental columns show only while the experimental features are on. Their boxes are disabled while recording. After a disconnect, the ticks and choices are cleared, and the rows left on screen cannot be ticked until the next fetch.

The filter box narrows the list (case-insensitive; space = AND over function + class name) and remembers keywords that found something. **Refresh** re-fetches the counts without stopping — a live peek while recording, or a re-pull after Stop. **Clear** empties the result list and the filter (it does not stop a running recording). **Save .jsonl** saves the rows on screen to a JSON Lines file: a summary line, then one line per function, in the order the game first called it. The filter, the check boxes and **Min calls** decide which rows are saved, and the summary line records them; it is not available while recording. **Live**, **Name** and **ASM** are per-row actions: **ASM** opens the function's native code in Cheat Engine's disassembler through the AOBMaker CE plugin (see [AOBMaker-Integration](AOBMaker-Integration)), and an unloaded row has none. A red dot next to the filter shows while recording.

## Limits — what it can and can't see

The ProcessEvent hook only observes **reflected / Blueprint-dispatched** calls. A native C++ → native C++ call is **invisible** to it. If turning on **Hide events/delegates** empties the list, the action's real entry point is native (or the panel had not fully appeared yet — record straight through until it is on screen). This is the fundamental limit of behaviour-based discovery, not a bug.

For most UE games (Blueprint-driven gameplay) the action's function is found directly. Real example: one game opened its shop via a native C++ call, so only its Blueprint event callbacks (`On*`) were visible; another game's shop was a streamed menu level and surfaced cleanly.

## If the hook won't install

If **● Start** cannot install the hook, counts stay at 0 and the status line explains which of three cases it is. Each message begins as below:

- `ProcessEvent was located (vtable offset known) but the hook is not installed.` — either the trampoline could not be placed near it, or its address could not be resolved from a live object. Change to another map or scene and press **● Start** again (a level reload reshuffles memory and usually frees the space); if it persists, restart the game and re-inject. A proxy DLL loaded with the game keeps that space from the start, so this case is rarer there.
- `ProcessEvent is not resolved yet, and detection is still ARMED — this attempt changed nothing.` — either no scan has run in this process yet (a proxy DLL starts only the pipe server, so there is no object to read the vtable from), or a detected slot was rejected because the hook never fired. Run a scan, then press **● Start** again.
- `ProcessEvent detection FAILED on this game` — the vtable slot could not be determined, or a detected slot never fired and was rejected. Restart the game and re-inject; re-deploying the DLL will not help.

The `init-*.log` in `%LOCALAPPDATA%\UE5CEDumper\Logs\<game process>\` says which cause applied; each message names the log lines to look for. When the DLL gives no reason, the status line reads `No PE hook — counts stay 0. Change to another map/scene and Start again.` This is unrelated to whether the game is otherwise supported — the same game usually hooks fine in a fresh or differently-loaded process.

## Notes

Recording is opt-in and near-zero cost when idle; leaving the tab auto-stops any live recording ("Recording auto-stopped (left the tab). Re-open and Refresh to see counts."), and so does disconnecting from the game. This tab is pipe-only (no CE Lua / `.CT`).

## Related
- [Call-Trace](Call-Trace) — read the call trace a traced recording kept *(experimental)*
- [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props) — the name-based counterpart for function discovery
- [Live-Walker](Live-Walker) to invoke a found function on a live instance
- [Console](Console) for UFUNCTION(exec) command discovery
- [AOBMaker-Integration](AOBMaker-Integration) — what **ASM** needs
