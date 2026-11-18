🌐 **English** · [繁體中文](Teleport-zh-TW) · [日本語](Teleport-ja-JP)

# Teleport

The **Teleport** tab is a live "player toolkit": read where your character and camera are, jump the character around the world, and force a handful of common cheats (God Mode, movement speed, gravity, super jump, time dilation). It drives the game through the injected DLL — resolving the local `PlayerController → Pawn` by reflection and moving it via the engine's own functions where possible, with memory-write fallbacks.

> ⚠ **Single-player only.** Online games will rubber-band or may flag teleports.
>
> ℹ **Best-effort.** The pawn is found by reflection and moved via the engine's own functions where available, with memory-write fallbacks. It works on most games, but some drive the character or camera from separate internal systems — so on certain titles the character may not move, or it teleports but the camera (POV) doesn't follow.

Most actions need a **live pawn** — enter actual gameplay first (not a menu/loading screen), then click **Refresh**.

---

## Block AI writes and "Held by …" labels

These matter when an AI client uses the [MCP server](MCP-Server) (`UE5DumpUI.exe --mcp`), or when a Cheat Engine record or another program drives the same features as this tab.

**Block AI writes** sits at the top of the tab, under the warnings. While it is ticked, every AI session is refused every change to the game, and each tick ends every grant an AI was given. An AI can still turn off or reset what it holds. The line `AI writes are blocked: AI sessions can read and clean up, but change nothing until you untick this.` shows under the box while it is ticked. The switch covers every AI session of your Windows user and stays as you left it when the UI restarts.

Each gameplay card that holds a feature (Debug Camera, God Mode, Move Speed, both Time Dilation levers, Gravity, Super Jump, Gravity Direction, and the experimental Stealth Meter, Keep Foreground, Fly and See-through) shows an amber label beside its **State** badge while someone other than this window holds that feature:

| Label | Who holds it |
|-------|--------------|
| `Held by an AI session (pid N)` | An AI session using the MCP server. |
| `Held by Cheat Engine` | A Cheat Engine record. |
| `Held by another program (pid N)` | Another program connected to the game. |
| `Held by a program that has exited (pid N)` | Usually this window's own hold from before a UI restart. |
| `Held by a program that recorded no owner` | A holder the DLL could not name. |
| `Turning off: the AI session that held it has ended` | Debug Camera only: the camera of an AI session that has ended, waiting for the game to turn it off. |

See-through names nobody: it shows `Held by another program or AI session`, `Held by Cheat Engine and another program or AI session`, or how many there are.

While someone else holds a feature, its card follows their value: the badge and the readout show what they set. The card's **OFF** (**Force OFF**, **Fly OFF**, **See-through OFF**) or **Reset** takes the feature over and ends it. To keep an AI session from turning it back on, tick **Block AI writes** first.

---

## Reading your position

### Current Pose

Shows the player pawn's live transform. **Refresh** reads it once; **Auto (0.5s)** (off by default) re-reads every half-second (and the camera POV too), stopping automatically on disconnect.

| Field | Meaning |
|-------|---------|
| **Location (X / Y / Z)** | World position (`RootComponent.RelativeLocation`). On an attached pawn (vehicle / mount / moving platform) the DLL asks the engine for the world position instead; a small label beside the header shows how it was read (`invoke` or `raw`). If that request fails, the numbers fall back to the parent-relative value and **⚠ parent-relative** appears — they are **not** world coordinates. Nothing takes them for world coordinates: **Recall** and **Force** refuse a marker saved from them, **Teleport forward** refuses to step from them, **Fill from current pos** and the coordinate library refuse them, **Copy as BugItGo** copies nothing, and the **Last Position** slot keeps its previous position. |
| **Rotation (Pitch / Yaw / Roll)** | `Controller.ControlRotation` — the view/aim rotation. |
| **Map** | Current level name. |
| **Pawn** | The resolved pawn address (the object the Locate buttons target). |
| **Velocity / Speed / Acceleration** | Read straight from the pawn's `CharacterMovement` (cm/s, cm/s²) — no invoke. Shown as `—`, with a note, on pawns with no CharacterMovement (vehicles / custom movement). |

**🌍 Locate** finds this pawn in the [Live Walker](Live-Walker) and selects it (walks the `GWorld → … → pawn` path). **⚙ Locate** does the same via the `UGameEngine` graph — but a pawn usually lives *below* GWorld, so for pawns the 🌍 button is the right one (⚙ is provided only for parity). Each individual value (position, rotation, velocity, acceleration, speed) has its **own** 🌍 Locate that lands directly on that exact `FVector` / `FRotator` field, so you can build a Cheat Engine pointer chain straight to those coordinates. (Speed has no field of its own; its 🌍 lands on the Velocity vector it is computed from.)

