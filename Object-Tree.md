🌐 **English** · [繁體中文](Object-Tree-zh-TW) · [日本語](Object-Tree-ja-JP)

# Object Tree

The **Object Tree** panel (left side of the main window) displays every UObject and package in the running game's object graph. Use it to browse the class hierarchy, search by name, and copy class/object information.

## What it shows

The Object Tree lists all named UObjects — classes, packages, functions, structs, enums, instances, and Blueprint-generated objects. Each row shows:
- **Class** — the UClass name (blue text, left column)
- **Name** — the individual object's name (gray text, middle column)  
- **Address** — the hex memory address of the object (green text, right column)

The **Objects:** counter at the top shows how many objects are loaded (and, when only part of the pool was loaded, what share of the total that is). While a filter is active it changes to **Filtered:** and shows how many loaded objects match.

Clicking a row loads that object's class into the **Class Struct** tab (the view does not switch — open that tab to see it) — an instance shows its UClass, a class/struct/enum/function row shows itself.

## Loading and reloading objects

1. Click **Reload** to pull all objects from the game process into the UI. The status line shows the progress ("Loading... N / total"). On large games (400K+ objects) this can take a while.
2. Once loaded, the full object list is cached in memory; filtering runs locally on that cache, without asking the game again.
3. Click **Cancel** (shown in place of **Reload** during a load or a search) to stop it and keep whatever was already loaded.

**Reload** and **Search** both clear the text filter and set **Class Type** back to **All**.

The status text shows e.g. "Loaded 15,234 named objects (of 512,000 total, 3.0%)" — many UObjects are unnamed, so the named subset is smaller.

## Searching

1. Type a class or object name in the **Search objects (space = AND)...** box at the top.  
2. Press Enter or click the magnifier button (🔍).
3. The game scans all objects server-side; results replace the list, and the first hit is selected.
4. To return to the full object list, leave the search box empty and press the magnifier again (or click **Reload**).

Search is case-insensitive and partial-match — typing "Actor" finds "ActorComponent", "BP_MyActor", etc. Several space-separated terms must **all** match; each term can match the object name or the class name. The search follows the **Instances only** checkbox (below).

Results are capped at 5,000. When more objects match, the status reads "Found N+ results (capped — narrow the search, or Reload + filter for all)": add a term, or click **Reload** and use the text filter, which covers the whole loaded pool without a cap.

As you type, the box suggests a fixed list of common UE class names (Character, PlayerController, AbilitySystemComponent, GameInstance, UserWidget, ...).

## Filtering

After loading or searching, narrow the list further with three layers of filtering:

### Class Type filter (dropdown)
- **All** — show every object type
- **Class**, **Package**, **Function**, **ScriptStruct**, **Enum**, **BlueprintGeneratedClass**, **WidgetBlueprint**, **UserDefinedStruct**, **Level** — show only that class type

This is an exact ClassName match (case-insensitive).

### Text filter (box on the right)
Enter one or more **space-separated terms** to filter by Name, Class, or Address. Every term must match somewhere in the row — they are AND-ed, not OR-ed.

**Examples:**
- `BP_` — shows objects whose name or class contains "BP_"
- `BP_ char` — narrows to objects matching BOTH "BP_" and "char" (e.g., "BP_Character_Guard")
- `0x7ff` — shows objects at addresses containing "0x7ff"

The filter is case-insensitive and runs on the loaded cache a moment after you stop typing. The box remembers keywords that found something during this session and suggests them again. The list keeps your place while you type: the row you selected stays selected and on screen, and clearing the keyword brings it to the top. The list displays up to 5,000 rows; if more objects match, the counter shows "Filtered: X matches (showing 5,000)".

### Instances only (checkbox)
Tick **Instances only (hide reflection metadata)** to hide the type layer — UClass, UFunction, UScriptStruct, UEnum, UPackage and UE4 property descriptors — so only live gameplay instances remain. It applies to the whole loaded pool, not only the rows on screen, and to the top **Search** as well.

## Context menu (right-click)

Right-click a selected row to see:
- **Copy Type** — copy the object's class name to clipboard
- **Copy Name** — copy the object's name to clipboard
- **Copy Address** — copy the address to clipboard, in the format chosen in the toolbar's **Address:** box (hex, 0x-prefixed hex, or Module+Offset)
- **Show in CE hex view (AOBMaker)** — show the object in Cheat Engine's hex view. It needs the AOBMaker plugin in Cheat Engine and is disabled without it; see [AOBMaker Integration](AOBMaker-Integration)
- **Find Instances (Type)** — switch to the **Instances** tab and search for every instance of this object's class
- **Find Instances (Type + Name)** — the same, but also filtered by this object's name
- **Open in Live Walker** — open this exact object in the **Live Walker** tab and walk its live fields
- **Show Related Objects** — open this object in the **Related** tab (its class, outer, components, ASC / AttributeSet, ...)
- **Locate in GWorld** / **Locate in GameEngine** — switch to **Live Walker** and look for the shortest pointer chain from GWorld (or from the GameEngine) to this object. Useful for live instances; a class row is usually not reachable.

## Collapsing the panel

Click the collapse button (◀) in the top-right corner of the Object Tree title bar to hide the left panel and give the right-hand tabs (Class Struct, Live Walker, Instances, etc.) the full window width. A thin re-expand strip (▶) appears on the far left to restore it. The Object Tree remembers that it was collapsed: the next time you start UE5DumpUI, it stays collapsed until you click ▶.

## Workflow tips

- **Find all instances of a class:** Load or search, right-click the row → **Find Instances (Type)**. The **Instances** tab opens and runs the search for you.
- **Inspect an object's structure:** Click the object in the tree, then switch to the **Class Struct** tab. You'll see every property and offset for its class.
- **Locate an object by address:** Use the text filter with a partial hex address (e.g., `0x7ff`) to find it in the tree, or use the **Live Walker** tab's address field for direct jumps.
- **Narrow a large loaded list:** Type space-separated terms in the text filter (e.g. `BP_`, `Enemy`, `Pawn`) to zero in on what you're looking for without re-scanning the game. Tick **Instances only** to drop the class/function definitions that share the same names.

---

See the [Instances](Instances) tab for searching by class and finding active objects in the game world.
