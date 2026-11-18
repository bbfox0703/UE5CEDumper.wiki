🌐 **English** · [繁體中文](Snapshot-zh-TW) · [日本語](Snapshot-ja-JP)

# Snapshot

> ⚗ **Experimental tab** (off by default). To show it, tick the faint check box at the bottom of the [System](System#experimental-features) tab; its tooltip reads **Enable advanced experimental features**. Once this tab has been opened, the experimental features stay on until the UI restarts.

The **Snapshot** tab captures **every numeric `UPROPERTY` of every (scoped) object** into a persisted, on-disk snapshot. You can then **diff** two snapshots to see what changed, or **group-match** several values across one snapshot — the classic "which object holds *all* of these numbers?" hunt, but over a captured corpus instead of live memory. Snapshots also feed the [SPC Query](SPC-Query) and [Class Pivot](Class-Pivot) tabs.

Because a snapshot is a full numeric dump, it can be **large** on a big game — the capture controls below exist to keep that in check.

---

## Capturing a snapshot

The **Capture snapshot** panel (collapsible) holds one row of settings:

| Control | What it does |
|---------|--------------|
| **Scope** | Which numeric field **widths** to include: `NumericNoByte` (default — skips 1-byte fields) or `NumericAll` (includes Int8/UInt8, which floods on small values). |
| **Type** | Family narrowing *on top of* Scope: **All numeric** (default), **Integers only** (Int8/16/32/64 ±, drops floats), or **Floats only** (Float/Double, drops integers). Lossy by design — re-capture to bring the other family back. Floats ≈ HP/MP/coords; integers ≈ counts/flags/IDs. |
| **Game objects only** | *On by default.* Skip non-game (engine/transient) objects. |
| **Auto detect Engine/System noise** | *On by default.* Skips pure engine/system classes (UI widgets, textures, sounds, particles/Niagara, anim instances, `/Script` engine packages) **at the source**, so capture is faster and the DB smaller. A gameplay guardrail **force-keeps** any Actor / Pawn / Character / ActorComponent / Controller / PlayerState class — so a player Pawn's X/Y/Z and HP/MP (in components or GAS AttributeSets) are never dropped. Source-level skipping is **irreversible** (re-capture with it off to bring a class back). Distinct from the post-capture **Noise picker**. |
| **Native-C (raw)** | *Opt-in, off by default.* Also captures each object's **unmanaged holes** (non-`UPROPERTY` raw bytes) as synthetic `<raw@0xNN>` fields, interpreted via the Guess-What heuristic and normalized to a numeric type. Lets SPC Query / Class Pivot track **native** values (HP/MP) that reflection can't see. Slower and larger; raw fields join across snapshots by offset. |
| **Per-game quota** | `512 MB` / `1 GB` (default) / `2 GB` / `5 GB` / `Unlimited`. When a capture exceeds the quota, the **oldest** snapshots of this game are dropped automatically (after the capture finishes). |
| **Max size** | *Opt-in in-capture ceiling* (`Off` by default, or `512 MB` / `1 GB` / `2 GB` / `4 GB`). When the live DB crosses this, the capture **stops early and keeps the partial snapshot** (the first-N objects scanned). Unlike the quota — which only evicts whole *older* snapshots *after* a capture — this bounds a *single* oversized capture. Use it (with **Estimate size**) on large games. |
| **Label** | Optional name (defaults to a timestamp). |

Two buttons finish the job:

- **Estimate size** — a pre-flight check: it walks a small **sample** of objects with the current options, models the on-disk cost, and extrapolates to the full object count **without writing the DB**. Gives a `~X GB` go/no-go before you commit to a multi-GB capture.
- **Capture Snapshot** — run the capture. **Cancel** appears while a capture (or estimate) is running.

### Auto snapshot

Below the capture row, **Auto snapshot** captures snapshots unattended on a timer. It is a manual **On / Off** switch: it never starts by itself on connect or resumes on the next launch — only its settings are remembered. **Cancel** stops a running auto snapshot. While it is on, the manual **Estimate size** and **Capture Snapshot** buttons are disabled; they come back when you switch it off.

- **Interval (sec):** — target time from the start of one snapshot to the start of the next (60–86400, default 900 = 15 min). If a capture takes longer than the interval, the interval stretches: there is always at least 60 s of idle time between snapshots, which also gives the game a breather.
- **Retention:** — `KeepRecent` captures indefinitely and keeps only the newest **Count (N):** snapshots; `FixedCount` captures exactly N times this session and then stops (all N are kept, still subject to the quota). N is 1–10000, default 10.
- **Auto-adjust quota** — *off by default:* usage stays bound by the per-game quota, and if the quota can hold only one snapshot while you want to keep more, auto snapshot stops. *On:* the quota is raised to the next preset that fits (up to Unlimited).

The free-disk guard below is always the real ceiling.

---

## Managing saved snapshots

The **Saved snapshots** list shows every capture for this game, with columns **Label · Captured (UTC) · Objects · Fields · Est. Size · Scope · UE**. A **Used:** bar shows how much of the quota is consumed, next to the total disk used by all games' snapshots. Actions:

- **Refresh** — reload the list.
- **Delete Selected** / **Delete All** — remove snapshots (Delete All truncates + VACUUMs the DB to reclaim disk; **irreversible**).
- **Open DB folder** — reveal this game's `snapshots.<pe_hash>.db` (in `%LOCALAPPDATA%\UE5CEDumper\Snapshots`) in the file browser. The database of a game you have not connected to for 21 days is deleted at startup to reclaim disk.

A capture that does not finish is not kept. **Cancel** or a lost connection removes what was written, and the status line ends in `incomplete data removed`. If UE5DumpUI crashes in the middle of a capture, the half-written snapshot is not listed, and the next capture removes it.

Two marks can appear on a label:

- `(partial: stopped at the size cap)` or `(partial: stopped on low disk)` at the end — the capture stopped early at **Max size** or on low disk and kept the objects it had scanned. Such a snapshot is still used like any other.
- **⚠** at the start — the snapshot cannot be trusted: the object list changed a lot while the capture ran (a level change, for example), or the DLL failed to read part of it. The capture's status line said which. SPC Query, Class Pivot and Detect Stats leave such a snapshot out, and the next capture removes it.

**Min free disk:** is a safety net for every capture, manual or auto: the drive holding the snapshot database must have at least this much free space, or the capture is refused. It is set as a percentage of the drive **and** a GB floor (default 10 % / 50 GB), and the **smaller** of the two applies — e.g. a 1 TB drive needs 50 GB free, a 200 GB drive needs 20 GB. A value of 0 switches that term off, so set the percentage to 0 to rely on the GB floor alone.

---

## Analyzing: Diff vs. Group

A **Mode** toggle switches the lower half between **Diff** and **Group (Multiple Values)**.

### Diff mode — what changed between two snapshots

Pick an **Old** and a **New** snapshot and **Run Diff** to list every field whose value changed. The pickers start on the two newest snapshots without a **⚠** mark. The diff **is always deep** — it includes nested array / struct-array element changes (e.g. `SupportActionGauge[3]`, shown as `Array[N]`); no Deep toggle is needed here.

> Diff joins fields by **object identity within a session** (the same game launch), so **Old and New should be from the same play session**.

A class can have two properties of the same name (a subclass can declare a name its parent already uses). Diff compares each of them with itself, so both can appear with the same **Field** name.

Narrow the results with the **Class / Field / Object** boxes, the **Change** filter (**Any / Increased / Decreased**), a **Filter all** box (matches any column), and an **Old / New** numeric range (**Apply range** / **Reset**). Every text box treats *space = AND*, and **Filter all** remembers keywords that found results. The result list keeps your place while you edit the boxes: an edit that leaves the same rows does not move it, and the selected row stays selected and on screen. Result columns: **Δ · Class · Object · Field · Old · New**. Each row offers **Live** (open in [Live Walker](Live-Walker)), **Addr** (copy the field's address), **HEX**, **+CE**, **🌍** (Locate in GWorld) and **⚙** (Locate in GameEngine). *These row buttons work only when the New snapshot was captured in the current game session* — an address from an earlier launch is stale.

**HEX** shows the field in Cheat Engine's hex view, and **+CE** adds it to Cheat Engine's address list as a typed record; both need the [AOBMaker](AOBMaker-Integration) Cheat Engine plugin and are disabled without it. A row for an array element (a **Field** with `[N]` in it) is refused, because the snapshot kept only its owner's address; the status line says so. For the same reason, **Addr** on such a row copies the owning object's address, not the element's.

### Group mode — objects holding several values

Find objects that hold **all of 2–4 values at distinct numeric offsets** across one snapshot — the snapshot equivalent of [Value Search](Value-Search)'s Group Scan.

- Pick the **Snapshot** to search, then **Find** (**Clear** resets).
- **+ value / − value** — add or remove value rows (2 to 4). Each row has a width scope (`NumericNoByte` / `NumericAll`), a **predicate** (**Exact / Bigger / Smaller / Between**, plus the relative ones below), and a **value** (plus an upper bound **to** for *Between*).
- **Compare with** *(Mode B)* — pick an **older** snapshot to compare against. This enables the **relative** predicates **Changed / Unchanged / Increased / Decreased** — e.g. find an object whose **Current HP decreased while Max HP stayed unchanged**. Leave it empty for absolute single-snapshot matching. (**✕** clears it.)
- **Deep (nested containers)** — also match values inside nested containers / struct-array elements (e.g. `SaveSlotList[1]…Tunes[2]`), folded into the owning object's block. Off = direct fields only (faster, less noise).
- **Rounding:** — how a fractional target is reduced for **integer** fields: **Round** (default, to nearest), **Trunc** (down) or **Ceil** (up); e.g. 10.9 → 11 / 10 / 11. Float/double fields use the value as-is.

Results are **master-detail**: one row per matched object (**Class · Object · Matched values**); expand a row for the per-slot detail. **Matched values** shows one example field per value, not every match — `(+35)` after a value means 35 other fields on that object matched it too (Value Search's live Group Scan can list them by name). The object row offers **Live** (open in [Live Walker](Live-Walker)); **Addr · HEX · +CE · 🌍 · ⚙** sit on the expanded per-slot detail rows. As in Diff mode, these work only when the newer of the chosen snapshots is from the current game session, and a slot that matched an array element is handled as in Diff mode: **HEX** / **+CE** refuse it, and **Addr** copies the owning object's address.

> **Groups often need *Unchanged*.** The classic "current HP went down, max HP didn't" pattern only isolates the right object when one slot is *Decreased* **and** another is *Unchanged* — so pick a **Compare with** snapshot and use the relative predicates.

### Noise picker (post-capture, Diff mode only)

Below the Diff results is a **Noise picker** (the same shape as the [SPC Query](SPC-Query) tab), shown in **Diff mode only** (it's hidden while Group mode is active): it lists the classes with the most hits in the current result and filters the **finished** snapshot *after* capture (in contrast to **Auto detect Engine/System noise**, which skips at the source). Tick the classes you consider noise under **Hide**, then **Apply & re-run** to add them to this game's denylist and re-run the diff; **Reset ticks** clears the ticks. The **Active denylist for this game** lists what is hidden — remove one with its button, or **Clear all**. The denylist belongs to Snapshot Diff alone: SPC Query and Class Pivot keep their own lists.

---

## Related Pages

- [SPC Query](SPC-Query) — query values across *N* snapshots (the multi-snapshot successor to Diff).
- [Class Pivot](Class-Pivot) — pivot a class's fields across snapshots to find its stat layout.
- [Value Search](Value-Search) — the live-memory equivalent of Group mode.
- [Detect Stats](Detect-Stats) — uses a snapshot's "value went down" signal to score stat candidates.
- [Live Walker](Live-Walker) — where **Live** / **🌍** / **⚙** land.