### Camera POV (read-only)

Distinct from the pawn pose above — the **camera** can be independent of the character. **Get POV** invokes the camera-manager getters on the game thread (try it *during gameplay*; in menus/loading the game thread is idle and it can't read) and reports the on-screen **Location / Rotation / FOV**. A source note shows `invoke` (the getters) or `raw` (a direct read of the cached POV, used as a fallback on games where the getters return nothing, e.g. TQ2 / Octopath). Each value has its own **🌍 Locate** (lands on `APlayerCameraManager.CameraCachePrivate.POV.*`). Below the values, **Δ to pawn** shows the distance between the camera and the pawn.

> Tip: if that distance barely changes after a teleport, the camera is driven independently of the pawn on that game.

There is no "Set POV": the view is recomputed every frame. To move the camera, use **Debug Camera** below.

---

## Teleporting

### Markers

Three named position slots. **Save** stores the current pose (markers live in the DLL, so they survive a UI restart as long as the game process lives). **Recall** teleports back (invokes `K2_SetActorLocation` with `bTeleport=true`, restores rotation, zeroes velocity) — but is **refused if you've changed maps**. **Force** recalls anyway (may land you in an unloaded area). **Clear** forgets the slot.

A marker saved from a parent-relative read (see **⚠ parent-relative** above) shows `⚠ parent-relative (not world)` in its row, and **Recall** and **Force** both refuse it: Force overrides only the map check. Save it again while the game is responding, or once off the vehicle or mount.

### Last Position (auto-saved)

The dumper records where you were **just before** every jump (Recall, Force, BugItGo, cursor, TP facing, TP to coordinates, a library entry), so **Recall last** undoes a jump that went wrong. When that position cannot be read in world coordinates (a parent-relative read on a vehicle or mount), the slot keeps the previous one. It's one-way (recalling doesn't change the saved spot, so you can press it repeatedly) and system-managed — you can't save into it. Before the first jump it reads `(none yet — auto-saved just before a jump)`.

### Cursor Teleport (2.5D / 45° games)

**Teleport to cursor** moves the pawn to the world position under the mouse (uses `K2_TeleportTo`, so it lands *beside* geometry, not inside it).

- **Z offset** — height added above the hit point so the capsule doesn't spawn in the ground (default 100).
- **Channel** — the `ETraceTypeQuery` byte (0–32; 0 = Visibility). Change it if cursor hits land on the wrong surface (games can remap channels).
- **Fall back to screen center** (on by default) — for HD-2D-style games with no cursor, trace from the screen center instead.
- **Global cursor hotkey (keep game focused)** — bind a system-wide key so you can trigger it while the game stays focused. It auto-picks the first free combo (Ctrl+F8 down to Ctrl+F5, then Alt+F8 down to Alt+F5), shown beside the box.

### Teleport in Facing Direction

**Teleport forward** steps the pawn along the direction it's facing by **Distance (uu)** (default 100; 1 uu ≈ 1 cm; negative = backward). **Horizontal only (keep Z)** (on by default) moves on the ground plane (yaw only); turned off, it follows the full view direction (pitch included, a fly/noclip feel). Undo with **Recall last**. It is refused when the current pose is a parent-relative read: there is no world position to step from.

### Teleport to Coordinates (force)

Type an exact **X / Y / Z** (and optionally **Pitch / Yaw / Roll**) and **Teleport to coordinates** — no map check, so you can jump anywhere on the current level. **Fill from current pos** copies your live pose into the boxes (refused on a parent-relative read); **Also set rotation** additionally applies the Pitch/Yaw/Roll in the boxes after the jump (leave it off to keep your current facing). Undo with **Recall last**.

### BugItGo Interop

**Copy as BugItGo** reads the current pose and puts a `BugItGo X Y Z` string on the clipboard (and into the Run field); **Run** parses a pasted string and teleports there — works **without any CheatManager** (it feeds X/Y/Z into the same path as markers). Accepts `BugItGo X Y Z`, a bare `X Y Z`, or a `?BugLoc=(...)?BugRot=(...)` string. On a parent-relative read, **Copy as BugItGo** copies nothing and empties the Run field, and the Cheat Engine BugItGo record refuses a BugIt stored from such a read.

---

## Hotkey Settings

