# Patch file format

A patch file is a plain text file that lists door redirects. The in-game commands write them for you ([[Creating a patch in game]]), and you can edit them by hand.

- Folder: `Skyrim Special Edition\Data\DoorRedirect\`
- Name: `<anything>_DOOR.ini`, for example `01_Whiterun_DOOR.ini`
- Encoding: plain text (UTF-8 or ASCII). Use any text editor.
- Read when the game's data has loaded, and again on `dr reload` or `dr write-patch`.

Order of files and which entry wins: [[Load order and precedence]].

## A first example

```ini
; Whiterun: the back door of the Bannered Mare leads to the cellar
Door = 0x16072~Skyrim.esm|23545.00|-44728.00|-74.30|0x9712~Skyrim.esm|90.00|-5.00|navmesh
```

## The `Door` line

```
Door = <door>|<x>|<y>|<z>|<destination cell>[|<angle>[|<tilt>[|<placement>]]][|who:<all|player|npcs>][|prompt:<text>]
```

The first five fields are needed. The next three are optional and positional. Named fields (`who:`, `prompt:`) come last and are optional; see "Named fields" below.

| Field | Meaning |
|---|---|
| `door` | The door to redirect. It must be a load door. See "Naming things" below. |
| `x`, `y`, `z` | Where to arrive. Plain numbers, like `23545.00` or `-74.3`. |
| `destination cell` | An interior cell or a worldspace, named the same way as the door (`0x3C~Skyrim.esm`, `edid:Tamriel~Skyrim.esm`). An interior cell sends the actor into that interior. A worldspace sends the actor outside, to the cell at your position. An exterior cell is accepted too (it means its worldspace). The game creates an exterior cell only when its area loads, so DoorRedirect asks the game for it when the rules are read (at start and on `dr reload`), at the grid of the entry's position: the cell must be at that position, in a worldspace defined by the cell's plugin or its masters. If it is found, the entry works from the first use. If not (the position is outside that cell, or no such cell), the entry waits for the area to load and the door works normally until then. Writing the worldspace is still the simplest, and the game writes it for you (`dr write-patch`). |
| `angle` | Facing. A number in degrees, a compass letter, or (0.9) `door-away` / `door-facing`, optionally with a door (`door-away:0x16072~Skyrim.esm`). Default 0. See [[Facing and compass]]. |
| `tilt` | Looking up or down, in degrees. Default 0 (level). Player only. See [[Facing and compass]]. |
| `placement` | `navmesh` (default), `exact`, `ground` or `safe`. See [[Placement modes]]. |

Spaces around `=`, around each `|` and around each field are ignored. `Door` can be written in any case.

### Leaving optional fields empty

Optional fields can be empty to keep their default. This sets only the placement:

```ini
Door = 0x16072~Skyrim.esm|23545|-44728|-74.3|0x9712~Skyrim.esm|||exact
```

### Named fields (0.7)

After the positional fields, an entry can carry fields written as `<key>:<value>`. They can come in any order, the key ignores case, and the value is trimmed. Leave the positional fields you don't need empty before them:

```ini
; only NPCs use this redirect
Door = 0x16072~Skyrim.esm|23545|-44728|-74.3|0x9712~Skyrim.esm|||who:npcs
```

| Field | Meaning |
|---|---|
| `who:all`, `who:player`, `who:npcs` | Who the entry applies to. Default `all`. Same meaning as `"who"` in a JSON rule. A `who:player` entry never changes NPC routes. |
| `prompt:<text>` | (0.7b) The text the door prompt (and the map tooltip) shows for this door instead of the destination's name. The text may contain `:`, `%` and `;`, but not `\|`; spaces at both ends are dropped. An empty `prompt:` means automatic (the destination's name). Example: `Door = 0x16072~Skyrim.esm\|23545\|-44728\|-74.3\|0x9712~Skyrim.esm\|\|\|prompt:Down to the cellar`. Patch files only: a JSON rule has no prompt. |

A field counts as named when it comes after the fifth field and starts with a known key and a colon. An unknown key (`foo:bar`), a bad value (`who:everyone`), the same key twice, or a positional field after a named one makes the entry fail: it is skipped and logged. The game writes `who:` only when it is not `all` (see `dr set-who` in [[Console commands]]) and `prompt:` only when one was set (see `dr set-prompt`); `prompt:` is written last.

### Naming things

A door or cell is written one of two ways:

- `0x<hex>~<plugin file>`: the form ID **as it is in the plugin that defines it**, without the load order number. Example: `0x16072~Skyrim.esm`. For a light (ESL) plugin use its short ID (`0x000` to `0xFFF`).
- `edid:<editor id>~<plugin file>`: the editor ID. Example: `edid:WhiterunBanneredMare~Skyrim.esm`.

The plugin name must end in `.esp`, `.esm` or `.esl`. The plugin must be the one that defines the form.

Editor IDs of **cells** work in the game as they are. Editor IDs of **door references** only exist in the running game if you have po3's Tweaks installed. Without it, use `0x` form IDs for doors. You can look up IDs in xEdit or the Creation Kit, or let `dr add-door` and `dr set-destination` write them for you.

### What the game writes

The game writes all eight positional fields, with two decimals, and `|who:npcs` or `|who:player` at the end when the entry is not for everyone:

```ini
; my note
Door = 0x16072~Skyrim.esm|23545.00|-44728.00|-74.30|0x9712~Skyrim.esm|90.00|-5.00|navmesh
```

## Comments and blank lines

A line whose first non-blank character is `;` is a comment. Blank lines are ignored. Put a comment on its **own line**; a `;` after the fields on the same line is not a comment and will cause an error.

```ini
; this is fine
Door = 0x16072~Skyrim.esm|23545|-44728|-74.3|0x9712~Skyrim.esm   ; NOT fine
```

## Braces and multiple lines

An entry can be wrapped in `{ ... }` and spread over several lines. A new line is fine after a `|`. Comment lines inside the braces are skipped.

```ini
Door = {
    0x16072~Skyrim.esm|23545.00|-44728.00|-74.30|
    0x9712~Skyrim.esm|
    90.00|-5.00|navmesh
}
```

Only a `;` comment may follow the closing `}` on the same line.

## `Door-Conditional`: only if the load order matches

Put conditions in front of the entry. Each condition ends with `|`. **All** conditions must be true. At most **10** conditions per entry; more makes the entry an error and it is skipped.

```ini
; only with Open Cities Skyrim, and not with Foo.esp, and not this version of Bar.esp
Door-Conditional = {
    IS:Open Cities Skyrim.esp|
    NOT:Foo.esp|
    NOT-CRC:1A2B3C4D~Bar.esp|
    0x1A2B3~Skyrim.esm|100|200|300|edid:WhiterunBanneredMare~Skyrim.esm|SW
}
```

| Condition | True when |
|---|---|
| `IS:<plugin>` | The plugin is loaded. |
| `NOT:<plugin>` | The plugin is not loaded. |
| `IS-CRC:<crc>~<plugin>` | The plugin is loaded and its file's CRC is `<crc>` (up to 8 hex digits, `0x` optional). |
| `NOT-CRC:<crc>~<plugin>` | The opposite. Also true when the plugin is not loaded. |

The first field that is not a condition starts the normal entry. Plugin names ignore case. `Door = { ... }` with conditions inside also works.

What a CRC is: [[Troubleshooting and FAQ]].

Important: put `Door-Conditional` entries **above** a plain `Door` entry for the same door, or the plain one wins every time. See [[Load order and precedence]].

## `Door-Navmesh`: a destination from a navmesh triangle (0.8)

When writing by hand, a navmesh triangle is easier than x, y, z and a cell: you only need the navmesh and the triangle number, and DoorRedirect works out the cell and the point.

```
Door-Navmesh = <door>|<navmesh>|<triangle>|winner:<plugin>[|<angle>[|<tilt>[|<placement>]]][|who:<all|player|npcs>][|prompt:<text>]
```

```ini
; the back door of the Bannered Mare: arrive on triangle 12 of that navmesh, as USSEP.esp has it
Door-Navmesh = 0x16072~Skyrim.esm|0x7A2B1~Skyrim.esm|12|winner:USSEP.esp

