# I want to...

A task index. Each item gives the short answer and a link to the detail. Commands are typed in the game console (`~`). Patch files live in `Skyrim Special Edition\Data\DoorRedirect\`.

## Send a door somewhere else

Editing commands must be on: `bEnableEditing = 1` in `Data\SKSE\Plugins\DoorRedirect.ini`, then `dr reload` ([[Console commands]]).

In game:

```
dr patch MyPatch
dr add-door
dr set-destination
dr write-patch
```

Details: [[Creating a patch in game]]

By hand, one line in `MyPatch_DOOR.ini`:

```ini
Door = 0x16072~Skyrim.esm|23545.00|-44728.00|-74.30|0x9712~Skyrim.esm|90.00|-5.00|navmesh
```

Details: [[Patch file format]]

## Write a patch by hand from a navmesh triangle

You don't need coordinates or a cell. Stand where you want to arrive and run `dr navm-check`; it prints the navmesh, the triangle and the plugin that won that navmesh:

```
DR: Current position is on a NAVM triangle.
DR: navmesh 0x7A2B1~Skyrim.esm triangle 12 (winner: USSEP.esp)
DR: Door-Navmesh fields (door|navmesh|triangle|winner): <door>|0x7A2B1~Skyrim.esm|12|winner:USSEP.esp
```

Then write the door and those fields into `MyPatch_DOOR.ini` and run `dr reload`:

```ini
Door-Navmesh = 0x16072~Skyrim.esm|0x7A2B1~Skyrim.esm|12|winner:USSEP.esp
```

The `winner:` is required: it makes sure the triangle number still means the same triangle if another mod changes that navmesh. Details: [[Patch file format]]

## Make a door go somewhere only if another mod isn't installed

Put conditions in front of the entry. Here: only when `Foo.esp` is not loaded.

```ini
Door-Conditional = {
    NOT:Foo.esp|
    0x16072~Skyrim.esm|23545|-44728|-74.3|0x9712~Skyrim.esm|90
}
```

Use `IS:Name.esp` for "only if it is installed". Put it **above** any plain entry for the same door. Details: [[Patch file format]], [[Load order and precedence]]

## Make a door go somewhere only for one version of a mod

Use a CRC condition (a fingerprint of the plugin file). `IS-CRC:1A2B3C4D~Bar.esp|` or `NOT-CRC:1A2B3C4D~Bar.esp|`. See [[Troubleshooting and FAQ]] for what a CRC is.

## Find out which patch files change a door

Select the door in the console and run:

```
dr conflicts
```

With nothing selected, run it, close the console and walk through the door. You are brought back to where you stood. Or name the door: `dr conflicts 0x16072~Skyrim.esm`

Output:

```
DR: Patch files with entries for door 0x16072~Skyrim.esm:
2 - MyPatch
1 - OtherPatch
```

## Make NPCs use my changes right away

NPCs keep a route they have already planned until they plan again, and `dr reload` does not change it. Select an NPC in the console and run:

```
dr replan
```

or make every loaded NPC plan again:

```
dr replan all
```

See [[Console commands]].

## See what the entries in a patch file are

```
dr list-patches
dr list-entries --2--
```

Each entry is numbered and marked ON or OFF. See [[Console commands]].

## Switch one entry off (or on) without deleting it

```
dr list-entries MyPatch
dr toggle MyPatch --5--
dr reload
dr replan all
```

`dr toggle --5--` alone uses the open patch (`dr patch`), or the file the last `dr list-entries` showed. An entry that is off stays in the file as `;OFF` lines and keeps its number. See [[Console commands]].

## See everything about a door (where it leads, navmesh, door portals, our entry)

Select the door in the console and run `dr door-info`, or `dr door-info 0x16072~Skyrim.esm`, or run it with nothing selected and walk through a door. See [[Console commands]].

## Walk to where a door puts me, and check it is safe

```
dr tp-door-dest
```

Uses the selected door, or the last load door you went through. If the arrival point is not on the navmesh or has no room, you are sent back unless you add `force`. See [[Console commands]].

## Know where I am (cell, position, navmesh, date)

```
dr whereami
```

## Edit a patch file by hand

Open `Data\DoorRedirect\<name>_DOOR.ini` in any text editor, change it, save. Then in game run `dr reload`. Details: [[Patch file format]]

## Open a patch file from the game

```
dr list-patches
dr open-file --3--
```

or `dr open-file MyPatch`. It opens in your default editor. See [[Console commands]].

## Undo or remove a redirect

- Delete the entry (and its `;` note line) from the patch file, or delete the whole `_DOOR.ini` file, then run `dr reload`.
- Or put a **conditional or earlier** entry for the same door in a file that loads first. See [[Load order and precedence]].
- To remove everything: uninstall the plugin. Doors go back to normal.

## Check a spot is safe for NPCs

Stand on the spot and run:

```
dr navm-check
```

NPCs need navmesh (the invisible map the game uses for walking). `dr set-destination` does this check for you and tells you if the spot is bad. See [[Creating a patch in game]].

## Go back to the door I'm registering

```
dr tp-to-door
```

Takes you to where you stood when you ran `dr add-door`. `dr tp-to-destination` goes to the destination you set.

## Stop halfway or cancel

- Waiting for a door to be used: `dr cancel`
- Cancel the whole patch (door, destination, patch name): `dr cancel`, then `dr cancel` again.
- Only forget the door: `dr deregister-door` twice. Only the destination: `dr dereg-destination` twice.

Nothing is written to disk until you run `dr write-patch`.

## Face a direction when arriving

In a patch file, the 6th field is the angle. A number in degrees, or a compass letter:

```ini
Door = 0x16072~Skyrim.esm|23545|-44728|-74.3|0x9712~Skyrim.esm|SW
```

In game, just face the right way when you run `dr set-destination`. Details: [[Facing and compass]]

## Look up or down when arriving

The 7th field is tilt, like `player.getangle x`. Only the player uses it. See [[Facing and compass]].

## Make an entry only for NPCs (or only for the player)

Since 0.7 a patch entry can say who it is for. In game, run `dr set-who npcs` (or `player`) before `dr write-patch`; the entry gets `|who:npcs` at the end. By hand, add the named field after the other fields:

```ini
Door = 0x16072~Skyrim.esm|23545|-44728|-74.3|0x9712~Skyrim.esm|||who:npcs
```

Without it the entry is for everyone. See "Named fields" in [[Patch file format]]. A JSON rule has `"who": "player"` or `"who": "npcs"` too ([[JSON rules]]).

## Change the text of the door prompt

Since 0.7b, in game run `dr set-prompt Down to the cellar` before `dr write-patch`; the entry gets `|prompt:Down to the cellar` at the end. `dr set-prompt` with no text goes back to the automatic name (the destination's name). By hand, add the named field last: `Door = 0x16072~Skyrim.esm|23545|-44728|-74.3|0x9712~Skyrim.esm|||prompt:Down to the cellar`. The text cannot contain `|`. See [[Console commands]] (`dr set-prompt`).

## Check a patch for problems

Run `dr check` (all active entries) or `dr check MyPatch` (one file). It reports a door that was the last way into an interior (its residents can't get home), a destination with no door out, an exterior cell named by an entry whose position is somewhere else, and entries that aren't used. It also runs at game start and after `dr reload`. What each message means: [[Troubleshooting and FAQ]].

## Make sure nobody arrives inside a wall

Use placement `safe`:

```ini
Door = 0x16072~Skyrim.esm|23545|-44728|20|0x9712~Skyrim.esm|0|0|safe
```

See [[Placement modes]].

## Use a door only when it is where I expect

In a JSON rule, `doorPosition` and `tolerance` make the rule apply only if the door is at that spot. See [[JSON rules]].

## Choose which of two entries wins

The first valid entry for a door wins. Control the order by file name (`01_`, `02_`...) and by line order. See [[Load order and precedence]].

## See why an entry was skipped

Open `Documents\My Games\Skyrim Special Edition\SKSE\DoorRedirect.log`. Every skipped entry is listed with its file, line and reason. Run `dr reload` and read the log again. See [[Troubleshooting and FAQ]].

## See every use of a redirected door

In `Data\SKSE\Plugins\DoorRedirect.ini` set `bTrace = 1`. See [[Troubleshooting and FAQ]].

## Make the door work both ways

A redirect is one way. Register the other door too. See [[Troubleshooting and FAQ]].

## Continue a patch after loading a save

Your patch session survives loading a save. A reminder appears a moment after the loading screen. Run `dr status` to see where you were. See [[Creating a patch in game]].

## Share my patch with others

Share the `_DOOR.ini` file from `Data\DoorRedirect\`. Others put it in the same folder. Use conditions (`IS:`) so it only applies when the right mods are installed, and give it a name that sorts where you want ([[Load order and precedence]]). Add `;` comment lines to say what each entry does.

## Redirect a door or cell made in game

Not possible. The door and the destination cell must come from a plugin file. DoorRedirect tells you when it can't register one.

## Check whether a mod will break my patches

Download the mod's plugin into `Data` (it doesn't have to be enabled), then in the console:

```
dr list-plugins MyMod
dr scan-plugin --1--
dr open-report
```

The report says, entry by entry, what the plugin would do to your doors and cells, and rates the load doors the plugin adds. Details: [[Scanning plugins]]

## Check a whole Data folder

`dr scan-plugins` (or `dr scan-plugins unloaded` for the plugins that are not in your load order). It runs in the background; `dr cancel-scan` stops it, `dr open-report` opens the result, worst plugin first. Details: [[Scanning plugins]]