Bind **system-wide** hotkeys so actions fire while the game is focused: Save / Recall for each marker, Recall last, Copy / Run BugItGo, Debug cam ON / OFF, God Mode ON / OFF, the Super Jump / Move Speed / Gravity / Gravity Dir toggles, Get POV, TP facing dir, TP to coords, and Cursor ON / OFF. Click **Set**, then press the combo (hold Ctrl/Alt/Shift then a key, or a single key; **Cancel** or Esc aborts); **Clear** unbinds a row. Bindings are saved automatically. Keyboard only for now (no mouse extra buttons or gamepad). A combo marked **⚠** is already held by another app — free it and reconnect, or bind a different one. If Windows refuses a new combo, the status line says what already uses it (one of these hotkeys, the cursor-teleport hotkey, or another app), and the row keeps its old hotkey.

---

## Camera & view

### Debug Camera (free-look)

Detaches the view into a free-fly debug camera (`UCheatManager::ToggleDebugCamera`). **Force ON** / **Force OFF** are deterministic (they read the state first and only toggle if needed); **↻** re-reads the live state. Turning it back **OFF** is handled even on Shipping builds that stripped the disable path (the DLL swaps the local player's controller back). Needs a live CheatManager, so enter gameplay first; UE 5 leaves the CheatManager out of Shipping builds by default, and **Force ON** then sends nothing and says so. Available only on games that kept `ToggleDebugCamera`.

When the game thread is busy (stalled, or the game is unfocused), **Force ON** is queued and runs when the game thread is free — don't press it again. **Force OFF** instead reports that it did not complete: press it again once the game responds.

---

## Cheats & tuning

### God Mode

Forces the player pawn's `AActor.bCanBeDamaged` to **false**, so damage through the standard engine pipeline (`ApplyDamage`) is dropped, re-asserted every ~300 ms so it survives respawns. **Force ON / OFF / ↻**, plus **Add to CE** (a self-contained AA record; pushed via AOBMaker, or copied as paste-able CE XML if AOBMaker isn't connected — see [AOBMaker Integration](AOBMaker-Integration)). The **State** badge reads **ON** while the tool is holding it; **ON (pending)** means it is armed but there is no pawn to write to yet (it applies on spawn); **ON (contested)** means the game just changed the flag back and the tool will re-assert it; **ON (not held)** means the pawn is immune on its own, not because of this tool. Games with custom health systems may bypass it — then freeze the health value in [Value Search](Value-Search) or find the game's own immortal flag in [Properties](Properties).

### Move Speed

