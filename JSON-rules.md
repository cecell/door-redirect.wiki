# JSON rules

JSON rules are the advanced format. Most people should use [[Patch file format]] instead. Use JSON when you need something patch files cannot do:

- only the player, or only NPCs (`who`),
- only if the door is at the position you expect (`doorPosition`),
- ignore a door that has been moved far away (`minZ`),
- a free-form condition like `(A || B) && !C` (`when`).

Where: `Skyrim Special Edition\Data\SKSE\Plugins\DoorRedirect\*.json`. Any file name ending in `.json` is read. JSON files are read **before** patch files. See [[Load order and precedence]].

JSON files may contain `//` and `/* */` comments.

## Example

```json
{
	"rules": [
		{
			"name": "Inn back door to the cellar",
			"door": "0x0001A2B3|Skyrim.esm",
			"when": "loaded(\"Open Cities Skyrim.esp\") && !loaded(\"Other.esp\")",
			"doorPosition": [23320.47, -44530.21, -8.25],
			"tolerance": 2,
			"minZ": -30000,
			"who": "all",
			"to": {
				"cell": "WhiterunBanneredMare",
				"position": [-125.1, -1101.7, 68.0],
				"angle": 90,
				"placement": "navmesh"
			}
		}
	]
}
```

Only `door` and `to` (with a destination and `position`) are required.

## Keys

| Key | Required | Meaning |
|---|---|---|
| `door` | yes | The door reference as `"<form ID>\|<plugin>"`, for example `"0x0001A2B3\|Skyrim.esm"`. The form ID is 1 to 8 hex digits, with or without `0x`. A load order byte at the front is ignored. Must be a load door. |
| `to.cell` | one of cell or world | An **interior** cell: `"<form ID>\|<plugin>"` or its editor ID. |
| `to.world` | one of cell or world | A worldspace for an **outdoor** destination: `"Tamriel"` or `"0x3C\|Skyrim.esm"`. The position picks the cell. |
| `to.position` | yes | `[x, y, z]`. |
| `to.angle` | no | Facing in degrees, as in [[Facing and compass]]. Default 0. Numbers only (no compass letters, no tilt in JSON). |
| `to.placement` | no | `navmesh` (default), `exact`, `ground` or `safe`. See [[Placement modes]]. |
| `name` | no | A label that shows up in the log. |
| `when` | no | A condition on the load order (below). Default: always. |
| `doorPosition` | no | Where the door is expected to be, `[x, y, z]`. If the door is somewhere else, the rule does nothing. |
| `tolerance` | no | How far from `doorPosition` the door may be, in units, on each axis. Default 2. |
| `minZ` | no | A door below this height is ignored. Default -30000. |
| `who` | no | `"all"` (default), `"player"` or `"npcs"`. |

Give `to.cell` **or** `to.world`, not both. In JSON, `to.cell` must be an interior; for an outdoor destination use `to.world` and a position.

A rule is also ignored while its door is deleted. Mistakes (unknown keys, wrong types, bad IDs) are logged with the file name and rule number, and the rule is skipped. Other rules in the file still work.

## Conditions (`when`)

| Part | Meaning |
|---|---|
| `loaded("Name.esp")` | The plugin is active in the load order. Any extension; names ignore case. |
| `crc("Name.esp") == 0x1A2B3C4D` | The plugin file in `Data` has this CRC. Use `!=` for "does not equal". A missing file never equals any CRC. |
| `true`, `false` | Always, never. |
| `!x` | Not. |
| `x && y` | Both. |
| `x \|\| y` | Either. `&&` binds tighter than `\|\|`. |
| `( ... )` | Grouping. |

Example:

```
(loaded("A.esp") || loaded("B.esp")) && !loaded("C.esp") && crc("A.esp") == 0x1A2B3C4D
```

Inside JSON, quotes in the condition must be written `\"`. What a CRC is: [[Troubleshooting and FAQ]].

## `doorPosition`, `tolerance`, `minZ`

Some mods move a door. A rule written for the original door should not change the moved one. `doorPosition` says "only apply this if the door is here". The check is per axis: each of x, y and z must be within `tolerance` units.

`minZ` is for mods that hide a door by dropping it far below the world (for example to height -30000).

## `who`

- `"all"`: the player and NPCs.
- `"player"`: only the player.
- `"npcs"`: only NPCs.

Patch files cannot do this; they apply to everyone.

## Another example: only for NPCs, outdoors

```json
{
	"rules": [
		{
			"name": "NPCs leaving the inn arrive on the road",
			"door": "0x00013419|Skyrim.esm",
			"who": "npcs",
			"to": { "world": "Tamriel", "position": [23000, -44000, 0], "placement": "safe" }
		}
	]
}
```
