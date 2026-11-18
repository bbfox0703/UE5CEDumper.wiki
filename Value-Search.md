🌐 **English** · [繁體中文](Value-Search-zh-TW) · [日本語](Value-Search-ja-JP)

# Value Search

The Value Search tab scans reflected (UPROPERTY) fields across all UObject instances for values matching a predicate — essentially Cheat Engine's **First Scan** / **Next Scan** adapted to UE's object graph. Use it to pin down a gameplay value's storage location(s), then [Live-Walker](Live-Walker) to inspect the field's owning object and extract a pointer chain.

A banner at the top of the tab is a reminder that native C++ fields (non-UPROPERTY) are not found by default — see [Native-C fields](#native-c-fields--finding-non-uproperty-values).

## Single-Value Scan

The default mode: find all instances of one value across all objects.

### Basic workflow

1. **Pick a data type** from the **Type:** dropdown: `NumericNoByte`, `NumericAll`, the signed/unsigned integer widths, `Float`, `Double`, `Bool`, `FString`, `FName`, `FText`, `FVector`, `FRotator`. Start with **NumericNoByte** if you're unsure (it scans word/dword/qword/float/double fields in one pass, comparing each at its own width; it excludes 1-byte and bool fields so small values don't flood results). **NumericAll** also includes 1-byte fields and shows a warning about result volume. **FString** also finds the UE 5.5+ narrow string fields, `FUtf8String` and `FAnsiString`.
2. **Choose a predicate** from **Scan:** — the list only shows the ones valid for the chosen type:
   - **Exact** — value equals your input (e.g. HP = 100).
   - **Bigger** / **Smaller** — numerical ordering (e.g. level > 50).
   - **Between** — range (e.g. mana 25..75) — shows a live preview of what will match after you enter both bounds.
   - **Contains** / **StartsWith** / **EndsWith** — substring match for strings.
3. **Enter the value** (e.g. `100`, `PlayerName`, `1.5,2.5,3.5` for FVector). A numeric target must be a finite number: `inf`, `NaN` or a number too large for a double is refused before the scan, with a message such as `⚠ "inf" is not a finite number: a scan target must be one.`
4. Click **First Scan**. The DLL walks all GObject instances plus their container elements (TArray / TSet / TMap), tests reflected UPROPERTY fields of the chosen type against your predicate, and returns matches. **Cancel** appears while a scan runs.
5. Refine with **Next Scan**: change the predicate or value (e.g. HP changed to 95), click **Next Scan**. The DLL re-reads existing candidates and keeps only those still matching.
6. Use **Changed** / **Unchanged** / **Increased** / **Decreased** on refine to compare against the *previous* scan (no explicit value needed — the value box hides). These are Next Scan only; strings offer Changed / Unchanged.

### Per-scan conditions

