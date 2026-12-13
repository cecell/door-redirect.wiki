# Console commands

Open the console with `~` and type `dr <command>`. Command names ignore upper and lower case. `dr` on its own, or `dr help`, shows the list.

Everything you set is kept **in memory only**. It survives loading a save, but is lost when you exit the game. Only `dr write-patch` writes to disk. The walk-through is on [[Creating a patch in game]].

Since 0.6 the commands that change things only work when `bEnableEditing = 1` in `Data\SKSE\Plugins\DoorRedirect.ini` ("Editing switch" at the end of this page). They are marked **(editing)** in the table. With editing off they answer:

```
DR: Editing is turned off. Set bEnableEditing = 1 in Data\SKSE\Plugins\DoorRedirect.ini, then run 'dr reload'.
```

"Run again" means: type the same command as the **very next** `dr` command. Any other `dr` command in between cancels the question.

## Summary

| Command | Aliases | What it does |
|---|---|---|
| `dr patch <name>` or `dr patch --<n>--` | | **(editing)** Choose (or start) the patch file `<name>_DOOR.ini`. |
| `dr list-patches [<page>\|next\|prev]` | | List the patch files, 20 per page, with the number of entries in each. |
| `dr list-entries [<file>] [<page>\|next\|prev]` | `entries` | List the entries of a patch file, numbered, ON or OFF. |
| `dr toggle [<file>] --<N>--` | `entry-toggle` | **(editing)** Switch entry N on or off. |
| `dr entry-on [<file>] --<N>--` | | **(editing)** Switch entry N on. |
| `dr entry-off [<file>] --<N>--` | | **(editing)** Switch entry N off. |
| `dr list-plugins [<filter>] [<page>\|next\|prev]` | | (0.11) List the plugin files in `Data`, numbered, `[loaded]` or `[not loaded]`. See [[Scanning plugins]]. |
| `dr scan-plugin <file>\|--<n>--` | | (0.11) Check one plugin, loaded or not, against your patches and rate its load doors; writes a report. |
| `dr scan-plugins [all\|unloaded\|loaded]` | | (0.11) Scan every plugin in `Data`. |
| `dr open-report` | | (0.11) Open the last scan report. |
| `dr cancel-scan` | | (0.11) Stop a running scan. |
| `dr door-info [<door>]` | `door` | Everything known about a door: its data, where the game sends you, the navmesh there, door portals, our entry, and (0.10) its risks. |
| `dr tp-door-dest [<door>] [force]` | `tp-arrival` | Go to where a door drops you, check the spot, go back if it is unsafe. |
| `dr whereami` | `where` | Worldspace, cell, position, angles, navmesh triangle, game date and time. |
| `dr check [<file>]` | | (0.7) Check the active entries, or one patch file's entries, for problems. (0.10) Also sums up each door's risks. |
| `dr refresh-risks [<file>] [--<N>--]` | | **(editing)** (0.10) Write the `; DR-RISK` comment lines above the entries again from today's rules. |
| `dr set-who all\|player\|npcs` | | **(editing)** (0.7) Who the entry being built applies to. |
| `dr set-facing door-away\|door-facing\|<degrees>\|<letter>\|current` | | **(editing)** (0.9) The angle of the entry being built. |
| `dr set-prompt [<text>]` | | **(editing)** (0.7b) The door prompt text of the entry being built; no text = automatic (the destination's name). |
| `dr enable-editing` | | (0.7) Turn editing on until you quit the game (the INI is not changed). Listed in `dr help` only while editing is on. |
| `dr disable-editing` | | (0.7) Turn that off again (only if the INI says `bEnableEditing = 0`). Listed in `dr help` only while editing is on. |
| `dr add-door` | | **(editing)** Register the selected load door, or the next load door you use. |
| `dr print-door` | | Show the registered door. |
| `dr deregister-door` | `dereg-door` | **(editing)** Forget the door (run twice). |
| `dr tp-to-door` | | **(editing)** Go back to where you stood at `dr add-door`. |
| `dr set-destination [force]` | `set-dest` | **(editing)** Register where you stand as the destination. |
| `dr navm-check` | | Is this spot on navmesh? |
| `dr print-dest` | | Show the registered destination. |
| `dr dereg-destination` | `dereg-dest` | **(editing)** Forget the destination (run twice). |
| `dr tp-to-destination` | `tp-to-dest` | **(editing)** Go to the registered destination. |
| `dr conflicts [<door>]` | `conflict`, `check-conflict`, `check-conflicts`, `conflict-check`, `conflict-checks` | List patch files that have entries for a door. |
| `dr open-file <name>` or `--<n>--` | | **(editing)** Open a patch file in your default editor. |
| `dr write-patch [note]` | `patch-write`, `write` | **(editing)** Write the entry to `Data\DoorRedirect\<name>_DOOR.ini`. |
| `dr cancel` | | Stop waiting for a door; or (run twice) end the patch, which is **(editing)**. |
| `dr reload [<name>\|--<n>--]` | | Re-read all rule files, or one patch file. Nothing changes if a file has an error. |
| `dr replan [all]` | | Make the selected NPC (or every loaded NPC) plan its route again now. |
| `dr status` | | Show the patch file, door, destination, waiting state. |
| `dr help` | | Show the command list. |

Unknown command:

```
DR: Unknown command 'foo'. Run 'dr help' for the commands.
```

## Patch files

### `dr patch <name>`

Chooses the patch file `Data\DoorRedirect\<name>_DOOR.ini`. It does not have to exist. A trailing `_DOOR` or `_DOOR.ini` (any case) is dropped, so the suffix is never doubled. The same goes for every command that takes a patch name (`dr open-file`, `dr reload`).

```
DR: Patch registration ready for patch-filename: "MyPatch". Next, run: 'dr add-door' or 'dr help' for more options.
```

`dr patch --3--` uses line 3 of the last `dr list-patches`. Problems:

```
DR: Patch filename required. Run 'dr list-patches' to list patch files
DR: No patch number 9. Run 'dr list-patches' to list patch files
DR: Invalid patch filename.
```

### `dr list-patches [<page>|next|prev]`

```
DR: Run 'dr patch --<line-number>--' to use filename
DR: Run 'dr open-file --<line-number>--' to open it in your editor
1. 01_Whiterun        (2 entries)
2. MyPatch        (1 entry)
Page 1 of 1. 'dr list-patches next|prev|<page>'
```

After each name come 8 spaces and the number of `Door` and `Door-Conditional` entries in that file.

Files are in load order ([[Load order and precedence]]). Numbers continue across pages (page 2 starts at 21). `next` past the end stays on the last page. A bad page: `DR: 'x' is not a page. Use 'dr list-patches [<page>|next|prev]'.`

### `dr list-entries [<file>] [<page>|next|prev]` (`dr entries`)

Numbers every `Door`, `Door-Conditional` and `Door-Navmesh` entry of a patch file: 1-based, in file order, switched-off entries included. `<file>` is a name or `--<n>--` (a line of the last `dr list-patches`); without it the open patch (`dr patch`) is used, else the file the last `dr list-entries` showed.

```
DR: Entries in 'MyPatch' (3):
1. line 2  ON  Door  0x16072~Skyrim.esm -> 0x9712~Skyrim.esm (23545.00, -44728.00, -74.30)  ; Bannered Mare back door
2. line 5  OFF  Door-Conditional  0x1A2B3~Skyrim.esm -> edid:WhiterunBanneredMare~Skyrim.esm (100, 200, 300)  if IS:Open Cities Skyrim.esp, NOT:Foo.esp
3. line 11  ON  Door  0x3~Skyrim.esm -> 0x30~Skyrim.esm (7, 8, 9)
DR: Run 'dr toggle [<file>] --<N>--' to switch an entry on or off.
```

The text after `;` is the comment line directly above the entry, if any. The list shows 20 entries per page; the last word `next`, `prev` or a page number chooses the page (more than one page adds a `Page x of y` line). A file named `next`, `prev` or with only digits must be given as `--<n>--`.

### `dr toggle [<file>] --<N>--` (`dr entry-toggle`, `dr entry-on`, `dr entry-off`)

**(editing)** Switches one entry on or off. `dr entry-on` and `dr entry-off` set the state; `dr toggle` flips it.

The two selectors stack in this order, file first, entry last:

| You type | Meaning |
|---|---|
| `dr toggle --5--` | entry 5 of the default file: the open patch, else the file the last `dr list-entries` showed |
| `dr toggle --2-- --5--` | file 2 of the last `dr list-patches`, entry 5 |
| `dr toggle MyPatch --5--` | the file `MyPatch_DOOR.ini`, entry 5 |

```
DR: Entry 5 in 'MyPatch' is now off. Run 'dr reload' and then 'dr replan all' for the change to take effect.
```

Off means every line of the entry (both lines of a braced entry, all of them) gets `;OFF ` in front; on removes it. The note line above stays and nothing else in the file changes. The rules treat `;OFF ` lines as comments, but `dr list-entries` still lists them, as OFF, with the same number, so numbers never move when you toggle. The file is rewritten atomically.

```
DR: Which patch file? Run 'dr list-patches' and give the file first, e.g. 'dr toggle --2-- --5--'.
DR: No entry number 9 in 'MyPatch'. Run 'dr list-entries MyPatch' to list them.
DR: Which entry? Give its number from 'dr list-entries', e.g. 'dr toggle --5--' or 'dr toggle --2-- --5--'.
```

### `dr open-file <name>` or `dr open-file --<n>--`

Opens the file in the program Windows uses for `.ini` files.

```
DR: Opened 'MyPatch_DOOR.ini' in your default editor.
DR: No patch file 'MyPatch'. Run 'dr list-patches' to list patch files
DR: Patch filename required. Run 'dr list-patches' to list patch files
```

### `dr write-patch [note]` (`dr patch-write`, `dr write`)

Saves to `Data\DoorRedirect\<name>_DOOR.ini`; `dr write-patch` adds `_DOOR.ini` itself, so give only `<name>` to `dr patch`. Adds the registered door and destination to the patch file, then loads the rules again so it works at once. The optional note becomes a `;` comment line above the entry. Afterwards the door and destination are cleared; the patch stays chosen.

```
DR: Patch for door 'Skyrim.esm':'0x16072' appended to patch file: 'MyPatch'
DR: This entry is now used for door 0x16072~Skyrim.esm: MyPatch_DOOR.ini line 4.
```

See [[Creating a patch in game]] for the error messages.

## Doors

### `dr add-door`

With a load door selected in the console, registers it. With nothing selected, waits for the next load door you use, brings you back to where you stood, and registers that door. It also saves where you stood (for `dr tp-to-door`).

If a door is already registered it only says so; run it again to replace it. It also reports when the open patch file already has entries for this door, and whether a similar destination already exists. Messages: [[Creating a patch in game]].

### `dr print-door`

```
DR: Registered door: '0x16072~Skyrim.esm'
```

or `DR: No door is registered. Run 'dr add-door' to begin or 'dr help' for more options.`

### `dr deregister-door` (`dr dereg-door`)

```
DR: Are you sure you want to deregister door: 0x16072~Skyrim.esm? If so, run command again or 'dr help' for more options.
```

Run it again:

```
DR: Door deregistered. Run 'dr add-door' to start again, or 'dr help' for more options.
```

### `dr tp-to-door`

Takes you to where you stood when you ran `dr add-door`. If nothing is saved: `DR: No door registered. Register a door first or run 'dr help' for more options.`

### `dr conflicts [<door>]`

Also typed as `dr conflict`, `dr check-conflict`, `dr check-conflicts`, `dr conflict-check` or `dr conflict-checks`. Lists every patch file that has entries for one door, with the number of entries. The door is:

- the one you type: `0x<hex>~<plugin>` or `edid:<editor id>~<plugin>`, else
- the one selected in the console, else
- with nothing selected, the next load door you use (you come back to where you stood and nothing is registered). `dr cancel` stops waiting.

```
DR: Patch files with entries for door 0x16072~Skyrim.esm:
2 - MyPatch
1 - OtherPatch
```

or `DR: No patch file has entries for door 0x16072~Skyrim.esm.` After a walk-through you also get a notification, shown a moment after the loading screen has closed. Only one of this and `dr add-door` can be waiting at a time; starting one stops the other.

```
DR: Conflict check: close the console and activate or walk through a door, or run 'dr cancel'.
```

### `dr door-info [<door>]` (`dr door`)

The door is the one you type (`0x<hex>~<plugin>` or `edid:<editor id>~<plugin>`), else the selected one, else (nothing selected) the next load door you use: you are brought back to where you stood, the result is printed in the console and a short notification says so. `dr cancel` stops waiting. It prints:

- **The door**: token, editor ID, base form (token and name), cell and worldspace, position, rotation in degrees, whether it is a load door.
- **Vanilla destination** (the door's teleport data): the arrival marker position and rotation, the counterpart door (token, editor ID, cell, worldspace) and the destination cell. If the counterpart door is not in memory the destination is "not loaded".
- **Navmesh at the arrival marker**, from two sources. "engine" is the game's own location builder, the one the NPC route planner uses, which also works for a cell that is not loaded: navmesh, triangle, and (when that navmesh is in memory) whether the triangle exists. "loaded data" is the navmesh in memory at that point, with "same as the engine's" or "DIFFERS from the engine's".
- **Door portals**, for the door and its counterpart: the navmesh door portal (`doorPortals`, else `closedDoors`) for that door in the navmesh of the door's own cell: navmesh, triangle index, whether that triangle exists, and whether the portal's door really is this door. If no portal names it, the nearest one within 512 units is shown with the door it belongs to. A cell that is not loaded is reported as such.
- **Risks** (0.10): what a redirect of this door could break, one line per finding, high first, or `DR: Risks: none found (rules 1-12).`, then notes about what could not be checked. See [[Risky doors]].
- **DoorRedirect**: the entry in use (file and line, or JSON rule), its destination, whether it is still pending, and the planner's view (what the hooked far side is, with the same engine navmesh check), or "no rule for this door".

### `dr tp-door-dest [<door>] [force]` (`dr tp-arrival`)

Goes to where a door drops the player. The door is the one you type, else the selected one, else the last load door you went through this session. With none: `DR: Select a door (or walk through one first).`

The target is the active entry's destination if the door has one, else the vanilla arrival marker. You are teleported there first (the destination usually is not loaded yet). When the move has finished, the floor under the target is found with a ray from 128 units above it, and the spot is checked: a floor, room for a body, and a navmesh triangle.

```
DR: At the arrival point of door 0x16072~Skyrim.esm: x:23545.00;y:-44728.00;z:-74.30 (on navmesh, triangle 17).
```

If the spot is not safe you are sent back to where you were, unless you added `force`:

```
DR: The arrival point of door 0x16072~Skyrim.esm is not safe (not on the navmesh). Run 'dr tp-door-dest force' to go anyway.
```

With `force` you stay, and the message says `(not safe: <reason>; forced)`.

### `dr whereami` (`dr where`)

```
DR: WRLD: Tamriel 0x3C~Skyrim.esm
DR: CELL:  0x1A26F~Skyrim.esm
DR: pos-x: 23545.12; pos-y: -44728.50; pos-z: -74.30
DR: rot-x: 0.00; rot-y: 0.00; rot-z: 90.00
DR: navm: yes, 0x4B3C~Skyrim.esm, triangle 17 (winner: Skyrim.esm)
DR: time: 14:05, 17 Last Seed, 4E 201
```

In an interior the first line is `DR: WRLD: none (interior)`; with no navmesh under you, `DR: navm: no`. Positions and angles have 2 decimals; editor IDs are empty when the game does not know them (exterior cells have none).

## Destinations

### `dr set-destination [force]`

Registers where you stand: cell, position, facing and tilt. It refuses a spot more than 100 units above the ground, or a spot off the navmesh, unless you add `force`. A forced destination is written with placement `exact`. Full messages: [[Creating a patch in game]].

### `dr navm-check`

Tells you whether your spot is on a navmesh triangle, and if not how far the nearest one is. Changes nothing.

On a triangle (0.8) it also prints which one, ready to paste into a `Door-Navmesh` entry ([[Patch file format]]):

```
DR: Current position is on a NAVM triangle.
DR: navmesh 0x7A2B1~Skyrim.esm triangle 12 (winner: USSEP.esp)
DR: Door-Navmesh fields (door|navmesh|triangle|winner): <door>|0x7A2B1~Skyrim.esm|12|winner:USSEP.esp
```

`winner` is the plugin whose version of that navmesh is in effect now.

### `dr print-dest`

```
DR: Registered destination:
Position: x:-125.10;y:-1101.70;z:68.00
Heading: x:0.00;y:0.00;z:90.00
CELL-edid:WhiterunBanneredMare:0x9712~Skyrim.esm
```

### `dr dereg-destination` (`dr dereg-dest`)

Run twice, like the door version:

```
DR: Are you sure you want to deregister the destination? If so, run command again or 'dr help' for more options.
DR: Destination deregistered. Run 'dr set-destination' to start again, or 'dr help' for more options.
```

### `dr tp-to-destination` (`dr tp-to-dest`)

Takes you to the registered destination, facing the way you were when you registered it. If none: `DR: No destination registered. Register a destination first or run 'dr help' for more options.`

## Other

### `dr cancel`

- While waiting for a door: stops waiting (`DR: Door registration canceled...` or `DR: Conflict check canceled.`).
- Otherwise, with a patch, door or destination set: asks, then (run again) ends the patch and clears everything. `DR: Patch creation ended`
- Nothing to cancel: `DR: Nothing to cancel.`

### `dr reload [<name>]`

Re-reads every rule file (JSON and patch files) and the settings in `DoorRedirect.ini` (`bEnableEditing`, `bTrace`). Use it after you edit a file by hand, or after `dr toggle`.

```
DR: Rules reloaded: 12 door(s) redirected. See DoorRedirect.log for skipped entries. NPCs keep routes they already planned: run 'dr replan all' to make them plan again.
```

All files are checked first. If any file has an error, every error is printed (file, line, reason) and nothing changes:

```
DR: MyPatch_DOOR.ini line 4: placement must be navmesh, exact, ground or safe (got 'exakt')
DR: Reload refused: fix the errors above. The current settings are kept.
```

A patch file that was loaded last time but is gone now is reported once per file, and the reload still goes ahead:

```
DR: Patch file 'MyPatch' no longer exists; its entries are no longer used.
```

`dr reload MyPatch` or `dr reload --3--` (line 3 of the last `dr list-patches`) reloads only that patch file. The other files' entries stay as they were, with the same precedence:

```
DR: Patch 'MyPatch' reloaded: 3 door(s) redirected.
```

`dr reload` does not change routes NPCs have already planned. `dr replan` does.

### `dr replan [all]`

An NPC keeps a route it has planned until it plans again. `dr replan` makes it plan again now, so a changed rule is used at once. Select the NPC in the console first:

```
DR: Lydia (0x000A2C94) will plan its route again.
```

`dr replan all` does it for every loaded NPC (not the player, not the dead):

```
DR: 14 NPC(s) will plan their routes again.
```

With nothing selected and no `all`: `DR: Select an NPC (or run 'dr replan all') to make NPCs plan their routes again.`

### `dr check [<file>]`

Looks at every active entry (the one that won for its door) against the current load order. `dr check MyPatch` (or `--3--`) looks at every entry of that file, including entries another entry beat (those only get the destination checks). It does not need editing to be on.

```
DR: Checked 4 entries: 1 problem(s), 1 note(s).
DR: MyPatch_DOOR.ini line 3: door 0x16072~Skyrim.esm was the last way into WhiterunBanneredMareCellar: nothing leads there any more (both). Its residents can't get home. Add an entry that leads into WhiterunBanneredMareCellar (for example a return door).
DR: MyPatch_DOOR.ini line 3: the way back from WhiterunBanneredMareCellar (door 0x1A2B3~Skyrim.esm) still comes out at 0x16072~Skyrim.esm, which now leads to WhiterunBanneredMare. Consider an entry for 0x1A2B3~Skyrim.esm too.
DR: Door map: 5210 load door(s) in memory, 4120 of them without a linked door in memory. The checks only see doors that are in memory.
```

(The numbers and names above are an example.) Since 0.10, `dr check` also adds a note for each active entry whose door has a high or medium risk, and one when the `; DR-RISK` comments in the file no longer match:

```
DR: MyPatch_DOOR.ini line 3: door 0x3650E~Skyrim.esm: 1 high / 3 medium risk(s) (see the comments above the entry, or 'dr door-info 0x3650E~Skyrim.esm')
DR: MyPatch_DOOR.ini line 3: door 0x3650E~Skyrim.esm: risk comments are out of date: run 'dr refresh-risks MyPatch'
```

A door that isn't in memory is summed up from the comments in the file. The same check runs when the game's data is loaded and after `dr reload`; every line goes to `DoorRedirect.log`. If it finds a problem, one notification appears after the first save loads: `DR: DoorRedirect found 1 problem(s) in patch files. Run 'dr check' in the console.` Notes alone don't notify. After `dr reload` that text is printed to the console. The console shows at most 40 finding lines; the rest are in the log. What each finding means: [[Troubleshooting and FAQ]].

### `dr refresh-risks [<file>] [--<N>--]`

Editing command (0.10). Rewrites the `; DR-RISK` comment lines above the entries of a patch file (`<file>` = name or `--<n>--`; default the open patch) from today's rules: all entries, or only entry N. The file is replaced in one safe step; notes, entries, line endings and a BOM stay as they were. Entries whose door isn't in memory are skipped.

```
DR: Risk comments in 'MyPatch': 2 entries rewritten, 1 already current, 1 skipped because the door isn't in memory (go near it and run the command again).
```

What the lines mean: [[Risky doors]].

### `dr set-who all|player|npcs`

**(editing)** Sets who the entry you are building applies to (default `all`). `dr write-patch` writes it as `who:npcs` or `who:player` at the end of the entry (nothing for `all`) and then sets it back to `all`; `dr cancel` (ending the patch) does too. `dr status` and `dr print-dest` show it. Without an argument it tells you the current value.

```
DR: Who set to 'npcs' (only NPCs). 'dr write-patch' saves it with the entry; 'dr status' and 'dr print-dest' show it.
```

### `dr set-facing door-away|door-facing|<degrees>|<letter>|current`

(0.9, an editing command.) Sets the angle of the entry being built; it needs a registered destination (`dr set-destination` starts with the way you were facing).

| Argument | Written to the entry as |
|---|---|
| `door-away` / `door-facing` | `door-away` / `door-facing`: worked out on arrival, relative to the nearest load door to the arrival point ([[Facing and compass]]) |
| `door-away:0x16072~Skyrim.esm` (or `door-facing:`...) | the same, for that door (`edid:<editor id>~<plugin>` also works) |
| a number | that heading in degrees, clockwise from north |
| `N`, `NE`, `E`, `SE`, `S`, `SW`, `W`, `NW` | the compass letter |
| `current` | your heading and tilt right now |

`dr set-facing` with nothing after it shows the current value. `dr print-dest` and `dr status` show it too.

### `dr set-prompt [<text>]`

**(editing)** (0.7b) Sets the text the door prompt (and the map tooltip) shows for the entry you are building. `dr write-patch` writes it as `prompt:<text>` at the end of the entry, loads the entry, and then sets the prompt back to automatic; `dr cancel` (ending the patch) does too. `dr status` and `dr print-dest` show it. Without text the prompt goes back to automatic: the name of the destination, as the game builds it for a vanilla door.

```
> dr set-prompt Down to the cellar
DR: Prompt for this entry: "Down to the cellar".
> dr set-prompt
DR: Prompt for this entry: automatic (the destination's name).
```

Text containing `|` is refused (`DR: The prompt can't contain '|'. Use 'dr set-prompt [<text>]'.`), as are control characters and more than 120 characters. A pair of double quotes around the whole text is dropped. `dr door-info` shows the prompt the player sees for a door that has an entry.

### `dr enable-editing` and `dr disable-editing`

`dr enable-editing` turns editing on right now, without changing `DoorRedirect.ini`. It stays on through `dr reload` until you run `dr disable-editing` or quit the game.

```
DR: Editing is on until you quit the game (DoorRedirect.ini is not changed).
```

`dr disable-editing` only works when the INI itself says `bEnableEditing = 0` (as read at game start or by the last `dr reload`): `DR: Editing is off.` If the INI says 1: `DR: Editing is on in DoorRedirect.ini (bEnableEditing = 1). Set it to 0 there and restart the game (or run 'dr reload') to turn it off.` Both commands always work, and `dr help` lists them only while editing is on.

### `dr status`

```
DR: Patch file: MyPatch
Door: 0x16072~Skyrim.esm
Destination: x:-125.10;y:-1101.70;z:68.00 in CELL 0x9712~Skyrim.esm
Who: all
Door capture armed: no
```

The last line is `add-door`, `conflict check` or `door-info` while waiting.

### `dr help`

Prints the commands, one per line. The editing commands are listed only while editing is on; with editing off there is one line saying how to turn it on.

## Editing switch

`[General] bEnableEditing` in `Data\SKSE\Plugins\DoorRedirect.ini`. A missing key means 0. It is read when the game starts and by `dr reload`, so you can change it and run `dr reload` without leaving the game.

- **Off (0)**: these answer with the "Editing is turned off" message: `patch`, `add-door`, `set-destination`, `write-patch` (and its aliases), `deregister-door`, `dereg-destination`, `toggle`, `entry-on`, `entry-off`, `open-file`, `tp-to-door`, `tp-to-dest`, and `cancel` when it would end a patch. A waiting door capture can always be canceled.
- **Always work**: `help`, `status`, `list-patches`, `list-entries`, `conflicts`, `door-info`, `tp-door-dest`, `whereami`, `navm-check`, `print-door`, `print-dest`, `reload`, `replan`.

Release packages ship it as 0, so players cannot change files by accident; switch it on when you want to make patches.

Since 0.7 you can also turn editing on for one game session with `dr enable-editing` (the INI is not changed) and off again with `dr disable-editing`. `dr check`, `dr enable-editing` and `dr disable-editing` always work.
