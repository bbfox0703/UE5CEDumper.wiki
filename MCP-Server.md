🌐 **English** · [繁體中文](MCP-Server-zh-TW) · [日本語](MCP-Server-ja-JP)

# MCP Server (AI clients)

`UE5DumpUI.exe --mcp` turns the UI's exe into a [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server. An AI client such as Claude Code or Claude Desktop starts it and talks to it over stdin / stdout. The AI can then look through a running game the way you do in the UI: find objects, read their fields and class layouts, follow pointers, and run value scans.

The AI can also change the game: turn the gameplay features on and off, teleport the player, write memory and call a game function. Claude Code asks you first. Any other AI client only reads, unless you let it write.

Started with `--mcp`, the exe opens no window. The AI client starts it and stops it.

> ℹ **What the AI can change.** The gameplay toggles (god mode, movement, gravity direction, time dilation, debug camera, mouse cursor, and the experimental Fly, Keep Foreground, See-through and force field), a teleport to explicit coordinates, data in memory (never code or read-only memory), and a call to a UFunction on the game thread (some kinds of call are refused). See [What the AI can change](#what-the-ai-can-change).

Each release also carries `MCP-Setup.html` beside the exe, with the setup steps below.

---

## What you need

- **A game running the UE5Dumper DLL** — deployed as a proxy DLL from the [Proxy Deploy](Proxy-Deploy) tab, injected from the UI, or injected through the bundled Cheat Engine table (see [Quick Start](Quick-Start)).
- **`UE5DumpUI.exe` from the same release as the DLL.** An older DLL answers newer commands with "Unknown command", and the `read_status` tool says when the two builds differ.
- **An MCP client.** The examples below are for Claude Code and Claude Desktop. Any client that starts a local (stdio) server works the same way: command `UE5DumpUI.exe`, argument `--mcp`.

---

## Registering the server

Use the full path to `UE5DumpUI.exe`. The examples use `C:\Tools\UE5CEDumper\`.

### Claude Code

For every project of yours (`--scope user`), or only the current one (`--scope local`):

```bash
claude mcp add --scope user ue5cedumper -- "C:\Tools\UE5CEDumper\UE5DumpUI.exe" --mcp
```

To check it, run `claude mcp list`: it should show `ue5cedumper ... ✓ Connected`. Inside a session, `/mcp` shows the server's tools. A session started before you added the server does not see it, so start a new one. To remove it: `claude mcp remove ue5cedumper -s user`.

### Claude Desktop

Add the server to `%APPDATA%\Claude\claude_desktop_config.json`, then restart Claude Desktop:

```json
{
  "mcpServers": {
    "ue5cedumper": {
      "command": "C:\\Tools\\UE5CEDumper\\UE5DumpUI.exe",
      "args": ["--mcp"]
    }
  }
}
```

### Other clients only read, unless you say so

Which tools a client gets depends on the client:

| Client | Tools |
|---|---|
| Claude Code 2.1.246 or later | The reading tools, `scan_start`, the write tools and the grants. Claude Code's prompt is how you approve a grant. |
| An older Claude Code, or one that sends no version the server can read | The reading tools, `scan_start` and the write tools, without grants: every write is asked about on every call. |
| Claude Desktop and every other client | The reading tools and `scan_start` only. |

To let another client write, add `--writes=any-host` to that client's own registration:

```json
"args": ["--mcp", "--writes=any-host"]
```

> ⚠ **On a client that never asks, or that you set to always allow, the AI then grants itself.** The grant tools and every write run with no prompt. Use `--writes=any-host` only with a client that asks before each tool call. An application built on the Claude Agent SDK can introduce itself as Claude Code and approve tools in code: treat one as a client that never asks.

`--writes=off` turns every write off, for Claude Code too. The server accepts `--mcp` once and at most one `--writes=` value. Any other `--writes=` value, or any other argument, stops the server at once, and the client reports that it failed to start.

---

## Permissions in Claude Code (optional)

Claude Code asks before each tool call. Every tool that only reads has a name that starts with `read_`, so one allow rule in your Claude Code `settings.json` lets all of them run without asking:

```json
{ "permissions": { "allow": ["mcp__ue5cedumper__read_*"] } }
```

In the default permission mode, `scan_start` still asks first. In auto mode, Claude Code decides on its own and may run `scan_start` without asking.

The grant tools, `write_memory`, `write_invoke` and `write_force_field` ask every time, in every permission mode. An allow rule does not skip their prompt.

**Skipping the prompt for writes a grant already covers (default permission mode only).** In the default mode, Claude Code also asks before each write a grant already covers, because it asks before any tool it has no rule for. This rule stops that:

```json
{ "permissions": { "allow": ["mcp__ue5cedumper__read_*", "mcp__ue5cedumper__write_*",
  "mcp__ue5cedumper__revoke_grants"] } }
```

The server still refuses every write no grant covers, and the tools above that ask every time keep asking. Leave this rule out in auto mode for now: there, auto mode's own check of each write against what you asked for is one more look. To be asked before every write again, in every mode, add `"ask": ["mcp__ue5cedumper__write_*"]`.

### Keep subagents from changing the game (recommended)

A subagent or a workflow agent that the AI starts calls the same server, and it holds the grants you gave the main conversation. Its grant prompt looks just like the main conversation's. This hook, in your user-level `~/.claude/settings.json`, refuses their writes and grants and leaves their reads alone. The exe itself is the hook (`--mcp-agent-guard`), so nothing else needs installing. Use your own path:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^mcp__ue5cedumper__(write|grant)_.*$",
        "hooks": [{ "type": "command", "command": "\"C:/Tools/UE5CEDumper/UE5DumpUI.exe\" --mcp-agent-guard" }]
      }
    ]
  }
}
```

A refused call tells the subagent: `UE5CEDumper: a subagent or workflow agent may not change the game. Only the main conversation may, where the user approves each grant; ask it to make the change.`

Claude Code reads hooks when a session starts. If the exe is not at that path, the hook fails to run and the call goes on without it, so update the path whenever you move the exe.

---

## Using it

1. Start the game with the DLL, and load into the game world.
2. Ask the AI about the game. It calls `read_status` first. A game loaded through a proxy DLL needs its object scan before anything else answers; the AI can start it with `scan_start`.
3. With several games running the DLL, the AI lists them (`read_games`) and names the game's pid on every call. You can tell it which game to use.

### Beside the UI

The server and the UI are separate processes and can run together. Each AI session starts its own server.

- **Separate connections.** Each server holds one connection to the game, and the UI holds two. The DLL serves 6 connections at once.
- **Separate value scans.** A value scan belongs to the connection that started it, so the AI's scans never end or limit yours, and yours never end or limit the AI's.
- **Your scans keep their speed.** The AI's heavy walks (value scans, Find References, searches) run in the background, and each takes at most half of the threads that are free. A value scan or snapshot that you start in the UI meanwhile still gets the other half. This needs the DLL from the same release.
- **Nothing shared is changed.** The server leaves out every command that changes state another program uses. It starts the object scan only on a game whose scan has never run.
- **Your holds stay yours.** A feature you turned on in the UI or in a Cheat Engine record is never replaced or turned off by the AI.
- **The UI does not see the AI's work.** What the AI reads appears only in its own conversation.

### Block AI writes

To stop every AI at once, tick **Block AI writes** at the top of the [Teleport](Teleport) tab. Its tooltip says:

> While ticked, every AI session using UE5DumpUI's MCP server (UE5DumpUI.exe --mcp) is refused every change to the game, and each tick ends every grant an AI was given. An AI can still turn off or reset what it holds. To take back what an AI holds, tick this first, then use the card's OFF or Reset.

While it is ticked, the line `AI writes are blocked: AI sessions can read and clean up, but change nothing until you untick this.` appears under it. An AI that tries a change is told that you turned the switch on, and that it should stop and tell you.

Each gameplay card on the Teleport tab shows who else holds its feature, for example `Held by an AI session (pid 1234)`. The card's **OFF** or **Reset** takes the feature over and ends it. Tick **Block AI writes** first, so the AI cannot turn it back on.

The switch is per Windows user (`%LOCALAPPDATA%\UE5CEDumper\ai-writes.json`): a server started over SSH under another account does not see it. If that file cannot be read, the servers refuse every change too. If the window cannot save the switch, the status line says `Block AI writes could not be saved, so AI sessions do not see the change and the box shows the switch as it was. Try again.`

### A game running as administrator

Windows refuses a program that is not elevated the pipe of a game running as administrator. Start the AI client elevated too, or start the game normally. The server says so when it happens.

---

## What the AI can change

This section describes Claude Code 2.1.246 or later. Another client that you registered with `--writes=any-host` gets the same grants, but it asks you or not by its own settings.

### Two group grants, once per game run

A **grant** lets the AI make one kind of change without asking each time. Grants last for one **game run**: from the game's start until it exits or restarts.

| Grant tool | What it covers |
|---|---|
| `grant_god_mode_camera_cursor_time_see_through_foreground` | Turning god mode, the debug camera, the mouse cursor, time dilation, See-through and Keep Foreground on and off. |
| `grant_movement_fly_teleport_may_kill_or_lose_pawn` | Changing movement (walk speed, gravity, jump), gravity direction and Fly, and teleporting the player. This may kill or lose the pawn. |

Claude Code asks you before each grant, in every permission mode, and shows the grant's fixed sentence, for example:

> The user asked for this. Until this game run or this session ends, the AI may change movement, gravity direction and Fly, and teleport the player. This may kill or lose the pawn; a teleport is not undone.

The AI is told to ask for a grant only after you asked for such a change, and to say first in chat what it covers. A write that no grant covers is refused, and the refusal names the grant to ask for.

### One function or one field, asked once

- **One function.** `grant_invoke_one_function_any_object_and_args` names one UFunction by its function and its class's full path, as `read_functions` shows it (for example `//Script/Engine/Actor` and `SetActorHiddenInGame`). After you approve it, `write_invoke_granted_function` calls that function on any object, with any arguments, without asking again. A Blueprint override, or another class's function of the same name, needs a grant of its own. The server refuses this grant for a function the AI may not call at all (see below), for one whose arguments reach other functions or properties by name (a timer by name, a delegate, a latent call), for one taking an FText, for a network RPC and for a Blueprint event graph.
- **One field.** `grant_write_field_one_property_every_instance` names one field and its class's full path, as `read_class` shows them (for example `Health` and `//Script/MyGame/MyCharacter`). After you approve it, `write_field` writes that field on any live instance of the class or a subclass, other characters and NPCs included, with any value its type allows, without asking again. Only a number, a bool or an enum field qualifies; a struct, a string, an object reference, a container or a static array is refused. Each write first reads the bytes and sends them along, so a value that the game or you changed in between is not overwritten. The server never writes a template (a class default object `Default__…`, one of its subobjects, or a Blueprint component template), since what a template holds reaches every instance spawned later.

The prompt shows the fixed sentence and the function or field with its class. Both grants last until the game run or the AI session ends.

### Asked every call

`write_memory`, `write_invoke` and `write_force_field` take no grant. Claude Code asks before each call, in every permission mode, whatever your allow rules say. `write_invoke` is the route for a function that has no grant, and `write_memory` for anything a field grant does not cover.

### What ends a grant

- The game exits or restarts.
- The AI session ends, or its server reconnects (`/mcp` in Claude Code).
- `revoke_grants`: one kind, one function's or one field's grant, or all of them.
- Ticking **Block AI writes**.

A dropped pipe connection to the same game keeps the grants: the AI's holds are released then, and the AI may take them again without asking. `read_grants` lists the grants and how many writes each let through. Ending a grant releases no hold.

### What the AI's changes leave behind

- **Released when the AI session ends.** The features the AI holds are turned off when its server exits, and what you turned on stays. If the game is frozen at that moment (a long load, a debugger), the AI's debug camera is turned off once the game runs again, unless you take the camera first.
- **Not undone.** Fly's speed, key preset and noclip settings, a teleport, and whatever `write_invoke`, `write_invoke_granted_function`, `write_memory` or `write_field` changed.
- **Cleaning up needs no grant.** Turning off or resetting what the AI itself turned on needs no grant, so the AI can always clean up. Turning off what the AI did not turn on (the game's own invulnerability, another program's change) is a change and needs the grant. So does an OFF that also changes a setting (Fly's speed, preset or noclip).

### Rules every change follows

- **Never over you.** When the UI, a Cheat Engine record or another AI session holds a feature, the AI's change is refused and the reply names the holder. The rule binds the AI only: you can change or end what the AI holds at any time from the UI or a Cheat Engine record, and it is then yours.
- **The UI's own ranges.** A value outside the UI's range is refused, not clamped: time dilation up to 3 (world) and 10 (pawn), walk speed and gravity 0.1 to 10 times, jump 10% to 30 times the height, Fly 50 to 20000, See-through 1 to 10.
- **Your teleport markers stay yours.** `write_teleport` goes only to the coordinates it is given. It never reads, saves or clears a marker slot, and **Recall last** in the UI still returns you to where you were before your own last teleport.
- **The experimental features follow the UI's switch.** Fly, Keep Foreground, See-through and the force field refuse to turn on or change while the UI's experimental features are off. Their switch is the faint, unlabelled check box at the bottom of the [System](System) tab, whose tooltip reads **Enable advanced experimental features**. Turning off what the AI itself holds still works.
- **Memory writes are data only.** The DLL refuses code, read-only, guard and uncommitted memory for every program (the UI's field edits included). The AI sends the bytes it read; if you, the game or another program changed them since, nothing is written. A field one of the holds keeps is put back by that hold.
- **Calls never jump the queue.** The AI's game-thread call is refused while one from the UI, a Cheat Engine record or another AI session is still queued or running. A call the game thread did not run in time stays queued and runs later, unless the AI session ends first; it is then dropped. The AI never sends it again.
- **Calls the AI may not make.** The DLL refuses network RPCs, console commands, quitting or travelling to another level, destroying actors or removing a player, writing or deleting save slots, the debug camera's own toggle (that goes through `write_debug_camera`), timers and property setters that take a name, a Blueprint's event-graph entry, latent calls, level streaming, and achievement, leaderboard and in-app purchase calls. The list goes by name: a game function that does the same under another name is not caught, and the prompt is then your check.
- **The DLL must be recent enough.** An older DLL cannot keep the AI's change off yours, so the write tools refuse it and say to update the DLL.

---

## The tools

Addresses go in and come out as hex strings (`"0x7FF6A1B2C3D0"`). Lists come in small pages. A reply that would be too long for the AI is cut by whole entries, and a note says how much was left out.

### Reading tools

Every tool here only reads, and its name starts with `read_` (except `scan_start`).

| Group | Tools |
|---|---|
| Start | `read_games` (the games running the DLL: pid, exe, window title) · `read_status` (engine globals, UE version, object count, DLL build, whether the scan is done; start here) · `scan_start` (starts the object scan on a game whose scan has not run; asks first) |
| Finding objects | `read_search_objects` · `read_find_object` · `read_find_instances` · `read_find_live_instance` · `read_object` · `read_find_by_address` · `read_list_classes` |
| Layouts and values | `read_class` · `read_functions` · `read_instance` · `read_array` · `read_memory` (up to 4 KB) · `read_datatable_rows` · `read_list_enums` · `read_list_functions` |
| World and links | `read_world` · `read_find_refs` · `read_path_from_root` · `read_related` · `read_current_target` |
| Cross-references | `read_search_properties` · `read_property_xrefs` · `read_function_props` · `read_function_code` · `read_functions_by_class` |
| Cheat Engine | `read_ce_pointer` (a module + offsets pointer to an object or a field) |
| Value scan | `read_value_scan_begin` · `read_value_scan_refine` · `read_value_scan_results` · `read_value_scan_end` (Cheat Engine-style scans over UPROPERTY fields) |
| Gameplay state | `read_holds` (each hold: in force or not, and who holds it) · `read_pose` · `read_movement` · `read_time_dilation` · `read_forced_fields` |
| Diagnostics | `read_pipe_clients` (the programs connected to the game's pipe) · `read_offsets` |
| Grants | `read_grants` |

### Changing tools

| Tool | What it does |
|---|---|
| `write_god_mode` | God mode on or off. |
| `write_movement` | Holds walk speed, gravity scale or jump at the base times a multiplier, or resets it. |
| `write_gravity_direction` | Holds the gravity direction at a vector (UE 5.3+), or resets it. |
| `write_time_dilation` | Holds world or pawn time dilation at a value, or resets it. |
| `write_debug_camera` | The engine's debug camera on or off (needs a CheatManager). |
| `write_mouse_cursor` | Shows or hides the game's mouse cursor once; nothing holds it. |
| `write_fly` | Experimental. Fly on or off, its speed, key preset and noclip. |
| `write_foreground_lock` | Experimental. Keep Foreground on or off. |
| `write_see_through` | Experimental. See-through on or off. |
| `write_force_field` | Experimental. Holds a bool or numeric field on every live instance of a class. Asked every call. |
| `write_force_field_reset` | Experimental. Releases one force-field job the AI holds. |
| `write_teleport` | Moves the player to explicit coordinates and returns the pose it left. |
| `write_memory` | Writes up to 4 KB of data at an address, if it still holds the bytes the AI read. Asked every call. |
| `write_invoke` | Calls a UFunction on a live object on the game thread, parameters by name. Asked every call. |
| `write_invoke_granted_function` | Calls the UFunction a function grant names, without asking again. |
| `write_field` | Writes the field a field grant names on a live instance, without asking again. |
| `grant_…` (four tools) | Ask you for a grant; see [What the AI can change](#what-the-ai-can-change). |
| `revoke_grants` | Ends grants. It releases no hold. |

---

## Using it from another machine over SSH

An MCP client can start the server on the game's PC through SSH. The server runs there and talks to the local pipe, so the pipe never faces the network. Register this as the client's command (example for Claude Code):

```bash
claude mcp add --scope user ue5cedumper -- ssh -T user@game-pc "C:\Tools\UE5CEDumper\UE5DumpUI.exe" --mcp
```

- `-T` (no terminal) is required: a terminal would alter the protocol's bytes.
- **Use key authentication.** stdin carries the protocol, so SSH cannot ask for a password, and SSH never accepts a Windows Hello PIN. For an account in the Administrators group, Windows OpenSSH's default configuration reads the public key from `C:\ProgramData\ssh\administrators_authorized_keys`, which must be writable only by Administrators and SYSTEM.
- An administrator's SSH session runs elevated, so a server started that way also reaches a game running as administrator.
- **Block AI writes** is per Windows user: a server started under another account does not see the switch.

### Setting up an SSH server on the game's PC (reference only)

> ⚠ **For reference only.** The commands below are one way to enable the OpenSSH server that ships with Windows 11. They may not work on your machine, and each machine needs its own adjustments: another Windows edition or policy, a firewall, a third-party SSH server instead. Setting up an SSH server is outside the scope of this project.

In a terminal run as administrator:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType 'Automatic'
```

The last line starts the SSH server with Windows; leave it out to start it by hand when needed.

---

## Troubleshooting

| The AI reports | What to do |
|---|---|
| "No game is running the UE5Dumper DLL" | Start the game with the proxy deployed, or inject the DLL. |
| "The game is not scanned yet" | Load into the game world; the AI can then call `scan_start`. |
| "The game's object scan is still running" | Wait: the scan validates its offsets before the object tools answer. |
| "The game's scan finished without finding the object pool (GObjects)" | Run **Extra Scan** in the UE5DumpUI window; scanning again from the AI finds nothing more. |
| "Several games run the UE5Dumper DLL: pass pid on every call" | The AI picks one from `read_games` and names it on every call; you can tell it which. |
| "Only an old UE5Dumper DLL's pipe (...) is up" | Close the game, run **Update All** on the [Proxy Deploy](Proxy-Deploy) tab, and start the game again. |
| "Every connection to game N's pipe is taken" | Close a program holding one. The message names them when the DLL's log recorded them. |
| "Windows refused the connection to game N: the game runs as administrator" | Start the AI client elevated too, or start the game normally. A server started over SSH runs elevated for an administrator account. |
| "Windows refused the connection to game N although this server runs elevated" | Another process probably created that game's pipe name first. Close it, or restart the game. |
| "... did not answer within N s" | The game is paused, loading or very large; the next call reconnects. |
| "Not changed: no grant covers this for this game. Call grant_..." | The AI asks you for that grant first; Claude Code shows you what it covers. |
| "... the user turned on "Block AI writes" in the UE5DumpUI window ..." | You blocked AI writes. Untick **Block AI writes** on the Teleport tab when you want the AI to change the game again. |
| "UE5CEDumper: a subagent or workflow agent may not change the game." | The agent-guard hook refused a subagent's change. Ask the main conversation to make it. |
| "Not sent: the connection now reaches another game run ..." | The game restarted between the AI's check and its write. A grant for the old run does not carry over. |
| "'...' must be from X to Y" | The value is outside the UI's own range for it. |
| The AI has no `write_*` tools | If its registration passes `--writes=off`, remove it. Otherwise its client is not Claude Code: add `--writes=any-host` to that client's registration (read the warning there first). An older Claude Code has the write tools but no grants, so every write is asked about; update it for the grants. |
| "Not changed: ... is held by ..." | You (or the named program) hold that feature. Release it where it was set if you want the AI to take it. |
| "... is an experimental feature, and the UE5DumpUI window's experimental features are off" | Turn the UI's experimental features on (the check box at the bottom of the System tab) if you want the AI to use them. |
| "The game's DLL is build N, older than M" | Run **Update All** on the Proxy Deploy tab and restart the game, or inject the new DLL. |
| "Not written: the memory at ... changed since it was read" | You, the game or another program changed the memory after the AI read it; the reply shows what is there now. |
| "Not invoked: ... has a game-thread call still queued or running" | A call from you or another program has not run yet. The AI can call again once it has (`read_holds` lists outstanding calls). |
| "Not invoked: a game-thread call this server made is still queued or running" | The game thread has not run the AI's last call. It runs when the game responds, or is dropped when the AI session ends. |
| The client shows the server as failed | Check the path to `UE5DumpUI.exe`, that antivirus has not blocked the file, and that the registration passes no argument but `--mcp` and one `--writes=` value. |

The server writes its log to `%LOCALAPPDATA%\UE5CEDumper\Logs\UE5DumpUI\mcp-<date>-<time>-<pid>.log`, one file per server. Files older than 21 days are deleted.

---

## Updating to a new release

Each AI session keeps its server running while the session is open, and Windows does not let a running exe be replaced. Close the AI sessions (or Claude Desktop) before you copy a new `UE5DumpUI.exe` over the old one. Update the game's DLL too: for a proxy, run **Update All** on the [Proxy Deploy](Proxy-Deploy) tab and restart the game. If you moved the exe, update its path in the client's registration and in the agent-guard hook.

---

## Related Pages

- [Teleport](Teleport) — the **Block AI writes** switch and the cards' "Held by …" labels.
- [Quick Start](Quick-Start) — getting the DLL into a game.
- [Proxy Deploy](Proxy-Deploy) — deploying the proxy DLL and **Update All** after an update.
- [System](System) — the experimental-features switch that the AI's experimental tools follow.