Slider **10 % – 1000 %** (log scale, 100 % = base) that scales `UCharacterMovementComponent.MaxWalkSpeed`. **Apply** forces `base × multiplier` and re-asserts it every ~250 ms (so a sprint/ability system can't revert it); **Reset** restores the captured base and snaps the slider to 100 %; **↻** re-reads the live value; **🌍 Locate** finds the `MaxWalkSpeed` float in the Live Walker. Only normal walk speed is engine-standard — sprint/dash are game-specific.

### Gravity

Slider **10 % – 1000 %** scaling `GravityScale` (below 100 % = floaty/moon-jump, above = heavy). Per-pawn only — it does **not** change world gravity for other actors. Extreme values can clip you through floors or break fall damage. Same **Apply / Reset / ↻ / 🌍 Locate** controls.

### Super Jump

A persistent high-jump toggle over `JumpZVelocity`. The slider is jump **height** (**10 % – 3000 %**, 100 % = base); because apex height grows with the square of launch velocity, the applied velocity multiplier is **√(height)** — e.g. 400 % height = ×2 velocity. **Force ON** holds it, **Force OFF** restores the base, **Reset** also snaps the slider to 100 %; **↻** and **🌍 Locate** work as on the other cards. Bind the "Super Jump toggle" hotkey (in Hotkey Settings) to flip it in-game.

### Gravity Direction (UE5.3+)

Tilts gravity by setting per-axis components (each **−100 % … +100 %**). This is **direction only** — the DLL normalizes to a unit vector, so a single-axis value collapses to the axis; it does **not** change strength (use the Gravity card for that). Mix axes to tilt: e.g. `X=+100 %, Z=−100 %` → diagonal; `X=+100 %, Z=0` pulls gravity along +X (walk on a wall). Default `(0, 0, −100 %)` = straight down. **Apply / Reset / ↻ / 🌍 Locate**; **Reset** restores the game's own direction and snaps the sliders back to straight down. Bind "Gravity Dir toggle" in Hotkey Settings to flip it in-game. Needs UE5.3+ with a reflected `GravityDirection` (older games show *Unavailable*).

### Time Dilation

Slow, freeze, or speed up **game time** by forcing a reflected dilation float, re-asserted every ~250 ms so a slow-mo ability or a cutscene time track can't revert it. The card has **two independent levers**, each with its own State badge, slider, presets, **Apply** and **Reset**, and both can be held at once:

- **Whole world (AWorldSettings.TimeDilation)** — **everything** slows (enemies, projectiles, physics). Slider **0 – 3×**.
- **Player pawn (AActor.CustomTimeDilation)** — just the player pawn. Slider **0 – 10×**.

Drag a slider or press a preset (**Freeze / ¼× / ½× / 1× / 2×**), then that lever's **Apply**. **Reset** restores that lever's natural value and snaps its slider back to 1× (the other lever is untouched); **↻ Refresh both** re-reads both levers. `1×` = normal, `0.5×` = half speed, `0` = frozen. A literal `0` can destabilise physics on some games — use a small value like `0.05×` for a near-freeze.

The player's real speed is **world × pawn** — the engine multiplies the world dilation into the pawn's, so the whole-world lever slows the player too. The **Combined player speed** line shows the product. For bullet time (a slow world, a normal-speed player) set Player = 1 ÷ World, e.g. World 0.5× + Player 2×.

The held values live in the DLL, so they survive a UI reconnect (reconnecting shows whatever is engaged), and your last slider values are remembered across UI restarts. **Add action records to CE / Save .CT** ship one on/off record per lever.

> A world paused by the game's own menu can't be stepped this way, and an active Sequencer/cutscene time track will briefly flicker as the override fights it. Single-player only.

To find the *cooldown/countdown* a dilation affects, or the timer callback that drives it, see [Live Funcs](Live-Funcs).

### Force Mouse Cursor

**Force ON / OFF / ↻** writes the local PlayerController's `bShowMouseCursor` — handy when a game hides the cursor but you want Cursor Teleport. One-shot: a game that re-sets the flag every frame may revert it, and a captured input mode can still hide the cursor.

---

## Global Pointers → Cheat Engine symbols

**Get GWorld** / **Get GameEngine** add a Cheat Engine record that asks the injected DLL for a live global pointer and registers it as a CE **symbol** you can reference directly (`[UE_GWorld]+offset`, `[UE_GameEngine]+offset`), freeze, or read anywhere.

- **UE_GWorld** binds to the stable `&GWorld` slot, so it **auto-follows level transitions** (no snapshot).
- **UE_GameEngine** is a snapshot of the `UEngine*` (re-tick to refresh).

Enable = register the symbol; disable = unregister (and free any buffer). Pushed into Cheat Engine via the AOBMaker plugin, or copied as paste-able CE memory-record XML if AOBMaker isn't connected. Needs the DLL injected and a running game. (See [System](System) for the same pointers surfaced with HEX/ASM/SYM buttons.)

---

## Export to Cheat Engine

### CE Export

**Add action records to CE** ships these into the open Cheat Engine table via AOBMaker:

- **17 momentary teleport records** — Save 1-3, Recall 1-3, Recall last, BugIt, BugItGo, Cursor, Get POV, Get current coords, TP facing direction, TP to coordinates, Cursor ON, Cursor OFF, Clear all.
- **4 movement on/off toggles** — Move Speed, Gravity, Super Jump (baked at the current slider %) and Gravity Direction (baked at the current sliders).
- **2 time-dilation on/off toggles** — World and Player, each baked at its lever's current slider.
- **4 Fly on/off toggles** — one per keyboard preset (WASD / Numpad / Arrows) plus Noclip. Included only while **Experimental features** is on (the Fly card is experimental); with it off, the export is 17 + 4 + 2 records.

Teleport records fire once and auto-untick; the toggles stay on while ticked (the DLL holds the value). The directional / coordinate / movement / time records bake the current field values. Requires the AOBMaker plugin connected.

**Save .CT…** is the backup for when AOBMaker isn't connected: it writes a Cheat Engine `.CT` file with the same records. Import via CE **File → Open**.

---

## Experimental features

> **These cards are experimental and are hidden by default.** They are documented here for reference; behavior may change and some depend on the AOBMaker plugin.

The cards appear while the experimental features are on. Their switch is the faint, unlabelled check box at the bottom of the [System](System) tab, whose tooltip reads **Enable advanced experimental features**. Unticking it turns off what these cards run — Fly, See-through, a Stealth hold and Keep Foreground — connected or not; unticked while disconnected, the cleanup happens at the next connect.

### Coordinate Library *(experimental)*

An unlimited, labelled and grouped list of positions, **saved per game**. It is separate from the 3 **Markers** above: those live in the DLL and are hotkey-driven, while this is a curated list that survives game patches. The card is collapsed by default — click the header (it shows the entry count, e.g. `Coordinate Library (12 of 340)` while filtered) to open it. The list shows **Label**, **Group**, **Map**, **X / Y / Z**, **Yaw** and **Dist** (distance from you; `—` for entries on other maps, and while your pose is a parent-relative read).

**Building the list.** **＋ Save current pos** reads your live pose and adds it, labelled after the current map; **＋ From fields** adds whatever is typed in **Teleport to Coordinates (force)**. **Duplicate** and **Delete** act on the selected row. **Clear all** deletes every entry for this game after asking first, and writes a `.preclear.bak` backup you can restore by hand. Select a row to edit its **Label:** and **Group:**, then **Apply**; a label or group you change cannot contain a double quote (`"`). **Update coords from current** overwrites the selected row's coordinates (and map) with your live position, keeping its label and group. **＋ Save current pos** and **Update coords from current** refuse a parent-relative read: those numbers are not world coordinates.

**Finding an entry.** The **Filter:** box is *space = AND* over label, group and map — `chest map01` matches rows containing both. **Group:** narrows to one group, and **Current map only** (on by default) hides entries saved on other maps.

**Going there.** Select a row, then **Teleport**. Positions from a *different map* are refused with a message: the tool can only move you **within the level the game already has open** — it cannot load another map. **Force teleport** overrides that check (only useful when the map name changed but the level is the same); **→ Fields** copies the row into the coordinate boxes above instead of jumping.

**Z tolerance:** adds extra height (uu) to Z **on arrival only** — the saved entry keeps its exact captured Z. Landing exactly on the floor a position was captured on can drop you through it, and a few units of clearance avoids that. `0` = off. It is also baked into the Cheat Engine picker, but is not part of the CSV.

**CSV round-trip.** **Export CSV** writes the whole library (not just the filtered rows) as UTF-8 CSV that Excel opens correctly; **Sample CSV** writes a small template to fill in by hand. **Import CSV…** is deliberately **two-stage**: it first shows what *would* change — added / changed / removed, down to individual cells — and nothing is written until you press **Apply import** (**Cancel import** discards it). Columns are matched by header name, so extra or reordered columns are fine. A stray quote, or a row whose number of cells differs from the header's, stops the import with a message naming the line, and nothing is imported: fix the file and import again. A backup of the previous library is written first. **Replace (not merge)** makes the file become the whole library; left off, it only adds new rows and updates matching ones. In the save dialogs (**Export CSV**, **Sample CSV**, **Save .lua**), a file name typed without an extension gets one.

**Cheat Engine picker.** **Push to CE** emits the library as a Cheat Engine script with its own filterable picker window — a list you can filter, select from and teleport with, entirely inside CE. It is pushed via AOBMaker, or copied to the clipboard as paste-able CE XML without it; the script teleports through the DLL, so the DLL must be injected. **Save .lua** writes the same script to a file. **Push to CE (no DLL)** produces a picker that teleports by raw memory write, so the DLL does not have to be injected; it needs the **Standalone Trainer**'s Setup record and is therefore only available with the AOBMaker plugin connected (see [AOBMaker Integration](AOBMaker-Integration)). The no-DLL picker has no map check and is the weaker path — its offsets go stale when the game is patched, and on some games the coordinates change but the character does not visibly move.

**Editing outside the app.** A generated script carries its coordinates in a fenced `@UE5CD:COORDS` block that you can hand-edit. Paste the whole script back into the box and press **Parse pasted script** (or **Import .lua…** for a file) to load it — only that block is read (the rest is never executed), and it goes through the same preview-then-**Apply import** flow as CSV. Field order does not matter and unknown keys are ignored. A stray quote, brace or escape that Cheat Engine would refuse stops the import, naming its line.

### Keep Foreground *(experimental)*

Forces the game to always behave as the foreground app so it doesn't idle/pause its game thread when unfocused (`t.IdleWhenNotForeground`). This keeps POV reads and UFunction invokes working on games that halt when backgrounded (e.g. Persona 3 Reload). Off by default. **Force ON / OFF / ↻**, plus **Add to CE**.

### Fly (no-gravity 3D flight) *(experimental)*

Forces the pawn's CharacterMovement into `MOVE_Flying` and steers it with the keyboard (input is read *inside the game*, so keep the game window focused). Control is VIEW-relative: you fly where the camera looks, and the up/down keys move straight up or down. Pick a **Keys:** preset (WASD / numeric keypad / arrow keys) and a speed (**50 – 20000 uu/s**, default 1200), then **Fly ON / OFF**. **Noclip (fly through walls)** disables the character's collision so you fly through geometry (default keeps collision); collision is restored when you turn Noclip or Fly off. A few games with an authoritative movement system (e.g. FF7 Rebirth) override the velocity and won't move.

### See-through (occluders) *(experimental)*

Each tick traces a line from the camera along the view direction and, if the nearest thing in the way is world geometry (wall/pillar), makes it invisible. Enemies, NPCs and your own character are never hidden. **Pierce depth:** (1–10, default 1) sets how many nearest objects to hide (1 = the nearest, 2 = it plus the wall behind it, …); changing it while on applies immediately. **See-through ON / OFF / ↻**, plus **Add to CE** (AOBMaker-only). See-through stays on while any program that turned it on (this window, a Cheat Engine record, an AI session) is still connected, and goes off when the last of them leaves; closing the UI therefore leaves on a See-through that a Cheat Engine record turned on. The card's **See-through OFF** turns it off for everyone. Turning it off needs the game running: a game that pauses when it loses focus un-hides the objects the moment you click back into it (the Keep Foreground card avoids the pause). On games that split collision and visible mesh into separate actors (e.g. FF7 Rebirth's `CollisionAssetActor`) the ray hits the invisible proxy, so it has no visible effect.

