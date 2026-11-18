🌐 **English** · [繁體中文](Call-Trace-zh-TW) · [日本語](Call-Trace-ja-JP)

# Call Trace

> ⚗ **Experimental tab** (off by default). It cannot record on its own: [Live Funcs](Live-Funcs) records the trace, and this tab reads it.

The **Call Trace** tab shows the call trace a Live Funcs recording kept: the UFunction calls the game made through `ProcessEvent` while you recorded, in order, as a call tree — what called what, on which object, on which thread, and how long each call took. For the functions you choose, it also shows their parameters at the call and after it, and their native call stacks.

[Live Funcs](Live-Funcs) tells you *which* functions fired and how often. Call Trace tells you *in what order*, *inside which call*, and *with which arguments*.

## What it is for

- Find which UFunction runs when you do something in the game, on which object, and what called it.
- See a function's parameters as the game passed them, decoded by type, at the call and after it returns.
- Get a chosen function's native call stack, and take a frame's address to Cheat Engine to dig further there.

## Recording a trace

1. Turn on the experimental features: the faint check box at the bottom of the **System** tab (its tooltip reads **Enable advanced experimental features**). The **Call Trace** tab appears beside **Live Funcs**, and Live Funcs shows its trace settings.
2. In **Live Funcs**, tick **Trace** in the capture settings and choose a trace **Buffer** size (see Trace settings below).
3. Optional, and recommended once you know roughly where to look: record once so the Live Funcs table has rows, then in that table
   - tick **Trace** on the functions to trace inside: only their calls and what they call are recorded;
   - tick **Params?** on the functions whose parameters you want;
   - tick **Stack?** on the functions whose native call stack you want.
4. Press **● Start**, do the action in the game, and press **■ Stop**. The status line says how many records the trace kept: `Trace: N records. Open it in the Call Trace tab.`, or `Trace: kept the last N of M records. …` when the buffer filled.
5. Click **Open in Call Trace**, or open the **Call Trace** tab. The tab reads the trace by itself. **Load trace** reads it on request, and **Cancel** stops a read in progress.

What a traced **● Start** records:

- **Functions ticked:** only the calls inside them, and what those calls call.
- **Nothing ticked, but functions chosen in Params? or Stack?:** only the calls of the chosen functions.
- **Nothing ticked or chosen:** every call. When the table has rows you could tick, Live Funcs first asks **Trace every call?**; the question is asked once per session.

