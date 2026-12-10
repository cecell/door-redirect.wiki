# Console commands

Open the console with `~` and type `dr <command>`. Command names ignore upper and lower case. `dr` on its own, or `dr help`, shows the list.

Everything you set is kept **in memory only**. It survives loading a save, but is lost when you exit the game. Only `dr write-patch` writes to disk. The walk-through is on [[Creating a patch in game]].

"Run again" means: type the same command as the **very next** `dr` command. Any other `dr` command in between cancels the question.

## Summary

| Command | Aliases | What it does |
|---|---|---|
| `dr patch <name>` or `dr patch --<n>--` | | Choose (or start) the patch file `<name>_DOOR.ini`. |
| `dr list-patches [<page>\|next\|prev]` | | List the patch files, 20 per page, with the number of entries in each. |
| `dr add-door` | | Register the selected load door, or the next load door you use. |
| `dr print-door` | | Show the registered door. |
| `dr deregister-door` | `dereg-door` | Forget the door (run twice). |
| `dr tp-to-door` | | Go back to where you stood at `dr add-door`. |
| `dr set-destination [force]` | `set-dest` | Register where you stand as the destination. |
| `dr navm-check` | | Is this spot on navmesh? |
| `dr print-dest` | | Show the registered destination. |
| `dr dereg-destination` | `dereg-dest` | Forget the destination (run twice). |
| `dr tp-to-destination` | `tp-to-dest` | Go to the registered destination. |
| `dr conflicts [<door>]` | `conflict`, `check-conflict`, `check-conflicts`, `conflict-check`, `conflict-checks` | List patch files that have entries for a door. |
| `dr open-file <name>` or `--<n>--` | | Open a patch file in your default editor. |
| `dr write-patch [note]` | `patch-write`, `write` | Write the entry to `Data\DoorRedirect\<name>_DOOR.ini`. |
| `dr cancel` | | Stop waiting for a door, or (run twice) end the patch. |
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

## Destinations

### `dr set-destination [force]`

Registers where you stand: cell, position, facing and tilt. It refuses a spot more than 100 units above the ground, or a spot off the navmesh, unless you add `force`. A forced destination is written with placement `exact`. Full messages: [[Creating a patch in game]].

### `dr navm-check`

Tells you whether your spot is on a navmesh triangle, and if not how far the nearest one is. Changes nothing.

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

Re-reads every rule file (JSON and patch files). Use it after you edit a file by hand.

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

### `dr status`

```
DR: Patch file: MyPatch
Door: 0x16072~Skyrim.esm
Destination: x:-125.10;y:-1101.70;z:68.00 in CELL 0x9712~Skyrim.esm
Door capture armed: no
```

The last line is `add-door` or `conflict check` while waiting.

### `dr help`

Prints every command, one per line.
