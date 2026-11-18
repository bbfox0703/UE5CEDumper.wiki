🌐 **English** · [繁體中文](Properties-zh-TW) · [日本語](Properties-ja-JP)

# Properties (Property Search)

## Overview

The **Properties** tab searches for specific UPROPERTY fields by name across all loaded UClasses. Use this when you know a property is called something like "Health", "Gold", or "Ammo" but don't know which class owns it. Unlike the [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props) tabs (which are scored/ranked), this is a literal name substring search with optional type filtering.

## Basic Workflow

1. **Enter a property name** in the **Property name** input field (e.g. "Health", "Mana", "Gold"). Substring matching is case-insensitive.

2. *(Optional)* **Narrow by type** in the **Type filter** field. Start typing property-type keywords (e.g. opt → OptionalProperty, weak → WeakObjectProperty, del → DelegateProperty). Comma-separate multiple types for OR logic. The dropdown suggests a fixed list of common FProperty types, including UE 5.5's narrow string types (`Utf8StrProperty`, `AnsiStrProperty`) and the soft pointers of UE 4.11–4.17 (`AssetObjectProperty`, `AssetClassProperty`). You can search by type alone — either a name or a type is required.

3. *(Optional)* Toggle **Game classes only** to exclude engine classes (`/Script/Engine`, `/Script/CoreUObject`, `/Script/UMG`, `/Script/GameplayAbilities` and the other built-in engine modules), keeping results to game-specific classes. On by default.

4. *(Optional)* Toggle **Deep (structs/containers)** to descend into nested struct members and struct-typed containers (`TArray<FStruct>`, `TSet<FStruct>`, `TMap<K,FStruct>`). Off by default (faster). When on, a field buried at e.g. `SaveSlotList[].MsTuneData.GP` becomes findable by its leaf name.

5. *(Optional)* Set **Max** — the maximum number of rows returned (100–50000, default 200). Every class is still examined; this only caps the list. A broad name like "Health" reaches 200 easily.

6. Click **Search** (or press Enter in either input field) to run the query against the DLL. The status line shows `Found N properties in N classes (scanned N objects)`. When the list hit the cap it adds **⚠ STOPPED at the N-row cap — more matches exist**, with advice to narrow the search (a longer name, a Type filter, **Game classes only** while it is off) or raise **Max** (while it is below 50000). The status line has a row of its own under the search bar and wraps there, so a long message — a capped count, a Force armed on nothing — is shown whole.

7. Browse results in the grid below. Click column headers to sort.

## Client-Side Result Filter

Below the search bar is a **Filter results:** field for refining the already-fetched results *without* a DLL roundtrip. This is fast — ideal for narrowing a large result set by class name, property name, type, or even the preview value. It is case-insensitive and matches the Class / Property / Type / Super / Preview columns. Separate words with spaces to require **all** of them (AND); each word may match a different column. The box remembers keywords that found something and offers them as suggestions. Editing the keyword keeps your place: the row you selected stays selected and on screen, and clearing the keyword brings it to the top.

If the list was capped, the filter only sees the rows that were returned — raise **Max** and search again before concluding a field does not exist.

## Class Filter

The **Class filter** button next to the result filter opens a picker listing the classes in the current results with their hit counts. Tick a class to hide its rows (e.g. UI widgets, sound, system components); **Auto-detect** pre-ticks classes that are clearly engine/system noise, and **Clear (show all)** restores everything. Hiding is display-only. The number of ticked classes shows on the button, and a note such as `12 hidden by class filter` appears on the search bar so an empty grid is not mistaken for a real miss. When the result list was capped, the picker warns that its counts are only a lower bound.

## Result Grid Columns