A tick or a choice follows its function by name, so it still applies after the game unloads and reloads the function (a closed menu's functions, for example). A followed name that was never called while recording is listed after **■ Stop**, starting `Followed but never called while recording:`.

Good to know:

- Every new **● Start** in Live Funcs, traced or not, discards the previous unread trace and frees its memory in the game. Read a trace before the next Start.
- Once this tab has read a trace, the game's buffer is freed and the trace lives in this tab; **Load trace** then answers `The DLL holds nothing newer.` The trace on screen stays until the next one is read, also after the game disconnects. Export it to keep it.
- Leaving the Live Funcs tab stops a running recording. Switching to **Call Trace** in the middle of a recording therefore stops it, and the tab then reads what it traced.
- Turning the experimental features off discards an unread trace and frees its memory in the game. Once the **Call Trace** tab has been opened, the experimental features stay on until the UI restarts.

## Trace settings (in Live Funcs)

The settings are in Live Funcs' capture settings; the top of this tab shows a read-only copy of them (**Trace**, the buffer, **Leave out per-frame**), with the ticked functions and how many are chosen for parameters. A recording keeps the settings it started with: they are disabled while it runs.

- The trace **Buffer** — the slider on the trace row, 32 to 512 MB. The buffer is held in the game's memory from **● Start** until this tab has read the trace. When it is full, the newest calls overwrite the oldest, so **■ Stop** keeps the calls just before it: a larger buffer keeps a longer stretch, at the cost of the game's memory. Beside the slider, an estimate says how long the buffer would last if every call were traced, at the last recording's call rate; ticked functions and **Leave out per-frame** make it last longer. A line below says what a buffer that fills costs in memory: the game's part from Start, and this UI's part while it loads the trace and after (this UI's figures are a reference measured on the developer's PC, as the line says). The line turns orange when that is more than the memory free now, and Start still runs. If the game cannot spare the memory, Start is refused and says so.
- **Leave out per-frame** — leaves out of the trace the functions the previous recording found firing every frame (Tick and the like). What they call is still traced, and shows under their caller.
- The snapshot **Buffer** — the slider on the **Parameters:** row, 8 to 128 MB. It holds the parameter copies, and the stacks too. Every chosen function keeps the same number of calls; once its share is full, its newest calls overwrite its oldest. The line under the row estimates how many calls each chosen function keeps, and turns orange when the busiest choice keeps less time than the trace does. If the buffer would keep too few calls for each function, the line says that Start will be refused: choose fewer functions or a larger buffer. A per-second budget also limits the parameter copies; a grey note says how many calls a second it will skip. **Choose shown rows** chooses every row the filter and check boxes leave on screen (rows without parameters are left out).
- **Stack budget:** — **Standard** or **Low**, shown once a stack is chosen. A native stack costs far more than a parameter copy, so a per-second budget caps how many are taken. **Standard** takes at most 25 stacks a second for each chosen function and 50 a second in all; **Low** takes at most 12 and 25, for a slower PC or a game where a capture costs more. Within each second, the first calls get a stack until the budget is used up, so a lower budget leaves more calls without a stack and takes less of the game's time. Each stack keeps up to 16 return addresses. The estimate line says about how many stacks a second the budget will take and how much of the game's time a second that costs; it turns orange above 2 ms a second. The stack budget is not remembered: the UI starts at **Standard** every time.

> ⚠ **Native stacks run on the game's own thread.** The dumper reads the stack in software, inside the hooked call — not as a debugger capture like Cheat Engine's — and the time is added to the game's frame. Many captures in one frame make that frame longer, which shows as stutter. The walk is guarded against the cases foreseen, but an unforeseen case could still stall or crash the game: **save first, and choose few functions.** Choosing a function that fires every frame asks first (**Take stacks of a per-frame function?**), once per connection.

## The call list

The list shows the trace as a call tree: each call sits under the call that made it.

| Column | Meaning |
|---|---|
| **Time (ms)** | When the call started, in milliseconds from the first record kept. |
| **Duration (µs)** | How long the call took. `—` when it did not return within the kept part (it was still running at Stop, or was unwound by an exception). |
| **Thread** | The ID of the thread that made the call. |
| **Function** | `Class::Function`, indented under its caller, with **▸** / **▾** to expand or collapse it and the number of calls made inside it in parentheses. The call of a ticked function, where a scoped trace starts, is shown in bold. Marks: **(p)** — the call carries a copy of its parameters; **(s)** — it carries its native stack; **(unloaded)** — the function was gone when the trace was read, and is named from its first call; **(address reused)** — another function used this address during the recording. |
| **Object** | The object the function was called on. An object that no longer holds what it held at the call shows as its address, dimmed. |

Drag a column's edge, or the edge of the detail pane, to resize it; the widths are remembered.

Above the list:

- **Expand all** / **Collapse all** open or close the whole tree.
- The filter box (`Filter calls (space = AND)`) finds calls by function, class or object; every word must match. The list then shows only the matching calls. Select one and click **Show in tree** to see it in the tree, with its callers opened above it. A filter that matches too many calls says `(capped)`: narrow it.
- **Only calls with parameters** lists only the calls that carry a parameter copy, with the filter box empty or not.
- **Export .jsonl** writes every call in order, with its caller, and the parameters of the chosen calls. **Export CSV** writes the calls as a table. **Export parameters CSV** (when the trace took parameter copies) writes one row per parameter of every call whose parameters were copied; its `seq` column joins those rows to the calls CSV. Native stacks are not exported.

After a load, the status line starts with `N calls over S s.` and adds what applies: the buffer filled and wrapped (so the trace is the end of the recording); calls that began before the kept part; records left out as the buffer wrapped; what was traced (inside ticked functions, only the chosen calls, or every call); per-frame functions left out; functions no longer loaded when the trace was read; the share of calls with no name; and how many calls carry parameters or a stack, and how many the budget left without.

## The detail tabs

Select a call to see it in the pane on the right. Its addresses follow the toolbar's **Address:** setting.

### Call

What ran and where its code is, on what, when, and for how long:

- the function, and the address of its UFunction object (the function's data, not its code);
- for a native function, its native entry as a Cheat Engine address (`"Game.exe"+RVA`); a Blueprint function is marked as running in the interpreter;
- the object it was called on (name, class and address), the thread, the start time, the duration, and how many calls were made inside it;
- under `Called from (outermost first):`, the chain of callers — the call stack at the UFunction level.

### Call stack

For a function chosen in **Stack?**: the native return addresses above the call when it was made, nearest first (row **#** 0). The columns are **#**, **Address**, the **Copy** and **ASM** buttons, and **Where**.

- **Where** names a frame when it can: the dumper's ProcessEvent hook (inside an enclosing traced call), `UObject::ProcessEvent`, the native entry of a UFunction, or the Blueprint interpreter (`UObject::ProcessInternal`). Any other frame shows as an offset into the function that holds it (`+0x… into the function at "Game.exe"+RVA`), or says why nothing is known.
- **Copy** puts the frame on the clipboard as Cheat Engine writes it, `"module"+RVA`, whatever the **Address:** setting. That form still names the same code after the game restarts. An address outside every module is copied as it is.
- **ASM** opens Cheat Engine's disassembler at the frame through the AOBMaker CE plugin (see [AOBMaker-Integration](AOBMaker-Integration)). It works only while the game the trace was read from is still connected: an absolute address belongs to one run of the game.
- Notes above the rows say why a call has no stack (not chosen, over the budget, written over since, or the walk faulted or was not made). They also say when the stack goes deeper than the frames kept, when only the caller's return address was taken, and when a frame without unwind data makes the frames after it doubtful. The last note says what the capture cost; that time is inside the call's duration.

### Parameters

For a function chosen in **Params?**: one row per parameter, with a struct's members under it. The columns are **Parameter**, **Kind**, **At the call** and **After the call**.

- **Kind** is `in`, `const_ref`, `out`, `in_out` or `return`. A copy after the call is taken for functions that may have outputs, so their out parameters and return value show in **After the call**.
- **≠** marks a parameter whose bytes changed during the call.
- A small mark beside a value says how far to trust it: `now` — it names what is at that address now, which may not be what was there at the call; `gone` — the address holds no live object now; `header` — only a string's or a container's header was copied, not its data; `hex` — a type the decoder does not read.
- The raw copies show under the rows, as the DLL took them.
- Notes above the rows say why a call has no values (not chosen, over the budget, written over since) or qualify the ones it has (recorded alone outside every ticked function; a per-frame function the trace leaves out; a parameter block larger than its slot; no layout for that load of the function, so raw bytes only).

### Bytes

The same parameter copies, read for you. **8-byte segments** cuts each copy into 8-byte segments and reads each one: the two 32-bit halves as unsigned, signed and float (`u32_lo`, `u32_hi`, `i32_lo`, `i32_hi`, `f32_lo`, `f32_hi`); the whole segment as a double (`f64`); and the whole segment as a 64-bit address with the byte order already swapped, ready to paste into Cheat Engine (`address`). Every reading is little-endian, as the game wrote the bytes. When the function's layout was read, the last column (`params`) names the parameters each segment holds. **Raw** shows the copies as hex, one line per copy.

- **Copy CSV** copies the segments as CSV: a header line, then one line per segment, ready for a spreadsheet. Its `copy` column says which copy a segment is from (`at_call` or `after`).
- **Copy raw** copies the raw view as it is shown.

The status line says whether the copy arrived. If it did not, do not paste: the clipboard still holds what was there before.

## What it cannot see or do

- **Calls that skip `ProcessEvent`**: native C++ calling native C++, or a Blueprint calling a native function directly. The same limit as Live Funcs.
- **Names for most native frames**: only the dumper's hook, `ProcessEvent`, a UFunction's native entry and the Blueprint interpreter are named; the rest show as module + offset.
- **Pausing, stepping or changing the game**: it only watches. Use Cheat Engine or a debugger for that.
- **Every stack or parameter copy**: the per-second budgets keep the first calls of each second, and **Low** halves the stack budget.
- **The start of a long recording**: once the buffer is full, the oldest calls are overwritten.
- **Objects as they were at the call**: object names are read when the trace is read, so an object that is gone by then shows only as its address.

It works in games where the dumper can be loaded; games with anti-cheat are out of scope, as for every other feature.

## Related
- [Live-Funcs](Live-Funcs) — records the trace, and finds which functions fired and how often
- [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props) — find functions by name instead
- [AOBMaker-Integration](AOBMaker-Integration) — what **ASM** needs
