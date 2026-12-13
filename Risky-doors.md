# Risky doors

Some load doors are more than a door. A quest may hold the door in an alias to lock or unlock it. A script on the door may run when you use it. A trigger box next to it may start a scene when you walk in. A story-manager node may start a quest because you entered the interior. If you redirect such a door, the thing that expected you to use the *vanilla* door never happens, or happens in the wrong place.

Since 0.10 DoorRedirect looks for these cases and tells you, so a quest that stops working is never a surprise. It cannot know whether a quest really cares how you reach a place, so every finding is a warning, never a block. The redirect is always made.

Where you see the findings:

- `dr door-info` prints a `Risks:` part.
- `dr add-door` adds a warning line when the door has a high or medium risk.
- `dr write-patch` writes the findings into the patch file as `; DR-RISK` comment lines above the entry.
- `dr check` sums them up per entry, and tells you when the comments in the file are out of date.
- `dr refresh-risks` writes the comments again from today's rules.

## How to read a comment

```
; DR-RISK high alias-forced: Skyrim.esm quest 0x00035D5F MQ201, alias "DungeonEscapeTrapDoor" is forced to this door
; DR-RISK medium package-target: Skyrim.esm package 0x000544FE MQ201PrisonerWaitByTrapDoor has this door as its location or target
; DR-RISK low state-gated: this door has a lock (locked, requires a key)
Door = 0x3650E~Skyrim.esm|0x2F45C~Skyrim.esm|...
```

A line is `; DR-RISK <severity> <rule>: <what and where>`. The text names the plugin first, then the kind of thing, its form ID (`0x` and 8 digits, without the load-order byte) and its editor ID when the game knows it. To find a form in xEdit or the CK, search for that form ID in that plugin.

| Severity | Meaning |
|---|---|
| high | A quest or script is tied to exactly this door. Redirecting it will very likely break something. Test the quest. |
| medium | Something near the door or around its destination watches for you. It may or may not care. |
| low | Information: the door is locked, owned, disabled. The lock stays on the redirected door. |

Everything in the file after `;` is a comment: the game, DoorRedirect and your mod manager ignore it. `dr list-entries` shows `(<n> risk comments)` after an entry. Switching an entry off with `dr toggle` leaves its comments alone.

## The rules

**1. `alias-forced` (high).** A quest alias is forced to this door (the quest's data says "this reference goes into this alias"), or holds it right now. The quest then locks, unlocks, enables or watches that exact door. Example: the Thalmor Embassy dungeon trap door `0x3650E~Skyrim.esm` in alias `DungeonEscapeTrapDoor` of quest MQ201. The text says the quest's stage if it has started, and `(quest completed ...)` and medium if it is finished.

**2. `door-script` (high, medium or low).** A Papyrus script is attached to the door or to its DOOR base object. High if the script has an activation event (OnActivate, OnOpen, OnClose, OnLockStateChanged): it runs when someone uses the door and expects the vanilla destination. Medium for any other event (OnLoad, OnCellLoad ...) or when the events can't be read. Low for scripts that only keep the lock state. Scripts that only keep followers out (`DefaultNoFollowDoorScript`, `*NoFollow*`, `defaultBlockActivation` ...) are not reported at all.

**3. `quest-property` (high).** A quest script has a property that holds this door. The script then opens, closes or uses it. Example: Gerdur's house, `0x13407~Skyrim.esm`, in quest MQ102B. Quests whose name starts with `BYOH` (Hearthfire houses) are low: they keep every house door in a property.

**4. `dest-watched-location` (medium).** The interior cell you would be sent away from (the vanilla destination), or its location, is watched: a story-manager "Change Location" node (and the quests under it), a quest's conditions, an alias's conditions, or a location alias forced to that location. Entering it is what starts or advances the quest. Example: Bleak Falls Barrow. Hold-wide locations (a location that is another location's parent, like a whole hold) are too broad and not reported.

**5. `trigger-near` (medium).** A trigger box with a script stands within 512 units of the door in its cell. It fires when the player arrives or passes. If the player is sent somewhere else it never fires. Example: a trigger that starts a scene by the front door. Bookshelf, Hearthfire house, music, FX and light triggers are left out. The distance is to the trigger's position, not to the edge of its box.

**6. `arrival-side` (medium).** The same things (rules 1, 2, 3, 5, 8) on the other side: the door you arrive at. The text starts with the rule that found it, for example `arrival-side: trigger-near: ...`.

**7. `jail-wait-marker` (medium).** A crime faction uses this door as its JAIL or WAIT marker. Arrests send the player through it. Example: the Winterhold jail.

**8. `linked-ref-user` (low or medium).** The door is linked to another reference, or another reference links to the door (enable markers, gates). Medium if that reference has a script or is a trigger.

**9. `package-target` (medium).** An AI package sends NPCs to or by exactly this door. Packages that only name the destination cell are not reported.

**10. `state-gated` (low).** The door is disabled, enabled by another reference, owned, or locked (with its key or level). Lock and ownership stay with the redirected door: a key door sends a player without the key to the new place.

**11. `origin-watched` (medium).** Like rule 4, but for the interior the door is in (the place you leave).

**12. `location-property` (medium).** Like rule 3, for a quest script property that holds the destination's cell or location, or the origin's.

One more line, `no-way-out` (high), is written when the new destination you registered is an interior with no load door out.

## When a cell isn't loaded

Rules 2, 5 and 8 read the references of the door's cell, so that cell must be loaded. Usually it is for the door you stand at, but not for the other side. For the vanilla, DLC and Creation Club doors the plugin carries a table of what the vanilla game has there, and the finding then ends with `(vanilla catalogue; the cell wasn't loaded)`. A modded door with an unloaded cell has no table entry, and `dr door-info` says so under `Risks note`. The quest rules (1, 3, 4, 7, 9, 11, 12) don't need any cell.

The destination (rules 4, 6, 12) is known only if the arrival door is in memory. If it isn't, `dr door-info` says so.

## What it cannot see

- Script rules read what Papyrus has attached. A quest script the game has not started yet may not be there (its forced aliases and conditions are read from the quest itself and don't have this limit).
- Only quest scripts are searched for properties; scripts on actors, activators or aliases are not.
- Papyrus code that finds a door by name or with `GetLinkedRef` is invisible.
- Dialogue and package conditions that name the destination are noise and not read.

## Keeping the comments up to date

Mods change what is around a vanilla door. `dr check` compares the comments in a file with what the rules find now (it leaves out the lines that depend on what is loaded: the destination rules and the vanilla-table lines) and says `risk comments are out of date: run 'dr refresh-risks <file>'`. `dr refresh-risks` rewrites the `; DR-RISK` lines above the entries (or one entry: `dr refresh-risks MyPatch --3--`); everything else in the file stays as it was. Entries whose door isn't in memory are skipped: go near the door and run it again.

How the checks work, with numbers: [[Console commands]]. If a warning looks wrong: [[Troubleshooting and FAQ]].
