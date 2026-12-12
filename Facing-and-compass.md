# Facing and compass

You can choose which way the player faces after arriving through a redirected door. This is the **angle** field (and **tilt**) in a patch file. In a JSON rule, only `angle` as a number is available ([[JSON rules]]).

## Angle as a number

A number is a **world heading** in degrees, clockwise from north:

| Number | Direction |
|---|---|
| 0 | North |
| 90 | East |
| 180 | South |
| 270 | West |

This is the same number the Creation Kit shows as a reference's Z rotation, and the same number the console prints for `player.getangle z`. The default is 0.

```ini
Door = 0x16072~Skyrim.esm|23545|-44728|-74.3|0x9712~Skyrim.esm|90
```

When you create a patch in game, the plugin writes the direction you were facing as this number. You do not need to do any math.

## Angle as a compass letter

You can write a letter instead: `N`, `NE`, `E`, `SE`, `S`, `SW`, `W`, `NW`. Capital or small letters both work.

```ini
Door = 0x16072~Skyrim.esm|23545|-44728|-74.3|0x9712~Skyrim.esm|SW
```

A letter means **what the player's compass shows**. This matters indoors, because an interior cell can have its own idea of north.

## Angle as `door-away` or `door-facing` (0.9)

Instead of a heading you can say which way relative to a door, and DoorRedirect works the heading out when you arrive:

| Angle | The player faces |
|---|---|
| `door-away` | away from the door, as if they had just walked out of it |
| `door-facing` | the door |
| `door-away:<door>` or `door-facing:<door>` | the same, for the door you name |

```ini
; arrive looking away from the nearest door, as if you had just come out of it
Door = 0x16072~Skyrim.esm|23545|-44728|-74.3|0x9712~Skyrim.esm|door-away

; the same for a door you name (0x<hex>~<plugin> or edid:<editor id>~<plugin>), with a tilt of -5 and safe placement
Door = 0x16072~Skyrim.esm|23545|-44728|-74.3|0x9712~Skyrim.esm|door-away:0x1A2B3~MyMod.esp|-5|safe

; also for a Door-Navmesh entry
Door-Navmesh = 0x16072~Skyrim.esm|0x7A2B1~Skyrim.esm|12|winner:USSEP.esp|door-facing
```

How it works:

- **Which door.** The one you name; if you don't, the nearest load door to the arrival point, up to 1024 units away, in the cell you arrive in (outdoors also the world's persistent cell and the eight cells around it). If there is no such door the player faces 0 (north), one line goes to the log, and `dr check` notes the cases it can see in advance (a named door that isn't in memory, a destination interior that has no load door).
- **Which way.** A door's plane is perpendicular to the door reference's own rotation. Of the two directions perpendicular to the plane, `door-away` uses the one that points from the door to where you arrive, so it doesn't matter which way the door's model is turned. `door-facing` is the opposite direction. If you arrive exactly in the door's plane, the model's own front direction is used.
- **When.** At the end of the move, once the destination's cell is loaded, from where you then stand. For a `Door-Navmesh` entry that isn't resolved yet, once you have been moved onto the triangle.
- **NPCs.** They are *not* turned by `door-away` / `door-facing`: NPCs arrive before the destination's cell is loaded, so they keep heading 0 as for an entry without an angle.
- Patch files only. In a JSON rule `angle` stays a number.

To write one in game: `dr set-destination`, then `dr set-facing door-away` (or `door-facing`, or `door-away:<door>`), then `dr write-patch`. See [[Console commands]].

## Why numbers and letters can differ indoors

Every interior cell has a north marker. The compass follows that marker, and the world heading number does not.

Example: the Bannered Mare in Whiterun has its north marker turned 270 degrees. So world heading `90` (east) shows on the compass as **south** there.

| You write | You face (world heading) | The compass shows |
|---|---|---|
| `90` | 90 | S |
| `S` | 90 | S |
| `E` | 0 | E |

So:

- Use **numbers** when you copied the angle from the Creation Kit or `player.getangle z`.
- Use **letters** when you want "face the way the compass says south".

Outdoors the compass follows the worldspace's own north setting, which is normally straight north.

## Tilt

Tilt is looking up or down, in degrees, the way `player.getangle x` prints it. A negative number looks up. The default is 0 (level). Only the player uses tilt.

```ini
Door = 0x16072~Skyrim.esm|23545|-44728|-74.3|0x9712~Skyrim.esm|90|-10
```

`dr set-destination` records the way you were looking, including tilt.

## Setting only one of them

Fields can be left empty to keep the default. Level view, facing east:

```ini
Door = 0x16072~Skyrim.esm|23545|-44728|-74.3|0x9712~Skyrim.esm|E
```

Default facing, looking slightly up, with `safe` placement:

```ini
Door = 0x16072~Skyrim.esm|23545|-44728|-74.3|0x9712~Skyrim.esm||-10|safe
```

## NPCs

NPCs face a number or compass-letter angle too. They ignore tilt. They are not turned by `door-away` / `door-facing`.

See also [[Patch file format]] and [[Placement modes]].
