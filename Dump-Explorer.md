🌐 **English** · [繁體中文](Dump-Explorer-zh-TW) · [日本語](Dump-Explorer-ja-JP)

# Dump Explorer

The **Dump Explorer** tab is an **offline browser** for a "Dump All" export. Load a `.jsonl` dump and search every **class**, **property** and **function** in it from one keyword box — no game connection required. When a game *is* connected, it also tells you which of those definitions are **live in the current game** and lets you jump straight to them.

Loading and searching a dump happen entirely in the UI — they touch no DLL or pipe, so you can explore a dump on a machine that isn't running the game at all. Only the live check (below) talks to the connected game.

## What's in a dump (and what these rows are)

A "Dump All" export is the game's **class metadata** — the static shape of every `UClass`, its properties (with offsets/types) and its functions. So every row here is a **class definition, not a live instance**:

> ⓘ Rows are class definitions (metadata), not live instances — a class isn't part of the GWorld/GameEngine object graph, so there's no *Locate* here. **🡒 Jump** opens the class; **🔍 Instances** finds a live instance you can then *Locate* via [Related](Related).

A dump contains only the classes that were loaded when it was taken. Blueprint types exist only after their asset loads, so a dump taken at the title screen misses most of them — load a level before exporting.

## Loading a dump

| Button | Action |
|--------|--------|
| **📂 Load .jsonl** | Open a "Dump All" `.jsonl` file (produced by **Export ▸ Dump All Metadata (.jsonl)**) and browse every class, property and function in one searchable list — no game connection required. |
| **⤓ Last export** | Load the most recent **Export ▸ Dump All Metadata (.jsonl)** from this session, with no file dialog. Disabled until you've exported one. |
| **🔄 Re-check live** | Scan the connected game's live classes and re-split the results into *in current game* vs *not*. Requires a connected, scanned game. |
| **Cancel** | Stop a running load / re-check. |

After loading, the line next to the buttons shows the dump's UE version, game module, counts ("N classes · N props · N funcs") and when it was dumped. If a game is already connected, the live check runs automatically right after loading.

## Searching

- **Keyword box** — one search over **class / property / function names at once**. Multiple words are **AND** terms (space = AND): typing `player health` keeps only rows whose text matches *both* words. The box remembers keywords that found something and suggests them again.
- **Category** — limit results to a single kind (**Classes** / **Properties** / **Functions**) or show **All**.

Each group lists at most 2,000 rows; when more match, its header reads "showing 2,000 of N" — add a keyword to narrow it.

## Results: in-game vs. not-in-game

Results are split into two groups so you can tell what's actually reachable right now:

### ✅ In current game

The owning class resolves to a **live object** in the connected game. The match is by the class's **short name** (the FName exposed by the live object list — not a raw address), so it **survives game restarts**: reconnect after a restart and the same rows stay "in game". Because only the short name is matched, two same-named classes in different packages can collide — the last one scanned wins. Each row can act:

| Column | |
|--------|--|
| **Kind** | class / property / function |
| **Name** | the item's name |
| **Owner class** | the class that declares it |
| **Type / signature** | property type, or function signature |
| **Offset** | property offset |
| **Class path** | the full object path of the owning class |

Row buttons:
- **🡒 Jump** — open the owning class's live object in the [Live Walker](Live-Walker).
- **🔍 Instances** — find live instances of the owning class in the [Instances](Instances) tab. This is the bridge to **Related ▸ Locate in GWorld / GameEngine**, which work on *instances*, not class definitions.
- **copy path** — copy the class object path to the clipboard.

### ⚠ Not in current game

The class isn't live right now — a dump from another session, or a class that hasn't been loaded yet. These rows are a **read-only metadata reference** (same columns), with only **copy path** available (there's no live object to jump to).

Before a live check has run, the group headers read **"✅ In current game — (run Re-check live)"** and **"⚠ Not checked yet"**: with no live scan, everything lands in the second group until you re-check against the connected game.

### The live check refuses the wrong game

Because the match is by class name, and every UE game has classes named `Actor`, `Pawn` or `PlayerController`, the live check first compares the dump's game with the connected one. If the dump is from a different game, it refuses: "Live match refused: this dump is from X, but the connected game is Y." If it is the same game but a different build (or the build cannot be confirmed), the match still runs, and the status line starts with a warning such as "Different build of the same game — offsets may have moved." The status then reports "Live match: N class(es) in the current game (M of T rows matched)."

## Typical use

1. **Export ▸ Dump All Metadata (.jsonl)** on a game once, with a level loaded (or open someone else's dump).
2. Open it here later — even offline — and keyword-search for the field/function you care about (e.g. `MaxHP`).
3. Reconnect to the game and **🔄 Re-check live**; for an in-game hit, **🔍 Instances** → pick an instance → **Related ▸ Locate** to reach it in the live world.

## Related Pages

- [Live Walker](Live-Walker) — where **🡒 Jump** lands (the live class object).
- [Instances](Instances) — where **🔍 Instances** lands; the bridge to Locate.
- [Related](Related) — **Locate in GWorld / GameEngine** works on the instances you find, not on these class definitions.
- [Classes](Classes) — the live-game class-list browser (this tab is the *offline* counterpart over a dump file).
