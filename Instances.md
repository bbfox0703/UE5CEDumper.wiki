🌐 **English** · [繁體中文](Instances-zh-TW) · [日本語](Instances-ja-JP)

# Instances (Instance Finder)

The **Instances** tab lets you search the live UE5 object graph by class name or object name, reverse-look-up objects by memory address, and inspect their field values. Once you find an instance, browse its fields and export data to Cheat Engine.

Other tabs can fill in the search and run it for you: **Find Instances (Type)** and **Find Instances (Type + Name)** in the [Object-Tree](Object-Tree) right-click menu, **inst** in [Classes](Classes) and [Value-Search](Value-Search), and **inst** on a pointer field in [Live-Walker](Live-Walker).

## Finding Instances by Class or Object Name

Use the class and object name fields at the top to query the live game. At least one of the two is required.

1. Enter a **class name** (e.g. `PlayerController`, `Character`) in the first field. Substring match by default; tick **Exact match** for whole-name matching only (it applies to the class box only).
2. (Optional) Enter an **object name** in the second field (e.g. `WB_HUD_MagicStone`). It is case-insensitive and combined with the class box as AND — both must match the result. Leave the class box empty to search by object name alone.
3. (Optional) Toggle **Newest first** to scan from the highest InternalIndex (catches just-spawned instances like enemies that just appeared). Off keeps the oldest first (class-default / template / earliest instances — good for finding a Blueprint's defaults).
4. Adjust **Max** (the result cap, 100–50000; default 5000). The game-side scan is always exhaustive; this only caps the returned list. Raise it if you see "⚠ capped" in the status.
5. Click **Search** or press Enter.

Results appear in the grid below, and the status line reads e.g. "Found 42 instances (scanned 512,000, non-null …, named … (…%))". If the list was truncated ("⚠ capped at N of max M; exclude noise classes, or raise Max above M, or narrow"), either **exclude noise classes** with the **Class filter** button — that re-runs the scan in the game with those classes left out — or raise **Max**.

**Tip:** **Newest first** keeps the cap from cutting off instances that just spawned. To keep system cruft (UI widgets, sound components) from filling the list, use the **Class filter**. Click the **Index** column header to re-sort by index if you prefer a different order.

The list includes **templates** on purpose: a class's default object (`Default__…`) and its subobjects, which hold a Blueprint's defaults. Other tabs pass templates over. Their buttons that open "an object of class X" (for example **Live** on [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props)) pick a live object of the class or a subclass, and Freeze and Force on [Properties](Properties) never write a template. To change a template's value anyway, find it here and edit it at its address, for example in [Live-Walker](Live-Walker).

## Class Filter

The **Class filter** button (next to **Search**) groups the returned rows by class. Tick a class to hide its rows; the button shows how many classes are hidden, and a "N hidden by filter" note appears next to the status. The class counts cover the whole scan, so a class whose instances all sit past the cap still appears in the list. **Auto-detect** pre-ticks classes that are provably engine/system noise (UI widgets, sound, textures, materials, particles, anim instances, engine packages) — never your gameplay classes — and **Clear (show all)** restores everything. Each change re-runs the same search in the game with the ticked classes excluded, so rows that were hidden past the cap can come back.

## Temporary Client-Side Filter

Below the search bar is a keyword filter box labeled **Filter results (Name / Class / Addr)**. Type space-separated search terms to narrow the returned rows *without re-querying the game* — terms are ANDed across object Name, Class name, and Address. The box remembers keywords that found something and suggests them again. The grid keeps your place while you type: rows you selected stay selected and on screen, and clearing the keyword brings the first selected row to the top. This filter only works within the already-returned set; to recover an instance hidden past the result cap, use the **Class filter** or raise **Max**.

## Finding Objects by Address

Paste an address into the **Address (hex or module.exe+offset)** field (hex format like `0x7FF…` or `module.exe+offset`). Click **Lookup** or press Enter. The app reverse-looks-up the UObject at that address and the status next to the button reads:

- **Exact UObject match**: found a UObject at that exact address.
- **Inside *Name* (offset +0x…)**: the address is within that object's fields.
- **Past *Name* (offset +0x…) — backward scan**: the address lies past the object's own data, but the game confirmed it as a real sub-object; its fields are still loaded.
- **⚠ Not inside any UObject … Nearest is *Name***: no UObject contains the address — likely raw heap / native allocation. The nearest object is listed but not opened; click the result row to inspect it anyway.

An address that is not valid hex is rejected with "Invalid address — expected hex (e.g. 0x7FF... or module.exe+RVA)".

The status line also shows `[scanned X/Y in Zms]`. If "DEADLINE HIT" appears, the scan timed out before completing all objects; retry to continue. When the quick lookup finds nothing, a **deep** pass also looks inside nested containers (e.g. `SaveSlotList[1]…Tunes[N]`); it probes at most **Deep container scan cap** elements per container (set in the top toolbar's **⚙ Options**, see [Options & CE Export Options](Options-and-CE-Export-Options)), so a deep miss is not proof that the address is in no container — the status says so.

### Container Matches

If the address falls inside a **TArray** buffer (an array property), a **Container matches** section appears below the lookup status showing all container owner objects. Each row shows:

| Column | Meaning |
|--------|---------|
| Path | The property path from root to the array element |
| Owner Class | The UObject class holding the array |
| Inner | The array element type |
| Owner Addr | Address of the owning object |

Per-row actions (right side):

- **Live**: open the owner in [Live-Walker](Live-Walker); the status tells you which field to drill into.
- **Addr**: copy the owner's address.
- **HEX**: show the owner in Cheat Engine's hex view.
- **🌍** / **⚙**: path-search from GWorld or UGameEngine down to the owner, auto-drilling into the matched container element.

## Inspecting Fields

Click an instance in the results grid to load and display its fields in the bottom pane. The grid shows (click a header to sort):

| Column | Meaning |
|--------|---------|
| Offset | Hex offset within the object |
| Name | Field name |
| Type | Field type |
| Value | Interpreted value (scalars, strings, pointers, etc.) |
| Hex | Raw hex bytes |
| Address | Absolute memory address of the field |

Each field row has three buttons:

- **Addr**: copy the field's absolute address to the clipboard.
- **HEX**: show the field in Cheat Engine's hex view.
- **+CE**: add the field to Cheat Engine's address list as a record of its type.

**HEX** (here, on instance rows and on container matches) and **+CE** need the AOBMaker plugin in Cheat Engine and are disabled without it; see [AOBMaker Integration](AOBMaker-Integration).

### Type Definitions

A class or struct object (one whose class is `Class`, `BlueprintGeneratedClass`, `WidgetBlueprintGeneratedClass` or `ScriptStruct`) is a type definition. When you select one, the bottom pane shows its member layout, and the status line reads "ℹ This is a type definition (its member layout), not a live object: its rows have no address and no value, so they cannot be edited, frozen or exported as data." The rows have no **Address**. **Copy CE XML**, and **Addr**, **HEX** and **+CE** on a field row, do nothing there and say why, for example "⚠ Copy CE XML: nothing done — this is a type definition (its member layout), not a live object, so there is no data at these offsets."

### Action Buttons Above the Fields Grid

(Visible only when an instance is selected.)

- **Copy CE XML**: export the instance as a CE XML pointer chain (copied to clipboard).
- **Open in Live Walker**: open the selected instance in the [Live-Walker](Live-Walker) tab for detailed inspection and pointer-chasing.
- **🌍 Locate**: find the shortest pointer path from GWorld down to this instance. Reachable objects only. Shows the path in Live Walker.
- **⚙**: Locate in GameEngine — same as above but from the live UGameEngine, reaching engine-layer objects that GWorld doesn't expose. If the live UGameEngine cannot be found, Live Walker says so.
- **🔗 Related**: show related objects (components, GAS ASCs, controller↔pawn links) in the [Related](Related) tab.

## Finding Functions That Take a Class Parameter

Select one or more instances in the grid (Ctrl/Shift-click) and click **⤋ Find Func** (in the search bar) to see which UFunctions take their classes as a parameter or return value. This is a reflection scan that includes native functions. Only a function's real parameters and return value are matched; a Blueprint function's local variables do not count.

- With no rows selected, **⤋ Find Func** scans all visible instances. If more than 25 distinct classes would be scanned, you'll be prompted to confirm (each class triggers a full game-wide scan; rows sharing a class reuse one).
- Click **✕ Cancel** to stop the scan early.
- Rows that already have a result are skipped; a result marked **⚠ partial** (the scan ran out of time) is scanned again.

Results appear in the **Funcs** column of each row, e.g. "3 · SetHealth, Jump, …" (**N+** = more may exist than were collected).

## Per-Instance Inline Actions (Right Side of Each Row)

Besides **Address**, **Name**, **Type** (class) and **Index**, each row has:

- **Addr** (under **Copy Address**): copy the instance's address.
- **HEX** (beside **Addr**): show the object in Cheat Engine's hex view.
- **AA** (under **Copy CE AA Script**): generate a CE Auto Assembler script that registers the instance's current address as a symbol named after its class. With the AOBMaker plugin connected, the script goes straight into Cheat Engine's address list, unticked: tick it to register the symbol. Otherwise it is copied to the clipboard for you to paste into the address list. If Cheat Engine does not take the script, it is copied too; the status line says which happened.
- **Name**: copy the object name.
- **Class**: copy the class name.
- **Find Func**: open the **Functions taking class** dialog for just this instance's class (it does not fill the **Funcs** column).

## Locating Instances in the Live Object Graph

Once you find an instance, use **🌍 Locate** or **⚙** (Locate in GameEngine) to verify it's reachable in the live object graph:

- **GWorld**: the world's actors and their components. For most world actors this is the one to use.
- **GameEngine**: the live UGameEngine and everything beneath it — engine subsystems, console, viewport, etc. Reaches objects that GWorld doesn't expose.

Both buttons path-search from their root to the instance and open the path in [Live-Walker](Live-Walker), stopping at the parent that points to it so you can step into the target. If no path is found, Live Walker shows a banner with the reason. The search depth is the **Locate in GWorld depth** setting in the top toolbar's **⚙ Options**.

## Related Pages

- [Quick-Start](Quick-Start) — basic walkthrough
- [Live-Walker](Live-Walker) — detailed object inspection and pointer-chasing
- [Object-Tree](Object-Tree) — browse all objects hierarchically
- [Classes](Classes) — browse every class and jump here with **inst**
- [Value-Search](Value-Search) — find objects by field values
- [Interesting-Funcs-and-Props](Interesting-Funcs-and-Props) — curated analysis of functions and properties
- [AOBMaker-Integration](AOBMaker-Integration) — what **HEX**, **+CE** and the **AA** push need
- [Home](Home) — documentation index
