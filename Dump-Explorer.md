🌐 **English** · [繁體中文](Dump-Explorer-zh-TW) · [日本語](Dump-Explorer-ja-JP)

# Dump Explorer

The **Dump Explorer** tab is an **offline browser** for a "Dump All" export. Load a `.jsonl` dump and search every **class**, **struct**, **enum**, **property**, **function** and **enumerator** in it from one keyword box — no game connection required. When a game *is* connected, it also tells you which of those types are **live in the current game** and lets you jump straight to them. **Compare…** turns two dumps of the same game into an HTML report of what changed between them.

Loading, searching and comparing dumps happen entirely in the UI — they touch no DLL or pipe, so you can explore a dump on a machine that isn't running the game at all. Only the live check (below) talks to the connected game.

## Making a dump

**Export ▸ Dump All Metadata (.jsonl)** (the toolbar's **Export** menu, shown while a game is connected) writes the game's type metadata to a JSON Lines file:

- every class loaded right now, with its properties and its functions (each function with its parameters and return value),
- every struct, with its properties,
- every enum, with its values.

While it runs, the status line shows its progress, updated about twice a second. When it finishes, the status line names the file and counts the classes, structs and enums written, and **⤓ Last export** on this tab can load it at once.

**Dump All also writes the object index** (a check item in the same menu, remembered between sessions) adds a second file beside the dump, `<name>.objects.jsonl`: every loaded object (packages, types and instances) with its GObjects index, address, class, outer and path. Its addresses hold for this run of the game only. Before writing it, Dump All shows the estimated number of objects, size and time, and asks: **Write both** or **Class dump only**. The Dump Explorer browses the class dump, not the object index.

## What's in a dump (and what these rows are)

A "Dump All" export is the game's **type metadata** — the static shape of every class (`UClass`), struct and enum: properties with offsets and types, functions with their parameters, enum values. So every row here is a **type definition, not a live instance**:

> ⓘ Rows are type definitions (classes, structs, enums: metadata), not live instances — a type isn't part of the GWorld/GameEngine object graph, so there's no Locate here. 🡒 Jump opens the owning class, struct or enum; 🔍 Instances (classes only) finds a live instance you can then Locate via [Related](Related).

A dump contains only the types that were loaded when it was taken. Blueprint types exist only after their asset loads, so a dump taken at the title screen misses most of them — load a level before exporting.

## Loading a dump

| Button | Action |
|--------|--------|
| **📂 Load .jsonl** | Open a "Dump All" `.jsonl` file (produced by **Export ▸ Dump All Metadata (.jsonl)**) and browse every class, struct, enum, property and function in one searchable list — no game connection required. |
| **⤓ Last export** | Load the most recent **Export ▸ Dump All Metadata (.jsonl)** from this session, with no file dialog. Disabled until you've exported one. |
| **🔄 Re-check live** | Scan the connected game's live classes, structs and enums and re-split the results into *in current game* vs *not*. Requires a connected, scanned game. |
| **Compare…** | Compare the loaded dump with another Dump All file of the same game and write an HTML report (see [Comparing two dumps](#comparing-two-dumps)). Available once a dump is loaded. |
| **Cancel** | Stop a running load, re-check or compare. |

After loading, the line next to the buttons shows the dump's UE version, game module, counts ("N classes · N structs · N enums · N props · N funcs"; structs and enums only when the file has them) and when it was dumped. A ⚠ note follows the counts when the dump could not read the enums in full. If a game is already connected, the live check runs automatically right after loading.

Opening an object index (`….objects.jsonl`) here shows no rows; the status line names the class dump beside it to open instead.

## Searching

- **Keyword box** — one search over **class / struct / enum / property / function / parameter names at once**. Multiple words are **AND** terms (space = AND): typing `player health` keeps only rows whose text matches *both* words. The box remembers keywords that found something and suggests them again. Editing the keyword keeps your place: a selected row that still matches stays selected and in view.
- **Category** — limit results to a single kind (**Classes** / **Properties** / **Functions** / **Structs** / **Enums** / **Enumerators**) or show **All**.

Each group lists at most 2,000 rows; when more match, its header reads "showing 2,000 of N" — add a keyword to narrow it.

## Results: in-game vs. not-in-game

Results are split into two groups so you can tell what's actually reachable right now:

### ✅ In current game

The owning type (a class, struct or enum) resolves to a **live object** in the connected game. The match is by the type's kind and **short name** (the FName exposed by the live object list — not a raw address), so it **survives game restarts**: reconnect after a restart and the same rows stay "in game". Because only the short name is matched, two same-named types of the same kind in different packages can collide — the last one scanned wins.

| Column | |
|--------|--|
| **Kind** | Class / Prop / Func / Struct / Enum / Enumerator |
| **Name** | the item's name |
| **Owner** | the class, struct or enum that declares it (empty on a type's own row) |
| **Type / signature** | a property's type; a function's return type and arguments (`out` marks an output); a class's or struct's parent (`: Parent`); an enum's entry count; an enumerator's value |
| **Offset** | property offset |
| **Path** | the full object path of the owning type |

Row buttons:
- **🡒 Jump** — open the owning class's, struct's or enum's live object in the [Live Walker](Live-Walker).
- **🔍 Instances** — classes only: find live instances of the owning class in the [Instances](Instances) tab. This is the bridge to **Related ▸ Locate in GWorld / GameEngine**, which work on *instances*, not type definitions. On a struct or enum row it says "🔍 Instances is for classes: a struct or an enum has no instances of its own."
- **copy path** — copy the owning type's object path to the clipboard.

### ⚠ Not in current game

The type isn't live right now — a dump from another session, or a type that hasn't been loaded yet. These rows are a **read-only metadata reference** (same columns), with only **copy path** available (there's no live object to jump to).

Before a live check has run, the group headers read **"✅ In current game — (run Re-check live)"** and **"⚠ Not checked yet"**: with no live scan, everything lands in the second group until you re-check against the connected game.

### The live check refuses the wrong game

Because the match is by name, and every UE game has classes named `Actor`, `Pawn` or `PlayerController`, the live check first compares the dump's game with the connected one. If the dump is from a different game, it refuses: "Live match refused: this dump is from X, but the connected game is Y." If it is the same game but a different build (or the build cannot be confirmed), the match still runs, and the status line starts with a warning such as "Different build of the same game — offsets may have moved." The status then reports "Live match: N class(es) in the current game (M of T rows matched)."

## Comparing two dumps

**Compare…** compares the loaded dump with another Dump All file of the same game, and writes an **HTML report** of what changed: classes, structs and enums added or removed, fields that moved or changed type, function signatures, and enum values, each under its owning type. It needs no game connection.

1. Load one of the two dumps.
2. Click **Compare…** and pick the other `.jsonl`.
3. Choose where to save the report. The suggested name is `<older dump> to <newer dump>.html`.

The dump taken earlier is the old one, whichever of the two you loaded; when the dump times are equal or missing, the loaded dump is the new one. Once written, the report opens in the program Windows uses for `.html` files (usually your browser), and the status line names it and counts the changed classes, structs and enums ("not compared" for a kind one of the two files does not have).

The arrow beside **Compare…** holds two options, both remembered between sessions:

- **Include engine types** — also compare the engine's own modules (`/Script/Engine`, `/Script/CoreUObject`, …). Off: only the game's own types, its Blueprints and its C++ modules. Engine types rarely change between game patches and would bury the rest.
- **Breaking changes only** — report only what breaks a working cheat table: fields that moved or changed type, changed function signatures, changed enum values, and structs whose size changed. Added and removed entries are left out.

If the two dumps come from different games, the report is still written, but it says so, and the status line warns that most of it is noise. The report also lists what it could not compare and why (a dump written without structs or enums, a file cut short, unreadable lines). An object index, or a file that is not a Dump All export, is refused with a message that names the problem.

## Typical use

1. **Export ▸ Dump All Metadata (.jsonl)** on a game once, with a level loaded (or open someone else's dump).
2. Open it here later — even offline — and keyword-search for the field/function you care about (e.g. `MaxHP`).
3. Reconnect to the game and **🔄 Re-check live**; for an in-game hit, **🔍 Instances** → pick an instance → **Related ▸ Locate** to reach it in the live world.
4. After a game patch, export a new dump and **Compare…** it with the old one to see which fields moved.

## Related Pages

- [Live Walker](Live-Walker) — where **🡒 Jump** lands (the live type object).
- [Instances](Instances) — where **🔍 Instances** lands; the bridge to Locate.
- [Related](Related) — **Locate in GWorld / GameEngine** works on the instances you find, not on these type definitions.
- [Classes](Classes) — the live-game class-list browser (this tab is the *offline* counterpart over a dump file).