| Control | Behavior |
|---|---|
| **Game classes only** | Default ON. Skip classes from the engine's own packages (/Script/Engine, /Script/CoreUObject, /Script/UMG, …). Faster scans, cleaner results — but a value stored on an engine class (e.g. a stock movement component) is then skipped too. |
| **Parallel scan** | Default ON. First Scan uses worker threads (fast). OFF = single-threaded, which avoids the burst of concurrent reads some anti-tamper / anti-cheat can flag. Next Scan is already single-threaded. |
| **Batch read** | Default ON. Read each object's fixed fields in one body read (fewer reads, better cache); the DLL falls back to per-field reads when that isn't worthwhile. OFF = always one read per field (exact byte boundaries). First Scan only. |
| **Deep (nested containers)** | Default OFF. Also scans inside deeply-nested containers — struct arrays, struct-valued maps, nested TArray/TSet (e.g. `SaveSlot[1].ItemList[3].Mods[N].Value`). Heavier, but finds values buried in arrays/structs that a shallow scan misses. |
| **Native-C (raw)** | Default OFF. Opt-in. See [Native-C fields](#native-c-fields--finding-non-uproperty-values) below. |
| **Newest first** | Default OFF. Walk objects high-index-to-low (most-recently-allocated first), so truncation keeps fresh instances rather than old templates. Auto-checked when Native-C is turned on and auto-cleared when it is turned off. WHEN TO UNCHECK: if the value lives on your main character spawned at game start (low index). |
| **Skip Engine/System noise** | Default OFF. Pre-filter: skip pure engine/system classes (UI widgets, textures, sounds, Niagara, anim instances, engine packages) at scan time — they never enter results. Differs from the **Class filter** (which hides classes after the scan). A gameplay guardrail always keeps Actor / Pawn / Character / ActorComponent / Controller / PlayerState / GameInstance derivatives. Locked at First Scan — change it, then scan again. |
| **Max:** | Default 50,000 (100–1,000,000). Stop when the hit count reaches this, counted across all objects and array elements; raise it if results are truncated. |
| **Timeout:** | Default 25 s (slider, 10–90 s). Deadline for a First Scan (single or group); raise it for 400K+ object games that time out. Next Scan re-reads only the existing candidates and is fast. |

If a First Scan stops at its deadline or at **Max**, the status line says `⚠ truncated (…s deadline / result cap)` and later refines keep reminding you that the set was partial.

A First Scan shares the CPU with other heavy work running in the same game at the same time, such as a snapshot capture or an AI client's scans through the [MCP server](MCP-Server), so it can take longer while that work runs.

These options (and the type, scan type, rounding mode and **Case sensitive**) are remembered between sessions.

### Rounding mode (for numeric scans)

**Rounding:** **Round** (default), **Trunc**, **Ceil** — how a fractional float/double *target* is reduced to the integer the game *displays* before comparison:
- **Round**: 10.9 → 11; Between 10.9–11.1 → 11–11.
- **Trunc**: 10.9 → 10; Between 10.9–11.1 → 10–11.
- **Ceil**: 10.1 → 11; Between 10.1–11.1 → 11–12.

Float/Double field values are used as-is; the mode only matters when a fractional target or bound is compared with an integer field. A hint line under the inputs explains the current mode.

### Results grid

Columns: **Class.Field** | **Type** | **Origin** (Reflected vs Native-C) | **Value** | **Offset** | **Address** | **Instance** (object name). Clicking a column header sorts the whole result set (except **Origin**).

**Action buttons per row:**
- **Live** — jump to Live-Walker, focused on this field within the instance.
- **inst** — open the [Instances](Instances) tab with this field's owning class filled in, and run the search.
- **Addr** — copy the field's absolute memory address.
- **HEX** — show the field's address in Cheat Engine's hex view.
- **+CE** — add the field to Cheat Engine's address list as a record of its type, ready for CE's "Find out what accesses this address".
- **🔗** — show related objects (components, GAS AttributeSets, Controller↔Pawn) for this instance in the [Related](Related) tab.
- **📊 Pivot** *(experimental)* — send this field to the [Class Pivot](Class-Pivot) tab as a **projected value** across its class's instances (Class Pivot groups by identity or a separately-chosen key field, not by this field). Shown only when the experimental Class Pivot tab is available.
- **🌍** — Locate in GWorld: find the shortest pointer path from GWorld down to this instance, open in Live-Walker.
- **⚙** — Locate in GameEngine: same as GWorld but rooted at UGameEngine (reaches engine-owned objects GWorld can't).

**HEX** and **+CE** need the AOBMaker plugin in Cheat Engine and are disabled without it; see [AOBMaker Integration](AOBMaker-Integration).

**Filter & Sort** (row above the grid; runs in the DLL over the full result set):
- **Filter:** — one case-insensitive substring matched against any column (class, field, type, value, origin, offset, address, instance). It is a single phrase — spaces are not split into separate keywords here. The box remembers keywords that found something and offers them again. The grid keeps your place while you type: rows you selected stay selected and on screen, and clearing the keyword brings the first selected row to the top.
- **Sort:** picker — Scan order, Value, Class, Field, Type, Offset, Address, Instance; **Desc** toggle.
- **Class filter** — tick classes to hide their rows (the picker shows each class's hit count; **Auto-detect** pre-ticks obvious engine/system noise).
- Paging: the grid shows the first 1,000 rows; the line under the grid shows how many are loaded, and **Load More** fetches the next page.

---

## Multi-Value / Group Scan

Find objects holding **all of 2–4 values simultaneously at distinct offsets** — far more selective than individual single-value scans. Example: locate a stats object by matching Str=24, Def=18, Dex=15, Int=20 *together*. The order of the values doesn't matter.

### Basic workflow

1. Switch the toggle at the top from **Single value** to **Multiple values (group)**.
2. **Enter 2–4 values** — one per row; add or remove rows with **+ value** / **− value**. Each row has:
   - **Data type** — `NumericNoByte` (default) or `NumericAll`.
   - **Scan type** (Exact / Bigger / Smaller / Between; Next Scan also allows Changed / Unchanged / Increased / Decreased).
   - **Value** box; hidden for the previous-value types.
   - **to** box (only for Between), with a live range preview.
3. Click **Group First Scan** to find objects matching ALL values at once.
4. Click **Group Next Scan** to refine — e.g. enter new values or switch to Unchanged to narrow further. **New Group Scan** ends the session.

### Group-specific options

| Control | Behavior |
|---|---|
| **Deep (nested containers)** | Default OFF. Each numeric TArray / struct-array element becomes its own match block, so the group is matched *within* one array element. A field found inside an element is named with that element's index once, e.g. `Items[3].Count`, and the **Filter:** box matches the name as shown. |
| **Cross-object (owned components)** | Default OFF. Fold each actor's owned sub-objects (components, GAS AttributeSets) into the actor's match block, so a group distributed across {actor, its components, attribute sets} is found (e.g. Health on the pawn + Gold on an InventoryComponent). The slot's field name then shows the path (e.g. `HealthComp.CurrentHealth`). |
| **Native-C (raw)** | Default OFF. Include unmanaged holes in each object's block (object body only, up to 64 raw values per object). Works best with distinctive values. |
| **Newest first** | Default OFF. Walk newest-first (auto-checked with Native-C). Uncheck if the target is an early-spawned, low-index object. |
| **Skip Engine/System noise** | Default OFF. Same pre-filter as single-value. |
| **Rounding:** | Shared with single-value; applies to all rows. |
| **Timeout:** | Shared with single-value. |
| **Leaves/slot:** | 8–4096, default 256. How many matching fields to *keep* per value on each object. The kept list is what a later Changed / Decreased / Unchanged scan re-reads, and fields are collected base-class first — so a small setting can hide an object's own fields behind inherited ones. Raise it only for objects with unusually many numeric fields. |

Group mode has no **Game classes only** or **Max:** of its own: a group scan uses the values set in single-value mode. Switch the toggle to **Single value** to see or change them.

### Group results (master-detail)

Top grid: rows = matched objects. Columns: **Class** | **Instance** | **Matched values**, plus an **inst** button (open the class in [Instances](Instances)). **Matched values** shows the current value of *one* example field per slot; an object usually satisfies the group in several ways, and a suffix like `(+35)` means 35 other fields on this object also matched that value.

**Select a row** to expand the **detail panel** below it:
- **Locked offset table** (when every slot has converged to a single offset) — e.g. "🔒 Class — Str@0x20, Def@0x24, Dex@0x28, Int@0x2C".
- One line per slot: 🔒 when locked (or `×N` = N matching fields) | field and value | buttons **All fields** (only when the slot matched more than one field — lists every matching field by name, each with **Live** / **Addr** / **HEX** / **+CE** / **📊 Pivot** / **🌍**; press again to collapse), **Live**, **Addr**, **HEX**, **+CE**, **📊 Pivot** *(experimental — shown only when [Class Pivot](Class-Pivot) is available)*, **🌍**, **⚙**. **HEX** and **+CE** work as on a single-value row; a slot with no address of its own shows neither.

All handoffs (**Live**, **Locate**, **Addr**) behave as in single-value mode; cross-object slots open the owning sub-object (component/AttributeSet).

**Filter & Sort** (runs in the DLL): the **Filter:** box matches class / instance / field / value, and here **space = AND** — each word must match something on the object, possibly different fields. Naming two fields (e.g. `tickcount frozenint`) is also how you ask a row to show that specific pairing. The box remembers keywords that found something. Sort by Scan order / Class / Instance / First value / First offset, with **Desc**. A **Class filter** and **Load More** paging work as in single-value mode.

---

## Native-C Fields — Finding Non-UPROPERTY Values

By default, Value Search **only sees UPROPERTY-reflected fields**. Many games store gameplay values (HP, MP, stamina, stats) as plain C++ members **without** the `UPROPERTY()` macro — these are invisible to reflection.

### Why Native-C scanning matters

- **The problem:** A reflected field-walker reads only property metadata; unmanaged bytes are skipped. Cheat Engine's raw scan finds them; Value Search could not.
- **The solution:** Enable **Native-C (raw)** to also scan the **unmanaged holes** — byte ranges within each object (from after the UObject header to the class's size) that no UPROPERTY covers. The scanner uses a "Guess What" heuristic to interpret raw bytes at your chosen width.

### How it works

1. Turn on **Native-C (raw)** (single or group mode). The banner changes to a reminder that the first scan is noisy.
2. Pick your **Data type** (numeric only: Int32, Float, etc. — no strings, vectors, or bools).
3. **First Scan is intentionally noisy** — any matching bytes at a hole offset are a hit. **Narrow by:**
   - **Game classes only** (skip engine noise).
   - **Class filter** on the filter row (hide obvious non-targets).
   - **Newest first** to keep fresh instances (auto-enabled).
4. **Next Scan to converge:** change the value or use **Changed** / **Unchanged** / **Increased** / **Decreased** to re-read and prune the noisy first results.

### What you'll see

Matched rows show the **Origin** column:
- **Reflected** — a normal UPROPERTY field.
- **Native-C (Int32)** — a raw hole read as Int32 (the width the scan matched). A raw hole has no field name: **Class.Field** shows its offset instead, as `<raw@0x…>`.

### Deep + Native-C

When **both Deep and Native-C** are enabled, the raw scan additionally reaches *inside struct-array elements* — e.g. a value inside a TArray of a USTRUCT with no UPROPERTY members. Even heavier and noisier; pair with distinctive values + Next Scan refine.

---

## Locate in GWorld / GameEngine

After a successful scan, click **🌍** (Locate in GWorld) on a result row to find the shortest pointer path from the global `GWorld` down to that instance, and jump to Live-Walker showing the chain.

**🌍 GWorld** — Reaches world-rooted actors (Pawns, NPCs, items, destructibles, etc.).
**⚙ GameEngine** — Reaches engine-owned objects instead (GameInstance, LocalPlayer, engine systems). Use when the instance is not in the world graph; for most world actors, use 🌍.

If no path is found (for example the instance has been freed since the scan, or it is deeper than the search depth), Live Walker shows a box explaining why.

---

## Tips & Gotchas

- **Containers (TArray, TSet, TMap)** — Every element is scanned and appears as `FieldName[index]`. Arrays over 10,000,000 elements are skipped as a corruption guard.
- **Paging** — After a scan, click **Load More** to fetch additional pages. Filter/Sort run on the full session in the DLL; the grid always shows the loaded window.
- **Session lifetime** — A session persists until you click **New Scan**, start another **First Scan**, or the UI disconnects from the game; switching tabs keeps it. **Next Scan** re-reads the current candidate set; **New Scan** discards it and resets for a fresh query. A session (single or group) belongs to the program that started it: another program connected to the same game, such as an AI client through the [MCP server](MCP-Server), runs scans of its own and cannot end or refine yours.
- **Value2 (Between)** — When Scan type is **Between**, the upper bound is required; the live preview shows the coerced integer + literal float ranges under your chosen rounding mode.
- **Case sensitive** — Only shown for string types (FString, FName, FText); default is case-insensitive (Cheat Engine style).
- **Vectors** — Enter FVector / FRotator as `X,Y,Z` (e.g. `10.5,20.3,30.1`).
- **Small values + NumericAll** — Searching for 0, 1, or 255 with NumericAll (includes 1-byte fields) will match a huge number of fields across all objects; use NumericNoByte or a larger/more distinctive value to avoid flooding.
- **Native-C first scans truncate** — On large games, noisy raw scans may hit the result cap before scanning all objects. **Newest first** ensures the survivors are the most-recently-allocated (freshest gameplay instances), not ancient CDOs. **Game classes only** pre-filters noise. Converge with **Next Scan** after narrowing.

---

## Cross-references

- [Instances](Instances) — Find instances of a class by class name or object name.
- [Live-Walker](Live-Walker) — Inspect a UObject and walk its pointer chains; export Cheat Engine scripts.
- [Related](Related) — An object's components, AttributeSets and Controller↔Pawn.
- [AOBMaker Integration](AOBMaker-Integration) — what **HEX** and **+CE** need, and what they send to Cheat Engine.
- [Home](Home) — Overview and feature index.

See the repo [README](https://github.com/bbfox0703/UE5CEDumper#readme) for build & usage instructions.