| Column | Notes |
|--------|-------|
| **Class** | The class that declares this property (see [Deduplication](#deduplication)). |
| **Scope** | Inheritance badge. Empty if unique to this class; "+1 inheritor" / "+N inheritors" if shared by child classes. Hover for details (defining class path, whether it's engine or game-specific). |
| **Super** | Parent class (the immediate superclass). |
| **Property** | Field name. For deep (nested) matches, this is a dotted path (e.g. `SaveSlotList[].MsTuneData.GP`) explained in the tooltip — no single class-absolute offset exists, so Copy Offset / Freeze are hidden for these rows. |
| **Type** | FProperty type. For containers/structs, shown as `ArrayProperty [ObjectProperty]` or `StructProperty (FVector)`. |
| **Offset** | Hex offset (sortable). |
| **Size** | Byte size of the property. |
| **Preview** | Current value read from a **live instance** of the class. If only a subclass has a live instance, the value is marked `(subclass instance)`; if nothing is live, it falls back to the class's own default object and is marked `(CDO default)`. No other template (a default object's subobject, a Blueprint component template) is read as a live value. Deep (nested) rows have no preview. |
| **Funcs** | Batch "Find Funcs" result: compact `N · func1, func2, …` summary of UFunctions referencing this property. Empty until filled by the **⤋ Funcs** button. `N+` means the scan hit its result cap; ` ⚠ partial` means it ran out of time (running the batch again retries those rows). |
| *(buttons)* | Inline buttons per row (see below). |

## Per-Row Actions

Each result row has a button bar (right side):

- **Find Funcs**: Xref lookup — opens a dialog listing the UFunctions that read or write this field, with **Kind**, **Refs**, **Access**, **Owner Class**, **Event** and **Function** columns. It uses static Kismet-bytecode analysis, so it finds **Blueprint/script functions only**: native C++ functions have no bytecode, and an empty result on an engine field is expected. The dialog has its own **Game only** checkbox and **Refresh**, plus **⚙ Disassemble in CE**, **🌍 Locate class** (show a live instance of the function's class in Live Walker) and **Copy function path**. Slow (a full game-wide sweep per property); the batch button below is more convenient for multiple rows.

- **finder** (Find Instances): Switches to the [Instances](Instances) tab, fills in the class name and runs the search, so you can list all live objects of that class instantly.

- **Copy Offset** *(not shown for nested matches)*: Copies the property offset to clipboard in hex format (e.g. `0x123`).

- **Freeze** *(not shown for nested matches, disabled if the AOBMaker CE plugin is unavailable)*: Asks for a value, then adds a CE Auto Assembler script to the open CE table that locks this property at that value on **every live instance** of the class **and its subclasses** (it writes 20×/sec and re-lists instances every 5 seconds, so spawns/despawns are picked up). The record is added unticked — tick it in CE to start. It holds live objects only: never a class default object, its subobjects or a Blueprint component template, whose value every later spawn would copy. Requires the **AOBMaker CE plugin** (the disabled button's tooltip explains the setup), and the table must contain `ue5_freeze_helper.lua` — add it once per table with **Tools → Inject Freeze Helper into Current CE Table**.
  - **Types**: numeric types, enums and bool. Another type is refused with `Freeze v1 does not support <type> (numeric + bool only)`. A packed bool is written as its own bit; any other bool, a Blueprint bool included, as its whole byte. A packed bool whose bit could not be resolved is refused (`Not frozen: … its byte may hold up to 8 packed bools, and freezing it whole would stamp its neighbours.`) rather than overwriting its neighbours.
  - **When it is enabled**: the button follows what the app knows about the plugin, so it turns on as soon as the plugin is found connected — by the toolbar's **⟳**, a new **Search**, or another tab's check. A click checks the plugin again before the value dialog opens.
  - **Result**: the status line says `Freeze script created in CE: …` on success. With no reply from Cheat Engine it warns that the script may still have been added — check CE's address list before sending it again. A refusal gives the plugin's reason, and an unreachable plugin is reported with why.

## Context Menu (Right-Click)

- **Find functions using this field**: Same as the inline Find Funcs button.
- **Pivot this property…** *(experimental)*: Send this field to the [Class Pivot](Class-Pivot) tab as a **projected value** to inspect across the owning class's instances (Class Pivot groups by identity or a separately-chosen key field, not by this field). Shown only when the experimental Class Pivot tab is available.
- **Force field (hold across instances)** *(experimental)*: Hold this field at a value across **every live instance** of the row's class and its subclasses, re-asserted by the DLL so the game can't revert it. A Force never writes a template (a class default object or its subobjects), since every later spawn copies it. Left-click the row first; the submenu only offers what fits the field's type:
  - **Force ON / Force OFF** — a `BoolProperty` (e.g. `bIsInvisible`). A packed bool is set as its own bit; a Blueprint bool, which owns its whole byte, is written as 1 / 0.
  - **Force → null** — an `ObjectProperty` or `WeakObjectProperty` (e.g. an enemy's `TargetActor`). A confirmation warns that the game may crash if it later dereferences that pointer, and that releasing the hold does not put the old pointer back.
  - **Force value…** — a float, double, int, int64, int8 or byte field held at a value you enter. A value that is not a finite number, or a 64-bit integer the hold cannot carry exactly, is refused.

  The status line reports `✓ Holding Class::Field = value on N instance(s)`. If no instance exists yet, the hold is **armed** and applies automatically as soon as one spawns; when only templates of the class exist, the message says so, since a spawn may never follow. A **Forced fields:** strip at the bottom of the tab lists the active holds as `Class::Field (N held)`, each with a **✕** to release it, plus **Clear all**. Releasing a numeric hold restores the value captured when the hold started. **⚠ capped** means the instance pool hit the DLL's cap, so N is a floor and some instances are not held. Holds live in the DLL: they survive a UI disconnect or restart (the strip re-reads them on connect) and end when the game exits. Unlike **Freeze** (a Cheat Engine script via AOBMaker), this is an in-app DLL hold and needs no CE plugin. The submenu shows only while the experimental features are on — the faint check box at the bottom of the **System** tab; its tooltip reads **Enable advanced experimental features**. Turning them off hides the submenu but releases no hold: the **Forced fields:** strip stays, with its **✕** and **Clear all**.

## Batch Find Funcs (optional post-search)

To populate the **Funcs** column for multiple rows at once without clicking each row individually:

1. Optionally, select specific rows (Ctrl+Click / Shift+Click). If none selected, all shown rows are scanned.

2. Click the **⤋ Funcs** button.

3. If the row count exceeds 25, a confirmation dialog warns that each row triggers a full game-wide bytecode sweep (hundreds of ms each), so total time can be substantial. Tip: select fewer rows first to speed this up.

4. The scan shows progress in the status line (**Find Funcs: N/Total scanned (M referenced)…**). Cancel anytime via the **✕ Cancel** button (visible while running).

5. Each row's **Funcs** cell populates with a compact summary. Results persist across filter changes, so re-running skips rows already done (except ones marked partial). Most rows show 0 — the field is only accessed from native code, or not at all.

## Options Persistence

Search preferences are saved to `%LOCALAPPDATA%\UE5CEDumper\ui-options.json`:

- **Game classes only**
- **Deep (structs/containers)**
- **Max**

These survive app restarts, but the actual search text, filter text, and results do not (session-only).

## Deduplication

Results are deduped by (defining class, property name, offset). A field declared on `AActor` and inherited by thousands of subclasses emits one row keyed to `AActor` (the defining class), not thousands of duplicates. The **Scope** badge hints at how many subclasses share the field. Freeze and Force act on the defining class and all of its subclasses, so an inherited row still reaches the object you are interested in.

## Deep Search Explained

When **Deep (structs/containers)** is on, the search also walks into:

- Nested struct members (e.g. `HP` inside a `FCharacterStats` struct field).
- Struct-typed container elements (e.g. individual items in a `TArray<FCharacterStats>`).
- Struct-typed map values (e.g. the value side of `TMap<FName, FWeaponStats>`).

Matches show a dotted path in the **Property** column (e.g. `WeaponList[].Stats.Damage`). These rows lack a single class-absolute offset, so:
- Copy Offset and Freeze buttons are hidden (no direct address), and the Force submenu does not apply.
- Use **finder** to locate instances of the owning class, then drill via [Live-Walker](Live-Walker) or [Value-Search](Value-Search) to reach the nested value. **Find Funcs** still works on them.

Deep search is slower than the fast shallow search, so it defaults to off.

## Handoffs to Other Tabs

- **finder** button → [Instances](Instances) tab (class name filled in, search runs).
- **Find Funcs** → the "Functions using field" dialog (stays in this tab); its **🌍 Locate class** opens [Live-Walker](Live-Walker).
- **⤋ Funcs** → Updates the inline **Funcs** column.
- **Pivot this property…** (right-click) → [Class Pivot](Class-Pivot) tab *(experimental — shown only when Class Pivot is available)*.

## Difference from Interesting Funcs and Props

| Aspect | Properties | [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props) |
|--------|-----------|-----------|
| **Search method** | Literal substring by name (and optional type) | Scoring engine: ranks by heuristics (keywords, class location, flags) |
| **Use case** | "I know the property name; where is it?" | "Show me the most likely player stats, inventory, movement fields" |
| **Result filtering** | Client-side keyword filter and class filter | Category filter (Stats, Combat, Resources, Movement, …) plus keyword and class filters |
| **Speed** | Fast (one name query) | Slower (many keyword queries, then scoring) |

---

## Related Pages

- [Home](Home) — Overview and getting started.
- [Instances](Instances) — Find and list live objects of a specific class.
- [Live-Walker](Live-Walker) — Inspect memory and navigate object layouts in real-time.
- [Value-Search](Value-Search) — Find values by content (numeric, string, vector scans).
- [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props) — Scored discovery of likely cheat-relevant functions and properties.
- [Class-Struct](Class-Struct) — Browse class definitions with full field layouts.
- [Object-Tree](Object-Tree) — Navigate the UObject hierarchy.

See also [Quick-Start](Quick-Start) for the first-time workflow, [Proxy-Deploy](Proxy-Deploy) for DLL injection setup, and the [main README](https://github.com/bbfox0703/UE5CEDumper#readme).