; the same, facing south-east, looking slightly down, only for the player
Door-Navmesh = 0x16072~Skyrim.esm|0x7A2B1~Skyrim.esm|12|winner:USSEP.esp|SE|-5|safe|who:player

; braces and several lines work as for Door
Door-Navmesh = {
    0x16072~Skyrim.esm|
    0x7A2B1~Skyrim.esm|12|winner:USSEP.esp|
    SE
}
```

| Field | Meaning |
|---|---|
| `door` | As for `Door`. |
| `navmesh` | The navmesh record (NAVM): `0x<hex>~<plugin>`, the form ID relative to the plugin that adds the navmesh. `edid:<editor id>~<plugin>` parses, but navmeshes have no editor IDs in the game's data and one is only known while the navmesh is loaded, so use the form ID. `dr navm-check` prints it. |
| `triangle` | The triangle's number in that navmesh (0 to 65534), as `dr navm-check` prints it. |
| `winner:<plugin>` | **Required**, always the fourth field. The plugin whose version of the navmesh the triangle number belongs to. |
| `angle`, `tilt`, `placement`, `who:`, `prompt:` | Exactly as for `Door`. The placement default is `navmesh`. |

Why `winner:`? Another mod that changes the same navmesh can add, remove and renumber its triangles, and then your triangle number points somewhere else. DoorRedirect uses the entry only when the version of the navmesh that is **in effect in this load order** comes from the plugin you named. If another plugin overrides it, the entry is not used (the log says `navmesh 0x7A2B1~Skyrim.esm is overridden by X.esp (winner must be USSEP.esp); its triangles may be renumbered`, and `dr check` lists it as a problem), and the door's next entry is tried.

What it does:

- The destination is the navmesh's own cell (an interior) or its worldspace (an exterior). The game's navigation data tells DoorRedirect which, from the start.
- The arrival point is the **centroid** of the triangle: the average of its three corners, height included. Then the placement applies as usual.
- **(0.9) The triangle is read from the plugin file at start.** When the game's data has loaded (and on `dr reload`), a worker thread opens each `winner:` plugin once, reads the navmesh's record and works out the centroid. It takes a fraction of a second (about 0.13 s to open `Skyrim.esm`, a few milliseconds per navmesh; the log has the times) and the game doesn't wait. The record must be in the `winner:` plugin (as its own or an override); if it isn't there, or is deleted there, or the triangle doesn't exist or is deleted, the entry is invalid and says why.
- The file can't say which plugin wins in this load order, so when the navmesh's cell has loaded the game's own navmesh is checked as well: its last source file must be the `winner:` plugin, else the entry is turned off for the session. (Nothing is checked about NPCs or the player before that: the entry works from the first use.)
- If the file can't be read (or its answer hasn't come yet), the entry is *pending* as in 0.8: the game has a navmesh's triangles in memory only once its cell has loaded. NPCs use the door normally; the player is sent to the navmesh's cell (near the navmesh's approximate location) and is moved onto the triangle once that cell has loaded, a moment after arriving. The winner and the triangle are checked at that moment, once, and the result is kept for the rest of the game.
- If you stand in the navmesh's cell when you run `dr reload`, it is resolved at once, and `dr door-info` shows the point.
- A failed check (wrong winner, no record in the winner, no such triangle, a deleted triangle) turns the entry off for the session; `dr reload` tries again.

Not supported yet: conditions. `Door-Navmesh` entries can't be written as `Door-Conditional`, and a condition in front of one is an error. If you need one, use a plain `Door` entry with a position inside a `Door-Conditional`.

The entry takes part in precedence like any other: in file order, the first valid entry for a door wins ([[Load order and precedence]]). `dr list-entries`, `dr toggle` and `dr door-info` know it.

## Common mistakes

| Mistake | What happens |
|---|---|
| Wrong number of fields (fewer than 5, or more than 8 positional fields after the conditions) | Entry skipped. The log says how many fields it found. |
| An unknown named field (`foo:bar`) or a bad `who:` value | Entry skipped: `unknown named field` or `who must be all, player or npcs`. |
| A positional field after a named one (`...|who:npcs|N`) | Entry skipped: named fields must be last. |
| `0x16072` without `~Skyrim.esm` | Entry skipped: door must be `0x<hex>~<plugin>`. |
| Using `|` where `~` belongs, or `~` where `|` belongs | Entry skipped. |
| Form ID with the load order number, like `0x01016072~...` | The first two digits are ignored. Prefer the plain ID. |
| A comment at the end of an entry line | Entry skipped (bad number or placement). |
| Missing closing `}` | `'{' without a closing '}'`. |
| A key other than `Door`, `Door-Conditional` or `Door-Navmesh` | `unknown key`. |
| `Door-Navmesh` without `winner:<plugin>` as the fourth field | Entry skipped: the `winner:<plugin>` field is required. |
| `Door-Navmesh` with a conditional (`IS:`...) in front, or written as `Door-Conditional` | Entry skipped: conditions aren't supported there yet. |
| A `Door-Navmesh` whose navmesh is overridden by another plugin than `winner:` | The entry is turned off once the navmesh's cell has loaded (the plugin file read at start can't tell); see the log and `dr check`. |
| A `Door-Navmesh` whose `winner:` plugin has no record of that navmesh, or no such triangle | The entry is not used (checked from the plugin file at start); see the log and `dr check`. |
| `door-away:` or `door-facing:` followed by something that isn't a door reference | Entry skipped: the error names the text. |
| A door that is not a load door | Entry skipped. |
| `edid:` for a door without po3's Tweaks | Entry skipped: "reference editor IDs need po3's Tweaks". |
| Conditional entry below a plain one | The plain one wins and the conditional is never used. |
| More than 10 conditions | Entry skipped. |
| Placement spelled wrong | Entry skipped: "placement must be navmesh, exact, ground or safe". |

A bad entry never spoils the rest of the file. Each skipped entry is logged with the file, line and reason. See [[Troubleshooting and FAQ]].
