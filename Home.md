# UE5CEDumper Wiki

**UE5CEDumper** is a C++ DLL + Cheat Engine Lua bridge **Unreal Engine dumper** for **UE4 (4.18+)** and **UE5 (5.0 – 5.8)**. It locates the global engine pointers (GObjects / GNames / GWorld), walks the live `UObject` / `UStruct` hierarchy, and streams everything to an Avalonia GUI for browsing, instance search, and Cheat Engine export — with offsets discovered **dynamically** (never hardcoded), so new games and engine minor-versions usually work with no changes.

---

## 📖 Pages

**Getting in**

| Page | What it covers |
|------|----------------|
| **[Quick Start: Install & Run](Quick-Start)** | Get UE5CEDumper into a game and see live data — via **Proxy DLL** (no Cheat Engine, recommended) or **Cheat Engine DLL injection**. |
| **[Proxy Deploy](Proxy-Deploy)** | Use **Scan Steam** to detect games and deploy a proxy DLL; update/redeploy; try `version.dll` first, then fall back to another proxy — or CE injection — if it won't load or crashes the game. |

**Browsing the object graph**

| Page | What it covers |
|------|----------------|
| **[Object Tree](Object-Tree)** | The left-side hierarchy of all UObjects; keyword filter; hand off a class to the **Instances** tab. |
| **[Instances](Instances)** | Find a class by class/object name, paste an address to reverse-look-up the object, and **Locate in GWorld** to check it's reachable in the live world. |
| **[Live Walker](Live-Walker)** | The core browser — **Start from GWorld**, drill into fields/pointers, the Options that change its behavior, and how it generates Cheat Engine data (**Copy CE XML** vs **Copy CE Field**). |

**Searching & analysis**

| Page | What it covers |
|------|----------------|
| **[Value Search](Value-Search)** | Single- and multi-value (group) scans, conditions, **Locate in GWorld** — plus what **Native-C** data is, why games have it, and why a normal scan can't find it. |
| **[Interesting Functions & Properties](Interesting-Funcs-and-Props)** | Why the scored candidate lists exist — jump straight to teleport/damage/money functions and HP/gold/stat properties instead of hand-scanning thousands. |

> This wiki uses **Home** as the index. Each topic above is its own page.

---

## 🔗 More

- **[Repository README](https://github.com/bbfox0703/UE5CEDumper#readme)** — full feature list, screenshots, tested-games matrix.
- **[Releases](https://github.com/bbfox0703/UE5CEDumper/releases)** — prebuilt Windows x64 binaries.
- In-repo **`docs/`** — roadmap, tips, pipe protocol, export formats, technical notes.