🌐 **English** · [繁體中文](Live-Walker-zh-TW) · [日本語](Live-Walker-ja-JP)

# Live Walker

The **Live Walker** tab is the core object browser for UE5CEDumper. It lets you navigate from the live game world (GWorld or GameEngine) into individual UObjects, inspect their fields, edit values in real-time, and export pointer chains to Cheat Engine for further analysis.

## Starting Your Walk

The **Live Walker** tab opens empty. To begin browsing:

1. Click **Start from GWorld** to list the top-level objects in the live game world, or click **Start from GameEngine** to root the walk on the engine object (UEngine) and drill into GameInstance / GameViewport / World. (AOB export is not available from the GameEngine root; exports use a direct address.)
2. After loading, the **Breadcrumb** row at the top shows your current path. Click any breadcrumb link to jump back to that level.
3. The **Field Grid** below displays every property of the current object: offset, name, type, current value, hex representation, address, and — for pointers — the target address (**[Ptr]**). Click a column header to sort.

Many other tabs also open objects here: **Open in Live Walker** in [Object-Tree](Object-Tree), a hit in [Instances](Instances) or [Value-Search](Value-Search), and so on.

### The Address Box

To jump directly to an object by address, type or paste an address in the **Address (hex or module.exe+offset)** box and press **Go** (or Enter). Addresses can be:
- Hex, with or without `0x` (e.g., `0x7FFF1234` or `7FFF1234`)  
- Module-relative notation (e.g., `game.exe+1A2B3C`). The quoted form Cheat Engine copies, like `"Game.exe"+1A2B`, is accepted too, including module names with spaces.

### Back / Forward

**Back** returns to the previous object and **Forward** re-enters the one Back just left, like a browser; both restore the rows you had selected and the scroll position. Shortcuts: Alt+Left / Alt+Right, mouse buttons 4 / 5, or the Browser Back / Forward keys (only while the tab is on screen). Navigating somewhere new clears the forward history.

### Outer / Parent Navigation

If the current object has an **Outer** (the UE concept of a parent container), an **Outer:** row appears below the main object info header. Click the Outer link or the **Parent ↑** button to navigate to it.

To find the *logical* owner of a runtime-spawned object (whose Outer is /Engine/Transient), click **Find Refs**. This scans all UObjects for ones pointing to your current object (object-pointer fields and array elements, including inside structs) and lists them in a **References to …** panel with **Reference Path**, **Owner Class**, **Field Type** and **Owner Addr** columns. Click **Open** on a row to navigate to that owner, or **✕** to hide the panel.

**🔗 Related** opens the current object in the [Related](Related) tab — its components, GAS AbilitySystemComponent → AttributeSets, Controller↔Pawn.

### The object header

