# Scanning plugins (0.11)

`dr scan-plugin <file>` checks one plugin file of `Data`, loaded or not, for things that would break your patches, and rates the load doors it adds or changes. `dr scan-plugins` does it for the whole folder. Nothing is changed in the game or in any file except the report.

## Commands

| Command | What it does |
|---|---|
| `dr list-plugins [<filter>] [<page>\|next\|prev]` | The .esp/.esm/.esl files directly in `Data`, 20 per page, numbered, each `[loaded]` or `[not loaded]`. `<filter>` is part of a name. Same paging as `dr list-patches`. |
| `dr scan-plugin <file>` or `dr scan-plugin --<n>--` | Scan one plugin (`--<n>--` is a line of the last `dr list-plugins`). |
| `dr scan-plugins [all\|unloaded\|loaded]` | Scan every plugin of that kind (default all). The five base game masters are skipped (scan one by name if you want it). |
| `dr open-report` | Open the last report in your default editor. |
| `dr cancel-scan` | Stop a running scan. `dr cancel` also reminds you of it while a scan runs. |

None of these needs `bEnableEditing`. A scan runs on a worker thread: the game keeps running, the console prints a progress line about every 2 seconds, and at the end the summary and the path of the report. Only one scan runs at a time.

## What is scanned

A plugin is read only if it has at least one of these record types: CELL, WRLD, QUST, SCEN, PACK, SMQN, SMBN, SMEN, FACT, DOOR, ACTI, LCTN, NAVI. Dialogue (DIAL/INFO) and NPC_ are not read. A plugin with none of them is listed in the summary as `nothing relevant (no CELL/WRLD/QUST/... records)`. The files are read with skqe, the plugin reader this mod links; it only reads.

The game's own data needed for the comparison (load order, your active patch entries, the doors and cells they involve, the door map of `dr check`, the risk counts of `dr door-info`) is copied on the main thread before the scan starts.

## The report

`Data\DoorRedirect\Reports\scan-<plugin or all>-<yyyyMMdd-HHmmss>.txt`

1. **Against your patches.** For each active entry (door, counterpart, origin cell, vanilla destination, redirect destination, Door-Navmesh navmesh): the doors deleted, initially disabled, moved, given another base, or losing or changing their teleport data; load doors added to or removed from the three cells (the `dr check` problems are worked out again with them, and only new ones are shown); the navmesh overridden; scripted triggers, scripted references and linking references added or changed within 512 units of the doors; quests whose alias is forced to a door or whose script holds one; story-manager nodes, quests and scenes that watch the cells and locations; packages that target a door; scripts added to the doors' base objects.
2. **The plugin's own load doors**, each rated by the twelve rules of [[Risky doors]] (same names and severities) on the plugin's data.
3. **Summary:** per plugin the issues against your patches and the doors rated high or medium, worst first; skipped plugins; errors; the time it took.

A plugin that is not loaded is compared "as if it were added at the end of your load order"; a loaded one "as loaded" (what you have now already includes it, so only what differs from the winning data shows).

## Limits

- No script code is read, so a door script is rated medium (events unknown) instead of high.
- Quest progress in your save is not known (an alias is always rated high).
- Only the plugin and what the game has now are compared; another plugin's overrides of the plugin's records are not seen.
- ACHR (placed NPCs) and dialogue are not read. The 0.10 rules are not filled in from files for cells that are not loaded.
- Time: Skyrim.esm takes about 1.3 s, a typical mod a few milliseconds; a Data folder of several hundred plugins takes a few seconds.
