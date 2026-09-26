🌐 **English** · [繁體中文](Detect-Stats-zh-TW) · [日本語](Detect-Stats-ja-JP)

# Detect Stats

> ⚗ **Experimental tab** (off by default). Detect Stats is a **low-accuracy heuristic** — a shortlist to save you hand-scanning, not an answer.

The **Detect Stats** tab tries to guess which properties hold the **player's stats** (HP / MP / Gold / …) by scoring the game's dumped class metadata and then confirming each guess against the live game. It's a starting point that hands each candidate off to the tools that can verify it.

> ⚠ **Reference only — low accuracy.** These are auto-detected guesses, not guarantees. Always verify the live value and address (via [Live Walker](Live-Walker) / [Value Search](Value-Search)) before using them.

## Running a detection

- **🔎 Detect Player Stats** — shortlist likely player stats and confirm each against the live game (it finds a live instance of the owning class and reads the property's current value). The shortlist keeps the 80 best-scoring fields, and only the top 30 classes are checked live; the status line says when a keyword search hit its 200-row cap or when some classes were not checked.
- **Use snapshot signal (capture → take damage / spend → capture again)** *(optional)* — cross-references your two most-recent [snapshots](Snapshot) and **boosts fields whose value decreased**. Workflow: **capture** a snapshot → **take damage / spend** in-game → **capture again** → then Detect. Needs **≥ 2 usable snapshots**. This turns "a number that went down when I took damage" into a strong signal.
- **Filter by property / class / category…** — a case-insensitive filter over the Property / Class / Category columns; space = AND, and the box remembers keywords that found results.

## Reading the results

Candidates are ranked, **confirmed first**. Columns:

| Column | Meaning |
|--------|---------|
| **Result** | **✓ confirmed** — a live instance was found, its value looks plausible, and the confidence cleared the bar. **· guess** — checked live but not confirmed. **? not checked** — its class was past the 30-class live-check cap, so nothing was measured. |
| **Conf** | The heuristic confidence score. |
| **Category** | The stat it was matched to (HP / MP / Gold / …). |
| **Property** | The property name. |
| **Class** | The class that owns it. |
| **Type** | The property type. |
| **Offset** | The property offset within its class. |
| **Live / signals** | The live value read from the game, plus the signals that scored this row. |
| **Δ snapshot** | The value's change between the two compared snapshots, for fields that decreased (only when **Use snapshot signal** is on). |

The score is a heuristic over the dumped metadata — property name and type, GAS attribute shape, `Current` / `Max` pairing, and property flags (a field marked SaveGame / BlueprintVisible scores higher; editor-only scores lower). It is deliberately conservative: a high confidence still means "verify this", not "this is it".

### Per-row actions

| Button | Action |
|--------|--------|
| **🌍** | Locate a live instance of this class in the GWorld object graph — opens the [Live Walker](Live-Walker), where you can **Copy CE Field**. |
| **finder** | Find all live instances of this class in the [Instances](Instances) tab. |
| **copy** | Copy the property name to the clipboard. |

## Suggested workflow

1. **🔎 Detect Player Stats** (optionally after a capture → change → capture snapshot pair with **Use snapshot signal** on).
2. Pick a plausible row (high confidence, sensible live value, and a matching **Δ snapshot** if you used snapshots).
3. **🌍** or **finder** → reach a live instance, then **verify** the value in [Live Walker](Live-Walker) or [Value Search](Value-Search) before you freeze or edit it.

## Related Pages

- [Live Walker](Live-Walker) — verify the value and **Copy CE Field** for the confirmed candidate.
- [Value Search](Value-Search) — the fallback when the guess is wrong: scan for the value directly.
- [Instances](Instances) — where **finder** lands; then use [Related](Related) ▸ Locate.
- [Snapshot](Snapshot) — provides the "value decreased" signal for **Use snapshot signal**.
