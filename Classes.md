🌐 **English** · [繁體中文](Classes-zh-TW) · [日本語](Classes-ja-JP)

# Classes

Use this tab to load and browse all UClass definitions from the game. Find instances of a class, inspect its structure, or discover which UFunctions take it as a parameter or return value.

This tab is distinct from its neighbors: **[Object-Tree](Object-Tree)** browses all named objects (instances, packages, classes, etc.) in a tree; **[Class-Struct](Class-Struct)** shows one class's complete property layout and offsets; **Classes** is a flat, curated class-list browser with per-class jump-off actions.

## 1. Load classes

Click **Load** at the top to query the game process and populate the class list. The status line reads e.g. "4,210 classes shown of 4,210 total (scanned 512,000 objects)".

The list holds class objects only: native classes and Blueprint-generated ones. The default objects of the class types themselves (`Default__Class`, `Default__BlueprintGeneratedClass`, …) are not classes and are not listed, so the counts are real class counts.

- **Game classes only** – checkbox next to **Load**. On by default. When on, engine classes (packages such as `/Script/Engine`, `/Script/CoreUObject`, `/Script/UMG`, `/Script/GameplayAbilities`) are left out; untick it to see the full engine API. It is applied by the game when the list is built, so click **Load** again after changing it.
- **Max** – how many class rows to return (100–50,000, default 5,000). The game still counts every class, so the "of N total" figure is always the real total. When the list stopped at the cap, the status line ends with "⚠ STOPPED at the 5,000-row cap — filter to narrow, or raise Max above 5,000": raise **Max** and click **Load** again to see the rest.

## 2. Filter the list

After loading, refine the results with any combination of these filters (all case-insensitive):

- **Super:** – autocomplete. Filter by exact parent class name. Suggestions appear after loading.
- **Package:** – autocomplete. Filter by package prefix (the first 2 path segments, e.g. `/Game`, `/Script/Engine`). Suggestions appear after loading.
- **Filter by name...** – text box. Matches the class name, parent class, or full class path. Several space-separated terms must **all** match. The box remembers keywords that found something and suggests them again.

The **Super:** / **Package:** suggestions are built from the rows that were loaded. If the load stopped at the **Max** cap, an amber note under the filters says so — a value that only occurs past the cap is not offered, but you can still type it in.

Click **Clear** to reset all filters at once.

The grid keeps your place while you filter: rows you selected stay selected and on screen, and clearing the name filter brings the first selected row to the top.

## 3. Browse and act on results

Results are sorted by **Score** (a relevance heuristic from the DLL scan, highest first), then alphabetically by class name. Click a column header to sort; click again to reverse (every column except **Funcs** and the buttons).

| Column | Meaning |
|--------|---------|
| **Score** | Heuristic relevance rank from the DLL scan; higher = more likely interesting. It sums a weight for each of the class's field types, gives a bonus for gameplay parent classes and for larger property blocks, and penalises classes with no properties. |
| **Class** | UClass name (e.g. `Actor`, `BP_Enemy_C`). |
| **Super** | Parent/super class name (e.g. `Actor`, `Character`). |
| **Package** | UE package prefix: `/Game`, `/Script/Engine`, etc. |
| **Path** | Full UObject path (e.g. `/Script/Engine/Actor`). |
| **Props** | Property count: how many FProperty members the class defines. |
| **Size** | Hex size of the properties block (not the full instance size). Sorts by numeric value. |
| **Funcs** | Filled in by the batch **⤋ Find Func** button: e.g. "3 · SetHealth, Jump, …". Empty until scanned. |
| **(actions)** | Three buttons per row (see below). |

## 4. Per-row actions

Each result row has three buttons:

| Button | Action | Destination |
|--------|--------|-------------|
| **inst** | Search for the objects of this class. The search there matches the class name as text, so classes whose names contain it are listed too unless **Exact match** is ticked on that tab. Its list includes the class's templates on purpose: its default object (`Default__…`) and that object's subobjects. | [Instances](Instances) tab, search run automatically. |
| **Walk Class** | Open the class's full structure: its properties with their offsets, types and sizes. This shows the class itself, not an object of it. | [Class-Struct](Class-Struct) tab. |
| **Find Func** | Scan the game to find all UFunctions that take this class as a parameter or return value. Uses full game-wide reflection, so native (C++) functions are included — unlike the per-field bytecode xref. Only a function's real parameters and return value are matched; a Blueprint function's local variables do not count. | A **Functions taking class: …** dialog listing the matches. (The per-row button does not fill the **Funcs** column; the batch button does.) |

## 5. Batch Find Func

The **⤋ Find Func** button (at the end of the filter row) runs "Find Func" over all filtered results—or over only the rows you selected first (Ctrl/Shift-click to select several). Each scan is a full game-wide reflection sweep, so it can take time. If more than 25 classes would be scanned, you will see a confirmation prompt. Progress and the final tally ("Find Func done: N/M taken by a function") appear in the status line.

Results are cached: if a class's **Funcs** column already shows a result, it is skipped during the batch. Two markers need a second look:
- **⚠ partial** after a count — that class's sweep ran out of time, so a `0` there means "not found yet", not "none". A re-run scans those rows again.
- **N+** — the class hit the per-class result cap; only the first N functions were collected, and more may exist.

Click **✕ Cancel** (appears during the batch) to stop the in-flight scan.

## 6. Tips & gotchas

- **Score reflects the DLL's heuristic, not filtering**. If you filter down to a subset and then sort by Score, results are re-sorted within that subset.
- **Package filter uses prefix matching**. Type `/Game` to match `/Game`, `/Game/Maps/Level1`, etc.; it will not match `/MyGame` (it does not start with `/Game`).
- **Find Func is slow**. A single "Find Func" scan is a reflection sweep over the entire game's UObject and UFunction trees, parameterized by the class. Use **⤋ Find Func** only after narrowing the filter, or select fewer rows.
- **The inst button jumps to the [Instances](Instances) tab**. It does NOT show inline; you navigate to the Instances panel to see the objects. Templates appear there too; the buttons on other tabs that open an object of a class pick a live one instead (see [Instances](Instances)).
- **Super and Package filters use exact/prefix matching** (not substring). The name filter, by contrast, is substring-based on three fields (class, super, path).
- **A capped list is a sample.** With **Max** reached, the rows are the first classes the game walked, not the highest-scoring ones. Raise **Max** before concluding a class is missing.

## Related

- **[Object-Tree](Object-Tree)** — browse all named objects in the game as a tree.
- **[Instances](Instances)** — find and list live object instances of a class.
- **[Class-Struct](Class-Struct)** — view one class's full property layout and offsets.
- **[Live-Walker](Live-Walker)** — inspect object fields in memory at a given address.
- **[Interesting-Funcs-and-Props](Interesting-Funcs-and-Props)** — xref functions and properties that reference classes/fields.
- **[Properties](Properties)** — search and inspect individual properties across classes.