### Stealth Meter *(experimental)*

Auto-finds a numeric "visibility / noise / detection / awareness" meter on the player pawn (and its owned components) and holds it at **0**, so a detection gauge that reads that meter never fills up. Unreal has **no universal detection flag** — this only works when the game exposes such a reflected field. Click **Detect meter** (read-only — it shows the field it locked onto, e.g. `BP_Player_C::Visibility`, so you can verify it), then **Hold @0**; **Reset** releases it, also when someone else holds that meter. With no live instance of the meter's class yet, the badge reads `Armed @0`, and the hold applies as soon as one spawns. **Detect meter** while a hold runs keeps holding it; Reset first to hold a different meter. The search looks at the pawn and the objects it owns, as the [Related](Related) tab lists them; when it stops before it has looked at all of them, the status line ends with `⚠ Not every object the player owns was searched, so a meter may have been missed: …` and the reasons, as on the Related tab. If nothing is found, search the [Properties](Properties) tab (e.g. `visib`, `detect`, `noise`, `aware`) and Force a numeric field to 0 there instead. The hold applies across every live instance of the field's class (the badge shows how many). Single-player only.

### Experimental Hotkeys *(experimental)*

Global hotkeys for the experimental toggles (Keep Foreground ON / OFF, Fly toggle, See-through toggle). Bound the same way as **Hotkey Settings** (**Set**, then press the combo). They are active only while the experimental features are enabled; turning those off unbinds them. Keep Foreground OFF doubles as an emergency key when the mouse is trapped in the game window.