The header shows the current object's class, name and address, followed by small buttons: **HEX** (open the address in CE's hex view, via AOBMaker), **Addr** (copy the CE address), **Name**, **Class** (copy the object / class name) and **AA** (see [AA Script](#aa-script-auto-assembler) below). The **Outer:** row has the same **HEX** / **Addr** / **Name** / **Class** buttons for the Outer object.

## Navigating Into Fields

Every field can be:
- **Drilled** via pointer: click the **→** button to follow an ObjectProperty (pointer) and inspect the target object.
- **Opened** as a struct: click the **{}** button to show a StructProperty's child fields.
- **Listed** as array/container: click the **[]** button to view all elements of a TArray, TMap, or TSet.

After drilling into a field, a new breadcrumb entry is added so you can navigate back.

## Editing Values

Double-click the **Value** cell of a numeric (int / float / double, all sizes), **bool** or **enum** field to edit it; bool fields offer a true/false dropdown. Press Enter to write the value into the game, Escape to cancel. Auto-refresh pauses while you edit, and pressing **Refresh** while typing writes the typed value first. After a bool edit the field is read back: if the game immediately changed it again, the status line warns that it "may be recomputing this field". Pointers, structs, strings, containers and guessed rows cannot be edited.

## Searching Fields

The **Search fields...** box highlights matching fields in the grid. It matches the field name, type, value and pointed-to class (case-insensitive); several space-separated terms must all match. The **▲** / **▼** buttons jump between matches (wrapping around), and the match count is shown next to them. The box remembers up to 8 keywords that found something this session. It clears when you navigate to a different object (drill-down / Back / Parent) but is kept across tab switches and refreshes.

## Field-Level Operations

Each field row includes quick-action buttons, grouped in three columns:

| Column | Button | Action |
|--------|--------|--------|
| **Addr** | **Addr** | Copy the field's memory address to clipboard |
| | **HEX** | Jump to that address in CE's hex view (via AOBMaker plugin) |
| | **+CE** | Add the field to CE's address list as a typed memory record, labelled with the field name (via AOBMaker) — then use CE's "Find out what accesses this address" |
| **Name** | **Name** | Copy the field name to clipboard |
| | **inst** | List live instances of the pointed-to object's class in the [Instances](Instances) tab (the search runs automatically; object-pointer fields only) |
| **Ptr** | **Ptr** | Copy the pointer target address (pointer fields only) |
| | **HEX** | Open the pointer target in CE's hex view (via AOBMaker) |
| | **+CE** | Add the pointer target to CE's address list as an 8-byte hex record (via AOBMaker) |

The **HEX** and **+CE** buttons are disabled while the AOBMaker plugin is not connected.

When the experimental **Class Pivot** tab is enabled, right-clicking a field also offers **Pivot this property…** (see [Class-Pivot](Class-Pivot)).

## Auto-Refresh

Toggle **Auto** to periodically re-read the current object's fields from game memory at a configurable interval (default 10 seconds, 6–60). A live countdown shows the next refresh time. If the first refresh takes longer than the interval, the minimum is raised automatically. Useful for watching values change in real-time during gameplay. **Refresh** re-reads once.

## Bookmarks

Save your navigation position to one of **8 numbered slots** so you can jump back to it later. Click the **★** button to enter bookmark-save mode, then click a slot (1–8) to store the current object, selected rows, and scroll position (click **★** again to cancel). Bookmarks are remembered **per game** and reload automatically the next time you connect to the same game. If a bookmarked row no longer exists (for example after a game update), loading it selects the first of its rows that is still there, or else stays at the top. Right-click a slot → **Clear this bookmark** to clear one; **✕** clears all bookmarks for this game.

## Exporting to Cheat Engine

Live Walker exports your field paths to Cheat Engine in multiple formats. While **Copy CE XML**, **Copy CE Field** or **Export CSX** is still resolving the object graph, a **Cancel** button appears; cancelling leaves the clipboard and file untouched.

### Copy CE XML

Click **Copy CE XML** to copy the entire pointer chain from your root (GWorld or GameEngine) down to all fields of the current object as a hierarchical Cheat Engine XML structure. This creates nested entries in CE's address list so you can organize the walk visually and watch nested structures. Paste into CE by right-clicking the address list and selecting **Paste** (or Ctrl+V).

### Copy CE Field

When you select one or more individual fields (Ctrl/Shift-click to multi-select), **Copy CE Field** (or **Copy CE Fields (N)** when several are selected) exports just those field(s) with automatic pointer drilling. A single-field export includes:
- The full pointer-chain address record from your walk root to that field
- The field itself as the leaf entry
- Up to **Drill Depth** levels of child fields (if the field is a pointer to an object or an inline struct)

This is more surgical than **Copy CE XML**: you get a focused structure for one value rather than the entire object. Multi-field exports create one entry per selected field at the same level, useful for batch-exporting related fields.

### +CE Field (flat)

With fields selected, **+CE Field (flat)** pushes them straight into CE's address list as typed memory records (via AOBMaker) — the multi-select form of the per-row **+CE** button. It is flat (one record per field); use **Copy CE Field** for the pointer-chain layout. Disabled while AOBMaker is not connected.

### Export CSX and Export .h

**Export CSX** saves a CE Structure Dissect script (`.csx`). Pick the format from its dropdown: **CSX — Pre-CE 7.7 (Byte)** exports a bit-field bool as a whole byte, **CSX — CE 7.7+ (Binary bitfields)** as a real bit switch. **Export .h** saves a C++ SDK header for the current class.

### AA Script (Auto Assembler)

Click **AA** in the object-info header to generate a Cheat Engine AA (Auto Assembler) script that registers the current object as a CE symbol. If the AOBMaker CE plugin is connected, the script goes straight into CE's address list; otherwise, it is copied to the clipboard. On a GWorld-rooted path the script walks GWorld → … → this object when it is enabled, so it keeps working after a game restart (AOB-anchored when the **AOB** option is on). From any other root it uses a fixed absolute address, which breaks on restart.

For functions in the **Functions** grid at the bottom, see [Functions Grid](#functions-grid-collapsible).

## Options: Controlling Export Behavior

> 📖 **Full reference:** every item in this menu *and* in the toolbar **⚙ Options** flyout is documented one by one on the **[Options & CE Export Options](Options-and-CE-Export-Options)** page.

The export options are in the **Options** dropdown on the Live Walker toolbar. They control **Copy CE XML** and **Copy CE Field** (not what you see while browsing):

| Option | Effect on CE XML / CE Field Export |
|--------|-------|
| **Append +Offset** | Include each entry's field offset (hex) in its Description — e.g., "AbilitySystemComponent (7E0)". Helps you orient yourself in the CE address tree. Off = name only. |
| **Append +Type** | Include each entry's class / struct / element type in its Description — e.g., "AbilitySystemComponent (LSAbilitySystemComponent)" or "[0] (ShieldAttributeSet)". Clarifies which struct or object type each entry represents. |
| **AOB** | Use the AOB (Array of Bytes / pattern-scan) symbol to anchor the export's root address instead of a hardcoded hex value. Only available when the root is GWorld (not GameEngine) and an AOB symbol exists. Exports survive game restarts if the AOB pattern holds. |
| **Collapse chain** | Fold the multi-hop pointer path from GWorld→…→target into a single CE multi-level-pointer entry (base + offsets list). Keeps the target field and its drill-down untouched; only the spine collapses. Produces flatter, more readable CE structures. |
| **Flatten GAS attributes** | Special handling for GameplayAttributeData structs: their BaseValue and CurrentValue children are promoted to sibling leaf entries (e.g., "HealthPoint ▸ BaseValue") instead of nested under the struct. Reduces nesting for GAS-heavy games. |
| **Flatten primitive-leaf structs** | The same flattening for any struct made only of plain values (int / float / bool / enum), e.g. a Vector or Rotator. |
| **Flatten leaf records (names/strings)** | The same again, but FName and FString fields also count as plain values — e.g. a save-data record, including records inside a TMap / TArray. |
| **Record Colors…** | Pick the text colors that tell flattened records apart in CE (even / odd element). |
| **Collapse single-leaf pointers** | A pointer whose target has only one watchable value becomes one "Pointer ▸ Field" record instead of a folder with a single child. |
| **Dedup shared objects** | On by default. A shared object (one that multiple fields point to, or a back-reference) is expanded ONCE and shown as "(shared)" on later references. Prevents exponential blowup when drilling a dense object graph (e.g., World). Off = expand every reference fully (can be huge at high Drill Depth). |
| **Skip system components** | On by default. Exclude system/engine asset fields (Widgets, Sounds, Textures, Materials, Particles, Niagara, AnimInstances) from recursive drill-down only — top-level fields you select are always kept. Produces leaner exports focused on gameplay data. |
| **Guess?** | Fill gaps between known UPROPERTY fields with heuristic guesses for likely native (non-reflected) C++ members. Guessed rows are shown dimmed and cannot be edited. Useful for finding unregistered fields but can be noisy. Off by default; it switches itself on when an object has a memory layout but no reflected fields. |

## Main Options: Walk Behavior

The main toolbar includes additional options that affect how Live Walker fetches and displays data. Access them via the **⚙ Options** button in the top toolbar:

| Option | Effect |
|--------|--------|
| **Array Limit** | Cap on elements for inline TArray preview (2^N, range 2–16384, default 2^7 = 128). Larger arrays are still listed, but only this many elements are read into memory. Increase for huge arrays but watch memory usage (a warning appears at 256 and above). |
| **Preview** | How many of a struct's sub-fields are shown inline in the **Value** column (0–6, default 2; 0 = off). |
| **Collapse Pointer Nodes** | When on, pointer/array/container group folders in CE XML exports show the "Hide children" option so CE collapses them by default. Does not affect drilling in Live Walker itself. |
| **Drill Depth** | Max pointer-drilling depth for CSX export and Copy CE XML/Field (0–8, default 0 = flat; 1–4 normal; 5–6 deep with exponential output growth). Each extra level multiplies export size because every ObjectProperty hit fans out to its own field tree. The value turns amber/red at high depth to flag the size impact. |
| **Locate in GWorld depth** | Breadth-first search depth limit (1–32, default 7 hops). Larger finds deeper targets but slower. The **Deep (nested containers)** checkbox below it also follows object pointers inside struct-array / set / map elements. |

## Locate in GWorld / GameEngine (Forward Search)

When you've found an object via [Value-Search](Value-Search), [Instances](Instances), [Object-Tree](Object-Tree) (right-click) or other tools and want to understand its place in the game hierarchy, use their **Locate** commands to find the shortest pointer path from GWorld (or GameEngine) down to it. The result opens here in Live Walker:

- **Locate in GWorld**: Breadth-first search from GWorld with a configurable depth limit (default 7 hops). Finds most world actors, components, and their owned sub-objects. Respects the **Locate in GWorld depth** option (raise it in the main toolbar's **⚙ Options** flyout if a deep object isn't found, or tick **Deep (nested containers)**).
- **Locate in GameEngine**: Searches from the live UGameEngine singleton instead. Reaches engine singletons, GameInstance, LocalPlayer, and engine subsystems that GWorld can't reach. Use this for engine-layer objects and fallback when GWorld locate fails.

If no path is found, an amber banner in the field-grid area explains why (not reachable, search deadline hit, or an error), so a failed locate does not look like an empty tab.

## Functions Grid (Collapsible)

Below the field grid, a **Functions** section lists every UFunction (method) on the current object's class. Click to expand and see each function's **Name**, **Return** type, **Params** (count and byte size) and **Address**.

Each function row offers:
- **INV**: Generate a self-contained CE AA (Auto Assembler) Lua script that calls this function through the DLL (ProcessEvent) and push it into CE — no helper file needed. Functions with input parameters pop up a CE form so you type the values at runtime. Needs the AOBMaker plugin (disabled otherwise — use **AA(Baked)**).
- **PIPE**: Invoke the function right now from the UI, over its own pipe to the DLL (CE is not involved). A dialog lets you fill the parameters, fire the call and read the **decoded return value** — the place to test a call.
- **AA(Baked)**: Copy an AA script with the parameter values you enter baked in, so enabling the CE record fires the call once with those values — no runtime form, and small enough to share. It needs `ue5_invoke_helper.lua` embedded in your .CT (**Table → Add File...**; get the file from **Tools → Export CE Helper Lua File...**).

INV and AA(Baked) scripts do not show the return value unless you set `UE5_DEBUG=1` in CE's Lua console (AA(Baked) also has a **Verify return value** option in its dialog).

The grid is filtered by the **Filter by name...** box (substring match on the function name, case-insensitive; **Clear** resets it). The count of shown functions appears next to it, and a note appears there when AOBMaker is not connected (AA Script export then falls back to the clipboard).

## Key Differences: Copy CE XML vs. Copy CE Field

| Aspect | Copy CE XML | Copy CE Field |
|--------|-----------|----------------|
| **Scope** | Entire object from walk root | Selected field(s) only |
| **Drill-down** | All nested children (respects Drill Depth) | Up to Drill Depth levels in child fields only |
| **CE Structure** | Hierarchical tree (root → breadcrumbs → fields) | Flat or focused on the selected field path |
| **Use Case** | Exploration / navigation in CE | Targeted export of specific values to monitor |

## Related Pages

- [Options & CE Export Options](Options-and-CE-Export-Options) — per-item reference for the ⚙ Options flyout and the CE Export Options menu
- [Instances](Instances) — Find all objects of a given class
- [Value-Search](Value-Search) — Hunt for values across memory
- [Related](Related) — An object's components, ASC / AttributeSets and Controller↔Pawn
- [AOBMaker Integration](AOBMaker-Integration) — What the HEX / +CE / INV buttons need, and the clipboard fallbacks
- [Export-Formats (technical)](https://github.com/bbfox0703/UE5CEDumper#readme) — Full CE XML specification and format details
