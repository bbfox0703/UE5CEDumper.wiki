🌐 **English** · [繁體中文](SPC-Query-zh-TW) · [日本語](SPC-Query-ja-JP)

# SPC Query

> ⚗ **Experimental tab** (off by default). Needs captured [snapshots](Snapshot). To show it, tick the faint check box at the bottom of the [System](System#experimental-features) tab; its tooltip reads **Enable advanced experimental features**. Once this tab has been opened, the experimental features stay on until the UI restarts.

The **SPC Query** tab finds fields (Single mode) or objects (Group mode) whose value followed a specific **direction chain across a *sequence* of snapshots** — **no type and no value needed**. You pick two or more snapshots, say how each one should compare to the previous (**Increased / Decreased / Unchanged / Changed**), and run.

> This is Cheat Engine's **"Unknown Initial Value" + Increased/Decreased** scan, generalised across **persisted snapshots and game restarts**. Where the [Snapshot](Snapshot) Diff compares exactly two snapshots, SPC chains a predicate across *N* snapshots — and its **Join** modes can follow the same field across separate play sessions.

A **Mode:** toggle — **Single field / Group (Multiple Values)** — switches modes (mirrors the Snapshot Diff/Group and Value Search Single/Group toggles).

---

## Single mode — one field's value sequence

Find every field whose value sequence matches the direction chain you set.

### Query controls

- **Join** — how a field is matched across snapshots:
  - **Strict** — same class + normalised path + offset (fewest false positives).
  - **Loose** — class + outer chain + name (recovers some spawned objects across sessions). Because it matches by name, it cannot tell apart two properties of the same name in one class (a subclass can declare a name its parent already uses); **Strict** and **In-session** can.
  - **In-session** — same game launch only (exact).

  Until you pick one yourself, Join follows the ticked snapshots: **In-session** when they all come from the same game launch, **Strict** otherwise.
- **Class / Field** — narrow the candidate set before the query runs.
- **Rounding** — how a fractional value-filter bound is reduced for **integer** fields: **Round** (default), **Trunc** or **Ceil**. Float/double fields use the value as-is.

### Snapshot sequence

Tick the snapshots to include. A snapshot marked **⚠** in the [Snapshot](Snapshot) tab's list is not offered here. The **oldest ticked snapshot is the baseline** (its predicate is ignored); each later snapshot's predicate compares it to the **previous ticked one**. Columns: **Use · Label · Captured (UTC) · Session · Compare** (the predicate: **Any / Unchanged / Changed / Increased / Decreased**) **· Value filter · Matches**. Beyond a direction, you can add an optional absolute **Value filter** per row (**Exact**, **Between**, **≥** or **≤**, with `lo` / `hi` bounds); the **Matches** column then previews the coerced integer/float range that filter resolves to (e.g. `→ int 12~13 · float 11.5~13.2`).

Then **Run SPC** (**Refresh** reloads the snapshot list). With only two snapshots ticked a warning appears: a single direction matches very broadly and often hits the result cap (50,000 rows) — add a third snapshot to make the sequence discriminating.

> A hit's row buttons use the ***newest* ticked snapshot's live address** — the current one: **Addr** copies it for Cheat Engine so you can freeze it, **Live** opens it in Live Walker, and **HEX** / **+CE** send it to Cheat Engine. The row buttons work only when that newest snapshot was captured in the current game session; an address from an earlier launch is stale.

### Results

Filter with **Class / Field / Object / Filter all** (space = AND; **Filter all** remembers keywords that found results) and a **First / Last** value range (**Apply range** / **Reset**). The result list keeps your place while you edit the boxes: an edit that leaves the same rows does not move it, and the selected row stays selected and on screen. Columns: **Class · Object · Field · Type · Value sequence**. Each row offers **Live** (open in [Live Walker](Live-Walker)), **Addr** (copy the field's address), **HEX**, **+CE**, **🌍** (Locate in GWorld) and **⚙** (Locate in GameEngine).

**HEX** shows the field in Cheat Engine's hex view, and **+CE** adds it to Cheat Engine's address list as a typed record; both need the [AOBMaker](AOBMaker-Integration) Cheat Engine plugin and are disabled without it. A row for an array element (a **Field** with `[N]` in it) is refused, because the snapshot kept only its owner's address; the status line says so. For the same reason, **Addr** on such a row copies the owning object's address, not the element's.

### Noise picker

Below the results, the collapsible **Noise picker — top classes in this result** lists the classes flooding the result set (**Hide · Class · Hits · Sample fields**). Tick the noise classes and press **Apply & re-run** to add them to this game's denylist and run the query again; **Reset ticks** clears the ticks. The **Active denylist for this game** shows the hidden classes as buttons — click one to remove it, or **Clear all**. This denylist belongs to SPC Query alone: [Snapshot](Snapshot) Diff and [Class Pivot](Class-Pivot) keep their own lists.

---

## Group mode — objects holding several sequences

Find **objects that hold all of 2–4 fields at distinct offsets, where *each* field follows its own direction chain** across the snapshots. For example, over `[full, damaged, healed]` snapshots: **Current HP** goes `· → ↓ → ↑` while **Max HP** goes `· → = → =`.

- **Join**, **Class / Field**, **Rounding** and **Refresh** work as in Single mode.
- **Values (width scope per value):** — **+ value / − value** add or remove value slots (2–4); each slot has its own width scope (`NumericNoByte` / `NumericAll`).
- **Editing:** — picks **which value's chain the snapshot grid below edits**. Pick a value, then set that value's **Compare + Value filter** down the snapshot rows; repeat for each value.
- Tick at least two snapshots, the same way as Single mode.
- **Find group** runs it (**Clear** resets); it returns objects where **every** value's chain holds **at the same time**.

Results are **master-detail**: one row per matched object (**Class · Object · Matched values**); expand a row to see each value's matched field, its **Pattern** (the direction chain), offset, type and value. **Matched values** shows one example field per value — `(+N)` means N other fields on that object matched it too. The object row has **Live**; the expanded rows have **Addr · HEX · +CE · 🌍 · ⚙**. They need the newest ticked snapshot from the current session, as in Single mode, and a value that matched an array element is handled as in Single mode: **HEX** / **+CE** refuse it, and **Addr** copies the owning object's address.

---

## SPC vs. Snapshot Diff / Group

| | [Snapshot](Snapshot) Diff / Group | SPC Query |
|--|--|--|
| **Snapshots compared** | Exactly 2 (Diff), or 1–2 (Group Mode B) | **N** (a whole ticked sequence) |
| **What it tests** | An exact value change / absolute value | A **direction chain** per field (Increased/Decreased/Unchanged/Changed) |
| **Across sessions** | In-session only | **Join** = Strict / Loose / In-session (can span restarts) |
| **Best for** | "What changed between these two?" | "Which field went down-then-up over my whole run?" |

## Related Pages

- [Snapshot](Snapshot) — capture the snapshots SPC queries; its Diff is the two-snapshot case.
- [Class Pivot](Class-Pivot) — pivot a class's fields across snapshots to read its stat layout.
- [Value Search](Value-Search) — the live-memory "Unknown Initial Value" equivalent (no snapshots).
- [Live Walker](Live-Walker) — where **Live** / **🌍** / **⚙** land (on the newest snapshot's live address).
