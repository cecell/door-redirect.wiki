# Troubleshooting and FAQ

## The log file

DoorRedirect writes a log here:

```
Documents\My Games\Skyrim Special Edition\SKSE\DoorRedirect.log
```

Open it in any text editor. Every problem with a rule file is listed with the file name and the line (patch files) or rule number (JSON). Run `dr reload` in game, then read the end of the log to see the result of your latest change.

Include the log when you report a problem on the [Issues](https://github.com/cecell/door-redirect/issues) page.

### Turning on the detailed log

Edit `Data\SKSE\Plugins\DoorRedirect.ini`:

```ini
[General]
bTrace = 1
```

With `bTrace = 1` every use of a redirected door is logged: who used it, which entry matched, why it did or did not apply, and where they were placed. Set it back to `0` when you are done; the log gets long.

## Why was my entry skipped?

Skipped entries are written to the log with a reason. The common ones:

| Log says (roughly) | What it means |
|---|---|
| `condition is false, entry off` | Your `IS:`, `NOT:`, CRC or `when` condition was not true. This is normal for conditional entries. |
| `plugin not loaded` | A plugin named in the entry is not active. |
| `no reference with that editor ID in that plugin (reference editor IDs need po3's Tweaks)` | An `edid:` door was not found. Install po3's Tweaks, or use the `0x` form ID. |
| `destination cell ... not found` | The ID or editor ID is wrong, or its plugin is not loaded. |
| `destination cell ... not loaded yet ... the entry waits for it` | The entry names an exterior cell and DoorRedirect could not find it at the grid of the entry's position (the log line before it says `is not at grid (x, y)`), so it waits until the area has loaded; the door works normally until then. Check that the position lies inside that cell (cell grid = position / 4096, rounded down), or name the worldspace instead (what `dr write-patch` writes). When the cell is found the log says `found by the engine's cell loader` and the entry works from the first use. |
| `... is not a door reference` | The form ID is not a door. |
| `... is not a load door (no teleport)` | The door does not lead anywhere. Only doors with a loading screen can be redirected. |
| `already uses ... (the first valid entry wins); entry unused` | An earlier valid entry for the same door won. See [[Load order and precedence]]. |
| `too many conditions` | More than 10 conditions on one entry. |
| `expected ... field(s)`, `must be a number`, `placement must be ...` | A typing mistake. See [[Patch file format]]. |
| `unknown key`, `not valid JSON` | A JSON mistake. See [[JSON rules]]. |

A skipped entry does not stop the others. The next entry for the same door is tried.

At the end of loading the log has a summary: how many files and entries were read, how many doors are redirected, and how many entries were not used.

## `dr check` and its problems

`dr check [<file>]` (and the same check at game start and after `dr reload`, written to the log) looks at what the entries do to the doors of your load order. Lines beginning `DR: <file> line <n>:` are findings. Problems (they make the game notify you once after the first save loads: `DR: DoorRedirect found <n> problem(s) in patch files. Run 'dr check' in the console.`):

| Finding | What it means and what to do |
|---|---|
| `door <door> was the last way into <cell>: nothing leads there any more (player\|NPCs\|both). Its residents can't get home.` | The door's vanilla destination is an interior and no other load door still leads there for that audience. Add an entry that leads into that interior, for example a return door, or switch the entry off. A `who:player` entry doesn't cut NPCs off. |
| `destination <cell> has no door out.` | The interior you send actors into has no load door at all. The player can't leave except by console. |
| `names cell <cell> but its position is in cell <x,y>` | The entry names an exterior cell, but its x and y are in another cell. Fix the position, or name the worldspace instead. |
| `entry is not used: ...` | The plugin or door isn't there, the destination wasn't found ... (the same reason is in the log). |

Notes (listed, but they don't notify):

| Finding | What it means |
|---|---|
| `the way back from <cell> (door <door>) still comes out at <door>, which now leads to <place>. Consider an entry for <door> too.` | You redirected a door, but its counterpart inside still sends actors out to the old door's spot. Often fine; add an entry for the counterpart if you want a matching way back. See also "Return doors" below. |
| `destination cell ... hasn't loaded yet ...` | An entry for an exterior cell is waiting for its area to load. |
| `... couldn't be checked` | The named exterior cell isn't known yet, so its position couldn't be compared. |

The checks only see doors that are in memory: persistent references and doors in cells that are loaded. The last line of `dr check` says how many doors were seen. A way into an interior from a cell that isn't loaded isn't counted, and an interior that isn't loaded and has no known door isn't reported as having no door out. If a "last way" problem looks wrong, check with `dr door-info` and `dr conflicts` on the other doors. `dr check` is not blocked by `bEnableEditing`.

## Risk warnings and `; DR-RISK` comments (0.10)

See [[Risky doors]] for what every rule means.

- **"risk comments are out of date" in `dr check`.** The comments in the patch file differ from what the rules find now (a mod added a script or a quest alias, or the file was written before 0.10 and has none). Run `dr refresh-risks <file>` near the doors.
- **`dr refresh-risks` skipped an entry.** Its door isn't in memory (its cell isn't loaded). Go there and run it again.
- **A comment ends with `(vanilla catalogue; the cell wasn't loaded)`.** The cell the rule needs wasn't loaded, so the finding comes from the table built into the plugin for vanilla, DLC and Creation Club doors.
- **`Risks note: the arrival door isn't in memory`.** The destination isn't known, so the destination rules (4, 6, 12) were not run.
- **A warning for a quest that doesn't matter to me.** A finding only says that something is tied to the door or the place. Whether it matters depends on the quest. Delete the comment lines if you like; they are comments.
- **The first risk command pauses the game for a moment.** The quests, story manager, scripts, factions and packages are read once and kept; the time is in `DoorRedirect.log` (`Risk scans took ... ms`). `dr reload` makes them run again.

## "Editing is turned off"

```
DR: Editing is turned off. Set bEnableEditing = 1 in Data\SKSE\Plugins\DoorRedirect.ini, then run 'dr reload'.
```

Since 0.6 the commands that change things (patch, add-door, set-destination, write-patch, toggle, entry-on, entry-off, open-file, tp-to-door, tp-to-dest, deregister-door, dereg-destination) need `bEnableEditing = 1` in `DoorRedirect.ini`. A missing key counts as 0, and release packages ship it as 0. Set it to 1, save, and run `dr reload` in game (or, for this game session only, run `dr enable-editing`; `dr disable-editing` turns it off again). The reading commands (`dr door-info`, `dr whereami`, `dr list-entries`, `dr tp-door-dest`, `dr conflicts` and others) always work.

## An entry is off, but it is still listed

`dr toggle` switched it off by putting `;OFF ` in front of each of its lines. The rules see comments, so it does nothing; `dr list-entries` still shows it as OFF so numbers stay put. Switch it on with `dr toggle <file> --<N>--` (or `dr entry-on`), or delete the lines. Either way run `dr reload` and `dr replan all`.

## The door works normally (nothing changed)

1. Run `dr reload`. It prints how many doors are redirected.
2. Read the log for your entry's line.
3. Check the entry is not beaten by an earlier one ([[Load order and precedence]]). `dr conflicts` lists every patch file that has entries for the door.
4. For a JSON rule: is `doorPosition` right? The door may be somewhere else. Is `who` right?
5. Set `bTrace = 1` and use the door again. The log says why it did not apply.
6. On a game version other than 1.6.1170 and 1.7.104 the plugin does nothing: all doors stay vanilla, you get one notification after a save loads, and the log says so.

## The door only works one way

A redirect is **one way**. It changes where *this* door leads. The door on the other side is a different door and still leads where it always did.

To change both directions, register both doors. Example: you redirect the inn's front door to a new place. To come back to the inn, register the door at the new place and send it to the inn.

## The loading screen takes longer

The game preloads interiors that nearby doors lead to. A redirected destination is not preloaded, so its loading screen may take a little longer.

## The door prompt shows the old name

Since 0.7b the prompt under the crosshair, and the tooltip of a door marker on the map, show the redirect's name: the entry's `prompt:<text>`, else the name of the destination (an interior cell's name; for an exterior the place name). If you still see the old name:

- Run `dr door-info` on the door. Its `Prompt:` line says what the player should see, or why it is the game's own name: the entry is for `npcs` only, its exterior destination has not loaded yet (it works normally until it does), the door-state checks refuse the door, or the destination has no name.
- `bPromptHook = 0` in `DoorRedirect.ini` turns the hook off (read at game start). `DoorRedirect.log` has a `Hooks: door prompt and map tooltip` line saying `installed` or why not; if a call site did not match your game, none of the twelve is changed.
- Use `dr reload` after editing a patch by hand; a `prompt:` with a `|` in it is not a prompt: the `|` starts another field and the entry is rejected with a message in the log.
- A door in the map that you look at in a menu is built when the map opens; close and reopen the map.

## NPC travel times ignore my redirect

Since 0.7b the game's travel-time and route estimates (NPCs travelling while you are away, escorts, fast travel, the quest map) follow a redirected door for entries that are for `all` or `npcs`. With `bTrace = 1` the log shows `coarse search: door <D>: destination is <place> (rule ...)`, at most once per door per 10 s. If it never does: `dr door-info` has a `Coarse search:` line; the entry may be `who:player`, or the log's `Hooks: coarse door search` line says `off (bCoarseSearchHook=0)` or that a call site did not match (the 20 sites inside the game's door search are installed together or not at all). A `who:player` entry never changes these estimates.

## NPCs get stuck, or arrive in odd places

- Check the spot with `dr navm-check`. NPCs need navmesh. See [[Creating a patch in game]].
- Use `safe` placement. See [[Placement modes]].
- Since 0.3 route planning follows your rule (`bPlannerHook = 1`, the default), but only if there is navmesh at the destination. If there is none, the log says `planner: door ...: no navmesh at the destination` (once per door) and NPCs will not path through that door at all.
- An NPC going to a place **inside** the interior behind a redirected door: since 0.5 a backwards route through that interior's exit door is dropped when its partner is redirected elsewhere, but far-away NPCs do not yet route *into* it through your door. See "Return doors" below.
- A route planned before a change (before `dr reload`, or before you installed the plugin on an existing save) is kept until the NPC plans again. `dr reload` does not change it; `dr replan` (select the NPC) or `dr replan all` does.
- With `bTrace = 1` the log also shows where an NPC is 1 s and 3 s after a redirected door (its cell and cellState, position, process level, whether its 3D is loaded, whether it is disabled) next to where the rule sent it. Since 0.5 it also has `door use before:` / `door use after:` lines for each NPC use of a door with a rule (or whose linked door has one), and `ghost door:` lines when the vanilla partner door of a redirected door is animated within 5 s of such a use. They are diagnostics only.

## NPCs keep an old route

NPCs keep a route they already planned until they plan again. `dr reload` doesn't change it, while `dr replan` (or waiting) does. See [[Console commands]].

## An NPC came through the door with me, with no door use in the log

An NPC who is talking to you, or head-tracking you, when you go through a door comes along with you. They arrive at your destination (the redirected one), and the log shows no door use for them. Some comments start quests (for example Dawnguard's), so they need to finish.

## Return doors

A redirect is one way, and that includes route planning. When an NPC plans a trip to a goal inside an interior X, the game also searches backwards from X through X's own exit door D (the partner of the door L you redirected). D still leads to L, so before 0.5 the NPC could plan to enter X through L, arrive at your new destination instead, and plan again (a loop).

**Since 0.5** the planner ignores that backwards route when L is redirected (for NPCs, `who` `all` or `npcs`) to a place other than D's cell. The log (with `bTrace = 1`) says `planner (reverse): door D: entry door L is redirected to ...: route through it dropped`, at most once per door per 10 s. In that backwards search D's own rule is never applied, and a rule with `who: "player"` never counts. `bPlannerReverse = 0` in `DoorRedirect.ini` turns this off (read at game start).

What is left:

- Still give the partner door D a rule if NPCs should use it to leave X and arrive where you want, and so the forward planner knows where it leads (see [[Creating a patch in game]]).
- The route is dropped, not replaced: an NPC far away whose goal is inside X will not plan a way in through your redirected door (making it an entry into X is not done yet). If X has no other way in, the NPC idles or fails to path, which is the game's normal behaviour for an unreachable goal.

At game start the log still has one line for each redirected door whose vanilla partner has no rule: `door ... redirected; its vanilla partner ... still leads back to ...`.

## I arrive facing the wrong way

See [[Facing and compass]]. Indoors, a compass **letter** and a world **number** can differ.

## Where do my patch files go? (mod managers)

`dr write-patch` writes into `Data\DoorRedirect\` of the game. With a mod manager:

- **MO2:** the files are created in the **overwrite** folder. Move them into a mod of your own so they are easy to keep or share.
- **Vortex and others:** look in the game folder, under Data, then DoorRedirect.

To share a patch, share the `_DOOR.ini` file. See [[I want to]].

## What is a CRC?

A CRC (a "checksum") is a short code, like `1A2B3C4D`, worked out from the contents of a file. If two files have the same code, they are almost certainly the same. If one byte changes, the code changes. So a CRC tells you exactly which **version** of a plugin is installed. LOOT and xEdit show it for each plugin. Use a CRC condition (`IS-CRC`, `NOT-CRC`, or `crc(...)` in JSON) when a redirect is only right for one version of a mod. A missing file never matches any CRC.

## My unfinished patch disappeared

Unfinished patches (the patch name, door and destination you registered) live in memory. They survive loading a save but are **lost when you exit the game**. Only `dr write-patch` saves to disk. See [[Creating a patch in game]].

## What happens if I remove the plugin?

Every door goes back to normal. Redirected doors lead where the game normally sends them.

## Reporting a problem

DoorRedirect is in testing, and feedback helps. Open an issue on the [Issues](https://github.com/cecell/door-redirect/issues) page and include:

- what you did (the commands, or the patch file lines),
- what you expected and what happened,
- your game version,
- `DoorRedirect.log` (with `bTrace = 1` if the problem is about a door that does not apply).
