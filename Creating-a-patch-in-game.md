# Creating a patch in game

You can build a patch file without typing any coordinates. You stand in the right places, and the plugin reads where you are.

Open the console with `~`. All commands start with `dr`. Run `dr help` at any time to see the list.

Making patches needs editing to be on: `bEnableEditing = 1` in `Data\SKSE\Plugins\DoorRedirect.ini` (release packages ship it as 0). With it off these commands answer `DR: Editing is turned off. Set bEnableEditing = 1 in Data\SKSE\Plugins\DoorRedirect.ini, then run 'dr reload'.` Change the file, then run `dr reload`; no restart is needed. See [[Console commands]].

## What you will do

1. Choose a patch file.
2. Register the **door**.
3. Register the **destination**.
4. Write the patch.

Nothing is saved to disk until step 4.

## 1. Choose a patch file

```
dr patch MyPatch
```

```
DR: Patch registration ready for patch-filename: "MyPatch". Next, run: 'dr add-door' or 'dr help' for more options.
```

This chooses `Data\DoorRedirect\MyPatch_DOOR.ini`. The file does not have to exist yet. `dr write-patch` saves to that file and adds `_DOOR.ini` itself, so give only the name. If you type `_DOOR` or `_DOOR.ini` (any case) at the end, it is removed for you. File names cannot contain characters Windows does not allow (like `/ \ : * ? " < > |`). If so:

```
DR: Invalid patch filename.
```

To use a file that already exists, list the files and pick one by number:

```
dr list-patches
```

```
DR: Run 'dr patch --<line-number>--' to use filename
DR: Run 'dr open-file --<line-number>--' to open it in your editor
1. 01_Whiterun        (2 entries)
2. MyPatch        (1 entry)
Page 1 of 1. 'dr list-patches next|prev|<page>'
```

```
dr patch --2--
```

The list shows 20 files per page. If there are no files yet:

```
DR: No patch files in Data\DoorRedirect. Run 'dr patch <name>' to start one.
```

## 2. Register the door

There are two ways. Both work only on **load doors** (doors with a loading screen).

### Way A: click the door

Open the console, click the door so its reference is selected, then:

```
dr add-door
```

```
DR: Door 0x16072~Skyrim.esm registered. Move to destination position and run 'dr set-destination' or 'dr help' for more options.
```

### Way B: walk through the door

Select nothing, then:

```
dr add-door
```

```
DR: Registration:: You can 1. Select a door and run 'dr add-door' again, or 2. close console and activate or walk through a door or run 'dr help' for more options.
```

Close the console and use the door (activate it, or walk through an automatic one). The door is **not** used. You get one normal loading screen and come back to the spot where you stood when you ran the command. Then you see:

```
DR: Door 0x16072~Skyrim.esm registered. Move to destination position and run 'dr set-destination' or 'dr help' for more options.
```

(also as an on-screen notification, shown a moment after the loading screen has closed). Changed your mind? `dr cancel`:

```
DR: Door registration canceled. Run 'dr add-door' to start registration or 'dr help' for more options.
```

While you are waiting, NPCs keep using doors normally.

### The risk warning (0.10)

When the door has a high or medium risk, the success text ends with a warning:

```
DR: Warning: this door has 4 risk(s) (1 high). Run 'dr door-info' for details. They will be written into the patch as comments.
```

`dr door-info` lists them. Nothing is blocked. See [[Risky doors]].

### Things you might see

A door is already registered:

```
DR: Door already registered. Run the command again to replace it, 'dr print-door' to see the registration, or 'dr tp-to-door' to visit it.
```

Run `dr add-door` again as your very next `dr` command to replace it. Use `dr print-door` to see which door is registered.

You selected something that is not a door:

```
DR: Selection not a door. Select a door (or nothing) then run again or 'dr help' for more options.
```

You selected a door that does not lead anywhere:

```
DR: Selection is a door that doesn't lead anywhere (not a load door). Select a load door (or nothing) then run again or 'dr help' for more options.
```

The door was created in game (no plugin file):

```
DR: The selected door has no plugin file (it was created in game), so it can't be registered.
```

The open patch file already has entries for this door:

```
DR: There are already 2 entries for this door. New entries will be appended to the patch file.
```

(or `There is already 1 entry for this door.`) This is only information. See [[Load order and precedence]].

To go back to the door later: `dr tp-to-door`.

## 3. Register the destination

Go to where the door should lead. Stand on the exact spot, facing the way you want to face (and looking up or down if you like). Then:

```
dr set-destination
```

`dr set-dest` does the same thing.

```
DR: Destination registered:
Position: x:-125.10;y:-1101.70;z:68.00
Heading: x:0.00;y:0.00;z:90.00
CELL-edid:WhiterunBanneredMare:0x9712~Skyrim.esm
Run 'dr write-patch' to save the entry or 'dr help' for more options.
```

Heading is your facing in degrees: x is the tilt (looking up or down), y is always 0.00 (actors have no roll) and z is the compass heading. For an outdoor spot, a line naming the worldspace (`WRLD-edid:Tamriel:0x3C~Skyrim.esm`) follows the cell line. If you have not registered a door yet you also see:

```
NOTE: No DOOR is registered yet! Travel to door and run 'dr add-door'
```

You can set the destination before the door. The cell name is empty (`CELL-edid::`) when the game has no editor ID for it. That is fine; install po3's Tweaks to see more editor IDs.

### The "too high" check

If you are floating more than 100 units above the ground:

```
DR: Current z-pos: 350.00 appears too high.
   1. Run command again to set destination to recommended safe z-pos of: 71.00 or
   2. run 'dr set-destination force' to force-set this position.
```

Run `dr set-destination` again straight away (stay where you are) to use the suggested height. If there is no ground below you at all:

```
DR: Current z-pos: 350.00 appears too high and there is no ground below. Move and run again, or run 'dr set-destination force' to force-set this position.
```

### The "not on navmesh" check

NPCs walk on navmesh. A spot with no navmesh can make NPCs get stuck:

```
DR: Current position not on a NAVM triangle. This causes NPC_ movement issues and possibly other unpredictable behavior. Move to a different pos and run 'dr navm-check' or run 'dr set-destination force' to force-set this position.
```

Move a step and try again. `dr navm-check` tells you without registering anything:

```
DR: Current position is on a NAVM triangle.
```

or

```
DR: Current position not on a NAVM triangle. Nearest NAVM triangle is 42.5 units away.
```

or, in a cell with no navmesh at all:

```
DR: Current position not on a NAVM triangle. This cell has no NAVM triangles loaded.
```

### Forcing a spot

`dr set-destination force` skips both checks. A forced destination is written with placement `exact` (the point is used as it is). Use it only when you know what you are doing. See [[Placement modes]].

### Other messages

```
DR: Unknown option 'xyz'. Use 'force' or nothing.
DR: This cell has no plugin file (it was created in game), so it can't be used as a destination.
DR: The player isn't in a loaded cell.
```

To check or visit it: `dr print-dest`, `dr tp-to-destination`.

### Is something already there?

When a door and a destination are both registered, DoorRedirect looks through **all** patch files for plain entries for the same door that go to the same cell or worldspace within 300 units. It prints:

```
DR: *An entry for this door already exists with a destination within 120 units of this one.* See line# 14
```

If the entry is in another file, its name follows: ` in 'OtherPatch'`. This is information only. Nothing is blocked.

## 4. Write the patch

```
dr write-patch my note about this entry
```

The note is optional. It is written as a `;` comment line above the entry. Since 0.10, if the door has risks (a quest that holds the door, a script, a trigger box ...), one `; DR-RISK ...` comment line per finding follows the note, directly above the entry, and the console says how many were written:

```
DR: 3 risk comment(s) (1 high) were written above the entry ('; DR-RISK ...'). 'dr list-entries' shows them as a count; 'dr refresh-risks' rewrites them.
```

They are only comments; the entry works the same. How to read them: [[Risky doors]]. If the door isn't in memory when you write (you walked away), no risk comments are written and you are told; go near the door and run `dr refresh-risks`.

```
DR: Patch for door 'Skyrim.esm':'0x16072' appended to patch file: 'MyPatch'
DR: This entry is now used for door 0x16072~Skyrim.esm: MyPatch_DOOR.ini line 4.
```

The redirect works **right away** for you. Walk through the door and see. NPCs that have already planned a route keep it until they plan again: select one and run `dr replan` (or `dr replan all`) to make them use your change now.

If an earlier entry for that door wins instead, you are told:

```
DR: NOTE: an earlier entry for this door is used instead: 01_Whiterun_DOOR.ini line 2.
```

See [[Load order and precedence]]. Other messages:

```
DR: No patch file chosen. Run 'dr patch <name>' first or 'dr help' for more options.
DR: No door has been registered. Register first and then run 'dr write-patch'. Run 'dr help' for more options.
DR: Could not write '<path>': <reason>
```

(`door`, `destination` or `door or destination` as needed.) After writing, the door and destination are cleared and **the patch stays chosen**, so you can add the next door straight away.

The file is replaced safely in one step, so a crash will not leave half a file.

## Switching an entry off later

`dr list-entries` numbers the entries of a file, and `dr toggle [<file>] --<N>--` switches one off (every line of it gets `;OFF ` in front) or on again. The numbers never change, and the note above the entry stays. Then `dr reload` and `dr replan all`. See [[Console commands]].

## Cancel

- Waiting for a door: `dr cancel` stops waiting.
- Otherwise, `dr cancel` asks you to run it again to end the whole patch:

```
DR: Running this command again will cancel patch creation.
```

Run it again as the very next `dr` command:

```
DR: Patch creation ended
```

- Nothing going on: `DR: Nothing to cancel.`

"Run again" only counts for the very next `dr` command. Any other command in between cancels the question.

## Loading a save, and quitting

- Your unfinished patch **survives loading a save**.
- It is **lost when you exit the game**. Only what you wrote with `dr write-patch` is kept.

A moment after the loading screen closes after a load, you get a reminder in the console and on screen:

```
DR: Patch 'MyPatch' is still open (door: 0x16072~Skyrim.esm, destination: set). Run 'dr status' to see it or 'dr cancel' to end it.
```

If the patch file has been deleted since you chose it, it adds: ` The patch file 'MyPatch_DOOR.ini' no longer exists; 'dr write-patch' will create it again.`

Run `dr status` any time to see where you are:

```
DR: Patch file: MyPatch
Door: 0x16072~Skyrim.esm
Destination: x:-125.10;y:-1101.70;z:68.00 in CELL 0x9712~Skyrim.esm
Door capture armed: no
```

## Tips

- Register **both** sides of a doorway if you want both directions. See [[Troubleshooting and FAQ]].
- Prefer a spot on the navmesh, a little away from walls.
- Facing: the plugin saves the direction you were facing as a number. To write a compass letter instead, edit the file. See [[Facing and compass]].
