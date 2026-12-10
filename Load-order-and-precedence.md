# Load order and precedence

Several files can name the same door. DoorRedirect needs one answer, so it follows simple rules.

## The rule in one sentence

**For each door, the first valid entry wins.**

"First" means: the first file in load order, then the first line in that file.

## Which files are read, in which order

1. The JSON rule files: `Data\SKSE\Plugins\DoorRedirect\*.json` (see [[JSON rules]]).
2. Then the patch files: `Data\DoorRedirect\*_DOOR.ini` (see [[Patch file format]]).

So a JSON rule always beats a patch file entry for the same door, as long as the JSON rule is valid.

Within each group, files are read in **name order**, described next. Inside a file, entries are read from top to bottom.

## How file names are sorted

Names are compared **character by character**, ignoring upper and lower case. The underscore `_` comes before everything else (before digits and letters). Numbers are **not** compared as numbers. This is the same order used by `dr list-patches`.

Example order:

```
_
1
11
2
44
5
A
```

Why does `11` come before `2`? DoorRedirect compares the first characters first: `1` against `2`. The `1` is smaller, so `11` is placed first, without looking at the second character. In the same way `10` comes before `9`.

### Naming files to control the order

Use leading zeros so the numbers have the same length:

```
01_Base_DOOR.ini
02_MyTweaks_DOOR.ini
10_BigOverhaul_DOOR.ini
```

Use a leading `_` to load before everything else:

```
_Fixes_DOOR.ini
01_Base_DOOR.ini
```

Rule of thumb: the file you want to **win** gets the name that sorts **first**.

## What makes an entry valid

An entry is **valid** when all of these hold:

- Its conditions are true (the `IS:` / `NOT:` / CRC conditions, or `when` in JSON).
- Every plugin it names is loaded.
- The door reference is found and is a load door (a door with a loading screen).
- The destination cell (or worldspace) is found.
- The entry has no typing mistakes (parse errors).

An entry that is not valid is **skipped and logged** with the reason, and the next entry for the same door is tried. That lets you stack alternatives. See [[Troubleshooting and FAQ]] for the log.

A valid entry that loses to an earlier one is logged too ("the first valid entry wins; entry unused"). When you add an entry with `dr write-patch`, the game tells you if an earlier entry is used instead.

## Put conditional entries above plain ones

A plain `Door` entry is always valid (if its door and cell exist). If it is first, nothing after it is ever used. So list the special cases first and the fallback last:

```ini
; Open Cities installed: use the new door spot
Door-Conditional = {
    IS:Open Cities Skyrim.esp|
    0x16072~Skyrim.esm|100|200|300|0x9712~Skyrim.esm
}

; everyone else
Door = 0x16072~Skyrim.esm|23545|-44728|-74.3|0x9712~Skyrim.esm
```

If you swapped the two, the plain entry would always win.

## Finding conflicts

`dr check-conflicts` lists every patch file that has entries for a door. When you register a door and a destination in game, DoorRedirect also warns when another entry for the same door goes to nearly the same place (within 300 units). Both are information only. Nothing is blocked. See [[Console commands]].
