🌐 **English** · [繁體中文](Interesting-Funcs-and-Props-zh-TW) · [日本語](Interesting-Funcs-and-Props-ja-JP)

# Interesting Funcs and Props

Instead of hand-scanning thousands of UFunctions and UPROPERTY fields, the **Interesting Funcs** and **Interesting Props** tabs surface high-value ones via keyword scoring and structural heuristics — so a Cheat Engine table-maker jumps straight to candidates like teleport / damage / money functions, or HP / gold / stat properties in unconventional locations.

## Interesting Funcs Tab

### Overview

The **Interesting Funcs** panel scans all UFunctions across loaded UClasses, scores each by keyword matches in the function and class names (e.g. "Teleport", "GiveMoney", "Kill"), reflection flags (BlueprintCallable, BlueprintEvent, …) and class-name bonuses, then ranks by combined score descending. Functions scoring **below** the threshold of 5 are hidden by default; tick **Show All (incl. low-score)** to include them.

### Workflow

1. Click **Load** to scan all UFunctions (takes 2–10 seconds on large games with 1M+ objects). Scoring is done in the UI; the status row reads `N functions from M of T classes (K above threshold 5, scanned N objects)`. The list is capped at 100,000 functions — if it is reached, the status line says so.
2. Filter results using:
   - **Game Only** – skip /Script/Engine and other engine packages (~5x smaller result set for typical games). Takes effect on the next **Load**.
   - **Filter** box – matches function name OR class name (case-insensitive; e.g. "Money" finds both AddMoney and PlayerInventory::AddMoney). Separate words with spaces to require all of them (AND). The box remembers keywords that found something.
   - **Category** dropdown – All / Stats / Inventory / Movement / Combat / Utility / Gameplay / Other (the category comes from the strongest-scoring keyword group per function).
   - **Show All (incl. low-score)** – include all functions, even below-threshold ones (useful when you know a function exists but the scoring didn't rank it high).
   - **Gameplay Actions** – opt-in extra keyword pack for character-control, world-interaction and shop verbs (Dash / Dodge / Roll / Climb / Interact / Use / Open / Buy / Sell / Shop / Vendor / Trade …), so a plain `OpenShop()` or `Dash()` clears the threshold. It re-scores the loaded list in place, no reload needed. Noisier by design.
   - **BP/Exec only** – show only functions flagged BlueprintCallable or Exec (gameplay entry points are almost always one of these); hides native getters and engine plumbing. Display filter only.
   - **Class filter** – click to open the class picker and tick noisy classes (UI widgets, system components) to hide them; **Auto-detect** pre-ticks obvious engine/system noise.
3. Select one or more rows (Ctrl/Shift+click) to batch-generate a Cheat Table or inspect individual functions.

### Key Toggles and Actions

| Control | Purpose |
|---------|---------|
| **Game Only** | Exclude engine packages (/Script/Engine, /Script/CoreUObject, …). Re-**Load** to apply. |
| **Filter** | Function or class name, case-insensitive; space = AND. |
| **Category** | All, Stats, Inventory, Movement, Combat, Utility, Gameplay, Other. |
| **Show All (incl. low-score)** | Bypass the score threshold (5) and display all functions. |
| **Gameplay Actions** | Add the gameplay-action keyword pack to scoring (re-scores in place). |
| **BP/Exec only** | Only BlueprintCallable or Exec functions. |
| **Clear** | Reset Filter, Category, Show All and BP/Exec only (Gameplay Actions is a scoring mode and is left as is). |
| **Class filter** | Opens the class picker; tick to hide classes. |

**Game Only** and **Show All** are remembered between sessions.

### Result Columns

- **Score** – numeric score used for ranking; hover for the breakdown (keyword hits, class bonus, flag bonus).
- **Cat** – category label + color.
- **Class** – owning UClass name.
- **Function** – UFunction name.
- **Flags** – short reflection flags: BC (BlueprintCallable), BE (BlueprintEvent), BP (BlueprintPure), Const, Exec, Native, Event, Static.
- **Params** – parameter count and total size, e.g. `2 (16B)`.
- **Uses** – class fields this function reads/writes (filled by the **⤋ Props** batch; e.g. "2 · Health, Mana" or "0"; `n/a` means the function could not be analysed, ` ⚠ partial` that the analysis stopped early).

### Per-Row Actions

| Button | Action |
|--------|--------|
| **inst** | Open this function's class in the [Instances](Instances) tab (fills in the class name and runs the search). |
| **Props** | List the properties this function reads/writes (dialog). Blueprint functions are analysed from their bytecode; native C++ functions are analysed heuristically from their machine code (a **Conf** column shows confidence — verify such hits in CE). **Class fields only** (on by default) hides the function's locals. |
| **Live** | Open in Live Walker. If no live (non-CDO) instance exists, falls back to Class Struct; auto-expands the Functions section and selects the row. |
| **🌍** | Locate in GWorld — find a live instance of this function's class, show the pointer path from GWorld to it (stops at the parent that points to it). |
| **⚙** | Locate in GameEngine — find a live instance of this function's class, show the pointer path from the live UGameEngine to it. Reaches engine-layer objects GWorld can't; for most world actors use 🌍. |
| **AA(B)** | Copy AA Script (Baked) — open the Baked Invoke dialog for this function. The script needs `ue5_invoke_helper.lua` in your CE table (**Tools → Inject Helper into Current CE Table**, or **Tools → Export CE Helper Lua File...** and add it by hand). |
| **Name** | Copy bare function name to clipboard (no class prefix, so it pastes directly into CE scripts). |

### Batch Actions

- **⤋ Props** – fill the Uses column for selected rows (or all shown rows if none selected), so you see field references without opening per-row dialogs. Fast — each call analyses one function only; a confirmation appears above 100 rows. Shows progress; cancellable with **✕ Cancel**. Cached across filter changes (a re-run skips rows already done, except partial ones).
- **📦 Generate CT** – generate a .CT file with baked-invoke entries for every selected row (Ctrl/Shift+click to multi-select first), grouped by category, and save it. For functions with parameters, the helper zero-fills the PARAMS buffer; edit the baked PARAMS table in Cheat Engine before activating. Rows must have a valid class and function name.

### Status and Indicators

- **Progress bar** – visible during Load; status shows "Loading all UFunctions (this can take 2-10s on large games)...".
- **Status text** – final count, contributing / scanned classes, rows above the threshold, and scanned-object count. Recomputed when **Gameplay Actions** re-scores.
- **Class filter note** – `N hidden by class filter` (helps distinguish empty grids caused by stale filters from genuine misses).
- **AOBMaker note** – shown when the Cheat Engine AOBMaker plugin is unreachable: the reason (e.g. "AOBMaker not connected — open Cheat Engine with the AOBMaker plugin loaded") followed by "— AA Script export will fall back to clipboard". AA(B) still works via the clipboard.

---

## Interesting Props Tab

### Overview

The **Interesting Props** panel searches for high-value properties using a keyword-driven approach — it runs one batched search for a list of seed keywords (HP, Damage, Gold, Speed, etc.), scores the results by keyword matches and structural heuristics, deduplicates, and displays them ranked by score. A standout feature: the **⚠ Unusual** badge highlights properties whose owning class sits outside the conventional Character/Pawn/PlayerState hierarchy — LocalPlayer, HUD, GameViewportClient, CheatManager — the places a CE maker might miss but cheats often hide.

### Workflow

1. Click **Load** to run the seed-keyword search and score the results. The status text shows the search phase, then the scoring phase ("Scoring + dedup (N raw hits across M classes)..."), and finally e.g. "523 unique properties (threshold 4+: 108, ⚠ unusual: 12)". Each keyword returns at most 200 rows; if some keywords hit that cap, the status line lists them.
2. Filter results using:
   - **Game Only** – skip engine packages (recommended on — game-specific properties are cheat-table targets). Takes effect on the next **Load**.
   - **Filter** box – property name OR class name, case-insensitive; space = AND; remembers keywords that found something.
   - **Category** dropdown – All / Stats / Combat / Resources / Movement / Utility / Timing / Other.
   - **⚠ Unusual Only** – show only properties whose owning class is in the Unusual Location list (LocalPlayer / GameViewportClient / HUD / CheatManager). This is the key differentiator from regular Property Search: it surfaces the hidden gems.
   - **Show All (incl. low-score)** – include all properties, even below-threshold ones (threshold is 4).
   - **Class filter** – hide noisy classes.
3. Select rows (Ctrl/Shift+click) to batch-find functions that reference them or generate a freeze-based Cheat Table.

### Key Toggles and Actions

| Control | Purpose |
|---------|---------|
| **Game Only** | Exclude engine packages. Recommended on. Re-**Load** to apply. |
| **Filter** | Property or class name, case-insensitive; space = AND. |
| **Category** | All, Stats, Combat, Resources, Movement, Utility, Timing, Other. |
| **⚠ Unusual Only** | Show ONLY properties in unusual locations (LocalPlayer, HUD, GameViewportClient, CheatManager). |
| **Show All (incl. low-score)** | Bypass the score threshold (4) and display all properties. |
| **Clear** | Reset Filter, Category, Unusual Only, and Show All to defaults. |
| **Class filter** | Opens the class picker; tick to hide classes. |

**Game Only**, **⚠ Unusual Only** and **Show All** are remembered between sessions.

### Result Columns

- **Score** – numeric score used for ranking; hover for the breakdown.
- **Cat** – category label + color.
- **⚠ Location** – shows **⚠ Unusual** when the property is in an Unusual Location. Sortable. Hover for score details.
- **Class** – owning class name.
- **Property** – UPROPERTY name.
- **Type** – UE type (BoolProperty, IntProperty, `StructProperty (GameplayAttributeData)`, etc.).
- **Offset** – hex offset in the class instance.
- **Funcs** – functions that reference this property (filled by the **⤋ Funcs** batch; e.g. "2 · AddHealth, TakeDamage"; `N+` = capped, ` ⚠ partial` = timed out).

### Per-Row Actions

| Button | Action |
|--------|--------|
| **inst** | Open this property's class in the [Instances](Instances) tab (fills in the class name and runs the search). |
| **Find Funcs** | List the Blueprint/script UFunctions that read/write this property (static bytecode cross-reference scan; native C++ code is not covered). Opens the same dialog as the [Properties](Properties) tab. Time-intensive (full game-wide bytecode sweep per row). |
| **Live** | Open this property's class in Live Walker (live instance lookup), or fall back to Class Struct if no live instance. |
| **Name** | Copy bare property name to clipboard. |
| **🌍** | Locate in GWorld — find a live instance of this property's class, show the pointer path from GWorld to it (stops at the parent that points to it). |
| **⚙** | Locate in GameEngine — find a live instance of this property's class, show the pointer path from the live UGameEngine to it. Reaches engine-layer objects; for most world actors use 🌍. |

### Context Menu (Right-Click on Grid)

- **Find functions using this field** – same as the per-row **Find Funcs** button.
- **Pivot this property…** *(experimental)* – send this field to the [Class Pivot](Class-Pivot) tab as a **projected value** to inspect across the owning class's instances (Class Pivot groups by identity or a separately-chosen key field, not by this field). Shown only when the experimental Class Pivot tab is available.

### Batch Actions

- **⤋ Funcs** – find functions that reference selected rows (or all shown rows if none selected). Each call runs a full game-wide bytecode sweep (hundreds of ms each), so a confirmation appears above 25 rows. Fills the Funcs column inline; cancellable with **✕ Cancel**. Cached across filter changes.
- **📦 Generate CT** – generate a .CT file with freeze entries for every selected row (Ctrl/Shift+click to multi-select first), grouped by category, and save it. Only freeze-supported types are included (numeric, enum, bool); struct / array / string / other non-scalar rows are skipped, and so are packed bools whose bit could not be resolved — the status line says how many were skipped. Each entry uses `ue5_freeze_helper.lua` — embed it in the table via **Tools → Inject Freeze Helper into Current CE Table**, and edit `CFG.value` in CE before enabling.

### Status and Indicators

- **Progress bar** – visible during Load.
- **Status text** – final unique property count, threshold-qualified count, and unusual-location count (e.g., "523 unique properties (threshold 4+: 108, ⚠ unusual: 12)"), plus the capped-keyword notice when it applies.
- **Class filter note** – `N hidden by class filter`.

---

## Score and Scoring

Both panels score in the UI, from fixed built-in tables. Keywords are matched as whole name tokens (e.g. `MaxHP` → `Max` + `HP`), so a short keyword like "HP" does not fire inside an unrelated word. Scoring components:

- **Keyword hits** – matches against a curated keyword list per category (e.g. "Teleport", "Health", "Gold"). More keywords matched = higher score. Funcs match the function name *and* the class name; Props match the property name.
- **Class bonus** – the owning class name is scored too (e.g. Character, PlayerController, PlayerState, GameMode add points; animation, sound and particle classes subtract). Applied once per function/property, not per keyword.
- **Flag bonus** (Funcs only) – BlueprintCallable +2, BlueprintEvent +1, a pure/const getter with at most one parameter +1, a parameter block over 64 bytes −1.
- **Structural bonus** (Props only) – a GAS `GameplayAttributeData` field gets a large boost (enough to show up on its own), time structs count as Timing, SaveGame / BlueprintVisible fields gain a little, editor-only fields lose points, and a value keyword on a container or pointer type is nudged down.
- **Stat pair bonus** (Props only) – fields forming a Current/Max family in the same class (Health + MaxHealth) each get +2.
- **Unusual location bonus** (Props only) – properties in LocalPlayer / HUD / GameViewportClient / CheatManager receive a boost and the ⚠ badge.

Thresholds: Funcs 5, Props 4. Use the **Show All** toggle to see everything.

---

## Handoffs and Cross-Tab Navigation

| Action | Destination | Pre-fills |
|--------|-------------|-----------|
| **inst** button | [Instances](Instances) tab | Class name; runs search |
| **Live** button | Live Walker or Class Struct | Class instance or metadata; Funcs: expands the Functions section and selects the row |
| **🌍** button | Live Walker | Pointer path from GWorld to a live instance (parent mode) |
| **⚙** button | Live Walker | Pointer path from GameEngine to a live instance |
| **Props** (Funcs) / **Find Funcs** (Props) | Dialog | Field cross-reference results (no tab change) |
| **📦 Generate CT** | Save dialog | Generated .CT file (baked-invoke or freeze format) |
| **Pivot this property…** (Props, right-click) *(experimental)* | [Class Pivot](Class-Pivot) tab | The field, projected as a value across its class's instances (shown only when Class Pivot is available) |

---

## Tips and Gotchas

- **Keyword misses**: The keyword lists are finite (HP, Damage, Gold, Speed, etc.). A property or function outside them won't score high even if it's game-relevant. Workaround: use the Filter box, check **Show All**, turn on **Gameplay Actions** for action verbs, or use the [Properties](Properties) tab to search a name directly.
- **Native functions in Props**: Blueprint functions are analysed exactly from bytecode; native (C++) ones only heuristically from machine code, and some cannot be analysed at all (`n/a`). The **Find Funcs** direction (Props tab) sees Blueprint/script callers only.
- **Unusual-location filtering is powerful**: When chasing a cheat, toggle **⚠ Unusual Only** to highlight properties developers tucked into LocalPlayer, GameViewportClient, or HUD — the places a raw class hierarchy search would miss.
- **Batch "⤋ Funcs" is slow**: Each property triggers a full game-wide bytecode scan (~hundreds of ms). Pre-select 5–10 high-confidence rows, or cancel if it's taking too long.
- **Freeze-script generation skips complex types**: Struct, array, string and other non-scalar properties are left out of the Cheat Table (the status line gives the count). Use the [Properties](Properties) tab or Class Struct for deep manual inspection.

---

## Related Pages

- [Live-Funcs](Live-Funcs) — the **behaviour-based** counterpart: find a function by *performing* the action and seeing what fired, instead of guessing its name.
- [Properties](Properties) — search properties by name, with Freeze and Force field.
- [Live-Walker](Live-Walker) — walk and inspect live objects in the GWorld graph; used to drill into function/property targets discovered here.
- [Value-Search](Value-Search) — scans reflected property values (plus raw bytes in the opt-in Native-C mode); complements Interesting Props by finding values you know but whose property name you don't.
- [Instances](Instances) — instance finder; used by the per-row **inst** handoff to pre-fill class name and search for live objects.
- [Quick-Start](Quick-Start) — overall workflow guide.
- [UE5CEDumper README](https://github.com/bbfox0703/UE5CEDumper#readme) — project overview and feature summary.
