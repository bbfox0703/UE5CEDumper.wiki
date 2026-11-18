🌐 **English** · [繁體中文](Related-zh-TW) · [日本語](Related-ja-JP)

# Related

**The Related tab** shows the objects directly connected to a seed object via a fixed set of forward relationships (links the seed points along, not links pointing at it): its Class, Outer, Controller↔Pawn link, and owned components / GAS AbilitySystemComponent / AttributeSet. This is a **helper feature**, not an exhaustive reference graph — it walks only the relationships the panel explicitly collects and does NOT find every reverse reference.

## When to use it

- You have an actor/object's address (from [Instances](Instances), [Value-Search](Value-Search), [Live-Walker](Live-Walker), [Object-Tree](Object-Tree), or CE), and want to quickly jump to related objects like its components, GAS AttributeSet, or Controller/Pawn counterpart.
- You want to auto-detect the currently-targeted enemy or NPC and inspect its related objects without knowing its class name.
- **When NOT to use it**: For exhaustive "who references this object" lookups, use **Find Refs** in [Live-Walker](Live-Walker); for value-based discovery, use [Value-Search](Value-Search) or [Instances](Instances); for full graph traversal, use [Live-Walker](Live-Walker) manual navigation.

## Workflow

### 1. Provide a seed object

Enter a UObject address (hex, e.g. `0x7FF6AA000000`) in the address field, or hand the address over from another tab (see [Handoffs](#from-other-tabs--related)) — the Related tab then opens and loads automatically.

**Address Hint:** "UObject / actor address (hex) — or hand off from another tab"

### 2. Load the related objects

Click **Load** (or press Enter in the address field) to scan the seed object's relationships.

The panel displays:
- Current class name (teal text, sourced from the "Self" row once loaded)
- A progress bar while scanning
- Status text (e.g. "5 related object(s).")

If the walk had to stop early, the status says so and why — e.g. "⚠ Not the whole graph: it ran out of its 8 s time budget, so owned objects past that point were not examined." The other causes are the 128-row list limit, 128 owned sub-objects, a very large container (200,000 pointers followed), or a cancel.

### 3. (Optional) Auto-detect the current target

Click **🎯 Detect target** to have the DLL guess which actor the player is currently targeting. The heuristic:

- Follows the player chain (GWorld → PlayerController → Pawn)
- Looks at the object pointers held by the PlayerController, the Pawn and their components (never counting the player's own controller or pawn); a pointer to something that is not an Actor is heavily penalised
- Scores each candidate by the **field name** that points at it — positive keywords such as "Target", "Focus", "LockOn", "Enemy", "Hostile", "CurrentTarget"; negative ones such as "ViewTarget", "Owner", "Camera", "Controller" — plus structural gates (is-Pawn / is-Actor)
- Picks the top candidate automatically only if it clearly wins (at least 20 points above the runner-up, or it is the only one) and loads it into the grid
- Otherwise lists the best guesses ("No clear current target (multiple / weak candidates). Showing best guesses — click one to inspect; verify before trusting.") without loading any of them

The candidates (up to 8) appear in a list titled **Target candidates (best first — click one to inspect):** under the status line, each with its score. Clicking a candidate loads it into the grid below. The status line also says where detection stopped when it fails (no world, no PlayerController, no Pawn, or no target-like reference).

**Tooltip:** "Auto-detect the actor the player is currently targeting (GWorld → PlayerController → Pawn → target field) and load its related objects — no class-name guessing"

## Related objects grid

The table shows one row per related object:

| Column | Description |
|--------|---|
| **Relation** | Type of relationship: `Self`, `Class`, `Outer`, `Controller`, `Pawn`, `AbilitySystem (ASC)`, `AttributeSet`, `Owned Component`, `Owned Object` |
| **Object** | Display label (Name : ClassName, or whichever is non-empty) |
| **Field** | Field/path on the parent object that points here (empty for Self/Class/Outer; shows offset hint when known, e.g. `AbilitySystem @ 0x2A8`; a container element shows its index instead, e.g. `SpawnedAttributes[0]`) |
| **Address** | Hex address of this object |
| **Action buttons** (far right) | Six quick-access buttons per row (see [Row Actions](#row-actions) below) |

### Relationship types

- **Self** — The seed object itself (the starting point)
- **Class** — The object's UClass definition
- **Outer** — The object's Outer (container/owner in the UE hierarchy)
- **Controller** — For Pawns: the controlling PlayerController / AIController (read from the reflected `Controller` field)
- **Pawn** — For Controllers: the controlled Pawn (the `AcknowledgedPawn` field, or `Pawn`)
- **AbilitySystem (ASC)** — Owned AbilitySystemComponent (GAS games only)
- **AttributeSet** — Attributes attached to the ASC; reached at depth 2–3 (in case the ASC is nested behind a stats component)
- **Owned Component** — An owned sub-object whose class name contains "Component"
- **Owned Object** — Any other owned sub-object

The owned rows come from a bounded walk up to depth 3 that follows object pointers — direct fields and object arrays / sets / maps — and keeps only sub-objects that pass an **Outer-chain ownership test** (their Outer chain traces back to the seed). The labels above are assigned from the class name; the walk itself is structural.

## Row actions

Each row has six buttons (left to right):

| Button | Tooltip / Action |
|--------|---|
| **🌍** (Locate in GWorld) | Find the shortest pointer path from GWorld down to this object and show it in [Live-Walker](Live-Walker). Useful for world actors (pawns, enemies, items). |
| **⚙** (Locate in GameEngine) | Find the shortest pointer path from the live UGameEngine down to this object. Reaches engine-layer objects (GameInstance, LocalPlayer, engine subsystems) that the GWorld graph cannot — but not most world actors. For non-world objects, use this instead of Locate in GWorld. |
| **Live** (Open in Live Walker) | Jump directly to this object in the [Live-Walker](Live-Walker) tab for field-by-field inspection and drill-down. |
| **finder** (Find Instances) | Open the [Instances](Instances) tab and search for all live instances of this object's class. |
| **Addr** (Copy Address) | Copy this object's address to the clipboard and show a status message. |
| **HEX** | Show this object in Cheat Engine's hex view; the status line says where Cheat Engine went, or why it did not. Needs the [AOBMaker](AOBMaker-Integration) Cheat Engine plugin; without it the button is disabled. |

## Columns and sorting

Click a column header (**Relation**, **Object**, **Address**) to sort by that column; click again to reverse order. The **Field** column cannot be sorted (it is variable-length metadata).

## Handoffs and workflow integration

### From other tabs → Related

- **[Instances](Instances):** Select a row, then click the **🔗 Related** button above its fields → the object's address hands off to the Related tab, which loads automatically.
- **[Value-Search](Value-Search):** On a hit row, click the **🔗** button → the owning object (not the value's field) is loaded.
- **[Live-Walker](Live-Walker):** Click **🔗 Related** in the toolbar → the object currently shown is loaded.
- **[Object-Tree](Object-Tree):** Right-click a row → **Show Related Objects**.

### Related → other tabs (via row buttons)

- **Locate in GWorld / GameEngine:** Results appear in [Live-Walker](Live-Walker) as a breadcrumb path (most recent when clicked).
- **Open in Live Walker:** Switches to the [Live-Walker](Live-Walker) tab and shows the object.
- **Find Instances:** Switches to the [Instances](Instances) tab with the class name pre-filled and runs the search.
- **Copy Address:** The address is copied to the clipboard; status text confirms the action.
- **HEX:** Cheat Engine's hex view moves to the object (see [AOBMaker Integration](AOBMaker-Integration)).

## What it does NOT find

This panel is **intentionally limited** to forward relationships:

- **No reverse references:** It does NOT find all objects that point AT the seed. Use **Find Refs** in [Live-Walker](Live-Walker) for that.
- **Nothing it does not own:** Weak / soft / lazy pointers are followed only when they resolve to a loaded object, and like every other pointer they must still pass the ownership test.
- **No arbitrary graph traversal:** It does NOT walk into unowned fields (e.g. the pawn's Target field pointing to a different actor). Use [Live-Walker](Live-Walker) manual drill-down instead.
- **Depends on a seed:** The panel requires an object address to start; it cannot enumerate all objects in the game. Use [Instances](Instances) or [Value-Search](Value-Search) to discover seeds first.
- **Heuristic target detection:** The 🎯 **Detect target** feature uses field-name keyword scoring and structural heuristics. It can pick the wrong actor (e.g. an NPC that shares keywords with the true target) — if it fails, fall back to [Instances](Instances) (search a class name) or [Live-Walker](Live-Walker) manual navigation.

## Example: GAS actor with AttributeSets

Given an enemy actor `BP_Enemy_C_0` at address `0x7FF6AA000000`:

1. Enter the address and click **Load**
2. You see rows:
   - **Self:** `BP_Enemy_C_0` @ `0x7FF6AA000000`
   - **Class:** `BP_Enemy_C` @ `0x7FF6BB000000`
   - **Outer:** `PersistentLevel` (or the level)
   - **Owned Component:** Health component @ `0x7FF6CC000000`
   - **AbilitySystem (ASC):** `AbilitySystem` @ `0x7FF6DD000000` (field @ offset 0x2A8)
   - **AttributeSet:** `HealthAttributeSet` @ `0x7FF6EE000000` (owned by the ASC)

3. Click the **Live** button on the AttributeSet row → [Live-Walker](Live-Walker) opens, showing its fields (MaxHealth, CurrentHealth, etc.)
4. Click the **⚙** button on the AbilitySystem row → [Live-Walker](Live-Walker) finds the path from GameEngine to the ASC

## Limitations and edge cases

- **Offline / non-live objects:** If the address is not a live (allocated) UObject, the status shows "No related objects found (is the address a live UObject?)."
- **Corrupt Outer chain:** If an object's Outer pointer is invalid or points to freed memory, the walk may stop early.
- **GAS not used:** On non-GAS games, AbilitySystem / AttributeSet rows do not appear (the walk skips them).
- **Deep nesting (depth 3 cap):** If a game nests components more than 3 levels deep, those are not reached.
- **Walk limits:** At most 128 rows and 128 owned sub-objects, an 8-second time budget, and 200,000 followed pointers; hitting any of them is reported in the status line.

## See also

- [Live-Walker](Live-Walker) — Field-by-field inspection, pointer drill-down, path search, and **Find Refs**
- [Instances](Instances) — Class-based object discovery with filter and lookup
- [Value-Search](Value-Search) — Value-driven search with group mode and deep container scanning
- [Object-Tree](Object-Tree) — Full class/object hierarchy browse
