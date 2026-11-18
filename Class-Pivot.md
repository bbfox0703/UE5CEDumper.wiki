🌐 **English** · [繁體中文](Class-Pivot-zh-TW) · [日本語](Class-Pivot-ja-JP)

# Class Pivot

> ⚗ **Experimental tab** (off by default). Works over captured [snapshots](Snapshot) (or a live DataTable). To show it, tick the faint check box at the bottom of the [System](System#experimental-features) tab; its tooltip reads **Enable advanced experimental features**. Once this tab has been opened, the experimental features stay on until the UI restarts.

The **Class Pivot** tab is a **spreadsheet-style pivot** over a game's data. It groups **one class's instances by a key** (a key field's value like `ItemID`, or by object identity) and **projects the value fields per group** — so you can see, at a glance, every inventory item by `ItemID` with its Count, or every enemy by team with its stats.

Differing values inside one group render as a **collision** `⟨N: v1, v2, +M⟩`. Since a snapshot capture is all-numeric, keys are int/enum IDs.

---

## Not sure which class to pivot? Start with Discover

The **🔍 Suggest targets — find what changed** panel is the automatic front door:

1. Capture **2–4 snapshots** around an in-game action you want to isolate (spend gold, take damage, …) — tick them in the picker (**oldest → newest = Before … After**).
2. **🔍 Discover** ranks the **(class, property)** targets that **moved** — scored by how much each looks like game state (named fields, specific changes, low noise).
3. Pick a row and **Use → (pivot this)** to load it into the pivot below (a struct-array target loads under the **Snapshot Array** source). No class/key guessing.

Discover result columns: **Class · Property · Changed · Δ · Category · Shape · Sample (oldest → newest) · Score**. A class can have two properties of the same name (a subclass can declare a name its parent already uses); Discover keeps them apart and labels each with its offset, like the field picker (`Name@+0x…`).

Snapshots marked **⚠** in the [Snapshot](Snapshot) tab's list are not offered here or in the **Pivot target** section below.

> **ⓘ How it works & limits:**
> - Capture 2–4 snapshots around the action (Before … After).
> - Use **3–4** to separate a one-time change from constant per-frame noise (rotation, timers, positions); with only 2, both just look "changed".
> - Only fields that **moved** appear — a value that never changed between your captures won't show.
> - Across a game restart, only objects that re-appear with a **stable identity** (GameInstance / PlayerState / Pawn / components / GAS) re-join reliably; randomly-spawned actors may not.
> - The scan covers the numeric fields captured in the snapshots and runs as a query over the snapshot database; on a large capture it can take several seconds (cancellable).

---

## Pivot target — Source · Snapshot · Class

The **⚙ Pivot target** section (collapsible) chooses what to pivot. Pick a **Source**:

| Source | What it pivots | Key |
|--------|----------------|-----|
| **Snapshot** | One class's instances in a captured snapshot. | A **key field** value, or object **identity** (see Group by). |
| **Snapshot Array** | A captured **struct array** (e.g. `Cargo`), chosen in **Array field:**, by its inner-key value. | **Key = inner-key value** — reorder- and session-immune. |
| **DataTable** | A live game **DataTable** (use **🔄 Find DataTables** to list them; needs a live connection). | **Key = RowName** — zero-config, no discovery needed. |

A DataTable's values are read live, so an enum column, `TEnumAsByte` included, shows the enumerator's name.

For the Snapshot sources, pick the **Snapshot** and filter the **Class** list (type to filter, then pick; space = AND, and the box remembers keywords that found classes). Then **Run Pivot**. To reach the underlying object, select a group and use **Open in Live Walker**, **Copy Address** to hand the group's representative instance to Cheat Engine, **HEX** to show it in Cheat Engine's hex view, or **🌍** / **⚙** to Locate it in GWorld / GameEngine. For the DataTable source, the address these buttons use is the selected row's data. These buttons work only when the pivoted results come from the current game session — an address from an earlier launch is stale. **HEX** also needs the [AOBMaker](AOBMaker-Integration) Cheat Engine plugin; without it the button is disabled.

### Group by (key mode)

For the plain **Snapshot** source, **Group by** chooses how instances are keyed (the **Snapshot Array** and **DataTable** sources have no Group by — they always key by the inner-key value / RowName respectively):

- **Identity (object path)** — groups spawn-normalised siblings (`BP_Enemy_C_0` / `_1` / …) together. Good for "all instances of this class".
- **Field** — group by the **Key field:** value (the best key field is suggested automatically from type, name and cardinality). This is the right choice for **transient objects** whose object path is identical (e.g. `//Engine/Transient/Item`) — Identity mode would merge them all into one group, but a Field key like `ItemID` keeps them separate.

### From another tab: Pivot this property…

Right-clicking a field in [Live Walker](Live-Walker), [Properties](Properties) or [Interesting Properties](Interesting-Funcs-and-Props) offers **Pivot this property…**; in [Value Search](Value-Search) it is the **📊 Pivot** row button. It switches to this tab with the **Snapshot** source, selects that class in the newest snapshot and ticks the field as a value; then press **Run Pivot**. A field that is part of a struct array is pointed to the **Snapshot Array** source instead.

---

## Field picker

Tick which columns matter:

- **Key** — add this field to the group **key**. The key becomes the **Key field** plus every ticked field, so ticking one builds a **composite key** — e.g. `(Team · Slot)` groups by the combination (**Field mode only**).
- **Value** — project this field's value per group (the pivot's output columns).

The picker also shows each field's **Type · Distinct · Instances · Key score** — the **Key score** hints which field makes a good key (high-cardinality, ID-shaped fields score best).

When a class has two properties of the same name (a subclass can declare a name its parent already uses), the picker lists each copy with its offset, for example `Health@+0x2A8` and `Health@+0x3C0`. A **Pivot this property…** handoff ticks the copy you picked.

## Results

One row per group, with columns **Count · Key · Projected values**, and a **filter results…** box (space = AND, with keyword memory). The list keeps your place while you type: an edit that leaves the same rows does not move it, and the selected row stays selected and on screen. A group whose members disagree on a projected value shows the collision form `⟨N: v1, v2, +M⟩`, which is itself a signal (a field that's constant within a group but varies across groups is likely that group's identity/stat).

## Hidden classes (Pivot only)

Right-click a class in the class list and choose **Hide selected class from picker** to keep the list focused; hidden classes appear as removable chips under **Hidden classes (Pivot only):**, with **Clear all** to restore them all. This denylist is scoped to the Pivot tab — Snapshot Diff and SPC Query keep their own.

---

## Related Pages

- [Snapshot](Snapshot) — capture the snapshots Class Pivot (and Discover) work over.
- [SPC Query](SPC-Query) — the *direction-chain* view of the same snapshots (per-field, across N snapshots).
- [Detect Stats](Detect-Stats) — a quicker, less precise "which field is HP/MP/Gold" guesser.
- [Live Walker](Live-Walker) — where **Open in Live Walker** / **🌍** / **⚙** land.