### Standalone Trainer (no DLL) *(experimental)*

**Export to CE (this game/version)** bakes this game's GWorld pointer chain + offsets into a self-contained Cheat Engine Lua trainer (Move Speed / Gravity / Super Jump / God Mode / coordinate TP) and pushes it into Cheat Engine via AOBMaker. Every entry arrives unticked: tick **Setup** first, then the features you want. It then runs **without the DLL**. Valid only for this exact game build — regenerate after a patch. Requires the AOBMaker plugin.

### Quick-jump navigation *(experimental)*

Right-click anywhere in the Teleport tab to pop up a menu of the tab's cards; click one to scroll straight to it. The list is built from the currently-visible cards, so hidden cards (for example experimental ones while experimental features are off) never appear.

---

## Related Pages

- [Live Walker](Live-Walker) — where the **🌍 Locate** buttons land; freeze/inspect the located field.
- [Value Search](Value-Search) — find HP/stat values when God Mode is bypassed by a custom health system.
- [System](System) — GWorld / GameEngine / GNames pointers with HEX/ASM/SYM export.
- [AOBMaker Integration](AOBMaker-Integration) — what "Add to CE" pushes directly vs. copies to the clipboard.
- [MCP Server](MCP-Server) — what an AI client may change through the MCP server, and how **Block AI writes** stops it.
