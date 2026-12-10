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

NPCs face the angle too. They ignore tilt.

See also [[Patch file format]] and [[Placement modes]].
