[README(1).md](https://github.com/user-attachments/files/36900622/README.1.md)
# Player Audit Toolkit for Luanti (Minetest)

A lightweight, local auditing toolkit for Luanti server administrators and moderators investigating suspicious inventory activity, including possible item duplication in modded survival and economy servers.

The toolkit consists of a server-side Lua mod that records selected in-game inventory and world actions, and a standalone Python program that follows the server log, extracts audit records and flags rapid inventory gains for further investigation.

**The toolkit is an evidence-gathering aid, not an automatic anti-cheat or ban system.** It does not modify inventories, change permissions, punish players or transmit records externally.

## Downloads

| Package | Description |
| --- | --- |
| [player_audit_v2.zip](./player_audit_v2.zip) | Server-side Lua mod, configuration, installation guide and regression tests |
| [audit_watcher_v2.zip](./audit_watcher_v2.zip) | Standalone Python log watcher, configuration, documentation and tests |

Both packages contain source code and their own detailed README.

## How it works

~~~text
Luanti game server
        |
        v
player_audit (Lua mod)
        |
        v
debug.txt / server log
        |
        v
audit_watcher.py (Python)
        |
        v
Filtered audit report + investigative alerts
~~~

The Lua mod collects observations from the game. The Python watcher organizes them separately from the rest of the server log and uses a configurable sliding time window to identify patterns worth reviewing.

## Features

### Lua server mod

- Configurable watchlist using exact player names.
- All-item, inclusion-list or exclusion-list filtering.
- Inventory baselines on joining and final observations on leaving.
- Inventory gain and loss snapshots, including complete stack disappearance.
- Manual inventory transfer records with item quantities and slot indices.
- Selected chest and machine transactions with world coordinates.
- Optional snapshots of explicitly configured, loaded containers and machines, useful when investigating Technic or Pipeworks automation.
- Bounded shared-container correlation; optional proximity-based node transaction logging.
- Crafting, digging, placement and pickup-attempt observations.
- Existing node callbacks and inventory permission checks are preserved.
- Tagged records in the server log using the default prefix `[PLAYER_AUDIT]`.

### Python log watcher

- Compatible with the v2 Lua audit record format.
- Extracts tagged audit lines into one combined report.
- Maintains independent rapid-gain histories for each player.
- Uses recorded Lua server time rather than the time a line is read.
- Avoids duplicate burst contributions and repeated alerts within the same qualifying episode.
- Handles ordinary input log rotation, truncation and partial lines.
- Supports live monitoring or deliberate historical replay.
- Requires no third-party Python packages.

## Requirements

- A Luanti server with permission to install server-side mods.
- Python 3.10 or later for the standalone watcher.
- Read access to the server log and write access to a separate report file.
- A staging or test world for verifying compatibility before public deployment.

The Lua mod supports optional integration with the `default`, `technic` and `pipeworks` mods. Actual node names, inventory lists and callbacks vary between game and mod installations.

## Installation

### 1. Install the Lua mod on your server

1. Back up the world and any existing version of the mod. Stop the server.
2. Extract `player_audit_v2.zip`.
3. Copy the enclosed `player_audit/` directory into your world's `worldmods/` directory, or install it using your server's normal mod deployment procedure. Do not install two copies.
4. Open `player_audit/init.lua` and edit the `AUDIT_POLICY` table near the top.
5. Restart the server and check the log for `[PLAYER_AUDIT]` and `category=AUDIT_START`.

At minimum, replace the example username with the player you intend to monitor:

~~~lua
watched_players = {
    ["PlayerName"] = true,
},
~~~

The watchlist is case-sensitive. Review the item filter, snapshot interval and selected node types for your server.

Automated container snapshots are disabled by default. To enable one, add an entry to the `watched_containers` table using the actual coordinates and inventory lists of the machine or chest:

~~~lua
watched_containers = {
    {
        pos = {x = 100, y = 20, z = -50},
        lists = {"main"},
        label = "Test chest",
    },
},
~~~

The coordinates are examples. For machines, use the actual list names used by the installed mod. Only loaded nodes and the selected real inventory lists are sampled.

### 2. Run the Python watcher

Extract `audit_watcher_v2.zip` into a separate directory. Open a terminal in that directory and run:

~~~bash
python3 audit_watcher.py \
    --input /path/to/luanti/debug.txt \
    --output /path/to/suspect_audit_report.log
~~~

Replace both example paths. The report's parent directory must already exist, and the source log and output report must be different files.

By default, the watcher starts at the end of an existing log and follows new entries. Stop it with **Ctrl+C**. To examine existing historical entries, explicitly use:

~~~bash
python3 audit_watcher.py \
    --input /path/to/luanti/debug.txt \
    --output /path/to/replayed_audit.log \
    --from-start
~~~

The watcher can also be configured by editing the `WATCHER_CONFIG` dictionary in the Python script. It does not install an automatic background service.

## Understanding the evidence

| Record | Meaning |
| --- | --- |
| `INV_BASELINE` | Initial or recovered observed inventory totals |
| `INV_GAIN` / `INV_LOSS` | Net change between successful inventory snapshots |
| `INV_MOVE` / `INV_PUT` / `INV_TAKE` | Player-side inventory actions |
| `NODE_MOVE` / `NODE_PUT` / `NODE_TAKE` | Manual transactions at selected nodes |
| `CONTAINER_GAIN` / `CONTAINER_LOSS` | Net stock change in a configured node inventory, with unknown actor attribution |
| `CRAFT`, `DIG_NODE`, `PLACE_NODE` | Observed gameplay actions |
| `PICKUP_ATTEMPT` | A pre-pickup observation, not confirmation of successful collection |
| `INV_GAP`, `CONTAINER_GAP`, `WATCHER_GAP` | A break in evidence continuity |

The default burst policy flags four positive inventory gain records for the same player within 15 seconds, across at least two distinct snapshot timestamps. Alerts are tagged:

~~~text
[ALERT: RAPID_GAIN_BURST]
~~~

An alert may arise from perfectly legitimate activities such as mining, crafting, shop purchases, chest transfers or automated production. It is an investigative lead, not a finding of misconduct.

## Limitations and responsible use

- Periodic snapshots observe net inventory changes, not every intermediate transaction.
- Automated mod-to-mod transfers are not universally observable; configured container snapshots do not establish who caused a change.
- Specialized inventory mods may require additional integration. Detached inventories, custom entities and unloaded areas are not comprehensively covered.
- Multiple records can describe different sides of the same transaction. Do not sum transfer callbacks and snapshots as independent quantities.
- Shared-container access or proximity does not establish cooperation between players.
- The watcher has no persistent reading cursor across restarts. Rapid log replacement or other interruptions may cause evidence gaps.
- Use the toolkit only on servers you administer or are authorized to moderate. Restrict reports to authorized staff and use appropriate log retention.

## Verification status

| Component | Tested |
| --- | --- |
| Lua mod | 20/20 mock-server tests passed under Lua 5.3 and Lua 5.4 |
| Python watcher | 23/23 automated tests passed under Python 3.12 |
| Lua-to-Python integration | Actual mock-Lua log records replayed through the watcher; one expected alert produced |
| Live Luanti server with Technic/Pipeworks | Not yet qualified |

Both archives include their test sources and results. Test the installation in a backup or staging world with your actual game/mod versions before using it on a production server.

## Reporting issues

When reporting a bug, include the Luanti version, game and relevant mod versions, Python version (for the watcher), the reproduction steps and a small redacted log excerpt. Remove private player details and unrelated server information before publishing reports.
