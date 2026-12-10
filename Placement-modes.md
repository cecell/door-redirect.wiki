# Placement modes

The placement says **how the arrival point is used**. You choose it with the last field of a `Door` line (or `placement` in a JSON rule). The default is `navmesh`.

"Navmesh" is the invisible map the game uses so NPCs know where they can walk.

| Mode | What happens | Use it when |
|---|---|---|
| `navmesh` | The game moves the arrival point to the nearest navmesh nearby, if there is navmesh there. This is what every normal door does. | Normal choice. Good for most interiors and outdoor spots. |
| `exact` | You arrive at exactly the point you gave. Outdoors the game still lifts you if you would be under the ground. | You know the point is right and the navmesh would move you somewhere wrong. |
| `ground` | Outdoors: your x and y, on the ground (the landscape height there). Indoors: on the first floor below the point. | You only know x and y, or you gave a high z on purpose. |
| `safe` | A spot that is on navmesh and has room for a body. See below. | The point might be inside a wall, a rock or a building shell. |

## `exact` in more detail

`dr set-destination force` writes `exact`, because a forced spot is not on navmesh and the navmesh snap would only move it.

## `ground` in more detail

Outdoors, your z is ignored and you arrive a little above the ground. Indoors, the plugin looks down from your point and puts you on the first floor it finds. For the player, the indoor case is done once the destination has finished loading, still behind the loading screen.

## `safe` in more detail

`safe` looks for a spot where a person can stand. It checks, at the point you give:

1. The floor under the point is on the **navmesh**.
2. There is **room for a body**: nothing inside the terrain, no wall or object within about 32 units, and about 128 units of space above.

If the point passes, you arrive there. If not, it searches for the nearest spot that passes both checks:

- in rings around the point, up to 512 units away, and
- at the nearest navmesh triangles, up to 2048 units away.

If nothing is found, it falls back to the normal `navmesh` behaviour.

Why does it need navmesh? A point inside the closed shell of a building or rock can look empty: the room inside is clear. But the navmesh never goes there. Requiring navmesh catches those spots. In a cell with **no navmesh at all**, only the collision check is used.

## What NPCs do

For the player, `safe` (and indoor `ground`) is done after the destination has loaded, behind the loading screen.

An NPC is first put at the navmesh snap of your point. The final spot is then fixed **once**, when the destination is loaded:

- straight away, if the destination is already loaded, or
- when the NPC's 3D loads, for example when you follow it through the door.

If the NPC has moved more than 128 units away from that point by then, it is **left alone**. Once fixed, the NPC is not moved again.

### How NPCs plan the trip (0.3)

Before an NPC walks through a redirected door, the game's route planner asks the door where it leads. DoorRedirect answers with your destination, so the NPC plans for the place it will really arrive at. For that the planner needs **navmesh at your point** (use `dr navm-check`). If there is none, the planner drops that door as a route and the NPC will not path through it. A rule for the player only (`who: "player"`) does not change NPC routes. `bPlannerHook = 0` in `DoorRedirect.ini` turns this off.

## Which should I pick?

- Not sure: leave it as `navmesh`.
- Spot is on navmesh, away from walls: `navmesh`.
- Point from a map or a guess, may be in a wall: `safe`.
- Far above the ground outdoors: `ground`.
- You forced a spot: `exact`.

See also [[Creating a patch in game]] for the checks `dr set-destination` makes, and [[Patch file format]].
