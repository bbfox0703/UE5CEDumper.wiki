🌐 **English** · [繁體中文](Class-Struct-zh-TW) · [日本語](Class-Struct-ja-JP)

# Class Struct

Given a **UClass**, view its full static structure—every **UPROPERTY** with offset, type, and size—without needing a live instance. This is your property-grid view of a class definition, SDK-style.

## When to use it

Open the **Class Struct** tab when you want to:
- **Understand a class layout** before binding values in Cheat Engine.
- **Cross-reference field offsets** to a class definition in an SDK dump or header file.
- **Check which super class a class derives from** — the header names its immediate parent.
- **Arrive from another tab**: clicking an object in [Object-Tree](Object-Tree), **Walk Class** in [Classes](Classes), or a jump from [Interesting Funcs / Props](Interesting-Funcs-and-Props), [Live Funcs](Live-Funcs) or [Console](Console) when the class has no live instance to walk.

## Main workflow

### 1. Select an object to view its class
Click any object in the [Object-Tree](Object-Tree) panel. The Class Struct panel loads its class automatically—no class name entry needed. (If you click a class-like object itself — a **UClass**, **UScriptStruct**, **UEnum** or **UFunction** — Class Struct walks that object directly.)

### 2. Read the class header
At the top, you'll see:
- **Class name** (large, teal)
- **Full path** (gray, smaller—e.g., `/Script/Engine/Class`)
- **Super Class**: The immediate parent class
- **Properties Size**: Total byte size of all instance fields
- **🔎 Find Class Funcs** button (optional): Find UFunctions that take this whole class as a parameter or return value—a reflection scan that includes native functions, distinct from the per-field **Find Funcs** in the grid below. Only real parameters count: a Blueprint function that merely holds the class in a local variable (a cast, for example) is not listed.

If loading the class fails, the reason is shown in red at the top of the panel, and no class is shown under it.

### 3. Filter fields (optional)
Use the **Filter:** box (client-side, no DLL roundtrip) to search field names or types. Matches are case-insensitive; several space-separated terms must **all** match. The box remembers keywords that found something and suggests them again.

The grid keeps your place while you type. An edit that leaves the same rows does not move it; narrowing keeps the selected rows selected and the first of them on screen. Clearing the keyword brings the first selected row to the top, or, with nothing selected, keeps the row that was at the top. A selection that a typo hid comes back when you fix the keyword.

### 4. Browse the property grid
The DataGrid displays every instance field with these columns (click a header to sort):

| Column | Meaning |
|--------|---------|
| **Offset** | Hex byte offset within the instance (e.g., `0x100`) |
| **Name** | Property name (e.g., `CharacterName`, `Health`) |
| **Type** | Full type string (e.g., `FString`, `int32`, `TArray<FVector>`, `AActor*`) |
| **Size** | Byte size of the field (e.g., `4` for a `float`) |
| **Address** | Memory address of the FProperty* metadata (for debug reference) |
| (button) | **Find Funcs** button: Click to scan for UFunctions that reference this field (opens a dialog) |

### 5. Inspect a field's xrefs (optional)
Right-click a field row → **Find functions using this field**, or click its **Find Funcs** button, to open the **Functions using field** dialog. It lists every **UFUNCTION whose bytecode uses this field**, found by Kismet bytecode cross-reference. Only Blueprint/script functions have bytecode: native (C++) functions cannot be detected here, so an empty result on an engine field is expected. Useful for tracing the game's field read/write logic.

In the dialog, **Game only** (on by default) limits the scan to game classes, and **Refresh** runs it again. With a row selected you can **Copy function path**, use **🌍 Locate class** to find a live instance of the function's owning class and show its path from GWorld in [Live-Walker](Live-Walker), or **⚙ Disassemble in CE** (native functions only; needs the [AOBMaker](AOBMaker-Integration) plugin).

**🔎 Find Class Funcs** opens the same dialog in class mode (**Functions taking class**).

## Empty class hint

If a class has **zero instance fields**, a dark-gray banner with orange text appears:  
> This class has no instance fields  
> Likely a BlueprintFunctionLibrary or utility class — its content is static methods, not data. Use the Interesting Funcs tab to invoke its functions; LiveWalker has nothing to walk because there is no instance.

This is normal for subclasses of **BlueprintFunctionLibrary** (e.g., `GameplayLib`). Use the [Interesting Funcs](Interesting-Funcs-and-Props) tab to invoke its functions; there is no instance to walk in [Live-Walker](Live-Walker).

## Loading states

- **Loading...** (teal) — The DLL is retrieving class metadata.
- **Select an object to view its class structure** (gray) — No class loaded yet.

## After a level change

A level change can free classes that only the old level used (its level Blueprint, for example), but the [Object-Tree](Object-Tree) may still list them until you click **Reload** there. Picking such a class shows an error instead of a class:

`DLL error: Not a live class at 0x… -- freed (a level travel?) or never a UObject`

If another kind of object took that address since, the error reads `DLL error: Not a class or struct at 0x… -- it holds …` instead. When another class was loaded at the same address, Class Struct reads that class afresh rather than showing the freed class's fields. The class the new level loads usually has a new address; click **Reload** in the Object Tree to list it. To try a failed row again, pick another row first, then the same row again.

## Static vs. live

| Aspect | Class Struct | Live-Walker | Instances |
|--------|---------|---------|---------|
| **What you see** | Class *definition* (layout, static offsets/types) | Live instance (real field values at this moment) | All live objects of a class |
| **Instance needed?** | No—all metadata from reflection | Yes—reads memory in real-time | Yes—enumerates spawned objects |
| **Answers** | "What *is* this class?" | "What *does* this class contain right now?" | "How many instances exist?" |

## Export & handoffs

From the Class Struct property grid, the **Find Funcs** workflow opens a cross-reference dialog. There are no direct Copy-to-CE buttons here. The typical export path is:
1. Open an object in [Live-Walker](Live-Walker) (click a hit in [Value-Search](Value-Search) or [Instances](Instances), or paste an address).
2. Use Live Walker's **Copy CE XML** / **Copy CE Field** / **Export CSX** / **Export .h** buttons, or the **AA** button next to the object name.

To export a class through a real object, use the [Instances](Instances) tab → find one → open in Live Walker → export. Or use the [Related](Related) tab to locate an instance.

## Related tabs

- [Object-Tree](Object-Tree) — Browse the full object hierarchy; click any object to load its class here
- [Classes](Classes) — Browse every class; **Walk Class** opens one here
- [Live-Walker](Live-Walker) — Inspect a live instance's field values in real-time
- [Instances](Instances) — Find all spawned objects of a class
- [Properties](Properties) — Search for a property name across all classes
- [Interesting Funcs](Interesting-Funcs-and-Props) — Discover cheat-relevant functions by scoring heuristics
- [Interesting Props](Interesting-Funcs-and-Props) — Discover cheat-relevant properties by scoring heuristics
- [Value-Search](Value-Search) — Find objects by value (e.g., Health = 100)

---

**See also:** [Quick-Start](Quick-Start) · [Home](Home) · [Proxy-Deploy](Proxy-Deploy) · [Related](Related)
